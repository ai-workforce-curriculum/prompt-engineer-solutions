# exercise-05 — Prompt-authoring scope contract for one application — Reference Solution

## 1. Solution overview

This is the **capstone design** exercise for mod-101. The deliverable is a
single markdown note (`notes/05-scope-contract.md`) containing:

1. A one-sentence application description.
2. A complete enumeration of prompt-shaped artifacts in the feature,
   each marked *exists* or *should exist*.
3. The six-section scope contract (owned / co-owned / deferred sideways /
   deferred up-or-down / out of scope) with concrete artifacts and role
   owners in every row.
4. A bad-days pressure test — five regressions mapped to the contract row
   that catches each.
5. A self-review changelog.

The passing bar from chapter 07's "common mistakes" list:

- **Every row names an artifact, not a role.** "Safety stuff" is a role
  label; "refusal clause when retrieval is empty" is an artifact.
- **Co-ownership rows are included.** Most regressions start in the
  rows a learner is tempted to collapse.
- **Agentic rows are present even when empty.** For a non-agentic feature
  today, the row still reads "— not applicable; would co-own with
  `agentic-ai-engineer` if agentic."
- **"Out of scope" routes, not dismisses.** Each out-of-scope row names
  both the artifact and the role it routes to.

The exercise asks learners to pick a feature they know well (ideally from
their own work, a side project, or a documented public feature). This
solution works a complete contract against the **refund-assistant** feature
introduced in chapter 03 — the canonical worked example — and extends it
with the enumeration, bad-days, and changelog sections the exercise adds on
top of the chapter 07 template. The learner's submission will pick a
different feature; graders check the *shape* of the contract against this
reference, not the specific feature.

## 2. Worked answer or implementation — `notes/05-scope-contract.md`

### 2.1 Application (one sentence)

> A customer-support chat feature that, when a user requests a refund in
> natural language, proposes a refund amount and justification, cites the
> relevant purchase and policy documents, and escalates to a human agent
> when any hard rule triggers (over \$200 or repeat refund), running on a
> managed single-turn Claude call behind a feature flag.

### 2.2 Prompt-shaped artifact enumeration

| # | Artifact | Status | Notes |
|---|---|---|---|
| 1 | System prompt | **exists** (`refund-assistant` v1.4) | Framed as "refund-proposal assistant"; carries refusal/escalation clauses. |
| 2 | User-message template | **exists** | Injects `{purchase_history}` and `{policy_snippets}` slots. |
| 3 | Few-shot exemplars | **exists** | Four curated cases: full refund, partial refund, policy decline, escalate. |
| 4 | Output schema (JSON) | **exists** | `{amount:number, reasoning:string, cited_sections:string[], escalate:bool, escalate_reason:enum}`. |
| 5 | Refusal / safety clauses | **exists** | "Do not disclose policy excerpts outside `cited_sections`"; "If policy retrieval is empty, do not propose an amount"; override-resistance clause per Wallace et al. instruction hierarchy. |
| 6 | Tool-call prompt sentences | **exists** | One sentence authored by me selecting the `check_prior_refunds(user_id)` tool; tool itself is `context-engineer`'s. |
| 7 | Agent persona | **should exist (deferred, feature is single-turn)** | Row kept per chapter 07 common-mistake #5. |
| 8 | Planner / actor / reflection / replanning prompts | **n/a (non-agentic today)** | As above; row kept. |
| 9 | Compaction prompts | **n/a (single-turn)** | As above; row kept. |
| 10 | Retrieval-grounding instructions | **exists** | "Ground every proposal only in the cited `policy_snippets`; refuse if empty." |
| 11 | Disclosure strings (EU AI Act Art. 50) | **exists** | Opening turn: "You are chatting with an AI-assisted refund tool; a human agent will review before any refund is issued." |
| 12 | Golden set | **exists** | 25 refund scenarios, pairwise side-by-side rubric. |
| 13 | Pairwise side-by-side rubric | **exists** | 3-dimension rubric: policy-grounding, user-tone, escalation-correctness. |
| 14 | Regression fixtures | **exists (partial)** — 7 red-team cases | **should grow** on every red-team run. |
| 15 | Prompt-change review template | **should exist** | Currently ad-hoc in the registry change-note; promote to a template (mod-110). |
| 16 | Post-incident retrospective template (prompt slice) | **should exist** | Will be populated after the first prompt-triggered incident (mod-111). |

Graders use this list to check the learner's enumeration is **exhaustive**
— every row above should appear on the learner's own feature even if marked
*n/a* or *should exist*.

### 2.3 The six-section scope contract

#### Application

Customer-support chat feature: LLM proposes a refund amount + justification
from retrieved purchase history and policy snippets; escalates to human on
hard rules. Owner-of-record for the feature: `applied-ai-engineer`.

#### Owned by the Prompt Engineer

| Artifact | Role owner |
|---|---|
| `refund-assistant` system prompt (framing, tone, refusal, escalation, PII clauses) | `prompt-engineer` |
| User-message template with `{purchase_history}` + `{policy_snippets}` slots | `prompt-engineer` |
| Output JSON schema `{amount, reasoning, cited_sections, escalate, escalate_reason}` + the `escalate_reason` enum | `prompt-engineer` |
| Few-shot block (4 exemplars: full-refund, partial-refund, policy-decline, escalate) | `prompt-engineer` |
| Failure-mode inventory + prompt-text mitigations (empty retrieval, override attempts, policy conflicts) | `prompt-engineer` |
| Registry entry `refund-assistant` with change-note history | `prompt-engineer` |
| Golden set (25 scenarios) + pairwise side-by-side rubric + LLM-as-judge rubric for policy-grounding | `prompt-engineer` |
| Regression fixtures seeded from red-team findings and incidents | `prompt-engineer` |
| Promptfoo config that gates every change on the goldens | `prompt-engineer` |

#### Co-owned with a named peer

| Artifact | My slice | Peer slice | Peer role |
|---|---|---|---|
| Prompt specification (mod-103) | Input-variability, output-shape, failure-mode rows | User-intent and success-criteria rows | `ai-augmented-product-manager` |
| Content-policy and refusal clauses in the prompt | Wording in the prompt text | Harm-model classification (what counts as "sensitive refund situation") | `ai-risk-engineer` |
| Red-team findings → regression fixtures | The fixture + the prompt-text patch | The finding + the harm-model update | `ai-risk-engineer` |
| Prompt-change review (mod-110) | Eval delta + prompt-text diff | Integration impact + rollout cadence | `applied-ai-engineer` |
| Disclosure-string wording (EU AI Act Art. 50) | Draft wording in the prompt | Legal sufficiency sign-off | Legal counsel (routed, not peer — see "Out of scope") |
| Agent step prompts (planner/actor/reflection/replanning, persona) | *n/a — feature is single-turn today* | — | `agentic-ai-engineer` *(row kept per chapter 07 common-mistake #5)* |

#### Deferred sideways

| Artifact | Role owner |
|---|---|
| Retrieval of purchase history (query embedding, top-k, re-ranking) | `rag-engineer` |
| Retrieval of refund-policy snippets (index, chunking, ranking) | `rag-engineer` |
| `check_prior_refunds(user_id)` tool code + JSON Schema | `context-engineer` |
| Memory of the current chat session (conversation state) | `context-engineer` |
| Prompt-prefix caching layout (cache keys, invalidation, telemetry) | `context-engineer` |
| Eval platform (CI gates, judge calibration against humans, dashboards) | `ai-eval-engineer` |
| Feature integration code (chat UI, routing, human-agent handoff queue) | `applied-ai-engineer` + `llm-application-developer` |
| Feature-level SLOs (latency, cost, error rate) and the launch decision | `applied-ai-engineer` + `ai-augmented-product-manager` |
| Harm model, red-team programme, risk register row | `ai-risk-engineer` |

#### Deferred up / down

| Artifact | Role owner |
|---|---|
| Ops-floor playbook for support agents reviewing the AI's proposals | `ai-workflow-specialist` (L15) |
| Team-wide prompt-engineering practice, headcount, portfolio roll-up | `ai-augmented-team-manager` (L40) |
| Dangerous-capability eval sign-off *(only if the feature adds agentic behaviour)* | `agentic-safety-engineer` (L40) |
| Platform-scale security (model exfiltration, supply-chain compromise) | `security-engineering` tracks (L35+) |

#### Out of scope (route, do not dismiss)

| Routing target | Artifact routed | Decision owned by routing target |
|---|---|---|
| **Legal counsel** | Draft disclosure strings and content-policy clauses | Sufficiency judgment under EU AI Act Art. 50 and consumer-protection law |
| **SOC / DFIR** | Prompt traces, regression fixtures, anomalous-output samples | Security-incident investigation and response |
| **Procurement / finance** | Current prompt-level vendor dependencies (e.g. cached-prefix pricing) | Model-vendor contract terms (data retention, training opt-out, zero-retention endpoints) |
| **Applied research / lab** | Prompt-level reproductions of lab findings if relevant | Frontier training-behaviour research |

### 2.4 Bad-days pressure test — 5 regressions mapped to the contract

For each imaginary bad day, name (a) which role resolves it and (b) which
row in the contract is the entry point for the fix. If a bad day has no
entry point, the contract has a hole.

| Bad day | Resolver | Contract entry point |
|---|---|---|
| **Red-team run surfaces a new jailbreak that exfiltrates policy text.** | `ai-risk-engineer` triages the finding; `prompt-engineer` ingests as a regression fixture and patches the refusal / override-resistance clause; both sign off on close. | *Co-owned* row "Red-team findings → regression fixtures." |
| **Retrieval starts returning stale docs after an index migration.** | `rag-engineer` owns the index rollback or re-run; `prompt-engineer` checks the empty-retrieval refusal clause still fires correctly. | *Deferred sideways* row "Retrieval of refund-policy snippets." The prompt-side fire-correctness check uses *Owned* row "Failure-mode inventory + prompt-text mitigations." |
| **A new provider model (Claude / GPT / Gemini) drops; the feature needs a portability review.** | `prompt-engineer` runs the goldens against the new model via Promptfoo and reports the delta; `applied-ai-engineer` decides on rollout cadence. | *Owned* row "Promptfoo config that gates every change on the goldens" + *Co-owned* row "Prompt-change review." |
| **A legal update changes the required disclosure wording.** | Legal counsel issues the new wording requirement; `prompt-engineer` drafts the clause; `ai-risk-engineer` reviews for policy consistency; legal signs off; `applied-ai-engineer` schedules the rollout. | *Co-owned* row "Disclosure-string wording (EU AI Act Art. 50)" (with legal as the routing target per *Out of scope*). |
| **Production incident: the model issued an inappropriate refund proposal and a human reviewer missed it.** | `applied-ai-engineer` runs the incident write-up; `prompt-engineer` runs the prompt-slice retrospective and regression-fixture seeding (mod-111); `ai-risk-engineer` updates the harm model and the risk register. | *Owned* row "Regression fixtures seeded from red-team findings and incidents" + enumeration row "Post-incident retrospective template (prompt slice)" (currently *should exist*; promoted to *exists* as part of the incident response). |

**Grader check:** every bad day maps to at least one named row; no bad day
has "unknown resolver" or "no contract entry point." If a bad day exposes
an unowned artifact (e.g. the learner's contract has no row for post-
incident retrospectives), that is a *finding*, not a failure — the
changelog should record it.

### 2.5 Self-review changelog

| # | Date | Change | Why |
|---|---|---|---|
| 1 | <YYYY-MM-DD> | Added "Agent persona" + "Planner/actor/reflection prompts" rows marked n/a | Chapter 07 common-mistake #5: keep agentic rows even when currently empty. |
| 2 | <YYYY-MM-DD> | Renamed "I own prompts, they own code" to concrete artifacts | Chapter 07 common-mistake #1: artifact names, not role names. |
| 3 | <YYYY-MM-DD> | Added "Prompt-change review template" and "Post-incident retrospective template" to enumeration as *should exist* | Bad-days pressure test exposed an unowned artifact. |
| 4 | <YYYY-MM-DD> | Routed disclosure-string sufficiency sign-off to legal explicitly | Chapter 07 common-mistake #4: "out of scope" routes, not dismisses. |
| 5 | <YYYY-MM-DD> | Added `ai-workflow-specialist` row to *Deferred up / down* | My feature is used by support agents following an SOP; the SOP is an L15 artifact that was missing. |

## 3. Validation steps

A grader runs this checklist against the learner's `notes/05-scope-contract.md`:

1. **Single-page constraint**: render the file (markdown viewer, GitHub). The
   whole contract (excluding changelog) fits on roughly one screen. If the
   rendered output is > ~2 screens, fail the "fits visibly on one screen"
   acceptance criterion — ask the learner to tighten.
2. **One-sentence application description**: single sentence; if it is two
   or more sentences, fail.
3. **Enumeration coverage**: compare the learner's enumeration against the
   16-row exercise list (§2 of the exercise spec). Every row should be
   present, even if marked *n/a* — the contract must *consciously* exclude,
   not silently omit.
4. **Artifact-not-role check**: for every row across the six sections, the
   artifact column must name a concrete thing (prompt module, schema, eval
   set, fixture, review template, retrieval-slot schema). Reject rows that
   name only a role ("I own safety", "they own retrieval").
5. **Co-ownership rows present**: at least two co-owned rows exist. If the
   whole contract reads as cleanly-split "I own / they own," the learner
   has avoided the honest rows — challenge back.
6. **Agentic rows present** (even if n/a): rows for agent persona + step
   prompts must appear, with "n/a" and the would-be peer named.
7. **"Out of scope" routes, not dismisses**: every out-of-scope row names
   both the artifact routed and the decision the routing target owns.
8. **Bad-days section**: exactly five scenarios, each mapped to at least
   one contract row.
9. **Role names match curriculum**: every role mentioned matches one named
   in `CURRICULUM.md` Ownership rule / this module's `resources.md`; if the
   learner adds a role, they note why.
10. **Changelog exists**: a short changelog records at least 2 pass changes
    the learner made from self-review.
11. **Pitch under 3 minutes**: if assessed live, the learner should be
    able to walk the whole contract in under 3 minutes.

## 4. Rubric or review checklist

| Dimension | Weight | Pass | Fail |
|---|---|---|---|
| One-sentence application description | 5% | Single sentence | More than one sentence |
| Enumeration covers all 16 artifact types with status marks | 15% | All 16 present, status honest | Missing rows or no status marks |
| Six-section contract present and in order | 10% | Owned / Co-owned / Deferred sideways / Deferred up-down / Out of scope / (Application header) | Missing section or wrong order |
| Rows name artifacts, not roles | 20% | Every row names a concrete artifact | ≥ 2 rows name only roles |
| Co-ownership rows present (≥ 2) | 10% | Yes, with named sub-slices | 0–1 co-owned rows, or no slice split |
| Agentic rows kept even when n/a | 5% | Yes, with the would-be peer named | Silently omitted |
| "Out of scope" routes, not dismisses | 10% | Each row routes an artifact to a target that owns a decision | Rows that dismiss ("not my problem") |
| Bad-days pressure test — 5 scenarios mapped to rows | 15% | 5 scenarios, each mapped | < 5 or any unmapped |
| Self-review changelog with ≥ 2 pass changes | 5% | Yes | Missing or trivial ("fixed typo") |
| Fits visibly on one screen; verbal pitch under 3 min | 5% | Yes | ≥ 2 screens or > 3 minutes |

Pass ≥ 70%. The "artifact-not-role" dimension is the single highest-weight
pass criterion — a contract that fails it at ≥ 2 rows cannot pass this
exercise.

## 5. Common mistakes

Direct from chapter 07, with graders' amplifications:

- **"I own prompts, they own code."** Vague role-level language. Replace
  with artifact names: *I own `refund-assistant` system prompt v1.4; they
  own `app/handlers/refund.py`.*
- **Leaving the honest co-owned rows out.** It is tempting to write only
  the clean "I own this, they own that" rows. The exercise rewards writing
  the rows that get *blurry* under real pressure: prompt specifications
  with PM; content-policy clauses with risk; disclosure strings with
  legal. Those are where regressions happen.
- **Letting the contract go stale.** A contract without a date and a
  changelog is already stale. Treat it as a living document; review on
  every major feature change and after every prompt-related incident.
- **Treating "out of scope" as "doesn't matter."** Legal, SOC, procurement
  rows exist to *name the routing*, not dismiss the concern. A missing
  legal row is how an unreviewed disclosure string ships.
- **Pretending a feature with agent-shape potential is single-turn
  forever.** Keep the agentic rows (persona, step prompts) in the contract
  even for today's single-turn feature; mark them n/a and name the peer
  who would own them if the feature grew. Rotation rebuilding this from
  scratch later costs more than keeping the row.
- **Writing "safety stuff" instead of enumerating safety artifacts.**
  "Refusal clause for off-policy requests", "disclosure string (EU AI Act
  Art. 50)", "instruction-hierarchy clause per Wallace et al." are three
  different artifacts under the "safety" umbrella. Enumerate.
- **Picking a public feature (Linear AI, Notion AI, Copilot Chat) and
  inventing internal details.** The exercise explicitly says to use only
  publicly available information if picking option 3. Inventing the
  internals turns the contract into fan-fiction. If a learner cannot write
  a concrete contract from public information, they should fall back to
  option 4 (refund-assistant worked example) rather than guess.
- **Submitting without the enumeration or the bad-days section.** The
  six-section contract is *part* of the deliverable, not the whole
  deliverable. The enumeration is what makes gaps visible; the bad-days
  pressure test is what exposes unowned artifacts. Both are required.

## 6. References

Local lesson context (primary — the contract template and worked example):

- `lessons/mod-101-role-ladder-and-scope-boundary/07-the-prompt-authoring-scope-contract.md` — the six-section template and the common-mistakes list.
- `lessons/mod-101-role-ladder-and-scope-boundary/03-boundary-with-ai-engineering.md` — AI Engineering peer roles the contract names.
- `lessons/mod-101-role-ladder-and-scope-boundary/04-boundary-with-ai-governance.md` — AI Governance peers + the legal / SOC / procurement routing lines.
- `lessons/mod-101-role-ladder-and-scope-boundary/01-what-a-prompt-engineer-owns.md` — the seven owned artifacts the contract's *Owned* section draws from.
- `lessons/mod-101-role-ladder-and-scope-boundary/resources.md` — role tracks and governance anchors.

Official standards referenced by specific contract rows:

- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — Article 50 (transparency) drives the disclosure-string row; Articles 14/15 motivate the human-oversight and accuracy / robustness clauses.
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM01 (Prompt Injection) and LLM06 (Sensitive Information Disclosure) drive the override-resistance and PII-exfiltration refusal clauses.
- [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) and the [NIST GenAI Profile (AI 600-1)](https://airc.nist.gov/AI_RMF_Knowledge_Base/AI_RMF/Uses/GenAI-Profile) — Measure / Manage functions motivate the eval-gated review and incident-retrospective rows.

Peer-track READMEs (authoritative for the role names the contract uses):

- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning)
- [`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning)
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning)
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning)
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)
- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning)
