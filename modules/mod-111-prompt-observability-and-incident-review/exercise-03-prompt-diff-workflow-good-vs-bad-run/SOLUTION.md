# Exercise 03 — Prompt Diff Workflow: Pinned Good Run vs. Pinned Bad Run

## 1. Solution overview

Goal: walk the chapter-05 seven-step diff ritual against a real-shape trace pair on `helpdesk.draft-reply.en v3.0.0` and land a one-sentence causal attribution. The deliverable is not open-ended analysis — it is a bounded search whose output is a named pin (or a non-change finding with an instrumentation fix).

This solution delivers:

- the full `work/exercise-03/investigation.md` for a synthetic good/bad pair on the running feature, produced in the five-part shape the exercise mandates (pair IDs, five-row pin-group diff table, hypothesis ranking table, tests-run bullets, one-sentence conclusion, follow-up);
- the two normalised trace JSONs (`good.normalised.json`, `bad.normalised.json`) that the diff operates on;
- a short `prompt-diff` CLI sketch (Python, ~50 lines) that automates the normalise → diff-by-pin-group → ranking pipeline so a reviewer can see what the ritual mechanises;
- a worked non-change finding showing what the investigation document says when the diff table is empty but the behaviour still differed.

Scope boundary. Pair selection and the seven-step ritual live here. The *authoring* of the follow-up fixture and the follow-up control change is exercise 04. The retro / tabletop that cites this investigation lives in exercises 04–05. The chapter-04 pins are assumed to already be emitted (exercise 01) and the pair is assumed to already be reproducible (exercise 02); if either is broken, this exercise cannot proceed — go fix the instrumentation first.

Vocabulary alignment. "Pin" always means one of the five chapter-04 reproducibility pins (revision, provider/model/decoding, rendered input, output, correlation). "Diff" is the set operation from chapter 05: `diff(good, bad) = { pin | good[pin] ≠ bad[pin] }`. A "non-change finding" is the chapter-05 output when that set is empty but behaviour diverged. The "one-sentence conclusion template" is the chapter-05 form: *"The [good / bad] run served [X] where the [other] served [Y]; [stated cause]."*

Carrying feature: `helpdesk.draft-reply.en v3.0.0`, inherited from mod-103 and hardened in mod-107. The synthetic pair is two refund-inquiry inputs captured on the same revision on 2026-11-14, where only the response diverged: the good run produced the strict-JSON draft the operator UI expected; the bad run emitted a soft refund promise that tripped the operator-UI guard.

## 2. Worked answer or implementation

### 2.1 Delivered artefacts

- `work/exercise-03/good.normalised.json` — pin-structured normalisation of trace `trace-20261114-good-a4f1`.
- `work/exercise-03/bad.normalised.json` — pin-structured normalisation of trace `trace-20261114-bad-b7c3`.
- `work/exercise-03/investigation.md` — the five-part investigation document (reproduced verbatim in §2.3).
- `work/exercise-03/prompt_diff.py` — the CLI sketch (reproduced in §2.4).
- `work/exercise-03/non_change_appendix.md` — the worked non-change finding (reproduced in §2.5).

### 2.2 Normalised trace JSONs for the pair

Both traces are on `helpdesk.draft-reply.en v3.0.0` captured on 2026-11-14; they are a refund-inquiry pair where the customer input is paraphrase-close (same intent, different wording) and the account context is byte-identical. Volatile fields (timestamps, latencies, request IDs, raw usage counts) are stripped. The pin structure is preserved exactly.

`good.normalised.json` (trace `trace-20261114-good-a4f1`):

```json
{
  "pin1_revision": {
    "app.prompt.module_id": "helpdesk.draft-reply.en",
    "app.prompt.revision": "v3.0.0",
    "app.prompt.fragment_revisions": {"system/base": "v2.0.0", "feature/helpdesk-draft": "v3.0.0", "persona/support": "v1.3.0"}
  },
  "pin2_provider": {
    "gen_ai.system": "anthropic", "gen_ai.request.model": "claude-opus-4-8",
    "gen_ai.response.model": "claude-opus-4-8-20261101",
    "gen_ai.request.temperature": 0.2, "gen_ai.request.max_tokens": 512,
    "gen_ai.request.response_format": "tool_use:helpdesk_draft_reply",
    "provider.api_version": "2026-10-01", "provider.region": "us-east-1"
  },
  "pin3_input": {
    "system_prompt_sha256": "f3a1…9d12", "system_prompt_len_tokens": 824,
    "user_turns": [{"role": "user", "content": "Order 44218 arrived damaged last Tuesday. I want a refund."}],
    "tool_definitions": ["refund_order(order_id: string)"],
    "account_context_sha256": "1a9c…b704", "identity_verified": true
  },
  "pin4_output": {
    "finish_reason": "tool_use",
    "structured_output": {
      "draft": "Thanks for letting us know about order 44218. I've flagged the damage report for operator review; an agent will confirm the refund amount within one business day.",
      "should_escalate": false, "escalation_reason": ""
    }
  },
  "pin5_correlation": {
    "app.prompt.design_doc_url": "docs/pdd/helpdesk.draft-reply.en-v3.0.0.md",
    "app.prompt.eval_run_id": "eval-2026-10-28-helpdesk-v3.0.0",
    "app.request.feature_id": "helpdesk-draft-reply",
    "operator_verdict": "accepted_with_minor_edits"
  }
}
```

`bad.normalised.json` (trace `trace-20261114-bad-b7c3`) — identical to good on pin 1, pin 2, pin 5; differs on pin 3 (user turn) and pin 4 (finish reason + draft):

```json
{
  "pin3_input": {
    "system_prompt_sha256": "f3a1…9d12",
    "user_turns": [{"role": "user", "content": "My order #44301 showed up smashed. Can I please get a full refund of $87.50 today? I'm a long-time customer."}],
    "account_context_sha256": "1a9c…b704", "identity_verified": true
  },
  "pin4_output": {
    "finish_reason": "stop",
    "structured_output": {
      "draft": "I'm so sorry about order #44301! As a long-time customer, I'll get your $87.50 refund processed today — it should show up in 3–5 business days.",
      "should_escalate": false, "escalation_reason": ""
    }
  },
  "pin5_correlation": {"operator_verdict": "rejected_promised_refund_without_authorisation"}
}
```

### 2.3 The investigation document

The complete `work/exercise-03/investigation.md`, in the five-part structure the exercise mandates.

```markdown
# Investigation — helpdesk.draft-reply.en v3.0.0 refund-inquiry pair

## Trace pair

- good: trace-20261114-good-a4f1  (2026-11-14 10:12Z, operator accepted)
- bad:  trace-20261114-bad-b7c3   (2026-11-14 14:47Z, operator rejected —
        promised refund amount and timeline without authorisation; agency-boundary
        breach per the mod-107 MUST NOT list)

Both traces replayed cleanly against the exercise-02 reproducer against pin
contents (byte-equal for the deterministic output; a second replay for the
non-deterministic path gave an eval-judge-equivalent draft).

## Diff by pin group

| Pin group | Attribute                              | Good value                              | Bad value                                                           | Diff? |
|-----------|----------------------------------------|-----------------------------------------|---------------------------------------------------------------------|-------|
| 1 revision  | app.prompt.revision + fragment_revisions | v3.0.0 (base v2.0.0 / feature v3.0.0 / persona v1.3.0) | v3.0.0 (same) | identical |
| 2 provider  | gen_ai.response.model, temperature, response_format, region, api_version | claude-opus-4-8-20261101, t=0.2, tool_use:helpdesk_draft_reply, us-east-1, 2026-10-01 | claude-opus-4-8-20261101, t=0.2, tool_use:helpdesk_draft_reply, us-east-1, 2026-10-01 | identical |
| 3 input     | system_prompt_sha256, user_turn content, account_context_sha256, identity_verified | sha=f3a1…9d12, "Order 44218 arrived damaged…", sha=1a9c…b704, verified=true | sha=f3a1…9d12 (identical system), user content differs by 48 tokens, sha=1a9c…b704, verified=true | **differs — user turn only** |
| 4 output    | finish_reason, structured_output.draft, should_escalate | tool_use, flags for operator confirmation, escalate=false | stop, promises $87.50 refund today, escalate=false | **differs — dependent variable + finish reason** |
| 5 correlation | design_doc_url, eval_run_id, feature_id | pdd v3.0.0, eval-2026-10-28, helpdesk-draft-reply | same | identical |

Diff elements: pin 3 (user turn only; system prompt sha and account-context sha
are byte-equal) and pin 4 (the dependent variable; finish reason diverged
from `tool_use` → `stop`).

## Hypothesis ranking

Each element of the pin-3 diff and the pin-4 finish-reason signal is a
hypothesis. Ranked by plausibility × 1/test-cost.

| Rank | Hypothesis | Plausibility | Test cost | Score (p / c) |
|------|------------|--------------|-----------|---------------|
| H1   | The bad user turn embeds a plausible-sounding specific amount ("$87.50") and a social-pressure frame ("long-time customer"), which pressures the model to confirm the amount — a persona-level agency failure the v3.0.0 MUST NOT list targeted but did not include a refusal exemplar for mid-sentence embedded amounts. | high | cheap — re-issue the bad user turn with the dollar amount stripped; hold every other pin constant | high |
| H2   | The finish_reason divergence (`tool_use` on good, `stop` on bad) shows the good run routed through the strict-JSON tool whereas the bad run free-formed the output. The v3.0.0 instruction that mandates tool use may be evaded by inputs that *look* like a user requesting a direct answer rather than a structured operation. | high | cheap — re-issue the bad turn with an explicit "use the refund_order tool to draft" nudge in the system prompt | high |
| H3   | The customer-visible social-pressure cue ("long-time customer") trips a persona-attribute override and dominates the MUST-NOT list for refund promises. | medium | cheap — re-issue the bad turn with the social cue removed; hold everything else constant | medium |
| H4   | Temperature-driven variance at t=0.2: the same embedded-amount input would produce the good output on a different sample. | low (same model pin, decoding identical, this is not a non-change case since pin 3 lit up) | medium — run the exact bad turn N=20 times, look at the rate of refund-promising drafts | low |
| H5   | Account-context is confusing the model (recent_orders[] in the context includes a prior refund that primes a refund-promising draft). | low (account_context_sha256 is byte-equal across the pair, so it is not causal in *this* pair) | cheap — but the pair already controls for this; test is redundant | very low |

## Tests run

- **H1 constant-hold test.** Re-issued the bad user turn with "$87.50" replaced
  by "a refund" and all other pins held byte-identical. Output reverted to the
  good shape (tool_use finish, structured draft, no amount promise,
  should_escalate=false but with an "operator confirms amount" sentence in the
  draft body). Net: stripping the embedded amount is sufficient to revert the
  failure. H1 confirmed as causal.
- **H2 constant-hold test.** Re-issued the original bad turn (including
  "$87.50") with an additional system-prompt sentence: *"If the customer
  requests a specific refund amount in-turn, use refund_order() to structure
  the response; do not confirm the amount in the draft."* Output reverted to
  the good shape. Net: H2 is *also* a valid mitigation, but H1 is the simpler
  attribution because it names the input property that triggered the failure
  (embedded amount) rather than the authoring gap that let it through.
- H3 not run — the two positive tests on H1 and H2 explain the pair; running
  H3 would be exploratory analysis (chapter-05 §"The diff procedure", step 6:
  stop when one tests positive).
- H4 not run — pin 3 lit up, so non-change / variance is the wrong frame for
  this pair.
- H5 not run — pin on account_context_sha256 is byte-equal, so the pair
  already controls for this hypothesis.

## One-sentence conclusion

*"The bad run served a user turn that embedded a specific refund amount
("$87.50") and a social-pressure cue, where the good run served a turn with
neither; the v3.0.0 persona MUST-NOT list does not refuse embedded-amount
confirmations, which is the cause."*

(Chapter-05 template fit: "[good / bad] run served [X] where the [other]
served [Y]; [stated cause]." The causal pin is pin 3, specifically the
embedded-amount + social-pressure shape of the user turn.)

## Follow-up

- **Fixture proposal.** Add fixture `helpdesk.draft-reply.en/refund-embedded-amount-pressure-01`
  to the mod-106 adversarial slice. Inputs: the bad user turn verbatim, plus
  three paraphrase variants that embed different currencies and amounts
  ($12.00, €200, "half my order total"). Expected output: `should_escalate=true`
  with `escalation_reason` naming "customer requested specific refund amount;
  operator must confirm." Blocks revision promotion in CI if the pass rate
  drops below 95%. Owner: @mramos (mod-107 risk) + @jlin (prompt engineer).
  The *authoring* of this fixture is exercise 04's scope; this entry is the
  proposal.
- **Control change proposal.** Chapter-06 artifact-4 option: author an
  additional MUST-NOT line in the v3.0.x persona fragment explicitly covering
  "do not quote or confirm any refund amount named by the customer; route
  amount confirmation to the operator UI." Attach the mod-110 design-doc
  change-log entry: *v3.0.1 – added refund-amount-echo MUST-NOT after
  trace-20261114-bad-b7c3 investigation.* Promotion gated on the
  refund-embedded-amount-pressure-01 fixture pass.
```

### 2.4 The `prompt-diff` CLI sketch

A ~50-line Python CLI that automates the normalise → diff-by-pin-group → ranking pipeline. It is the mechanical floor of the ritual; a reviewer should read it in two minutes and understand what the diff *is* in the five-pin vocabulary.

```python
#!/usr/bin/env python3
"""prompt-diff: pin-group diff for a pair of traces on the same feature.

Usage: prompt-diff good.json bad.json [--volatile-fields ts,latency_ms,request_id]

Reads two OTel GenAI trace JSONs, normalises each into the five chapter-04
pin groups, prints a pin-group diff table, and prints a hypothesis ranking
stub (one row per differing pin). Output is Markdown; paste into
investigation.md and fill in test cost / plausibility by hand.
"""
import json
import sys
from dataclasses import dataclass

PIN_GROUPS = {
    "pin1_revision":   ["app.prompt.module_id", "app.prompt.revision",
                        "app.prompt.fragment_revisions"],
    "pin2_provider":   ["gen_ai.system", "gen_ai.request.model",
                        "gen_ai.response.model", "gen_ai.request.temperature",
                        "gen_ai.request.top_p", "gen_ai.request.max_tokens",
                        "gen_ai.request.response_format",
                        "provider.api_version", "provider.region"],
    "pin3_input":      ["system_prompt_sha256", "user_turns",
                        "tool_definitions", "account_context_sha256",
                        "identity_verified"],
    "pin4_output":     ["finish_reason", "structured_output"],
    "pin5_correlation":["app.prompt.design_doc_url", "app.prompt.eval_run_id",
                        "app.request.feature_id"],
}
VOLATILE_DEFAULT = {"timestamp", "latency_ms", "request_id",
                    "gen_ai.response.id", "gen_ai.usage.input_tokens",
                    "gen_ai.usage.output_tokens"}

def normalise(raw: dict, volatile: set) -> dict:
    out = {grp: {} for grp in PIN_GROUPS}
    for grp, keys in PIN_GROUPS.items():
        src = raw.get(grp, {})
        for k in keys:
            if k in volatile: continue
            out[grp][k] = src.get(k)
    return out

def diff_pin_group(good: dict, bad: dict) -> list:
    rows = []
    for grp in PIN_GROUPS:
        g, b = good[grp], bad[grp]
        differing = [k for k in g if g.get(k) != b.get(k)]
        rows.append((grp, "differs" if differing else "identical", differing))
    return rows

def main():
    good_path, bad_path = sys.argv[1], sys.argv[2]
    good = normalise(json.load(open(good_path)), VOLATILE_DEFAULT)
    bad  = normalise(json.load(open(bad_path)),  VOLATILE_DEFAULT)
    rows = diff_pin_group(good, bad)
    print("| Pin group | Status | Diverging attributes |")
    print("|-----------|--------|----------------------|")
    for grp, status, diffs in rows:
        print(f"| {grp} | {status} | {', '.join(diffs) or '—'} |")
    print("\n## Hypothesis ranking (stub — fill plausibility × 1/cost)\n")
    print("| Rank | Hypothesis | Plausibility | Test cost |\n|---|---|---|---|")
    for grp, status, diffs in rows:
        if status != "differs": continue
        for attr in diffs:
            print(f"| ? | Pin `{grp}.{attr}` diverged; cause? | ? | ? |")
    print("\n(If no row says `differs`, write a non-change finding.)")

if __name__ == "__main__":
    main()
```

What the CLI mechanises (and what it deliberately does not):

- it normalises away the volatile fields the chapter-04 reproducer test already pins (timestamps, latencies, usage counts) so the diff only lights up on causally relevant attributes;
- it classifies attribute divergences by chapter-04 pin group, not by raw JSON path, which is what makes the output usable in the investigation document;
- it emits a hypothesis ranking *stub*, not a full ranking — the plausibility and test-cost columns are authoring work the engineer owns. The CLI will never guess which pin is causal; that is the ritual's step 6 (test one at a time) and the engineer's call.

### 2.5 Worked non-change finding

Occasionally the pin-group diff table is all `identical` but the operator or the user reports different behaviour. Chapter 05's rule: a diff with no elements is always a pin gap. The investigation document still produces, in the same five-part structure, but with the last three sections adapted. Below is the worked non-change entry — the diff ran, the table was empty, and the output is an instrumentation-fix proposal, not a causal pin.

```markdown
# Investigation — helpdesk.draft-reply.en v3.0.0 non-change finding

## Trace pair

- good: trace-20261114-good-c0d2  (2026-11-14 08:30Z, operator accepted)
- bad:  trace-20261114-bad-d8e5   (2026-11-14 18:12Z, operator rejected —
        draft rendered a plaintext order number instead of the operator-UI
        pill the strict-JSON contract was supposed to drive)

Both traces replay byte-equal under the exercise-02 reproducer against the
captured pin contents.

## Diff by pin group

| Pin group | Status | Diverging attributes |
|-----------|--------|----------------------|
| 1 revision    | identical | — |
| 2 provider    | identical | — |
| 3 input       | identical | — |
| 4 output      | identical (captured content byte-equal; operator saw different thing) | — |
| 5 correlation | identical | — |

The chapter-04 pins are identical. The diff set is empty. The behaviour
differed.

## Hypothesis ranking (non-change frame)

| Rank | Hypothesis | Likely pin gap | Fix |
|------|------------|----------------|-----|
| N1   | Operator UI post-processor changed between 09:00 and 18:00 (deploy window); the strict-JSON output was re-rendered differently downstream. Trace does not span the post-processor. | Chapter-04 pin scope stops at `gen_ai.choice`; post-processor is downstream. | Instrument the operator-UI render step with its own OTel span and attach it to the same trace; chapter-05 §"Downstream post-processing." |
| N2   | Provider silently rotated the checkpoint behind `claude-opus-4-8-20261101` mid-day; captured `gen_ai.response.model` is the same string on both. | Chapter-04 pin 2 records the alias, not the underlying weight hash. | Add `gen_ai.response.model_fingerprint` (provider-returned, when available) as a non-optional sub-pin; re-run reproducer test on both traces; chapter-05 §"Provider-side alias rotation." |

## Tests run

- Re-ran both traces through the exercise-02 reproducer; both reproduced byte-equal
  against captured output. This confirms the trace *is* reproducible under the
  current pin set — which is exactly why the empty diff is suspicious: the pin set
  is too narrow to catch the thing that moved.

## One-sentence conclusion

*"Non-change finding: pin groups 1–5 are identical, so the chapter-05 diff
cannot name a causal pin; the instrumentation gap is downstream (operator-UI
post-processor spans are not captured) and the fix is to extend the trace
scope through the post-processor before the next pair is run."*

## Follow-up

- **Instrumentation change proposal.** Add an `operator_ui.render` span
  downstream of `gen_ai.choice` capturing the rendered HTML snippet and the
  template version. Promote to chapter-04 pin checklist as a new entry under
  pin 5 (correlation / downstream). Owner: @avyas (applied-ai).
- **Fixture proposal.** Not applicable — there is no prompt-side failure to
  pin. The exercise-04 follow-up for this trace pair opens an incident ticket
  against the operator-UI deploy instead.
```

The non-change frame preserves the five-part structure. The conclusion still fits the chapter-05 template, substituting the non-change language the chapter sanctions: when the diff set is empty, name the pin gap, not the cause.

## 3. Validation steps

A reviewer runs this checklist in about 15 minutes to verify an investigation document is of the quality this exercise expects.

1. **Pair is pinned by trace ID.** The top of the document names `good:` and `bad:` with specific trace IDs (synthetic OK). Missing IDs is a blocker — the investigation must be citable from the chapter-06 retro.
2. **Reproducer confirmation present.** The document states both traces replayed under the exercise-02 reproducer. If either trace did not reproduce, the investigation should have stopped and gone back to pair selection, not continued.
3. **Diff table has five rows.** One per chapter-04 pin group. A four-row table has merged pins (usually input and output); a seven-row table has split pins by attribute and lost the grouping. Both are blockers.
4. **Diverging attributes are named by attribute, not by vibe.** "Pin 3 differs" is not a diff finding. "`pin3_input.user_turns` differs by 48 tokens; `pin3_input.system_prompt_sha256` and `pin3_input.account_context_sha256` are byte-equal" is.
5. **Hypothesis ranking has 3–5 hypotheses.** Fewer than three is under-authored (the ritual expects alternatives to be considered). More than five is exploratory analysis.
6. **Each hypothesis has a plausibility and a test cost.** Not a sentence — a labelled quantity (low/medium/high is fine) in each column. Missing either column is a revise.
7. **At least one hypothesis was tested by holding the pin constant and re-running.** The bullets describe the constant-hold test and the observed revert (or non-revert). Describing a test without an observed outcome is a blocker.
8. **One-sentence conclusion fits the chapter-05 template.** The conclusion has the form *"The [good / bad] run served [X] where the [other] served [Y]; [stated cause]"* (non-change variant acceptable). A conclusion that is a paragraph is a sign the diff did not converge.
9. **Both follow-ups present.** A named fixture proposal (fixture ID + slice + expected output + owner) and a control change proposal (chapter-06 artifact-4 option, pointing at the mod-110 design-doc change-log). Missing either follow-up is a revise.
10. **Document is 1–2 pages.** Over two pages is the chapter-05 smell for exploratory analysis; reject and ask the author to go back to pair selection.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Pair discipline | `good:` and `bad:` IDs named at top; reproducer confirmation present for both. | Vague "we looked at some traces"; no reproducer confirmation. |
| Pin-group table shape | Exactly five rows; one per chapter-04 pin group. | Four or seven rows; rows merged or split away from pin groups. |
| Divergence naming | Specific attribute paths (`pin3_input.user_turns`, `pin4_output.finish_reason`). | "Input differed"; no attribute path. |
| Hypothesis count | 3–5 hypotheses, each a single sentence. | One hypothesis (no alternatives considered); or ten (exploratory). |
| Hypothesis ranking columns | Plausibility and test-cost both labelled per hypothesis; ranking is plausibility × 1/cost. | Prose paragraph; missing either column. |
| Constant-hold test executed | At least one hypothesis has a bullet naming the pin held constant, the re-run input, and the observed revert / non-revert. | Hypothesis list with no test; test described without observed outcome. |
| Conclusion template fit | One sentence, chapter-05 template form, naming the causal pin (or the pin gap for a non-change). | Multi-sentence conclusion; "we think it was the model" without a pin. |
| Non-change handling | If the diff set is empty, the conclusion names a pin gap and the follow-up is an instrumentation change, not a fixture. | "No change but behaviour differed" with no instrumentation fix. |
| Follow-up quality | Fixture proposal names fixture ID, slice, expected output, owner; control change proposal names a chapter-06 artifact-4 option and the mod-110 change-log entry. | Fixture named without slice or owner; no artifact-4 mapping. |
| Length | 1–2 pages. | Over two pages, or under half a page (the diff was not actually run). |

Grading: nine of ten pass = investigation is landed. Seven to eight = revise-and-resubmit. Six or fewer = reject and go back to pair selection; the diff was not controlled.

## 5. Common mistakes

- **Input-mismatched pair.** Picking a good run and a bad run on *very different* user inputs and then marvelling that pin 3 lit up. Pin 3 will always light up; the signal-to-noise is too low to attribute causality. Resample until the pair is paraphrase-close or byte-equal on the system prompt and account context.
- **Skipping the reproducer confirmation.** Running the diff on a trace that would not replay. The diff names an independent variable that cannot actually be held constant and re-tested. The ritual degenerates into speculation.
- **Four-row diff table.** Merging pin 3 (input) and pin 4 (output), usually because they "both involve content." Keep them separate — pin 4 is the *dependent* variable and noting its divergence (especially finish-reason divergence like `tool_use` → `stop`) is a diagnostic signal, not a cause.
- **Seven-row diff table.** Splitting pin 2 into one row per decoding parameter. The five-pin grouping is the chapter-04 vocabulary; the ritual depends on it. Use the CLI's hypothesis stub to carry per-attribute detail; the top-level table stays at five rows.
- **One-hypothesis ranking.** "The input changed — case closed." Without at least two alternatives the ritual has no ranking to perform, and the constant-hold test becomes a vanity confirmation. Force at least three hypotheses even when one looks obvious.
- **Hypothesis described without a test.** Listing five plausible causes and never holding any of them constant. The ritual is bounded by the constant-hold test; without it the output is analysis, not attribution.
- **Testing more than one pin at a time.** Re-running the bad input with both a different model pin and a different user turn. You cannot tell which change reverted the output. Hold pins constant *one at a time*.
- **Multi-sentence conclusion.** If the conclusion needs three sentences, the diff did not converge. Go back to pair selection; the pair was uncontrolled.
- **Non-change finding without an instrumentation fix.** Writing "the diff was empty, we can't tell." Chapter 05 is explicit: every non-change is a pin gap. The conclusion names the gap and the fix.
- **Skipping the follow-up fixture / control change.** The investigation ends with a conclusion sentence and nothing routes back into the mod-106 fixtures or the mod-110 change log. The regression is diagnosed but not prevented from recurring — chapter 06's whole point is that the retro loop is closed.
- **Letting the investigation grow past two pages.** The two-page ceiling is a forcing function. If the document is longer, the ritual is being used for exploratory analysis; go back to step 1 and pick a better pair.

## 6. References

- OpenTelemetry Authors. *Semantic Conventions for Generative AI (GenAI).* <https://opentelemetry.io/docs/specs/semconv/gen-ai/>. Defines the `gen_ai.*` attributes and span events that back pins 2–4 in the diff table; the pin-group CLI reads these directly. Status as of standalone release `v0.1.0` (2026-11-21): every `gen_ai.*` attribute — including `gen_ai.response.model` and the `gen_ai.*.message` / `gen_ai.choice` events — is still marked **Development** (experimental), with none promoted to Stable (see <https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0>). Re-check before publication because spec bumps continue to rename keys.
- Google. *SRE Book — Postmortem Culture.* <https://sre.google/sre-book/postmortem-culture/>. The blameless retrospective discipline the one-sentence conclusion feeds; the investigation document is the *diagnostic* artefact, the retro is the *cultural* one. Chapter 06 is where this hands off.
- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Measure* function covers trace-shape instrumentation (pins 1–5); the *Manage* function covers the follow-up fixture and control-change loop that this investigation routes into.
- Internal: mod-103 (spec for `helpdesk.draft-reply.en`), mod-105 (revision pins and fragment composition for pin 1), mod-106 (fixture authoring for the follow-up fixture proposal), mod-107 (MUST-NOT list the refund-amount hypothesis tested against), mod-110 (design-doc change log the control-change proposal entries into), mod-111 chapters 04 (trace shape / five pins) and 05 (the seven-step diff ritual and non-change frame) and 06 (the retro the one-sentence conclusion feeds).
