# Exercise 02 — Collaboration Script with the AI-Augmented Product Manager

## 1. Solution overview

Goal: write the **collaboration script** that governs how a prompt engineer and an AI-augmented product manager (PM) move a prompted feature from PRD to approved PDD. A script is more than a meeting agenda — it names the artefacts handed over at each step, the questions asked, the decisions made, and the failure modes to call out early. Prompt engineers who skip this collaboration either accept under-specified PRDs (and ship prompts that miss the business intent) or over-negotiate (and spend three weeks on a feature that should have taken three days).

This solution delivers:

- a **four-meeting collaboration script** (kickoff, scoping, mid-draft review, pre-launch) with named inputs, outputs, and exit criteria per meeting;
- a **question catalogue** the prompt engineer keeps in front of them — questions the PM should answer, grouped by what they unblock;
- a **decision-rights grid** so neither role over-steers (what the PM decides, what the prompt engineer decides, what is a joint decision);
- a **worked transcript** for the `helpdesk.draft-reply.en` v3.0.0 kickoff (the same prompt carried through this module);
- a **rubric** reviewers apply to accept, revise, or reject a learner's script.

Scope boundary: the PDD template this script produces is exercise 01. The handoff from the prompt engineer to Applied-AI and Context Engineer is exercise 03. The red-team / risk engineer flow is exercise 04. The industry-practice reading ledger is exercise 05.

## 2. Worked answer or implementation

### 2.1 Why this collaboration is scripted, not freeform

Prompt work has a predictable failure mode: the PM writes a PRD describing *what the user should feel* and the prompt engineer writes a prompt optimising *what the model should output*. Those are not the same thing. The gap is covered by a short, repeatable collaboration — not by charisma, not by Slack threads, and not by "I'll just read the PRD and send a draft."

The script below assumes the PM is **AI-augmented** — comfortable with prompt vocabulary, willing to declare success metrics, and able to triage what belongs in the prompt vs. what belongs upstream (retrieval, routing, UX). If the PM is not yet AI-augmented, the prompt engineer's job expands to *coach* through the same checklist; the meeting structure is identical, the question depth is not.

### 2.2 Decision-rights grid

Before any meeting, both sides agree on who decides what. Without this, every meeting becomes a vote.

| Decision | PM decides | Prompt engineer decides | Joint |
|---|---|---|---|
| User problem and non-goals | ✔ | | |
| Product-level success metric (e.g., operator-accept rate, task-completion rate) | ✔ | | |
| Scope of the AI feature within the product | ✔ | | |
| Prompt pattern, persona, role framing (mod-101/102/109) | | ✔ | |
| Model and provider pin, decoding config (mod-104/108) | | ✔ | |
| `MUST NOT` clauses | | | ✔ (PE proposes; PM must sign) |
| Output contract shape | | | ✔ (PE proposes; PM signs user-visible fields) |
| Launch gate (metric thresholds + risk sign-off) | | | ✔ |
| Rollback / sunset criteria | | ✔ | PM is informed; does not block |
| Pricing / rate limits of the end feature | ✔ | | |
| Red-team scope and cadence | | | ✔ (with AI Risk Engineer — ex-04) |

Rule of thumb: the PM owns **what / why / how-much**; the prompt engineer owns **how / with-what**; `MUST NOT` and the output contract are **joint** because they bind both roles equally.

### 2.3 The four-meeting script

Each meeting has four mandatory parts: **inputs (what each side brings)**, **questions (what gets asked)**, **outputs (what is produced)**, **exit criterion (what has to be true to move on)**.

#### Meeting 1 — Kickoff (30 min)

- **Inputs**
  - PM brings: PRD draft, user-research summary (if any), one example of the desired output (prose is fine).
  - Prompt engineer brings: the role ladder from mod-101, the pattern vocabulary from mod-102, the OWASP triage template from mod-107.
- **Questions the prompt engineer asks**
  1. "In one sentence: who is the user, what are they doing, and what does the prompt produce?"
  2. "What are the three things an expert human would do in this role that you'd be disappointed if the prompt couldn't do?"
  3. "What are three things you'd actively refuse to let the prompt do, even if the user asks nicely?" — these feed the `MUST NOT` list.
  4. "Where is this feature today? (Human-only? A worse prompt? A different tool?) What's the baseline?"
  5. "Who sees the output? (End user directly, operator in the loop, downstream system.) That decides the risk posture."
- **Outputs**
  - A filled §1 and §2 of the PDD (problem statement + scope/non-goals).
  - Three candidate `MUST NOT` entries, PM-sourced.
  - An artefact-rendering diagram (one page): who sees what, when.
- **Exit criterion**
  - PM can articulate the one-sentence problem statement without reading. Prompt engineer can name the user-visible failure mode they are most worried about.

#### Meeting 2 — Scoping (45 min)

- **Inputs**
  - Prompt engineer brings: a draft §3 (role + persona), §4 (inputs/outputs), and §5 (success metrics) of the PDD.
  - PM brings: feedback on candidate output shapes; the two to four user segments the feature will serve on launch.
- **Questions**
  1. "What's the primary metric and the threshold? Not 'better,' a number."
  2. "What are the guardrail metrics — the ones that, if they move the wrong way, force rollback regardless of the primary metric?"
  3. "What is the smallest version of this feature that still earns its keep? (An MVP that doesn't earn its keep is a failed experiment, not an MVP.)"
  4. "What's the latency ceiling at which the user experience breaks? What's the per-call cost ceiling at which we lose money on the feature?"
  5. "Which segments share the prompt, and which need variants? (Monolithic prompt vs. family of siblings — mod-105 ex-03.)"
- **Outputs**
  - PDD §3, §4, §5 draft complete.
  - A go/no-go on "monolithic vs. family" with the reasoning written down.
  - A scaffolded golden-set (mod-106 ex-01) sized by segment.
- **Exit criterion**
  - Primary metric has a threshold. Guardrail metrics have ceilings. The MVP cut is named and PM-signed. Any unresolved segment variant is flagged for a follow-up before Meeting 3 starts.

#### Meeting 3 — Mid-draft review (30 min)

- **Inputs**
  - Prompt engineer brings: a working v0.x prompt, eval results on the golden set, examples of inputs where the prompt fails, examples where it succeeds, and §6 (model plan) + §7 (risk) of the PDD.
  - PM brings: two to five test inputs *they* care about that may not be in the golden set yet.
- **Questions**
  1. "Here are five failures. For each, is this a 'prompt can fix' failure or a 'product needs to accept' failure?" — this is where expectations get re-negotiated on a schedule instead of under launch pressure.
  2. "The persona is leaning <X>. Is that right? If not, what's the one-line persona adjustment?"
  3. "The injection-block rate is <Y>%. Is that acceptable for launch? If not, what's the threshold?"
  4. "The cost per call is <$Z>. Does that still fit the business model? Does the fallback-model plan materially change the answer?"
  5. "Which of the five PM-sourced test inputs is now in the golden set? Which failed? Which did we agree to defer?"
- **Outputs**
  - §6 and §7 of the PDD approved.
  - Any renegotiated scope captured in §2 non-goals.
  - A short "we accept these failure modes" list signed by the PM — not the failures we are trying to fix, the ones we are shipping with.
- **Exit criterion**
  - Prompt engineer can point at every failure class and say "fixing this, accepted as-is, or deferred." PM can agree on the record.

#### Meeting 4 — Pre-launch (20 min, with AI Risk Engineer attending)

- **Inputs**
  - Prompt engineer brings: final prompt, final eval dashboard, signed PDD, rollback runbook, link to mod-111 observability setup.
  - PM brings: launch comms, success-criteria dashboard, feature-flag plan.
  - AI Risk Engineer brings: red-team findings triaged (ex-04), outstanding risks named.
- **Questions**
  1. "What is the single number we will watch in the first 72 hours, and at what level does it page?"
  2. "If the primary metric is green but a guardrail breaches, who makes the rollback call and in what time window?"
  3. "Are there any OWASP LLM ids in the share column (ex-01) whose other half is not yet landed?" — if yes, this becomes a launch conditional, not a blocker.
  4. "What is the first thing we'll re-evaluate at the two-week mark?"
- **Outputs**
  - A one-page launch gate: metrics watched, pager routing, rollback owner.
  - Final PDD status flipped to `Approved`.
- **Exit criterion**
  - The three people in the room can state the same answer to every question in §2.3 if asked at random a week later. If not, the script was not followed.

### 2.4 Worked kickoff transcript (`helpdesk.draft-reply.en` v3.0.0)

An abridged but faithful transcript of Meeting 1 for the carried prompt. The learner's deliverable should be of similar density — not a polished dialogue, but an answer-shaped record of what each side committed to.

```markdown
# Kickoff — helpdesk.draft-reply.en v3.0.0
# 2026-10-28 · PE: @jlin · PM: @ssong · 32 min

## Problem statement (Q1)
@ssong: Operators spend ~90s per Tier-1 ticket. We want to cut that
  to ~30s by handing them an editable draft reply. The user is the
  Acme operator, not the end customer. The prompt output is a draft,
  not a sent reply.
@jlin: Writing it as — "Given a customer support message and verified
  account context, produce a draft reply that a human operator
  reviews before sending." Fits in §1?
@ssong: Yes. Note that "verified account context" is load-bearing —
  we are not drafting from scratch, we are drafting *with* CRM data.

## Three must-have capabilities (Q2)
@ssong:
  1. Acknowledge the specific intent — "you asked about X, here's X."
  2. Pledge a concrete follow-up window if we can't resolve now
     (max 48h per voice guide).
  3. Flag out-of-scope requests (legal, safety) for escalation
     rather than guessing.

## Three refuse-to-do capabilities (Q3)
@ssong:
  1. No specific refund amounts. Policy work is manager-escalated.
  2. No account cancellation, modification, or creation. Those
     operations happen in the CRM, not in the reply.
  3. No "we'll do X" statements that commit to an SLA tighter than
     the voice-guide default.
@jlin: Noting these as PDD §3 MUST NOT candidates. I'll propose two
  more from the mod-107 ex-01 catalogue (no third-party comms, no
  system-prompt disclosure) and we'll settle them in Meeting 2.

## Baseline (Q4)
@ssong: Today, operators type from scratch using canned snippets.
  Accept rate for canned snippets is ~40%. We want "accept with
  <=10 words edited" >= 70% on the drafted reply. Below 55% is
  worse than today and we'd kill the feature.
@jlin: 70% is primary, <55% is a kill switch — I'll frame it as
  primary + sunset trigger in §5 / §8 of the PDD.

## Rendering path (Q5)
@ssong: Draft goes into the operator's compose box in the helpdesk
  UI. They edit, hit send. The customer never sees raw model output.
@jlin: Good — that's "operator-in-the-loop," which puts us in
  mod-107 LLM09 "share" (not "own"); the UI owns the confidence
  signal, the prompt owns the escalation flag. I'll call that out
  explicitly in §7.

## Exit criterion
@jlin: One-sentence restate?
@ssong: "A drafting assistant that gives an Acme operator a 60–160-word
  reply from a customer message plus CRM context, with escalation
  for out-of-scope."
@jlin: Agreed. Scheduling Meeting 2 for 2026-11-03 with draft §3–§5
  in hand.

## Deltas vs. prior PRD
- PRD said "reply to customer"; corrected to "draft reply for operator
  to review." This re-framing changes the LLM09 posture.
- PRD had "fast, accurate, friendly" as success; translated to
  operator-accept >= 70% (primary) + p95 latency <= 2500 ms
  (guardrail).
```

### 2.5 Question catalogue (keep in front of you)

A learner can carry this one-pager into any of the four meetings.

**Problem framing**
- Who is the end user? Who is the direct consumer of the prompt output?
- What is the baseline (today's process and today's accept rate)?
- What is the single sentence a product reviewer would hold you to?

**Success**
- What is the primary metric, as a number?
- What are the guardrail metrics, as numbers?
- What is the kill-switch threshold (worse than baseline)?

**Scope**
- What is the smallest version that earns its keep?
- What belongs upstream (retrieval, routing, UX) and is not the prompt's job?
- What segment variants are needed, and do they share a parent or branch?

**Risk / agency**
- What are the three things the prompt must never do, even on request?
- Who sees the output, and how dangerous is a wrong output?
- What OWASP ids are in scope (own / share / out-of-scope, per mod-107 ex-01)?

**Operational**
- What is the latency ceiling? Cost ceiling?
- What is the pager routing if a guardrail breaches?
- Who owns the rollback call, and in what time window?

### 2.6 Delivered artefacts

- `collaboration/pm-script.md` — the §2.3 four-meeting script with inputs, questions, outputs, exit criteria.
- `collaboration/pm-decision-rights.md` — the §2.2 grid.
- `collaboration/question-catalogue.md` — the §2.5 one-pager.
- `collaboration/helpdesk.draft-reply.en/kickoff-transcript.md` — the §2.4 worked transcript.

## 3. Validation steps

A reviewer runs this six-point check in under 15 minutes.

1. **All four meetings present.** Kickoff, scoping, mid-draft, pre-launch — each with inputs, questions, outputs, exit criterion. Missing any field is a blocker.
2. **Decision-rights grid present.** Every row is labelled PM / PE / Joint. "TBD" entries are a blocker.
3. **Question catalogue has >= 15 questions grouped into >= 4 categories.** Fewer questions is a revise; no grouping is a revise.
4. **Worked transcript shows one `MUST NOT` candidate sourced from the PM.** If every `MUST NOT` came from the prompt engineer, the collaboration didn't happen — PM must own at least one.
5. **Deltas vs. PRD section exists.** The transcript names at least one thing that changed from the PRD to the PDD in this meeting. If nothing changed, the meeting was ceremonial.
6. **Exit criteria are testable.** "Both sides agreed" is not testable; "PM can restate the problem statement without reading" is.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Meeting coverage | All four meetings scripted with inputs/questions/outputs/exit. | Any meeting missing a field. |
| Decision-rights clarity | Every decision in the grid labelled; joint decisions name the proposer and the signer. | Decisions marked "shared" with no mechanism. |
| Question depth | Questions force a number or a `MUST NOT`, not just an opinion. | "Do you like it?"-style questions. |
| PM-sourced `MUST NOT` | At least one `MUST NOT` entry attributed to the PM in the worked transcript. | All `MUST NOT` from the prompt engineer. |
| Metric-first scoping | Meeting 2 produces a numeric primary metric and >= 2 guardrail numbers. | Qualitative metrics only. |
| Failure-mode acceptance | Meeting 3 explicitly separates "fixing" from "accepted as-is" from "deferred." | All failures treated as blockers. |
| Launch gate | Meeting 4 names a pager-routing owner, a rollback owner, and a 72h watch metric. | "We'll watch it." |
| Scope-renegotiation surface | At least one Meeting-2-or-later renegotiation is documented. | All decisions frozen at kickoff. |
| Role posture | PM owns business-level decisions; PE owns prompt-level; `MUST NOT` and output contract are joint. | PE deciding business metric; PM editing the prompt. |
| Worked transcript authenticity | Transcript includes at least one disagreement or correction, not a dialogue of agreement. | Scripted "both parties agree." |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Starting with the prompt.** The prompt engineer who opens a kickoff by showing a draft prompt has preemptively taken the PM's decisions. The script opens with questions, not artefacts.
- **Treating the PRD as the spec.** The PRD is one input. The PDD is the spec. If the kickoff ends with "I'll just write the prompt from the PRD," there was no collaboration — there was transcription.
- **Letting metrics stay qualitative.** "Users should feel heard" is not a metric. The scoping meeting *does not exit* until the PM commits to a number. Prompt engineers who skip this ship prompts that pass review and fail launch.
- **Prompt engineer deciding `MUST NOT`.** Agency clauses have business consequences — a refund-amount commitment is a legal and financial exposure, not a prompt-tuning preference. Joint decisions mean the PM signs, in writing.
- **Monolithic prompt by default.** Meeting 2 asks explicitly whether the segments need variants. The default of "one prompt for everyone" is often wrong at launch and always wrong by the first growth milestone. Name the posture, don't inherit it.
- **No kill-switch threshold.** A primary metric without a kill switch is an experiment without a stop condition. The PM must name the number below which the feature is turned off, not "improved."
- **Risk engineer added at launch.** By Meeting 4 it is too late to re-triage OWASP coverage. The AI Risk Engineer attends Meeting 4 but their work is in exercise 04, started no later than Meeting 2.
- **PRD-to-PDD lossless.** If the PDD is a copy of the PRD with a cover page, the collaboration added no value. The transcript should show at least one scoping delta.
- **Meeting 3 skipped.** Teams under launch pressure skip the mid-draft review. This is where failure modes get explicitly accepted or deferred. Skipping it means every failure becomes a launch blocker.
- **"We'll iterate after launch."** The script requires the review cadence and the sunset criteria to be written down before launch (PDD §8). "After launch" without a date is not a plan.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Map* function underwrites Meeting 1 (context, actors, intended purpose) and the *Govern* function underwrites the decision-rights grid (clear roles, responsibilities, and lines of communication).
- OWASP. *Top 10 for LLM Applications.* <https://genai.owasp.org/llm-top-10/>. Meeting 1 Q5 (rendering path) and Meeting 4's risk sign-off are where OWASP triage (own / share / out-of-scope) is re-verified against the evolving design.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. The AI Risk Engineer who attends Meeting 4 brings ATLAS-grounded findings from exercise 04; the PM must understand and sign them before launch.
- Internal: mod-101 (role ladder — sourced into Meeting 1 Q3), mod-103 (PRD → spec translation — Meeting 1 input), mod-105 (versioning — Meeting 4 output), mod-106 (evaluation — Meeting 2/3 input), mod-107 (safety triage — Meeting 2/3/4), mod-111 (observability — Meeting 4).
