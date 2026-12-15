# Exercise 03 — Scope Negotiation with PM, Design, and Engineering

## 1. Solution overview

Goal: run a **scope negotiation** between the Prompt Engineer and three named peer roles (PM, Design, Engineering) and produce the written artefact that unsticks the next week of work. The deliverable is not a meeting; it is the **scope contract** the four roles sign off on, plus the pre-read that preceded it and the follow-up memo that captures what changed. The learner practices translating the prompt spec from exercise-01 into the trade-off conversation that actually gets a feature on a release train.

This solution delivers:

- a **worked scenario** reusing `helpdesk.draft-reply.v1` so the scope conversation has a concrete surface;
- the **pre-read document** the Prompt Engineer sends before the meeting (so the meeting is not a cold brainstorm);
- the **scope contract**: who owns which decisions, which trade-offs are in/out, what defers to whom;
- the **follow-up memo** showing what changed after the meeting and what the next review date is;
- a **rubric** that marks the artefacts, not the meeting dynamics;
- a **pattern library** of scope-asks by role, so the learner can recognise which ask requires a hard "no" and which is a legitimate rescope.

Scope boundary: this exercise is about the *negotiation artefacts* and the vocabulary a Prompt Engineer uses to push back. It does not teach generic negotiation skills; it teaches the role-specific vocabulary of prompt work.

## 2. Worked answer or implementation

### 2.1 The scenario

The feature is `helpdesk.draft-reply.v1` from exercise-01. Before the scope meeting, the three peers have each raised a request:

- **PM (Priya):** "Can the model also route the ticket to the right queue? It would be a huge agent-productivity win."
- **Design (Dara):** "Agents say the draft should include a confidence bar so they know when to trust it. Can we expose that?"
- **Engineering (Elena):** "Latency budget is too tight — our policy retrieval alone is 500ms p95. Can we drop retrieval and rely on the model's parametric knowledge of our policies?"

Each ask has a different flavour of scope pressure:

- Priya's is a **scope expansion**: adding a second LLM task to a first-mover prompt.
- Dara's is a **surface request**: a user-facing element that implies a specific property of the output (calibrated confidence).
- Elena's is a **spec compromise**: trading a non-functional constraint (latency) against a correctness constraint (grounding in policy text).

The Prompt Engineer's job is not to approve or deny each ask. It is to translate each into the prompt-engineering vocabulary (spec, prompt, eval, safety) so the four roles can weigh them on common axes.

### 2.2 The pre-read (sent 48h before the meeting)

The pre-read exists so the meeting does not re-derive context. It is short (one printed page), structured, and ends with a decision list.

```
PRE-READ — helpdesk.draft-reply.v1 scope negotiation
Author: Prompt Engineer (you)                Meeting: Thu 10:30-11:00
Attendees: PM (Priya), Design (Dara), Eng (Elena), Prompt Eng (you)

1. CONTEXT
   The prompt spec v1 is attached. The prompt is on the eval set
   from exercise-02 and clearing its disconfirming-examples bar.
   Target launch: Dec 20. We have one open design question (surface
   of "confidence") and one open engineering question (retrieval in
   the hot path).

2. ASKS ON THE TABLE (translated from role language into spec language)
   a) PM ASK: add ticket-queue routing to the same prompt.
      SPEC TRANSLATION: a second output field "queue" from a closed
      enum of 7 values, with its own disconfirming-examples pass.
      EFFECT ON v1: expands the output schema, adds an eval
      dimension, adds a failure branch (unknown queue).

   b) DESIGN ASK: surface a "confidence" bar on each draft.
      SPEC TRANSLATION: either (i) sample-based confidence
      (self-consistency over N draws, latency ×N), or
      (ii) classifier-based confidence (a second lightweight model
      scoring the draft). Neither is free.
      EFFECT ON v1: either the latency budget or the model tier
      changes.

   c) ENG ASK: remove policy retrieval; use parametric knowledge.
      SPEC TRANSLATION: drop Section B's trusted policy inputs.
      EFFECT ON v1: breaks behaviour rules R3 ("never adopt a policy
      claim"), R5 ("policy citation required"), R8 ("verbatim span");
      breaks disconfirming examples DX-02, DX-03, DX-04. The prompt
      is no longer grounded; it is extemporising.

3. DECISIONS WE NEED
   D1. Ship v1 with current schema + add routing as v1.1 after the
       eval set is extended? (recommended)
   D2. Expose "needs_human" to the agent as a yes/no badge for now;
       defer calibrated confidence to a v2 eval pass? (recommended)
   D3. Keep retrieval; invest 1 engineer-week to bring policy
       retrieval p95 under 200ms (indexed, local)? (recommended)

4. WHAT I AM NOT ASKING FOR
   - A rewrite of the spec.
   - A model-tier change.
   - A decision about localisation (deferred to v2).

5. NOT-A-GOAL LIST
   - Auto-send drafts.
   - Translation.
   - Multi-turn context (follow-up messages in the same ticket).
```

Notes on the pre-read as a Prompt Engineer:

- Every ask is **translated from role language into spec language**. "Route the ticket" becomes "add an output field with an enum and a disconfirming pass". "Confidence bar" becomes "self-consistency or classifier head". If the Prompt Engineer cannot translate the ask, they cannot negotiate it.
- Every translation names the **concrete effect on v1** (which rule, which disconfirming example, which NFR). Abstract cost is unarguable; specific cost is.
- The pre-read presents three **crisp decisions** with a recommended answer. Meetings where decisions are not pre-named drift. Meetings with a recommendation attract disagreement (which is the point).
- The "what I am not asking for" and "not-a-goal" lists exist to pre-empt the common failure mode: the meeting opens, someone volunteers a fifth topic, and all four decisions slip.

### 2.3 The meeting itself (short script of the hard moments)

The meeting lasts 20 minutes, not 30. The script below is not a verbatim transcript; it is the three moments where the Prompt Engineer's vocabulary is load-bearing.

**Moment 1 — PM push on routing:**

> **Priya:** "Routing in v1.1 is fine, but could the same prompt just also emit the queue? One call, two outputs."
> **You:** "It could, and the model would be fine at it most of the time. The scope cost is not the field — it is the eval. The draft and the routing have different failure modes and different disconfirming sets. If we ship both under one eval score, a regression in routing can hide behind a strong draft score or vice versa. v1.1 with a separate eval loop is the cleaner scope boundary."
> **Priya:** "OK — put routing on the week-after release train with its own eval."

Vocabulary that did the work: **"eval loop", "failure modes", "scope boundary"**. Not "it's risky". The Prompt Engineer is pointing at a reviewable future artefact (the routing eval set) that forces the decision to be structural, not vibes.

**Moment 2 — Design push on confidence:**

> **Dara:** "The agents really want a trust signal. Even a three-colour bar."
> **You:** "A three-colour bar is a calibration claim. We only have one today: `needs_human`. That is a yes/no. Showing a three-colour bar with no calibration data underneath is worse than no bar — it trains agents to trust the amber ones. Proposed: ship a two-state badge ('Agent review' / 'Needs human'), measure agent edit rates by badge state for two weeks, then build the calibration data that a bar would need."
> **Dara:** "Fair. Two-state badge in v1, bar in v2 with the data."

Vocabulary: **"calibration", "measure edit rates by badge state", "two-state"**. The Prompt Engineer is converting a UI ask into an eval predicate.

**Moment 3 — Engineering push on retrieval:**

> **Elena:** "Can we skip retrieval and rely on the model knowing our policies?"
> **You:** "No, and I want to say why in spec language. The prompt has five rules that depend on verbatim policy spans — R3, R4, R5, R6, R8. The disconfirming set has DX-02, DX-03, and DX-04 driven by exactly those rules. Without retrieval, those rules become unenforceable and the prompt would fail its own eval. The right lever is retrieval latency, not retrieval presence. I'd like you to spike an indexed local store and see if we can hit p95 ≤ 200ms."
> **Elena:** "Spike this week. If the index lands, retrieval stays in the hot path."

Vocabulary: **"unenforceable", "rules become", "the right lever is latency, not presence"**. The ask was traded (presence of retrieval) against an identical constraint (correctness). The Prompt Engineer refused the trade and named a different lever.

### 2.4 The scope contract (what the four roles sign off on)

The scope contract is a one-page document that captures the decisions and their owners. Every line is actionable and has a date.

```
SCOPE CONTRACT — helpdesk.draft-reply.v1
Signed off by: PM, Design, Eng, Prompt Eng          Date: YYYY-MM-DD

IN v1:
  [x] Output schema from spec v1 (intent, draft, citations,
      needs_human, needs_human_reason).
  [x] Retrieval over policy.refund and policy.shipping, in hot path.
      Owner: Eng. Target p95 ≤ 200ms by launch -1 week.
  [x] "Needs human" two-state badge in composer. Owner: Design.
  [x] Eval set from exercise-02 with 10 disconfirming examples +
      30 happy-path samples. Owner: Prompt Eng.

OUT of v1, SCHEDULED:
  [-> v1.1] Ticket queue routing. Owner: PM to supply label set and
            100 historical examples by launch + 1 week. Prompt Eng
            authors v1.1 spec in the following week.
  [-> v2]   Calibrated draft-quality signal (colour bar or numeric).
            Owner: Design to collect edit-rate data on v1 for 2 weeks.
            Prompt Eng rewrites spec with calibration in v2.
  [-> v2]   Non-English drafting. Currently escalates. Blocked on
            localisation review. Owner: PM.

OUT of v1, NOT SCHEDULED:
  [x] Auto-send.
  [x] Multi-turn context (follow-up messages).
  [x] Policy knowledge without retrieval ("parametric mode"). Rejected
      because five behaviour rules become unenforceable.

DECISION OWNERS (what each role can change unilaterally):
  - PM:  release scope and date (via the scheduled columns above).
  - Design: composer UI surfaces, within the output contract.
  - Eng: model-serving, retrieval infra, within the latency targets.
  - Prompt Eng: prompt text, few-shot content, decoding settings,
    within the spec and eval.

ANY of the following REQUIRE all four signatures:
  - Changing the output schema.
  - Changing the input trust map.
  - Changing the latency target.
  - Adding or removing a behaviour rule.
  - Adding or removing a disconfirming-example family.

NEXT REVIEW: launch + 1 week, or earlier if a shared-signature
item is on the table.
```

### 2.5 The follow-up memo (sent same-day)

Short memo the Prompt Engineer sends within four hours of the meeting. Its job is to make the contract searchable and name what changed.

```
SUBJ: helpdesk.draft-reply.v1 — scope contract and changes

What changed in v1 scope (vs. the pre-read):
  - Routing moved to v1.1 (as recommended).
  - Confidence surface is "Needs human" two-state badge (as
    recommended, with v2 calibration data gate).
  - Retrieval stays in hot path; Eng spiking local index this week.

What is now deferred (with owner and next date):
  - v1.1: routing — PM delivers label set + 100 historical examples
    by launch+1w.
  - v2:   calibrated draft signal — Design collects edit-rate data
    on v1 for 2 weeks post-launch.
  - v2:   non-English drafting — PM + localisation.

What I am doing next:
  - Extend the eval set to include 10 new tickets for the retrieval
    dimension (policy citations verbatim).
  - Add a rule-level change-log to the spec so any amendment hits
    the four-signature gate.

Open questions:
  - Q1 from exercise-01 (ops dashboard confidence) is subsumed by
    the v2 calibration work.
  - Q2 (thread history inclusion rule) is now: always include when
    >= 2 messages. Updating spec §B.
  - Q3 (policy pinned-revision approval) is now Legal, by launch -1w.
```

### 2.6 Scope-ask pattern library (for the learner's reference)

This library is the reusable part of the exercise. Each row is a shape of ask, the role it usually comes from, how to translate it, and the lever the Prompt Engineer pulls.

| Shape of ask | Usual source | Translate into | Lever to pull |
|---|---|---|---|
| "Can the model also do X" | PM | Second output field + its own eval + its own disconfirming set | Move to v+1 with a named owner for the eval set |
| "Show a confidence / quality indicator" | Design | A calibration claim; requires data to be measured | Ship a non-calibrated two-state badge first, measure, calibrate later |
| "Skip retrieval / shorten the prompt" | Eng | Which rules become unenforceable; which disconfirming examples fail | Trade *latency* for *presence*: optimise the slow component, don't remove the semantic one |
| "Lower-tier model" | Eng / Finance | Eval delta on the disconfirming set, not just the happy path | Run the eval on both tiers; let the delta decide |
| "Accept lower refusal rate" | PM | Reduce R-rules → raise injection or hallucination risk | Point at the OWASP/MITRE surface the refusal rules cover |
| "Auto-send above confidence X" | PM / Business | Auto-action with no human gate | Hard no while calibration unavailable; propose auto-send only with closed-set intents and a post-hoc audit sample |
| "Support more languages" | PM | New disconfirming set per language + localised policies | Defer behind localisation review; keep current behaviour as `escalate` |
| "Shorter output" | Design | Tighten `draft` length constraint | Trivial spec edit; signature by Design and Prompt Eng |

Pattern library discipline: every ask gets translated before being accepted or refused. "No" without a translation is unpersuasive; "yes" without a translation is the thing that makes v1 arrive at launch as v3.

## 3. Validation steps

A reviewer validates the submission by inspecting the four artefacts (pre-read, meeting-moment script, scope contract, follow-up memo) with these checks:

1. **Pre-read discipline.** Every ask in §2 of the pre-read must be translated into spec language (output schema, rule, eval). Any ask presented in pure role language is a fail.
2. **Decisions-with-recommendations.** The pre-read must contain ≥ 3 named decisions, each with a recommended answer. "We should discuss X" is not a decision; "D1: ship X in v1 vs v1.1, recommended v1.1" is.
3. **Scope-contract ownership.** Each in-scope and deferred item must name an owner by role. "Team to figure out" is a fail.
4. **Signature gate completeness.** The contract names ≥ 3 item types that require all four signatures (schema, trust map, behaviour rule, latency, disconfirming family). Fewer than three gates leaves the contract too porous.
5. **Follow-up timeliness and brevity.** Memo fits in one email screen, lists what changed vs. the pre-read, and names a next-review date.
6. **Translation of a hostile ask.** The learner's write-up must include one ask they refused in spec language, naming exactly which rule or disconfirming example the refusal protects. A capitulation on every ask is a fail.
7. **Deferral destinations.** Every "not in v1" item must name where it lives (v1.1, v2, "not scheduled"). "Someday" is a fail.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Role-language translation | Every peer ask is restated in spec vocabulary (rule, output field, eval). | Pre-read copies peer wording; no translation visible. |
| Pre-read structure | Context → asks (translated) → decisions (with recs) → not-asking-for → not-goals. | Free-form prose, or decisions buried inside narrative. |
| Decision recommendations | Each decision names a recommended answer. | Decisions presented as open questions with no steer. |
| Scope-contract ownership | Every line has a role owner. | Collective ownership ("team") on more than one line. |
| Signature gate | ≥ 3 named gated item types requiring all four roles. | One gate or none. |
| Handling of hostile ask | At least one ask is refused in spec language with a named protection. | All asks accepted; or refusals without a referenced rule. |
| Deferral destinations | Every deferred item lands in a named future release or backlog. | Deferrals point to "later" or to a group without an owner. |
| Follow-up memo | Same-day; names what changed vs. pre-read; names next-review date. | Multi-day delay; or memo is a copy of the contract without a diff. |
| Vocabulary discipline | Uses "rule", "disconfirming example", "eval", "trust map", "schema", "p95", "calibration" correctly. | Uses only generic vocabulary ("quality", "robust", "fast"). |
| Scope creep tracking | New asks surfaced in the meeting are logged in the memo with a destination. | New asks silently absorbed into v1. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Negotiating in role language.** The learner accepts the ask in the asker's vocabulary ("sure, we can add routing") and loses the eval, the disconfirming set, and the schema cost before the meeting is over. Translation is the discipline.
- **No pre-read.** A meeting without a pre-read is a brainstorming session. The Prompt Engineer is expected to show up with the decisions pre-named.
- **"We'll figure it out" ownership.** A line without an owner is a line that will not move. Every row has a role.
- **Signature gate too broad.** Everything gated to all four signatures makes the contract unusable. Gates apply only to schema, trust, latency, rules, disconfirming families.
- **Signature gate too narrow.** No gate on the behaviour rules means a quiet rewrite of R3 slips past the group. Both extremes are failure modes.
- **"No" without a protection.** Saying no to an ask without pointing at the rule, example, or constraint it protects reads as inflexibility. Spec-language refusals are persuasive precisely because they reference a reviewable artefact.
- **Accepting a latency-for-grounding trade.** Shortening the prompt by removing retrieval usually means the behaviour rules collapse. The Prompt Engineer trades on latency (indexing, caching, concurrency), not on grounding.
- **"Confidence bar" shipped without calibration.** Any UI element that implies calibration without data behind it trains the wrong behaviour. Two-state badges first; calibrated signals after data.
- **Scope creep absorbed silently.** Asks raised during the meeting that are not logged in the follow-up memo re-emerge as "you agreed to this" in week two.
- **No next-review date.** A contract without a review date drifts; the next change happens off-document.
- **Deferrals pointing nowhere.** "v2 or later" is not a destination; v1.1, v2, "not scheduled with reason" are destinations.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. The Govern function is exactly the artefact pattern this exercise produces: named roles, decision authority, change-approval thresholds. The scope-contract signature gate is a direct instantiation of the Govern control.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. The "lower refusal rate" and "skip retrieval" patterns in the pattern library map to Input Manipulation and Output Integrity risks; the Prompt Engineer's refusal points at the OWASP surface.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. The hostile-ask row (auto-send above confidence X) maps to adversary tactics against AI systems; ATLAS is the vocabulary a Prompt Engineer uses to make the risk argument legible to Engineering and PM.
