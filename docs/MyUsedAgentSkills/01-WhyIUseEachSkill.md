# Chapter 01 — Why I Use Each Skill

*What each skill in Chapter 00 does, and the tasks where I bring it in, with the part I keep for myself.*

A general-purpose coding agent knows a little about everything. A skill gives it the focused, opinionated knowledge of a specialist: a fixed procedure, a vocabulary, and a set of rules for one kind of task. Used well, a skill makes work faster and more consistent. Used blindly, it hands decisions to a procedure that does not know your system.

## How I use skills

I follow five principles, and every use case in this chapter is written with them in mind:

1. **Start with the task, not the skill.** I first decide what I want to accomplish. Only then do I ask whether a skill would help.
2. **Use skills selectively.** I activate a skill only when its expertise or workflow adds value to the current task, not by default.
3. **Give clear instructions.** I tell the agent what outcome I expect and which part the skill should help with, rather than letting it take over the whole task.
4. **Stay in control.** I review important decisions, assumptions, and changes instead of accepting the skill's output as it is.
5. **Build my own judgment.** Skills improve my speed and consistency. They do not replace critical thinking or everyday problem-solving.

## How to read each entry

- **What it does:** the skill's purpose, in short.
- **Why I use it:** the tasks where I bring the skill in. Each use case names the task, the specific part the skill helps with, and the part I keep under my own control.

---

## 1. Software Architecture & Engineering

### codebase-design

**What it does:** Provides a shared vocabulary for designing *deep modules*: modules with simple interfaces hiding substantial functionality. It helps decide where the boundaries between modules belong and how to make code easier to test and easier for AI agents to navigate.

**Why I use it:**

1. **Testing a component that wraps LLM calls.** I decide where the boundary between "model proposes" and "code executes" should be. The skill helps me check that the seam is clean enough to test the execution layer with recorded model outputs. I review the final interface myself.
2. **Reviewing a module I designed that feels too shallow.** I bring the skill in to check it against the deep-module criteria and to name what is leaking through the interface. Whether to restructure, and how, remains my call.

### improve-codebase-architecture

**What it does:** Explores an existing codebase to find architectural improvement opportunities, especially shallow modules that can be deepened and tangled areas that hurt testability.

**Why I use it:**

1. **Hardening a prototype before production.** I already know the prototype calls the model directly from request handlers. The skill sweeps the codebase and lists every such place, which is faster and more complete than searching by hand. I decide the target structure.
2. **Planning a refactor in a large codebase.** The skill produces a candidate list of structural problems. I filter and prioritize it against product deadlines and risk, and I discard suggestions that do not fit the system's direction.
3. **Choosing where to add tests first.** The skill points out where logic is tangled with I/O. I use that as input when deciding where test coverage gives the most confidence.

### domain-modeling

**What it does:** Builds and sharpens a project's domain model: the terminology of the business domain, kept in a glossary, and the key design decisions, recorded as Architecture Decision Records (ADRs).

**Why I use it:**

1. **Checking terminology consistency.** After I define the key business terms, the skill checks prompts, code, and schemas for places where the same concept has different names. This catches the kind of drift between agents described in ProviderAPIConcerns Chapter 00, Section 33. I resolve each conflict myself.
2. **Writing up a decision I have already made.** I make the architecture decision. The skill drafts the ADR in a consistent format, and I edit the reasoning until it states exactly why the decision was made.
3. **Turning an agreed domain model into types.** Once the model is settled, the skill helps draft the enums and schemas that agents pass to each other. I review every status value, because those values decide what agents are allowed to do.

### diagnosing-bugs

**What it does:** Runs a disciplined diagnosis loop for hard bugs and performance regressions: reproduce, form hypotheses, test them one at a time, and confirm the root cause before fixing.

**Why I use it:**

1. **An intermittent failure in an agent workflow.** When I cannot tell whether a failure comes from model variation, a race condition, or a provider issue, the skill keeps the investigation disciplined: one hypothesis at a time. I judge which hypotheses are plausible for this system.
2. **A latency or cost regression after a deployment.** The skill structures the search through the likely causes: a prompt change, a broken prompt cache, a model update, or traffic. I check its evidence before accepting any conclusion.
3. **A concurrency bug that needs a reproduction.** The skill helps build a test that reproduces the failure reliably. The fix itself, and whether it addresses the real cause, I verify myself.

### grill-me and grilling

**What they do:** Both make the agent interview me relentlessly about a plan or design, question by question, until every branch of the decision has been examined and we share the same understanding.

**Why I use them:**

1. **Stress-testing a design I have drafted.** I write the design first. The skill then questions it on failure modes: timeouts, duplicate tool calls, outages, budget limits. The answers, and any changes to the design, are mine.
2. **Preparing a specification for an agent to implement.** Being questioned exposes the requirements I left implicit, which an implementing agent would otherwise fill in with guesses. I decide which gaps matter and write the answers into the specification.

### research

**What it does:** Investigates a question against high-trust primary sources, such as official documentation and specifications, and records the findings as a Markdown file in the repository.

**Why I use it:**

1. **Verifying provider-specific facts** such as rate-limit behavior, prompt-cache rules, data retention terms, or streaming event formats, which change often and are easy to remember wrongly.
2. **Building a permanent knowledge base in the repository**, so research done once is reused by the whole team and by future agent sessions.
3. **Grounding documentation like this TrainBook** in primary sources rather than memory.

### git-guardrails-claude-code

**What it does:** Sets up hooks in Claude Code that block dangerous git commands, such as force pushes, hard resets, `git clean`, and forced branch deletion, before they run.

**Why I use it:**

1. **Letting an agent work on a longer task in my repository.** Before giving an agent more autonomy, I use the skill to set up hooks that block irreversible git commands. I review the blocked-command list and adjust it to my workflow.
2. **Setting up a new machine or project.** The skill installs the same guardrails consistently, so safety does not depend on remembering to configure it. I check the resulting configuration before relying on it.

### requesting-code-review

**What it does:** Guides the agent to request and run a review of completed work before it is merged, checking that the change meets its requirements.

**Why I use it:**

1. **Finishing a task that an agent implemented.** I bring the skill in to review the change against the original requirements. Its findings are input to my own review, not a replacement for it.
2. **Checking that the right problem was solved.** I state the requirements explicitly, and the skill checks the change against each one. I decide which findings need a fix.
3. **Small changes I might otherwise merge without review.** The skill gives a quick, consistent check where skipping review is most tempting. I still read the diff myself before merging.

---

## 2. Frontend, UI/UX & Design

### frontend-design

**What it does:** Guides the agent toward distinctive, intentional visual design: a clear aesthetic direction, deliberate typography, and layouts that do not look like generic templates.

**Why I use it:**

1. **Building an interface for an AI product**, such as a chat view or an agent dashboard. I decide what states the interface must show, such as running, waiting for approval, or failed. The skill helps turn that into a well-designed layout, which I review against how the product actually works.
2. **Building an internal tool quickly.** I define the workflows and data. The skill raises the design quality above a default template without me spending time on visual details. I check usability with the people who will use it.

### high-end-visual-design

**What it does:** Teaches the agent the details that make a website feel premium: specific font choices, spacing, shadows, card structures, and animations, and blocks common defaults that make AI-generated designs look cheap.

**Why I use it:**

1. **Polishing a landing page I have already structured.** I decide the content and the message. The skill helps with visual refinement: typography, spacing, and detail. I review the result against the brand.
2. **Preparing a demo interface for a client presentation.** The skill helps the interface look finished in limited time. I make sure the polish does not hide what the product actually does.

### figma

**What it does:** Imports Figma content into a HyperFrames video composition: rendered assets, brand tokens, components, and animation, so a design can become motion graphics.

**Why I use it:**

1. **Creating a product video from existing designs.** I plan the story and the shots. The skill brings the Figma assets into the composition, so I do not rebuild them by hand. I review every scene.
2. **Producing several social formats from one design.** The skill handles the import for each format. I check that layout and text still work at each size.
3. **Reusing animation already defined in Figma.** The skill carries it into the composition. I adjust timing and transitions to fit the video.

### ios-design

**What it does:** Designs and reviews iPhone app interfaces in SwiftUI, UIKit, or React Native, following Apple's Human Interface Guidelines: navigation, typography, forms, keyboard and safe-area layout, and accessibility.

**Why I use it:**

1. **Building a mobile client for an AI product.** I define the screens and the interaction. The skill helps with platform details such as keyboard handling, safe areas, and streaming long responses. I test the result on real devices.
2. **Reviewing a screen against Apple's guidelines** before submission. The skill gives a checklist-driven review. I decide which deviations are intentional.
3. **Checking accessibility**: Dynamic Type, VoiceOver labels, and contrast. The skill finds issues quickly. I verify the fixes with the accessibility tools myself.

### vercel-react-best-practices

**What it does:** Applies Vercel Engineering's performance guidelines for React and Next.js: rendering patterns, data fetching, and bundle size.

**Why I use it:**

1. **Implementing a streaming LLM response in React.** I design the component. The skill helps avoid re-rendering the whole page on every token. I measure the result in the browser.
2. **Reducing load time on a slow page.** The skill identifies likely causes, such as data-fetching waterfalls and large bundles. I confirm them with profiling before changing code.
3. **Reviewing React code an agent wrote.** The skill catches common performance mistakes. I review the suggested changes before accepting them.

### playwright-best-practices

**What it does:** Covers writing reliable Playwright tests: end-to-end, component, API, visual, and accessibility tests, along with fixing flaky tests and setting up CI.

**Why I use it:**

1. **Testing an AI feature with variable output.** I decide what behavior must be guaranteed. The skill helps write tests that check structure instead of exact text and mock the model API for deterministic runs. I review that the tests check the right things.
2. **Testing a streaming interface.** I list the states that matter: partial responses, cancellation, and errors partway through a stream. The skill helps write reliable tests for each. I verify that each test can actually fail.
3. **Fixing a flaky test in CI.** The skill helps find the usual causes, such as timing, shared state, and unstable selectors. I confirm the root cause before accepting a fix.
4. **Adding accessibility and visual checks to CI.** The skill helps set them up. I decide the thresholds and which differences count as failures.

---

## 3. Backend, Database & Performance

### performance-optimization

**What it does:** Finds and fixes frame-rate problems in games built with Godot, Unity, Unreal, or Roblox, by measuring first: CPU-bound versus GPU-bound, then the biggest fix, such as draw calls, object pooling, or garbage-collection spikes.

**Why I use it:**

1. **Investigating a low frame rate.** The skill makes sure the work starts with measurement: CPU-bound or GPU-bound. I interpret the profiler data and choose what to optimize.
2. **Tracking down stutter.** The skill helps find garbage-collection spikes and first-use hitches that averages hide. I decide which fixes are worth their complexity.
3. **Reducing draw calls and object churn.** The skill suggests batching and pooling options. I check the effect in the profiler before keeping a change.

### supabase-postgres-best-practices

**What it does:** Supabase's best practices for PostgreSQL: schema design, migrations, Row Level Security policies, indexes, functions, queues, vector search, and diagnosing slow queries.

**Why I use it:**

1. **Writing Row Level Security policies for multi-tenant data.** I define who may see what. The skill helps write the policies and the tests that verify them. I review every policy, because a mistake here exposes customer data.
2. **Adding vector search for retrieval.** I decide what is embedded and how it is queried. The skill helps with index choice and query patterns. I check retrieval quality and performance myself.
3. **Setting up a job queue or scheduled task in Postgres.** I design the workflow. The skill helps implement it correctly with the database's queue and scheduling extensions. I review failure handling and retries.
4. **Writing a migration for a live database.** The skill helps catch locking and compatibility issues. I review and approve every migration before it runs.

### postgresql-optimization

**What it does:** Focuses on features specific to PostgreSQL: JSONB, arrays, custom and range types, full-text search, window functions, and extensions.

**Why I use it:**

1. **Storing agent traces in JSONB.** I decide what to store and how it will be queried. The skill helps design the indexes. I verify them with real queries.
2. **Combining full-text and vector search.** I define what good results look like. The skill helps write the hybrid query. I evaluate the results on real examples.
3. **Writing analytics queries**, such as cost percentiles per task or latency trends per model. The skill helps with window functions. I check the numbers against known data.

### sql-optimization

**What it does:** General SQL performance tuning across databases: reading execution plans, indexing strategies, pagination, and batch operations.

**Why I use it:**

1. **Investigating a slow query.** The skill helps read the execution plan and suggests indexes. I decide which index to add, considering its write cost.
2. **Replacing offset pagination on a large table.** The skill helps implement keyset pagination. I test it on production-sized data.

### redis-core

**What it does:** Guides Redis data modeling: choosing the right data structure (strings, hashes, lists, sets, sorted sets, JSON, streams, vector sets) and consistent key naming.

**Why I use it:**

1. **Implementing a shared rate limiter for LLM API calls.** I set the limits and the behavior at the limit. The skill helps choose the data structure and key design. I test the limiter under concurrent load.
2. **Storing idempotency records.** I define what makes two operations the same. The skill helps model the records and their expiry. I review the edge cases around crashes and retries.
3. **Adding a response cache.** I decide what may be cached, and that keys must be separated per tenant. The skill helps with key naming and data structures.
4. **Building an event stream between services.** I design the events. The skill helps use Redis Streams correctly. I review consumer failure handling.

### python-performance-optimization

**What it does:** Profiles and optimizes Python code with tools such as cProfile and memory profilers, and applies Python performance best practices.

**Why I use it:**

1. **Finding why a service is slow.** The skill helps set up profiling that separates time spent waiting on model APIs from time spent in my own code. I interpret the results.
2. **Fixing async code that runs sequentially by accident.** The skill helps find blocking calls inside async code. I verify the improvement under realistic load.
3. **Reducing memory use in a data pipeline.** The skill helps profile memory. I choose between the possible fixes.

---

## 4. Security & Code Quality

### security-best-practices

**What it does:** Performs security reviews and gives secure-by-default guidance for Python, JavaScript/TypeScript, and Go, using best practices specific to each language and framework.

**Why I use it:**

1. **Reviewing code that executes model tool calls.** The skill checks the code against known vulnerability patterns. I assess each finding against how the system is actually used.
2. **Checking that secrets are handled safely.** The skill scans for API keys reaching client code, logs, or prompts. I fix the issues and confirm they are gone.
3. **Hardening an endpoint that receives LLM output.** The skill points out injection, request-forgery, and deserialization risks. I decide on the mitigations.

`diagnosing-bugs`, `requesting-code-review`, and `git-guardrails-claude-code` also belong to code quality. They are described in Section 1.

---

## 5. SEO, GEO & Digital Marketing

### ai-seo

**What it does:** Optimizes content to be cited and recommended in AI-generated answers from tools such as ChatGPT, Perplexity, and Google's AI Overviews, often called Answer Engine Optimization (AEO) or Generative Engine Optimization (GEO).

**Why I use it:**

1. **Understanding why a competitor is cited instead of my content.** The skill helps analyze the difference. I decide what to change.
2. **Restructuring a product or documentation page.** The skill suggests a structure that AI tools can quote accurately. I keep the content accurate and in my own voice.

### blog-geo

**What it does:** Audits a single blog post for AI-citation readiness, covering self-contained passages, sources, entity clarity, structure, and crawler access, and scores it with a heuristic from 0 to 100.

**Why I use it:**

1. **Auditing a technical article before publishing.** The skill checks whether each section can be quoted on its own. I decide which suggestions improve the article for human readers too.
2. **Checking that claims are sourced.** The skill flags unsourced statements. I add the sources myself.
3. **Checking crawler access.** The skill verifies that AI crawlers are not blocked. I decide which crawlers to allow.
4. **Comparing two drafts.** The skill scores both. I treat the score as one input, not the decision.

### seo-aeo-best-practices

**What it does:** Covers SEO and AEO implementation: metadata, Open Graph tags, sitemaps, robots.txt, hreflang, JSON-LD structured data, and content quality signals (E-E-A-T).

**Why I use it:**

1. **Adding structured data to a site.** The skill helps write correct JSON-LD. I make sure it describes the page truthfully.
2. **Setting up SEO in a Next.js project.** The skill helps generate metadata, sitemaps, and canonical URLs. I review the output.
3. **Auditing a site before launch.** The skill finds missing or broken technical SEO. I prioritize the fixes.

---

## 6. AI Agent & Developer Productivity

### caveman

**What it does:** Switches the agent to a terse style: the answer first, no filler, with every technical fact kept.

**Why I use it:**

1. **A long working session.** Short answers keep the context small and the session fast. I switch back to normal mode whenever I need a full explanation.
2. **Quick lookups and debugging loops**, where only the answer matters and explanations would slow me down.

### caveman-review

**What it does:** Produces compressed code reviews: one line per finding, with its location, the problem, and the fix.

**Why I use it:**

1. **Reviewing a large diff.** One line per finding is quick to scan. I read the code for every finding I act on.
2. **Checking my own changes before committing.** The skill gives a fast second look. My own review still comes first.
3. **Re-checking after a round of fixes.** A cheap, repeated review confirms that the fixes landed. I decide when the change is done.

### find-skills

**What it does:** Helps discover and install agent skills when a task might be covered by an existing skill.

**Why I use it:**

1. **Checking whether a skill exists for a task I have already defined.** I look for an existing skill before writing long custom instructions. I read a skill's instructions before installing it.
2. **Starting work in an unfamiliar area.** The skill shows what specialist help exists. I judge whether any of it is worth adding to my workflow.
