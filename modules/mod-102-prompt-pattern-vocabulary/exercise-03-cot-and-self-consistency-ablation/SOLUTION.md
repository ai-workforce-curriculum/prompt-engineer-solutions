# Exercise 03 — Chain-of-Thought and Self-Consistency Ablation

## 1. Solution overview

Goal: on a fixed reasoning task, run a four-cell ablation across two independent axes — (A) reasoning scaffold {direct-answer, chain-of-thought} and (B) sampling strategy {single-sample, self-consistency with N votes} — and reason about which axis is actually paying for itself.

This solution delivers:

- a **fixed arithmetic-word-problem task** so the ablation is reproducible;
- the **four prompt variants** with the scaffold and decoding changes pinned;
- a **self-consistency aggregation spec** (how to parse N samples into one answer);
- a **cost-accounted write-up rubric** that forces the learner to trade quality against the 1x → Nx token multiplier.

Scope boundary: shot-count is held fixed (K=4 KNN from exercise 02's pool); decomposition and tool use are deferred to exercises 04 and 05. The learner is comparing **reasoning externalisation** and **ensembling**, nothing else.

## 2. Implementation — Worked answer

### 2.1 Fixed task

Use a 100-item arithmetic/word-problem slice with closed-form numeric answers. GSM8K's test split is the canonical choice when the model has not been contaminated with the train split; the learner may substitute an internal reasoning task provided (a) answers are extractable by regex, (b) each item has one correct numeric answer, (c) at least 100 held-out items exist.

### 2.2 The 2×2 ablation grid

| Cell | Scaffold | Sampling | Technique name per *The Prompt Report* |
|---|---|---|---|
| C1 | Direct answer | Single sample, T=0 | Zero-shot baseline (ICL branch, K held fixed) |
| C2 | Chain-of-Thought | Single sample, T=0 | Chain-of-Thought (Thought Generation branch) |
| C3 | Direct answer | N=5 samples, T=0.7, majority vote on final number | Ensembling without CoT (included to isolate the sampling effect) |
| C4 | Chain-of-Thought | N=5 samples, T=0.7, majority vote on final number | Self-Consistency (Ensembling branch) |

C3 is the cell learners most often skip. It exists to answer the diagnostic question *"is the win from sampling, from reasoning, or from the pairing?"* Omitting C3 collapses two variables and makes C4's result unattributable.

### 2.3 Prompt variants

Shared prefix (identical across all cells):

```
SYSTEM:
You solve grade-school word problems. The final line of your answer must be exactly
  "Answer: <integer>"
with no units, commas, or trailing text.

USER:
<four KNN-selected exemplars in the appropriate scaffold>

Problem:
<<PROBLEM>>
```

Scaffold difference:

- **Direct answer (C1, C3)** — each exemplar is `Problem: … / Answer: 42`. The model is primed to output the answer line only.
- **Chain-of-Thought (C2, C4)** — each exemplar is `Problem: … / Let's think step by step. <worked solution> / Answer: 42`. The model is primed to reason before answering.

Sampling difference:

- **Single sample (C1, C2)** — T=0, N=1, parse the answer line.
- **N-sample ensemble (C3, C4)** — T=0.7, N=5 independent calls, parse each answer line, aggregate by majority vote over the integer value (ties broken by lowest numeric value for determinism).

### 2.4 Aggregation spec for cells C3 and C4

Pseudocode the learner must implement verbatim:

```
samples = [generate(prompt, temperature=0.7) for _ in range(5)]
answers = [parse_answer_line(s) for s in samples]        # may be None on parse failure
answers = [a for a in answers if a is not None]
if not answers:
    final = None                                         # count as wrong
else:
    counts = Counter(answers)
    top = counts.most_common()
    # Deterministic tie-break on numeric value
    max_count = top[0][1]
    winners = [a for a, c in top if c == max_count]
    final = min(winners)
confidence = (counts[final] / 5) if final is not None else 0.0
```

`confidence` is logged even when it is not used for routing — it is the headline reason to ensemble beyond raw accuracy.

### 2.5 Metrics recorded per cell

| Metric | Why |
|---|---|
| Accuracy | Primary quality signal (fraction of items where the voted answer matches ground truth) |
| Parse-failure rate | Robustness signal; spikes under CoT if the model forgets the `Answer: <n>` line |
| Prompt tokens (mean) | Cost per call |
| Completion tokens (mean, summed over N for C3/C4) | The axis that makes ensembling expensive |
| Total tokens per *decision* | Fair comparison axis across single-sample and N-sample cells |
| Latency per decision (p50, p95) | C3/C4 can be parallelised; report both serial and parallel latency |
| Confidence distribution (C3, C4 only) | Histogram of `counts[final]/N`; used for routing and calibration |

### 2.6 Interpreting the grid

The write-up must answer three questions, in order:

1. **Does CoT help at all?** Compare C2 to C1 at matched cost. If CoT is worse or within noise, the task may not be reasoning-limited; the learner should say so and stop.
2. **Does sampling help without CoT?** Compare C3 to C1. If C3 ≈ C1, the model is near-deterministic at T=0.7 on this task and ensembling has no entropy to exploit. If C3 > C1, some of the self-consistency win is attributable to sampling alone, not to CoT.
3. **Does the pairing beat either axis alone?** Compare C4 to the max of C2 and C3. This is the only comparison that tells you whether self-consistency is earning its cost.

The write-up's decision line is:

- If **C4 − max(C2, C3) ≥ threshold** at acceptable cost: ship self-consistency.
- If **C2 > C1 but C4 ≈ C2**: ship CoT alone; the ensembling is not paying.
- If **C1 ≈ C2 ≈ C3 ≈ C4**: the task is scaffold-insensitive; neither pattern is justified on this task.

### 2.7 Delivered artefacts

- `data/eval.jsonl` with ground-truth answers and SHA-256 hash.
- `prompts/c1.txt` ... `prompts/c4.txt` rendered on one fixed item.
- `runs/c{1-4}/results.jsonl`: `{item_id, samples[], parsed_answers[], final, confidence, tokens_in, tokens_out_total, latency_ms_total}`.
- `report.md`: 2×2 metrics table, three ordered-question analysis, ship decision, threats-to-validity.

## 3. Validation steps

1. **Diff prompts.** Confirm exemplars are the only difference between C1↔C2 and C3↔C4; sampling config is the only difference between C1↔C3 and C2↔C4.
2. **Spot-check aggregation.** Reviewer takes one C4 result row, re-runs the aggregation pseudocode on the stored samples, confirms `final` matches.
3. **Confirm cost accounting.** Reviewer checks that C3/C4 cost is reported as *total tokens per decision* (×N), not per call. Reporting per-call cost hides the 5x multiplier.
4. **Confirm the diagnostic ordering.** Reviewer confirms the write-up discusses CoT-alone and sampling-alone *before* claiming anything about self-consistency.
5. **Confirm confidence calibration note.** Reviewer confirms the confidence histogram is reported for C3/C4 and that the learner names at least one downstream use (routing threshold, abstention, triage).
6. **Reproduce one item.** Reviewer reruns C1 and C4 on one item; results must match within the noise envelope documented by the learner.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Grid completeness | All four cells reported; C3 is not omitted. | C3 missing — the submission cannot attribute the C4 win. |
| Scaffold isolation | Only exemplar scaffold differs between C1/C2 and C3/C4. | Any other text changes between cells. |
| Sampling spec | N=5, T=0.7, tie-break rule, parse-failure handling documented. | Any of these missing. |
| Cost accounting | Total tokens per decision reported across all cells. | Cost reported per call; or token counts omitted. |
| Diagnostic ordering | Write-up asks CoT-alone → sampling-alone → pairing, in that order. | Jumps to "self-consistency wins" without isolating. |
| Ship decision | Names a chosen variant, its cost multiplier, and the quality delta that justifies it. | Reports numbers without a decision. |
| Confidence use | Confidence histogram reported; at least one downstream use named. | Confidence not logged or not discussed. |

Grading: six of seven pass = accept. Five = revise. Four or fewer = reject.

## 2.8 Worked miniature (illustrative structure, not a factual claim)

A learner's report will look like this (schema only; numbers are placeholders):

| Cell | Accuracy | Mean tokens / decision | p50 latency / decision | Notes |
|---|---|---|---|---|
| C1 (direct, 1x) | `<baseline>` | `~T_in + T_out` | `~L` | Floor. |
| C2 (CoT, 1x) | `<CoT>` | `~T_in + 3·T_out` | `~1.5L` | CoT adds output tokens. |
| C3 (direct, 5x) | `<ens-only>` | `~T_in + 5·T_out` | `~L parallel / 5L serial` | Isolates sampling. |
| C4 (SC, 5x) | `<SC>` | `~T_in + 15·T_out` | `~1.5L parallel / 7.5L serial` | Headline cell. |

The learner's report must fill the cells with measured numbers and read the grid in the diagnostic order from §2.6.

## 5. Common mistakes

- **Skipping C3.** Without the sampling-only cell, a C4 > C2 win cannot be attributed to ensembling vs. to extra samples under CoT.
- **Using T=0 in C3 and C4.** Majority vote over deterministic samples returns one answer N times. The ensembling must sample at T > 0.
- **Majority-vote over reasoning strings.** Self-Consistency votes over the *final answer*, not over the chain. Voting over strings collapses to "whichever chain repeats verbatim" and loses the whole point.
- **Omitting parse-failure accounting.** CoT prompts can drift off the answer line. If parse failures are silently dropped, accuracy is inflated.
- **Cost-per-call comparison.** The honest axis is tokens per *decision*. Comparing single-sample per-call cost to N-sample per-call cost without multiplying is misleading.
- **Ignoring confidence.** The confidence distribution is often the main reason to ensemble (calibrated abstention). A write-up that reports only accuracy misses the primary downstream value.
- **Testing on items the model has memorised.** On contaminated splits the model answers correctly without CoT, flattening the grid and leading to false "scaffold does not matter" conclusions.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. §Thought Generation (CoT) and §Ensembling (Self-Consistency).
- Wei, J. et al. *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*. arXiv:2201.11903. Original CoT paper, needed when citing the technique by name.
- Wang, X. et al. *Self-Consistency Improves Chain of Thought Reasoning in Language Models*. arXiv:2203.11171. Original Self-Consistency paper.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. *Measure* function underwrites the ablation methodology; *Manage* function underwrites using the confidence distribution for abstention.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced when discussing scaffold-side risks: CoT scratchpads expose intermediate reasoning that may leak policy or data.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Referenced when the learner discusses adversarial cases where self-consistency can be defeated by prompt injection in ≥ (N/2 + 1) samples.
