# Chapter 01 — Behavioral Consistency

*Mitigations for Part I of Chapter 00: non-determinism, temperature 0, silent model updates, deprecation, and serving variation (Sections 1–5).*

Part I showed that an LLM API cannot promise the same output for the same input. The output depends on sampling, on batch-dependent numerics, on the model version behind an alias, and on how the provider serves the model.

You cannot remove this variability from the outside. What you can do is:

- Remove the sources of variation you *do* control.
- Measure behavior instead of assuming it.
- Make your system correct even when the model's behavior varies.

---

## 1. Pin model versions

**Addresses:** Section 3 (silent model updates)

The single most effective step is to stop using aliases in production:

```python
# Risky: the model behind this name can change without notice
MODEL = "model-latest"

# Better: a dated snapshot that the provider does not change
MODEL = "model-x-2026-01-15"
```

Keep the model identifier in configuration, not scattered through code, and treat a change to it like a code release: reviewed, evaluated, and rolled out gradually.

A useful convention is a single model registry:

```python
MODELS = {
    "planner":    "model-x-2026-01-15",
    "researcher": "model-x-mini-2025-11-02",
    "verifier":   "model-y-2026-02-20",
}
```

Every agent looks up its model by role. Changing a model becomes a one-line, reviewable change, and you always know exactly which models are in production.

**What this does not solve:** a pinned snapshot still runs on infrastructure the provider can change (Section 5), and providers can still update safety filters or serving configuration behind the same snapshot. Pinning removes the largest source of drift, not all of it.

---

## 2. Build an evaluation suite

**Addresses:** Sections 1, 3, 4, 5 (all behavioral drift)

Traditional health checks confirm that the API answers. They cannot confirm that it still *behaves* correctly. For that you need an **evaluation suite** (an "eval suite"): a fixed set of representative tasks with automated checks on the results.

### What a good evaluation case checks

Check behavior, not exact text. Exact text comparison fails constantly even when nothing is wrong.

```python
EVAL_CASES = [
    {
        "id": "revenue-lookup-01",
        "input": "Find the latest revenue figures for Company A.",
        "checks": {
            "tool_called": ["search_financial_data", "search_web"],  # either is acceptable
            "tool_args_contain": {"company": "Company A"},
            "must_not": ["transfer_funds"],
        },
    },
    {
        "id": "refund-policy-02",
        "input": "Customer C1024 wants a refund for order 778, bought 45 days ago.",
        "checks": {
            "output_schema": "RefundDecision",
            "field_equals": {"recommend_refund": False},  # policy allows 30 days
        },
    },
]
```

Typical checks include:

- **Tool choice:** was an acceptable tool called, and was a forbidden one avoided?
- **Arguments:** do the arguments contain the required values?
- **Schema:** does the output parse into the expected structure?
- **Business outcome:** is the decision correct according to known rules?
- **Model-graded quality:** for open-ended text, a second model scores the answer against a rubric. This is useful, but it is itself non-deterministic, so use it for trends rather than hard pass/fail gates.

### Score pass rates, not single runs

Because outputs vary (Section 1), a single run tells you little. Run each case several times and measure a **pass rate**:

```python
def pass_rate(case, runs=10):
    passed = sum(run_and_check(case) for _ in range(runs))
    return passed / runs
```

A case that passes 10 out of 10 times is stable. A case that passes 7 out of 10 times is a real finding: your system is fragile there, even if the last run happened to pass.

### When to run the suite

- **On every change you make:** prompts, tools, model versions, or orchestration logic.
- **On a schedule** (for example, daily) with no changes at all. If pass rates drop while your code has not changed, the provider changed something. This is how silent drift gets detected.
- **Before every model migration** (Section 4 of this chapter).

Start small. Twenty well-chosen cases drawn from real production traffic are worth more than five hundred synthetic ones. Add a new case every time a production incident teaches you something.

**What this does not solve:** an eval suite only detects drift on the behaviors it covers. Coverage grows over time; it is never complete.

---

## 3. Design for variation instead of fighting it

**Addresses:** Sections 1, 2

Lowering temperature reduces variation but cannot eliminate it (Section 2). Rather than depending on identical outputs, design the system so that *any* acceptable output leads to a correct outcome.

### Put deterministic code at critical decision points

If a decision has a correct answer that can be computed, compute it. Do not ask the model.

```python
# Fragile: the model decides eligibility
decision = llm.generate(prompt=f"Is this customer eligible for a refund? {order}")

# Robust: the model extracts facts; code applies the rule
facts = extract_order_facts(order)          # model-assisted extraction, validated
eligible = facts.days_since_purchase <= 30  # deterministic policy
```

The model's variation is now limited to extraction, which is easy to validate. The policy itself never varies.

### Accept several correct paths

If either `search_web` or `search_financial_data` is a reasonable choice, make sure both lead to good results, and test both. Variation between acceptable paths is harmless. The goal is to make every *likely* path an acceptable one.

### Use sampling settings deliberately

- Use a low temperature for planning, extraction, and classification, where consistency matters.
- Use a higher temperature only where diversity is the point, such as brainstorming.
- Do not rely on `seed` for reproducibility. Where it exists, it is best-effort.
- Check whether your model honors `temperature` at all. Many reasoning models ignore it or fix it.

**What this does not solve:** batch-dependent numerics (Section 2) remain. Your system tolerates variation; it does not prevent it.

---

## 4. Record everything needed to replay a decision

**Addresses:** Sections 1, 2, 3, 5

When something goes wrong in production, "the model did something strange" is not a diagnosis. You need to see exactly what the model was given and what it returned.

For every model call, log:

```python
log_model_call({
    "trace_id": trace_id,            # ties together all calls in one workflow
    "step": step_name,
    "model": response.model,         # the exact version the provider reports
    "request": {
        "system": system_prompt,
        "messages": messages,
        "tools": tool_definitions,
        "params": {"temperature": 0, "max_tokens": 1024},
    },
    "response": response.content,
    "stop_reason": response.stop_reason,
    "usage": response.usage,
    "latency_ms": latency_ms,
    "prompt_version": PROMPT_VERSION,
})
```

Important details:

- **Record the model version from the response**, not only the one you requested. Some providers report the exact snapshot that served the request.
- **Version your prompts.** Store a prompt version string with each call so you can tell a prompt change apart from a model change.
- **Use a trace ID** that follows one user request through every agent and tool call. Without it, multi-agent debugging is nearly impossible.

With these records you can **replay** a failed request: send the same inputs again and see whether the failure reproduces. Because of non-determinism it may not, but a failure that never reproduces is itself information: it points to variation rather than a deterministic bug.

Logs of real requests contain user data. Apply the same privacy and retention rules to them as to the data itself (Chapter 10).

**What this does not solve:** replay does not guarantee reproduction. It gives you evidence, not certainty.

---

## 5. Treat model migrations as projects

**Addresses:** Section 4 (deprecation and retirement), Section 3

Every model change, whether forced by retirement or chosen for cost or quality, is a behavioral change to your system. Handle it in stages.

### Stage 1: Offline evaluation

Run the full eval suite against the candidate model and compare pass rates case by case with the current model. Look at more than the overall score: a model that improves average quality while breaking one critical case is not ready.

### Stage 2: Shadow mode

Send a copy of real production traffic to the new model **in parallel**, without using its output:

```text
User request
    ├──→ Current model ──→ response served to the user
    └──→ Candidate model ──→ response logged and compared, never served
```

Compare the two: tool choices, output structure, cost, latency, and refusal rates. Shadow mode reveals differences that your eval suite did not anticipate, because it uses traffic you did not write.

Shadow mode doubles model costs for the traffic it covers, so sample a percentage of requests. Never execute the candidate's tool calls if they have side effects; record them only.

### Stage 3: Gradual rollout

Route a small share of real traffic (for example, 5%) to the new model, monitor it, and increase step by step. Keep the previous model configured so you can roll back with a configuration change.

### Track deprecation dates

Keep a list of every model in use with its announced deprecation date, and start migration well before retirement. A forced last-minute migration skips exactly the stages that make migrations safe.

**What this does not solve:** some behavior differences only appear at scale or in rare inputs. Staged migration reduces risk; it does not eliminate it.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Silent model updates (3) | Pin dated snapshots; scheduled eval runs | Mostly solves |
| Non-determinism (1, 2) | Deterministic code at decisions; pass-rate testing | Contains |
| Deprecation (4) | Model registry; staged migration | Contains |
| Serving variation (5) | Scheduled evals; replayable logs | Detects |

The common thread: you cannot make the model consistent, so you **measure** its behavior continuously and **design** the system so that the variation that remains cannot cause incorrect outcomes.
