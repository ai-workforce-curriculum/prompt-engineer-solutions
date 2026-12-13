# Exercise 01 — Prompt Report Taxonomy Walkthrough

## 1. Solution overview

Goal: produce a one-page, authoring-grade map of the prompting taxonomy from Schulhoff et al., *The Prompt Report* (arXiv:2406.06608), so the learner can name a technique, locate it in the survey's tree, and point to a canonical citation before reaching for it in a prompt spec.

This solution delivers three artifacts:

- a **taxonomy table** that lists each major branch, its child techniques, the intent of the branch, and the authoring signals that tell you to use it;
- a **worked walkthrough** showing how a single product question ("summarise a support ticket and recommend the next action") is slotted into the taxonomy depending on the constraint the authoring brief enforces;
- a **rubric** the reviewer uses to decide whether the learner's taxonomy annotation is accurate, scoped, and traceable.

Keep the surface narrow: the goal of this exercise is naming, not comparing. Benchmark claims and numeric wins belong in later exercises (02–05).

## 2. Implementation — Worked answer

### 2.1 The six top-level branches

The Prompt Report organises text-based prompting techniques into six top-level branches. The table below names the branch, the authoring question it answers, and the representative techniques inside it. Techniques listed in the survey but omitted below are still valid references; the learner should not treat the list as exhaustive.

| Branch | Authoring question it answers | Representative techniques | Primary source |
|---|---|---|---|
| In-Context Learning (ICL) | "How many labelled examples should live inside the prompt, and how should they be chosen and ordered?" | Few-shot, K-Nearest Neighbour exemplar selection, Vote-K, Self-Generated In-Context Learning (SG-ICL), exemplar ordering strategies | *The Prompt Report*, §ICL |
| Zero-Shot | "Which zero-example instruction scaffolds change behaviour without exemplars?" | Role Prompting, Style Prompting, Emotion Prompting, System 2 Attention (S2A), SimToM, Rephrase-and-Respond (RaR), Re-reading (RE2), Self-Ask | *The Prompt Report*, §Zero-Shot |
| Thought Generation | "Should the model externalise intermediate reasoning, and in what shape?" | Chain-of-Thought (CoT), Zero-Shot CoT ("let's think step by step"), Step-Back Prompting, Analogical Prompting, Thread-of-Thought (ThoT), Tabular CoT | *The Prompt Report*, §Thought Generation |
| Decomposition | "Should we split the task into subproblems the model solves separately?" | Least-to-Most, Decomposed Prompting (DecomP), Plan-and-Solve, Tree-of-Thoughts, Program-of-Thoughts, Faithful CoT, Skeleton-of-Thought | *The Prompt Report*, §Decomposition |
| Ensembling | "Should we sample multiple reasoning paths or prompts and aggregate?" | Self-Consistency, Universal Self-Consistency, DiVeRSe, Consistency-based Self-Adaptive Prompting (COSP), Prompt Paraphrasing, Max Mutual Information | *The Prompt Report*, §Ensembling |
| Self-Criticism | "Should the model critique or verify its own output before we accept it?" | Self-Refine, Self-Verification, Chain-of-Verification (CoVe), Reverse-Prompt, Cumulative Reasoning, Self-Calibration | *The Prompt Report*, §Self-Criticism |

Two cross-cutting families sit alongside the six branches and must be mentioned so the learner does not mistake them for separate taxonomies:

- **Multilingual and multimodal prompting** — modality-specific variants (image, audio, video, tool-augmented) that reuse the same six-branch skeleton with modality-specific exemplar formatting.
- **Agents and tool use** — ReAct, Reflexion, Toolformer-style and planner-executor patterns. The Prompt Report treats these as higher-order compositions that combine Thought Generation, Decomposition, and Self-Criticism with an external action loop.

### 2.2 Walkthrough on one authoring problem

Problem brief (fixed so the walkthrough is reproducible): *"Given one customer support ticket, produce a one-sentence summary and recommend the next action from a fixed four-item menu (resolve, escalate, ask-for-info, defer)."*

The same brief maps to different parts of the taxonomy depending on which constraint dominates. The learner should produce this mapping exactly:

| Dominant authoring constraint | Branch | Chosen technique | Reason |
|---|---|---|---|
| "Latency budget is tiny; we ship today." | Zero-Shot | Role prompting with explicit output schema | Lowest token cost, no exemplar maintenance, output constrained by the four-item menu. |
| "We have 200 reviewed historical tickets." | In-Context Learning | Few-shot with KNN exemplar selection on ticket embeddings | Exemplars raise next-action accuracy while keeping the prompt small; KNN picks the closest historical ticket per call. |
| "Analyst reports the model keeps picking 'escalate' without reason." | Thought Generation | Chain-of-Thought with hidden scratchpad, final JSON only | Externalised reasoning exposes the misfire; the user-facing output stays schema-bound. |
| "The ticket often bundles two complaints." | Decomposition | Least-to-Most (split complaints, classify each, aggregate) | A single-pass prompt collapses the two complaints into one next-action; decomposition keeps them separable. |
| "We can afford 5x compute at eval time; we want calibrated confidence." | Ensembling | Self-Consistency over N samples of a CoT prompt | Majority vote over sampled reasoning paths produces a confidence signal the router can threshold. |
| "Compliance requires an auditable second-pass check." | Self-Criticism | Chain-of-Verification over the first draft | The verifier pass catches hallucinated policy citations before the ticket is routed. |

The walkthrough is not prescriptive about which to ship. It is prescriptive about **the mapping step itself**: the learner must name the constraint that forced the branch choice.

### 2.3 Tying the taxonomy to governance anchors

The taxonomy matters for prompt authoring because downstream governance frameworks reason about *how* a prompt was constructed, not only its text:

- **NIST AI RMF** (official standard) directs teams to map, measure, and manage AI risk. A prompt's branch choice is part of the "Map" function — it tells reviewers whether the system reasoned step-by-step, ensembled outputs, or ran a self-verification pass, each of which has different failure modes.
- **OWASP ML Security Top 10** (official project) enumerates ML-specific risks (e.g., ML01 Input Manipulation). The branch name tells a reviewer which attack surface is exposed: CoT scratchpads expose intermediate reasoning that can be targeted; tool-use agents expose an action loop.
- **MITRE ATLAS** (official project) catalogues adversary tactics against AI systems. When a learner cites ATLAS techniques in later exercises, they will need to point at the branch of the prompt that is the realistic attack path (e.g., prompt injection against the ReAct scratchpad vs. jailbreak via role prompting).

The learner's one-pager must at minimum link each of the six branches to one of these anchors so the taxonomy is not academic trivia.

### 2.4 Recommended one-pager layout

For a submission suitable for team review:

1. The six-row table from §2.1, verbatim, with one hyperlink per row to the arXiv section anchor.
2. A second table showing one chosen technique per branch with: "What the branch assumes about the data", "What it costs at inference", "What breaks it".
3. The constraint→technique mapping from §2.2, with the learner's own authoring problem substituted for the support-ticket example.
4. A closing paragraph pointing to NIST AI RMF, OWASP ML Top 10, and MITRE ATLAS, naming which branches are most relevant to each.

## 3. Validation steps

A reviewer validates the submission by running this four-point check:

1. **Coverage check.** Confirm all six top-level branches are named and spelled per the survey (ICL, Zero-Shot, Thought Generation, Decomposition, Ensembling, Self-Criticism). A missing branch is an automatic revise.
2. **Citation check.** Open the arXiv PDF (2406.06608) and verify that each named technique appears under the branch the learner assigned it to. Mis-sorting a technique (e.g., placing Self-Consistency under Thought Generation instead of Ensembling) is an automatic revise.
3. **Constraint-to-branch check.** For the learner's own authoring problem, confirm at least three of the six branches are mapped to a plausible authoring constraint and that the constraint-wording is specific (not "we want it better").
4. **Governance anchor check.** Confirm at least one explicit mention of NIST AI RMF, OWASP ML Top 10, or MITRE ATLAS, with the branch it maps to. "The taxonomy helps with safety" is not sufficient.

If a reviewer cannot run these checks in ten minutes, the submission is too long or too unstructured and should be sent back for compression.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Completeness | All six branches named with the survey's spelling. | Any branch missing or renamed. |
| Accuracy | Every named technique lives under the correct branch per the survey. | Techniques mis-sorted (common: CoT placed under Decomposition, Self-Consistency placed under Thought Generation). |
| Authoring signal | Each branch has a one-line "when to reach for this" trigger. | Triggers are generic ("use when you want better quality") or copy-paste from the abstract. |
| Worked mapping | Learner's problem is mapped to ≥3 branches with explicit constraint wording. | Only one branch considered, or constraints not named. |
| Governance anchoring | ≥1 explicit link from a branch to NIST AI RMF, OWASP ML Top 10, or MITRE ATLAS. | None cited, or cited without saying which branch. |
| Length discipline | Fits one page (print preview or ≤800 words of prose + tables). | Multi-page essay without tabular structure. |

Grading: five of six pass = accept. Four of six = revise. Three or fewer = reject.

## 5. Common mistakes

- **Collapsing CoT into Decomposition.** Chain-of-Thought externalises reasoning in-line; Decomposition explicitly splits the task into subproblems. They are sibling branches.
- **Calling Self-Consistency a reasoning technique.** Self-Consistency is Ensembling. It samples multiple paths from an underlying CoT prompt; the ensembling is the technique, not the thought generation it rides on.
- **Treating ReAct as a top-level branch.** ReAct is an agentic composition pattern that sits alongside the six branches and combines Thought Generation + Self-Criticism + external tool calls. The Prompt Report covers it under agents.
- **Equating "zero-shot" with "no prompt engineering".** Zero-Shot is a rich branch of its own (Role, Style, Emotion, S2A, SimToM, RaR, RE2, Self-Ask). "Zero-shot" means zero exemplars, not zero scaffolding.
- **Using benchmark accuracies in the walkthrough.** This exercise is about taxonomy, not comparison. Numeric claims drift and belong in exercises 02 and 03 where the learner runs their own evaluation.
- **Citing the taxonomy without a URL anchor.** Reviewers need a one-click path to confirm the branch assignment. Link to the arXiv section anchors, not just the paper landing page.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. The canonical taxonomy underpinning this exercise.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. Map/Measure/Manage/Govern functions used for the governance-anchor check.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Attack-surface taxonomy for the branch-to-risk mapping.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Adversary tactics catalogue referenced when the learner links a branch to a concrete attack path.
