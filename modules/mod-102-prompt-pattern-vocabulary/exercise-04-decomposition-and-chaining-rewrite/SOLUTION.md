# Exercise 04 — Decomposition and Chaining Rewrite

## 1. Solution overview

Goal: take a single monolithic prompt that "does everything in one call" and rewrite it as an explicit pipeline — either (a) in-prompt decomposition (Least-to-Most / Plan-and-Solve) or (b) multi-call chaining with named stages. The learner must choose the right pattern, justify the split, and show the two artefacts can be reviewed separately.

This solution delivers:

- a **starting monolithic prompt** for a realistic authoring task (meeting-notes → action items);
- a **Least-to-Most in-prompt rewrite** with the plan, the step-by-step execution, and the schema contract;
- a **multi-call chain rewrite** with three named stages (extract → classify → format), including the inter-stage data contracts;
- a **decision rule** for in-prompt vs. multi-call;
- a **rubric** that grades the split itself, not the final-stage quality.

Scope boundary: no CoT or self-consistency variants; those were exercised in 03. No tool use; that is exercise 05. The learner is comparing *where the pipeline seams live*, not *how the model reasons at each node*.

## 2. Implementation — Worked answer

### 2.1 Starting monolith

```
SYSTEM: You are a product-ops assistant.
USER:
Here is a meeting transcript. Identify all action items, assign each to one of
{"engineering","design","product","unassigned"}, flag urgent ones, and return a
markdown bulleted list grouped by owner with urgent items bolded. If nothing is
actionable, say "No action items".

<<TRANSCRIPT>>
```

Why this is a bad single call:

1. **Three distinct cognitive steps are fused** (extract, classify, format). A failure in any one is invisible in the output.
2. **No intermediate contract.** Downstream tools (a Slack poster, a ticket creator) cannot consume the markdown without reparsing.
3. **No separable evaluation.** Precision/recall on extraction, accuracy on classification, and lint on formatting share one aggregate quality number.
4. **Weak handle for safety review.** Owner strings are not constrained — the model can invent teams.

### 2.2 Variant A — In-prompt decomposition (Least-to-Most)

Use when the stages are *small*, *tightly coupled*, and must share the same context window to keep cost and latency low.

```
SYSTEM:
You are a product-ops assistant. Follow the plan below exactly, in order,
and stop at the final step. Respond only with the JSON object described
at the end.

PLAN:
  Step 1 — EXTRACT: list every statement in the transcript that commits
    someone to a future action. Quote each one verbatim.
  Step 2 — CLASSIFY: for each extracted item, assign owner from exactly
    the set {"engineering","design","product","unassigned"}. If no owner
    can be inferred, use "unassigned". Do not invent owners.
  Step 3 — FLAG_URGENCY: mark each item {"urgent": true | false}. Urgent
    means the transcript says "today", "ASAP", "before EOD", "blocker",
    or "P0".
  Step 4 — EMIT: return a JSON object of the form:
    {
      "action_items": [
        {"text": <verbatim quote>, "owner": <enum>, "urgent": <bool>},
        ...
      ]
    }
  If Step 1 yields no items, emit {"action_items": []} and stop.

USER:
Transcript:
<<TRANSCRIPT>>
```

Why this is better than the monolith but still *one call*:

- The plan is explicit; a reviewer can diff the plan without reading the output.
- The owner enum is pinned; the "do not invent owners" instruction closes one of the common failure modes.
- The JSON schema replaces markdown; downstream tools can consume directly.
- The empty-list branch is explicit, so the model does not drift into free-form "No action items" prose.

What this variant does *not* give you:

- Separable per-stage metrics.
- The ability to retry Step 2 without re-running Step 1.
- The ability to put a deterministic validator between stages.

### 2.3 Variant B — Multi-call chain

Use when any of the following hold:

- Per-stage metrics are required for evaluation or governance.
- A deterministic validator must sit between stages (e.g., enum check before classification is used downstream).
- Stages have different cost/latency profiles and you want to use a smaller model for a cheap stage.
- Any stage might loop or retry independently.

Chain layout:

```
  transcript ──▶ [Stage 1: Extract] ──▶ List<Quote>
                                         │
                                         ▼
                              [validator: dedupe + non-empty]
                                         │
                                         ▼
               List<Quote> ──▶ [Stage 2: Classify] ──▶ List<ClassifiedItem>
                                         │
                                         ▼
                           [validator: owner ∈ enum]
                                         │
                                         ▼
              List<ClassifiedItem> ──▶ [Stage 3: Format + Urgency] ──▶ FinalJSON
```

Stage 1 — Extract:

```
SYSTEM: Return only a JSON array of strings. Each string is a verbatim
quote from the transcript that commits someone to a future action. Do
not paraphrase, re-order, or merge.
USER: Transcript:
<<TRANSCRIPT>>
```

Deterministic validator after Stage 1:

```python
def validate_extract(quotes: list[str], transcript: str) -> list[str]:
    seen, out = set(), []
    for q in quotes:
        q = q.strip()
        if not q or q in seen:
            continue
        if q not in transcript:                 # anti-hallucination guard
            raise StageError("extracted quote not found in transcript")
        seen.add(q); out.append(q)
    return out
```

Stage 2 — Classify (small model, cheap):

```
SYSTEM: For each action-item quote, return exactly one owner from
{"engineering","design","product","unassigned"}. If the quote does not
name a clear owner, return "unassigned". Reply with a JSON array where
the i-th element is the owner of the i-th input quote.
USER: Quotes:
<<QUOTES_JSON>>
```

Validator after Stage 2:

```python
ALLOWED = {"engineering","design","product","unassigned"}

def validate_classify(owners: list[str], n: int) -> list[str]:
    if len(owners) != n: raise StageError("owner count mismatch")
    for o in owners:
        if o not in ALLOWED: raise StageError(f"bad owner {o!r}")
    return owners
```

Stage 3 — Format + urgency (deterministic, no LLM needed):

```python
URGENT_MARKERS = {"today","asap","before eod","blocker","p0"}

def finalise(quotes, owners):
    items = []
    for q, o in zip(quotes, owners):
        urgent = any(m in q.lower() for m in URGENT_MARKERS)
        items.append({"text": q, "owner": o, "urgent": urgent})
    return {"action_items": items}
```

Urgency was moved out of the LLM because it is a pure keyword rule; keeping it in-model wastes tokens and introduces a drift surface. The learner should name this decision in their write-up — pushing deterministic work out of the LLM is a core chaining skill.

### 2.4 Decision rule: in-prompt vs. multi-call

Use **Variant A (in-prompt decomposition)** when all of the following hold:

- Stages share essentially the same context (transcript, whole document).
- No stage needs per-item retry or a deterministic validator between stages.
- Aggregate latency budget is tight (one network round trip).
- Per-stage metrics are *not* required for evaluation or governance.

Use **Variant B (multi-call chain)** when any of the following hold:

- Per-stage metrics are required.
- A deterministic validator must sit between stages.
- Any stage benefits from a smaller/cheaper model or a different provider.
- Any stage may fail and retry independently.
- The intermediate representation needs to be stored (e.g., for audit).

The learner's write-up must pick one, say which rule above forced the pick, and acknowledge the trade-off (latency and plumbing cost for B, opacity and no per-stage metrics for A).

### 2.5 Delivered artefacts

- `prompts/monolith.txt` — the starting monolithic prompt (verbatim from §2.1 or the learner's own task).
- `variant-a/plan.txt` — the in-prompt plan with schema.
- `variant-b/stage1.txt`, `variant-b/stage2.txt`, `variant-b/validators.py` — the chain pieces.
- `report.md` — the four-section analysis: (1) why the monolith is brittle, (2) which variant was chosen, (3) which decision-rule forced the choice, (4) what was moved out of the LLM and why.

## 3. Validation steps

1. **Read the plan aloud.** For Variant A, confirm the plan is a numbered list with one verb per step and an explicit schema at the end. If a step is ambiguous, send back.
2. **Confirm enum pinning.** Reviewer greps the plan or Stage-2 prompt for the owner enum. Must be verbatim and must include the escape label ("unassigned").
3. **Confirm anti-hallucination guard on extracted quotes.** The extract validator (B) or the "quote each one verbatim" instruction (A) must exist.
4. **Confirm what is *not* in the LLM.** For Variant B, urgency flagging should be deterministic. Reviewer confirms this moved out; a Variant B that still asks the LLM to flag urgency is under-decomposed.
5. **Diff monolith vs. rewrite.** Reviewer runs both on three transcripts (one empty, one single-owner, one ambiguous) and confirms the rewrite's failure modes are *different and more inspectable* than the monolith's.
6. **Read the decision line.** The write-up must contain one sentence of the form *"We picked Variant X because <rule from §2.4>."* No such sentence = revise.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Diagnosis of the monolith | Names ≥ 3 specific failure modes (not "it's unclear"). | Hand-waves ("it's too much for one call"). |
| Correct split | Boundaries follow the cognitive-step seams (extract / classify / format). | Boundaries cut in the middle of a step. |
| Schema discipline | Intermediate and final outputs are JSON with pinned enums. | Markdown intermediates; owner strings free-form. |
| Decision rule applied | Variant A/B pick cites a rule from §2.4. | "We chose B because it felt right." |
| Deterministic work moved out of LLM (B only) | Urgency (or equivalent keyword rule) implemented outside the model. | LLM still asked to apply a deterministic rule. |
| Validators between stages (B only) | At least one validator between consecutive stages. | Stages wired directly with no validation. |
| Threats to validity | Names ≥ 2 downsides of the chosen variant. | No downsides discussed; written as a victory lap. |

Grading: six of seven pass = accept. Five = revise. Four or fewer = reject.

## 5. Common mistakes

- **Chunking for the sake of chunking.** Splitting a 3-sentence prompt into five stages adds latency and plumbing for no quality or governance gain. The split must earn its complexity.
- **Leaving free-form markdown as the intermediate.** Reparsing markdown between stages is the second-most-common chaining bug. Intermediate representations are JSON with pinned schemas.
- **Letting the LLM do deterministic work.** If a rule is a regex, ship the regex. Urgency keyword flags, enum membership checks, and dedup live outside the LLM.
- **Omitting the empty branch.** The learner usually tests on transcripts that have action items. The "no action items" branch is the one that most often leaks into free-form prose.
- **Picking Variant B for a problem where Variant A is strictly better.** Multi-call pipelines are not automatically better. Without per-stage metrics, retries, or deterministic validators, the chain is pure overhead.
- **Not pinning owner enums.** "engineering, design, product, or anything else that seems right" is how teams appear in production that never existed.
- **No validator between stages (B).** A chain without validators is a monolith split across two API calls.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. §Decomposition (Least-to-Most, Plan-and-Solve, Decomposed Prompting).
- Zhou, D. et al. *Least-to-Most Prompting Enables Complex Reasoning in Large Language Models*. arXiv:2205.10625. Original Least-to-Most paper, needed when citing Variant A's technique by name.
- Wang, L. et al. *Plan-and-Solve Prompting*. arXiv:2305.04091. Original Plan-and-Solve paper, the closer cousin to the "numbered plan + strict schema" instance in Variant A.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. *Measure* function motivates per-stage metrics; *Manage* function motivates validators as risk controls at the stage boundaries.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Chain boundaries map to the *Input Manipulation* attack surface — an injected instruction inside the transcript can corrupt Stage 1's output before it reaches Stage 2.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Referenced when the learner discusses prompt injection in Stage 1 as an adversary-executed stage escalation.
