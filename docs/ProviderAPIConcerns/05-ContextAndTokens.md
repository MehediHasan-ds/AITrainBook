# Chapter 05 — Context and Tokens

*Mitigations for Part V of Chapter 00: long-context degradation, context competition, serialization, tokenizer differences, and context and output limits (Sections 20–24).*

The context window is the model's entire view of the world. Whatever is in it shapes the next decision; whatever is not, does not exist for the model. Part V showed that more context is not automatically better: quality degrades with length, agents compete for attention, and limits are enforced in ways that can silently cut off information.

The discipline that addresses this is often called **context engineering**: deliberately deciding what each model call sees, in what form, and in what order.

---

## 1. Give each agent only the context it needs

**Addresses:** Sections 20, 21

The most effective defense against long-context degradation is not to create long contexts in the first place.

### Isolate sub-agent contexts

Instead of one shared, ever-growing conversation, give each agent its own focused context and pass **results**, not transcripts:

```text
Shared-context design (fragile)
──────────────────────────────
Research agent ──┐
Analysis agent ──┼──→  one 80,000-token conversation seen by everyone
Execution agent ─┘

Isolated-context design (robust)
──────────────────────────────
Research agent  [own context: task + search results]
      │ returns: structured findings (800 tokens)
      ▼
Analysis agent  [own context: task + findings]
      │ returns: structured analysis (400 tokens)
      ▼
Execution agent [own context: task + analysis + tools]
```

Each agent sees a short, relevant context. Research noise such as raw search results, failed queries, and dead ends stays inside the research agent and never distracts the execution agent.

### Pass structured results between agents

When one agent hands work to another, use a defined structure rather than free text. It forces the sending agent to separate facts from speculation and keeps the hand-off small:

```json
{
  "findings": [
    {"fact": "Q3 revenue was $12.4M", "source": "10-Q filing, p. 4", "confidence": "high"}
  ],
  "open_questions": ["Q4 guidance not yet published"],
  "excluded": ["Analyst estimates (unverified)"]
}
```

Chapter 08 extends this idea to state shared between agents.

---

## 2. Retrieve instead of including everything

**Addresses:** Section 20

When a task involves large documents or knowledge bases, do not place everything in the context. Retrieve the relevant parts:

- **Chunk and search:** split documents into sections, then retrieve only the sections relevant to the current question (retrieval-augmented generation).
- **Let the agent fetch:** give the agent a tool such as `read_section(doc_id, section)` so it pulls in details on demand instead of receiving everything up front.
- **Summarize tool outputs before they enter the context.** A 20,000-token API response rarely needs to be seen in full. Extract the fields that matter.

```python
def compact_tool_result(raw_result, max_chars=4000):
    if len(raw_result) <= max_chars:
        return raw_result
    # Keep the structure-relevant parts; store the full result for later reference
    ref = blob_store.save(raw_result)
    return f"{raw_result[:max_chars]}\n...[truncated; full result stored as {ref}]"
```

Truncation like this must be **visible to the model**. A note that the output was cut, and where the rest lives, lets the agent ask for more. Silent truncation leaves it reasoning from data it does not know is incomplete.

---

## 3. Place critical information where it is used best

**Addresses:** Section 20 (lost in the middle)

Models use information at the beginning and end of a context more reliably than information in the middle. Use that:

- **Put critical rules in the system prompt**, at the very beginning.
- **Restate the key constraint near the end** for long contexts, close to the current request. For example: "Remember: never approve refunds above $500 without escalation."
- **Put the current task last**, after the supporting material, so it is the most recent thing the model reads.
- **Keep instructions out of the middle of retrieved documents.** If something matters, lift it out of the document and state it explicitly.

Restating a rule near the end does not conflict with prompt caching (Chapter 02): the restatement belongs to the dynamic tail of the prompt, after the cached prefix.

---

## 4. Compact long conversations deliberately

**Addresses:** Sections 20, 21

Long-running agents eventually accumulate more history than is useful. **Compaction** replaces older history with a summary while keeping recent turns verbatim:

```python
COMPACT_THRESHOLD = 60_000   # tokens
KEEP_RECENT_TURNS = 10

def maybe_compact(conversation):
    if count_tokens(conversation) < COMPACT_THRESHOLD:
        return conversation

    cut = find_safe_cut(conversation, keep_at_least=KEEP_RECENT_TURNS)
    if cut == 0:
        return conversation               # no safe place to cut; nothing to compact

    old, recent = conversation[:cut], conversation[cut:]
    summary = summarize(
        old,
        instructions=(
            "Preserve: decisions made, facts confirmed, constraints given by the user, "
            "open tasks, and identifiers (IDs, amounts, dates). Omit: exploration that "
            "led nowhere, raw tool output, pleasantries."
        ),
    )
    summary_turns = [
        {"role": "user", "content": f"[Summary of earlier conversation]\n{summary}"},
        {"role": "assistant", "content": "Understood. I will continue from this summary."},
    ]
    return summary_turns + recent

def find_safe_cut(conversation, keep_at_least):
    # Move the cut earlier until the kept part starts with a plain user message,
    # never with a tool result separated from the tool call it answers.
    cut = max(len(conversation) - keep_at_least, 0)
    while cut > 0 and not is_plain_user_message(conversation[cut]):
        cut -= 1
    return cut
```

The cut point needs care. Most APIs reject a conversation in which a tool result appears without the tool call that requested it, so the cut must never fall between the two. `find_safe_cut` moves the cut back to the start of a user turn instead. Many APIs also expect user and assistant messages to alternate. The summary is therefore followed by a short assistant acknowledgement, so the kept turns, which begin with a user message, continue the alternation correctly.

Guidelines:

- **Compact at thresholds, not every turn**, so prompt caching keeps working between compactions (Chapter 02).
- **Tell the summarizer what to preserve.** Identifiers, amounts, and user constraints are exactly what generic summaries lose.
- **Keep the original history in storage.** Compaction is lossy. Keep the full record for audit and debugging, even if the model no longer sees it.
- **Store key facts outside the conversation.** Facts that must never be lost, such as the customer ID or the approved budget, belong in structured state (Chapter 08) that is inserted into every call, not in history that may be summarized away.

**What this does not solve:** every summary loses information. Compaction trades completeness for focus, and the trade must be tested with evals.

---

## 5. Count tokens with the right tokenizer

**Addresses:** Section 23

Token counts drive cost, rate limits, and context limits, and they differ between model families. Estimate them correctly:

- **Use the provider's token-counting endpoint or official tokenizer** for the exact model you call.
- **Do not reuse another model's tokenizer** or a "characters divided by four" rule for anything that matters. The error can be large, especially for non-English text, code, and JSON.
- **Re-measure when you change models.** A prompt budget that worked on one model may exceed the limit on another.
- **Use the real counts in responses.** The usage data of each response is the authoritative number. Use it for cost tracking (Chapter 09) and to calibrate your estimates.

Leave a safety margin, perhaps 10–15%, below the context limit. That covers estimation error and the tokens added by the chat template (Section 22).

---

## 6. Never let truncation be silent

**Addresses:** Section 24

### Check input size before sending

```python
def build_request(system, messages, tools, max_output):
    input_tokens = count_tokens(system, messages, tools)
    limit = CONTEXT_LIMIT[MODEL]
    if input_tokens + max_output > limit * 0.9:
        raise ContextTooLarge(input_tokens, limit)   # compact or retrieve less, then retry
    return {"system": system, "messages": messages, "tools": tools, "max_tokens": max_output}
```

If a gateway, proxy, or self-hosted server in your stack truncates input automatically, disable that behavior or put a check like this in front of it. A loud error is always better than a quietly missing system prompt.

### Always check the stop reason

Every response must be classified before it is used:

```python
def handle_response(response):
    match response.stop_reason:
        case "end_turn":
            return response                       # complete answer
        case "tool_use":
            return run_tools(response)            # complete tool request (Chapter 04)
        case "max_tokens":
            raise OutputTruncated(response)       # incomplete: do not parse or act on it
        case "refusal" | "content_filter":
            return handle_refusal(response)       # route to fallback or human
        case _:
            raise UnexpectedStopReason(response.stop_reason)
```

The exact stop-reason names vary between providers. Map them once, in your client wrapper.

### Size `max_tokens` with headroom

- For structured output, set `max_tokens` comfortably above the largest expected output. A truncated JSON object is useless.
- For reasoning models, remember that reasoning tokens usually count against the same limit (Section 38). Set the budget to cover reasoning *and* answer, or use the provider's separate reasoning-budget control where available.
- Monitor how often responses end with `max_tokens`. A rising rate means outputs are growing, often after a model or prompt change.

---

## 7. Test with the real serialization

**Addresses:** Section 22 (serialization differences)

You rarely control how messages are rendered into tokens, but you can avoid depending on details that are not guaranteed:

- **Do not rely on exact formatting tricks** such as special delimiters or role-boundary hacks that work with one chat template and break with another.
- **Keep tool descriptions clear and self-contained**, since each provider renders them into the prompt differently.
- **Re-run the full eval suite when changing provider or model family** (Chapter 01), even if the API looks identical (Chapter 07).

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Long-context degradation (20) | Isolated contexts; retrieval; strategic placement | Reduces |
| Context competition (21) | Per-agent contexts; structured hand-offs | Solves |
| Serialization differences (22) | Template-independent prompts; evals on migration | Contains |
| Tokenizer differences (23) | Provider tokenizer; usage-based calibration; margins | Solves |
| Truncation and stop reasons (24) | Pre-send size checks; stop-reason handling; headroom | Solves |

Treat the context window as a scarce, carefully curated resource, not a container to fill. The best-performing agents are usually those that see the least, as long as what they see is exactly what they need.
