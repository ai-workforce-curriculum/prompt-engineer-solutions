# exercise-02 — Role scope and deferral contract vs. named peers — Reference Solution

## 1. Solution overview

This is a **design** exercise. The deliverable is a two-file bundle:

- `notes/02-deferral-contract.md` — a table with 13 peer rows + 4 defer-out
  rows; each row names *their primary artifact*, *your primary artifact in the
  shared space*, *what crosses the boundary*, *one concrete example question
  the handoff resolves*, and *two danger lines* (one per direction of
  misread).
- `notes/02-stakeholder-map.md` — an ASCII or hand-drawn diagram with the
  Prompt Engineer in the centre and every peer in a ring, each arrow labelled
  with the artifact that crosses it.

The passing bar is that *every row names an artifact rather than a role* and
that *every arrow on the map is labelled with a noun* (the artifact), not a
verb ("works with", "defers to").

This solution works the full table against chapter 03 (AI Engineering
boundary) and chapter 04 (AI Governance boundary), reproduces a worked
stakeholder map, and provides a rubric the grader can run line-by-line.

## 2. Worked answer or implementation

### 2.1 The deferral-contract table — 13 peer rows

> **Reading order:** the rows below follow the ordering in the exercise. The
> *example question* column is a question that, *before the contract exists*,
> a team member would not know who to ask. After the contract exists, the
> row names the owner.

#### `ai-workflow-specialist` (L15) — AI Workforce family, below

| Column | Value |
|---|---|
| Their primary artifact | A **daily-use playbook** that absorbs a new AI feature into a worker's workflow (triage SOP, review checklist, keyboard shortcuts, "when to trust / when to verify" rules). |
| Your primary artifact in the shared space | The **feature prompt** and its **user-facing release notes** (what the model does, what it refuses, what inputs it expects). |
| What crosses the boundary | A **short feature release note** (one page) + the current registered prompt version ID. |
| Example question resolved | "A user on the ops team asked whether they can paste PII into this feature. Who answers?" → the Prompt Engineer provides the refusal-clause specification; the workflow specialist writes the ops-floor SOP that mirrors it. |
| Danger line — you → them | I changed the refusal wording in the prompt without notifying the workflow specialist; their SOP now tells users a thing that is no longer what the feature does. |
| Danger line — them → you | They built a daily workflow around a prompt version I have since deprecated; the workflow now silently routes against a stale prompt alias. |

#### `ai-augmented-product-manager` (L30, peer) — AI Workforce family

| Column | Value |
|---|---|
| Their primary artifact | A **PRD** for the AI feature — user, problem, success metric, acceptance criteria. |
| Your primary artifact in the shared space | The **prompt specification** (mod-103) — input-variability map, output-shape, failure modes — co-authored against their PRD. |
| What crosses the boundary | A **prompt specification document** linking PRD sections to prompt-artifact rows, plus the eval delta reviewed by the PM on every rollout (mod-105 / mod-106). |
| Example question resolved | "Does this prompt change require a PM signature?" → yes if user-visible behaviour (tone, refusal, scope) changes; no if it's a purely internal rewording with no eval delta. |
| Danger line — you → them | I shipped a prompt change that tightened the refusal wording; a user segment the PM was protecting now gets refused and the PM finds out via a ticket. |
| Danger line — them → you | PM added an acceptance criterion in the PRD after sprint cut-off; the prompt spec is now stale and the eval set no longer gates the criterion. |

#### `ai-augmented-consultant` (L30, peer) — AI Workforce family

| Column | Value |
|---|---|
| Their primary artifact | A **client deliverable** produced with AI assistance (risk summary, benchmark report, decision memo). |
| Your primary artifact in the shared space | A **reusable prompt module** that automates a recurring deliverable the consultant commissioned. |
| What crosses the boundary | A **registered prompt artifact** with a client-visible change log, plus a short **operator readme** for the consultant to run it. |
| Example question resolved | "This prompt worked for client A but not for client B — who tunes it?" → Prompt Engineer owns the tuning + eval delta; consultant owns the client-side framing of the deliverable. |
| Danger line — you → them | I tuned the prompt for client B without re-running the client-A golden set; client A's next report regresses. |
| Danger line — them → you | Consultant shipped the deliverable to a new client without re-registering the prompt; no version trail, no eval ever ran. |

#### `ai-augmented-team-manager` (L40) — AI Workforce family, above

| Column | Value |
|---|---|
| Their primary artifact | **Team-level outcomes** — headcount, hiring, performance, outcomes across a team of ICs. |
| Your primary artifact in the shared space | A **prompt-engineering programme portfolio** — which prompts you own, their current eval state, the backlog, the risk register. |
| What crosses the boundary | A **quarterly prompt-portfolio review**: a one-page roll-up of owned prompts, their eval health, and what you need to deprecate. |
| Example question resolved | "We're staffing a new feature — do we add a Prompt Engineer or stretch the existing one?" → the portfolio review provides the signal; the hiring decision is the manager's. |
| Danger line — you → them | I let the portfolio grow to 40 prompts with no deprecations; the manager cannot justify the headcount from the current workload because the backlog looks slim. |
| Danger line — them → you | Manager reassigned my feature to a new team without transferring ownership of the registered prompts; they rot in the registry with no owner. |

#### `llm-application-developer` (L20) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **application code** that hosts the model call — SDK integration, request assembly, retries, timeouts, token accounting, state persistence, UI. |
| Your primary artifact in the shared space | The **prompt module** that application consumes by ID, plus its **output contract** (the fields the application is entitled to rely on). |
| What crosses the boundary | A **registered prompt module** (name + version + schema) that the application pulls at request time; never prompt text inline in code. |
| Example question resolved | "The model sometimes returns an invalid JSON — who fixes it?" → Prompt Engineer owns the prompt-side clauses that constrain format; application developer owns the retry/repair logic when the prompt fails. |
| Danger line — you → them | I renamed an output field in a prompt revision without bumping the schema major version; the application's parser breaks silently. |
| Danger line — them → you | They wrapped my prompt call in a retry that re-submits the user's message verbatim on 5xx; prompt-injected inputs now hit the model twice. |

#### `context-engineer` (L30, peer-up altitude) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **context envelope** — tools-as-code, retrieval pipeline, memory tiers, cache layout, compaction schedule, context observability. |
| Your primary artifact in the shared space | The **prompt text** that lives inside the envelope — system prompt, user template, tool-selection sentences, output contract. |
| What crosses the boundary | A **prompt design doc** (mod-110) with a per-row prompt-side / envelope-side split (the chapter 03 table). |
| Example question resolved | "The retrieval fallback when the index is empty — is that a prompt refusal or an envelope-level circuit breaker?" → both. Prompt-side refusal wording lives in the prompt; envelope-side early-return lives in the retrieval client. |
| Danger line — you → them | I rewrote the retrieval prompt sentence to be more specific; the retrieval filter now returns empty for a common query pattern and the feature silently degrades. |
| Danger line — them → you | They added a new tool to the catalogue without updating my tool-selection prompt sentence; the model never picks it. |

#### `applied-ai-engineer` (L30, peer) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **shipped feature** end-to-end — PRD acceptance, integration tests, QA, launch, feature-level SLOs. |
| Your primary artifact in the shared space | Each **prompt the feature contains**, each **eval set** gating prompt changes feeding the feature, and the **prompt slice** of post-incident retrospectives. |
| What crosses the boundary | A **prompt-change review** (mod-110) — you present the eval delta; they confirm integration impact and approve the rollout cadence. |
| Example question resolved | "A latency regression lands in the feature after a prompt change — who owns the rollback?" → applied-AI engineer owns the feature-level revert; Prompt Engineer owns re-rolling-forward with a shorter-prompt variant. |
| Danger line — you → them | I rolled out a prompt change that added 400 tokens to the system prompt; feature-level latency breached SLO and nobody paged me. |
| Danger line — them → you | They promoted the staging prompt alias to production without the eval delta; the feature ships a regression the registry did flag. |

#### `ai-eval-engineer` (L30, peer) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **eval platform** — dataset storage, run isolation, caching, CI/CD gates, dashboards, judge calibration against humans, online eval sampling. |
| Your primary artifact in the shared space | The **prompt-centric evals** — golden sets, pairwise side-by-side, regression fixtures, LLM-as-judge rubrics. |
| What crosses the boundary | A **registered eval set** (goldens + rubric + fixtures) attached to a prompt module, plus **calibrated judge prompts** for the quality dimensions the prompt cares about. |
| Example question resolved | "A judge is scoring an answer as 'incorrect' but humans mark it as correct — who diagnoses?" → Prompt Engineer first checks whether the rubric is clear; Eval Engineer checks judge calibration. Both review the prompt-vs-judge traces. |
| Danger line — you → them | I shipped a new eval fixture without signalling it's a blocking gate; the eval platform still treats it as warn-only and a regression ships. |
| Danger line — them → you | They adjusted judge calibration without re-baselining my historical eval scores; my regression alerts fire on noise. |

#### `rag-engineer` (L30, peer) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **retrieval pipeline** — indexing, chunking, embedding, re-ranking, retrieval-side eval (recall, MRR, nDCG). |
| Your primary artifact in the shared space | The **prompt instruction about how to use retrieved context** — citation wording, grounding clauses, refusal when retrieval is empty. |
| What crosses the boundary | A **schema for the retrieval slot** (shape of the chunks, fields present, token budget) + the **prompt-level failure-mode clauses** for stale / off-topic / empty results. |
| Example question resolved | "Retrieval sometimes returns zero docs — does the model answer anyway or refuse?" → Prompt Engineer owns the refusal clause for empty retrieval; RAG engineer owns whether "empty" is possible given the current index. |
| Danger line — you → them | I weakened the refusal clause for empty retrieval; the model now makes things up when the index is cold. |
| Danger line — them → you | They changed the chunking strategy without re-running my prompt's golden set; citations still render but no longer point at the correct section. |

#### `agentic-ai-engineer` (L30, peer) — AI Engineering family

| Column | Value |
|---|---|
| Their primary artifact | The **agent control loop** — planner / actor / tool dispatcher / reflection; max-steps and stopping conditions; agent observability. |
| Your primary artifact in the shared space | Each **per-step prompt** — planner prompt, actor prompt, reflection prompt, replanning prompt; the **persona and refusal clauses** that bind every step; the **scratchpad shape**. |
| What crosses the boundary | A **step-prompt bundle** (one registered prompt module per step) with a written **stop-condition contract** — what the prompt must say vs. what the loop logic must enforce. |
| Example question resolved | "The agent loops forever on an ambiguous task — is that a prompt problem or a loop problem?" → Prompt Engineer owns the "ask for clarification instead of acting" clause; agentic engineer owns the step budget and timeout. |
| Danger line — you → them | I added a "think step by step" instruction to the actor prompt that balloons reasoning tokens; loop latency doubles. |
| Danger line — them → you | They changed the planner → actor message shape without updating the prompt template; the actor reads an unparsed JSON blob. |

#### `fine-tuning-engineer` (L30, peer, ML Engineering family)

| Column | Value |
|---|---|
| Their primary artifact | **SFT / RLHF / DPO training runs** and the resulting weights; training-data curation; training-run evaluation. |
| Your primary artifact in the shared space | The **pre-fine-tune prompt baseline** (what the current prompt can achieve) and the **post-fine-tune prompt** (how the prompt composes with the tuned model). |
| What crosses the boundary | A **"prompt vs. train" decision memo**: a short artifact that records the plateau reached by prompt iteration, the gap to the product bar, and whether the next step is a harder prompt or a training run. |
| Example question resolved | "We've plateaued on a format-adherence metric at 92% — should we try more few-shot or fine-tune?" → the decision memo captures the current prompt baseline and gap; the fine-tuning engineer carries the training decision from there. |
| Danger line — you → them | I escalated to fine-tune without exhausting the prompt-iteration budget; a 2-hour prompt experiment later closes the gap for free. |
| Danger line — them → you | They shipped a fine-tuned model without re-running my pre-tune prompt baseline; a prompt-level regression lands silently. |

#### `ai-risk-engineer` (L25, peer, AI Governance family)

| Column | Value |
|---|---|
| Their primary artifact | The **harm model** + **red-team programme** + **risk register row** for the AI feature; translation of governance anchors (OWASP LLM Top 10, NIST AI RMF, EU AI Act) into organisational obligations. |
| Your primary artifact in the shared space | The **prompt-authoring-surface defence slice** — refusal clauses, instruction-hierarchy wording, PII-echo blocks, injection-resistance clauses, disclosure strings. |
| What crosses the boundary | A **regression fixture** for every red-team finding (red-team run → Prompt Engineer ingests as a fixture → eval gate → prompt-text patch → risk-engineer sign-off on close). |
| Example question resolved | "A new jailbreak was published this morning — who ensures our feature is protected before next deploy?" → Risk engineer owns the triage ("does this threat model apply?"); Prompt Engineer owns the fixture + patch; both sign off on the close. |
| Danger line — you → them | I patched a jailbreak with a prompt-text change but did not log it against the risk register row; the next audit cannot see the mitigation. |
| Danger line — them → you | Risk engineer added a new compliance clause to the feature policy and did not route it through to the prompt refusal wording; the prompt still allows a case the policy now forbids. |

#### `agentic-safety-engineer` (L40, AI Governance family)

| Column | Value |
|---|---|
| Their primary artifact | **Frontier-agent safety depth** — dangerous-capability evals, long-horizon tripwires, multi-turn jailbreak research, agent sign-off for materially expanded capability. |
| Your primary artifact in the shared space | The **agent system prompt and persona stack** (mod-109), including the dangerous-capability refusal clauses and the tripwire wording. |
| What crosses the boundary | An **agent-system-prompt review signature** (they review before ship) + a **dangerous-capability eval set** your agent must pass as a compliance baseline. |
| Example question resolved | "We're giving the agent a new tool that touches a payment API — does this trip a sign-off?" → agentic-safety engineer owns the threshold decision; Prompt Engineer owns the refusal-when-conditions-fail wording. |
| Danger line — you → them | I expanded the persona's allowed-behaviour list without re-requesting an agent-safety review; the agent gains frontier-shape capability unreviewed. |
| Danger line — them → you | Agentic safety published a new tripwire template that I did not translate into the persona stack; the agent's behaviour drifts out of policy without the prompt ever changing. |

### 2.2 Defer-out rows (4)

These four roles are **routed to, not collaborated with**. Each routing line
names the artifact the Prompt Engineer may author and the decision that
belongs to the other party.

| Routing target | Routing sentence |
|---|---|
| **Legal counsel** | Disclosure-string and content-policy wording may be authored by me; the sufficiency judgment ("does this satisfy EU AI Act Article 50?" / "is this refusal language defensible under consumer-protection law?") belongs to legal counsel. I draft; they sign off. |
| **SOC / DFIR** | Prompt traces, regression fixtures, and anomalous-output samples are *signal* I feed into their incident-response process; I do not run the investigation. If a security incident involves model exfiltration or supply-chain compromise, I attach the prompt slice and stop. |
| **Procurement / finance** | Model-provider contract clauses (data retention, training-opt-out, zero-retention endpoints, per-provider volume commits) sit with procurement. I may inform the negotiation with current prompt-level dependencies (e.g. "we rely on cached-prefix pricing from vendor X"); I am not party to the contract. |
| **Applied research / lab** | Frontier training-behaviour research, novel decoding strategies, or RLHF-method questions route to applied research. Prompt-level reproductions of lab findings may land in my fixture set; the lab owns the research programme. |

### 2.3 Stakeholder map (sample — `notes/02-stakeholder-map.md`)

```
                             ┌──────────────────────────────┐
                             │ ai-augmented-team-manager L40│
                             │ (defer up: portfolio review) │
                             └──────────────┬───────────────┘
                                            │ prompt-portfolio review
   ai-workflow-specialist L15               │               ai-augmented-pm L30
   ┌─────────────────────┐                  │               ┌─────────────────────┐
   │  feature playbook   │◀── release note +│ prompt-id    ─│   PRD, success KPI  │
   └──────────┬──────────┘  ──────────────┐ │ ┌──────────── │          ▲           │
              │                           ▼ ▼ ▼             │          │           │
              │                   ┌─────────────────┐       │   prompt-spec +     │
   ai-augmented-consultant L30    │                 │       │   eval delta         │
   ┌─────────────────────┐  ─────▶│  PROMPT         │◀──────│          ▼           │
   │ client deliverable  │ reusable│  ENGINEER      │       └─────────────────────┘
   └─────────────────────┘ prompt │  (you, L30)     │
                           module │                 │ prompt-change review
                                  └──┬────▲─────┬───┘  ┌─────────────────────┐
                                     │    │     │      │ applied-ai-eng L30  │
                                     │    │     ├─────▶│  feature            │
   context-engineer L30               │    │     │      └─────────────────────┘
   ┌─────────────────────┐            │    │     │
   │ context envelope    │◀─ prompt   │    │     │ eval set + rubric
   │ (tools, retrieval,  │   design   │    │     │      ┌─────────────────────┐
   │  memory, cache)     │   doc  ────┘    │     ├─────▶│ ai-eval-eng L30     │
   └─────────────────────┘                 │     │      │ eval platform       │
                                           │     │      └─────────────────────┘
   rag-engineer L30                        │     │
   ┌─────────────────────┐ retrieval-slot  │     │ step-prompt bundle
   │ retrieval pipeline  │◀── schema + ────┘     │      ┌─────────────────────┐
   └─────────────────────┘ empty-retrieval       ├─────▶│ agentic-ai-eng L30  │
                           refusal                │      │ agent loop          │
                                                 │      └─────────────────────┘
   fine-tuning-eng L30                            │
   ┌─────────────────────┐ prompt-vs-train        │ regression fixture
   │ post-training       │◀── decision memo ─────┤      ┌─────────────────────┐
   └─────────────────────┘                        ├─────▶│ ai-risk-eng L25     │
                                                 │      │ red team, harm model│
   llm-application-dev L20                        │      └─────────────────────┘
   ┌─────────────────────┐ registered prompt      │
   │ app code (SDK, UI)  │◀── module + schema ───┤ system-prompt review
   └─────────────────────┘                        │      ┌─────────────────────┐
                                                 └─────▶│ agentic-safety L40  │
                                                        │ frontier-agent      │
                                                        └─────────────────────┘

   Defer OUT (route, not collaborate):
   • legal        — disclosure/policy wording sign-off
   • SOC/DFIR     — incident investigation (feed signal only)
   • procurement  — model-vendor contracts
   • applied res. — frontier research
```

Every arrow in the map is labelled with an **artifact** (the thing that
crosses the boundary), not a verb.

### 2.4 Passing the under-five-minute pitch

A sample walkthrough script the learner should be able to deliver verbally
under 5 minutes:

> "I am the Prompt Engineer, level 30 in the AI Workforce family. I own
> seven artifacts end-to-end: prompt text, input-variability map, output
> contract, failure-mode inventory, version history, eval surface, agent-level
> composition.
>
> One level below me on my own family is the workflow specialist; they take
> my feature release note and write the ops SOP that absorbs it into daily
> work. One level above is the team manager; they consume a quarterly
> portfolio review from me.
>
> At my own level I have four engineering-family peers and two workforce-family
> peers. The hardest line is the context engineer: they own the envelope — tools,
> retrieval, memory, cache, compaction — and I own the string. The handoff is a
> prompt design doc. The applied-AI engineer owns the feature; I own the prompts
> inside it. The eval engineer owns the platform; I own the evals I run on it.
> The RAG engineer owns the retrieval pipeline; I own what the prompt tells
> the model to do with what retrieval returned. The agentic engineer owns the
> loop; I own what the model sees at every step of the loop. The fine-tuning
> engineer owns training; the shared decision is 'prompt harder or train it in'.
>
> One primary governance peer: the risk engineer, level 25. They own the harm
> model and the red-team programme; I own the prompt-authoring-surface defence
> slice. Every red-team finding becomes one of my regression fixtures.
>
> One rarely-routine deeper safety peer: the agentic safety engineer at level
> 40. They review before ship if the agent can do real harm.
>
> Four roles I route to, not work with: legal signs off disclosure wording;
> SOC/DFIR runs incident investigation with my traces as signal; procurement
> negotiates vendor contracts; applied research owns frontier training work.
>
> That is the contract."

Target: 3–4 minutes read aloud.

## 3. Validation steps

1. Open `notes/02-deferral-contract.md`.
2. **Row count check**: 13 peer rows + 4 defer-out rows, each row with every
   column populated. Any blank cell fails.
3. **Artifact-not-role check**: scan the "what crosses the boundary" column.
   Reject any entry that says "collaboration" or names a role; the entry must
   be a concrete artifact (prompt module ID, design doc, eval set, fixture,
   schema, decision memo, review signature).
4. **Two danger lines per row**: one `you → them`, one `them → you`. Both
   directions must be present. A row with only one direction fails.
5. **Stakeholder-map check**: open `notes/02-stakeholder-map.md`. Every arrow
   is labelled with a noun (the artifact). Reject verbs ("collaborates with",
   "defers to"). The Prompt Engineer is at the centre; peers ring the outside.
6. **Pitch timing**: time the learner's verbal walkthrough. Target under
   5 minutes. Above 5 minutes suggests the contract is too verbose.
7. **Danger-line smell test**: each danger line should be a specific,
   plausible regression ("their SOP mirrors deprecated refusal wording"),
   not an abstraction ("miscommunication"). Reject abstractions.

## 4. Rubric or review checklist

| Dimension | Weight | Pass | Fail |
|---|---|---|---|
| Row completeness (13 peers + 4 defer-out) | 20% | All 17 rows present, every column populated | Any row missing or any blank column |
| Artifact names in "crosses the boundary" column | 25% | Every row names a concrete artifact | ≥ 2 rows use a role or a verb |
| Two danger lines per row (both directions) | 15% | Every row has a `you→them` and `them→you` danger line | Any row has only one direction |
| Danger lines are specific, not abstract | 10% | Each line names a specific regression | Hand-waved "miscommunication" lines |
| Defer-out routing is routing, not dismissal | 10% | Each defer-out row names the artifact routed and the decision owned by the other party | Rows that say "legal does legal stuff" |
| Stakeholder map labels every arrow with an artifact | 10% | All arrows carry a noun label | ≥ 2 arrows carry verbs or no label |
| Verbal pitch under 5 minutes | 5% | 3–5 minutes | > 5 minutes |
| Self-identified pending handoff questions | 5% | ≥ 1 row flagged as "least sure, would ask the peer" (from stretch goals) | None flagged |

Pass ≥ 70%.

## 5. Common mistakes

- **Writing "defers to legal" and moving on.** The exercise is explicit: name
  the artifact that routes, not just the role that catches it. A valid
  legal row names the disclosure-string wording and says who signs off.
- **Collapsing `context-engineer` and `rag-engineer` into one row.** The
  chapter 03 content distinguishes them: context engineer owns the full
  envelope (tools, memory, cache, compaction) and RAG engineer owns retrieval
  specifically. If the retrieval pipeline is one artifact and the envelope is
  the aggregation, the contract has two separate rows.
- **Treating `agentic-safety-engineer` as the same as `ai-risk-engineer`.**
  These are separate rows in the exercise spec. Risk engineer is routine and
  level 25; agentic safety is non-routine and level 40 (mandatory only when
  the agent gains frontier-shape capability).
- **Danger lines written from only one direction.** A real handoff can be
  misread in both directions. "I rewrote their retrieval sentence" and "they
  added a new tool without updating my sentence" are both regressions.
- **Making the stakeholder-map arrows verbs.** "Prompt Engineer *works with*
  context engineer" is not a contract. "Prompt Engineer sends *prompt design
  doc* to context engineer" is.
- **Omitting the `ai-augmented-consultant` and `ai-workflow-specialist` rows
  because they feel less "engineering."** Both are canonical peers in the AI
  Workforce family; the contract is incomplete without them.
- **Including the Prompt Engineer in their own row.** The contract is
  against named peers. The map has you in the centre; you do not need a
  row for yourself.
- **Pitching for > 5 minutes.** If the verbal walkthrough runs long, the
  contract is too verbose. Edit *down* — cut adjectives from the
  "what crosses" column until the pitch fits.

## 6. References

Primary — local lesson chapters (the content these rows are drawn from):

- `lessons/mod-101-role-ladder-and-scope-boundary/02-ladder-position-in-the-ai-workforce-family.md` (workforce-family peers)
- `lessons/mod-101-role-ladder-and-scope-boundary/03-boundary-with-ai-engineering.md` (engineering-family peers)
- `lessons/mod-101-role-ladder-and-scope-boundary/04-boundary-with-ai-governance.md` (governance peers + defer-out routing)
- `lessons/mod-101-role-ladder-and-scope-boundary/resources.md` (the full list of linked peer tracks)

Peer-track READMEs cited in the rows above (publicly linked from `resources.md`):

- [`ai-workflow-specialist-learning`](https://github.com/ai-workforce-curriculum/ai-workflow-specialist-learning)
- [`ai-augmented-product-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning)
- [`ai-augmented-consultant-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-consultant-learning)
- [`ai-augmented-team-manager-learning`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning)
- [`llm-application-developer-learning`](https://github.com/ai-engineering-curriculum/llm-application-developer-learning)
- [`context-engineer-learning`](https://github.com/ai-engineering-curriculum/context-engineer-learning)
- [`applied-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning)
- [`ai-eval-engineer-learning`](https://github.com/ai-engineering-curriculum/ai-eval-engineer-learning)
- [`rag-engineer-learning`](https://github.com/ai-engineering-curriculum/rag-engineer-learning)
- [`agentic-ai-engineer-learning`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning)
- [`fine-tuning-engineer-learning`](https://github.com/ml-engineering-curriculum/fine-tuning-engineer-learning)
- [`ai-risk-engineer-learning`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning)
- [`agentic-safety-engineer-learning`](https://github.com/ai-governance-curriculum/agentic-safety-engineer-learning)

Official standards referenced by the governance rows:

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI RMF 1.0](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
- [EU AI Act (Regulation 2024/1689)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — Articles 4, 14, 15, 50
