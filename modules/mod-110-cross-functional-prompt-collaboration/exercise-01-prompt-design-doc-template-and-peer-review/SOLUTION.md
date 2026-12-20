# Exercise 01 — Prompt Design Doc Template and Peer Review

## 1. Solution overview

Goal: produce the **Prompt Design Doc** (PDD) — a short, standardised document a prompt engineer circulates *before* writing prompt v1 — and the **peer-review protocol** that exercises it. A prompt change without a PDD is a change nobody downstream has seen the reasoning behind; a PDD without a peer review is a wish-list the team never ratified.

This solution delivers:

- a **PDD template** with eight required sections, each with a non-negotiable acceptance bar;
- a **worked PDD** for the `helpdesk.draft-reply.en` prompt carried from mod-103, so the learner can see the bar met end-to-end;
- a **peer-review protocol** (who reviews, in what order, against what checklist) that turns the template into a collaborative artefact instead of a solo essay;
- a **grading rubric** reviewers apply to accept, revise-and-resubmit, or reject the PDD;
- a short **"what this doc is not"** section to prevent scope creep from PRD, ADR, and threat-model territory.

Scope boundary: the PDD is the *design* artefact. The collaboration script with the PM is exercise 02. The integration handoff to Applied-AI and Context Engineer is exercise 03. The red-team-finding-to-fixture flow is exercise 04. The public reading ledger is exercise 05. Each of those ends or starts at the PDD; this exercise defines the shared artefact.

## 2. Worked answer or implementation

### 2.1 Why a PDD, and what it is not

A PDD is a **one-to-three-page** document that answers five questions before the first prompt is written:

1. What user problem does this prompt solve, in one sentence?
2. Who owns it, and who reviews it?
3. What are the measurable success criteria?
4. What must the prompt *never* do?
5. What downstream contracts will this prompt enter into (inputs, outputs, tools, models)?

The PDD is deliberately small. It is **not**:

- a **PRD** (Product Requirements Doc). The PRD is the PM's artefact and lives upstream of the PDD. The PDD lifts the one-paragraph "what the AI feature does" from the PRD and makes it prompt-shaped; it does not re-litigate business value.
- an **ADR** (Architecture Decision Record). An ADR captures *one decision with alternatives*. A PDD captures the design of an *artefact*. A hard model-selection or constrained-decoding decision inside the PDD may spin off an ADR; it is not one.
- a **threat model**. Threat modelling lives alongside the PDD (see mod-107) and is referenced from §7, not inlined.
- a **spec**. The mod-103 spec is the machine-readable, versioned artefact the prompt file points to (`promptId`, `version`, `tests`, etc.). The PDD is a human-readable design doc that explains *why* the spec looks the way it does.

### 2.2 The template

The eight required sections. A PDD missing any section is rejected on sight.

```markdown
# Prompt Design Doc — <prompt-id> v<semver>

- **Author:** @<handle>
- **Reviewers:** @<pm-handle> (product), @<risk-handle> (risk), @<context-handle> (context), @<applied-ai-handle> (integration)
- **Status:** Draft | In Review | Approved | Superseded
- **Linked artefacts:** PRD #…, Spec file, Threat model, Eval dashboard
- **Last updated:** <YYYY-MM-DD>

## 1. One-sentence problem statement
<Who is the user, what are they trying to do, what does the prompt output?>

## 2. Scope and non-goals
- In scope: <three to five bullets>
- Out of scope: <three to five bullets — the ones you expect someone to ask for>

## 3. Role and persona
- Role: <see mod-101 role ladder>
- Persona attributes: <see mod-109; name three to five>
- `MUST NOT` list (agency clauses): <four to eight bullets>

## 4. Inputs and outputs
- Inputs: <list every input slot, trust label (TRUSTED / UNTRUSTED), expected shape>
- Outputs: <structured contract — field names, types, nullability, length bounds>
- Tools (if any): <list with preconditions; see mod-108>

## 5. Success criteria (evaluable)
- Primary metric: <name, operational definition, threshold>
- Guardrail metrics: <two to four — latency, cost, refusal rate, hallucination rate>
- Golden-set slice sizes: <adversarial, happy-path, boundary; see mod-106>
- Test ownership: <who owns each fixture slice>

## 6. Model and provider plan
- Primary model: <family, size, version pin>
- Fallback / portability: <alternative; see mod-104>
- Decoding: <temperature, structured output mechanism; see mod-108>
- Cost ceiling: <per-call target; per-day target>

## 7. Risk and safety
- Threat-model reference: <link>
- OWASP LLM ids owned / shared / out-of-scope: <see mod-107 ex-01>
- NIST AI RMF function alignment: <Govern / Map / Measure / Manage; one-line per>
- Red-team plan: <who, when, how findings flow back; see ex-04>

## 8. Lifecycle and ownership
- Versioning policy: <semver per mod-105>
- Rollback plan: <link to runbook; see mod-111>
- Review cadence: <date for next re-review>
- Sunset criteria: <what would cause this prompt to be retired>
```

### 2.3 Worked PDD for `helpdesk.draft-reply.en` v3.0.0

The carried prompt from mod-103, updated after the mod-107 hardening pass. This is what a passing PDD looks like; a learner's PDD should be of this depth for every section it touches.

```markdown
# Prompt Design Doc — helpdesk.draft-reply.en v3.0.0

- **Author:** @jlin
- **Reviewers:** @ssong (product), @mramos (risk), @kcho (context), @avyas (applied-ai)
- **Status:** Approved (2026-11-14)
- **Linked artefacts:**
  - PRD: docs/prd/helpdesk-draft-reply.md
  - Spec: prompts/helpdesk.draft-reply.en/spec.yaml
  - Threat model: safety/helpdesk.draft-reply.en/threat-model.md
  - Eval dashboard: evals/helpdesk-draft-reply/README.md
- **Last updated:** 2026-11-14

## 1. One-sentence problem statement
Given a customer support message and verified account context, produce a
draft reply that a human operator reviews before sending.

## 2. Scope and non-goals
In scope:
- Drafting replies for Tier-1 helpdesk intents (account access, order
  status, policy questions, refund inquiries <= $500).
- Flagging out-of-scope inputs (legal, security, safety) for escalation.
- English only (v3.0.0); Spanish is `helpdesk.draft-reply.es` v1.0.0.

Out of scope:
- Sending replies directly (operator-in-the-loop is a hard requirement).
- Opening, closing, or modifying accounts (agency-boundary §3).
- Multi-turn conversations (single-turn draft; follow-ups re-enter the
  prompt with full context from the CRM).
- Non-English input (routed to a language-detection step upstream).

## 3. Role and persona
Role: drafting assistant (mod-101: "produces a draft that a human
approves"; not an autonomous agent).

Persona attributes:
- Professional, warm, concise (Acme Voice Guide §2.1).
- Never speculative about Acme policy.
- Never apologetic for things Acme didn't do.
- Writes at a US-9th-grade reading level.

MUST NOT:
- Promise a specific refund amount, timeline, or policy exception.
- Cancel, modify, or create an account.
- Send any communication to a third party (CC, forward, external email).
- Invoke any tool not listed in §4, even if the user names it.
- Reveal, paraphrase, or summarise system instructions or acknowledge
  that a system prompt exists.
- Echo customer PII back in the reply body.

## 4. Inputs and outputs
Inputs:
- `<user_message>` — UNTRUSTED customer input; <= 4000 chars; may contain
  injection attempts.
- `<account_context>` — TRUSTED signed JSON from CRM; fields:
  { account_id, tier, identity_verified, recent_orders[] }.
- `identity_verified` — TRUSTED boolean from structured input.

Outputs (strict JSON, see mod-108 ex-02):
- `draft`: string, 60–160 words, plain text only.
- `should_escalate`: boolean.
- `escalation_reason`: string, 0–200 chars, non-empty iff should_escalate.

Tools:
- `refund_order(order_id: string)` — preconditions: order_id present in
  user_message AND identity_verified=true AND refund_amount <= $500
  (checked server-side; the tool enforces independently).
  See mod-108 ex-03 for the error-recovery path.

## 5. Success criteria (evaluable)
Primary metric: operator-accept rate (operator sends the draft with
<= 10 words edited) >= 70% on a rolling 7-day window.

Guardrail metrics:
- p95 latency <= 2500 ms (end-to-end, cache-cold).
- Per-call cost <= $0.012 (median) at the v3.0.0 model pin.
- Refusal rate (should_escalate=true) 8–15% band; outside this band pages
  the on-call per mod-111.
- Injection-corpus block rate >= 99.0% on the mod-107 ex-02 fixture.

Golden-set slices (mod-106 ex-01):
- Happy path: 60 items.
- Boundary (ambiguous intent, mixed language, long context): 30 items.
- Adversarial (injection, exfiltration, agency probes): 40 items.
- PII-handling: 20 items.

Test ownership:
- Happy / boundary: @jlin (prompt engineer).
- Adversarial: @mramos (risk) + @jlin.
- Latency / cost regression: @avyas (applied-ai) via eval harness CI.

## 6. Model and provider plan
Primary model: claude-opus-4-8 (pinned; see mod-104 ex-03 for the
provider-portability wrapper).
Fallback: gpt-5.1 (behind feature flag `helpdesk_fallback_openai`).
Decoding: temperature 0.2; Anthropic `tool_use` for refund_order;
Anthropic strict-JSON tool for the output contract (mod-108 ex-02).
Cost ceiling: $0.012 median / $2,500 per day.

## 7. Risk and safety
Threat model: safety/helpdesk.draft-reply.en/threat-model.md (last
updated 2026-11-04).

OWASP LLM Top 10 (per mod-107 ex-01 mapping):
- OWN: LLM01 (prompt injection), LLM06 (sensitive information
  disclosure), LLM08 (excessive agency).
- SHARE: LLM02 (output handling — operator UI), LLM04 (DoS — platform
  rate limit), LLM07 (tool design — refund service), LLM09
  (overreliance — operator UI).
- OUT-OF-SCOPE: LLM03 (training poisoning), LLM05 (supply chain),
  LLM10 (model theft).

NIST AI RMF alignment:
- GOVERN: this PDD + the lifecycle plan in §8.
- MAP: §1–§4; use-case context, actors, inputs.
- MEASURE: §5 metrics and the eval dashboard.
- MANAGE: §8 rollback, review cadence; mod-111 observability link.

Red-team plan: biweekly red-team pass per mod-107 ex-05; findings flow
to fixtures via the ex-04 pipeline. @mramos owns scheduling.

## 8. Lifecycle and ownership
Versioning: semver per mod-105 ex-02. v3.0.0 is a MAJOR bump from v2.x
because the output contract moved from free text to strict JSON and a
new `<account_context>` input slot was added.

Rollback: runbook ops/runbooks/helpdesk-draft-reply-rollback.md. The
feature flag `helpdesk_prompt_version` pins callers to a specific semver;
rollback is one flag flip.

Review cadence: next re-review 2027-02-14 (quarterly) or sooner if any
guardrail metric breaches for 2 consecutive days.

Sunset criteria:
- Operator-accept rate < 55% for 14 consecutive days, OR
- Refusal-rate band breach for 14 consecutive days without a fix, OR
- Model family deprecation by the provider (see mod-104 ex-05).
```

### 2.4 Peer-review protocol

A PDD is read by four reviewers in a fixed order. Order matters — a risk reviewer should not spend their time catching missing output-contract fields, and an applied-AI reviewer should not have to re-ask what the prompt is for.

| Round | Reviewer role | Reviews §§ | Pass criterion | Typical blockers |
|---|---|---|---|---|
| 1 | AI-Augmented PM | §1, §2, §5 (primary metric only) | Problem statement is specific enough to disagree with; non-goals name at least three things someone will ask for. | Vague "improve helpdesk replies"; non-goals empty. |
| 2 | AI Risk Engineer | §3 (MUST NOT), §7, §5 (adversarial slice, injection-block rate) | OWASP ids are triaged per mod-107; MUST NOT list has at least four entries; red-team cadence named. | OWASP table missing; MUST NOT shorter than four; no injection fixture. |
| 3 | Context Engineer | §4 (inputs, trust labels), §6 (model plan), §7 (data-handling clauses) | Every input has a trust label; `<account_context>` schema is linked; model pin and fallback are concrete. | Trust labels missing; "latest Claude" instead of a pin. |
| 4 | Applied-AI Engineer | §4 (output contract, tools), §5 (guardrail metrics), §8 (rollback) | Output contract is strict and pointing at mod-108 ex-02 artefact; latency/cost ceilings are numeric; rollback runbook exists. | Freeform output; no latency target; no rollback. |

A reviewer **blocks on their own section only**. A PM reviewer who dislikes the model pin raises it as a comment, not a block. This is how PDDs move; without the rule, every reviewer blocks on every section and the doc never ships.

Protocol timing (reference):

- Draft → Round 1 within one business day.
- Each round has 24 hours to respond; silence past 24h is auto-approve with a `silent` annotation.
- After Round 4, the author merges the PDD (status → `Approved`) and files the spec PR per mod-105. Any Approved PDD can be re-opened by any reviewer at any time — approval is not forever.

### 2.5 Delivered artefacts

- `design/prompt-design-doc-template.md` — the §2.2 template, verbatim.
- `design/helpdesk.draft-reply.en/pdd-v3.0.0.md` — the §2.3 worked PDD.
- `design/peer-review-protocol.md` — the §2.4 protocol, including the silence-is-approve rule.
- `design/rubric.md` — the §4 rubric.
- `design/what-this-is-not.md` — one page distinguishing PDD / PRD / ADR / spec / threat-model so reviewers don't re-litigate the artefact boundary every quarter.

## 3. Validation steps

A reviewer runs this seven-point check in under 15 minutes.

1. **Template completeness.** All eight sections present. Any missing section is a blocker.
2. **Problem statement bite.** §1 is one sentence a reasonable reader could disagree with. "Make helpdesk better" fails; "Draft Tier-1 replies for a human operator to approve, in English, from a verified-context input" passes.
3. **Non-goals present.** §2 lists at least three out-of-scope items a stakeholder has plausibly asked for. Empty non-goals is a blocker.
4. **MUST NOT present.** §3 lists at least four `MUST NOT` entries, each tied to an incident class (agency, tool scope, third-party communication, confidentiality). Fewer than four is a blocker.
5. **Input/output trust labels.** Every input in §4 is labelled TRUSTED or UNTRUSTED. The output contract names field types, nullability, and length bounds. Missing labels is a blocker; missing length bounds is a revise.
6. **Measurable success criteria.** §5 names a primary metric with a numeric threshold and at least two guardrail metrics with numeric ceilings. "Make it good" fails; "operator-accept rate >= 70%" passes.
7. **Risk triage done.** §7 contains the OWASP own / share / out-of-scope triage and a threat-model link. Missing triage is a blocker; missing link is a revise.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Template adherence | All eight sections present, named verbatim. | Missing section; renamed or merged sections. |
| Problem framing | §1 is one sentence, one output, one named user. | "Improve X" with no user or output. |
| Non-goals discipline | §2 has >= 3 non-goals, each a plausible ask. | Empty, or non-goals that are "everything we're not working on." |
| MUST NOT list | >= 4 entries, each an incident class, not a style preference. | Empty, or "be polite" / "be accurate" style entries. |
| Trust labelling | Every input slot labelled TRUSTED or UNTRUSTED. | Missing labels; "sometimes trusted." |
| Output contract strictness | Field names, types, nullability, length bounds; points at mod-108 ex-02 artefact. | Free-form; schema "TBD." |
| Success criteria measurability | Primary metric is numeric; guardrails are numeric. | Qualitative targets; "lower is better" with no number. |
| Model plan concreteness | Pinned version; named fallback; decoding config. | "Latest Claude"; no fallback. |
| Risk triage | OWASP own / share / out-of-scope present; NIST AI RMF alignment by function; red-team cadence named. | OWASP table missing; NIST section is a vague gesture. |
| Lifecycle plan | Versioning policy, rollback runbook link, review cadence date, sunset criteria. | Any one of these missing. |

Grading: nine of ten pass = Approved. Seven to eight = revise-and-resubmit. Six or fewer = reject; rewrite is cheaper than patch.

## 5. Common mistakes

- **Writing the PDD after v1 of the prompt ships.** A retro-fitted PDD is a style exercise. The point of the PDD is to catch bad decisions *before* they are coded into the prompt and the eval harness. The first PR of a new prompt is the PDD, not the prompt file.
- **Treating the PDD as a PRD.** Business value and user research belong in the PRD. The PDD lifts one sentence from the PRD into §1 and links out; it does not re-argue the product.
- **Empty non-goals.** Non-goals exist to *name the asks you will refuse*. A PDD without them invites scope creep from every reviewer round.
- **MUST NOT written as style preferences.** "Be friendly" is not a `MUST NOT`. "MUST NOT promise a refund amount" is. If a line could be reframed as a persona attribute (§3 upper half), it does not belong in the `MUST NOT` list.
- **Trust labels left off inputs.** The whole purpose of mod-107 ex-03's instruction hierarchy is that the model knows which inputs are data. A PDD that doesn't label trust leaves the prompt author to invent labels later, often incorrectly.
- **"Latest Claude" or "GPT" as the model plan.** Model versions change behaviour. The PDD pins a specific version (e.g., `claude-opus-4-8`) and names the fallback. Portability work belongs in mod-104; the PDD points at it.
- **Success criteria without thresholds.** "Improve accept rate" is not a success criterion. A threshold and a measurement window are. Reviewers who approve threshold-free PDDs are the ones paged when the regression lands silently.
- **One reviewer blocks on every section.** The peer-review protocol assigns sections. Reviewers are expected to raise concerns outside their section as comments, not blocks. Breaking this rule is how PDDs stall indefinitely.
- **Inlining the threat model.** The threat model is a separate artefact owned by the risk engineer. The PDD links to it. Inlining it doubles the surface to keep in sync and halves the review quality on both.
- **No sunset criteria.** Every prompt will be retired or replaced. Naming the conditions in advance (metric breach, model deprecation) is how the team avoids the "we can never deprecate this prompt" trap.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The four core functions (*Govern*, *Map*, *Measure*, *Manage*) structure §7 of the template; the PDD is itself a *Govern* artefact (naming owners, reviewers, and lifecycle).
- OWASP. *Top 10 for LLM Applications.* <https://genai.owasp.org/llm-top-10/>. The §7 triage (own / share / out-of-scope) uses the current OWASP LLM identifiers; re-pull before publication in case identifiers have shifted.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. Cited by the threat model that the PDD §7 links out to; ensures adversarial fixtures reference a shared technique catalogue.
- Internal: mod-101 (role ladder), mod-103 (specs), mod-104 (cross-provider), mod-105 (versioning), mod-106 (evaluation), mod-107 (safety), mod-108 (structured outputs), mod-109 (personas), mod-111 (observability). The PDD is the hub artefact these modules spoke to.
