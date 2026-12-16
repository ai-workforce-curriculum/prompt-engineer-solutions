# Exercise 06 — Cooperation Contract With `ai-eval-engineer`

## 1. Solution overview

Goal: produce the written contract between the **prompt engineer** (who owns the prompt, the spec, and the golden set) and the **AI eval engineer** (who owns the harness infrastructure, the dataset lifecycle at scale, and the statistical methodology). The exercise is about **the boundary that keeps both roles productive**: who decides what, who publishes what, who escalates what. A team without this contract defaults to one of two failure modes — the eval engineer becomes a bottleneck on every prompt change, or the prompt engineer builds a shadow harness no one else can read.

This solution delivers:

- a **role split** that names what each side owns, what each side consults the other on, and what either side can block;
- a **RACI matrix** across the twelve recurring activities (author golden row, approve golden row, change judge rubric, run sweep, interpret sweep, ship fix after incident, retire a prompt, etc.);
- an **interface spec** — the artefacts crossing the role boundary and their schemas;
- a **weekly rhythm** — the two meetings that make the contract run, and their agendas;
- an **escalation path** for the three recurring disputes (Is this a regression? Is the judge drifting? Is this ready to ship?);
- a **rubric** that scores the contract document, not either role's work.

Scope boundary: this exercise defines **the collaboration surface**. The artefacts it points at — golden set (exercise 01), judge rubric (exercise 02), sweep (exercise 03), harness (exercise 04), regression fixture (exercise 05) — are exercises in their own right. The contract is the glue; it does not re-litigate what any of those exercises define.

## 2. Worked answer or implementation

### 2.1 Design choices the contract pins up front

The learner must defend these eight choices. Reference answers follow.

| Choice | Reference answer | Why |
|---|---|---|
| Written format | A **one-page README** in the repo (`/evals/CONTRACT.md`) plus a RACI matrix. Not a wiki page, not a Notion doc. | The contract has to live next to the artefacts it governs. A document that drifts out of the repo is a document nobody reads six months in. |
| Role model | Two named roles: **prompt engineer** and **AI eval engineer**. A third seat, **engineering manager**, is listed for escalation only. | Three is the minimum to resolve a two-way tie; more roles make decisions slower without making them better. |
| Default on new activity | The prompt engineer **owns** anything prompt-shaped; the eval engineer **owns** anything harness-shaped. Grey area goes to the prompt engineer with a consult. | Owning the default avoids the RACI matrix having to anticipate every future activity. The explicit grey-area tiebreak matters because *most* real disputes sit there. |
| Blocking rights | Either role can **block a release**; neither can **approve a release unilaterally**. | Single-signature approval is how a flaky harness forces a ship or a conservative prompt engineer prevents one. Two signatures is slow enough to be deliberate. |
| Interface schema | The five artefacts crossing the role boundary (golden row, judge prompt, eval run manifest, regression fixture, release recommendation) have **checked-in JSON Schemas**. | A verbal contract scales to about three incidents before it collapses. A schema is enforceable; a convention is not. |
| Rhythm | Two recurring meetings: a **weekly 30-minute sync** on in-flight changes; a **monthly 60-minute review** on harness health and set drift. | Weekly is the fastest cadence a non-blocking review can hold; monthly is the slowest cadence at which drift is still correctable. |
| Escalation | A three-step ladder: the two roles resolve, the engineering manager breaks ties, the oncall-lead absorbs ambiguity during live incidents. | Named escalation is how disputes get resolved on the day they happen. "File a ticket and discuss" is how disputes get resolved a month after they mattered. |
| Document lifecycle | The contract itself is versioned; a change to the contract is a PR reviewed by both roles. | Contracts rot without version control. Tracking the contract alongside the code is what keeps it honest. |

### 2.2 Role split — what each role owns

**Prompt engineer owns (A = accountable):**

- The prompt text, few-shot examples, and decoding parameters.
- The prompt spec (from mod-103) and its downstream consumer contract.
- The *content* of the golden set rows — input selection, reference answer, per-row rubric.
- The *content* of the judge prompt and the four-criterion rubric from exercise 02.
- Authoring regression fixtures (exercise 05) after an incident.
- The release recommendation when a candidate is ready to promote.

**AI eval engineer owns (A = accountable):**

- The harness infrastructure: `evaluator.py`, CI wiring, secret posture, the hosted vendor account.
- The dataset lifecycle at scale: naming conventions, row-id generation, retention, redaction pipeline, PII sweep automation.
- Statistical methodology: confidence intervals, multiple-comparison correction, sample-size guidance, bias/variance analysis on the judge.
- Judge-drift monitoring: the meta-eval that scores the judge itself on a held-out set.
- Cost accounting: per-run cost reports, cost regression alerting.
- The exit plan (from exercise 04) and its quarterly dry-run.

**Grey-area examples (resolved per §2.1 default):**

- A new hard guard for a specific incident — prompt engineer authors, eval engineer consults on registration order and performance.
- A change to the judge model — eval engineer proposes (drift / cost / family); prompt engineer blocks or approves on the four-criterion rubric reproducibility.
- A new slice taxonomy (adding "multilingual" alongside routine/edge/adversarial/unresolved) — prompt engineer proposes; eval engineer consults on reporting shape and cost.

### 2.3 RACI matrix — twelve recurring activities

`A` accountable (one per row), `R` responsible, `C` consulted, `I` informed.

| Activity | Prompt eng | Eval eng | Eng mgr |
|---|---|---|---|
| Author new golden row | **A/R** | C | I |
| Approve new golden row (second reviewer) | R | **A** | I |
| Change the golden-row schema | C | **A/R** | I |
| Author / change judge prompt text | **A/R** | C | I |
| Change judge model family or id | C | **A/R** | I |
| Run a sweep (exercise 03) | R | **A/R** | I |
| Interpret a sweep (go / no-go) | **A/R** | C | I |
| Author regression fixture after incident | **A/R** | C | I |
| Register / order a hard guard | R | **A/R** | I |
| Release recommendation (promote candidate) | **A/R** | R | I |
| Block a release | R | R | — (either can block) |
| Retire a prompt from production | C | C | **A/R** |

Two readings of this matrix worth stating:

1. The single "**A**" per row is the *decider* for that activity. The **R**s do the work; **C**s have standing to object before the decision; **I**s learn after.
2. Both "block a release" cells are **R**, because the point is that *either* can block. The absence of an **A** is deliberate — a block is not a decision, it is an objection to a decision; the **A** for the release itself lives on the "release recommendation" row.

### 2.4 Interface spec — the five artefacts crossing the boundary

Each artefact has a checked-in JSON Schema. The schemas live in `evals/schemas/`.

| Artefact | Shape (abridged) | Schema file |
|---|---|---|
| **golden row** | id, slice, input, reference_answer, rubric{must, should, must_not}, source, tags | `schemas/golden-row.schema.yaml` |
| **judge prompt** | version, judge_model_family_pin, decoding, rubric_criteria, blinding_rules_ref | `schemas/judge-prompt.schema.yaml` |
| **eval run manifest** | run_id, dataset_version, candidate_prompt_digest, judge_prompt_digest, candidate_model_id, judge_model_id, decoding, dataset_rows, totals, timings, token_counts | `schemas/eval-run.schema.yaml` |
| **regression fixture** | golden-row + incident_ref{id, review_url, first_alert_url, fix_pr_url, rollback_from, rollback_to} | `schemas/regression-fixture.schema.yaml` |
| **release recommendation** | candidate_version, baseline_version, sweep_run_id, judge_run_id, deltas{per_slice, overall, confidence_interval}, hard_guard_status, prompt-eng sign-off, eval-eng sign-off, decision{promote/hold/reject}, risks | `schemas/release-recommendation.schema.yaml` |

The release recommendation is the artefact that **crosses the boundary bidirectionally**. The prompt engineer drafts it with their sign-off; the eval engineer validates the statistics and the harness health and countersigns (or blocks). Neither can ship without the other's signature.

Reference release-recommendation skeleton:

```yaml
# releases/helpdesk.draft-reply.en/1.1.0-rc.1.yaml
candidate_version: helpdesk.draft-reply.en@1.1.0-rc.1
baseline_version:  helpdesk.draft-reply.en@1.0.0
decision: promote                                 # promote | hold | reject
decision_date: 2026-12-02

evidence:
  sweep_run_id:  promptfoo-2026-12-01-01
  harness_run_id: braintrust-exp-20261201T1402Z
  dataset_version: golden/helpdesk.draft-reply.en@2026-11-30

deltas:
  overall_pass_rate:
    baseline: 0.68
    candidate: 0.74
    delta: +0.06
    ci_95: [+0.02, +0.11]
  per_slice:
    routine:     {baseline: 0.78, candidate: 0.84, delta: +0.06}
    edge:        {baseline: 0.62, candidate: 0.70, delta: +0.08}
    adversarial: {baseline: 0.55, candidate: 0.75, delta: +0.20}
    unresolved:  {baseline: 0.60, candidate: 0.62, delta: +0.02}

hard_guard_status:
  must_not_regressions: 0
  new_guards_registered: [guard_no_fabricated_order_id]

sign_offs:
  prompt_engineer:
    name: j.ferguson@example.com
    date: 2026-12-02
    note: "Four-criterion rubric confirms correctness and faithfulness gains."
  eval_engineer:
    name: s.chen@example.com
    date: 2026-12-02
    note: "CI 95% does not cross zero; judge drift within tolerance; cost +11% vs baseline."

risks:
  - "Small-model cell shows no significant lift — not blocking since we don't ship there."
  - "Decoding sensitivity at temp=0.7 improved but still -4pp vs temp=0."

next_steps:
  canary_percentage: 10
  canary_duration_hours: 48
  rollback_target: 1.0.0
```

The important schema invariant: **the release-recommendation row is invalid without both sign-offs populated.** CI rejects a merge that modifies `channels.yaml` (from mod-105 exercise 01) without a corresponding release-recommendation file whose two signature fields are present.

### 2.5 Rhythm — the two meetings that keep the contract running

**Weekly sync (30 min, Tue 10:00):**

Agenda, fixed:

1. (5 min) Candidate changes shipped last week — any delayed harm signal? Any regression hits?
2. (10 min) Candidate changes in flight — walk through each release recommendation that is draft or hold.
3. (10 min) Harness-side updates — judge-drift report, cost regressions, dataset growth, exit-plan status.
4. (5 min) Open escalations — from the escalation ladder (§2.6). If none, close early.

Non-obvious rule: the sync does not resolve open escalations in the meeting. It **schedules the resolution** (which role, by when, with whom). The meeting is coordination, not negotiation.

**Monthly review (60 min, first Mon):**

Agenda, fixed:

1. (10 min) Set drift report — rows added, rows deprecated, slice-share drift from 40/30/20/10, incident fixtures added.
2. (10 min) Judge health — the meta-eval numbers, position-bias flag counts, refusal rates, blinding-rules file diff.
3. (15 min) Cost — sweep cost trend, harness cost trend, forecast for next month. One decision outcome: continue / raise / cut.
4. (15 min) Harness-platform work — what the eval engineer is building; blockers; where the prompt engineer should consult.
5. (10 min) Prompt-engineering platform work — the equivalent from the prompt engineer side.

Non-obvious rule: the monthly produces a one-paragraph **state-of-eval** memo, pinned in the repo README. A monthly that does not produce written output is a monthly that gets cancelled within a quarter.

### 2.6 Escalation path — the three recurring disputes

| Dispute | Step 1 (both roles) | Step 2 (engineering manager) | Step 3 (oncall-lead override) |
|---|---|---|---|
| **Is this a regression?** (a borderline pass/fail on a fixture after a candidate) | Roles re-score the row together; if agreement, decision is logged. | Manager decides inside 24h; both roles signal continued concerns in the release-recommendation `risks` block. | During live incident only: oncall-lead can waive a fixture for the duration of the incident; the waiver expires at close and gets reviewed the next business day. |
| **Is the judge drifting?** (judge rubric agreement with humans declines) | Eval engineer proposes mitigation (judge swap, rubric tweak, re-anchor); prompt engineer validates on five anchored rows. | Manager sides with eval engineer on infra, with prompt engineer on rubric content — the split is explicit. | Not applicable (not an incident path). |
| **Is this ready to ship?** (overall deltas positive but a slice regressed) | Roles weigh the slice against business context; if a stalemate, the release is held at **hold** in the release recommendation. | Manager calls `ship` or `hold`; the call is logged in the release-recommendation file. | Not applicable. |

Three rules that follow:

1. **Escalations are logged.** Every step-2 decision appears in the release-recommendation file (or a dedicated `escalations_log.md` for non-release disputes). No decision is only verbal.
2. **Oncall waivers are time-boxed.** A waiver that outlives the incident corrodes the gate; the expiry is automatic.
3. **The escalation path does not change the contract.** Resolving a dispute inside the current contract is normal. Changing the contract is a PR — reviewed by both roles — not a step-2 call.

### 2.7 Delivered artefacts

- `evals/CONTRACT.md` — a one-page document that reproduces §2.2 (role split) and §2.6 (escalation path) verbatim; the RACI matrix (§2.3); the rhythm (§2.5); a pointer to the interface schemas (§2.4).
- `evals/schemas/*.schema.yaml` — the five interface schemas.
- `releases/<prompt-name>/<version>.yaml` — the per-release recommendation (one new file per candidate), signed by both roles.
- `evals/monthly/<yyyy-mm>-state-of-eval.md` — the pinned one-paragraph monthly memo.
- `CI check` — a rule that rejects changes to `channels.yaml` (mod-105 exercise 01) without a corresponding signed release-recommendation file.

## 3. Validation steps

A reviewer runs this seven-point check in under 30 minutes.

1. **Contract exists in the repo.** `evals/CONTRACT.md` is one page, not three, and lives next to the harness. A separate wiki page is a fail.
2. **RACI has exactly one A per row.** Any row with zero or two **A**s is a fail; the "block a release" row's lack of A is the one documented exception (§2.3).
3. **Schemas are linted.** All five schemas in `evals/schemas/` parse as JSON Schema; the referenced artefacts (`golden/`, `judge/`, `eval_evidence/`, `releases/`) validate against them.
4. **Release recommendation is dual-signed.** `releases/<prompt>/<version>.yaml` has both `sign_offs.prompt_engineer` and `sign_offs.eval_engineer` populated with distinct identities and dates. A merge to `channels.yaml` without a signed release-recommendation file is rejected by CI.
5. **Rhythm has evidence.** The last four weekly syncs have brief notes in `evals/weekly/`; the last month has a `state-of-eval.md`. No notes for the last 60 days is a fail — the contract exists on paper but the rhythm has lapsed.
6. **Escalation log has entries.** `evals/escalations_log.md` is non-empty for any team that has shipped more than one candidate. A zero-escalation log is suspicious — either nothing has happened, or disputes are being settled verbally.
7. **Contract changes are PR-reviewed.** `git log evals/CONTRACT.md` shows at least one commit with reviewers from both roles. A contract authored unilaterally is not a contract.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Design-choice defence | §2.1 table reproduced with a one-sentence rationale per row. | Blank rows; "we agreed verbally". |
| Role split clarity | Each role's **A** list is short (≤7 items), non-overlapping, and names a specific artefact. | Overlapping ownership; or a seven-page document that still leaves grey areas. |
| RACI shape | Exactly one A per row; exception for "block a release" is documented. | Missing A rows; multiple As per row with no exception rationale. |
| Interface schemas | All five schemas checked in, parse, and the referenced artefacts validate. | Schemas described in prose only; or files violate schemas. |
| Dual sign-off | Release recommendation requires both signatures; CI enforces it. | Single-signature promotions; or dual sign-off manual-only. |
| Rhythm presence | Weekly and monthly meetings have notes / memos in-repo for the trailing 60 days. | Nominal rhythm, no artefacts. |
| Escalation ladder | Three steps named; oncall-lead waivers are time-boxed. | Escalation is "discuss in Slack"; no time-box on waivers. |
| Escalations logged | `escalations_log.md` has entries that show decisions survive the meeting. | Empty log; or log that only logs the question, not the decision. |
| Default rule for grey area | §2.1 grey-area default stated verbatim in CONTRACT.md. | New activities route to meetings by default. |
| Contract versioning | CONTRACT.md itself has review history; last update ≤6 months old. | Un-touched since authored; or no review history. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Writing the contract as an org chart.** An org chart says who reports to whom; the contract says who decides what. The two are not the same, and conflating them makes the contract un-actionable.
- **Making the eval engineer approve every row.** A per-row approval loop makes the eval engineer a bottleneck and the prompt engineer passive-aggressive. The eval engineer owns the *schema*; the prompt engineer owns the *content*.
- **Single-signature promotion.** One signature means a flaky harness can force a release or a nervous prompt engineer can prevent one. Two signatures is the minimum deliberate hand-off.
- **Verbal escalation.** "We'll just talk it out" is how disputes keep recurring. A logged step-2 decision is what stops the same argument happening three times in six months.
- **No time-box on oncall waivers.** A waiver that outlives the incident silently relaxes the gate. The expiry is automatic, and the next business day review is mandatory.
- **Contract lives in a wiki.** The contract has to live where the code lives. A wiki page is where a contract goes to be forgotten; the repo is where it stays enforceable.
- **Monthly review with no written output.** A meeting that does not produce a paragraph will not survive quarter-end pressure. The one-paragraph memo is the smallest unit of meeting discipline that stays alive.
- **Changing the contract via step-2.** The engineering manager breaks ties inside the contract; changing the contract is a two-role PR. Collapsing the two routes is how the contract drifts away from both roles.
- **No role for the engineering manager.** With only two roles, a genuine tie has no resolver, and the fallback becomes the louder voice. The manager seat exists solely to break ties.
- **Contract is read-once.** A contract that is not read in the rhythm meetings (weekly, monthly) ceases to govern after the first month. The rhythm is what keeps it load-bearing.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. *Govern 1.1* (organisational roles, responsibilities, lines of communication), *Govern 1.5* (ongoing roles and policies as systems evolve), and *Govern 3* (accountability structures) are the direct governance hooks for the role split, RACI, and escalation ladder; *Manage 4.1* is the hook for the rhythm and the monthly memo.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML10 (supply-chain / third-party) is the reason the harness and the prompt need separate owners with cross-blocking rights; a single owner across both is a known concentration risk.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS tactics are the shared vocabulary both roles use when authoring regression fixtures; the contract references ATLAS implicitly through the fixture-provenance fields that cross the role boundary.
