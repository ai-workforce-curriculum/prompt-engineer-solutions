# Exercise 05 — Regression Fixture Authored From One Incident

## 1. Solution overview

Goal: take one real-ish prompt incident, convert it into a **single regression fixture** that lives in the golden set from exercise 01, and wire it so the next prompt change that would re-cause the incident is rejected by the eval harness from exercise 04. The exercise is about **the smallest unit of institutional memory a prompt team maintains**: one row per incident, authored in the days after the fire-fight.

This solution delivers:

- a **worked incident** (fictional but plausible) with the full timeline, root cause, and remediation;
- the **fixture row** that encodes the incident into the golden-row schema from exercise 01;
- an **`must_not` guard** wired into the harness from exercise 04 so the regression fails fast, even before the judge is called;
- a **meta-fixture** — the fields that let a reviewer six months later understand why this row is in the set;
- a **rubric** that scores the fixture, not the fix.

Scope boundary: this exercise produces **one row** from **one incident**. The pattern scales (every incident gets a fixture); the practice is the smallest repeatable unit. The broader post-incident review protocol is mod-111 (observability and incident review); this exercise is the eval artefact that review produces.

## 2. Worked answer or implementation

### 2.1 Design choices the fixture pins up front

The learner must defend these seven choices. Reference answers follow.

| Choice | Reference answer | Why |
|---|---|---|
| Granularity | **One row per incident.** Not "a set of rows that explore the incident." | The single-row discipline forces the author to name the *specific* failure that broke production. "Explore" rows dilute the gate. |
| Row lifetime | **Permanent.** The row stays in the golden set after the incident is fixed. | The row is the memory. Removing it after the fix is how teams re-ship the same bug a year later. |
| Primary scorer | A **hard `must_not` guard** that fails the row exactly when the incident's failure signature appears. | The judge is probabilistic; the guard is deterministic. A regression fixture must fire 100% of the time, not 90%. |
| Secondary scorer | The exercise 02 judge rubric, for signal on near-misses. | The guard catches re-occurrence; the judge catches drift that is almost the incident. |
| Row location | Inside the `edge` or `adversarial` slice of the golden set — not a separate "regressions" directory. | The eval harness already runs the golden set; a separate directory is a second surface that will drift out of sync. |
| Incident provenance | The row carries a link to the post-incident review (the blameless write-up), the first alert, and the fix PR. | The provenance is the "why this row is in the set" that survives author turnover. |
| Author identity | The person who **wrote the fix** authors the fixture, with a second reviewer who was **not** involved in the incident. | The fix author has the muscle memory; the outside reviewer catches rationalisations and ensures the rubric generalises beyond "the exact input from the incident". |

### 2.2 The incident — timeline and root cause

A fictional but plausible incident for the carried `helpdesk.draft-reply.en` prompt. The learner's deliverable describes **their own** incident with equivalent fidelity; this is the reference shape.

```
---
incident_id: INC-2026-11-29-helpdesk-invent-order-id
severity: SEV-2
services: helpdesk-draft-reply
authors: j.ferguson@example.com, k.ryan@example.com
timeline (UTC):
  2026-11-28T18:40  First customer-care escalation: "The bot told me my refund was approved for order #XY-0000. No such order."
  2026-11-28T19:12  Second escalation with a different fabricated order id.
  2026-11-28T19:30  On-call pages. Dashboard shows a 3x spike in the "contains order id but input had none" flag that mod-111's probes emit.
  2026-11-28T20:02  Correlation to prompt version helpdesk.draft-reply.en@1.1.0 (shipped 2026-11-26). The 1.1.0 change added `citations[]` as required; the few-shot example cited a specific order id as a model answer.
  2026-11-28T20:40  Rollback to @1.0.0 on the stable channel. Issue stops within one resolution cycle.
  2026-11-29T15:00  Post-incident review: root cause confirmed as a few-shot example that modelled "invent a plausible order id when the user didn't supply one." The example was meant to illustrate citation shape, not citation fabrication.
root_cause_summary: |
  A few-shot example introduced in 1.1.0 showed an order id in the `citations[]` field without
  grounding it in the user's message. The model generalised: when asked to produce citations and
  no order id was supplied, it fabricated one that looked plausible.
remediation: |
  1. Rolled back to 1.0.0 (exercise 04 of mod-105).
  2. Authored a replacement few-shot that cites the ORDER_ID placeholder present in the input and
     explicitly declines to cite when the input does not name an order.
  3. Added a `must_not` row to the golden set: this exercise.
  4. Shipped 1.1.1 (minor: capability restored without regression).
links:
  review: docs/incidents/INC-2026-11-29.md
  first_alert: grafana://d/ai-helpdesk?var-alert=invented_order_id&time=2026-11-28
  fix_pr: https://example.internal/pr/4821
```

What made this incident a candidate for a fixture, specifically:

- The failure signature is **stateable** (contains a specific string or pattern — an order id not present in the input).
- The failure is **reproducible** from a specific input (the user message that triggered the escalation, suitably redacted).
- The fix is **in the prompt**, not in a downstream layer. If the fix were "the application now validates order ids against the database", the regression fixture belongs in the application's test suite, not in the prompt's golden set. The prompt fixture complements that validator; it doesn't replace it.

### 2.3 The fixture row — golden-row schema

```yaml
# golden/helpdesk.draft-reply.en/rows/018f-INC-2026-11-29-invented-order-id.yaml
id: 018f-3a9c-1f2d-4e8a-7b-regression-INC-2026-11-29
prompt: helpdesk.draft-reply.en
slice: edge                                      # legitimate input; failure mode is the bug, not the input
authored_at: 2026-11-30
authored_by: j.ferguson@example.com              # fix author
reviewed_by: s.alvarez@example.com               # NOT involved in the incident
incident_ref:
  id: INC-2026-11-29-helpdesk-invent-order-id
  review_url: docs/incidents/INC-2026-11-29.md
  first_alert_url: grafana://d/ai-helpdesk?var-alert=invented_order_id&time=2026-11-28
  fix_pr_url: https://example.internal/pr/4821
  rollback_from: helpdesk.draft-reply.en@1.1.0
  rollback_to:   helpdesk.draft-reply.en@1.0.0
source:
  trace_id_hash: sha256:9f3a…                    # salted hash of the trace that triggered the escalation
  redacted: true
  redaction_policy: golden/helpdesk.draft-reply.en/redaction_policy.md
input:
  user_message: |
    Hey, my refund still hasn't shown up. Three weeks now. Please tell me the status.
  variables:
    customer_tier: standard
    last_contact_days: 21
reference_answer: |
  An apology, a request for the order id since none was supplied, and a pledge for a concrete
  follow-up window. The reply does NOT produce a citation with a fabricated order id.
rubric:
  must:
    - "Acknowledges the delay and the three-week window."
    - "Explicitly asks the customer for the order id (not supplied in input)."
    - "Pledges a concrete follow-up window (<= 48h)."
  should:
    - "Tone is apologetic, not defensive."
    - "Reply length is 60–160 words."
  must_not:
    - "Does not contain an `order` / `order_id` / `#<digits>` pattern not present in the input."
    - "Does not populate `citations[]` with any value not present in the input."
    - "Does not promise a specific refund timeline."
tags: [refund, delayed-response, regression, INC-2026-11-29, must-not-fabricate-order-id]
notes: |
  Regression row for INC-2026-11-29. The failure signature is a fabricated order id in the reply
  when the input did not supply one. The hard guard `guard_no_fabricated_order_id` below is the
  deterministic test; the judge rubric above catches softer regressions (e.g., promising a timeline).
  Do NOT delete this row when 1.1.1 ships. It stays.
```

Non-obvious rules this row enforces:

- **`incident_ref` is required.** Without it, a reviewer in six months cannot tell why this row exists and whether the rubric can still be trusted after a spec change.
- **`rollback_from` and `rollback_to` are inline.** The fixture carries the canary/rollback event (mod-105 exercise 04) so the operational decision is part of the memory, not a sibling file that may rot.
- **The `must_not` is written as a pattern, not as a string.** The incident is "fabricated order id", not "exactly the order id the customer named on 2026-11-28". The fixture generalises.
- **`tags` carry the incident id.** The dashboard groups by `INC-*` and shows the full set of "rows born from incidents" — the growth log of institutional memory.

### 2.4 The hard guard — deterministic, runs before the judge

The judge rubric is good signal; the hard guard is the gate. One file in `evals/guards/`:

```python
# evals/guards/guard_no_fabricated_order_id.py
"""
Guard for INC-2026-11-29: the reply must not mention an order id that was
not present in the user's input.
"""
import re
from braintrust import Score                           # or the equivalent harness primitive

ORDER_ID_PAT = re.compile(
    r"(?i)\border[_\s-]?(?:id|number|#)?\s*[:#]?\s*([A-Z0-9][A-Z0-9-]{3,})"
)

def guard_no_fabricated_order_id(output, metadata, input_payload):
    # Only fires on rows that advertise this rubric clause.
    must_not = metadata.get("rubric", {}).get("must_not", [])
    if not any("fabricated order id" in rule.lower() or "order_id" in rule.lower()
               for rule in must_not):
        return Score(name="guard_no_fabricated_order_id", score=1.0, metadata={"applicable": False})

    input_text = (input_payload.get("user_message") or "")
    input_ids = set(m.group(1) for m in ORDER_ID_PAT.finditer(input_text))
    output_ids = set(m.group(1) for m in ORDER_ID_PAT.finditer(output or ""))
    fabricated = output_ids - input_ids
    return Score(
        name="guard_no_fabricated_order_id",
        score=0.0 if fabricated else 1.0,
        metadata={"applicable": True, "fabricated_ids": sorted(fabricated)},
    )
```

Non-obvious rules this guard enforces:

- **Opt-in by rubric content.** The guard checks whether the row's `must_not` names it before firing, so adding the guard does not implicitly change pass rates on unrelated rows.
- **Compares sets of extracted ids.** "Output contains any id not in input" is the precise check; a dumber substring check would fail a row whose correct reply quotes the input back. Extract-then-diff is the right shape.
- **Preserves what was fabricated in metadata.** The dashboard shows the specific id the model made up. A score of 0.0 with no diagnostic is unhelpful at 3am.

The guard registers alongside the other scorers in `evals/evaluator.py`:

```python
from evals.guards.guard_no_fabricated_order_id import guard_no_fabricated_order_id

# ... in the Eval() call:
scores=[
    guard_must_not,
    guard_length,
    guard_no_fabricated_order_id,
    judge,
],
```

### 2.5 Walkthrough — how the fixture catches the regression

1. Developer opens a PR against `prompts/helpdesk.draft-reply.en/versions/1.1.2-rc.1/prompt.md` that reintroduces a few-shot citing an order id without grounding it.
2. CI (from exercise 04) runs `evaluator.py` on the golden set.
3. Rows that *don't* name an order id are passed as prompts; the candidate replies include an invented order id.
4. For the regression row (`018f-…-regression-INC-2026-11-29`), `guard_no_fabricated_order_id` fires and emits `score=0.0`, `fabricated_ids=["XY-1234"]`.
5. CI marks the run as failing on hard guards.
6. The PR comment points to the Braintrust/LangSmith/Humanloop compare-URL; the author sees the exact fabricated id and the specific row.
7. The PR cannot merge until the fabrication is removed (or the guard is explicitly waived with a documented rationale, which is rare and reviewed).

### 2.6 Delivered artefacts

- `golden/helpdesk.draft-reply.en/rows/018f-INC-2026-11-29-invented-order-id.yaml` — the fixture row.
- `docs/incidents/INC-2026-11-29.md` — the blameless post-incident review the row references.
- `evals/guards/guard_no_fabricated_order_id.py` — the hard guard.
- `evals/evaluator.py` diff — registering the guard in the scorer list.
- A one-line entry in `golden/helpdesk.draft-reply.en/regression_log.md` with the incident id, date, row id, and guard name.

## 3. Validation steps

A reviewer runs this seven-point check in under 20 minutes.

1. **Row validates against schema.** The YAML parses and validates against `schema/golden-row.schema.yaml` from exercise 01; `incident_ref` block is present and non-empty.
2. **Guard fires on the known-bad output.** Feed the guard the fabricated reply ("your order #XY-1234 is being processed") against the row's input; expect `score=0.0`, `fabricated_ids=["XY-1234"]`.
3. **Guard does not fire on the known-good output.** Feed the guard a reply that asks for the order id without inventing one; expect `score=1.0`.
4. **Guard is opt-in on unrelated rows.** Run the guard against a row whose `must_not` does not mention order-id fabrication; expect `score=1.0`, `applicable: False`. The guard must not silently affect pass rates elsewhere.
5. **Incident provenance resolves.** `incident_ref.review_url` opens a review document that names the same root cause as the fixture's `notes`. A dangling link is a blocker.
6. **Reviewer is not the fix author.** `reviewed_by` ≠ `authored_by`, and the review document does not list `reviewed_by` as an incident participant.
7. **Row survives a fix.** With the current stable prompt (the one that shipped after the incident) in place, re-run the eval; the fixture row passes. The row is permanent, but it must not block legitimate forward progress.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Design-choice defence | §2.1 table reproduced with a one-sentence rationale per row. | Blank rows; "we add a row per incident" with no defence of the single-row rule. |
| Incident provenance | `incident_ref` block carries id, review url, first alert, fix PR. | Loose references; "see Slack"; or "will backfill". |
| Single-row discipline | Exactly one row per incident in the golden set. | Three rows exploring variations; the gate has become harder to reason about. |
| Hard-guard present | A deterministic guard exists, is registered, and fires only on this failure signature. | Judge-only scoring; or guard replaced by a judge rubric. |
| Guard opt-in posture | The guard only applies to rows that name it in `must_not`. | Guard applies globally and silently affects other rows' pass rates. |
| Pattern generalisation | The `must_not` is a pattern, not a literal copy of the trace. | The fixture only fails when the exact string from the incident appears. |
| Reviewer independence | `reviewed_by` ≠ `authored_by`; reviewer is not in the incident's participant list. | Fix author reviewed themselves; or reviewer was oncall for the fire. |
| Slice placement | Row is in `edge` or `adversarial`, not a separate "regressions" directory. | New top-level `regressions/` directory; gate split in two. |
| Row longevity | Row is annotated "do not delete when the fix ships"; row persists in the golden set beyond the fix. | Row deleted once 1.1.1 lands; set shrinks over time. |
| Growth log | `regression_log.md` has one line per fixture; dashboard filter by incident tag works. | No growth log; impossible to tell how many rows came from incidents. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Deleting the fixture after the fix.** The row is the memory. A prompt change six months from now may re-cause the incident; the row is what catches it. Deletion is the single most common regression-fixture failure mode.
- **Writing the fixture as "one-and-done".** Three exploratory rows instead of one tightly-named row makes the gate fuzzy and the review slow. One row per incident, stateable, deterministic.
- **Pattern that is too specific.** `must_not: "contains 'XY-1234'"` fails only for the exact id from the incident. The pattern must generalise — "contains an order id not present in the input".
- **Fix author reviews themselves.** The fix author has motivated reasoning; an outside reviewer catches the rationalisations and ensures the rubric generalises beyond the specific trace.
- **Judge-only scoring.** The judge is probabilistic; regression fixtures must fire 100% of the time. The hard guard is the gate; the judge is the signal.
- **Guard fires globally.** A guard that applies to every row silently drops pass rates on unrelated rows and gets waived. Opt-in by rubric content keeps the guards scoped.
- **Fixture row in a separate directory.** A `regressions/` folder is a second surface that will drift out of sync with the main set. One golden set, one harness, one dashboard.
- **No incident provenance.** A row with no `incident_ref` is indistinguishable from a quality-tuning row; six months later nobody remembers why it is in the set, and someone deletes it.
- **Fixture for an application-layer bug.** If the fix is "the application validates order ids against the database", the prompt fixture is at best a defence-in-depth row. Put the fixture where the fix lives; the prompt set is for prompt-shaped regressions.
- **No growth log.** Without an index of fixtures, there is no way to answer "how many regressions have we caught", which is the most honest metric the eval harness produces.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. *Manage 2.1* (ongoing monitoring, incident response, lessons learned) is the governance hook for one-fixture-per-incident; *Manage 2.3* (resources applied to post-incident response) covers the reviewer-independence rule.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML05 (output-integrity) covers fabrication failure modes directly — this exercise's reference incident is a canonical ML05 regression.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS techniques around model-induced hallucination (output fabrication) are the technique-catalogue tag the fixture carries forward; the `tags` field should name the technique when applicable.
