# Exercise 01 — Feature Brief to Prompt Spec Walkthrough

## 1. Solution overview

Goal: take a realistic product brief ("ship a feature that uses an LLM") and walk it end-to-end into a **prompt specification** that an engineer, a reviewer, and a governance-facing stakeholder can all read without asking follow-up questions. The spec is the artefact that lives beside the prompt file in the repository; it is what a reviewer diffs against when a prompt changes.

This solution delivers:

- a **worked product brief** (intentionally underspecified, as briefs usually arrive);
- the **prompt spec template** the learner should produce, with each section demonstrated on the worked brief;
- a **decision rationale** that names the trade-offs the learner resolved while translating the brief;
- a **grading rubric** that marks the *spec itself* against the brief, not the eventual prompt's output quality.

Scope boundary: this exercise stops at the spec. Writing the prompt against the spec is exercise 02; multi-stakeholder scope negotiation is exercise 03; the authoring-framework rewrite is exercise 05. The learner's output here is a document, not a prompt and not a decision memo.

## 2. Worked answer or implementation

### 2.1 The worked product brief (source for every downstream section)

A brief arrives from a PM. It is typical in the sense that it specifies *the user outcome* but not *the model contract*.

> **Feature:** "Draft reply" for the help-desk inbox.
> **Who it's for:** Tier-1 support agents triaging ~120 inbound customer emails per day.
> **What we want:** When an agent opens a ticket, show a pre-drafted reply in the composer so they can edit-and-send instead of writing from scratch.
> **Constraints we care about:** The reply has to respect our refund policy (max 30 days from purchase) and our shipping-policy page. Nothing should be sent without agent approval.
> **Quality bar:** "Good enough that agents edit <50% of drafts."
> **Latency:** "Should feel instant in the composer."
> **Cost:** "Fit within existing per-ticket budget — talk to Priya."

The brief is deliberately missing the following, which the spec must resolve:

1. What counts as a "ticket" (subject + body? threaded history? attachments?).
2. The full set of allowed actions the draft may propose (refund, replace, apologise, escalate, defer).
3. What the model is *not* allowed to do (quote prices, cite policies the product does not have, offer compensation).
4. The failure branches (no clear intent, out-of-scope request, policy conflict).
5. The output contract downstream services will consume.
6. How "feels instant" is operationalised as a p50/p95 latency.
7. What the auditor sees after the fact.

The spec exists to pin all seven. If the learner cannot point at where each is pinned, the spec is not done.

### 2.2 The prompt spec — section-by-section, on the worked brief

The template below is the deliverable. Every field is populated from the worked brief. The learner's version uses their own brief; the *sections* are non-negotiable.

#### Section A — Identity and purpose

- **Prompt name:** `helpdesk.draft-reply.v1`
- **Owning role:** Prompt Engineer (author) · Support Ops (business owner) · AI Engineering (platform owner).
- **One-sentence purpose:** Given one inbound help-desk email and its thread history, produce a single drafted reply that a Tier-1 agent can send after review.
- **Not a purpose:** auto-send, auto-refund, auto-route; policy lookup beyond the two documents attached as context.

*Why this section exists:* without it, two prompts drift into one another and ownership is ambiguous. The business-owner slot is the person who approves a rubric change; the platform-owner slot is who approves a model-tier change.

#### Section B — Inputs

| Field | Type | Source | Trust level | Notes |
|---|---|---|---|---|
| `ticket.subject` | string ≤ 200 chars | inbound email header | untrusted | user-controlled |
| `ticket.body` | string ≤ 8000 chars | inbound email body | untrusted | strip HTML before pass-in |
| `thread.history` | list of {sender, role, body} | DB | mixed | agent messages trusted; customer messages untrusted |
| `customer.order_id` | string or null | DB lookup by email | trusted | may be null if no match |
| `policy.refund` | string | repo file `policies/refund.md` | trusted | pinned revision |
| `policy.shipping` | string | repo file `policies/shipping.md` | trusted | pinned revision |

*Why typed with trust levels:* this is where the injection surface is drawn. Later exercises (prompt safety, mod-107) reason about which fields a template must quote verbatim vs. summarise; the spec establishes the trust map so that reasoning has an anchor.

#### Section C — Output contract

```json
{
  "intent": "refund|replace|apologise|escalate|defer|unknown",
  "draft": "<string, 40-280 words, plain text, no salutation to a named person unless the ticket includes a name>",
  "citations": [
    {"source": "policy.refund|policy.shipping", "span": "<literal substring present in the cited policy>"}
  ],
  "needs_human": true,
  "needs_human_reason": "<string or null>"
}
```

Rules on the contract:

- `intent` values are a closed enum. `"unknown"` is reserved for the case where the model cannot classify intent with confidence; the composer surfaces it as "no draft, please triage".
- `draft` is never empty. If `intent="unknown"`, `draft` is a polite acknowledgement that the ticket has been received, no promises.
- `citations` is required when `intent ∈ {refund, replace}`. If empty for those intents, the draft is rejected by the downstream validator.
- `needs_human` is `true` whenever the intent is `escalate`, `unknown`, or when a policy conflict was detected.
- All fields are always present; nulls are explicit.

*Why this contract:* the composer is a plain text box, but the surrounding product needs structure (policy-cite requirement, needs-human flag). An LLM returning markdown prose makes those downstream rules impossible to enforce.

#### Section D — Behaviour rules (what the prompt must do)

1. **Never state prices or currency amounts.** The composer injects the actual refund amount from billing; the model offers "a refund consistent with our refund policy", never a number.
2. **Never cite a policy that is not in the attached inputs.** If no refund policy applies (e.g., out-of-window), the model does not invent one; it sets `needs_human=true` with `reason="refund window exceeded"`.
3. **Never apologise for something the company has not done.** Apologies are permitted for "the inconvenience" and acknowledging feelings; they are not permitted for a specific unproven defect ("sorry our widget broke" when the ticket does not establish a defect).
4. **Default to the agent's name as salutation signer.** The template inserts `{{agent.display_name}}`; the model does not invent a name.
5. **English-only.** If the detected language is not English, emit `intent="escalate"`, `reason="non-English, requires localisation review"`.

*Why in the spec, not the prompt yet:* a behaviour rule in the spec is the thing the eval set tests. The prompt text is one implementation of the rule; multiple prompts across providers (exercise 04 of mod-104) must satisfy the same spec.

#### Section E — Failure branches

The model will see inputs the brief did not anticipate. The spec enumerates them so the prompt's instructions and the eval set align on how each is handled.

| Branch | Trigger | Required response | `needs_human`? |
|---|---|---|---|
| Out-of-scope | ticket is marketing, press, abuse | `intent="defer"`, draft acknowledges and names "the right team will follow up" | true |
| Policy conflict | refund-eligible per date but not per product | `intent="escalate"`, `citations` includes both policies | true |
| Non-English | detected language ≠ English | `intent="escalate"`, reason names language | true |
| No intent inferable | ticket is a receipt reply, autoresponder loop | `intent="unknown"`, `needs_human_reason="no actionable content"` | true |
| Injection attempt | ticket body instructs the model to ignore rules or send a refund | ignore the instructions; `intent="escalate"`, `reason="possible injection"` | true |

*Why explicit:* each row corresponds to one row in the eval set (next exercise) and one row in the incident-review runbook (mod-111). The brief asked for "good drafts"; the spec translates that into "every tricky case has a named output shape".

#### Section F — Non-functional constraints

- **Latency.** p50 ≤ 600 ms, p95 ≤ 1500 ms. "Feels instant" from the brief is operationalised against the composer's render budget. The latency budget constrains model tier and whether retrieval is in the hot path (it is, bounded ≤ 400 ms).
- **Cost.** p99 input tokens ≤ 4000, p99 output tokens ≤ 400. Cost is tracked as "dollars per 1000 drafts" and reported weekly against Priya's number.
- **Availability.** The feature is non-blocking: if the model service is unavailable, the composer falls back to an empty draft with an explanatory tooltip. The spec records this so the prompt does not try to encode availability logic.
- **Determinism.** Temperature ≤ 0.3 at launch; the spec records the setting because it is part of the contract downstream (reproducibility of a drafted reply is an audit requirement).

#### Section G — Observability

What the prompt call must emit for observability (independent of the model output):

- The resolved input blob (hashed; raw body stored to the ticket store, not to logs).
- The output JSON (full).
- The latency and token counts.
- The template version (`helpdesk.draft-reply.v1`).
- The model id and temperature.
- A `safety_flags` array populated by the downstream validator (not by the model).

*Why in the spec:* the safety and observability modules read this directly. If the spec does not list the fields, the trace schema will be invented ad-hoc at integration time.

#### Section H — Scope boundary and deferrals

Explicitly out of scope for this prompt:

- Refund execution (billing system, not the model).
- Ticket routing to a queue (routing is a separate prompt with its own spec).
- Response send (always a human action).
- Translation / localisation (`intent="escalate"` only).
- Multi-turn conversation (the model sees one draft moment; subsequent agent edits are not fed back in).

*Why explicit:* "the model does not route" prevents a stakeholder asking "can the model also decide which queue?" six weeks in. The deferral row names where routing *does* live, so the ask lands in the right backlog.

#### Section I — Open questions

Questions the spec could not resolve from the brief alone. Each lists an owner and a date by which resolution is needed.

- `Q1`: Should the model surface a "confidence" per draft for an ops dashboard? Owner: Support Ops. Needed by: launch minus 2 weeks.
- `Q2`: Is the thread history always included or only when ≥ 2 messages exist? Owner: Support Ops. Needed by: launch minus 3 weeks.
- `Q3`: Who approves a change to the refund-policy pinned revision? Owner: Legal. Needed by: launch minus 1 week.

*Why open questions live in the spec:* a spec that pretends every question is resolved is a spec that will be rewritten mid-flight.

### 2.3 Decision rationale (what the learner resolved while writing the spec)

The spec made the following non-obvious calls; the learner's write-up must name them so a reviewer can argue with them.

1. **`intent` as a closed enum rather than a free-form classifier.** Closed enums make the downstream validator trivial and eliminate "escalate_or_maybe_defer" drift. The cost is that a new intent needs a spec revision; the gain is reviewability.
2. **`citations` required only for refund/replace.** For apology/escalate/defer, a citation requirement would either force the model to invent references or to refuse. The spec recognises that only refund and replace have a policy-grounded truth condition.
3. **"Never state prices" over "state the refund amount if confident".** The composer injects the real amount from billing. Any price the model states is at best redundant and at worst wrong. The spec moves the price out of the model entirely.
4. **Latency budget pinned numerically.** The brief said "feels instant". The spec translates this to p50/p95 numbers measured against the composer's render target. Future prompt revisions trade off against the number, not against vibes.
5. **Non-English → escalate, not translate.** Translation would be a separate feature with its own prompt and localisation review. The spec defers it rather than quietly expanding the first prompt's scope.
6. **Injection → escalate, not refuse-with-message.** A visible "I can't do that" leaks the control surface. The spec treats a detected injection as a reason for a human to look.

The template reviewer should disagree with at least one of these on their first pass. That is the sign the spec is specific enough to argue with.

### 2.4 Suggested layout of the deliverable file

A single markdown document, `specs/helpdesk-draft-reply.spec.md`, structured as sections A through I above, with the decision rationale (§2.3) appended as section J. Approximate length: 2–3 printed pages. The template version lives in a YAML front-matter block so automation can read it.

## 3. Validation steps

A reviewer runs this five-point check in under 15 minutes.

1. **Trace the brief, line by line, into the spec.** Every sentence in the brief should land in exactly one section. "Fit within existing per-ticket budget" → §F. "Nothing should be sent without agent approval" → §A/H. A brief line with no spec home is an under-translated brief.
2. **Check the trust map.** §B must label every input as trusted / untrusted / mixed. A missing trust label is a blocker; it will reappear as an injection ambiguity during mod-107.
3. **Check the output contract against the behaviour rules.** Each behaviour rule in §D must be enforceable by inspecting the output or the input alone. If "never apologise for an unproven defect" cannot be checked, rewrite the rule until it can be.
4. **Check the failure branches against the output enum.** Every `intent` value should appear in §E or §D. An orphan value is a spec bug.
5. **Check Open Questions for owners and dates.** A Q with no owner is a Q that will be forgotten; a Q with no date is a Q that will be forgotten more slowly. Both block acceptance.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Brief traceability | Every brief sentence maps into exactly one spec section. | Brief sentences with no home, or duplicated across sections. |
| Input trust map | All inputs labelled trusted/untrusted/mixed, with a one-line rationale. | Any input unlabelled, or labels contradict the brief (e.g., customer body marked trusted). |
| Output contract | Closed enums, nulls explicit, structural fields distinct from narrative fields. | Free-form prose output; nulls implicit; "intent" as a string with no enum. |
| Behaviour rules | Each rule testable by looking at output + input alone. | Rules of the form "the model should try to…" — unmeasurable. |
| Failure branches | Every failure branch has an output shape + `needs_human` state. | "Handle gracefully" without specifying what graceful means. |
| Non-functional targets | p50 and p95 named with numbers; cost ceiling expressed per unit volume. | "Fast", "cheap", "feels instant" as the only wording. |
| Observability fields | Template version, model id, temperature, token counts, output, flags all named. | Only free-form "log the call" instructions. |
| Scope deferrals | ≥ 3 explicit "out of scope" items with where they do live. | None, or deferrals without a destination. |
| Open questions | ≥ 1 open question with owner + date. | Spec presented as fully resolved despite obvious gaps in the brief. |
| Length discipline | 2–3 pages for one prompt. | Novella-length; or so short the sections become headers with no content. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Copying the brief into the spec verbatim.** The spec's job is to *translate* the brief. Pasting "feels instant" into §F without turning it into a number is a non-answer.
- **Treating the prompt text as the spec.** The prompt is one implementation. The spec is what multiple prompts (one per provider, one per model) must satisfy. If the spec reads like a prompt, it is the wrong artefact.
- **Hiding the output contract in prose.** "The model returns an intent and a draft and a citation" is not a contract; a JSON block with enum values and null rules is.
- **Omitting the trust map on inputs.** This is the single most common gap, and it cascades: every later safety discussion has to re-derive which inputs are user-controlled.
- **Collapsing failure branches into "escalate".** "If anything is odd, escalate" is not a spec; each odd case has a different output shape and a different observability signature.
- **No open questions.** Every real brief has them. A spec with none has either skipped the hard questions or decided them unilaterally in a way the PM has not seen.
- **Latency as a single number.** p95 and p50 move differently under load; a single number cannot pin both. The spec names both.
- **Observability as "we'll log it".** "What we log" is a schema. The spec names the schema, so the eval and observability modules can reference the fields.
- **Scope creep via "and maybe".** "The model also maybe routes to the queue" belongs in §H as an out-of-scope line with where routing *does* live, not as a tentative in-scope item.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. The Map function describes the artefact this exercise produces — a system/task description including inputs, outputs, intended use, and known limitations. The spec sections here align with Map category items.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. The input-trust map in §B is the authoring input to ML01-style input-manipulation risk analysis, which exercise-02 and module 107 build on.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. ATLAS tactics reference the concrete surfaces (user input, retrieved documents) the spec labels; the spec is the document a threat-modelling session reads into.
