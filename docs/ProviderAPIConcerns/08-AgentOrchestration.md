# Chapter 08 — Agent Orchestration

*Mitigations for Part VIII of Chapter 00: error propagation, compounding failure, interpretation drift, stale shared state, unbounded execution, and parallel-agent conflicts (Sections 31–36).*

Most of the concerns in Part VIII belong to the application, not the provider. That is good news: they can largely be **solved by design**.

The design principles of this chapter are:

- **Structure over prose:** agents exchange typed data, not free-form text.
- **Verification over trust:** important outputs are checked before others build on them.
- **Bounds over hope:** every workflow has explicit limits on steps, depth, time, and cost.
- **Simplicity over agent count:** add an agent only when it measurably improves results.

---

## 1. Start simple

**Addresses:** Sections 31, 32, 36

Every additional model call is another chance to fail (Section 32), and every additional agent is another hand-off where meaning can drift (Section 33). Before designing a multi-agent system, consider the simpler shapes:

```text
Simplest  ─────────────────────────────────────────────────────────→  Most complex

Single call     Fixed workflow           Single agent with      Multiple
with tools      (code decides the        tools in a loop        cooperating
                 sequence of calls)      (model decides)        agents
```

A **fixed workflow**, where your code calls the model for step 1, then step 2, then step 3, is more predictable, cheaper, and easier to test than an agent that decides its own steps. Use model-driven control flow only where the path genuinely cannot be known in advance.

Treat agent count like any other design choice: justify it with evals (Chapter 01). If a two-agent design does not beat a single-agent design on your eval suite, keep the single agent.

---

## 2. Pass typed state between agents

**Addresses:** Section 33 (interpretation drift)

Section 33 showed how "appears eligible" became "approved" through natural-language hand-offs. The fix is to make the distinction impossible to lose, by passing **typed state** with explicit status values:

```python
from enum import Enum
from pydantic import BaseModel

class Eligibility(str, Enum):
    ELIGIBLE = "eligible"
    LIKELY_ELIGIBLE = "likely_eligible"
    NOT_ELIGIBLE = "not_eligible"
    UNKNOWN = "unknown"

class RefundAssessment(BaseModel):
    customer_id: str
    order_id: str
    eligibility: Eligibility
    evidence: list[str]
    assessed_by: str            # which agent produced this
```

The execution agent receives `eligibility: likely_eligible`. That value cannot be silently "upgraded" to approval through a change of wording. The rule for what each value permits lives in code:

```python
def can_auto_refund(assessment: RefundAssessment) -> bool:
    return assessment.eligibility == Eligibility.ELIGIBLE and len(assessment.evidence) > 0
```

Natural language still has a place for explanations to humans. But the **decision-relevant facts** travel as data.

---

## 3. Verify at checkpoints

**Addresses:** Sections 31, 32 (error propagation, compounding failure)

Errors compound because each step trusts the previous one. Break the chain by placing **verification checkpoints** after steps whose mistakes would be expensive to carry forward.

Verification can take several forms, in order of reliability:

1. **Deterministic checks:** recompute a figure, confirm a record exists, test a business rule. These are the most reliable checks available and should be used wherever possible.
2. **Grounding checks:** confirm that each claimed fact appears in the cited source. For example: "Does document X actually say Q3 revenue was $12.4M?"
3. **Model-based review:** a separate model call critiques the output against explicit criteria.

```python
def verified_research(question):
    findings = research_agent(question)

    # Deterministic: every finding must cite a source we actually retrieved
    for f in findings.items:
        if f.source_id not in findings.retrieved_sources:
            raise VerificationFailed(f"Uncited claim: {f.fact}")

    # Model-based: independent check of whether sources support the claims
    review = verifier_agent(findings, sources=findings.retrieved_sources)
    if not review.all_supported:
        return research_agent(question, feedback=review.problems)   # one retry with feedback

    return findings
```

For model-based verification, **reduce correlated errors**: use a different prompt, give the verifier only the claim and the source (not the original agent's reasoning), and consider a different model. A verifier that reads the same persuasive reasoning tends to agree with it.

### Where to place checkpoints

Place them where an error would be most costly to propagate:

- **After planning:** a flawed plan corrupts everything downstream.
- **Before any irreversible action:** combined with the approval gates of Chapter 06.
- **Before the final answer:** check the answer against the gathered evidence.

Checkpoints change the arithmetic of Section 32. Instead of requiring 20 consecutive successes, the workflow can detect and repair failures at a few well-chosen points.

---

## 4. Version shared state

**Addresses:** Section 34 (stale shared state)

When multiple agents read and write shared state, use **optimistic concurrency control**: every record carries a version number, and a write succeeds only if the version has not changed since it was read.

```python
def update_status(record_id, new_status, expected_version):
    updated = db.execute(
        """
        UPDATE workflow_state
        SET status = %s, version = version + 1
        WHERE id = %s AND version = %s
        """,
        (new_status, record_id, expected_version),
    )
    if updated.rowcount == 0:
        raise StaleStateError(record_id)   # someone else changed it: re-read and re-decide
```

When an agent's write fails with a stale-state error, the correct response is to **re-read the current state and let the agent decide again** with up-to-date information, not to retry the same write.

Two further practices:

- **Read state fresh at decision time.** Insert the current state into the agent's context right before it makes a decision, instead of relying on what it read many steps earlier.
- **Give each piece of state a single owner.** If only the approval agent may change `approval_status`, a whole class of conflicts disappears. Others may read it but must request changes through the owner.

---

## 5. Bound every workflow

**Addresses:** Section 35 (unbounded execution)

Every workflow needs limits that the model cannot override:

```python
from dataclasses import dataclass

@dataclass
class Budget:
    max_steps: int = 25
    max_depth: int = 3            # how deep delegation may go
    max_tokens: int = 500_000
    max_cost_usd: float = 2.00
    max_seconds: float = 300

class BudgetTracker:
    def __init__(self, budget: Budget):
        self.budget = budget
        self.steps = self.tokens = 0
        self.cost = 0.0
        self.started = time.monotonic()

    def check_before_call(self, estimated_cost):
        if self.cost + estimated_cost > self.budget.max_cost_usd:
            raise BudgetExceeded(self.summary())

    def charge(self, usage, cost):
        self.steps += 1
        self.tokens += usage.total_tokens
        self.cost += cost
        if (self.steps > self.budget.max_steps
                or self.tokens > self.budget.max_tokens
                or self.cost > self.budget.max_cost_usd
                or time.monotonic() - self.started > self.budget.max_seconds):
            raise BudgetExceeded(self.summary())
```

Every model call is checked before it is sent and charged after it returns. The check before the call uses an estimate (input tokens plus `max_tokens` at the model's prices, Chapter 09), so a single expensive call cannot push the task far past its limit. The charge after the call uses the real usage. Sub-agents share the parent's budget rather than receiving a fresh one. Otherwise delegation becomes a way around the limit.

### Detect loops

Budgets stop runaway workflows eventually. Loop detection stops them early:

- **Repeated actions:** the same tool called with the same arguments several times.
- **Repeated delegation:** the same sub-task delegated again after already being completed.
- **No progress:** several steps without any new information or state change.

```python
def check_for_loop(history, window=6):
    recent = [(step.tool, canonical(step.arguments)) for step in history[-window:]]
    if len(recent) == window and len(set(recent)) <= window // 3:
        raise LoopDetected(recent)
```

### Decide what happens at the limit

Hitting a budget should not simply crash. Choose a defined outcome: return the best partial result with a clear explanation, ask the user a clarifying question, or hand the task to a human. Log every budget hit, because frequent hits reveal tasks the system handles poorly.

---

## 6. Resolve parallel-agent conflicts with explicit rules

**Addresses:** Section 36

When several agents produce competing answers, do not leave the resolution to an unconstrained coordinator model. Define how disagreement is handled:

- **Require structured outputs with evidence.** Each agent returns its recommendation *and* the evidence for it, so the comparison is about evidence, not tone.
- **Resolve by rules where possible.** For example: "if any agent finds a compliance violation, the result is *not approved*, regardless of the others."
- **Treat disagreement as information.** If agents disagree, the task is likely ambiguous or hard. That is often a reason to escalate to a human, not to average the answers.
- **Remember that agreement can be correlated.** Agents using the same model and similar prompts share blind spots. Agreement among them is weaker evidence than independent confirmation, such as a deterministic check.

```python
def resolve(recommendations):
    if any(r.flags_violation for r in recommendations):
        return Decision.REJECT, "Violation flagged"
    options = {r.option for r in recommendations}
    if len(options) == 1:
        return options.pop(), "Unanimous"
    return Decision.ESCALATE, f"Agents disagree: {options}"
```

---

## 7. Make the whole workflow observable

**Addresses:** Sections 31–36

Multi-agent failures are almost impossible to debug from individual call logs. Record the workflow as a **trace**:

```text
trace 7f3a  "Refund request for order 778"                    total 14.2s  $0.21
├── planner          model-x    1.8s   plan: [assess, refund]
├── assessor         model-x    4.1s   eligibility: likely_eligible
│   ├── tool get_order(778)            ok
│   └── tool get_policy("refund")      ok
├── verifier         model-y    2.3s   supported: false ("purchase date unconfirmed")
├── assessor (retry) model-x    3.9s   eligibility: eligible
└── refund executor             2.1s   pending approval (amount > $500)
```

With traces, questions such as "which agent introduced the wrong assumption?" become answerable. Use the trace ID from Chapter 01 across every call and tool. Tracing standards such as OpenTelemetry have conventions for LLM and agent spans that many observability tools understand.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Error propagation (31) | Verification checkpoints; grounding checks | Contains |
| Compounding failure (32) | Fewer steps; simpler designs; checkpoints | Reduces |
| Interpretation drift (33) | Typed state with explicit status values | Solves |
| Stale shared state (34) | Versioned state; fresh reads; single ownership | Solves |
| Unbounded execution (35) | Shared budgets; loop detection; defined limit behavior | Solves |
| Parallel conflicts (36) | Evidence-based outputs; rule-based resolution; escalation | Contains |

Reliable agent systems look less like a group of autonomous minds and more like a well-run workflow: clear roles, defined interfaces, checks at critical points, and limits that nobody inside the system can override.
