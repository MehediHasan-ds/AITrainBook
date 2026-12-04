# Chapter 02 — Caching and Prompt Layout

*Mitigations for Part II of Chapter 00: the KV cache, memory pressure, prompt caching, and cache locality (Sections 6–9).*

The KV cache and its memory management live entirely inside the provider's infrastructure. You cannot allocate it, evict it, or route it. But one part of caching is decided almost entirely by you: **whether your prompts are built so that the provider can reuse them.**

For agentic systems, which send nearly the same large prefix dozens of times per task, this is one of the highest-leverage optimizations available. Done well, it can cut input cost and time-to-first-token dramatically. Done carelessly, it silently does nothing.

---

## 1. Lay out prompts from static to dynamic

**Addresses:** Section 8 (prefix matching)

Prompt caching matches the **exact prefix** of a request. Anything that changes invalidates everything after it. The rule follows directly: **put content that never changes first, and content that changes on every request last.**

```text
┌─────────────────────────────────────────┐
│ 1. Tool definitions        (static)     │  ← identical on every call
│ 2. System instructions     (static)     │
│ 3. Reference knowledge     (static)     │
├─────────────────────────────────────────┤
│ 4. Conversation so far     (append-only)│  ← grows, but never changes
├─────────────────────────────────────────┤
│ 5. Current date/time, IDs  (dynamic)    │  ← changes every call
│ 6. Current user request    (dynamic)    │
└─────────────────────────────────────────┘
```

In code, this means separating the stable part of a prompt from the volatile part:

```python
# Bad: the timestamp sits at the top of the system prompt
system = f"Current time: {now()}\nYou are a support agent.\n{POLICY_TEXT}"

# Good: the system prompt is byte-for-byte identical on every call
system = f"You are a support agent.\n{POLICY_TEXT}"
messages = conversation + [
    {"role": "user", "content": f"[Current time: {now()}]\n{user_request}"}
]
```

Check the provider's documentation for how it assembles the final prompt. Some providers place tool definitions before the system prompt, so a change to your tool list invalidates even your system prompt cache.

**What this does not solve:** caches expire after their time-to-live, and the provider decides how long entries survive. Good layout makes reuse *possible*; it does not guarantee it.

---

## 2. Keep the conversation append-only

**Addresses:** Section 8

The conversation history is part of the prefix. If every turn only *appends* new messages, the entire previous conversation stays cacheable, and only the newest turn needs fresh computation.

The following common patterns break this:

- **Rewriting earlier messages**, for example to remove a tool result that is no longer needed.
- **Re-summarizing the whole history on every turn**, which produces a different prefix each time.
- **Inserting retrieved documents into the middle** of the history.
- **Reordering messages**, for example sorting by relevance.

When context must be reduced (Chapter 05), do it in **infrequent, deliberate steps**: compact the history once when it crosses a threshold, then keep appending to the compacted version. One cache miss per compaction is far cheaper than a miss on every turn.

---

## 3. Make serialization deterministic

**Addresses:** Section 8

Two prompts can mean the same thing and still differ byte for byte. Common causes:

- Tool definitions built from a dictionary or set with unstable ordering.
- JSON serialized without sorted keys.
- Floating-point numbers or dates formatted differently in different code paths.
- Whitespace differences introduced by templates.

Make the stable parts of your prompt deterministic once, at startup:

```python
import json

def canonical_tools(tools):
    # Sort tools by name and serialize each schema with sorted keys
    return [
        json.loads(json.dumps(tool, sort_keys=True))
        for tool in sorted(tools, key=lambda t: t["name"])
    ]

TOOLS = canonical_tools(load_tool_definitions())   # computed once, reused for every call
SYSTEM_PROMPT = render_system_prompt()             # computed once, reused for every call
```

Build static content **once** and reuse the same object for every request. Re-rendering it per request is how invisible differences creep in.

---

## 4. Use the provider's caching controls

**Addresses:** Sections 8, 9

Providers expose caching in different ways. Learn which applies to yours:

- **Automatic caching:** prefixes above a minimum length are cached without any action. Your only job is the layout described above.
- **Explicit cache breakpoints:** you mark where the reusable prefix ends. Place a breakpoint after the static block and, for long conversations, another near the end of the history.
- **Time-to-live options:** a longer TTL usually costs more to write but survives longer gaps between calls. It pays off for workloads with pauses longer than the default TTL, such as agents waiting on human input.
- **Routing hints:** some providers accept a cache or routing key so that requests sharing a prefix land on the same servers (Section 9). Use a stable key per tenant or per workflow type.

Also note the minimum cacheable length. A short prompt below the threshold is never cached, however well it is laid out.

---

## 5. Measure the cache hit rate

**Addresses:** Sections 8, 9

Caching that is not measured cannot be trusted. Most providers report cached tokens in the response usage data. Turn it into a metric:

```python
def record_cache_metrics(step_name, usage):
    total_input = usage.input_tokens + usage.cache_read_tokens + usage.cache_write_tokens
    hit_rate = usage.cache_read_tokens / total_input if total_input else 0.0
    metrics.gauge("llm.cache_hit_rate", hit_rate, tags={"step": step_name})
```

Field names differ between providers. Some report cached tokens as part of the input count rather than separately, so check how your provider counts them before computing the ratio.

How to use the metric:

- **Track it per agent and per step.** A planner called 20 times per task should have a high hit rate from the second call onward.
- **Alert on sudden drops.** A drop right after a deployment almost always means a prompt change introduced a dynamic value early in the prefix.
- **Expect some misses.** The first call of each task, expired entries, and routing to cold servers all produce misses. The trend matters more than any single request.

A falling hit rate with unchanged code points to the provider side: routing changes, capacity pressure, or shorter retention.

---

## 6. Reduce your own memory footprint

**Addresses:** Sections 6, 7 (KV cache and memory pressure)

You cannot manage the provider's GPU memory, but you decide how much of it each request needs. Long contexts are the most expensive requests to serve, are the first to suffer under memory pressure, and are often the first to see capacity errors.

- **Send only what the step needs.** A verifier that checks one calculation does not need the whole research history (Chapter 05).
- **Prefer several focused calls over one enormous call** when the task can be split.
- **Expect worse latency for very long contexts under load**, and set timeouts accordingly (Chapter 03).
- **Test at realistic concurrency.** As Section 7 noted, low-traffic testing does not predict behavior under heavy load.

**What this does not solve:** provider-side memory pressure caused by other customers' traffic remains outside your control. You can only avoid being the most expensive request in the queue.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Prefix mismatch (8) | Static-to-dynamic layout; append-only history; deterministic serialization | Solves |
| Cache locality (9) | Routing keys where offered; hit-rate monitoring | Contains |
| Cache expiry (8) | TTL options; breakpoint placement | Contains |
| Memory pressure (6, 7) | Smaller, focused contexts; load testing | Contains |

Prompt layout is one of the few places where an application can directly shape provider-side behavior. Treat the reusable prefix as a carefully maintained asset, and watch the hit rate the same way you watch error rates.
