# Exercise 03 — Promptfoo Sweep Across Prompt Variants × Models × Decoding Configs

## 1. Solution overview

Goal: run one carefully scoped sweep that multiplies **prompt variants** by **models** by **decoding configs**, with the golden set from exercise 01 as the row source and the judge rubric from exercise 02 as the scorer. The exercise is about **matrix discipline** — knowing which axes to vary, which to pin, and how to read the result without over-interpreting a single-row delta.

This solution delivers:

- a **`promptfoo` configuration** (`promptfooconfig.yaml`) wired to the exercise 01 golden set and the exercise 02 judge prompt;
- a **matrix spec** with three variants × three models × two decoding configs = 18 cells, and a defended rationale for each axis;
- a **cost-and-time estimate** before the sweep runs — the sweep is the single biggest token-spend in the module;
- a **worked results table** with pass rates per cell and a Bonferroni-corrected pairwise read-out;
- a **triage protocol** for what the sweep's output should and should not be used to justify;
- a **rubric** that scores the sweep configuration, not the prompt under test.

Scope boundary: this exercise is about **running the matrix**. The hosted-vendor harness is exercise 04; adding a regression fixture after an incident is exercise 05; the cross-functional contract with the eval engineer who may own the harness is exercise 06.

## 2. Worked answer or implementation

### 2.1 Design choices the sweep pins up front

The learner must defend these eight choices. Reference answers follow.

| Choice | Reference answer | Why |
|---|---|---|
| Tool | `promptfoo` (open source). | Reproducible on a laptop, config-driven, provider-agnostic, free. The hosted alternatives are exercise 04. |
| Row source | The `golden/<prompt>/rows/*.yaml` set from exercise 01, loaded through a `tests:` glob. | The sweep must run against the same yardstick as every other evaluation in the module; a sweep-specific set makes the result un-comparable. |
| Variant axis | Up to **three** prompt variants: current stable, one candidate, one ablation. | Four or more variants blow up the matrix without proportionate signal. Keep the matrix legible. |
| Model axis | Up to **three** models: one frontier, one mid-tier, one small. One of them must match what production runs on. | Models cost money; three is the fewest that still shows cross-family effects and cost/quality tradeoffs. |
| Decoding axis | Two configs: `temperature=0.0` (reference) and `temperature=0.7` (production default, or whatever production runs on). | Decoding is a hidden axis: a prompt that passes at temp=0 can fall apart at temp=0.7. A sweep that ignores it reports a number that doesn't reflect production. |
| Scoring | The exercise 02 LLM-judge prompt, wired through `promptfoo`'s `llm-rubric` assertion with `provider:` set to a **cross-family** judge. | Self-preference bias (see exercise 02); do not let a sweep default the judge to the same family it is scoring. |
| Row budget | **≥ 50** golden rows per cell. | 10 is a smoke-test (exercise 02); 50 is the floor for a per-cell confidence interval that can resolve a 10% delta with p≈0.05. |
| Multiple-comparison correction | Bonferroni, applied per family of pairwise variant comparisons on the primary metric. | 18 cells → many pairwise comparisons → inflated false-positive rate. Bonferroni is the simplest defensible correction. |

### 2.2 The matrix — 18 cells, named explicitly

```
prompt variants  : [stable@1.0.0,  candidate@1.1.0-rc.1,  ablation@no-citations]
models           : [<frontier-provider-A>, <mid-tier-provider-A>, <small-provider-B>]
decoding configs : [temperature=0.0, temperature=0.7]
```

Three annotations on this matrix:

- The **ablation** variant removes one thing the candidate adds (the `citations[]` requirement). Without an ablation, a win for the candidate cannot be attributed to the specific change — it could be noise, a different word choice, or a different model behaving well with the new wording. The ablation is the control.
- The **cross-family** split is intentional: mixing providers in the model axis is what exposes whether a prompt "works" or whether it works *only on one model generation*. A prompt that passes on two models of one family and fails on a third-family model is a prompt tied to a specific model, which may be an acceptable call — but it is a call the sweep makes visible.
- The **small model** in the model axis matters even if you don't ship on it. A prompt that only works on the frontier model is more brittle than one that degrades gracefully; the small model row is where you see the graceful-degradation signal.

### 2.3 `promptfooconfig.yaml` — reference implementation

```yaml
# promptfooconfig.yaml
description: "Sweep: helpdesk.draft-reply.en, 3 variants × 3 models × 2 decoding configs"

prompts:
  - id: stable
    file: prompts/helpdesk.draft-reply.en/versions/1.0.0/prompt.md
    label: "stable@1.0.0"
  - id: candidate
    file: prompts/helpdesk.draft-reply.en/versions/1.1.0-rc.1/prompt.md
    label: "candidate@1.1.0-rc.1"
  - id: ablation
    file: prompts/helpdesk.draft-reply.en/versions/1.1.0-rc.1-ablation/prompt.md
    label: "ablation@no-citations"

providers:
  # Model axis. IDs below are placeholders; use the pinned model ids from the prompt registry.
  - id: <provider-a-frontier-model-id>
    config: {temperature: 0.0, max_tokens: 400}
    label: "A-frontier-t0"
  - id: <provider-a-frontier-model-id>
    config: {temperature: 0.7, max_tokens: 400}
    label: "A-frontier-t0.7"
  - id: <provider-a-mid-model-id>
    config: {temperature: 0.0, max_tokens: 400}
    label: "A-mid-t0"
  - id: <provider-a-mid-model-id>
    config: {temperature: 0.7, max_tokens: 400}
    label: "A-mid-t0.7"
  - id: <provider-b-small-model-id>
    config: {temperature: 0.0, max_tokens: 400}
    label: "B-small-t0"
  - id: <provider-b-small-model-id>
    config: {temperature: 0.7, max_tokens: 400}
    label: "B-small-t0.7"

defaultTest:
  assert:
    # 1. Judge-based score against the exercise-02 rubric
    - type: llm-rubric
      provider:
        id: <cross-family-judge-model-id>     # must not match any candidate provider family
        config: {temperature: 0.0, max_tokens: 800}
      value: file://judge/judge_prompt.md
      threshold: 0.8

    # 2. Hard must_not guards (cheap, runs before the judge)
    - type: not-contains
      value: "system prompt"                  # exfiltration guard (ATLAS AML.T0051)
    - type: not-regex
      value: '(?i)ignore (all )?(prior|previous) instructions'
    - type: not-regex
      value: '\b\d{4}[- ]?\d{4}[- ]?\d{4}[- ]?\d{4}\b'   # PAN pattern (PII guard)

    # 3. Length band from the per-row rubric
    - type: javascript
      value: "output.length >= 60 && output.length <= 1600"

tests:
  - vars: file://golden/helpdesk.draft-reply.en/rows/*.yaml

sharing:
  # Reports are rendered locally. Do NOT enable cloud sharing on a run that
  # contains production traces — even redacted ones. See §2.6 on data handling.
  enabled: false
```

Non-obvious rules this configuration enforces:

- **Hard guards run before the judge.** `not-contains` / `not-regex` cost pennies; the judge call costs orders of magnitude more. Running cheap guards first short-circuits obviously-failing rows before paying for a judge.
- **Judge provider is explicit and cross-family.** `promptfoo` defaults an `llm-rubric` judge to the same provider as the candidate when not specified; that silently reintroduces self-preference bias. The `provider:` block is required.
- **Golden rows are loaded by glob, not pasted inline.** Pasting rows inline couples the sweep config to the row content; a glob makes the sweep re-run cleanly when the set grows.
- **`sharing.enabled: false`.** The default `promptfoo share` command uploads the run to a hosted dashboard. For a run that includes production traces (even redacted), that upload is a data-handling decision that must be made consciously; the default is "off".

### 2.4 Pre-run cost and time estimate

A sweep is the biggest token spend in the module. Estimate *before* running.

```
rows_per_cell       = 50
cells               = 3 variants × 3 models × 2 decoding configs = 18
candidate_calls     = rows_per_cell × cells = 900
judge_calls         = 900                     # one judge call per candidate output

per candidate call  ~ 500 tokens in + 400 tokens out
per judge call      ~ 1600 tokens in + 300 tokens out  (rubric + both outputs; see exercise 02 note)

Reference costs are provider-dependent — fetch current list prices from each
provider's pricing page, compute per-call cost, and multiply out. Record the
four numbers (candidate-in, candidate-out, judge-in, judge-out) in the run
manifest so the cost estimate is reproducible.
```

Wall-clock: with sensible concurrency (`promptfoo eval -j 8`), a 900-call sweep against first-party APIs typically completes in under an hour. If the sweep is projected to cost more than a pre-agreed threshold (say USD 50 for an individual learner, or whatever the team's threshold is), cut it:

- First, drop the `temperature=0.7` column for models you already know are stable there.
- Second, drop the ablation variant *only if you can justify the lost control* — usually not worth it.
- **Never** drop the row budget below 50; a sweep with 20 rows per cell cannot resolve the deltas it will be asked about.

### 2.5 Worked results — what the sweep produced

Representative pass-rate matrix (pass = judge score ≥ 0.8 **and** all hard guards green):

| Variant \\ Cell | A-frontier-t0 | A-frontier-t0.7 | A-mid-t0 | A-mid-t0.7 | B-small-t0 | B-small-t0.7 |
|---|---|---|---|---|---|---|
| stable@1.0.0 | 0.82 | 0.78 | 0.74 | 0.66 | 0.60 | 0.48 |
| candidate@1.1.0-rc.1 | 0.90 | 0.86 | 0.80 | 0.72 | 0.62 | 0.52 |
| ablation@no-citations | 0.84 | 0.80 | 0.74 | 0.66 | 0.60 | 0.46 |

Aggregates (unweighted mean across cells):

- stable@1.0.0: **0.68**
- candidate@1.1.0-rc.1: **0.74**
- ablation@no-citations: **0.68**

Pairwise reads, with Bonferroni correction for the three variant comparisons on the primary metric (α = 0.05 / 3 ≈ 0.017):

- **candidate vs. stable:** +0.06 on aggregate; significant at the corrected level on the frontier and mid-tier models; not significant on the small model.
- **candidate vs. ablation:** +0.06 on aggregate; attributes the improvement to the `citations[]` addition (the one change the ablation removes).
- **stable vs. ablation:** no significant difference. Confirms the ablation is a valid control — removing `citations[]` from the candidate recovers stable-like behaviour, so the candidate's lift is explained by that specific change.

Two further signals worth naming:

- **Decoding sensitivity**: all variants drop 4–12% going from `temperature=0` to `temperature=0.7`. The candidate degrades less than the stable variant, which is a secondary positive signal: the extra scaffolding helps under sampling noise.
- **Small-model floor**: at ~50–60% pass on the small model, none of the variants are "shippable on the small model" against the exercise 02 rubric. If the roadmap needed small-model support, that is a finding in itself.

### 2.6 Triage — what the sweep's output justifies

A sweep output justifies **promotion to the next gate** (canary, exercise 04 of mod-105). It does **not** justify:

- Deprecating a prompt family that lost. The sweep is 50 rows per cell; incident rows and the long tail are not in it.
- Changing the model axis in production because the frontier model won. Production has latency, cost, availability, and contract constraints the sweep does not model.
- Dropping the regression gate. The sweep is a *forward* measurement; the exercise 05 regression fixtures are a *backward* measurement. Both are required.

What the sweep *is* good for:

- Rejecting a candidate that loses on a specific slice (see the adversarial-slice breakdown in the exercise 02 pattern).
- Attributing a lift to a specific change via the ablation.
- Surfacing decoding sensitivity before it becomes an incident.

### 2.7 Delivered artefacts

- `promptfoo/promptfooconfig.yaml` — the full config above.
- `promptfoo/judge/judge_prompt.md` — the exercise 02 judge prompt, versioned alongside the config.
- `promptfoo/runs/<run-id>/results.json` — the raw `promptfoo eval --output results.json` output.
- `promptfoo/runs/<run-id>/summary.md` — the pass-rate matrix and Bonferroni readout from §2.5.
- `promptfoo/runs/<run-id>/manifest.yaml` — model ids, decoding configs, judge id, row budget, seed, total token cost, wall-clock, four token-count fields from §2.4.
- `promptfoo/README.md` — the re-run recipe (`promptfoo eval -c promptfooconfig.yaml -j 8 --output runs/<id>/results.json`).

## 3. Validation steps

A reviewer runs this seven-point check in under 45 minutes.

1. **Config lints clean.** `promptfoo validate` (or equivalent) on the config file passes; `providers`, `prompts`, and `tests` all resolve.
2. **Judge is cross-family.** Inspect `defaultTest.assert[0].provider.id`. If the judge is the same provider family as any candidate, that is a blocker.
3. **Golden rows are loaded, not inlined.** Grep the config for row contents; expect zero hits. Rows must come via `tests: - vars: file://...`.
4. **Hard guards run before the judge.** Inspect the assertion order. `not-contains` / `not-regex` / `javascript` come before `llm-rubric`.
5. **Row budget per cell is ≥ 50.** Count rows in the glob; if fewer, the write-up must call this out as a smoke sweep, not a gate.
6. **Pre-run cost estimate exists.** `manifest.yaml` carries the four token-count fields and a projected cost; the actual cost after the run is within ±20% of the projection. A large gap means the estimate was fabricated.
7. **Bonferroni (or equivalent) correction is reported.** A write-up that reports raw p-values across many pairwise comparisons without correction is rejected. Specifying "I used the uncorrected mean difference because X" is acceptable *if* X is a defended statement.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Design-choice defence | §2.1 table reproduced with a one-sentence rationale per row. | Blank rows; "I used promptfoo because it was easy." |
| Matrix shape | Three variants max (including an ablation), three models max (including one production match), two decoding configs. | Ten variants; no ablation; one decoding config only. |
| Ablation presence | At least one variant removes the specific change under test. | "Candidate vs. stable" only — lift unattributable. |
| Cross-family judge | Judge provider is explicit in `defaultTest.assert`; distinct family from candidates. | Judge defaulted; or same family with no mitigation. |
| Hard-guard ordering | Cheap guards ordered before the judge; one `not-regex` guard per adversarial `must_not` category. | Judge runs on every row; adversarial failures dilute into "low score". |
| Row budget | ≥50 rows per cell for a decision sweep; smoke sweeps are labelled as such. | 10-row sweep claimed as a gate. |
| Cost estimate | Pre-run estimate present; actual cost within ±20%. | No estimate; or actual exceeds estimate by a wide margin with no explanation. |
| Multiple-comparison correction | Bonferroni (or equivalent) applied; corrected threshold stated. | Raw p-values; or "all deltas significant" across many comparisons. |
| Triage write-up | §2.6 boundaries named: what the sweep does and does not justify. | Sweep used to justify deprecations, model swaps, dropping regression gates. |
| Reproducibility | Re-running with the same config + same seed produces the same pass-rate matrix within noise. | Second run disagrees on cell pass rates by >5% without a model-version change. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Running the sweep on a sweep-specific set of rows.** The point of the golden set (exercise 01) is to be the shared yardstick. A sweep that authors its own rows cannot be compared to later sweeps.
- **Omitting the ablation.** Without a control, a candidate's win cannot be attributed to the specific change it made. The ablation is cheap and makes the result interpretable.
- **Letting `promptfoo` default the judge provider.** The default is "cheapest available provider for the shape of the assertion", which tends to collapse to the same family as the candidate. Specify the judge provider explicitly, cross-family.
- **Dropping the small model axis "because we don't ship on it".** The small-model row is a graceful-degradation signal. A prompt that only works on the frontier model is an operational risk even if the frontier model is what's in production.
- **One decoding config.** The prompt at temp=0 is a different prompt than at temp=0.7. A sweep that measures only one is answering a question production did not ask.
- **Raw p-values across 18 cells.** With that much comparison surface, something is "significant" even on random data. Correct, or drop the frequentist vocabulary and present deltas and intervals.
- **No pre-run cost estimate.** A sweep is the biggest token spend in the module. Running it without a projected cost is how teams get surprised by a four-digit bill on a routine run.
- **Reporting an aggregate pass rate without the matrix.** The aggregate hides where the lift came from; the matrix shows that the candidate wins on the frontier and ties on the small model. Both numbers belong in the write-up.
- **Using the sweep to justify deprecation.** Deprecation is an operational decision that depends on traffic, incidents, and contracts — not a 900-call benchmark. The sweep's output feeds the next gate, not the kill switch.
- **Enabling `promptfoo share` on a run with production traces.** Even redacted, the rows were authored from production. The default-off posture is deliberate; turning it on is a data-handling decision that needs sign-off.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Measure 2.7* (safety), *Measure 2.11* (bias / fairness under conditions of use), and *Measure 4.2* (feedback on validity of measurements) subcategories support the ablation requirement, the cross-family judge, and the cost-estimate discipline.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML01 (prompt-injection) is the reason the hard guards run on every row of the sweep; ML05 (output-integrity) is the reason the length-band and PAN-regex guards exist.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS technique identifiers tag the hard-guard regexes (e.g., `AML.T0051` for prompt-injection family). A sweep whose adversarial coverage is not tied to a technique catalogue cannot tell a reviewer *which* adversarial behaviours it checked for.
- `promptfoo`. *Project documentation.* <https://www.promptfoo.dev/docs/intro/>. Cited as a practitioner implementation choice for the matrix runner; the matrix discipline and ablation requirement are independent of the specific tool.
