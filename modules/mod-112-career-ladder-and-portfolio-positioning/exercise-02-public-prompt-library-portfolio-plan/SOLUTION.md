# Exercise 02 — Public Prompt Library Portfolio Plan

## 1. Solution overview

Goal: produce the **Public Prompt Library Portfolio Plan** — the design document a prompt engineer commits to before writing any public artefact, so the resulting repository is a *portfolio* (evidence a hiring manager can read in 15 minutes and form a judgment) rather than a *dumping ground* (a pile of clever-looking prompts no one can verify).

A good portfolio is not "my favourite prompts." It is a small, deliberately-chosen set of artefacts that each close a specific **evidence gap** identified in exercise 01's cross-map, is written at **shipped-shape altitude** (PDD, eval, versioning, telemetry, failure modes — not toy examples), and is **safe to publish** (no employer IP, no customer data, no fabricated metrics, no implicit `MUST` claims that rest on practitioner blogs).

This solution delivers:

- a **portfolio thesis** stating which title × segment cells the portfolio targets (from ex-01) and which it does not;
- an **artefact-selection rubric** that decides what makes the cut and what doesn't;
- a **five-artefact reference portfolio** scoped so it is achievable in a 6–10 week cycle while still demonstrating the primary cohort;
- an **artefact-template library** so each artefact lands at the same documentation altitude (PDD, eval, versioning, licence, provenance);
- a **publication safety and provenance checklist** aligned to NIST AI RMF, OWASP Top 10 for LLM Applications, and MITRE ATLAS;
- a **README and index pattern** that makes the repository legible in under 15 minutes of hiring-manager reading time;
- a **grading rubric** reviewers use to accept, revise, or reject the portfolio plan.

Scope boundary: this exercise plans and sketches the portfolio. The portfolio's individual artefacts are produced by the *other* modules (the PDD template from mod-110 ex-01, structured outputs from mod-108, agent prompts from mod-109, evals from mod-106, red-team pipelines from mod-107/mod-110 ex-04, incident reviews from mod-111 ex-04). This exercise does **not** re-produce those artefacts; it decides *which* of them become public and how they fit together.

## 2. Worked answer or implementation

### 2.1 Why a plan before any artefact

Portfolios go wrong in two directions:

- **Too many artefacts, too shallow.** Fifteen one-paragraph prompts without evals, versioning, or failure-mode notes. A hiring manager cannot tell which were serious work and bounces.
- **Too few artefacts, no target.** One elaborate artefact that demonstrates a cohort the candidate is not actually trying to enter.

The plan prevents both. It forces the candidate to state a **thesis** — the target cells from ex-01 and the specific evidence gaps — and to pick artefacts that close those gaps, not artefacts that are fun to build.

A plan is cheap to revise. An artefact half-built in the wrong cohort is expensive to revise.

### 2.2 Portfolio thesis

The thesis is three sentences and a target-cell table.

**Thesis template:**

> I am positioning for *[cohort × segment cells from ex-01]*. My current evidence demonstrates *[what I have]*; the portfolio closes gaps in *[what I lack]*. In 6–10 weeks I will publish *N* artefacts, each sized so that a hiring manager can verify quality in <15 minutes per artefact.

**Target-cell table (from ex-01 §2.4):**

| Priority | Cell (cohort × segment) | Gap this portfolio closes | Artefact that closes it |
|---|---|---|---|
| Primary | Cx × Sx | ... | A-1 (see §2.4) |
| Secondary | Cx × Sx | ... | A-2 |
| Stretch | Cx × Sx | ... | A-3 (only if time allows) |

The thesis is signed with a date. Portfolio decisions age; a thesis without a date is already stale.

### 2.3 Artefact-selection rubric

An artefact earns a place in the portfolio only if it passes all six gates.

| Gate | What it tests | How to apply |
|---|---|---|
| **Gap-closing** | Does this artefact close a specific evidence gap from §2.2's target-cell table? | If the answer is "it's a cool prompt," cut it. If the answer is "it closes the eval-harness gap for C3 × S2," keep it. |
| **Shipped-shape** | Is this at the documentation altitude a shipped feature uses (PDD, eval, versioning, telemetry, failure modes, rollback story)? | If the artefact is a one-paragraph prompt in a README, cut it. If it has a PDD-equivalent, an eval with goldens, and at least one named failure mode, keep it. |
| **Verifiable in <15 minutes** | Can a hiring manager reproduce one meaningful result (an eval score, a fixture pass, a rollback diff) without pinging the author? | If reproduction requires reading three other repos, cut it or supply a one-command runner. If it runs with a single `make` or `uv run` and prints a result, keep it. |
| **Safe to publish** | Is there no employer IP, customer data, PII, or unverifiable factual claim? See §2.6. | If removing employer IP gutters the artefact, cut it and rebuild at an original scope. If the artefact stands on its own after redaction, keep it. |
| **Original or honestly-attributed** | Is every artefact the candidate's own work, or is upstream work credited and clearly scoped? | If the artefact is a thin wrapper around a well-known cookbook example, cut it unless the contribution is clearly delineated. |
| **Maintainable** | Will the candidate maintain this artefact for at least the length of the job search? | If the artefact depends on an unstable provider feature with no fallback, either pin the provider version or cut the artefact. |

Any failure is a cut, not a fix-forward. Portfolio inflation is the single most common failure mode (see §5).

### 2.4 Five-artefact reference portfolio

The reference portfolio targets the primary and secondary cells from the worked example in ex-01 §2.7 (C1 × S2 primary, C3 × S2 secondary). Candidates targeting other cells substitute equivalently-scoped artefacts; the shape is what travels.

Five artefacts is a soft upper bound. Three strong artefacts outrank five mediocre ones.

#### A-1. One cross-provider shipped-shape prompt + PDD + eval + rollback story (closes C1 × S2 primary)

- **What's in it.**
  - A PDD (following mod-110 ex-01's template) for one prompt — picked to be legibly useful (e.g., a well-scoped drafting or extraction task), *not* a toy example. Use a fictional non-sensitive scenario (e.g., "triage inbound issues for an open-source project") — not a real employer's task.
  - A versioned prompt file (mod-105) with at least three versions and a human-readable CHANGELOG entry per version.
  - An eval harness with goldens (mod-106), reporting pass/fail and at least one measured regression-catch.
  - A cross-provider authoring run (mod-104) showing the same prompt on at least two provider families, with the known-differences table.
  - One **rollback story** (mod-111 ex-03 shape): a diff between a bad version and the version that fixed it, with the trace shape that let the diff be made (OTel GenAI conventions).
- **Why this closes the gap.** The hiring bar for C1 × S2 is "I can author, version, evaluate, and roll back a prompt." A single PDD without an eval does not close the gap; an eval without a rollback story does not close it either. The *combination* is the evidence.
- **Verification path (<15 min).** `make eval` runs the goldens; `git log` and the CHANGELOG show the version history; `README.md` links to the PDD and the rollback diff.

#### A-2. One multi-provider structured-output + tool-call contract (closes C1 × S2 primary, shared with C2 reach)

- **What's in it.**
  - One prompt that returns a structured output, implemented twice: once with OpenAI Structured Outputs (JSON Schema, `strict: true`) and once with Anthropic tool-use (an `emit_*` tool whose `input_schema` is the output shape). See mod-108 for the decision frame.
  - A small fixture suite that pins the behaviour across providers (what *must* appear in the output, what *must not*).
  - A short decision memo on when to prefer which mechanism, citing the provider documentation (SHOULD, not MUST — provider docs change).
- **Why this closes the gap.** Structured outputs are table-stakes at S2 and any S3/S4 that integrates with downstream systems. Showing *two* mechanisms demonstrates cross-provider literacy (mod-104) and structured-output discipline (mod-108) in a single compact artefact.
- **Verification path.** `make fixtures` runs the pinned tests against mocked provider responses; `README.md` carries the decision memo.

#### A-3. One eval harness + red-team fixture extracted from a public finding (closes C3 × S2 secondary)

- **What's in it.**
  - A small eval harness runnable in CI, with goldens for both correctness and safety.
  - A regression fixture derived from a **publicly-documented** finding — e.g., an OWASP LLM Top 10 category (LLM01:2025 prompt injection, or whichever applies), or a MITRE ATLAS technique id — not an internal employer incident.
  - A finding intake form (mod-110 ex-04 shape) linking the fixture to the OWASP category and the ATLAS technique id.
- **Why this closes the gap.** C3 × S2 wants to see the red-team → fixture pipeline, not an ad-hoc adversarial prompt list. Anchoring the fixture to OWASP/ATLAS makes the artefact legible to an interviewer whose team already uses those vocabularies.
- **Verification path.** `make red-team` runs the fixtures; failing fixtures print the OWASP id and ATLAS technique id so the reviewer immediately sees the taxonomy.

#### A-4. One post-incident review of a *public* incident (closes C1, C3, C7 transversal credibility)

- **What's in it.**
  - A short walkthrough (mod-111 ex-04 shape) of a **publicly reported** prompted-AI incident — one where the facts are already in the public record and can be cited by name and URL.
  - The review names the OWASP category, the MITRE ATLAS technique id (where applicable), and the NIST AI RMF function that would own the mitigation (Govern/Map/Measure/Manage).
  - The review is explicit that it is an *external* analysis using only public information — not a claim of insider knowledge.
- **Why this closes the gap.** Post-incident reviews signal that the candidate has read how prompted-AI actually fails and can translate failures into controls. Doing this on a public incident avoids any confidentiality issue from past employers.
- **Verification path.** The document stands alone; the reviewer reads it in 10 minutes and sees the OWASP/ATLAS/RMF triangulation.

#### A-5. One reading ledger (closes credibility signal across cells)

- **What's in it.**
  - A reading-ledger (mod-110 ex-05 shape) covering NIST AI RMF 1.0, NIST AI 600-1 (Generative AI Profile), OWASP LLM Top 10, OWASP Machine Learning Security Top 10, MITRE ATLAS, and at least two provider docs (OpenAI Structured Outputs; Anthropic Tool Use).
  - Each entry includes a `practice_change` row pointing at one of A-1 through A-4.
- **Why this closes the gap.** The ledger is the connective tissue that proves the candidate reads standards *and* changes practice in response. A ledger with `practice_change` rows pointing at A-1 through A-4 shows the portfolio is internally coherent.
- **Verification path.** The ledger is a single markdown file; the reviewer skims `practice_change` columns and verifies the links resolve.

### 2.5 Artefact-template library

Every artefact lands at the same documentation altitude. The template library is small and strict.

- **`PDD.md`** — follows mod-110 ex-01's template exactly. Deviations require a one-line note at the top of the PDD.
- **`CHANGELOG.md`** — one entry per version. Format: `## vX.Y.Z — YYYY-MM-DD\n- change: ...\n- motivation: ...\n- eval impact: ...`.
- **`eval/`** — goldens as data files, runner as code. `make eval` prints pass/fail and a short summary. No eval-harness-as-essay.
- **`fixtures/`** — each fixture carries `owasp_id`, `mitre_atlas_techniques`, and a one-line reason.
- **`LICENSE`** — a permissive licence (e.g., MIT or Apache-2.0) applied to code; prompts and docs carry a clear licence as well (CC BY 4.0 is common). **No implicit licensing.** Reviewers at employer-screening gates will flag an unlicensed repo as unusable.
- **`PROVENANCE.md`** — one paragraph per artefact: "This is original work. No employer IP, customer data, or confidential business logic. Any resemblance to shipped features is coincidental or sourced from public documentation cited in the PDD."
- **`SECURITY.md`** — a short note on the publication-safety posture and how to report issues.

### 2.6 Publication safety and provenance checklist

A published portfolio is a liability if it exposes employer IP, customer data, or false claims. This checklist is a hard gate before any artefact is pushed public.

| Check | Standard | What to do |
|---|---|---|
| No employer trade secrets. | Employer policy + common sense. | If the artefact is recognisable as an employer feature, rebuild at an original scope or cut it. |
| No customer data, PII, or confidential inputs. | GDPR / sector norms + employer policy. | Synthesise example inputs from scratch. Prefer small, obviously-fictional data. |
| No fabricated metrics. | NIST AI RMF (Measure function) framing — metrics must be defined and reproducible. | Every reported metric runs in the eval harness; reports are the harness output, not retyped claims. |
| No practitioner-blog `MUST` claims. | Source-triage rubric from mod-110 ex-05. | Any `MUST` statement in the portfolio rests on NIST / OWASP / MITRE or on the candidate's own measured evidence. |
| OWASP LLM Top 10 risks addressed where relevant. | OWASP Top 10 for LLM Applications. | PDD §7 (risk) cites OWASP ids for each addressed risk; A-3 fixtures and A-4 incident review carry OWASP ids. |
| MITRE ATLAS technique ids on adversarial fixtures. | MITRE ATLAS. | A-3 fixtures and A-4 incident review carry ATLAS technique ids where the risk is adversarial. |
| NIST AI RMF function mapped on controls. | NIST AI RMF 1.0 + NIST AI 600-1. | PDD §7 and A-4 incident review name the Govern/Map/Measure/Manage function that owns each control. |
| Licensing explicit on code, prompts, and docs. | OSI-approved licence choice. | `LICENSE` file at the repo root; licence note on prompt and doc files. |
| Provenance statement present. | Employer policy + common sense. | `PROVENANCE.md` per artefact as in §2.5. |
| Unverifiable factual claims flagged. | Source-triage rubric. | `<!-- needs-research: ... -->` on any claim without a cited public source. |

A failure on any row of this table is a publication blocker. Portfolio inflation is tempting; portfolio *exposure* is career-ending.

### 2.7 README and index pattern

A hiring manager spends ~15 minutes on a portfolio before forming a judgment. The README is optimised for that budget.

Top-level `README.md` structure:

```markdown
# <name>'s prompt-engineering portfolio

## In 30 seconds
- Thesis: <one sentence from §2.2>.
- Primary cohort × segment target: <Cx × Sx>.
- Last reviewed: <YYYY-MM-DD>.

## The artefacts
| # | Artefact | Cohort gap closed | How to verify (one command) | Links |
|---|---|---|---|---|
| A-1 | ... | C1 × S2 | `make eval` in `a-01/` | PDD · CHANGELOG · eval |
| A-2 | ... | C1 × S2 (/ C2 reach) | `make fixtures` in `a-02/` | decision memo · fixtures |
| A-3 | ... | C3 × S2 | `make red-team` in `a-03/` | intake form · fixtures |
| A-4 | ... | transversal | read `a-04/README.md` | incident writeup |
| A-5 | ... | transversal | read `a-05/ledger.md` | ledger |

## How I think about prompt engineering
(Two-to-three paragraphs pointing at the PDD, the reading ledger, and one post-incident review. No manifesto — just a pointer-paragraph each.)

## Safety and provenance
See [`PROVENANCE.md`](./PROVENANCE.md). All prompts and docs licensed CC BY 4.0;
code licensed MIT (see `LICENSE`). No employer IP or customer data.

## Contact
(Email or professional handle only. No phone numbers.)
```

Non-obvious points:

- **The "In 30 seconds" block is load-bearing.** A hiring manager who cannot tell within 30 seconds what the portfolio is for will close the tab.
- **One verify-command per artefact.** The README surfaces reproducibility. A portfolio whose results cannot be re-checked is a leap of faith.
- **No manifesto.** "How I think about prompt engineering" is at most three short paragraphs pointing at artefacts. Long essays about prompt engineering are a smell; shipped artefacts are the argument.
- **Explicit licensing in the README.** Even with `LICENSE` at the root, a reviewer scanning quickly benefits from the one-liner.

### 2.8 Timeline and cadence

A realistic 6–10 week cadence for the five-artefact reference portfolio:

| Week | Milestone | Dependencies |
|---|---|---|
| 1 | Finalise thesis (§2.2) and target cells. Pick A-1's prompt task (non-sensitive, original). | ex-01 complete. |
| 2–3 | Author A-1: PDD, versions v1 and v2, basic eval. | PDD template (mod-110 ex-01). |
| 4 | A-1 cross-provider run + rollback story (produce v3 as the "fixed" version, keep v2 as the "bad" version). | mod-104, mod-111 ex-03. |
| 5 | A-2: structured-output + tool-call contract, fixtures. | mod-108. |
| 6 | A-3: eval harness + red-team fixture from a public finding. | mod-107, mod-110 ex-04. |
| 7 | A-4: post-incident review of a public incident. | mod-111 ex-04. |
| 8 | A-5: reading ledger with `practice_change` rows pointing at A-1 through A-4. | mod-110 ex-05. |
| 9 | Safety-and-provenance checklist (§2.6) run as a gate; redactions or rebuilds as needed. | §2.6. |
| 10 | README polish, verify-command sanity check, external peer review. Publish. | Reviewer from the title cohort (ideally C1 × S2). |

The stretch cell (C2 × S2 in the worked example) is explicitly deferred to a *next* cycle. A six-week portfolio with three strong artefacts outranks a ten-week portfolio with five mediocre ones.

### 2.9 Delivered artefacts (plan output)

- `portfolio-plan/thesis.md` — the §2.2 thesis signed and dated.
- `portfolio-plan/target-cells.md` — the target-cell table from §2.2.
- `portfolio-plan/selection-rubric.md` — the §2.3 rubric.
- `portfolio-plan/artefact-briefs/A-1.md` … `A-5.md` — one brief per artefact (not the artefact itself).
- `portfolio-plan/templates/` — the template library from §2.5.
- `portfolio-plan/publication-safety-checklist.md` — the §2.6 gate.
- `portfolio-plan/timeline.md` — the §2.8 cadence.

## 3. Validation steps

A reviewer runs this seven-point check in under 20 minutes.

1. **Thesis is present, concrete, and signed.** Three sentences plus a target-cell table from ex-01; a date.
2. **Every proposed artefact names the specific cell it closes.** If an artefact does not name a cell, it is not in the portfolio.
3. **Every artefact passes all six selection gates (§2.3).** Any failing gate on any artefact is a cut, not a fix-forward.
4. **Publication safety checklist is applied as a gate, not a retrospective.** Every artefact brief carries the checklist's row-by-row status.
5. **Standards are cited by name.** NIST AI RMF 1.0, NIST AI 600-1, OWASP LLM Top 10, OWASP ML Top 10, MITRE ATLAS appear in the relevant artefact briefs (A-3, A-4, A-5 at minimum).
6. **Timeline is realistic.** 6–10 weeks for five artefacts, with explicit deferral of stretch cells.
7. **No fabricated metrics or unverifiable claims.** Every reported metric is the output of a runnable eval; every factual claim has a cited public source or a `<!-- needs-research: ... -->`.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Thesis specificity | Named target cells from ex-01, dated. | "Showcase my prompt engineering." |
| Gap-closure logic | Every artefact names the evidence gap it closes. | "This is cool work." |
| Shipped-shape altitude | Each artefact has PDD, eval, versioning, licence. | One-paragraph prompts in a README. |
| Verifiability | One verify-command per artefact; runs without pinging author. | "Contact me for the harness." |
| Publication safety | Checklist applied before draft; no employer IP or customer data. | Recognisable employer features; unlicensed repo. |
| Standards citation | NIST AI RMF, OWASP LLM Top 10, MITRE ATLAS cited where relevant. | A-3 or A-4 without OWASP/ATLAS ids. |
| Source discipline | Practitioner sources labelled; no practitioner `MUST` claims; `<!-- needs-research: ... -->` on unverified claims. | Industry blogs promoted to authority. |
| Portfolio size discipline | At most five artefacts; three strong > five mediocre. | Eight-plus artefacts of varying depth. |
| Timeline realism | 6–10 weeks with deferral of stretch cells. | 3-week plan for five shipped-shape artefacts. |
| Coherence with ex-01 and downstream exercises | Target cells trace to ex-01; portfolio feeds ex-03 lateral paths and ex-04/05 mocks. | Portfolio exists in isolation. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **"Favourite prompts" portfolio.** Collecting prompts the candidate enjoyed building. The portfolio exists to close evidence gaps, not to catalogue hobbies.
- **Portfolio inflation.** Fifteen artefacts of uneven depth. A hiring manager sees inflation and discounts the whole repo. Cut to five; cut again if any gate fails.
- **Toy-example PDDs.** A PDD for "a prompt that counts the letter r in a word" is not shipped-shape evidence, even if the PDD is well-written. Pick tasks a reasonable product might ship.
- **Employer-recognisable artefacts.** If the artefact is a thin disguise over a real employer feature, it is an IP risk. Rebuild at an original scope. This is the single highest-risk mistake in the exercise.
- **Unlicensed repository.** No `LICENSE` file means no one can legally reuse the code; employer legal teams will flag the repo as unusable. Add a licence from day one, not at the end.
- **Fabricated metrics.** "Latency reduced by 30%" with no runnable eval behind the number. If a metric is reported, the harness that produces it is in the repo and `make eval` prints it.
- **Practitioner blog as authority.** Citing a vendor blog as the basis for a `MUST` claim. Practitioner sources are leads; NIST/OWASP/MITRE and the candidate's own measured evidence are authority.
- **Standards citations as window-dressing.** Namedropping NIST AI RMF without actually mapping controls to functions. If the Govern/Map/Measure/Manage column is empty, the citation is cosmetic and reviewers will say so.
- **A-4 using a past employer's incident.** Drawn from memory; not in the public record. Avoid: use only publicly-reported incidents and cite the public sources.
- **No `practice_change` in the ledger.** A reading ledger whose entries do not link to A-1 through A-4 is a reading list, not a ledger (see mod-110 ex-05).
- **No `PROVENANCE.md`.** Reviewers at employers with strict IP policies will flag the repo. A one-paragraph provenance per artefact is cheap insurance.
- **No verify-command.** A portfolio whose results cannot be re-run in one command fails the 15-minute budget. Fix: `make eval`, `make fixtures`, `make red-team`.
- **Stretch cells that cannibalise the primary.** Pushing a half-built C2 × S2 agent artefact ahead of a strong C1 × S2 primary. Defer stretch cells; strengthen primary first.
- **Treating the plan as finished.** The portfolio plan is reviewed at least every cycle (job search, promo packet, lateral move). Target cells drift as ex-01's map ages.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The framework whose Govern/Map/Measure/Manage decomposition the portfolio's A-1 PDD §7, A-3 fixtures, and A-4 incident review map against.
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. Cited by A-4 (post-incident review) and A-5 (reading ledger) for generative-specific risk categories.
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. Referenced in A-1 PDD §7, A-3 fixtures, and A-4 incident review.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced in A-5 for completeness alongside the LLM Top 10.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. Referenced in A-3 fixture metadata and A-4 incident review for technique-level attribution.
- OpenAI. *Structured Outputs.* <https://platform.openai.com/docs/guides/structured-outputs>. Provider documentation cited in A-2's decision memo (`SHOULD` strength).
- Anthropic. *Tool use with Claude.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Provider documentation cited in A-2's decision memo (`SHOULD` strength).
- Internal: this module's ex-01 (target cells and evidence expectations), mod-104 (cross-provider authoring), mod-105 (versioning), mod-106 (evaluation), mod-107 (safety and adversarial robustness), mod-108 (structured outputs), mod-109 (agent system prompts), mod-110 ex-01 (PDD template), mod-110 ex-04 (red-team → fixture pipeline), mod-110 ex-05 (reading ledger and source triage), mod-111 ex-03 (prompt-diff workflow), mod-111 ex-04 (post-incident review template).
