# Exercise 02 — Zero / Few / Many-Shot Comparison on One Task

## 1. Solution overview

Goal: hold the **task, model, decoding config, and evaluator fixed**, vary only the number of in-context exemplars (K = 0, 2, 4, 8, 16), and produce a result write-up that a reviewer can defend. The exercise is not "which K wins" — the exercise is proving the learner can run a controlled sweep and reason about the trade curve.

This solution delivers:

- a **fixed task spec** (classification with a four-item label set) so the sweep is comparable across learners;
- the **five prompt variants** (K=0 through K=16) with explicit exemplar-selection and ordering rules;
- a **validation protocol** that pins the stochastic surface (temperature, seeds, exemplar pool, evaluator) and names what the learner records;
- a **write-up rubric** that grades the reasoning about the curve, not the absolute scores.

Scope boundary: no reasoning-scaffold changes (no CoT, no self-consistency). Those are exercises 03 and later. If the learner cannot keep scaffolds fixed, their sweep is confounded and must be re-run.

## 2. Implementation — Worked answer

### 2.1 Fixed task

Use the support-ticket routing task introduced in exercise 01:

> Input: one customer support ticket (free text, 50–400 tokens).
> Output: one label from `{resolve, escalate, ask_for_info, defer}` plus a one-sentence justification.

The label menu is deliberately small and mutually exclusive so disagreement is cheap to grade. The learner may substitute their own task provided (a) the label set is closed, (b) ground-truth exists for at least 50 held-out items, and (c) the task fits in the prompt budget at K=16.

### 2.2 Data split

- **Exemplar pool**: 64 labelled tickets, held constant across runs. Stratified so each label has ≥ 12 examples.
- **Eval set**: 50 held-out tickets, same stratification. Never shown as exemplars.
- **Dev set**: 20 tickets used only for prompt debugging. Not used to pick K.

The pool, eval, and dev sets are written to disk with fixed filenames and SHA-256 hashes recorded in the write-up so a reviewer can reproduce.

### 2.3 Prompt scaffold (identical across all five variants)

```
SYSTEM:
You route customer support tickets. Reply with a JSON object exactly of the shape:
  {"label": <one of: resolve | escalate | ask_for_info | defer>, "reason": <one sentence>}
Do not add any other keys, prose, or code fences.

USER:
<optional exemplar block — see per-variant rules>

Ticket:
<<TICKET>>
```

Everything outside the exemplar block is byte-for-byte identical across K values. This is the single most important control.

### 2.4 The five variants

| Variant | K | Exemplar selection rule | Ordering rule |
|---|---|---|---|
| V0 | 0 | — | — |
| V2 | 2 | Nearest-neighbour by embedding of the input ticket, drawn from the pool | Nearest exemplar last (closest to the query) |
| V4 | 4 | Same KNN rule, 4 nearest | Nearest last |
| V8 | 8 | Same KNN rule, 8 nearest | Nearest last, stratified so each label appears ≥ 1 time; break ties by original KNN rank |
| V16 | 16 | Same KNN rule, 16 nearest | Same stratification; truncate from the top if prompt exceeds token budget |

Rationale for the rules:

- **KNN selection** is the default in the Prompt Report's In-Context Learning branch for closed-label tasks. Random selection is a valid alternative but must be reported as a second sweep line, not swapped in silently.
- **Nearest-last ordering** mitigates the recency bias documented in the ICL literature (models over-weight the final exemplars). Making this rule explicit eliminates it as a confound.
- **Label stratification at K ≥ 8** prevents majority-class leakage from distorting the sweep.

### 2.5 Decoding and generation config (fixed)

- Temperature: 0
- Top-p: 1
- Max output tokens: 64
- Response format: JSON-mode if the provider supports it, otherwise parse-and-retry once on malformed JSON
- Seed: provider's deterministic seed if available; otherwise run each variant three times and record the mean + std

Any provider that does not expose seeds must be run with N=3 repeats per variant. This is not optional — it is the only way to tell a real K-effect from decoding noise.

### 2.6 Metrics recorded per variant

| Metric | How it is computed | Why it matters |
|---|---|---|
| Accuracy (macro) | Mean per-class accuracy across the four labels | Primary quality signal, avoids majority-class inflation |
| F1 per label | Standard per-class F1 | Exposes which labels degrade under which K |
| Prompt token count | Tokeniser output on the fully-rendered prompt | Primary cost signal |
| Total latency p50/p95 | Wall-clock from request to parsed JSON | Secondary cost signal |
| Parse failure rate | Fraction of calls that needed the one-shot retry | Robustness signal; spikes at low K indicate the schema is under-specified |
| Disagreement with K=0 | Fraction of eval items where this variant disagrees with V0 | Tells the reviewer whether added exemplars *shift* the answer or only *confirm* it |

### 2.7 Expected shape of the curve (what to *reason about*, not what to *claim*)

The learner's write-up must discuss the curve, not report a specific winner. The three characteristic shapes to recognise:

1. **Monotonic rise then plateau.** Accuracy climbs from K=0, flattens by K=4–8, no further gain at K=16. Interpretation: the task is near the model's zero-shot ceiling; exemplars teach formatting and label semantics, not reasoning. Author's call: ship the smallest K that clears the quality bar.
2. **Rise then dip.** Accuracy climbs, peaks around K=4 or K=8, then falls at K=16. Interpretation: exemplars crowd the context, long-context attention dilutes, or a mis-selected exemplar at high K poisons the output. Author's call: investigate the long-K exemplars, consider selection changes, do not blindly raise K.
3. **Flat.** Accuracy barely moves. Interpretation: either the task is degenerate (model already saturates at K=0) or exemplars are too similar to each other (KNN collapsed onto one mode). Author's call: diagnose with the disagreement-with-K=0 metric before concluding anything.

The write-up names which shape the data showed and why.

### 2.8 Delivered artefacts

The learner's submission directory must contain:

- `data/exemplar_pool.jsonl`, `data/eval.jsonl`, `data/dev.jsonl` with SHA-256 hashes.
- `prompts/v0.txt` ... `prompts/v16.txt` — the fully-rendered prompts for a single fixed eval item, so a reviewer can diff them.
- `runs/<variant>/results.jsonl` — one row per eval item: `{item_id, label_pred, reason, latency_ms, prompt_tokens, parse_retry}`.
- `report.md` — the write-up: curve table, chosen shape (1/2/3), decision ("ship K=N because…"), and threats-to-validity list.

## 3. Validation steps

A reviewer validates the submission by running this seven-point check:

1. **Diff the five prompts.** Confirm that outside the exemplar block, bytes are identical across V0–V16. Any drift invalidates the sweep.
2. **Confirm exemplars did not leak into eval.** Reviewer greps eval `item_id`s against the pool file. One hit = reject.
3. **Confirm decoding is fixed.** Reviewer reads the run config in each `runs/<variant>/` and confirms temperature, top-p, max tokens, and seed (or repeat count) match across variants.
4. **Reproduce one row.** Reviewer takes one eval item and runs V0 and V8 on it locally. If outputs do not match within the noise envelope recorded by the learner, the submission is not reproducible.
5. **Check metric computation.** Reviewer spot-checks three rows per variant for accuracy and parse-failure accounting.
6. **Confirm the curve discussion.** Reviewer confirms the write-up names one of the three curve shapes and justifies it with the metrics table.
7. **Confirm the ship decision.** Reviewer confirms the write-up names a *recommended K*, the *threshold it clears*, and the *cost it accepts* (tokens, latency). "K=8 was best" is not a ship decision.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Control integrity | Prompt scaffold, decoding, seeds, and selection rules fixed and documented. | Any variable not named "K" differs between variants. |
| Data hygiene | Pool/eval/dev split documented with hashes; no exemplar leakage. | Missing split documentation or any leaked item. |
| Metric coverage | Accuracy, F1-per-label, prompt tokens, latency, parse-failure rate, disagreement-with-K=0 all reported. | Reports accuracy only. |
| Curve interpretation | Names one of the three characteristic shapes, backs it with the metric table. | Reports numbers without naming the shape. |
| Ship decision | Names recommended K, quality threshold cleared, cost accepted. | "Pick K=N" with no threshold/cost. |
| Threats to validity | Lists ≥ 2 confounders not controlled (e.g., provider-side changes, exemplar-pool coverage). | No threats section, or lists only "randomness". |
| Reproducibility | A reviewer can rerun V0 and V8 on one item from the artefacts alone. | Reviewer cannot rerun without asking the learner. |

Grading: six of seven pass = accept. Five = revise. Four or fewer = reject.

## 5. Common mistakes

- **Changing the system prompt between variants.** The most common confound. Any tweak outside the exemplar block invalidates the sweep.
- **Using random exemplars without saying so.** Random selection is valid but behaves very differently from KNN. The selection rule must be named, not implied.
- **Reporting accuracy only.** A K sweep where cost (prompt tokens, latency) is not recorded cannot support a ship decision.
- **Running without seeds or repeats.** A single run per variant at non-zero temperature confounds K-effect with decoding noise.
- **Letting exemplar count be the only axis and ignoring exemplar *quality*.** If the pool is 64 but half are mislabelled, raising K propagates the noise. The pool must be audited before the sweep.
- **Treating higher-K wins as the ship signal.** The ship decision balances quality *and* cost. A 0.5-point accuracy gain at 10x token cost is almost never the right choice.
- **Reporting F1 without per-label breakdown.** A global F1 can hide that one label collapsed at high K, which is the most interesting and most actionable finding.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. §In-Context Learning for exemplar selection and ordering patterns.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. The *Measure* function is the backbone of the sweep methodology (controlled comparison, documented metrics, threats-to-validity).
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced for the exemplar-pool audit: poisoned or mislabelled exemplars correspond to ML02 Data Poisoning risk in the authoring surface.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Referenced for the pool-audit rationale — adversarial exemplars inserted into a pool map to ATLAS reconnaissance + resource-development tactics.
