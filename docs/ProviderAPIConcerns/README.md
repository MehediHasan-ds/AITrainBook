# Provider API Concerns in Production Agentic Systems

This collection begins with [Chapter 00 — The Engineering Challenges of Using LLM APIs in Production Agentic Systems](00-TheConcerns.md), which describes 42 ways in which an LLM API behaves differently from an ordinary software dependency. Chapters 01–10 then take those concerns one Part at a time and explain what you can do about each of them.

## The one idea behind every chapter

Treat the LLM as an **unreliable, non-deterministic component that proposes actions**, and keep **deterministic code in charge of committing them**.

Correctness, idempotency, budgets, permissions, and state live in your architecture, not in the model. The model is excellent at interpretation, planning, and language. It is not a transaction system, a permission system, or a source of truth.

## Two kinds of concerns, two kinds of answers

Some concerns are under your application's control. Those can usually be **solved by design**: a well-built prompt layout, idempotency keys, typed state, and budgets make whole categories of failure disappear.

Others are controlled by the provider: batching numerics, routing, hardware, model updates, and outages. Those cannot be solved from the outside. They can only be **contained**:

1. **Detect** them, through evaluation, monitoring, and logging.
2. **Limit** their blast radius, through validation, budgets, and isolation.
3. **Recover** from them, through retries, fallbacks, and durable state.

Where a mitigation leaves part of a concern unsolved, a short *What this does not solve* note says so. Every chapter also ends with a summary table that marks each mitigation as one that solves, contains, reduces, or only detects its concern. Together, they show which kind of answer you are looking at.

## Chapters

| # | Chapter | Concerns covered |
| --- | --- | --- |
| 00 | [The Concerns](00-TheConcerns.md) | All 42 concerns, Parts I–XII |
| 01 | [Behavioral Consistency](01-BehavioralConsistency.md) | Part I, Sections 1–5 |
| 02 | [Caching and Prompt Layout](02-CachingAndPromptLayout.md) | Part II, Sections 6–9 |
| 03 | [Latency and Scheduling](03-LatencyAndScheduling.md) | Part III, Sections 10–13 |
| 04 | [Reliable Execution](04-ReliableExecution.md) | Part IV, Sections 14–19 |
| 05 | [Context and Tokens](05-ContextAndTokens.md) | Part V, Sections 20–24 |
| 06 | [Tools and Structured Output](06-ToolsAndStructuredOutput.md) | Part VI, Sections 25–27 |
| 07 | [Provider Resilience](07-ProviderResilience.md) | Part VII, Sections 28–30 |
| 08 | [Agent Orchestration](08-AgentOrchestration.md) | Part VIII, Sections 31–36 |
| 09 | [Cost Control](09-CostControl.md) | Part IX, Sections 37–39 |
| 10 | [Security and Privacy](10-SecurityAndPrivacy.md) | Part X, Sections 40–42 |

## A note on the code examples

The examples are written in Python against a small, generic client interface rather than any specific provider SDK:

```python
response = llm.generate(
    model="model-x-2026-01-15",
    system="...",
    messages=[...],
    tools=[...],
    max_tokens=1024,
)

response.content       # text and tool calls
response.stop_reason   # why generation ended
response.usage         # token counts, including cache reads and writes
```

Every major provider SDK has an equivalent for each of these fields. The examples are kept short so the idea stays visible. Production versions need logging, configuration, and error handling around them.

Provider features and limits, such as cache rules, rate-limit headers, and pricing, change over time. Where a mitigation depends on one, confirm the details in your provider's current documentation.

## Suggested reading order

Chapters 04 (Reliable Execution) and 06 (Tools and Structured Output) contain the mitigations that prevent the most expensive real-world mistakes: duplicate transactions and unchecked model decisions. Read them first if you are about to ship, after the matching Parts IV and VI of Chapter 00. Otherwise, start with Chapter 00 and read the chapters in order, or read each mitigation chapter right after the Part of Chapter 00 it addresses.
