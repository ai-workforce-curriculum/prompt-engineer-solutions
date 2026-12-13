# Exercise 06 — Pattern Decision Rubric for One Application

## 1. Solution overview

Goal: pull exercises 01–05 into a single, defensible **pattern decision rubric** scoped to one named application. The learner names the app, enumerates the authoring constraints (quality, latency, cost, auditability, injection surface, exemplar availability), and produces a one-page decision table that maps constraints to prompting patterns from *The Prompt Report* taxonomy.

The rubric's job is to let the next engineer look at a new sub-task in the same application and pick a pattern in under five minutes without re-reading the Prompt Report.

This solution delivers:

- a **named worked application** ("Support-Triage Copilot") with a realistic constraint profile;
- the **decision table** mapping constraints → pattern → rationale → owner;
- a **worked example** where three sub-tasks are routed through the rubric;
- a **governance tie-in** so the rubric is reviewable under NIST AI RMF;
- a **grading rubric** reviewers use to accept, revise, or reject a learner's version.

Scope boundary: this exercise does not build the app. It produces the decision document that governs *how prompts are authored* inside that app.

## 2. Implementation — Worked answer

### 2.1 Application profile

**Name:** Support-Triage Copilot

**What it does:** ingests inbound customer messages (chat, email) and produces, per message: (a) a routing label from a closed menu, (b) a one-sentence summary for the agent's queue view, (c) a drafted response that an agent reviews before sending.

**Constraints that drive pattern choice:**

| Constraint | Value / threshold | Why it matters |
|---|---|---|
| p95 latency | ≤ 1.5s for routing, ≤ 3s for summary, ≤ 6s for draft | Agents watch the queue live; slow routing kills product value. |
| Cost / message | ≤ \$X at target volume | Volume is high enough that a 5× token multiplier matters. |
| Label set | Closed, four values + "unknown" | Constrained output is cheap to grade; "unknown" prevents fabrication. |
| Exemplar availability | ~500 reviewed historical tickets with labels and agent-rewritten drafts | Enough for few-shot; too few for fine-tuning. |
| Audit requirement | Every drafted response has a stored justification trail | Compliance review samples responses weekly. |
| Injection surface | User message is untrusted; policy text in the retrieval index is trusted | Drives the injection controls at each stage. |
| Agent-in-loop | Human reviews every outbound draft | Allows higher-latency reasoning on the draft stage only. |

The learner's write-up substitutes their own app and lists the analogous numbers. The *shape* of the profile is what matters.

### 2.2 The decision table

The rows are **sub-tasks inside the app**; the columns are the signals from §2.1. The right-most column is the pattern chosen from the Prompt Report taxonomy. Every row cites the constraint that forced the choice.

| Sub-task | Latency | Audit | Tooling | Exemplars | Chosen pattern | Primary branch | Why this pattern |
|---|---|---|---|---|---|---|---|
| Route message to label | Tight (≤1.5s) | Store label + input | None | KNN over 500 historical | Few-shot (K=4, KNN) + closed-enum output | ICL | Closed label, exemplars raise accuracy, no reasoning scaffold needed. |
| One-sentence summary | Medium (≤3s) | Store summary | None | Few exemplars, mostly zero-shot style | Zero-shot with explicit style + length constraint | Zero-Shot | Summary quality is scaffold-sensitive, not exemplar-sensitive; exemplars crowd the context. |
| Drafted response (standard) | Relaxed (≤6s) | Store draft + policy refs | Retrieval over policy index | Historical agent-rewritten drafts | Retrieval + few-shot + Chain-of-Verification | ICL + Self-Criticism | Draft must cite policy; CoVe checks the draft against retrieved snippets before surfacing to the agent. |
| Drafted response (unknown-policy case) | Relaxed (≤6s) | Store draft + reasoning | Retrieval + policy search | Few | ReAct with closed tool set | Agents / Decomposition | If the standard retrieval misses, a bounded ReAct loop searches the policy index with a step cap. |
| Low-confidence routing escalation | Medium (≤3s) | Store samples + votes | None | Same as routing | Self-Consistency over the few-shot routing prompt (N=5) | Ensembling | Only run when the single-sample routing confidence is below threshold, to amortise the 5× cost. |
| Cross-check a response against policy (compliance sample, weekly) | Relaxed | Store critique | Retrieval | — | Self-Refine with closed defect set | Self-Criticism | Offline; the critic schema matches the compliance defect catalogue. |

### 2.3 Cost / quality / audit trade-off recap

| Signal | Rule the rubric applies |
|---|---|
| Tight latency + closed output | Prefer Zero-Shot or small-K Few-shot; avoid CoT, avoid ensembling. |
| Reasoning-limited + relaxed latency | Prefer Chain-of-Thought (hidden scratchpad, schema-bound surface). |
| Confidence signal required | Prefer Self-Consistency; gate it on a cheap confidence trigger so the N× cost is paid only when needed. |
| Information lives outside the model | Prefer ReAct with a closed tool list; add a budget cap. |
| Reviewer-visible second-pass needed | Prefer Self-Refine with a closed defect set. |
| Task is two or more distinct steps that can be measured separately | Prefer multi-call Decomposition over in-prompt plan-and-solve. |
| Task is two or more distinct steps sharing context, no per-stage metric need | Prefer in-prompt Least-to-Most / Plan-and-Solve. |

These rules are *the rubric* — the decision table in §2.2 is the rubric applied once. The write-up must state the rules; the table alone does not generalise.

### 2.4 Governance anchoring

The rubric is useful because it maps directly to the NIST AI RMF functions:

- **Map.** The "Chosen pattern" column answers "what technique is in use here", required for system cards and risk registers.
- **Measure.** The pattern choice determines which metrics are tracked (accuracy and parse-rate for ICL, confidence histogram for Self-Consistency, defect-recurrence for Self-Refine, trace length for ReAct).
- **Manage.** The rubric's thresholds (latency budget, confidence trigger, step cap) are the risk controls the manage function references.
- **Govern.** The rubric is the governance artefact; it is the thing a review board reads before approving a new sub-task.

The learner's write-up must name at least two sub-tasks and show which AI RMF function is served by the pattern choice.

Injection and safety considerations map to:

- **OWASP ML Top 10** — the untrusted-input stage (ReAct `fetch` on arbitrary retrieved content) and the critic-manipulation stage (Self-Refine) are the two concrete attack surfaces to flag in the write-up.
- **MITRE ATLAS** — cite the retrieval-poisoning and prompt-injection techniques for the response-drafting sub-task; the rubric names both the surface and the mitigating control.

### 2.5 Delivered artefacts

- `app_profile.md` — the constraint profile from §2.1, instantiated for the learner's own app.
- `decision_table.md` — the table from §2.2, one row per sub-task identified in the learner's app.
- `rubric_rules.md` — the generalised rules from §2.3.
- `governance_map.md` — the NIST / OWASP / ATLAS anchors.
- `report.md` — a one-page narrative pointing at the four files, naming unresolved questions (where the rubric is silent), and listing the review cadence (when the rubric is re-opened).

## 3. Validation steps

1. **Shape check on the app profile.** Reviewer confirms the profile names latency, cost, label structure, exemplar availability, audit requirement, injection surface, and human-in-loop status. Missing any of these = revise.
2. **Pattern-to-branch check.** Reviewer confirms every "Chosen pattern" cell cites a branch from the Prompt Report taxonomy (ICL, Zero-Shot, Thought Generation, Decomposition, Ensembling, Self-Criticism, or Agents).
3. **Constraint-to-rule traceability.** For each decision-table row, reviewer traces back to one rule in §2.3. If a row has no matching rule, either the rule set is incomplete or the row is arbitrary.
4. **Threshold concreteness.** Reviewer checks that latency, cost, and confidence thresholds are *numbers or symbolic ranges*, not words like "fast" or "cheap".
5. **Governance tie-in.** Reviewer confirms at least two NIST AI RMF function labels (Map / Measure / Manage / Govern) appear against named sub-tasks.
6. **Silence check.** Reviewer confirms the write-up has a section naming the sub-tasks or constraints the rubric does *not* cover (e.g., multilingual inputs, new label expansion).
7. **Re-opening cadence.** Reviewer confirms the write-up names a date or trigger for when the rubric is next reviewed (quarterly, after N incidents, when provider changes).

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| App profile completeness | All seven signals from §2.1 named with concrete values. | Any signal absent or filled with "TBD". |
| Decision-table coverage | ≥ 4 sub-tasks, each mapped to a distinct pattern or an intentional repeat with justification. | Fewer than 3 sub-tasks, or every row uses the same pattern. |
| Branch-level citation | Every chosen pattern names its Prompt Report branch. | Pattern named without a branch. |
| Threshold concreteness | Latency, cost, confidence thresholds are numeric or symbolic ranges. | Only adjectives ("fast", "high-quality"). |
| Rule traceability | Each row traces to a rule in §2.3 (or a learner-added rule). | Rows that cannot be traced to a rule. |
| Governance anchor | ≥ 2 AI RMF functions tied to named sub-tasks; at least one OWASP or ATLAS reference for injection surface. | No governance section, or anchors not tied to sub-tasks. |
| Silence + review cadence | Rubric gaps named; re-opening trigger defined. | "The rubric covers everything" — immediate revise. |

Grading: six of seven pass = accept. Five = revise. Four or fewer = reject.

## 5. Common mistakes

- **Starting from the patterns, not the constraints.** The learner picks their favourite techniques and backfills constraints. The rubric must run from the constraint *to* the pattern.
- **One pattern for everything.** "We use Chain-of-Thought for the whole app" is an architecture smell. Sub-tasks have different profiles.
- **Thresholds in adjectives.** "We use CoT when the task is complex" is unusable. Replace with "when the base-rate accuracy at K=4 is below 0.85" or a comparable concrete trigger.
- **Treating Self-Consistency as free.** The 5× multiplier must appear in the cost column. Gate self-consistency on a cheap trigger (confidence threshold on single-sample output), do not run it on every call.
- **Omitting the injection surface.** Any sub-task that reads untrusted text (customer message, fetched page, retrieved doc) is an input-manipulation surface. The rubric must name the mitigating control.
- **No re-opening trigger.** A rubric that never re-opens becomes stale within one provider upgrade. Name the trigger.
- **Pretending the rubric covers everything.** The silence section is the single biggest signal that the learner understands their own document. Omitting it is a reject.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. The source of the branch names and techniques referenced throughout the rubric.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. Map / Measure / Manage / Govern functions are the governance scaffold under which the rubric sits.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Injection and data-manipulation categories referenced for the untrusted-input sub-tasks.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Adversary tactic catalogue referenced when the rubric names mitigating controls against retrieval poisoning and prompt injection.
