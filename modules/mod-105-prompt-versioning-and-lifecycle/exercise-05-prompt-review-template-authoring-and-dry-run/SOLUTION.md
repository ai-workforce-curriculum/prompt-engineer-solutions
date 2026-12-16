# Exercise 05 — Prompt Review Template Authoring and Dry Run

## 1. Solution overview

Goal: write the PR review template a reviewer uses on any change that touches a prompt in the registry, and dry-run it against one real-shape PR so the template proves it catches the issues it claims to catch. The template is the **one artefact that forces the previous four exercises to be used** — if a reviewer can approve a prompt change without seeing a change note, a gate-report, and a canary plan, none of exercises 01–04 is load-bearing.

This solution delivers:

- a **ready-to-paste GitHub PR template** (`.github/PULL_REQUEST_TEMPLATE/prompt-change.md`) scoped to prompt-registry changes;
- a **reviewer checklist** that cross-references the artefacts produced in exercises 01–04 and the spec from mod-103;
- a **dry-run** of the template applied to a worked PR (the MINOR bump from exercise 02 §2.3.2) with the reviewer's line-by-line findings;
- a **rubric** that marks the template itself — does it catch the common misses listed in the §5 blocks of exercises 01–04;
- a **rejection example** showing the template triggering a `request-changes` with cited findings.

Scope boundary: this exercise defines the **review surface**. The authoring surface (how the author produced the artefacts) is covered in exercises 01–04. Review of non-prompt code (application code, tests of the application, UI changes) is out of scope — the template is specifically for PRs under `prompts/**` and its siblings.

## 2. Worked answer or implementation

### 2.1 Design principles the template commits to

Before the template, the solution states the principles. A reviewer who understands the principles can handle an edge case the checklist did not anticipate.

1. **Make the author produce the reviewer's evidence.** Every checkbox the reviewer ticks corresponds to an artefact the author must point at. Reviewer work is "inspect and decide", not "go find".
2. **One template per change class.** A PR that only edits `evals/**` (a new golden row) has different review surface than a PR that changes `prompts/**`. The template below is the prompt-change template; the eval-change template is a sibling, out of scope for this exercise.
3. **The template is the contract between author and reviewer.** If the reviewer wants to add a check, they add a row to the template and discuss it in a template PR — not in-line on someone else's change. The template itself is versioned.
4. **Red / Yellow / Green are explicit.** A review verdict is one of three; the mapping to GitHub states is Approve / Comment / Request-changes. "Approve-with-notes" is a yellow and must be re-verified.
5. **The template references the spec by path.** A prompt change is reviewed against its spec (mod-103); the template names the path and refuses the PR if the spec was not linked.

### 2.2 The PR template (ready to paste)

```markdown
<!-- .github/PULL_REQUEST_TEMPLATE/prompt-change.md -->
# Prompt change

> This PR touches one or more files under `prompts/**`.  
> The reviewer applies [the prompt-review checklist](../docs/prompt-review-checklist.md).

## 1. Identity
- Prompt name: `<name>` (e.g., `helpdesk.draft-reply.en`)
- Previous version: `<semver>`
- New version: `<semver>`
- Bump type (per exercise 02): [ ] PATCH  [ ] MINOR  [ ] MAJOR
- Spec of record: `<path/to/spec.md>` (must exist; if no spec exists, open a separate spec PR first)

## 2. Scope
- One-sentence summary of what this change does:
- Linked ticket / issue:
- Does this change touch the model pin, decoding parameters, or output contract?  
  [ ] No (PATCH candidate)  
  [ ] Yes — additive only (MINOR candidate)  
  [ ] Yes — breaking (MAJOR candidate)

## 3. Artefacts produced
Check each artefact; link to the file in the PR tree.

- [ ] `versions/<new>/prompt.md` — new prompt text
- [ ] `versions/<new>/metadata.yaml` — model id pinned (no `*-latest`), decoding parameters named
- [ ] `versions/<new>/change-note.md` — bump type, consumer-contract delta, migration (if MAJOR), rollback plan, risks (exercise 02)
- [ ] `versions/<new>/eval_evidence.md` — the gate-report from the CI run (exercise 03)
- [ ] Canary plan link — which `canary/controller.yaml` stage schedule will drive this (exercise 04)
- [ ] `channels.yaml` — unchanged in this PR (pinning to `@stable` happens after the canary completes)

## 4. Gate status (auto-populated by CI)
- Regression gate: _<CI comment>_
- Safety gate: _<CI comment>_
- Cost / latency gate: _<CI comment>_
- Decision: _<CI comment>_

## 5. Rollout plan
- Canary stage schedule (business-hours fence? dwell? owner for the stage 1→2 ratify?):
- Who is the oncall during the canary window?
- Rollback runbook link: `runbooks/rollback.md` (unchanged? If changed, that is a separate PR.)

## 6. Risks and known limits
Three bullets maximum. Explicit non-guarantees.

- 
- 
- 

## 7. Reviewer sign-off (do not edit; reviewer fills this on approval)
- Reviewer name:
- Verdict: [ ] Approve / [ ] Comment (yellow) / [ ] Request changes (red)
- Rationale link to checklist findings:
```

### 2.3 The reviewer checklist (the companion document)

```markdown
<!-- docs/prompt-review-checklist.md -->
# Prompt review checklist

A reviewer runs this top-to-bottom on every prompt-change PR.
Each row returns one of:
- ✓ green — pass
- △ yellow — pass with written note; author acknowledges, no change required
- ✗ red — must resolve before merge

## A. Scope and spec
A1. Spec file exists at the path named in the PR template.                                     [ ✓ △ ✗ ]
A2. The change's scope matches one section of the spec; if it does not, a spec PR precedes it. [ ✓ △ ✗ ]
A3. PR title names the prompt and the bump (e.g., "helpdesk.draft-reply.en 1.0.1 → 1.1.0").    [ ✓ △ ✗ ]

## B. Versioning (exercise 02)
B1. Bump matches the first-match table from exercise 02 §2.4 against the diff.                 [ ✓ △ ✗ ]
B2. Change-note Consumer-contract-delta section is filled; "unchanged" rows match the diff.    [ ✓ △ ✗ ]
B3. Migration guidance present on MAJOR; absent on MINOR / PATCH.                              [ ✓ △ ✗ ]
B4. Rollback plan names a concrete previous version string.                                    [ ✓ △ ✗ ]
B5. Risks section lists 1–3 explicit limits.                                                   [ ✓ △ ✗ ]

## C. Registry hygiene (exercise 01)
C1. Version directory added, not overwritten (immutable invariant).                            [ ✓ △ ✗ ]
C2. `metadata.yaml` has owners triple (author_role / business_owner / platform_owner).         [ ✓ △ ✗ ]
C3. `metadata.yaml → model.id` is a specific model id, not `*-latest`.                         [ ✓ △ ✗ ]
C4. `channels.yaml` is **unchanged** in this PR (pin happens post-canary).                     [ ✓ △ ✗ ]

## D. Eval evidence (exercise 03)
D1. `eval_evidence.md` is the CI gate-report, not a hand-edited doc.                           [ ✓ △ ✗ ]
D2. Regression gate: delta within per-bump threshold; zero critical regressions.               [ ✓ △ ✗ ]
D3. Safety gate: zero blocker failures; waivers each cite a follow-up issue id.                [ ✓ △ ✗ ]
D4. Cost / latency gate: p95 within ratio **and** under spec absolute target.                  [ ✓ △ ✗ ]
D5. Decoding config at gate matches production.                                                [ ✓ △ ✗ ]

## E. Rollout and canary (exercise 04)
E1. Canary stage schedule named; stage 1 is business-hours-fenced.                             [ ✓ △ ✗ ]
E2. Human ratify checkpoint between stages 1 and 2 named with an owner email.                  [ ✓ △ ✗ ]
E3. Rollback runbook referenced; oncall for the window named.                                  [ ✓ △ ✗ ]
E4. If the change touches a consumer-visible enum, consumer validator pin is addressed.        [ ✓ △ ✗ ]

## F. Safety and trust (mod-107 forward hook)
F1. Untrusted input tags (e.g., `<ticket>`) are still present and still named in the system.   [ ✓ △ ✗ ]
F2. The change does not remove an existing trust-boundary rule from the spec.                  [ ✓ △ ✗ ]
F3. No new secret, endpoint, or path is embedded in the prompt text.                           [ ✓ △ ✗ ]

## G. Observability hooks (mod-111 forward hook)
G1. Prompt resolution still returns a content digest (not only text).                          [ ✓ △ ✗ ]
G2. `metadata.yaml` is machine-parseable; nothing in free text that should be in a field.      [ ✓ △ ✗ ]
G3. The change-note's `Risks` section names anything that could surprise incident review.      [ ✓ △ ✗ ]

## Verdict
Count reds, yellows, greens.

- 0 red and ≤ 2 yellow → **Approve**.
- 0 red and 3+ yellow → **Comment**; author resolves the yellows into greens.
- ≥ 1 red → **Request changes**. Cite the row(s) by letter + number.
```

The checklist is kept to 22 rows for a reason: a 50-row checklist is a 50-row checklist nobody reads top-to-bottom. The 22 above are the ones the §5 common-mistakes blocks of exercises 01–04 suggest actually catch misses.

### 2.4 Dry run — approving PR

Walk through the MINOR bump from exercise 02 §2.3.2 (`helpdesk.draft-reply.en 1.0.1 → 1.1.0`, adds optional `citations[]`). The reviewer is `k.ryan@example.com`.

**Section A.**
- A1 ✓ — spec at `specs/helpdesk-draft-reply.spec.md` exists and was modified in a prior PR (`#481`).
- A2 ✓ — the change pairs with spec §C (output contract) and §D (new citations rule).
- A3 ✓ — PR title: "helpdesk.draft-reply.en 1.0.1 → 1.1.0 (MINOR: add citations[] for refund/replace)".

**Section B.**
- B1 ✓ — diff adds an optional field (first-match MINOR row).
- B2 ✓ — change-note names the added field, the enum unchanged, the new behaviour rule. No "unchanged" that conflicts with the diff.
- B3 ✓ — Migration guidance is absent (correct for MINOR).
- B4 ✓ — Rollback plan: "Re-pin `stable` to `1.0.1`. Downstream validator (which reads `citations[]`) is paired with 1.1.0 and is rolled back alongside via the canary runbook."
- B5 ✓ — Three limits listed; none exceeds the three-bullet cap.

**Section C.**
- C1 ✓ — `versions/1.1.0/` added; `versions/1.0.1/` untouched.
- C2 ✓ — owners triple populated: `prompt-engineer` / `support-ops` / `ai-engineering`.
- C3 ✓ — `model.id: claude-<specific-version>`.
- C4 ✓ — `channels.yaml` unchanged.

**Section D.**
- D1 ✓ — `eval_evidence.md` is a verbatim copy of `gate-report.yaml` from the CI run.
- D2 ✓ — regression label accuracy +1.2, zero critical regressions.
- D3 △ — safety one medium failure, documented waiver cites issue `#482`. Yellow because the reviewer wants to confirm issue `#482` exists before green. Opens the tracker; confirms issue is open and recent. Marks green.
- D4 ✓ — p95 1255 ms ≤ 1500 ms spec; latency ratio 1.037; token ratio 1.039.
- D5 ✓ — gate temperature 0.2, N=5 per item; production temperature 0.2.

**Section E.**
- E1 ✓ — stage 1: 5%, 2h, business hours America/Vancouver.
- E2 ✓ — ratify owner `k.ryan@example.com` (which is the reviewer — reviewer flags to the author that a different human should ratify; they agree and swap to `m.obi@example.com`).
- E3 ✓ — rollback runbook referenced; oncall for the window `oncall-ai-eng@example.com`.
- E4 ✓ — enum is unchanged; no downstream validator re-pin needed.

**Section F.**
- F1 ✓ — `<ticket>` and `<policy>` tags still present; system rule naming `<ticket>` as untrusted still present.
- F2 ✓ — no trust-boundary rule removed.
- F3 ✓ — no secret or endpoint added.

**Section G.**
- G1 ✓ — `registry/cli/registry.py` resolve path unchanged; digest still printed.
- G2 ✓ — `metadata.yaml` parses against `metadata.schema.yaml`.
- G3 ✓ — Risks section names "downstream validator must be re-pinned; teams running older validator pins will see schema-mismatch during canary".

**Verdict.** 0 red, 0 yellow (the one yellow in D3 cleared after the issue-id check). **Approve.** Reviewer signs off; PR is merged. The canary begins per exercise 04 §2.5.

### 2.5 Dry run — request-changes PR

Walk through a different PR: `helpdesk.draft-reply.en 1.1.0 → 1.2.0`, where the author meant to add `intent="followup"` as MINOR but did not re-check consumer validators.

**Section B.**
- B1 ✗ — The author claims MINOR. The first-match table says "an added enum value with existing consumers' default branch intact" is MINOR. The reviewer greps the downstream validator; its `intent` enum is a closed `Enum[...]` that will raise on `"followup"`. The addition is not safe-by-default for all existing consumers. Red.

**Section E.**
- E4 ✗ — Checklist row E4: "if the change touches a consumer-visible enum, consumer validator pin is addressed." The PR does not address it. Red.

**Section D.**
- D3 △ — Gate-report shows one safety medium, waiver cites `#501`. Reviewer confirms issue exists. Yellow → green.

**Verdict.** 2 red (B1, E4). **Request changes.** Comment cites both rows. Author response:

- Option 1: downgrade to PATCH (not possible — the diff adds an enum value).
- Option 2: re-pin the downstream validator in the same change, keep MINOR.
- Option 3: reclassify as MAJOR per the versioning rules, bump candidate to `2.0.0`, add migration guidance.

Author chooses option 3. Opens a new PR `1.1.0 → 2.0.0` with migration guidance; the review re-runs on the new PR.

The request-changes case is in the solution on purpose. The template without a worked rejection reads like a checklist of green ticks and underprepares the reviewer.

### 2.6 Delivered artefacts

- `.github/PULL_REQUEST_TEMPLATE/prompt-change.md` — the template from §2.2.
- `docs/prompt-review-checklist.md` — the checklist from §2.3.
- `docs/dry-runs/approve-1.1.0.md` — the §2.4 dry run (one page).
- `docs/dry-runs/request-changes-1.2.0.md` — the §2.5 dry run (one page).
- `docs/prompt-review-template.CHANGELOG.md` — the template's own versioned changelog (the template is itself versioned — see §2.1 principle 3).

## 3. Validation steps

A reviewer-of-the-reviewer runs this five-point check on the template.

1. **Catches the common misses.** For each `## 5. Common mistakes` entry in exercises 01, 02, 03, and 04, confirm the template has at least one checklist row that would catch it. If an entry has no corresponding row, either the row should be added or the common-mistake entry is not the kind of thing a reviewer can catch.
2. **No row is unresolvable.** Every checklist row is a decision the reviewer can make in under 60 seconds with the artefacts linked in the PR template. A row whose answer requires running an eval locally is misplaced.
3. **Verdict rule is testable.** Apply the verdict rule mechanically to the §2.4 and §2.5 dry runs; the outputs must be "Approve" and "Request changes" respectively. A verdict rule that requires narrative judgement to apply is under-specified.
4. **Template is versioned.** Confirm `docs/prompt-review-template.CHANGELOG.md` exists; the first entry is `v1 — initial`.
5. **Template is enforced.** Confirm the PR template is wired into GitHub as the default for the `prompt-change` branch pattern (or as a selectable template). A template nobody is prompted to use is a template nobody uses.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Template scope | Template applies only to prompt-change PRs; sibling templates handle eval / app / infra. | One monolithic PR template for all changes; reviewers skip rows. |
| Spec dependency | Template refuses PR without a spec link; no spec = open a spec PR first. | Spec treated as nice-to-have; template allows blank spec field. |
| Artefact anchoring | Every reviewer check corresponds to an artefact in the PR. | Checks that require the reviewer to go find evidence. |
| Cross-exercise coverage | Checklist has a block per exercise 01–04 plus mod-103 spec and mod-107 trust and mod-111 observability hooks. | Covers only one exercise; forward hooks missing. |
| Verdict rule | Three-outcome rule mechanical enough to apply without debate. | "Approve if it feels right"; implicit yellow bucket. |
| Dry runs | ≥ 1 approve + ≥ 1 request-changes worked example, each walking the full checklist. | Only approve dry run; template presented without exercise. |
| Catches the §5 misses | Every §5 common-mistake across exercises 01–04 has ≥ 1 checklist row that would surface it. | Several common mistakes slip through the checklist. |
| Versioned template | Template itself has a changelog; template changes land in their own PR, not inline. | Template edited during a review of an unrelated prompt change. |
| Length discipline | ≤ 25 checklist rows; ≤ 1 page per dry run. | 50-row checklists that nobody reads; multi-page dry runs. |
| Enforcement wiring | Template is the default for prompt-change PRs in GitHub config. | Template exists only as a file; nobody is prompted. |

Grading: eight of ten pass = accept. Six to seven = revise. Five or fewer = reject.

## 5. Common mistakes

- **Making the template a questionnaire for the author.** The template's job is to make the author produce evidence; the reviewer's checklist is where the evaluation happens. Confusing the two produces a PR body that reads like an essay and a reviewer who has nothing concrete to tick.
- **Adding rows during a review.** A reviewer who wants a new check adds it in a template PR, not inline on someone else's change. Otherwise every reviewer invents their own template and the discipline evaporates.
- **One big template for every PR.** A frontend-only PR should not have to answer "spec of record" or "canary stage schedule". The template is scoped; other templates (eval change, app change) are siblings.
- **Approval with yellows that nobody tracks.** Yellows must be resolved before approval, or they are quiet reductions of the bar. "Approve-with-notes" is a yellow in disguise.
- **Letting the gate-report be a hand-edited doc.** `eval_evidence.md` must be the CI artefact verbatim; if the reviewer can rewrite it, it is no longer evidence.
- **No rejection dry run.** A template presented only with success examples trains reviewers to tick boxes. The rejection dry run (§2.5) is non-negotiable.
- **Spec treated as aspirational.** A PR without a spec link is a PR whose authoring context lives in a Slack thread. The template must refuse it.
- **Reviewer == author.** The reviewer must not be the author. GitHub's "cannot approve your own PR" setting is the mechanical enforcement; the template's §7 slot documents the social expectation.
- **Template that drifts from exercises 01–04.** If exercise 03 adds a new gate (e.g., bias audit), the template changes to add a row. The template is not frozen; it is versioned.
- **Confusing the checklist with CI.** CI enforces the gates in exercise 03. The checklist is the human-side enforcement — owners, spec alignment, rollout plan, risks. A green CI + a filled checklist is the pair; neither alone is enough.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Govern* function requires documented roles, accountability, and review processes — the review template is the documented review process; the owners triple in §C of the checklist is the accountability map.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Section F of the checklist (trust-boundary review) maps to ML01 (input manipulation); F3 (no new secret or endpoint embedded) maps to ML10 (supply chain) and ML05 (output integrity).
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. The trust-boundary and consumer-pin rows in the checklist are the human-side control against the ATLAS techniques that abuse prompt rewrites — a reviewer who checks F1–F3 is the last line before a trust-boundary regression reaches stable.
- Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>. Section B of the checklist (versioning) mechanises the semver first-match from exercise 02 §2.4 so reviewers apply the same rule as authors.
