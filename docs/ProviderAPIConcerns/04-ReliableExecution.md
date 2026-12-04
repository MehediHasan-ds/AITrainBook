# Chapter 04 — Reliable Execution

*Mitigations for Part IV of Chapter 00: ambiguous completion, duplicate execution, rate limits, cancellation, streaming failures, and race conditions (Sections 14–19).*

This chapter covers the mistakes with the most serious real-world consequences. A slow response or an odd phrasing is an inconvenience. A duplicated payment, a double-sent email, or an order processed twice is an incident.

The guiding principle comes from distributed systems: **the network will fail at the worst possible moment, and your system must still be correct when it does.** Nothing in an LLM API guarantees exactly-once execution. Your architecture has to provide it.

---

## 1. Separate proposing an action from committing it

**Addresses:** Sections 14, 15

The model proposes; your code commits. Every tool call with a side effect passes through a layer you control, which validates it, records it, and executes it exactly once.

```text
Model output                       Your execution layer
─────────────                      ──────────────────────────────────────
tool_call: refund_order   ───→     1. Validate arguments and permissions
  order_id: 778                    2. Check: has this step already run?
  amount: 49.00                    3. Record intent (durable)
                                   4. Execute with an idempotency key
                                   5. Record result (durable)
```

Never wire model output directly to an external API. Everything in this chapter builds on that boundary.

---

## 2. Use idempotency keys based on the logical operation

**Addresses:** Section 15

An **idempotency key** lets a receiving system recognize a repeated operation and return the original result instead of performing it again.

As Section 15 explained, the key must **not** come from the model's output, because a regenerated tool call can have different arguments. Build it from the *position in the workflow*, which stays the same however many times the model is asked:

```python
def idempotency_key(workflow_id: str, step: str, attempt_group: int = 0) -> str:
    # Same workflow + same step → same key, regardless of what the model generated
    return f"{workflow_id}:{step}:{attempt_group}"

key = idempotency_key(workflow.id, "issue_refund")
result = payments_api.refund(order_id=778, amount=49.00, idempotency_key=key)
```

Retries never change the key. The optional `attempt_group` exists for the rare case where a step is *meant* to run again as a new operation, for example a second refund after the first was reversed by the customer's bank. Incrementing it is a deliberate business decision made by your code, never something a retry or the model does on its own.

Many payment and messaging APIs accept idempotency keys natively. When an external system does not, enforce idempotency in your own database:

```python
def execute_once(key: str, action):
    # Atomically claim the key. If it already exists, return the stored result.
    existing = db.get("executed_actions", key)
    if existing:
        return existing.result

    db.insert("executed_actions", key, status="in_progress")   # fails if key exists
    result = action()
    db.update("executed_actions", key, status="done", result=result)
    return result
```

The `insert` must be atomic, for example with a unique constraint on the key, so that two concurrent attempts cannot both claim it.

There is a remaining gap: if the process crashes *after* `action()` succeeds but *before* the result is saved, the record stays `in_progress`. For that state, do not retry blindly. Query the external system to find out whether the action happened, or escalate to a human. This is why native idempotency support in the downstream API is the strongest option.

**What this does not solve:** idempotency prevents the *same step* from running twice. It does not prevent the model from deciding on a *different, wrong* step. That is the job of validation (Chapter 06).

---

## 3. Make workflows durable

**Addresses:** Sections 14, 15

An agent workflow can run for minutes and dozens of steps. If the process crashes halfway through, restarting from the beginning means asking the model again, getting different decisions, and possibly repeating actions.

A **durable workflow** records each completed step, so a restart resumes where it stopped:

```python
def run_step(workflow, step_name, fn):
    saved = store.get_step(workflow.id, step_name)
    if saved is not None:
        return saved                      # already done: reuse the recorded result

    result = fn()
    store.save_step(workflow.id, step_name, result)
    return result

plan = run_step(wf, "plan", lambda: planner(request))
data = run_step(wf, "research", lambda: researcher(plan))
refund = run_step(wf, "refund", lambda: execute_refund(data))   # also uses an idempotency key
```

Two important consequences:

- **Model outputs are recorded, not regenerated.** After a crash, the workflow reuses the plan the model already produced instead of asking again and getting a different one. This removes a whole class of non-determinism from recovery.
- **The idempotency key and the step record work together.** The step record prevents re-running the step in the normal case. The idempotency key protects the crash window between executing an action and recording it.

Dedicated durable-execution engines (workflow orchestrators) implement this pattern with retries, timers, and history built in. For serious agentic systems, they are worth evaluating before you build your own.

---

## 4. Retry correctly

**Addresses:** Sections 14, 16

Retries are necessary, since many API errors are temporary. Done naively, they cause retry storms (Section 16). Done correctly, they follow four rules.

### Rule 1: Retry only what is retryable

| Response | Retry? |
| --- | --- |
| 429 Too Many Requests | Yes, after the delay in `retry-after` if provided |
| 500, 502, 503, 504, provider "overloaded" errors | Yes, with backoff |
| Timeout or connection reset | Yes, but the outcome is ambiguous (Section 14) |
| 400 Bad Request, validation errors | No: the same request will fail again |
| 401, 403 authentication or permission errors | No: fix configuration |
| Context too long | No: reduce the input (Chapter 05) |

### Rule 2: Exponential backoff with jitter

Wait longer after each failure, and randomize the wait so that many clients do not retry in lockstep:

```python
import random, time

def backoff_delay(attempt, base=1.0, cap=60.0):
    # "Full jitter": a random delay between 0 and the exponential limit
    return random.uniform(0, min(cap, base * (2 ** attempt)))

def call_with_retries(fn, max_attempts=5):
    for attempt in range(max_attempts):
        try:
            return fn()
        except RetryableError as e:
            if attempt == max_attempts - 1:
                raise
            delay = e.retry_after if e.retry_after else backoff_delay(attempt)
            time.sleep(delay)
```

### Rule 3: Cap retries and set a retry budget

Limit attempts per call, and also limit retries across the whole service. A common approach is a **retry budget**: retries may not exceed, say, 10% of total requests. When the provider is truly down, retries cannot help, and an unlimited retry policy only multiplies load and cost.

### Rule 4: Retry at one layer only

If the HTTP client, the SDK, your wrapper, and the workflow engine all retry independently, a single failure can become dozens of attempts. Know which layer retries, disable it elsewhere, and check whether your SDK retries automatically by default.

---

## 5. Limit your own request rate

**Addresses:** Section 16

Waiting for 429 errors and then backing off is reactive. It is better to stay under the limit to begin with, using a client-side rate limiter that tracks both requests and tokens:

```python
class TokenBucket:
    """Allows up to `rate` units per second, with bursts up to `capacity`."""
    def __init__(self, rate, capacity):
        self.rate, self.capacity = rate, capacity
        self.tokens, self.updated = capacity, time.monotonic()

    def acquire(self, amount):
        if amount > self.capacity:
            # Would wait forever: the bucket can never hold this many units
            raise RequestTooLarge(f"needs {amount} units, bucket capacity is {self.capacity}")
        while True:
            now = time.monotonic()
            self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
            self.updated = now
            if self.tokens >= amount:
                self.tokens -= amount
                return
            time.sleep((amount - self.tokens) / self.rate)

# One bucket for requests, one for input tokens, per provider and model
request_bucket = TokenBucket(rate=50 / 60, capacity=10)        # 50 requests per minute
token_bucket = TokenBucket(rate=400_000 / 60, capacity=200_000) # 400k tokens per minute

def rate_limited_generate(request):
    request_bucket.acquire(1)
    token_bucket.acquire(estimate_input_tokens(request))
    return llm.generate(**request)
```

The bucket's capacity sets the largest single request it can ever admit. Choose it to be at least as large as the biggest request your system allows, here 200,000 input tokens. A request larger than the capacity can never be admitted, so the limiter rejects it immediately rather than letting it wait forever. The right response is to reduce the input (Chapter 05), not to retry.

The sketch is single-threaded. A real limiter needs a lock for concurrent use, or must live in shared storage such as Redis if you run several instances. In both cases one limiter must cover all instances, or each instance believes it has the full limit to itself.

Also:

- **Cap concurrency per provider**, for example with a semaphore, so a burst of parallel agents cannot exceed limits instantly.
- **Prioritize traffic.** When capacity is tight, user-facing requests should go first and background jobs should wait.
- **Read rate-limit headers.** Many providers return remaining-quota information on every response. Use it to slow down before you hit the limit.

---

## 6. Use circuit breakers

**Addresses:** Sections 14, 16, and provider outages (Chapter 07)

When a provider is failing, every request waits for a timeout before failing. A **circuit breaker** notices a high failure rate and stops sending requests for a short period, failing immediately instead:

```text
CLOSED  ──(failure rate too high)──→  OPEN  ──(cool-down elapsed)──→  HALF-OPEN
  ↑                                    │ fail fast, use fallback          │
  └────────────(test requests succeed)─┴──────────────────────────────────┘
                                         (test requests fail → back to OPEN)
```

Benefits:

- Users get a fast fallback or error instead of a long wait.
- Your system stops adding load to a struggling provider.
- Fallback routing (Chapter 07) can switch over immediately.

Keep one circuit breaker per provider *and model*, since partial outages often affect only one model (Section 28).

---

## 7. Handle cancellation deliberately

**Addresses:** Section 17

Since cancellation may not stop inference or billing, avoid starting work you are likely to cancel, and cancel in a way the provider recognizes:

- **Prefer streaming for long requests.** Closing a stream is the most reliable signal to stop generation.
- **Close the stream explicitly** when you cancel. Do not simply abandon it and let garbage collection or a timeout close it later.
- **Avoid speculative fan-out** ("start five approaches, keep the first") unless the latency benefit justifies paying for the abandoned work.
- **Propagate cancellation** through the workflow: when a user abandons a task, cancel all of its in-flight model calls and stop scheduling new ones.

**What this does not solve:** whether and when the provider stops generation, and what it bills for partial work, remain provider decisions.

---

## 8. Consume streams safely

**Addresses:** Section 18

A streaming consumer must assume that the stream can break at any point. The rules:

1. **Watch for error events inside the stream**, not just the initial HTTP status.
2. **Only act on a tool call once it is complete.** Accumulate argument fragments and parse them when the provider signals that the tool-call block has ended.
3. **Require the final event.** A stream that ends without a stop reason is incomplete, whatever text it contains.

```python
def consume_stream(stream):
    text, tool_args, stop_reason = [], {}, None

    for event in stream:
        if event.type == "error":
            raise StreamError(event.error)
        elif event.type == "text_delta":
            text.append(event.text)
        elif event.type == "tool_args_delta":
            tool_args.setdefault(event.tool_id, []).append(event.fragment)
        elif event.type == "message_stop":
            stop_reason = event.stop_reason

    if stop_reason is None:
        raise IncompleteStream("Stream ended without a stop event")

    tool_calls = {
        tool_id: json.loads("".join(fragments))   # parsed only after the stream is complete
        for tool_id, fragments in tool_args.items()
    }
    return "".join(text), tool_calls, stop_reason
```

It is fine to *display* streaming text to a user as it arrives. It is not fine to *execute* anything until the stream has completed successfully.

When a stream breaks, treat the request as failed and retry it from scratch. Do not try to stitch a partial response together with a new one, since the new generation will not continue the old one.

---

## 9. Control ordering and shared state explicitly

**Addresses:** Section 19

When concurrent requests or parallel tool calls return in arbitrary order, make order irrelevant or make it explicit:

- **Key results by identifier, not by arrival order.** Store each result under the request or tool-call ID that produced it, then combine them deterministically.
- **Wait for all required results** before starting a step that depends on them (`asyncio.gather` in Chapter 03 does this).
- **Protect shared state with versioning.** Every write checks the version it read, so a stale write is rejected rather than silently overwriting newer data. This is covered in depth in Chapter 08.
- **Execute parallel tool calls in parallel only when they are independent.** If one tool call reads data that another writes, run them in sequence.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Ambiguous completion (14) | Durable steps; treat timeouts as "unknown" | Contains |
| Duplicate execution (15) | Idempotency keys from workflow position; execution layer | Solves |
| Rate limits, retry storms (16) | Client-side limiter; backoff with jitter; retry budget | Solves |
| Cancellation (17) | Streaming; explicit close; propagated cancellation | Reduces |
| Streaming failures (18) | Error events; act only on complete streams | Solves |
| Ordering and races (19) | Results keyed by ID; versioned state | Solves |

These are classic distributed-systems techniques, and none of them is specific to LLMs. What *is* specific to LLMs is the stake: a model that regenerates a slightly different decision on every retry turns ordinary network failures into business-logic failures. The execution layer is where you stop that from happening.
