# Chapter 06 — Tools and Structured Output

*Mitigations for Part VI of Chapter 00: tool calls as model-generated proposals, valid-but-incorrect structured output, and tool-selection variability (Sections 25–27).*

Tools are where an agent stops talking and starts acting. They are also where a model's mistakes turn into real-world consequences.

The central idea of this chapter: **a tool call is an untrusted request, the same as a request from an anonymous user on the internet.** It may be well-formed, plausible, and wrong. Everything that would protect your system from a malicious or careless user must also protect it from the model.

---

## 1. Design tools that are hard to misuse

**Addresses:** Sections 25, 27

The best validation is a tool that cannot express a bad action in the first place.

### Narrow tools instead of general ones

```text
Too general                              Narrow and safe
───────────────────────────────          ─────────────────────────────────────
transfer_money(from, to, amount)         refund_order(order_id)
run_sql(query)                           get_customer_orders(customer_id)
send_email(to, subject, body)            send_order_confirmation(order_id)
http_request(url, method, body)          lookup_shipping_status(tracking_id)
```

With `refund_order(order_id)`, the model chooses *which* order to refund. The amount, the account, and the payment method come from your database, not from model output. A whole category of errors, such as a wrong amount or a wrong account, becomes impossible.

### Constrain arguments with types and enums

```json
{
  "name": "update_ticket",
  "description": "Change the status of a support ticket.",
  "input_schema": {
    "type": "object",
    "properties": {
      "ticket_id": {"type": "string", "pattern": "^T-[0-9]{6}$"},
      "status": {"type": "string", "enum": ["open", "waiting_on_customer", "resolved"]},
      "note": {"type": "string", "maxLength": 500}
    },
    "required": ["ticket_id", "status"],
    "additionalProperties": false
  }
}
```

Enums replace free text wherever the set of valid values is known. Patterns catch malformed identifiers. `additionalProperties: false` rejects invented fields.

### Write descriptions that guide selection

Much tool-selection variability (Section 27) comes from tools that overlap or are vaguely described. Make each description say **when to use the tool and when not to**:

```text
search_database: Search internal customer and order records. Use for any question
about a specific customer, order, or invoice. Do NOT use for public company
information; use search_web for that.
```

Then remove overlap where possible. Two tools that do almost the same thing guarantee inconsistent choices between them.

### Keep the tool set small

Every additional tool is another option the model can choose wrongly. Give each agent only the tools its role needs. A research agent does not need `refund_order`.

---

## 2. Validate every tool call in layers

**Addresses:** Sections 25, 26

Validate each tool call before execution, in increasing order of depth. The example below validates the `refund_order` tool from Section 1. Layers 1 and 2 are the same for every tool. Layers 3 to 5 hold the ownership checks and business rules that belong to this particular tool, and every tool needs its own version of them:

```python
def validate_tool_call(call, context):
    # Layer 1: Does the tool exist, and is this agent allowed to use it?
    if call.name not in context.agent.allowed_tools:
        return reject("Tool not available to this agent")

    # Layer 2: Do the arguments match the schema?
    errors = schema_validate(call.arguments, TOOLS[call.name].schema)
    if errors:
        return reject(f"Invalid arguments: {errors}")

    # Layer 3: Do referenced entities exist, and does the user own them?
    order = db.get_order(call.arguments["order_id"])
    if order is None or order.customer_id != context.user.customer_id:
        return reject("Order not found for this customer")

    # Layer 4: Do business rules allow it?
    if order.refunded:
        return reject("Order already refunded")
    if order.days_since_purchase > 30:
        return reject("Outside the 30-day refund window")

    # Layer 5: Does it need human approval?
    if order.total > 500:
        return require_approval(call, reason="Refund above $500")

    return accept()
```

Layers 3 and 4 are where **semantic correctness** (Section 26) is enforced. Schema validation confirms the shape of the request. Only these checks confirm that it is *right*.

Note the ownership check in layer 3. The model may have been manipulated, for example by prompt injection (Chapter 10), into referencing another customer's order. Authorization must be checked against the **authenticated user**, never against anything the model claims.

---

## 3. Use strict structured outputs, and know their limits

**Addresses:** Section 26

When the output is consumed by code, request the strongest structure the provider offers:

| Approach | Guarantees |
| --- | --- |
| Instructions in the prompt ("respond in JSON") | Nothing |
| JSON mode | Valid JSON syntax |
| Strict structured outputs / strict tool schemas | Output conforms to your schema |

Use strict mode wherever available, but still handle the cases it does not cover:

- **Truncation:** if `stop_reason` is `max_tokens`, the output is incomplete regardless of mode (Chapter 05).
- **Refusals:** the model may decline instead of producing the schema.
- **Schema features not supported:** strict modes often support only a subset of JSON Schema. Check which keywords are enforced and which are ignored.

Always parse with a real schema library rather than trusting the structure, and treat a parse failure as a normal, handled event:

```python
from pydantic import BaseModel, Field, ValidationError

class RefundDecision(BaseModel):
    customer_id: str = Field(pattern=r"^C[0-9]+$")
    order_id: str
    recommend_refund: bool
    reason: str = Field(max_length=300)

try:
    decision = RefundDecision.model_validate_json(response.text)
except ValidationError as e:
    decision = None   # retry with the error message, or escalate
```

Notice the field name: `recommend_refund`, not `approved`. The model's output is a **recommendation**. Whether the refund is approved is decided by the business-rule layer above, not by a boolean the model wrote.

---

## 4. Feed errors back to the model

**Addresses:** Sections 25, 27

When validation rejects a tool call, tell the model why, in the tool result, and let it correct itself:

```python
result = validate_tool_call(call, context)
if result.rejected:
    tool_result = {
        "error": True,
        "message": result.reason,     # e.g. "Outside the 30-day refund window"
        "hint": "Explain the refund policy to the customer instead.",
    }
```

Models are often good at recovering from a clear, specific error message. Two rules keep this safe:

- **Cap correction attempts**, typically two or three per step. A model that fails repeatedly should escalate, not loop (Chapter 08).
- **Never relax validation because the model insists.** The error message informs the model; it is not a negotiation.

---

## 5. Gate irreversible actions

**Addresses:** Section 25

Classify every tool by the consequence of a wrong call:

| Class | Examples | Policy |
| --- | --- | --- |
| **Read-only** | Search, lookup, fetch | Execute automatically |
| **Reversible writes** | Draft email, update ticket status | Execute automatically, log, allow undo |
| **Irreversible or high-impact** | Payments, deletions, external messages, contracts | Require confirmation by a human or a strict policy |

For high-impact actions, separate **preparing** from **committing**:

```text
1. Agent calls prepare_refund(order_id)     → returns a pending action with a summary
2. A human (or a strict policy check) reviews the pending action
3. commit_refund(pending_id) runs only after approval
```

This pattern also gives you an audit trail: every committed action has a recorded proposal, a reviewer, and a reason.

---

## 6. Measure tool behavior in production

**Addresses:** Section 27

Tool selection drifts with model updates and prompt changes. Track it:

- **Tool-call distribution:** the share of each tool per task type. A sudden shift means behavior changed.
- **Validation rejection rate per tool:** a rising rate shows that the model misunderstands a tool or its arguments.
- **Correction success rate:** how often a rejected call is fixed on the next attempt.
- **Calls that should not happen:** for example a write tool called during a read-only question.

Add the interesting failures to your eval suite (Chapter 01), so each one is caught automatically next time.

---

## Summary

| Concern | Mitigation | Solves or contains? |
| --- | --- | --- |
| Tool calls are proposals (25) | Narrow tools; layered validation; approval gates | Solves |
| Valid but incorrect output (26) | Strict schemas plus business-rule validation | Solves for rule-checkable decisions |
| Selection and argument variability (27) | Clear, non-overlapping tools; enums; monitoring | Reduces |

The model is good at understanding *what the user wants*. Deterministic code is good at enforcing *what is allowed*. Tools are the boundary between the two, and the boundary must be designed so that the model can only propose, never impose.
