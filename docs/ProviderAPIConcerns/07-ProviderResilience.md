# Chapter 07 — Provider Resilience

*Mitigations for Part VII of Chapter 00: partial outages, regional routing, and the gap between API compatibility and behavioral compatibility (Sections 28–30).*

Every provider has outages. The question is not whether your provider will fail, but what your product does when it does.

Resilience against provider failure follows the same pattern as resilience against any external dependency:

1. **Know** when the dependency is unhealthy, quickly and precisely.
2. **Have somewhere else to go**: another model, region, or provider.
3. **Decide in advance** what the product does when no good option is available.

The LLM-specific twist is in step 2. Unlike a database replica, a fallback model is **not** a copy of the original. It behaves differently, and it must be tested as a separate system.

---

## 1. Monitor what you actually depend on

**Addresses:** Section 28 (partial outages)

A provider's status page reports on its services in general, often with a delay. You need to know whether *your* model, *your* features, and *your* request types work, right now.

### Synthetic probes

Send small, fixed test requests on a schedule to each model and capability you depend on:

```python
PROBES = [
    {"name": "planner-basic",  "model": MODELS["planner"],  "check": "returns_text"},
    {"name": "planner-tools",  "model": MODELS["planner"],  "check": "calls_tool"},
    {"name": "extractor-json", "model": MODELS["extractor"], "check": "valid_schema"},
    {"name": "planner-stream", "model": MODELS["planner"],  "check": "stream_completes"},
]

def run_probe(probe):
    start = time.monotonic()
    try:
        ok = execute_check(probe)
    except Exception:
        ok = False
    metrics.record("llm.probe", ok=ok, latency=time.monotonic() - start, tags={"probe": probe["name"]})
```

Probe each **feature** separately, including tool use, structured output, streaming, and long contexts. Partial outages often affect one feature while basic text generation works fine.

### Real-traffic metrics

Probes detect total failures. Real traffic detects degradation. Track, per model:

- Error rate, split by error type (429, 5xx, timeouts).
- Latency percentiles (Chapter 03).
- Stop-reason distribution: a spike in refusals or truncation is a behavioral incident.
- Validation rejection rates (Chapter 06).

Alert on deviations from your normal baseline, not on fixed thresholds alone.

---

## 2. Put a gateway layer between your code and providers

**Addresses:** Sections 28–30

Do not call provider SDKs directly from agent code. Route every call through one internal **LLM gateway**: a module or service that owns provider access.

```text
Agents ──→  LLM Gateway  ──→  Provider A (primary)
            │ routing        ──→  Provider A, other region
            │ retries        ──→  Provider B (fallback)
            │ rate limits
            │ circuit breakers
            │ logging, cost tracking
            │ request/response normalization
```

The gateway is the one place for the mechanisms from earlier chapters: retries and rate limiting (Chapter 04), cache metrics (Chapter 02), call logging (Chapter 01), and cost tracking (Chapter 09). It also makes failover a configuration decision rather than a code change.

Agents ask the gateway for a **role** ("planner"), not a specific model. The gateway decides which concrete model and provider serve that role right now.

Open-source and commercial gateway products exist and are worth evaluating. Even if you use one, keep your own thin wrapper above it, so that your agent code depends on your interface, not on a vendor's.

---

## 3. Define fallback chains per role

**Addresses:** Sections 28, 29

For each role, define an ordered list of acceptable alternatives:

```python
FALLBACKS = {
    "planner": [
        {"provider": "A", "model": "model-x-2026-01-15", "region": "primary"},
        {"provider": "A", "model": "model-x-2026-01-15", "region": "secondary"},
        {"provider": "B", "model": "model-q-2026-03-01", "prompt_variant": "planner_b"},
    ],
    "extractor": [
        {"provider": "A", "model": "model-x-mini-2025-11-02"},
        {"provider": "B", "model": "model-q-small-2026-02-10", "prompt_variant": "extractor_b"},
    ],
}

def generate_for_role(role, request):
    for option in FALLBACKS[role]:
        if circuit_breaker(option).is_open():
            continue
        try:
            return call(option, request)
        except RetryableError:
            continue
    raise AllProvidersUnavailable(role)
```

Points to note:

- **The same model in another region is the safest first fallback.** Behavior is closest to the primary, although serving differences (Section 5) can still exist.
- **A different provider usually needs its own prompt variant.** Prompts tuned for one model rarely transfer perfectly (Section 30).
- **Fail over on availability errors, not on every error.** A 400 Bad Request will fail on the fallback too.
- **Mind prompt caching.** Switching providers or regions starts with a cold cache, so the first requests after a failover are slower and more expensive.
- **Check data and compliance rules before adding a fallback.** A fallback region or provider must meet the same data-residency and contract requirements as the primary (Chapter 10). A fallback that violates them is not a fallback.

---

## 4. Test every fallback as a separate system

**Addresses:** Section 30 (behavioral compatibility)

A fallback that has never been tested is not a fallback. It is a hope. Because API compatibility does not mean behavioral compatibility, each fallback configuration must pass the same eval suite as the primary (Chapter 01):

```text
Eval suite results by configuration
───────────────────────────────────────────────
planner  @ A / model-x / primary     pass rate 96%
planner  @ A / model-x / secondary   pass rate 95%
planner  @ B / model-q / planner_b   pass rate 91%   ← acceptable, known weaker on case 14
```

Run these evaluations on a schedule, not only once. A fallback that passed six months ago may have drifted since.

Also watch for **silently ignored parameters** (Section 30). Write a small compatibility test per provider that checks whether the settings you depend on, such as structured-output mode, tool choice, and stop sequences, actually take effect.

### Practice failing over

Periodically switch real traffic, or a portion of it, to the fallback on purpose. A deliberate, scheduled failover reveals broken configurations, missing credentials, and exhausted fallback rate limits while the primary is still available to switch back to.

---

## 5. Plan graceful degradation

**Addresses:** Section 28

Sometimes no acceptable model is available. Decide in advance, per feature, what happens then:

| Feature | Degraded behavior |
| --- | --- |
| Customer support chat | Show a message, offer a contact form, queue the request |
| Document summarization | Queue the job; notify the user when it completes |
| Search with AI answers | Fall back to plain search results without the AI summary |
| Automated refunds | Stop automation; route all cases to human agents |
| Background enrichment | Pause and resume later; no user impact |

Two principles:

- **Fail safe, not open.** When automation that takes actions is unavailable, the default is that *no action* happens, never that actions happen without checks.
- **Make queued work durable.** If requests are queued during an outage, they must survive restarts and be processed exactly once when service returns (Chapter 04).

---

## 6. Account for regions explicitly

**Addresses:** Section 29

- **Choose the primary region deliberately**: close to your users for latency, and compliant with your data-residency requirements.
- **Monitor latency per region.** Regional differences show up in percentiles, not averages.
- **Confirm feature availability per region.** Not every model or feature is offered everywhere, and a fallback region missing a feature you depend on is not a valid fallback.
- **Respect residency in failover.** If data must stay within a jurisdiction, all fallbacks for that traffic must stay within it too, even if that leaves fewer options.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Partial outages (28) | Per-feature probes; circuit breakers; fallback chains; graceful degradation | Contains |
| Regional differences (29) | Per-region monitoring; residency-aware routing | Contains |
| Behavioral compatibility (30) | Per-provider prompts; evals for every fallback; parameter checks | Contains |

Multi-provider resilience is not free: every additional provider adds prompts to maintain, evals to run, and contracts to manage. Decide based on the cost of downtime. For a background tool, a queue and patience may be enough. For a product whose core function is the AI, a tested fallback path is part of the product.
