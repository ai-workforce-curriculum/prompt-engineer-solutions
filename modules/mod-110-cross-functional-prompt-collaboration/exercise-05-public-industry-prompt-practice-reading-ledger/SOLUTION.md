# Exercise 05 — Public Industry Prompt-Practice Reading Ledger

## 1. Solution overview

Goal: produce the **Prompt-Practice Reading Ledger** — a short, structured, continuously updated artefact that tracks what a prompt engineer is reading from public industry sources (standards, project documentation, provider docs, and clearly labelled practitioner reports) and **what practice change each reading drove** in the team's prompts, specs, or review process. A reading list on its own is a hobby. A ledger that connects each reading to a landed change is a professional competency that compounds — the team reviews the ledger quarterly and can point at the specific prompt, spec, or fixture that each entry influenced.

This solution delivers:

- a **ledger entry schema** (what every row of the ledger must contain);
- a **review cadence** that makes the ledger a living artefact, not a bookmark dump;
- a **worked ledger** with seven entries sourced only from the authorised official standards and documentation (OWASP LLM Top 10, MITRE ATLAS, NIST AI RMF, and clearly labelled provider documentation), each tied to a landed practice change;
- a **source-triage rubric** distinguishing official standards, official project docs, provider docs, and practitioner reports (the latter must be clearly labelled and may not be the basis of a `MUST` claim);
- a **grading rubric** reviewers apply to the ledger.

Scope boundary: this exercise is about building the *reading-to-practice* feedback loop. It is not a comprehensive industry survey, and it is not a replacement for exercise 01's PDD template, exercise 02's PM collaboration script, exercise 03's integration handoff, or exercise 04's red-team pipeline — those *are* some of the places a ledger entry lands as a practice change.

## 2. Worked answer or implementation

### 2.1 Why this is a ledger, not a reading list

A reading list captures what you *saw*. A ledger captures what you *did about it*. The difference matters because prompt engineering is a young discipline moving fast — standards revise, provider APIs gain features, and adversarial patterns propagate. A team that reads widely and changes nothing is indistinguishable from one that doesn't read at all. The ledger makes the "so what" explicit.

A ledger entry is complete only if the **practice change** column points at a specific landed artefact (a PDD section, a fixture, a review-checklist item, a runbook step, a schema version). "Interesting read" is not a practice change.

### 2.2 Ledger entry schema

Every row has these fields. A row missing any field is a draft, not a ledger entry.

| Field | Contents | Not allowed |
|---|---|---|
| `date_read` | YYYY-MM-DD the entry was absorbed (not bookmarked). | Range dates. |
| `source_type` | One of: `OFFICIAL_STANDARD`, `OFFICIAL_PROJECT`, `PROVIDER_DOC`, `PRACTITIONER`. | Any other value; blurred types. |
| `source_title` | Title verbatim from the source. | Paraphrased titles. |
| `source_url` | Stable canonical URL (versioned if the source is versioned). | Shortened URLs. |
| `source_version_or_date` | Version string or publication date of the source at read time. | "Latest." |
| `read_by` | Handle of the reader. | Team-level "we read." |
| `summary` | Three-to-five sentences in the reader's own words. | Copy-paste. |
| `practice_change` | What landed in the repo as a result, with a link. | "Will consider." |
| `strength` | One of: `MUST`, `SHOULD`, `CONSIDERED`. See §2.5. | Unlabelled claims. |
| `next_review` | Date to re-check whether the practice change is still correct for the source's current version. | "Never." |

### 2.3 Source triage rubric

A prompt engineer cites different sources with different weights. Use this triage as the gate on `strength`.

| `source_type` | What it is | Max `strength` allowed | Examples cited in this ledger |
|---|---|---|---|
| `OFFICIAL_STANDARD` | A standard-body publication with a published revision process. | `MUST` | NIST AI RMF 1.0 and its companion documents (crosswalks, use-case profiles) published by NIST ITL. |
| `OFFICIAL_PROJECT` | An OWASP/MITRE/ISO-tracked project with an open contribution and release process. | `MUST` | OWASP Top 10 for LLM Applications; MITRE ATLAS. |
| `PROVIDER_DOC` | First-party documentation from a model or tooling provider. | `SHOULD` | OpenAI Structured Outputs guide; Anthropic Tool Use docs. |
| `PRACTITIONER` | Vendor blog, conference talk, or practitioner essay; useful as a lead, not a basis for a `MUST`. | `CONSIDERED` | Case studies or implementation notes clearly labelled as such. |

`strength` discipline:

- A `MUST` claim must trace to an `OFFICIAL_STANDARD` or `OFFICIAL_PROJECT` row or to an internal incident. "An industry blog said we should" is `CONSIDERED` at best.
- A `SHOULD` claim typically rests on `PROVIDER_DOC` or on an aggregate of practitioner sources that converge.
- `CONSIDERED` is the honest label for things worth trying but not justifying a hard rule.

This triage protects the team from treating every practitioner blog as a source of authority and from ignoring real standards because "nobody reads those." It also makes the ledger legible to legal and compliance partners.

### 2.4 Review cadence

- **Weekly add-only review** (15 min, prompt engineer alone): skim queued reads, promote one or two to a full entry.
- **Monthly team review** (30 min): the whole prompt-engineering sub-team walks the entries added that month; anyone can push back on a `practice_change` link or a `strength` label.
- **Quarterly re-verification** (45 min): entries whose `next_review` date is in the window are re-opened; the source is re-pulled to check whether its version has changed. Entries whose practice change has since been reverted are marked `superseded` with the new entry.

The cadence is what distinguishes a ledger from a bookmark dump: the quarterly re-verification is where stale sources get caught before they mislead a new team member.

### 2.5 Worked ledger (seven entries)

Each row is a complete entry at the §2.2 schema's bar. Rows are grouped by `source_type` so a reviewer can assess triage at a glance.

```markdown
# Prompt-Practice Reading Ledger — maintained by @jlin
# Last team review: 2026-12-02 · Next quarterly re-verification: 2027-03-02

## OFFICIAL_STANDARD

### 1. NIST AI Risk Management Framework (AI RMF 1.0)
- date_read: 2026-09-18
- source_type: OFFICIAL_STANDARD
- source_title: AI Risk Management Framework (AI RMF 1.0)
- source_url: https://www.nist.gov/itl/ai-risk-management-framework
- source_version_or_date: AI RMF 1.0 (released 2023-01-26 by NIST ITL)
- read_by: @jlin
- summary: |
    NIST organises AI risk management into four functions — Govern, Map,
    Measure, Manage — and emphasises that risk ownership must have
    named individuals, not categories. The framework is socio-technical
    and intentionally process-focused: it does not prescribe specific
    model controls but requires that any deployed AI system have a
    traceable risk posture that can be audited.
- practice_change: |
    Added §7 "Risk and safety" to the PDD template (this module's
    ex-01) so every prompt carries a Govern/Map/Measure/Manage line
    pointing at who, what context, what metrics, and what mitigations.
    Also drove the "share rows must name the counterpart owner" rule
    in mod-107 ex-01.
- strength: MUST
- next_review: 2027-03-02 (re-check for AI RMF generative-AI profile
    updates NIST has been publishing as companion documents).

### 2. NIST Generative AI Profile (AI RMF companion)
- date_read: 2026-10-07
- source_type: OFFICIAL_STANDARD
- source_title: Artificial Intelligence Risk Management Framework —
    Generative Artificial Intelligence Profile (AI 600-1)
- source_url: https://www.nist.gov/itl/ai-risk-management-framework
    (profile linked from the AI RMF page under "AI RMF Resources")
- source_version_or_date: NIST AI 600-1 (released 2024-07-26)
- read_by: @jlin
- summary: |
    NIST's generative-AI profile extends the AI RMF 1.0 functions with
    risks that are particular to generative systems — prompt injection,
    hallucination, data-leakage via training data regurgitation, and
    content provenance. Each risk is tied to the AI RMF function it
    affects most, and each lists example actions the Govern/Map/
    Measure/Manage functions can take.
- practice_change: |
    Rewrote the "which metrics do we log" section of the IHP
    observability file (ex-03 §2.4's telemetry list) to include an
    injection-pre-screen class field and a hallucination-flag field,
    both tagged against the profile's named risks.
- strength: MUST
- next_review: 2027-03-02 (companion documents revise on a faster
    cadence than AI RMF 1.0 itself).

## OFFICIAL_PROJECT

### 3. OWASP Top 10 for LLM Applications
- date_read: 2026-11-04
- source_type: OFFICIAL_PROJECT
- source_title: OWASP Top 10 for Large Language Model Applications
- source_url: https://genai.owasp.org/llm-top-10/
- source_version_or_date: v2.0 (2025 release, published 2024-11-18),
    re-verified against the OWASP GenAI Security Project page.
- read_by: @mramos (risk) + @jlin (prompt)
- summary: |
    OWASP's project maintains a ranked list of the ten highest-impact
    risks for LLM-based applications. The 2025 release reorders
    several entries from the 2023 release (e.g., Sensitive Information
    Disclosure moves to LLM02:2025); the project's governance process
    makes the list a living artefact rather than a snapshot.
- practice_change: |
    Drove the entire own/share/out-of-scope mapping table in mod-107
    ex-01, then forward-linked from the PDD template §7 (ex-01) and
    from every finding intake form (ex-04) so every prompt and every
    finding carries an explicit OWASP triage.
- strength: MUST
- next_review: 2027-01-15 (OWASP revises annually; re-pull the list
    and update identifier numbering across the repo on next revision).

### 4. MITRE ATLAS — Adversarial Threat Landscape for AI Systems
- date_read: 2026-10-24
- source_type: OFFICIAL_PROJECT
- source_title: MITRE ATLAS (Adversarial Threat Landscape for
    Artificial-Intelligence Systems)
- source_url: https://atlas.mitre.org/
- source_version_or_date: Matrix snapshot of 2026-10-24
    (ATLAS versions are released periodically; capture the snapshot
    date in the entry since the matrix updates in place).
- read_by: @mramos
- summary: |
    ATLAS is MITRE's technique-level catalogue of adversarial
    behaviours against ML and AI systems, structured in the ATT&CK
    style (tactics → techniques → procedures). For prompt-engineering
    specifically, the Initial Access and ML Attack Staging tactics
    cover prompt-injection variants at a finer granularity than
    OWASP's category-level LLM01 entry.
- practice_change: |
    Added `mitre_atlas_techniques` field to the ex-04 finding intake
    form and fixture metadata, so adversarial fixtures reference a
    specific technique id (e.g., AML.T0051.000). This made CI reports
    cross-linkable with the organisation's broader security tooling.
- strength: MUST
- next_review: 2027-01-15 (MITRE revises the matrix; re-check
    technique ids used in open fixtures for any renames).

## PROVIDER_DOC

### 5. OpenAI Structured Outputs guide
- date_read: 2026-09-30
- source_type: PROVIDER_DOC
- source_title: Structured Outputs
- source_url: https://platform.openai.com/docs/guides/structured-outputs
- source_version_or_date: version snapshot 2026-09-30 (the guide is
    updated in place; capture the read date and the cited model
    families).
- read_by: @avyas (applied-ai)
- summary: |
    OpenAI's documentation describes a JSON-Schema-first mechanism
    for enforcing output shape at decode time via the `strict: true`
    flag on the response-format or tool-parameters schema. The guide
    enumerates the subset of JSON Schema features supported in strict
    mode and the model families on which strict mode is available.
- practice_change: |
    Became one of the three mechanisms compared in mod-108 ex-01's
    decision memo, and is the fallback-provider path in the IHP's
    §2.4 call-site contract for prompts whose primary pin is an
    Anthropic model.
- strength: SHOULD
- next_review: 2027-03-02 (provider docs change without a stable
    version; re-read quarterly before relying on specific flags).

### 6. Anthropic Tool Use documentation
- date_read: 2026-09-30
- source_type: PROVIDER_DOC
- source_title: Tool use with Claude
- source_url: https://docs.anthropic.com/en/docs/build-with-claude/tool-use
- source_version_or_date: version snapshot 2026-09-30.
- read_by: @avyas (applied-ai)
- summary: |
    Anthropic's tool-use documentation describes defining tools with
    an input_schema (JSON Schema), parallel tool-call behaviour, and
    the response format the model emits when invoking a tool. The
    guide also covers forcing tool use and the semantics of the
    stop_reason field when a tool call is produced.
- practice_change: |
    Became the structured-output mechanism for
    helpdesk.draft-reply.en v3.0.0 (an `emit_draft` tool with the
    output-shape input_schema) and is referenced from the IHP
    call-site contract (ex-03 §2.4).
- strength: SHOULD
- next_review: 2027-03-02 (same cadence as the OpenAI entry).

## PRACTITIONER

### 7. (Placeholder slot — intentionally left as an example of the
    boundary this ledger enforces)
- date_read: 2026-11-30
- source_type: PRACTITIONER
- source_title: <!-- needs-research: a specific practitioner article,
    conference talk, or vendor blog post that the reader can cite by
    exact title and author before promoting from draft -->
- source_url: <!-- needs-research: stable canonical URL -->
- source_version_or_date: <!-- needs-research: publication date -->
- read_by: @jlin
- summary: |
    (Fill only after reading a specific practitioner piece. The
    ledger deliberately does not pre-populate practitioner entries
    because practitioner-source quality varies and must be assessed
    on a per-piece basis.)
- practice_change: (none accepted yet — practitioner entries must
    not drive a MUST claim; they may add a CONSIDERED row only.)
- strength: CONSIDERED
- next_review: n/a until a specific source is cited.
```

Non-obvious points this worked ledger demonstrates:

- **Two NIST rows, not one.** The AI RMF 1.0 framework and the Generative AI Profile companion document are distinct publications with distinct revision cadences; a single row conflates them and makes re-verification harder.
- **Dated snapshots for OWASP and ATLAS.** Both are living catalogues. The ledger captures the snapshot date so a future reader knows which version of the catalogue informed the practice change.
- **PROVIDER_DOC never gets `MUST`.** The §2.3 triage caps provider docs at `SHOULD`. Even a provider's first-party documentation can change without notice; a `MUST` claim in the team's standards should rest on something more stable.
- **Practitioner slot kept intentionally thin.** The ledger could easily include five practitioner blog entries. This deliberately does not: the exercise is about the *reading-to-practice* feedback loop, and the correct posture for practitioner sources is "add when a specific piece earns it, not pre-populate."

### 2.6 How the ledger integrates with the rest of the module

| Exercise | How the ledger feeds in |
|---|---|
| ex-01 PDD template | §7 of the PDD references the OWASP, MITRE ATLAS, and NIST ledger entries by row number. |
| ex-02 PM collaboration | The PM is a reader of the ledger (not a contributor); the monthly review is where the PM sees which industry readings have changed the team's posture. |
| ex-03 integration handoff | Provider docs (ledger rows 5 and 6) are cited by the call-site contract; the ledger is how those citations stay current. |
| ex-04 red-team → fixture | Every finding carries an OWASP id and an ATLAS technique from ledger rows 3 and 4; when those catalogues revise, the fixture metadata is updated as part of the quarterly re-verification. |

### 2.7 Delivered artefacts

- `reading/ledger-schema.md` — the §2.2 schema.
- `reading/source-triage.md` — the §2.3 rubric.
- `reading/review-cadence.md` — the §2.4 weekly / monthly / quarterly cadence.
- `reading/ledger.md` — the §2.5 worked ledger.
- `reading/ledger-integration-map.md` — the §2.6 cross-module map.

## 3. Validation steps

A reviewer runs this six-point check in under 15 minutes.

1. **Every entry has all ten schema fields.** Missing any field downgrades the row to draft; a ledger with drafts is still shippable, but drafts do not count toward §4's row-count pass.
2. **Source triage respected.** No `MUST` on a `PROVIDER_DOC` or `PRACTITIONER` row. Violations are a blocker.
3. **Every entry has a `practice_change` link.** The link goes to a landed artefact in this repo (a PDD section, a fixture file, a review-checklist item, etc.). "Will consider" is not a practice change.
4. **At least three distinct `OFFICIAL_*` rows.** The ledger must demonstrate that standards and official projects — not just provider docs — are driving practice. Fewer than three is a blocker.
5. **`next_review` dates present and reasonable.** OWASP/ATLAS entries should have `next_review` within 3–6 months; standards within 6–12 months; provider docs within 3 months. Missing or `never` is a revise.
6. **Snapshot discipline.** Living catalogues (OWASP, ATLAS, provider docs) carry a snapshot date in `source_version_or_date`. Entries citing them as "latest" are a revise.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Schema completeness | All ten fields on every non-draft row. | Missing fields; "various" entries. |
| Source triage | `MUST` rows cite only `OFFICIAL_STANDARD` / `OFFICIAL_PROJECT`; `SHOULD` rows cite `PROVIDER_DOC` or aggregated practitioner convergence; `CONSIDERED` for the rest. | `MUST` on a vendor blog. |
| Practice-change linkage | Every entry links to a landed artefact in-repo. | "Will update the PDD." |
| Source diversity | >= 3 official rows; >= 1 provider row; practitioner rows labelled honestly. | All provider docs; no standards. |
| Snapshot discipline | Living catalogues carry a dated snapshot; versioned standards carry a version string. | "Latest" or no version. |
| Review cadence respected | Monthly team review happened on the stated cadence; quarterly re-verification is on the calendar. | Last team review > 6 weeks ago. |
| Re-verification acted on | Entries whose `next_review` passed are either re-verified (with a note) or marked `superseded` with the replacement row. | Stale entries kept as-is. |
| Cross-module integration | At least three of this module's exercises reference the ledger by row number. | Ledger exists in isolation. |
| Honest `CONSIDERED` posture | Practitioner readings are kept as `CONSIDERED` until an official source or internal evidence promotes them. | Practitioner rows driving `MUST`s. |
| No fabricated metrics | Claims rest on what the sources actually say; specific numbers / case-study claims are verified or flagged `<!-- needs-research: ... -->`. | Unverifiable numbers presented as fact. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Reading list masquerading as a ledger.** Entries without a `practice_change` link are bookmarks. The ledger exists to change practice; entries that haven't done so are drafts, not ledger rows.
- **Promoting a vendor blog to `MUST`.** A practitioner post is a lead, not a standard. If it's compelling, verify the claim against an official source or an internal replication; only then does the rule earn a `MUST`.
- **Citing "OWASP" without a snapshot.** The OWASP LLM Top 10 identifiers shift between releases (LLM02:2023 ≠ LLM02:2025). A ledger entry without a snapshot date is a trap for the next reader.
- **No `next_review` date.** Entries without a re-verification date are aspirational. Standards revise, providers deprecate flags, projects re-rank. Dates are what keep the ledger from decaying into a wall of hopes.
- **Letting practitioner rows outnumber official rows.** It is easier to read practitioner blogs than standards. Easier does not mean more useful; the triage column exists to prevent this drift.
- **"Read" without having read.** Bookmarking is not reading. The ledger's `date_read` is the day the reader can summarise the source in their own words — not the day the link was saved.
- **Collapsing distinct publications into one row.** AI RMF 1.0 and the Generative AI Profile are both NIST, but they have distinct scopes and cadences. One row per source, not one row per source-body.
- **Missing cross-module integration.** A ledger that no PDD, fixture, or checklist references is a parallel universe. Entries should land somewhere else in the repo, and that somewhere should be linked in `practice_change`.
- **Stale entries never re-verified.** The quarterly re-verification is the step that keeps the ledger honest. Skip it and the ledger ages; after two skipped cycles it is misinformation with a confident tone.
- **Treating the ledger as finished.** Finished ledgers belong to industries that don't change. This one changes monthly; the ledger is a process, not a deliverable.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The framework's Govern/Map/Measure/Manage decomposition is the organising principle for §2.6's cross-module map.
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. Companion profile that catalogues generative-AI-specific risks and is cited by ledger entry 2.
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. The authoritative project behind ledger entry 3 and the `OFFICIAL_PROJECT` row-type.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. The authoritative technique catalogue behind ledger entry 4.
- OpenAI. *Structured Outputs.* <https://platform.openai.com/docs/guides/structured-outputs>. Provider documentation cited by ledger entry 5.
- Anthropic. *Tool use with Claude.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Provider documentation cited by ledger entry 6.
- Internal: mod-107 ex-01 (OWASP translation table — downstream of ledger entry 3), mod-108 ex-01 (structured-output decision memo — downstream of ledger entries 5 and 6), this module's ex-01 §7 (PDD risk section — downstream of ledger entries 1, 2, 3, 4), this module's ex-04 (red-team pipeline metadata — downstream of ledger entries 3 and 4).
