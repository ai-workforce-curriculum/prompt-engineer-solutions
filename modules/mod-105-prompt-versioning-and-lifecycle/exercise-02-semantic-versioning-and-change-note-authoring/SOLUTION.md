# Exercise 02 — Semantic Versioning and Change Note Authoring

## 1. Solution overview

Goal: apply Semantic Versioning 2.0.0 to prompts the way library authors apply it to code, and write the change note that makes the bump decision reviewable. The registry from exercise 01 stores whatever string the author types in; this exercise defines what each digit means and what paperwork must land beside it.

This solution delivers:

- a **translation table** from semver semantics into prompt-specific rules, grounded in semver.org and the behaviour / output-contract vocabulary from the prompt spec (mod-103);
- a **change note template** with the fields reviewers must see to approve a bump;
- **three worked bumps** of the carried `helpdesk.draft-reply.en` prompt — one patch, one minor, one major — each with the diff, the classification argument, and the change note;
- a **rubric** that marks the change note against the diff.

Scope boundary: this exercise defines **what a bump means and how it is documented**. The gate that *decides* whether a bump may ship (eval results, regression budget) is exercise 03; the mechanics of rolling it out is exercise 04; the PR template that forces the authoring discipline is exercise 05.

## 2. Worked answer or implementation

### 2.1 Semver, translated to prompts

Semver 2.0.0 (semver.org) defines three bump types by whether they break the public API. A prompt's "public API" is its **consumer contract** — everything downstream relies on:

1. The **output contract** (section C of the spec from mod-103 ex-01): shape, enum values, required fields, nullability.
2. The **behaviour rules** the application assumes (e.g., "never states prices", "always escalates non-English").
3. The **decoding parameters** and **model generation** pinned in the registry.

Anything else — tag names inside the prompt, wording, example ordering, defensive clauses — is implementation detail. A bump classification is a claim about which bucket the change falls into.

| Bump | Trigger (what changed in the consumer contract) | Reference examples |
|---|---|---|
| **MAJOR** (`x.0.0`) | A consumer that worked under the previous version can now break. Output schema changed (field renamed, type changed, enum value removed, nullability flipped). Behaviour rule that an existing consumer relied on was removed or reversed. Model-generation change the consumer's eval set has not been re-run against. | Rename `needs_human` → `requires_human`; remove `intent="defer"` from the enum; stop citing policies in `citations[]`; switch from Claude 3 to Claude 4 family. |
| **MINOR** (`1.x.0`) | Capability is added without breaking existing consumers. New optional field added. New enum value added **at the end** (and consumers of the field already have a default branch). Behaviour rule tightened in a way consumers would call an improvement. Model within the same generation if ablations show no regression. | Add optional `confidence` field; add `intent="followup"` as a new enum value while keeping the default branch intact; add rule "never state currency amounts". |
| **PATCH** (`1.1.x`) | Wording polished, typo fixed, defensive clause clarified, equivalent rephrasing. No consumer-observable shape or behaviour change. No model swap. Eval results flat within noise envelope. | Shorten a few-shot example; reword a clause from "must not" to "do not"; fix a broken XML closing tag inside the prompt. |

Three rules that follow from the translation and must be stated verbatim in the solution:

1. **Any model-generation change is at least MAJOR.** The same prompt on a different Claude or GPT generation is a different prompt — Anthropic and OpenAI both document per-generation behaviour differences. A "quiet" model swap is the single most common versioning bug.
2. **If the eval set changed, that is a separate change note, not part of a prompt bump.** The eval set is the yardstick; redefining the yardstick does not change what the ruler measures. The registry (exercise 01) tracks eval evidence by reference, not by inlining.
3. **Pre-1.0.0 prompts opt out of the rules.** Semver reserves `0.y.z` for initial development. Prompts marked as pre-1.0 can change anything at any bump — but once a consumer ships against them, the first release **must** be `1.0.0`.

### 2.2 The change note template

Every version directory in the registry (exercise 01) carries a `change-note.md`. Its shape is fixed:

```markdown
---
version: 1.1.0
bump: minor                              # major | minor | patch
previous: 1.0.0
author: j.ferguson@example.com
date: 2026-11-02
---

## Summary
<One sentence a reviewer reads before anything else.>

## Diff surface
<List, in bullets, every file touched. If prompt.md is the only file touched, say so.>

## Consumer contract delta
- Output schema: <unchanged | describe the delta>
- Enum values: <unchanged | describe additions/removals>
- Behaviour rules: <unchanged | describe additions/removals/tightenings>
- Model / parameters: <unchanged | describe the pin change>

## Bump justification
<Two to five sentences. State the bump, then explain why the Consumer contract delta section above forces that classification. If you claim MINOR for a change that touches the schema, this section must explain why the change is additive and non-breaking.>

## Migration guidance (MAJOR only)
<A short runbook a consumer follows to upgrade. Absent for minor/patch.>

## Rollback plan
<Which version a rollback re-pins, and what channel it re-pins. Should be `exercise-04-canary-and-rollback-for-one-prompt-change` shaped.>

## Eval evidence
<Pointer to eval_evidence.md for this version. Must exist; the gate in exercise 03 fills it in.>

## Risks and known limits
<Three bullets maximum. Explicit non-guarantees; what this bump does NOT fix.>
```

Fields that look optional but are not:

- **Rollback plan.** The author of a change is the person who knows the safest re-pin target. Deferring that call to the oncall during an incident is a failure mode.
- **Eval evidence.** A bump without an eval evidence pointer is a bump that cannot be gated. The gate in exercise 03 treats a missing reference as a hard fail.
- **Risks and known limits.** Three bullets, no more. The job is to list what the bump does *not* do, so a reviewer doesn't infer unstated guarantees.

### 2.3 Three worked bumps

All three operate on the `helpdesk.draft-reply.en` prompt introduced in mod-103 and registered in exercise 01.

#### 2.3.1 PATCH: `1.0.0 → 1.0.1`

**Diff.** The prompt text originally contained:

```
You must not state prices or currency amounts in the draft.
```

The author noticed the rule read awkwardly next to the surrounding list and softened the phrasing:

```
Do not state prices or currency amounts in the draft.
```

No other file changed. Decoding parameters and model id are identical. Eval results on the 60-item regression set are flat within the stated 2-point envelope.

**Change note (abbreviated — the full template, filled).**

```markdown
---
version: 1.0.1
bump: patch
previous: 1.0.0
author: j.ferguson@example.com
date: 2026-10-18
---

## Summary
Rephrase the "no prices" rule from "must not" to "do not" for tone parity with surrounding list items.

## Diff surface
- `versions/1.0.1/prompt.md` — one line changed; see diff below.
- `versions/1.0.1/metadata.yaml` — version, change.summary, change.note_ref.

## Consumer contract delta
- Output schema: unchanged.
- Enum values: unchanged.
- Behaviour rules: unchanged — the rule and its scope are identical; only the modal verb changed.
- Model / parameters: unchanged.

## Bump justification
PATCH. The change is a rewording that does not alter the output contract, any behaviour rule, or the model pin. Eval on the 60-item regression set shows 59/60 identical label + draft outputs vs. 1.0.0 (one draft differs by a comma); within the stated noise envelope.

## Rollback plan
Re-pin `stable` to `1.0.0`. No consumer-side migration required.

## Eval evidence
`versions/1.0.1/eval_evidence.md` — run id `eval-2026-10-18-helpdesk-1.0.1-vs-1.0.0`.

## Risks and known limits
- Does not address the non-English handling gap tracked in Q2 of the spec.
- Does not change model pin; a provider-side upgrade is still a future MAJOR.
- Does not update the few-shot examples (deferred to a future PATCH).
```

#### 2.3.2 MINOR: `1.0.1 → 1.1.0`

**Diff.** The spec added a requirement (via the review loop with Support Ops): refund and replace intents must carry a `citations` array pointing at the policy excerpt that justified the intent. The output schema in the prompt grows a new required field, but *only for a subset of intents*; for the other intents the array is empty and the downstream validator ignores it. All existing consumers of `intent`, `draft`, `needs_human`, `needs_human_reason` continue to work unchanged.

```diff
 Return a JSON object of the shape:
 {
   "intent": "refund|replace|apologise|escalate|defer|unknown",
   "draft": "<string>",
+  "citations": [
+    {"source": "policy.refund|policy.shipping", "span": "<substring of the cited policy>"}
+  ],
   "needs_human": true|false,
   "needs_human_reason": "<string or null>"
 }
```

**Bump argument.** `citations` is additive. Existing consumers that do not read `citations` do not break; the field is present as `[]` for intents where it was never required. For `refund` and `replace` the field carries content the downstream validator now treats as required — but that validator ships paired with 1.1.0 and is itself a downstream MINOR that opts in to the new field. **Semver's rule here is subtle:** adding a field is MINOR; *requiring* a field at the application layer is a separate decision carried by the application. The prompt's own contract moves from "schema has five keys" to "schema has six keys, one optional"; that is a MINOR bump.

**Why not MAJOR.** The reflex answer is "the schema changed, so it's major". The learner must argue against this: if the field is added as optional / defaulted, and if no existing consumer will fail on its presence, the bump is MINOR. Semver's definition is about the public API; additive changes are MINOR by design.

**Change note excerpt.**

```markdown
## Consumer contract delta
- Output schema: adds optional field `citations` (array of {source, span}). Empty array for intents that do not require citation. Existing consumers that do not read this field are unaffected.
- Enum values: unchanged.
- Behaviour rules: added rule "for intent=refund or intent=replace, citations[] must contain ≥1 entry whose source and span exist verbatim in the attached policy".
- Model / parameters: unchanged.

## Bump justification
MINOR. The schema change is strictly additive — the field is present but empty for existing intents, so any consumer compiled against 1.0.x continues to parse the response. The paired validator and the citation-requirement are new capability. MAJOR would be required if an existing field changed shape or if any existing consumer were forced to read the new field; neither is the case.

## Rollback plan
Re-pin `stable` to `1.0.1`. Downstream validator that reads `citations[]` is paired with 1.1.0 and is rolled back alongside via the canary runbook (exercise 04).
```

#### 2.3.3 MAJOR: `1.1.0 → 2.0.0`

**Diff.** Two changes, both consumer-breaking:

1. The `intent` enum removes `"defer"` and adds `"spam"` and `"followup"` as replacements. The behaviour the old `defer` covered splits into two routes.
2. The model pin moves from `claude-<generation-A>` to `claude-<generation-B>` — a different model generation. Ablations on the 200-item eval set show +4 points on label accuracy and -1 point on refusal rate; those deltas are too large to call equivalent.

**Bump argument.** Either change alone forces MAJOR. The enum removal breaks every switch statement that handles `defer`; the generation change invalidates the consumer's previously-run eval set. The two changes ship together because splitting them produces a 2.0.0 the consumer could not integrate anyway.

**Change note excerpt.**

```markdown
## Consumer contract delta
- Output schema: unchanged (shape identical to 1.1.0).
- Enum values: **BREAKING** — `defer` removed; `spam` and `followup` added. Consumers that match on `defer` must update.
- Behaviour rules: new rule "treat any inbound classified as marketing/press as `spam`"; new rule "treat any inbound requiring a non-immediate reply as `followup`".
- Model / parameters: **BREAKING** — model generation changed from A to B. Consumer eval set must be re-run.

## Bump justification
MAJOR. Either the enum change or the model-generation change alone would force MAJOR; they are shipped together so downstream re-integration happens once.

## Migration guidance
Consumers matching on `intent`:
1. Replace `case "defer":` branches with two branches — `case "spam":` (route to abuse queue) and `case "followup":` (route to the `#inbox-followup` lane).
2. Re-run your own eval set against 2.0.0 outputs; the registry's eval_evidence is a prompt-level measurement, not a consumer-level one.
3. Pin the paired validator version 2.x in the same change.

## Rollback plan
Re-pin `stable` to `1.1.0`. Consumer-side spam / followup queues are additive and can remain live; they will simply receive no routed traffic until the next 2.x retry.
```

### 2.4 Classification decision table

For a reviewer who wants a two-second check, the solution ships this table (ordered first-match):

| If the diff changes... | Then the bump is at least... |
|---|---|
| The pinned model generation (A→B family) | MAJOR |
| A removed, renamed, or type-changed output field | MAJOR |
| A removed enum value | MAJOR |
| A reversed behaviour rule an existing consumer relied on | MAJOR |
| An added optional output field | MINOR |
| An added enum value with existing consumers' default branch intact | MINOR |
| A tightened behaviour rule (no capability regression) | MINOR |
| Wording, whitespace, example reordering, defensive clauses | PATCH |
| Nothing consumer-observable (comment-only change inside the prompt) | PATCH (or no bump, with a note) |

The ordering matters: a diff that touches both an added-field (MINOR) and a model-generation change (MAJOR) is MAJOR because the first-match table reads MAJOR first.

### 2.5 Delivered artefacts

- `templates/change-note.template.md` — the empty template from §2.2.
- `versions/1.0.1/change-note.md` — the PATCH example.
- `versions/1.1.0/change-note.md` — the MINOR example.
- `versions/2.0.0/change-note.md` — the MAJOR example.
- `docs/bump-classification.md` — §2.1 + §2.4 table in one place, cross-linked to semver.org.

## 3. Validation steps

A reviewer runs this five-point check per change note.

1. **Bump matches the first-match table.** Walk down the §2.4 table against the diff; the first row that matches names the floor. A note that claims a lower bump than the floor is a revise.
2. **Model pin check.** Grep both the previous and current `metadata.yaml` for `model.id`. If the strings differ in generation, the bump must be MAJOR regardless of what the change note argues.
3. **Enum-diff check.** Diff the enum values between the two versions. Any removal or rename = MAJOR. Any addition that does not have a safe default on the consumer side = MAJOR; otherwise MINOR.
4. **Migration guidance presence.** MAJOR change notes without a `Migration guidance` section are a hard fail. MINOR / PATCH change notes **with** a migration guidance section are a soft fail (misleads the consumer about what they need to do).
5. **Rollback plan sanity.** The `Rollback plan` must name a concrete prior version string; "roll back if needed" is not a plan.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Bump accuracy | Matches the first-match table in §2.4 against the actual diff. | Bump too low (claims MINOR for a model swap) or too high (claims MAJOR for a comment change). |
| Consumer-contract delta | The four-line delta (schema, enum, rules, model) is populated, no "unchanged" where the diff shows a change. | Rubber-stamped "unchanged" lines; glossing over the actual delta. |
| Justification quote-closing | The bump justification explicitly cites the delta that forces the classification. | Justification is a tautology ("this is MINOR because we think so"). |
| Migration guidance | Present on every MAJOR; absent on MINOR/PATCH. Lists the consumer action step-by-step. | Vague migration; "contact author" as the migration plan; missing step. |
| Rollback plan | Names a specific prior version and the channel to re-pin. | "Revert if issues"; no version named. |
| Eval evidence pointer | References an eval_evidence.md under the version directory. | No evidence; generic URL to a shared doc that can be edited after the fact. |
| Limits section | ≥ 1 and ≤ 3 explicit limits. | None (change sold as a magic bullet), or a long essay (indicates the author did not decide what mattered). |
| Semver 0.y.z rule | Pre-1.0 prompts flagged as such; first consumer-shipped release is 1.0.0. | A consumer-shipped prompt at 0.3.2 with no 1.0.0 release note. |

Grading: seven of eight pass = accept. Five to six = revise. Four or fewer = reject.

## 5. Common mistakes

- **Treating MAJOR as "scary" and avoiding it.** A model-generation swap is MAJOR by the rules. Papering it over as a MINOR because a MAJOR bump "feels disruptive" is the exact failure mode semver exists to prevent.
- **Treating any schema touch as MAJOR.** The reflex is understandable but wrong. Adding an optional field is MINOR; removing or changing one is MAJOR. The distinction keeps the floor honest.
- **Not pairing enum additions with a consumer default-branch audit.** Adding `intent="followup"` as MINOR is valid *only if* the consumer's switch statement has a default branch. If the consumer's switch is exhaustive against a closed set, the addition breaks it — which makes the bump MAJOR regardless of the schema argument.
- **Burying the model pin in `metadata.yaml` and forgetting the change note.** The change note is what a reviewer reads; a model swap disclosed only in `metadata.yaml` is a disclosure the review loop will miss.
- **Writing a change note after the fact.** A note written to justify a bump already shipped reads as rationalisation. The note is a design document; it is written alongside the diff and reviewed with it.
- **Rollback plan as "revert the commit".** "Revert the commit" is a mechanic, not a plan. The plan names the version string the stable channel will carry after the rollback and any consumer-side action.
- **Confusing "no visible delta in the eval run" with "no consumer-contract change".** Eval runs can miss consumer-breaking changes that the eval set does not exercise. The gate (exercise 03) is a measurement; the bump classification is a contract claim. They are related but not identical.
- **Allowing 0.y.z to run for months.** Semver reserves 0.y.z for the initial-development phase. A prompt that shipped to users at 0.3.2 and never crossed to 1.0.0 has lost the opt-in signal — any consumer now assumes stable semantics the author never agreed to.

## 6. References

- Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>. Canonical source for the three bump types, the 0.y.z carve-out, and the "any consumer-breaking change is MAJOR" rule the solution applies to prompts.
- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Govern* (documented decisions) and *Manage* (track changes) functions back the change-note discipline — a change without a reviewable note is not a managed change.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Quiet model swaps are a supply-chain risk (ML10) and a drift risk (ML06); the "model-generation change is MAJOR" rule is a control against both.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS tactics include model-substitution adversary paths; a disciplined bump + change-note workflow is one of the defender signals.
