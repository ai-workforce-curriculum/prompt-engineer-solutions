# Exercise 04 — Decomposed Prompt vs Single-Turn — Decision Memo

## 1. Solution overview

Goal: write a **decision memo** that argues — in spec-language — for either a **single-turn prompt** or a **decomposed pipeline** for a specific feature, and that a reviewer can accept or reject without re-deriving the trade-offs. The deliverable is a short, structured document; the learning is naming the decision criteria and applying them to the feature at hand.

This solution delivers:

- a **worked memo** for `helpdesk.draft-reply.v1` so the criteria are applied, not just listed;
- the **decision criteria** (eight axes) a Prompt Engineer uses to pick between single-turn and decomposed;
- a **side-by-side comparison** showing the same feature argued both ways so the memo's recommendation has a visible counter-factual;
- a **recommendation** with a signature gate, an eval contingency, and a revisit date;
- a **rubric** that marks the memo's *decision quality*, not whether it agreed with this solution's recommendation.

Scope boundary: this is a decision document, not an implementation. The actual authoring of the chosen variant is exercise-02 (single-turn) or module 102 exercise-04 (decomposition). Here the output is the written argument.

## 2. Worked answer or implementation

### 2.1 The worked feature (so the memo has a surface)

The memo argues about `helpdesk.draft-reply.v1`, the feature whose spec is in exercise-01. The feature's constraints are:

- p50 ≤ 600 ms, p95 ≤ 1500 ms (single composer round-trip budget).
- Cost ceiling tracked as $/1000 drafts.
- Output has five fields: `intent`, `draft`, `citations`, `needs_human`, `needs_human_reason`.
- Behaviour includes classification (intent), retrieval grounding (citations), generation (draft), and safety (needs_human triggers).
- Audit trail required per draft; at least one safety flag populated by a downstream validator.

### 2.2 The eight decision axes

A Prompt Engineer's memo weighs the decision along these eight axes. Each axis has a direction: an answer favours either single-turn or decomposed.

| Axis | Question | Favours single-turn when… | Favours decomposed when… |
|---|---|---|---|
| A1. Latency budget | What is the p95 end-to-end budget? | Tight (< 1.5 s total) | Loose (≥ 2–3 s, or async / review-queue) |
| A2. Per-stage metrics | Do we need separate metrics per sub-task (e.g., classification accuracy vs. generation quality)? | No; aggregate quality is enough | Yes; each stage has a different eval set |
| A3. Deterministic validators | Can a validator between stages catch failures the model repeats? | No obvious validator | Clear validator exists (enum check, verbatim-span check, regex) |
| A4. Mixed cost/tier | Would stages benefit from different models / providers? | No; one tier fits all | One cheap stage + one expensive stage is strictly better than one middle-tier stage |
| A5. Retry/branching granularity | Can a single stage be retried without re-running the whole prompt? | Retry the whole call is fine | A stage failure is common and expensive to re-run globally |
| A6. Trust boundaries | Does the prompt ingest untrusted content that needs isolation from later reasoning? | One pass over all content is acceptable (closed outputs) | Early stage sanitises/classifies before untrusted data reaches a reasoning stage |
| A7. Observability / audit | Does the audit require inspectable intermediate representations? | Final output + trace is enough | Intermediate JSONs must be stored for compliance |
| A8. Operational complexity | Are the team + infra ready for multi-call orchestration, retries, timeouts? | Not yet; keep the moving parts small | Platform supports pipelines; team has the appetite |

Axes A1, A2, A3 are decisive — if two of them point to decomposed, decomposition almost always wins. A4–A8 are tie-breakers.

### 2.3 Applying the axes to `helpdesk.draft-reply.v1`

| Axis | Finding for this feature | Direction |
|---|---|---|
| A1 Latency | p95 ≤ 1.5 s end-to-end. Each extra call costs ≥ 150 ms (network + decode). | Single-turn |
| A2 Per-stage metrics | We need per-intent routing accuracy AND draft quality AND citation verbatim-match; three different eval sets already exist in exercise-02. | Decomposed |
| A3 Validators | Validators exist: enum check on intent; verbatim-span check on citations; length check on draft. | Decomposed |
| A4 Mixed tiers | Intent classification is cheap and well-served by a smaller model; draft generation needs the larger tier. | Decomposed |
| A5 Retry/branching | Intent misclassification is rare; draft length violations are the retry we see most. Local draft-retry is better than full pipeline retry. | Decomposed (soft) |
| A6 Trust boundaries | The ticket body is untrusted. A classify-first stage that short-circuits injection and non-English before the generation stage sees the data is a hard safety win. | Decomposed |
| A7 Observability | Spec §G already requires intermediate fields in the trace (intent, citations, draft). | Decomposed |
| A8 Ops complexity | Platform supports chained calls; the team has shipped a two-stage prompt before. | Decomposed |

Seven of eight axes point to **decomposed**. The single axis pointing to single-turn (latency) is the hard one, and it is where the memo spends most of its argument.

### 2.4 The latency argument (where the memo does its work)

The naive decomposed layout is:

```
ticket ─▶ [classify intent] ─▶ [retrieve policy] ─▶ [generate draft + citations] ─▶ out
```

Three sequential LLM calls blow the p95 budget. The memo therefore proposes a layout that preserves decomposition where it earns its keep *and* fits in budget:

```
                    ┌─────────────────────────┐
ticket ─▶ [classify intent]  ──(enum)──▶ [generate draft + citations] ─▶ out
                    │                            ▲
                    └─▶ [retrieve policy] ───────┘   (parallel with classify;
                                                     scoped to inferred intent
                                                     with a safe default of
                                                     "both policies")
```

Key moves:

- **Stage 1 (classify + retrieve) runs in parallel.** The classifier is a cheap model; retrieval is non-LLM. Their wall-clock is max(classify, retrieve), not sum.
- **Short-circuit intents bypass generation.** `escalate`, `defer`, and non-English cases emit a deterministic templated draft and skip the generation call entirely. Short-circuit paths serve a large fraction of tickets at < 400 ms.
- **Stage 2 (generate) runs only for the subset that needs a free-form draft.** It uses the larger model and the retrieved policy spans.
- **Safety validation is a post-stage deterministic step**, not a model call.

Expected latency (worked with Elena's current platform numbers, cited in the memo as owner-supplied, not invented):

- Short-circuit path (intent ∈ {escalate, defer, unknown} or non-English): p95 ≤ 400 ms. Represents the fraction of tickets Support Ops has estimated as "no draft needed" (owner: Priya).
- Draft path: classify + retrieve + generate ≤ 1200 ms p95 under current model-serving targets.
- End-to-end p95 remains under 1500 ms if the generate stage is streamed to the composer.

The memo flags one risk explicitly: if the generate stage latency regresses, the pipeline's p95 trips the budget before the classify stage is to blame; mitigation is a streaming-first integration and a latency SLO on the generate stage owned by Engineering.

### 2.5 Side-by-side comparison

The memo includes a short side-by-side so the reviewer sees the counter-factual at a glance. The purpose is not to be fair; it is to force the recommendation to survive contact with the alternative.

| Property | Single-turn | Decomposed (proposed layout) |
|---|---|---|
| p50 latency | ≈ 500 ms | ≈ 500 ms (short-circuit) / ≈ 900 ms (draft) |
| p95 latency | ≈ 900 ms | ≈ 1400 ms (streamed) |
| Classification accuracy | Entangled in final-draft metric | Measurable directly (intent eval set) |
| Verbatim citations | Hard to enforce; prompt rule only | Enforced by deterministic validator |
| Injection isolation | Single pass over untrusted text | Classify stage can short-circuit before a reasoning stage sees it |
| Retry cost | Entire prompt | Local to the failing stage |
| Audit payload | Final JSON + model-generated reasoning | Final JSON + stage intermediates |
| Complexity | One prompt, one call | Two LLM calls + validator steps |
| Observability surface | One trace row per call | One trace row per stage + a composite row |

The single-turn version's one advantage — p95 — is marginal (500 ms headroom) and comes at the cost of five of the seven decisive axes. The memo therefore recommends decomposition.

### 2.6 The memo itself (the deliverable)

The memo is one page. Everything above is the working document; the deliverable is below. The learner submits this file.

```
DECISION MEMO — helpdesk.draft-reply.v1
Author: Prompt Engineer                        Date: YYYY-MM-DD
Signatories: PM, Design, Eng, Prompt Eng

RECOMMENDATION
  Ship v1 as a decomposed pipeline with (a) a parallel
  classify+retrieve stage, (b) a short-circuit path for
  non-drafting intents, and (c) a draft-generation stage that
  runs only for refund / replace / apologise intents. Validators
  (enum, verbatim-span, length) sit at the stage boundaries.

WHY
  Seven of eight decision axes favour decomposition for this
  feature. The exceptions are managed; see RISKS below.

  Decisive axes:
    - Per-stage metrics are already specified in exercise-02's
      eval set (intent, citations, draft length).
    - Deterministic validators exist for every stage boundary.
    - Trust boundary: classify-stage short-circuits injection,
      non-English, and non-support content before the generation
      model sees the untrusted body.
    - Audit requires intermediate representations.

  Tie-breakers all point to decomposed:
    - Intent model can be a cheaper tier; generation is the
      larger tier. Expected cost delta vs. single-turn on a large
      model: favourable, but numeric estimate deferred to
      Eng/Finance (owner: Elena, Priya) before launch -2 weeks.
    - Retries are stage-local.

ALTERNATIVE CONSIDERED
  Single-turn prompt returning the five-field schema in one
  call. Rejected because: (i) ties classification accuracy to
  draft quality in evaluation, (ii) cannot enforce verbatim
  citation spans without a post-hoc validator that re-opens the
  trust-boundary problem, (iii) does not offer a short-circuit
  for non-drafting intents.

LATENCY CONTINGENCY
  Decomposed p95 target: 1400 ms streamed, against a budget of
  1500 ms. The margin is 100 ms. Launch is blocked until the
  generate-stage SLO (owner: Eng) is signed. If the SLO slips,
  we revert to a hybrid: classify stage retained, draft stage
  inlined into a single larger call. The hybrid loses the
  verbatim-citation validator, so the memo explicitly notes
  this as a known-bad fallback.

SIGNATURE GATE (from exercise-03's scope contract)
  Changing this decision (collapsing stages, dropping classify,
  removing a validator) requires all four signatures.

REVISIT DATE
  Launch + 4 weeks. Triggers for earlier revisit:
    - Generate-stage p95 regression > 10%.
    - Intent eval accuracy drops below 0.85 (threshold from
      exercise-02 eval plan).
    - A new intent enum value is proposed (scope extension).

NOT PROPOSED, EXPLICITLY
  - Three-stage pipeline (classify → retrieve → generate,
    sequential). Breaks latency budget.
  - Self-consistency over N draft samples in v1. Deferred to
    v2 under the calibration workstream.
  - ReAct / tool-use for policy search. Policies live in a
    pinned-revision file; retrieval is deterministic.
```

### 2.7 Worked counter-example (when the same memo flips)

To show the criteria are not biased, consider a different feature: a weekly compliance report that samples 100 tickets and critiques the drafts.

| Axis | Finding for the compliance report | Direction |
|---|---|---|
| A1 Latency | Batch job; runs overnight. | Decomposed (loose) |
| A2 Per-stage metrics | A single quality score per sampled ticket is sufficient; the critic reads the whole draft. | Single-turn |
| A3 Validators | Validator between a "find defect" stage and a "write critique" stage would re-use the model; no deterministic middle. | Single-turn |
| A4 Mixed tiers | One pass by the large model is simplest. | Single-turn |
| A5 Retries | Batch retry fine. | Single-turn |
| A6 Trust | Inputs are internal, trusted. | Single-turn |
| A7 Audit | One critique document per ticket; no intermediates needed. | Single-turn |
| A8 Ops | Batch worker already exists; simpler is cheaper. | Single-turn |

Seven of eight axes favour single-turn. The learner's memo for that feature should recommend single-turn with equal confidence, and should not inherit the decomposition bias from a different feature. The exercise is applying the axes, not defending a predetermined outcome.

## 3. Validation steps

1. **Axis coverage.** Reviewer confirms the memo applies all eight axes to the target feature. A missing axis is a fail.
2. **Direction per axis.** Each axis has an explicit direction (favours single-turn / favours decomposed / neutral). "Hard to say" is a neutral rating only if justified in one sentence.
3. **Counter-factual present.** The memo explicitly names the rejected alternative and lists its shortcomings. A memo that argues only for its recommendation is a fail.
4. **Budget contingency.** If latency, cost, or tier is the decisive axis in favour of one option, the memo names the fallback for when that constraint slips.
5. **Signature gate reference.** The memo references exercise-03's scope contract and names the gate for changing this decision.
6. **Revisit triggers.** ≥ 2 numeric triggers for early revisit (latency regression %, eval drop, new enum value, cost overrun).
7. **Scope hygiene.** "Not proposed, explicitly" section lists ≥ 2 variants that were not considered on purpose, with the reason.
8. **Length.** The memo fits on one page (roughly 500–700 words). A memo that sprawls has not done the compression that is the exercise.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Axis application | All eight axes applied; each has a finding and a direction. | Axes listed generically; feature-specific findings missing. |
| Decisive-vs-tie-breaker separation | Memo distinguishes decisive axes (A1-A3) from tie-breakers (A4-A8). | All axes weighted equally; no sense of which is load-bearing. |
| Counter-factual | Rejected alternative is named and critiqued in one block. | No alternative; or alternative straw-manned. |
| Contingency plan | When a constraint-decisive axis is tight, memo names the fallback option. | Decision written as if no constraint can slip. |
| Numeric specificity | Latency, cost, retention thresholds use numbers. | "Fast", "cheap", "fine" as qualifiers. |
| Signature gate | References the scope contract and the gate for changing the decision. | Memo stands alone as if no governance exists. |
| Revisit triggers | ≥ 2 numeric triggers for an early revisit. | "Revisit when we feel like it". |
| "Not proposed" hygiene | ≥ 2 explicit non-proposals with reason. | None; memo looks exhaustive and is therefore unarguable. |
| Length discipline | One page, 500-700 words. | Sprawls past a page; repeats sections. |
| Decision quality independent of outcome | Memo would be strong whether it ended on single-turn or decomposed. | Memo reads as advocacy for a predetermined option. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

Important grading note: the recommendation itself is not graded. A memo that recommends single-turn for `helpdesk.draft-reply.v1` with a coherent application of the axes passes. A memo that recommends decomposition without engaging A1 fails.

## 5. Common mistakes

- **Treating "decomposed is modern" as an argument.** Decomposition is a cost, and the memo must defend it against the latency and complexity it buys.
- **Omitting the validator argument.** The strongest reason to decompose is usually that a deterministic validator exists; a memo that does not name the validator is thin.
- **Running three stages sequentially.** Decomposition does not have to be a chain. Classify + retrieve in parallel is often the move that makes the budget. A memo whose pipeline is a straight line usually has not thought about latency.
- **No fallback.** The memo that stakes everything on one SLO being met will be rewritten under incident pressure.
- **No non-proposals section.** Without "here is what we chose not to do and why", the memo pretends to be exhaustive and gets flooded by alternative asks in review.
- **Numbers as adjectives.** "A tight latency budget" is unarguable; "p95 ≤ 1500 ms with 100 ms margin" is.
- **Decomposing for its own sake.** If seven of eight axes point to single-turn (as in the compliance report counter-example), the memo should say so. Decomposition for a 500-word summary task is overhead.
- **Blurring the signature gate.** If the memo does not name who must sign off on reverting this decision, the decision will be reverted silently.
- **Hiding cost.** If a decisive axis is cost and the memo cites no numbers, the finance peer will push back and own the decision anyway.
- **Writing the memo as a diary of the investigation.** The memo is the conclusion with enough argument to survive review. The investigation lives in the working notes.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. The Govern function names the memo pattern: a documented decision, with a signatory group, a revisit cadence, and explicit scope. The axis A6 (trust boundaries) is the Map-function counterpart.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Axis A6 is grounded in Input Manipulation; the classify-stage short-circuit is a defence-in-depth control at the stage boundary.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. The injection-isolation argument in A6 corresponds to ATLAS tactics against the generation stage; decomposition reduces the attack surface available to the larger model.
