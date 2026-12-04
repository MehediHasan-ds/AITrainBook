# AI TrainBook

**A practical, open book on building, deploying, and running AI systems in production.**

Most material on AI engineering stops at the demo: a model call that works, an agent that completes a task once. Production is different. Models behave inconsistently, inference infrastructure is shared and opaque, networks fail at the worst moment, agents compound each other's mistakes, and costs vary from one request to the next.

This book is about that gap. Each topic starts with the concerns, explained from first principles, and then works through what an engineer can actually do about them.

## Topics

### [Provider API Concerns](ProviderAPIConcerns/README.md)

Why an LLM API is not an ordinary dependency. Chapter 00 explains 42 concerns, from non-deterministic output and KV caching to duplicate tool execution and prompt injection. Chapters 01 to 10 cover the mitigations: evaluation suites, prompt layout, latency budgets, idempotency, context engineering, tool validation, provider fallbacks, agent orchestration, cost control, and security.

### [My Used Agent Skills](MyUsedAgentSkills/README.md)

The agent skills I use in daily work with AI automation tools, what each one does, and how I use them: task first, selectively, and with my own judgment in control.

## Who this book is for

Engineers in every AI role: application developers building their first agents, backend and platform engineers running AI services, and technical leads deciding how AI fits into their systems. The chapters assume general software engineering knowledge, not machine learning expertise.

## Join in

Every page has a comment box at the bottom. Questions, corrections, and disagreements are all welcome. To suggest a topic or contribute a chapter, see [Contributing](contributing.md).
