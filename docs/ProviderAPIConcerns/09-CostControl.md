# Chapter 09 — Cost Control

*Mitigations for Part IX of Chapter 00: variable consumption per task, hidden reasoning tokens, and billing for failed and interrupted requests (Sections 37–39).*

In conventional software, the cost of handling a request is roughly fixed and small. In agentic systems, the cost of one user request can vary several-fold, can be dominated by tokens the user never sees, and can include work that failed or was thrown away.

Cost control therefore rests on three activities:

1. **Measure** cost accurately, per task and per user, as a distribution.
2. **Limit** cost with budgets that are enforced, not merely observed.
3. **Reduce** cost through model choice, caching, and batching, with evals ensuring quality holds.

---

## 1. Measure cost per task, not per call

**Addresses:** Section 37

The cost of a single call is easy to compute and nearly useless on its own. What matters for budgeting, pricing, and margins is the **cost per logical task**: everything one user request caused.

Attach the trace ID (Chapter 01) to every model call and aggregate:

```python
PRICES = {   # per million tokens; keep in configuration, update when pricing changes
    "model-x-2026-01-15": {"input": 3.00, "output": 15.00, "cache_read": 0.30, "cache_write": 3.75},
}

def call_cost(model, usage):
    p = PRICES[model]
    return (
        usage.input_tokens * p["input"]
        + usage.output_tokens * p["output"]           # includes reasoning tokens where billed as output
        + usage.cache_read_tokens * p["cache_read"]
        + usage.cache_write_tokens * p["cache_write"]
    ) / 1_000_000

def record_call(trace_id, tenant_id, task_type, model, usage):
    metrics.add("llm.cost_usd", call_cost(model, usage),
                tags={"trace": trace_id, "tenant": tenant_id, "task": task_type, "model": model})
```

The prices above are placeholders. Load real prices from configuration and check how your provider reports each usage field, especially whether cached tokens are included in the input count or reported separately.

### Look at the distribution

Report cost per task type as percentiles:

```text
Task type: customer refund
  median (p50):   $0.08
  p90:            $0.31
  p99:            $1.40
  max:            $6.20     ← investigate: probably a loop or an oversized context
```

The median tells you the typical cost. The tail tells you where the risk is. A handful of runaway tasks can cost more than thousands of normal ones, and they usually point to a bug: a loop, a missing budget, or a context that grew without limit.

---

## 2. Enforce budgets at several levels

**Addresses:** Section 37

Measuring cost tells you what happened. Budgets decide what is *allowed* to happen. Apply them at every level:

| Level | Example limit | What happens at the limit |
| --- | --- | --- |
| **Per task** | $2.00 per workflow | Stop, return partial result or escalate (Chapter 08) |
| **Per user** | $5.00 per user per day | Degrade to cheaper models, or ask the user to wait |
| **Per tenant** | Monthly allowance per customer account | Notify, throttle, or bill overage |
| **Global** | Daily spend ceiling for the service | Alert; disable non-essential features |

The per-task budget is the `BudgetTracker` from Chapter 08. Higher levels need shared counters, for example in a database or cache, checked before each task starts.

Also set **spending limits and alerts in the provider's console** where available. They act as a last line of defense if your own enforcement has a bug.

---

## 3. Route each step to the cheapest adequate model

**Addresses:** Sections 37, 38

Prices between a provider's smallest and largest models often differ by an order of magnitude or more. Many steps in a workflow do not need the most capable model:

```text
Step                          Needs                         Model tier
───────────────────────────   ───────────────────────────   ──────────
Classify the request          Simple pattern recognition    Small
Extract fields from a form    Reading accuracy              Small
Plan a multi-step task        Reasoning                     Large
Summarize tool output         Compression                   Small
Write the final answer        Quality and tone              Large
Verify a claim                Careful comparison            Medium/Large
```

Two refinements:

- **Escalation:** try a small model first, and call the large model only if the small model's output fails validation or the small model reports low confidence. Most requests succeed cheaply, and hard ones still get the capable model.
- **Evidence over intuition:** move a step to a cheaper model only if its eval pass rate holds (Chapter 01). Cheap steps that cause retries or downstream errors are not cheap.

---

## 4. Control reasoning tokens

**Addresses:** Section 38

Reasoning tokens are usually billed as output, the most expensive category, and can far exceed the visible answer. Manage them explicitly:

- **Use reasoning models only for steps that need reasoning.** Classification and extraction rarely benefit.
- **Set reasoning effort or budget per step.** Many reasoning models accept an effort level or a maximum reasoning-token budget. Start low and raise it only where evals show a benefit.
- **Track reasoning tokens separately.** Most providers report them in the usage data. Graph them per step, since a model update can change reasoning length substantially without changing the visible output.

```python
metrics.add("llm.reasoning_tokens", usage.reasoning_tokens, tags={"step": step_name, "model": model})
metrics.add("llm.visible_output_tokens", usage.output_tokens - usage.reasoning_tokens,
            tags={"step": step_name, "model": model})
```

Whether `output_tokens` includes reasoning tokens differs between providers. Confirm the definition before subtracting.

---

## 5. Use caching and batch processing

**Addresses:** Section 37

### Prompt caching

For agentic workloads, which resend the same large prefix many times, prompt caching is often the largest single saving. Cache reads typically cost a small fraction of normal input. The techniques are in Chapter 02. From a cost perspective, track the share of input tokens served from the cache as a cost metric, alongside the hit rate.

### Response caching

When identical questions recur, such as FAQ-style queries or repeated document analysis, cache the **final result** in your own store, keyed by the normalized input. Use it only where answers do not depend on user-specific or time-sensitive data, and set expiry times.

### Batch APIs

Many providers offer asynchronous batch processing at a substantial discount, with results returned within hours. Move work that does not need an immediate answer:

- Evaluation runs (Chapter 01).
- Document enrichment and classification backlogs.
- Nightly summaries and reports.
- Shadow-mode comparisons (Chapter 01).

---

## 6. Reduce the cost of failure

**Addresses:** Section 39

Failed, retried, and cancelled work can be billed (Section 39). Reduce how much of it happens:

- **Validate before sending.** Check input size, schema, and permissions before the API call, not after a rejection (Chapter 05).
- **Do not retry non-retryable errors.** A 400 error repeated five times is five wasted requests (Chapter 04).
- **Retry from the last completed step**, not from the beginning of the workflow. Durable workflows (Chapter 04) make this automatic.
- **Cancel promptly and properly** so that abandoned generations stop as early as possible (Chapter 04).
- **Keep hedging rare** (Chapter 03).

### Reconcile against the invoice

Your own cost tracking is an estimate. Compare it regularly with the provider's usage reports and invoices:

```text
Month       Our estimate    Provider invoice    Difference
─────────   ────────────    ────────────────    ──────────
January     $41,200         $43,900             +6.6%
```

A persistent gap usually has a specific cause: requests you never received responses for, retries at a layer you do not log, outdated prices in your configuration, or usage fields you misinterpret. Each cause found makes your per-task numbers more trustworthy.

---

## 7. Make cost visible to the people who decide

**Addresses:** Section 37

Cost problems are rarely solved by one engineer looking at an invoice. Make cost part of everyday decisions:

- **Show cost per task in the same dashboards as latency and quality.** A prompt change that improves quality by 1% and doubles cost should be a visible trade-off.
- **Include cost in eval reports.** Each eval run reports pass rate *and* cost per case, so model and prompt choices are made on both.
- **Attribute cost to features and customers.** Product decisions, such as pricing, plan limits, and which features to offer, depend on knowing what each feature actually costs to run.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Variable cost per task (37) | Per-task measurement; percentile tracking; multi-level budgets | Contains |
| Hidden reasoning tokens (38) | Reasoning only where needed; effort budgets; separate tracking | Contains |
| Billing for failures (39) | Pre-validation; correct retries; durable resume; invoice reconciliation | Reduces |

Cost in agentic systems is an engineering metric, not only a finance metric. Treat it like latency: measured per request, tracked as a distribution, bounded by limits, and considered in every design decision.
