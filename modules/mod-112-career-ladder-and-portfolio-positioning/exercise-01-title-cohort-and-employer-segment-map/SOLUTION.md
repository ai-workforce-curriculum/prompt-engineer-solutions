# Exercise 01 — Title Cohort and Employer Segment Map

## 1. Solution overview

Goal: produce the **Title Cohort and Employer Segment Map** — a short, structured artefact that lets a prompt engineer answer three concrete questions before a job search, a promo packet, or a lateral-move conversation:

1. Which **titles** in the market actually mean "the work I do" (vs. titles that sound similar but are different work)?
2. Which **employer segments** hire that work, and what does the same title mean inside each segment?
3. Given my current evidence (shipped prompts, PDDs, fixtures, incident reviews), which title × segment cells am I *already* a credible candidate for, which are a stretch, and which are out of scope?

A prompt engineer who cannot answer those three questions ends up either applying to everything (and losing recruiter screens because the resume doesn't match any one target) or applying to nothing (and waiting for the "perfect" posting that never arrives). The map makes the decision tractable.

This solution delivers:

- a **title cohort taxonomy** that groups market titles into equivalence classes by the actual work, not the words;
- an **employer segment taxonomy** that groups employers by how the work is organised (which decides what the job *actually* looks like day-to-day);
- a **worked cross-map** showing how titles shift meaning across segments, with the evidence a candidate needs to be credible in each cell;
- a **self-positioning worksheet** the learner fills in to place themselves on the map;
- a **grading rubric** reviewers use to accept, revise, or reject the submitted map.

Scope boundary: this exercise builds the *map*. Exercise 02 builds the public prompt-library portfolio that fills the credibility cells. Exercise 03 is the lateral-path decision tree that uses this map as input. Exercises 04 and 05 are the mock interviews the map helps a learner prepare for.

## 2. Worked answer or implementation

### 2.1 Why titles need a taxonomy

Market titles for prompted-AI work are unstable. The same job runs under "Prompt Engineer," "AI Engineer," "Applied AI Engineer," "LLM Engineer," "Conversation Designer," "AI Product Engineer," and half a dozen others, depending on who writes the job description. Two consequences:

- **Resume keywords matter less than evidence.** Recruiters screen on titles; hiring managers screen on evidence. A candidate who treats the title as the thing to match will optimise for the wrong signal.
- **The same title means different jobs across segments.** "Prompt Engineer" at a foundation-model lab is often an eval-and-red-team role sitting next to researchers; the same title at a mid-stage SaaS company is often the person writing the shipped prompts for one product surface. These are not the same job and do not share the same evidence.

The taxonomy below is a shorthand for talking about this without pretending the titles are stable.

### 2.2 Title cohort taxonomy

Cohorts group market titles by *what the work is*, not by the words. Each cohort has a one-line **work definition**, typical market titles, and the **primary evidence** a candidate is expected to show. Cohort names are deliberately descriptive (not market titles) so they stay stable as market titles drift.

| Cohort | Work definition | Common market titles (examples) | Primary evidence a candidate shows |
|---|---|---|---|
| **C1. Shipped-prompt author** | Owns the prompts for one or more user-facing or operator-facing surfaces in a product. Writes, versions, evaluates, and maintains them. | Prompt Engineer; AI Engineer (prompt-focused); LLM Engineer (product-facing); AI Product Engineer | Shipped prompt(s) with PDDs (see mod-110 ex-01), eval goldens (mod-106), a versioning scheme (mod-105), one prompt that was rolled back + the diff that fixed it (mod-111 ex-03/04). |
| **C2. Agent/system-prompt designer** | Designs the system-prompt stack for a multi-turn or multi-tool agent. Owns persona, tool contracts, and refusal posture. | Agent Engineer; AI Agent Designer; AI Systems Engineer; sometimes "Prompt Engineer (agents)" | A multi-turn agent prompt stack (mod-109), structured-output schemas (mod-108), at least one tool-call contract + the fixture that pins its behaviour. |
| **C3. Eval and red-team engineer** | Owns the evaluation harness and/or the adversarial-robustness programme for prompts and agents. Writes goldens, builds regression fixtures, runs red-team rounds. | AI Evaluation Engineer; Red Team Engineer (AI); AI Quality Engineer; Model Behaviour Engineer | Eval harness with goldens and failure-triage (mod-106), red-team round → fixture pipeline (mod-107, mod-110 ex-04). |
| **C4. Applied-AI / integration engineer** | Writes the application code around prompts: retrieval, routing, output parsing, fallback, telemetry. Prompts are an input; the surface is the integration. | Applied AI Engineer; AI Integration Engineer; AI Platform Engineer (product-side); sometimes "ML Engineer" at AI-forward companies | Integration code around a prompt with retries, schema validation, provider-failover tests; telemetry conforming to OWASP LLM Top 10 risk categories and the NIST AI RMF Measure function. |
| **C5. Context / RAG engineer** | Owns the retrieval, chunking, re-ranking, and prompt-assembly pipeline. Prompts are one of several levers. | Context Engineer; RAG Engineer; AI Search Engineer; Information Retrieval Engineer (AI) | A retrieval-and-prompt-assembly pipeline, eval that isolates retrieval contribution from prompt contribution, a demonstration of chunking/re-ranking decisions. |
| **C6. AI product / content designer** | Writes the user-facing copy, templates, and conversation flows around AI features. Owns tone, refusal UX, failure-state copy. | Conversation Designer; AI UX Writer; AI Content Designer; sometimes "Prompt Designer" (consumer-product side) | Shipped prompts whose contribution is primarily voice/flow; refusal-copy library; before/after examples with user-research notes. |
| **C7. AI risk / policy engineer** | Translates policy, standards (NIST AI RMF, OWASP Top 10 for LLM Applications, MITRE ATLAS) into enforceable prompt-level and system-level controls. | AI Risk Engineer; AI Safety Engineer; Responsible-AI Engineer; AI Policy Engineer | OWASP/ATLAS/RMF translation into concrete `MUST NOT` lists, red-team findings → control changes (mod-107 ex-01 and mod-110 ex-04), published policy notes. |

Non-obvious points:

- **C1 and C2 are different cohorts.** A candidate strong at single-turn shipped prompts is not automatically strong at multi-turn agent stacks; the hiring bars are different (tool-contract design, long-context discipline, refusal-under-adversarial-steer).
- **C4 and C5 are different cohorts, often confused.** Applied-AI owns the integration; Context/RAG owns the retrieval. They cooperate; they are not the same job.
- **C7 cites actual standards.** This cohort's existence is why NIST AI RMF, OWASP LLM Top 10, and MITRE ATLAS appear in every module — they are the public artefacts a C7 candidate is expected to read, translate, and enforce.
- **Cohorts, not ladders.** Seniority (junior/mid/senior/staff) is orthogonal to cohort. A senior C1 and a mid-level C1 do the same cohort of work at different scope; they are not in different cohorts.

### 2.3 Employer segment taxonomy

Segments group employers by *how prompted-AI work is organised*, because that decides what the job looks like day-to-day. The same title in a different segment is often a different job.

| Segment | What it is | How prompted-AI work is organised | Typical cohort mix |
|---|---|---|---|
| **S1. Foundation-model lab** | A company whose primary product is a foundation model or model family (model-first). | Prompts are both (a) internal tooling for eval, red-team, and dataset curation and (b) illustrative "cookbook" prompts for customers. Separate research and product orgs; prompt-engineering sits closer to eval/red-team than to product. | C3, C7, selective C2. C1 exists but is often inside a specific product surface team, not the core research org. |
| **S2. AI-platform vendor** | A company whose primary product is a platform for building on top of foundation models (platform-first). | Prompts are inside first-party products (e.g., an assistant), inside developer tooling (e.g., evaluators, playgrounds), and inside customer-facing documentation. | C1, C2, C3, C4 all present; C5 often strong; C7 present and influential. |
| **S3. Vertical AI startup** | A product company whose core product is an AI-powered workflow for a specific vertical (legal, finance, health, dev-tools, support, etc.). | Prompts are the product's "magic." Small teams, high surface ownership per engineer, fast iteration. | C1 is central. C2 appears once the product crosses into multi-turn / agent flows. C4 and C5 are often blended into the same role. C3 and C7 emerge as the product scales. |
| **S4. Enterprise / Fortune-500 adopter** | A non-AI-native company adopting prompted AI inside an existing product or operational function. | Prompts live inside a larger IT / data-platform organisation. Strong governance, risk-review gates, slower release cadence; prompts are often one input alongside retrieval over internal data. | C4, C5, C7 central. C1 present but narrower per role. C3 is often a shared service. |
| **S5. Regulated-industry adopter** | A subset of S4 in a sector with statutory or contractual control requirements (financial services, healthcare, critical infrastructure, public sector). | Everything S4 says, plus hard controls: auditability, provenance, redaction, retention, and jurisdictional data boundaries. NIST AI RMF and sector-specific standards are a load-bearing input, not a compliance checkbox. | C7 central, often leading. C4 and C5 central. C1 narrow: prompts are one component inside a controlled pipeline. |
| **S6. Consultancy / systems-integrator** | A services firm delivering prompted-AI features into clients across S3/S4/S5. | Rotating client contexts; strong need for reusable templates, PDD-style discipline, and training other engineers. | C1, C4, C7 strong. C6 shows up when the engagement is product-adjacent. Per-engagement depth is shallower than product teams; breadth across stacks is higher. |
| **S7. Agency / content-and-marketing-AI shop** | A smaller services firm whose end product is AI-generated marketing, editorial, or creative output. | Prompts are authoring tools in a human-in-the-loop creative pipeline. Business-model pressures (margins, turn-around time) favour templates and reusability. | C6 central, often leading. C1 present but voice-and-flow-heavy. C3 light. C7 largely absent unless the agency serves regulated clients. |

Non-obvious points:

- **S1 is not the "best" segment.** It is a distinct segment with its own hiring bar (closer to ML research for C3 roles there). Candidates who assume S1 is the prestige target often misread the work and underprepare for the actual interview.
- **S2 is where cohorts are most legible.** Platform vendors tend to use job families that align with the cohorts above (sometimes with those exact words). A candidate interviewing at S2 can read the posting more literally than at other segments.
- **S4 and S5 are the largest segments by headcount of prompted-AI work**, but they advertise the work under titles that often don't include the word "prompt." A candidate who filters only on "Prompt Engineer" will miss most of S4/S5.
- **S5 and the regulatory stack.** A C7 role at S5 reads the NIST AI RMF 1.0 and the Generative AI Profile (NIST AI 600-1) as part of the job, not as background. OWASP LLM Top 10 and MITRE ATLAS are translated into specific controls.
- **S6 and S7 pay candidates for breadth, not depth.** The portfolio evidence that wins at S6/S7 is "I can walk into a new context and ship" — PDD templates, reusable fixture harnesses, training materials — not a single deep artefact.

### 2.4 Cross-map: cohort × segment

The same title shifts meaning across segments. This matrix is the heart of the exercise: it tells a candidate what a specific cell actually looks like, and what evidence it expects. Cells marked `—` are rare or unusual for that segment; `*` means it exists but is usually subsumed into another cohort there.

| | S1 lab | S2 platform | S3 vertical startup | S4 enterprise | S5 regulated | S6 consultancy | S7 agency |
|---|---|---|---|---|---|---|---|
| **C1 shipped-prompt author** | Narrow; inside one product surface team. Evidence: shipped prompt + eval + rollback. | Common; often the job the title names. Evidence: PDD + eval + versioning + telemetry. | Central. Evidence: shipped prompts you wrote, versioned, and evaluated; at least one you rolled back. | Present but narrower scope; often one feature inside a product. Evidence: PDD + risk sign-off + telemetry. | Narrow; prompts are one controlled component. Evidence: PDD + NIST/OWASP risk mapping + provenance. | Rotating. Evidence: reusable PDD template + two or three client-shipped prompts. | Voice/flow-heavy. Evidence: shipped editorial/marketing prompts + before/after + client sign-off. |
| **C2 agent / system-prompt designer** | Selective; agent-stack design often sits here when the lab ships an agent product. | Common; platform vendors frequently ship agent SDKs/products. | Growing; appears once the product crosses single-turn. | * (often folded into C1 or C4) | * | Growing; appears on engagements building bespoke agents. | — |
| **C3 eval / red-team** | Central; often what "Prompt Engineer" means here. Evidence: eval harness, red-team rounds, OWASP/ATLAS mappings. | Common; evaluators are often shipped as developer tooling. | Lean; one person wears this hat alongside C1. | Often a shared service across many AI features. | Central; evals and red-teams are an audit input. | Present on long engagements. | — |
| **C4 applied-AI / integration** | * (often folded into product-surface engineering). | Common; integration patterns are exported as SDKs. | Blended with C1. | Central. | Central. | Central. | — |
| **C5 context / RAG** | Selective; often inside a specific product team. | Common; retrieval is a platform product. | Blended with C4. | Central (most enterprise AI work is retrieval-heavy). | Central and heavily controlled. | Common on data-grounded engagements. | * |
| **C6 AI product / content designer** | Selective; appears next to consumer-facing products. | Present on first-party consumer surfaces. | Present when UX is the moat. | Present inside marketing or customer-ops functions. | * (strict copy review; narrow). | Present on content-driven engagements. | Central. |
| **C7 AI risk / policy engineer** | Present; often adjacent to the policy/safety team. | Present and influential; policy shapes platform behaviour. | Present once the product sees regulated customers. | Central in large AI programmes. | Central, often leading; reads NIST AI RMF and sector standards as part of the job. | Present on regulated engagements. | * |

### 2.5 Evidence expectations per cell (abbreviated)

The cross-map tells you where the job is. The evidence table tells you what the hiring bar looks like. Below is an abbreviated view — a real submission fills in evidence for each cell the candidate is targeting, and only those.

| Cell | Minimum evidence to be credible | Evidence that distinguishes a strong candidate |
|---|---|---|
| C1 × S2 (platform vendor shipped-prompt author) | One shipped prompt with a PDD, an eval with goldens, and a version-history log. | A prompt rolled back from production + the diff that fixed it (mod-111 ex-03). Evidence of cross-provider authoring (mod-104). |
| C1 × S3 (vertical startup shipped-prompt author) | One shipped prompt per surface you've owned; eval that catches at least one regression. | A fixture-based regression suite (mod-110 ex-04); a rollback story; cost-vs-quality decision memo. |
| C2 × S2 | One multi-turn agent prompt stack with tool contracts and refusal posture. | A structured-output schema (mod-108) + the fixture that pins tool-call behaviour; a persona decision memo (mod-109). |
| C3 × S1 | An eval harness with at least one regression caught in CI. | Red-team round → fixture pipeline (mod-110 ex-04); OWASP/ATLAS mappings on findings. |
| C3 × S2 | Same as C3 × S1 plus a decision on what belongs in a shipped evaluator product vs. in-team tooling. | Public artefact (eval harness, evaluator) that other engineers use. |
| C4 × S4 | Integration code around a prompt with retries, schema validation, provider-failover. | Telemetry conforming to OWASP LLM Top 10 risk categories; a post-incident review (mod-111 ex-04). |
| C5 × S4 | A retrieval-and-prompt-assembly pipeline with eval that isolates retrieval contribution. | Chunking/re-ranking decision memo; a demonstration that retrieval ablation changes the metric. |
| C7 × S5 | A translation of OWASP LLM Top 10 + NIST AI RMF Measure function into a concrete controls list for one feature. | Red-team round whose findings landed as controls; a published policy note; participation in an incident review (mod-111 ex-04). |

Cells not listed are not out of scope — they are just abbreviated here. A real submission expands all cells the candidate is targeting.

### 2.6 Self-positioning worksheet

The learner fills this in to place themselves on the map. The worksheet is deliberately short.

```markdown
# Title Cohort and Employer Segment Map — self-positioning

## About me (one paragraph)
- What I actually do today (two sentences, concrete): ...
- Two or three artefacts that prove it (links): ...

## Cohort placement
- Primary cohort I can defend today: Cx (why — one sentence, evidence link).
- Adjacent cohort I could reach with one project: Cx (what project — exercise 02 is where this lands).
- Cohort that is out of scope for this cycle: Cx (why — one sentence).

## Segment placement
- Segment I currently work in (or most-recently worked in): Sx.
- Segment I am targeting next: Sx (why — one sentence).
- Segments I have ruled out for this cycle: Sx, Sx (why — one sentence each).

## Cross-map target cells
- Primary target (title × segment): Cx × Sx. Evidence I already have: ... Evidence gap: ...
- Secondary target: Cx × Sx. Evidence I already have: ... Evidence gap: ...
- Stretch target (post-portfolio): Cx × Sx. Evidence gap I will close in exercise 02: ...

## Decisions I have NOT made (and why that's fine for now)
- Specific company: not yet — waiting on exercise 03.
- Seniority target: not yet — orthogonal to cohort.
- Compensation band: <!-- needs-research: real bands are segment- and geography-specific; do not invent a number here. Source from a public dataset (e.g., levels.fyi for S1/S2 titles) at the time of the actual search. -->
```

The worksheet is finished when every line has a concrete answer or a `<!-- needs-research: ... -->` with a named source to consult.

### 2.7 Worked example (fictional learner, labelled)

The worked example below is a **labelled hypothetical** — the learner is not a real person. It is included to show the shape of a completed worksheet, not to assert claims about any real individual.

```markdown
# Title Cohort and Employer Segment Map — self-positioning
# Learner: @alex-prompt (hypothetical example; not a real person)

## About me
- I have been the prompt owner for a support-draft feature at a mid-stage
  SaaS company for ~14 months. I wrote the prompt, the eval goldens, the
  rollback runbook, and a small red-team suite.
- Evidence: PDD (link), eval harness (link), rollback runbook (link),
  one post-incident review I co-authored (link).

## Cohort placement
- Primary cohort I can defend today: C1 (shipped-prompt author) — evidence
  is a shipped prompt with PDD, eval, rollback, and incident history.
- Adjacent cohort I could reach with one project: C3 (eval / red-team) —
  gap is a public eval harness; exercise 02 will build this.
- Cohort out of scope for this cycle: C5 (context / RAG) — I've touched
  retrieval tangentially but cannot defend end-to-end ownership.

## Segment placement
- Segment I currently work in: S3 (vertical AI startup — support surface).
- Segment I am targeting next: S2 (AI-platform vendor) — the work is
  closest to what I already do and the cohort map is the most legible.
- Ruled out this cycle: S5 (regulated) — I do not have NIST/sector
  translation evidence; and S7 (agency) — not aligned with the work I
  want to do next.

## Cross-map target cells
- Primary target: C1 × S2. Evidence I already have: PDD + eval + rollback.
  Evidence gap: cross-provider authoring (mod-104) and a public artefact
  other engineers could use — closes in exercise 02.
- Secondary target: C3 × S2. Evidence I already have: eval harness and
  one red-team round. Evidence gap: a published evaluator-style artefact.
- Stretch (post-portfolio): C2 × S2. Evidence gap: one multi-turn agent
  prompt stack with tool contracts — exercise 02 adds this if time.

## Decisions I have NOT made
- Specific companies: deferred to exercise 03.
- Seniority: targeting senior-C1-equivalent based on scope evidence;
  verify against the specific company's levelling.
- Compensation: <!-- needs-research: source from levels.fyi at the time
  of the actual search — do not pre-commit to a number. -->
```

Non-obvious points this example demonstrates:

- **Cohort is defended by evidence, not aspiration.** The learner claims C1 because the PDD, eval, and rollback exist; C3 is "adjacent" because the public artefact does not yet exist.
- **Segment is a choice, not a destination.** Ruled-out segments are explicit. "Not sure" is not an answer; "ruled out for this cycle, with a reason" is.
- **Compensation is flagged, not fabricated.** The worksheet refuses to pre-commit a number because the number is not knowable without a real source.
- **Stretch targets are conditional on portfolio.** They depend on exercise 02 landing, which the self-positioning explicitly names.

### 2.8 Delivered artefacts

- `map/title-cohort-taxonomy.md` — the §2.2 cohort table.
- `map/employer-segment-taxonomy.md` — the §2.3 segment table.
- `map/cross-map.md` — the §2.4 cohort × segment matrix.
- `map/evidence-expectations.md` — the §2.5 evidence table.
- `map/self-positioning-worksheet.md` — the §2.6 worksheet filled in by the learner.
- `map/worked-example.md` — the §2.7 labelled hypothetical, kept as reference, not template.

## 3. Validation steps

A reviewer runs this six-point check in under 15 minutes.

1. **Both taxonomies exist and are explicit.** Seven title cohorts and seven segments is a target, not a hard rule — a learner who collapses or splits the lists must defend the change in one sentence per changed row.
2. **Cross-map cells are filled or explicitly `—`.** No blank cells. A blank cell is a missing decision; a `—` is a decision.
3. **Evidence expectations are concrete.** "Experience" and "familiarity" are not evidence. A PDD link, a fixture file, an eval harness, a rollback runbook — those are evidence.
4. **Self-positioning worksheet is complete.** Every line has a concrete answer or a `<!-- needs-research: ... -->` pointing at a named source.
5. **Compensation / headcount / hiring-volume claims are either sourced or flagged.** Any number not from a named public source is `<!-- needs-research: ... -->`.
6. **No cohort or segment claims rest on a vendor blog as authority.** Practitioner sources are allowed as leads and must be labelled as such (see mod-110 ex-05's source-triage rubric).

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Cohort taxonomy clarity | Each cohort has a one-line work definition, example titles, and primary evidence. | Cohorts defined by keywords only. |
| Segment taxonomy clarity | Each segment has one-line definition and work-organisation note. | Segments defined by size only. |
| Cross-map completeness | Every cell filled or explicit `—`; cells `*` justified. | Blank cells. |
| Evidence specificity | Evidence is named artefacts (PDD, eval, fixture, runbook). | "Experience with LLMs." |
| Self-positioning honesty | Ruled-out segments are explicit with a reason. | "I'm open to anything." |
| Evidence-gap identification | Each target cell names an explicit evidence gap and where it will close (usually exercise 02). | Target cells with no gap stated. |
| Source discipline | No fabricated numbers; `<!-- needs-research: ... -->` on unverifiable claims; practitioner sources labelled. | Specific unsourced numbers. |
| Standards alignment (where relevant) | C7 and S5 cells cite NIST AI RMF 1.0, NIST AI 600-1 Generative AI Profile, OWASP LLM Top 10, MITRE ATLAS as inputs. | S5 or C7 cells with no standards named. |
| Decoupling cohort from seniority | Seniority is called out as orthogonal; cohort is not conflated with level. | "Senior Prompt Engineer" treated as a cohort. |
| Composability with downstream exercises | Target cells name which exercise(s) will close the evidence gap (02 for portfolio, 03 for lateral paths, 04/05 for interview prep). | Map exists in isolation. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Treating titles as cohorts.** "Prompt Engineer" is a title, not a work definition. A cohort is "shipped-prompt author" (C1); the title is the label the market happens to use this quarter.
- **Collapsing C4 and C5.** Integration and retrieval are different cohorts even when the same person does both in a small team. Keeping them separate means the candidate can articulate which hat they're wearing.
- **Collapsing C1 and C2.** Single-turn shipped prompts and multi-turn agent stacks have different hiring bars. A candidate who conflates them underprepares for C2 interviews.
- **Ranking segments.** "S1 is the best" or "S5 is the most prestigious" is a career-fashion take, not a segment fact. The segments are different, not ranked.
- **Fabricating compensation or headcount numbers.** Comp bands are segment- and geography-specific; hiring-volume claims decay quickly. Any number without a named public source (`levels.fyi` for S1/S2 titles, BLS for cross-industry roles, etc.) must be flagged `<!-- needs-research: ... -->`.
- **Promoting a vendor blog to authority.** Market-trend posts and recruiter essays are leads, not sources. Practitioner sources are useful for cohort examples; they do not establish taxonomy structure or standards.
- **Omitting standards from C7 / S5.** A map where the C7 × S5 cell doesn't mention NIST AI RMF, OWASP LLM Top 10, or MITRE ATLAS is a map whose author hasn't done the C7 × S5 reading. That cell is the one where standards are load-bearing.
- **Filling the worksheet with aspirations instead of evidence.** "I want to be in C2 × S1" is not self-positioning; it is a wish. Self-positioning cites artefacts.
- **Leaving ruled-out segments vague.** "I'm flexible" costs the candidate recruiter credibility. Being explicit that S5 or S7 is ruled-out-for-this-cycle, with a reason, is a stronger signal than open-ended availability.
- **Treating the map as finished.** The market renames jobs every few quarters. The map is re-read at the start of each job search, not written once.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The framework the C7 cohort is expected to read, translate, and enforce — especially at S4 and S5.
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. The generative-AI-specific companion profile C7 × S5 roles read alongside AI RMF 1.0.
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. The authoritative project the C7 cohort translates into prompt-level and system-level controls across segments.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. The broader ML-security project C7 candidates cite alongside the LLM Top 10 when the application covers both classical ML and LLM paths.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. The technique-level catalogue C3 and C7 cohorts cite in red-team findings and fixture metadata.
- Internal: mod-110 ex-01 (PDD template — evidence for C1), mod-110 ex-04 (red-team → fixture — evidence for C3), mod-110 ex-05 (reading ledger — source-triage rubric this map reuses), mod-111 ex-03 (prompt-diff workflow — evidence for C1 rollbacks), mod-111 ex-04 (post-incident review — evidence for C4/C7), this module's ex-02 (portfolio plan that closes evidence gaps identified here), ex-03 (lateral-path decision tree that uses this map as input), ex-04 and ex-05 (mock interviews the map prepares a candidate for).
- Practitioner leads (CONSIDERED, not authority): job-posting corpora the learner samples at the time of the search. Specific URLs are intentionally not pinned here because postings disappear; the learner is expected to sample fresh postings and triage them with mod-110 ex-05's rubric.
