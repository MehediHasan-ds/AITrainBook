# Chapter 03 — Latency and Scheduling

*Mitigations for Part III of Chapter 00: dynamic batching, continuous batching, prefill/decode interference, and noisy neighbors (Sections 10–13).*

Batching and GPU scheduling happen entirely on the provider's side. Your request joins a constantly changing shared system, and its latency depends on traffic you cannot see.

The mitigations in this chapter therefore aim at three things:

1. **Bound** how long you wait.
2. **Shape** your requests so that they are fast to serve.
3. **Budget** latency at the level the user actually experiences: the whole workflow.

---

## 1. Measure the right latency metrics

**Addresses:** Sections 10–13

A single "response time" number hides the cause of a slow request. Measure the phases separately:

| Metric | What drives it | What a spike usually means |
| --- | --- | --- |
| **Time to first token (TTFT)** | Queueing + prefill | Provider congestion, or a long input |
| **Time per output token (TPOT)** | Decode speed | Heavy batching, prefill interference |
| **Total time** | TTFT + TPOT × output tokens | Long outputs, or either of the above |

With streaming, both are easy to capture:

```python
start = time.monotonic()
first_token_at = None
output_tokens = 0
CONTENT_EVENTS = ("text_delta", "thinking_delta", "tool_args_delta")

for event in llm.stream(model=MODEL, messages=messages, max_tokens=1024):
    if event.type in CONTENT_EVENTS:
        if first_token_at is None:
            first_token_at = time.monotonic()
    if event.type == "usage":
        output_tokens = event.output_tokens

end = time.monotonic()
ttft = first_token_at - start if first_token_at else None
tpot = (end - first_token_at) / max(output_tokens - 1, 1) if first_token_at else None
```

Here the "first token" is the first streamed content of any kind, including reasoning and tool-call arguments. That marks the moment the model started producing output, which is what queueing and prefill determine. If you also care about when the *user* first sees text, record that as a separate metric.

On many providers, `output_tokens` includes reasoning tokens. For reasoning models, the time-per-token figure above therefore covers reasoning and answer together, which is consistent with how the first token is measured.

Track percentiles, not averages. The 95th and 99th percentiles show what your slowest users experience, and they are where noisy-neighbor effects (Section 13) appear first.

---

## 2. Set separate timeouts for each phase

**Addresses:** Sections 10, 12, 13

A single overall timeout forces a bad compromise: short enough to catch stuck requests means it also kills legitimately long generations.

Use two limits instead:

- A **first-token timeout**: if no token arrives within, say, 15 seconds, the request is probably stuck in a queue. Cancel and retry.
- A **total timeout**, sized for the longest output you expect, which for reasoning models may be several minutes.

```python
FIRST_TOKEN_TIMEOUT = 15     # seconds
TOTAL_TIMEOUT = 180          # seconds

def generate_with_timeouts(**request):
    start = time.monotonic()
    stream = llm.stream(**request)
    got_first_token = False
    for event in stream:
        elapsed = time.monotonic() - start
        if not got_first_token:
            if event.type in CONTENT_EVENTS:      # any content, including reasoning
                got_first_token = True
            elif elapsed > FIRST_TOKEN_TIMEOUT:
                stream.close()
                raise FirstTokenTimeout()
        if elapsed > TOTAL_TIMEOUT:
            stream.close()
            raise TotalTimeout()
        yield event
```

The loop above only notices elapsed time when an event arrives. A fully stalled connection produces no events, so in production also set a read timeout on the underlying HTTP client.

Base the values on your measured percentiles, not on guesses, and review them when you change models.

The code treats streamed reasoning as progress, so a reasoning model that is thinking is not mistaken for a stuck request. Some providers do not stream reasoning at all, and the first visible token can then arrive minutes after the request starts. For those models, size the first-token timeout for the longest expected reasoning time, or rely on the total timeout alone.

Remember that a timeout is an ambiguous outcome, not a confirmed failure (Section 14). Retrying is safe for generation itself but needs the protections in Chapter 04 if tools are involved.

---

## 3. Shape requests for speed

**Addresses:** Section 12 (prefill and decode)

Since output tokens cost far more time than input tokens, the biggest latency gains come from **generating less**:

- **Ask for concise output.** A planner that returns a 50-token JSON plan is much faster than one that explains its reasoning in 800 tokens of prose.
- **Use structured output** for machine-consumed responses. It removes filler text by construction.
- **Set `max_tokens` close to what you need**, with headroom for reasoning (Chapter 05).
- **Control the reasoning budget** on reasoning models. Many expose an effort level or token budget. Use the lowest level that passes your evals.

On the input side, the biggest gain is prompt caching (Chapter 02), which removes most prefill work for repeated prefixes and directly lowers TTFT.

---

## 4. Choose the right model for each step

**Addresses:** Sections 10, 12

Smaller models are faster at both prefill and decode, and a typical agentic workflow contains many steps that do not need the largest model:

```python
MODELS = {
    "router":      "model-x-mini-2025-11-02",   # classify the request: fast and cheap
    "extractor":   "model-x-mini-2025-11-02",   # pull fields from a document
    "planner":     "model-x-2026-01-15",        # multi-step reasoning
    "final_answer": "model-x-2026-01-15",       # user-facing quality
}
```

Every step you move to a smaller model reduces latency and cost at the same time (Chapter 09). Let your evals decide: move a step to a smaller model only if its pass rate holds.

---

## 5. Parallelize independent steps

**Addresses:** Section 10 (workflow latency variance)

Sequential calls add their latencies together, and their variance accumulates as well. Where steps do not depend on each other, run them concurrently:

```python
import asyncio

# Sequential: total ≈ sum of all three
history = await get_history(customer)
status = await get_status(customer)
risk = await assess_risk(customer)

# Parallel: total ≈ the slowest of the three
history, status, risk = await asyncio.gather(
    get_history(customer),
    get_status(customer),
    assess_risk(customer),
)
```

Parallelism has a cost: bursts of concurrent requests hit rate limits sooner (Chapter 04). Cap concurrency per provider rather than launching unlimited parallel calls.

---

## 6. Hedge slow requests

**Addresses:** Sections 12, 13 (tail latency, noisy neighbors)

A **hedged request** is a backup copy of a request sent when the original is taking unusually long. Whichever response arrives first is used, and the other is cancelled.

```python
async def hedged_generate(request, hedge_after_seconds):
    first = asyncio.create_task(llm.agenerate(**request))
    done, _ = await asyncio.wait({first}, timeout=hedge_after_seconds)
    if done:
        return first.result()

    second = asyncio.create_task(llm.agenerate(**request))
    done, pending = await asyncio.wait({first, second}, return_when=asyncio.FIRST_COMPLETED)
    for task in pending:
        task.cancel()
    return done.pop().result()
```

This sketch keeps the idea visible. A production version also handles the case where the first task to finish has failed while the other is still running.

Set the hedge threshold around your 95th-percentile latency, so that only the slowest few percent of requests get a backup copy.

Strict rules apply:

- **Never hedge requests that use provider-executed tools.** For tools that your own code runs, hedging is safe: only the winning response is used, so its tool calls run once. Tools that the provider runs itself, such as web search, code execution, or remote connectors, run inside *both* copies of the request, so their actions can happen twice. That is the duplicate-execution problem from Section 15.
- **Hedging costs money.** Cancelled requests may still be billed (Section 17). Keep the hedged fraction small.
- **Do not hedge during a provider-wide slowdown.** If everything is slow, hedging only doubles the load. Disable it when the overall error or latency rate is high.

---

## 7. Budget latency per workflow

**Addresses:** Section 10 (compounding latency)

The user does not experience the latency of one call. They experience the whole workflow. Give each workflow a **deadline** and let every step see how much time remains:

```python
class Deadline:
    def __init__(self, seconds):
        self.expires_at = time.monotonic() + seconds

    def remaining(self):
        return max(self.expires_at - time.monotonic(), 0)

deadline = Deadline(seconds=30)

plan = await planner(request, timeout=min(10, deadline.remaining()))
if deadline.remaining() < 8:
    plan = simplify_plan(plan)          # skip optional research steps
result = await executor(plan, timeout=deadline.remaining())
```

When time runs short, the workflow can **degrade gracefully**: skip an optional review step, use a faster model, or return a partial answer with a clear note. That is far better than letting the whole request time out.

---

## 8. Get capacity guarantees for critical paths

**Addresses:** Section 13 (noisy neighbors)

Shared on-demand capacity is exposed to other customers' traffic. Many providers offer stronger options for workloads that need consistency:

- **Reserved or provisioned throughput:** dedicated capacity with predictable performance, usually with a commitment.
- **Priority tiers:** higher-priority access during congestion.
- **Batch APIs:** discounted processing for work that can wait hours. Moving background work there also frees your real-time capacity and rate limits.

The usual pattern is to split traffic by urgency: user-facing requests on the most reliable capacity, background enrichment and evaluation on batch processing.

**What this does not solve:** dedicated capacity reduces noisy-neighbor effects but does not remove provider outages (Chapter 07).

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Queueing and batching variance (10, 11) | Phase-specific timeouts; workflow deadlines | Contains |
| Prefill/decode cost (12) | Shorter outputs; caching; smaller models | Reduces |
| Tail latency (12, 13) | Hedged requests (side-effect-free only) | Contains |
| Noisy neighbors (13) | Reserved capacity; batch API for background work | Reduces |

You cannot make the provider's scheduler predictable. You can make your requests cheap to serve, limit how long you wait, and budget time across the whole workflow, so that one slow call degrades the result instead of breaking it.
