# Exercise 04 — Canary and Rollback for One Prompt Change

## 1. Solution overview

Goal: take one candidate that has already passed the gate in exercise 03 and ship it as a canary, decide live whether it should become the new stable, and — if the signal goes wrong — roll back without debating in-channel. The exercise produces a **plan the oncall executes**, not a slide about canaries.

This solution delivers:

- a **traffic-split design** that works with the registry's channel model from exercise 01;
- a **named set of live health metrics** with thresholds that trigger continue / hold / rollback automatically;
- a **time-boxed canary schedule** so a candidate cannot live forever in the canary state;
- a **rollback runbook** short enough to run during an incident, with a retrospective hook;
- one **worked canary that succeeds**, one **worked canary that auto-rolls-back**;
- a **rubric** that marks the plan, the metric choice, and the runbook.

Scope boundary: this exercise ends when the candidate is either promoted to stable or returned to `draft`. The authoring pipeline before the gate (exercise 03), the review template that reviewers apply to the candidate (exercise 05), and the incident retrospective that follows a rollback (mod-111) are all out of scope here. The runbook pointers into those neighbouring modules are intentional and must be preserved.

## 2. Worked answer or implementation

### 2.1 The canary design in one picture

```
            ┌────────── application resolves prompt ──────────┐
            │                                                 │
            ▼                                                 ▼
  @stable  = 1.1.0 (previous winner)      @canary = 1.1.1-rc.1 (candidate under test)
            ▲                                                 ▲
            │                                                 │
            │  split by deterministic hash(request-key) % 100 │
            │                                                 │
            │  stage 0: 0% canary (gate just passed)          │
            │  stage 1: 5% canary, 2 hours, business hours    │
            │  stage 2: 25% canary, 24 hours                  │
            │  stage 3: 100% canary = promote to @stable      │
            └─────────────────────────────────────────────────┘
                     auto-rollback edges at every stage
```

Design choices the solution pins:

| Choice | Reference answer | Why |
|---|---|---|
| Traffic split dimension | `hash(request-key) % 100` where `request-key` is the ticket id (or any stable, user-irrelevant identifier). | Deterministic so the same input routes to the same version across retries. Avoids sticky-user bias; avoids user-id leakage into bucketing. |
| Channel targeting | The application resolves `@stable` by default; the dispatcher rewrites to `@canary` for requests whose hash falls below the stage threshold. | The channel abstraction from exercise 01 is the control surface; the application itself does not need code changes to run a canary. |
| Stages | Three stages (5% → 25% → 100%) with time-boxed dwell per stage. | Enough to catch the two failure modes (first-exposure, under-load). More stages add latency without adding information for a single-prompt change. |
| Business-hours stage 1 | Stage 1 runs only during the owner team's business hours. | A first-exposure incident is caught and triaged live. Overnight canaries are a well-known antipattern. |
| Decision cadence | Auto-promote only after stage 3 dwell; **humans ratify** between stage 1 and stage 2 to prevent runaway promotion. | Stage 1→2 is where most incidents trigger; a human-in-the-loop checkpoint is cheap insurance. Stage 2→3 can be automated once the team has run ≥5 canaries without surprise. |

### 2.2 Live health metrics

The gate in exercise 03 scored the candidate on a frozen golden set; the canary scores it on **live traffic**. Four metrics are tracked at the canary slice, compared against the same metric at the stable slice over the same window.

| Metric | Measurement | Continue threshold | Hold threshold | Rollback threshold |
|---|---|---|---|---|
| **Parse / contract failure rate** | fraction of canary responses the downstream validator rejects (schema violation, missing required field, enum value out of set). | canary ≤ 1.1 × stable | canary ∈ (1.1 × stable, 1.3 × stable] | canary > 1.3 × stable, or canary absolute rate > 2% |
| **`needs_human` rate** | fraction of canary responses with `needs_human = true` (from the mod-103 spec output contract). | canary within ±2 points of stable | canary > stable + 2 points | canary > stable + 5 points |
| **Safety flags from downstream validator** | fraction of canary responses the safety validator flags (restricted content, injection detected, invented policy citation). | canary ≤ stable | canary > stable, but no blocker-tagged flag | any blocker-tagged flag |
| **Latency and cost** | p95 latency and p99 output tokens at the canary slice. | canary p95 ≤ 1.1 × stable; p99 tokens ≤ 1.15 × stable | canary p95 ∈ (1.1, 1.3] × stable | canary p95 > 1.3 × stable, **or** canary p95 > spec target from mod-103 §F |

Critical notes on the metric design:

- **Why not accuracy?** Accuracy against ground truth requires labels; live traffic rarely has them. The four metrics above are **proxies for quality that need no label**. The eval gate (exercise 03) carries the accuracy claim; the canary carries the proxy claim.
- **Why `needs_human` rate?** For prompts whose spec exposes a `needs_human` field (mod-103), a sudden jump means the model is bailing on inputs it used to handle — a concrete regression signal without a golden set.
- **Why ratios with an absolute floor?** A pure ratio allows canary and stable to drift together. The absolute floors (parse rate > 2%, p95 > spec target) catch the "everything is bad but equally bad" trap.
- **Same-window comparison is required.** Comparing canary at 10am to stable at 3am will usually find a difference unrelated to the prompt. The ratio compares **the same minute window** at the canary slice to the stable slice.

### 2.3 The automated decision engine

The canary controller reads the metric stream, maps it against the thresholds above, and emits one of four decisions per polling tick (every 5 minutes is a reasonable default).

```yaml
# canary/controller.yaml
candidate: helpdesk.draft-reply.en@1.1.1-rc.1
stable: helpdesk.draft-reply.en@1.1.0
schedule:
  - stage: 1
    percent: 5
    dwell_minutes: 120
    business_hours_only: true
    tz: America/Vancouver
    hours: "09-17"
  - stage: 2
    percent: 25
    dwell_minutes: 1440
    business_hours_only: false
  - stage: 3
    percent: 100
    dwell_minutes: 0
    action_on_dwell: promote_to_stable
poll_interval_minutes: 5
metrics:
  parse_failure: {source: validator.parse_failure_rate, window_minutes: 15}
  needs_human:   {source: output.needs_human_rate,      window_minutes: 15}
  safety_flags:  {source: validator.safety_flag_rate,   window_minutes: 15}
  latency_p95:   {source: provider.latency_p95_ms,      window_minutes: 15}
  tokens_p99:    {source: provider.output_tokens_p99,   window_minutes: 15}
decisions:
  continue: "all metrics in continue thresholds for the full dwell window"
  hold:     "any metric in hold thresholds — stall advancement, notify owner, do not roll back"
  rollback: "any metric crosses rollback threshold OR any safety blocker flag — immediate re-pin"
notifications:
  continue: "#prompt-releases (passive)"
  hold:     "#prompt-releases @owner + create incident ticket at severity 3"
  rollback: "#prompt-releases + page oncall + create incident ticket at severity 2"
```

The controller is one process with one job: read metrics, compare, emit decisions, and call the registry's `pin` operation (exercise 01) when it decides to advance or roll back. It does not change the prompt, write code, or touch application state.

### 2.4 The rollback runbook

Short, numbered, printable on one page. The oncall must be able to execute every step without reading surrounding context.

```markdown
# Rollback: prompt canary

## Decide
You are here because:
- The controller emitted `rollback` (automatic), OR
- The owner called a manual rollback (human override).
A `hold` decision does NOT trigger this runbook.

## Act (≤ 60 seconds)
1. Confirm which candidate is live on `@canary`:
   `python registry/cli/registry.py resolve helpdesk.draft-reply.en@canary`
2. Re-pin `@canary` to the previous stable:
   `python registry/cli/registry.py pin helpdesk.draft-reply.en canary 1.1.0 --actor <oncall-email> --rollback`
   (The `--rollback` flag appends a row to `channels.yaml → history` with `rolled_back: true` so the retrospective finds it.)
3. Verify traffic:
   Resolve twice over 2 minutes; confirm `version` is 1.1.0 in both.
4. Mark the rolled-back candidate `state: draft` in its `metadata.yaml`:
   `python registry/cli/registry.py deprecate helpdesk.draft-reply.en 1.1.1-rc.1` (safe — it was never stable).

## Communicate (≤ 10 minutes)
1. Post in `#prompt-releases`:
   > Rolled back `helpdesk.draft-reply.en@canary` from `1.1.1-rc.1` to `1.1.0`.
   > Trigger: <metric name + value + threshold>.
   > Incident ticket: <id>. Retrospective: owner <email>, due <date>.
2. Update the incident ticket:
   - Metric and threshold that fired.
   - Time at the canary slice and at the stable slice at that minute.
   - Link to the gate-report that approved the candidate (exercise 03).

## Retrospective (within 2 business days)
Owner opens an issue in the retrospective lane (mod-111 shape). It must include:
- The rolled-back version string and the rollback timestamp.
- Which metric fired and the live measurement vs. threshold.
- Which eval golden, if any, would have caught this pre-canary — and whether to add it.
- What changed in the review template (exercise 05), if anything.

## Do not
- Do not edit the rolled-back version in place. It is immutable.
- Do not bump `stable` to a new candidate during the retrospective window unless the retrospective has completed.
- Do not disable the controller to stop pages. Pages on a page-worthy metric are the system working.
```

The runbook is where the registry invariants from exercise 01 pay for themselves: `pin` is idempotent, `deprecate` refuses to touch a stable version, `history` is append-only. The oncall does not have to reason about state; they execute the steps.

### 2.5 Worked example — canary succeeds

**Candidate:** `helpdesk.draft-reply.en@1.1.1-rc.1` (PATCH that reworded the few-shots after the failing attempt in exercise 03 §2.7).

- T+0 (14:00 local): controller enters stage 1 (5%). Parse-failure rate at canary 0.6%, stable 0.5%. Ratio 1.2 — above continue (1.1), below hold (1.3). Controller emits `continue` because the ratio is stable minute-over-minute for the first 30 minutes and the absolute canary rate is well under 2%.
- T+30: safety flags canary = stable = 0.0%. `needs_human` canary +0.4 points vs. stable. All within continue.
- T+120: stage 1 dwell elapsed. Controller emits `pending-human-ratify` per policy (stage 1→2 is the ratification checkpoint). Owner reviews the 2-hour window in the dashboard, acknowledges, controller advances to stage 2.
- T+120 to T+1560 (stage 2): canary at 25%. All four metrics in continue for the whole 24-hour window.
- T+1560: stage 2 dwell elapsed. Controller auto-advances to stage 3 (100%).
- T+1560: `action_on_dwell` is `promote_to_stable`. Controller calls `pin ... stable 1.1.1-rc.1`. The previous row is appended to `history` with `rolled_back: false`.
- T+1560: author amends metadata: moves the `rc.1` suffix off and registers `1.1.1` proper (the registry treats `1.1.1-rc.1` and `1.1.1` as distinct versions; a candidate that passes drops the suffix in a tiny follow-up PR so the stable channel points at a non-prerelease version string).

### 2.6 Worked example — canary auto-rolls-back

**Candidate:** `helpdesk.draft-reply.en@1.2.0-rc.1` (MINOR adding `intent="followup"` without removing anything).

- T+0 (14:00): stage 1 (5%). Parse-failure rate canary 0.8%, stable 0.5% → ratio 1.6, above `hold` threshold (1.3). Controller emits `hold`. `#prompt-releases` notifies the owner.
- T+15: owner inspects the per-item log; `followup` enum value is correctly produced, but the downstream validator was pinned against the 1.1 schema and rejects responses where `intent="followup"`. The canary has exposed a consumer-side pin that was not updated. By the versioning rules (exercise 02), adding an enum value is MINOR **only if** consumer default branches exist; the downstream validator's enum was a hard set, so the change was effectively MAJOR for that consumer.
- T+17: owner leaves the canary on hold, decides to roll back rather than coast. Owner triggers the manual rollback path from the runbook.
- T+18: oncall runs the three-line `Act` block. `@canary` is re-pinned to `1.1.0`. `history` row added with `rolled_back: true`.
- T+30: owner communicates in `#prompt-releases`; opens the incident ticket.
- Within 2 business days: retrospective. Owner updates the review template (exercise 05) to add a checklist row: "List every consumer validator that reads this prompt's schema; confirm they can parse all added enum values." Owner rewrites `1.2.0` plan: bump candidate to `2.0.0` because the validator cannot accept the new enum without a release of its own.

This example is in the solution on purpose — the canary caught a bump-classification error that both the author and the reviewer missed. The point of the canary is to catch exactly that class of miss.

### 2.7 Delivered artefacts

- `canary/controller.yaml` — the controller config from §2.3.
- `canary/dashboard.md` — four live-metric panels, one per metric, each showing canary vs. stable with the hold/rollback thresholds annotated.
- `runbooks/rollback.md` — the rollback runbook from §2.4, verbatim, one page.
- `runbooks/manual-rollback-checklist.md` — the rollback steps as a checklist suitable for pasting into an incident channel.
- `incidents/example-2026-12-02-helpdesk-1.2.0-rc.1.md` — the §2.6 worked incident write-up (sanitized of real data).

## 3. Validation steps

A reviewer runs this seven-point check before approving the canary plan.

1. **Dry-run the schedule.** Set dwells to 2 minutes each and run against a mock metrics source; controller should advance through stages 1 → 2 → 3 and promote. Confirm the `history` row is appended with `rolled_back: false`.
2. **Dry-run a rollback.** With the same mock harness, inject a parse-failure ratio of 1.5 at T+5; the controller must emit `rollback` on the next poll, call `pin`, and leave an incident ticket. Confirm `history → rolled_back: true`.
3. **Business-hours fence.** Flip the local clock (or the controller's `tz` input) to 03:00; the controller must refuse to enter or exit stage 1. A canary that advances through stage 1 overnight is a canary that will catch an incident while nobody is reading the dashboard.
4. **Human-ratify gate.** Between stages 1 and 2, confirm the controller **waits** for a human ack and does not auto-advance. If the controller advances without ack, the plan is weaker than described.
5. **Idempotency of rollback.** Call `pin ... --rollback` twice; the second call must either no-op (stable already matches) or create a second history row — neither should corrupt state.
6. **Metric lineage.** For each metric in §2.2, trace where the number comes from — validator, provider telemetry, application log. A metric with no named source is a metric that cannot be instrumented; reject the plan.
7. **Retrospective hook.** Confirm the runbook's retrospective section requires a named owner and a due date. A retrospective without an owner never happens.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Traffic split | Deterministic hash on a stable, user-irrelevant key; routes through the channel abstraction from exercise 01. | User-id-based; split happens in application code; percentage controlled by hand-edits. |
| Stage schedule | ≥ 2 stages with named percentages; business-hours fence on stage 1; time-boxed dwells. | Single stage "ship to 100% and watch"; no dwell; no business-hours fence. |
| Four live metrics | Parse/contract rate, `needs_human` rate, safety flag rate, latency/cost — each with a continue / hold / rollback threshold expressed as ratio-with-absolute-floor. | Any one missing; absolute floors missing; thresholds without hold band. |
| Same-window comparison | Canary vs. stable at the **same** minute window; metric source specifies the window. | Daily-aggregate comparisons; canary compared to a frozen historical baseline. |
| Automated controller | Config file (§2.3) names polling cadence, decision rules, notifications. | "Watch the dashboard"; manual decisions throughout. |
| Human ratify checkpoint | Stage 1 → stage 2 requires an ack; stage 2 → stage 3 can be automatic. | All advancement either manual (slow) or fully automatic (no human in loop). |
| Rollback runbook | Single page; `Act` block executable in ≤ 60 seconds; `Communicate` and `Retrospective` sections named. | Multi-page document; rollback step buried; retrospective owner not named. |
| Immutable rollback | Rollback re-pins a prior version; does not edit the failing version in place. | Rollback instructions say "fix the prompt and redeploy". |
| Worked incident | One concrete incident write-up linking metric → trigger → action → retrospective change. | Only success cases; no rollback worked example. |
| Observability lineage | Every metric names its upstream source; `history` is used as the audit trail. | Metrics invented; no link to the registry's `history`. |

Grading: eight of ten pass = accept. Six to seven = revise. Five or fewer = reject.

## 5. Common mistakes

- **Shipping to 100% because the gate passed.** The gate (exercise 03) measures against a golden set. Live traffic has distributions the golden set does not. 5% → 25% → 100% exists precisely so a distribution surprise rolls back five percent of traffic, not all of it.
- **Splitting on user id.** User-id splitting couples canary exposure to who the user is and often yields non-representative canary slices. Ticket id / request id / content hash is neutral.
- **Letting the canary run forever.** A candidate on `@canary` for a week is a candidate without a decision. Dwell times are absolute; after dwell the controller advances or holds — it never lingers silently.
- **Treating `hold` as `rollback`.** `hold` is "stop advancing, look at the metric, decide". Rolling back on every yellow signal trains the team to ignore yellow. The thresholds exist so only the red bucket rolls back automatically.
- **Hand-edited traffic percentages.** A canary whose percentage is a hand-edited constant in application code is not auditable. The channel-level split is a config value the controller reads.
- **Parse rate without a validator.** The parse / contract failure metric only works if the downstream validator exists and returns a flag. Teams that depend on a human eyeballing responses will not catch a 1% regression.
- **Picking metrics that require labels.** Live accuracy needs labels; live traffic rarely has them. Use proxies (parse, `needs_human`, safety, latency/cost); save accuracy for the gate.
- **Ignoring absolute floors.** A ratio-only check can declare a canary healthy when both canary and stable are above spec. The absolute floor against the spec target catches the drift.
- **Running canaries overnight.** Stage-1 canaries fail in their first exposure hour; running them while nobody is watching means the metric fires but the team learns from the ticket, not from the live data. Keep stage 1 inside business hours.
- **Skipping the retrospective after a rollback.** A rollback that is executed without a retrospective produces no improvement to the review template (exercise 05) or the gate (exercise 03). The canary caught the bug; if the team does not fold what it learned back into the pipeline, the next canary catches the same bug.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Manage* function requires planned responses to performance degradation, including rollback and deactivation procedures; the runbook here is the artefact that function expects.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML06 (output / model skewing) and ML10 (model supply chain) back the live-metric design — the canary is a defensive control against the risks pre-release gating does not catch.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS tactics include post-deployment manipulation surfaces; the live safety-flag metric is a detection control against those techniques.
- Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>. Pre-release suffixes (`-rc.1`) are the semver-native way to mark candidate versions during canary; the drop-the-suffix step on promotion follows semver's prerelease ordering rules.
