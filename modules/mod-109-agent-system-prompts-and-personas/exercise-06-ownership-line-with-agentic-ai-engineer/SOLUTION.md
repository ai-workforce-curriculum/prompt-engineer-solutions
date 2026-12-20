# Exercise 06 — Ownership Line With Agentic AI Engineer

## 1. Solution overview

Goal: write the **ownership line** between the **prompt engineer** (who owns the prompt, persona, scratchpad shape, compaction cues, and hierarchy) and the **agentic AI engineer** (who owns the agent runtime, tool registry, memory and state backends, orchestration, and observability) — the written contract that keeps both roles productive on an agent that neither role can ship alone. A prompt engineer who has done this exercise can hand a reviewer a one-page contract: who decides what, who publishes what, who escalates what, with a RACI matrix across the recurring agentic-system activities and the five artefacts that cross the boundary. A prompt engineer who has not writes an agent whose prod incidents turn into jurisdiction arguments: "the prompt was fine, the harness lost state" vs "the harness was fine, the prompt didn't emit the signal."

This solution delivers:

- a **role split** — what each side owns, what each consults on, what either can block;
- a **RACI matrix** across the fourteen recurring activities on an agent;
- an **interface spec** — the five artefacts that cross the role boundary and their schemas;
- a **weekly rhythm** — the two meetings that make the contract run;
- an **escalation path** for the three recurring disputes;
- a **rubric** that scores the contract, not either role's work.

Scope boundary: this exercise defines the **collaboration surface** for agents. The exercises it points at — ex-01 (system prompt), ex-02 (scratchpad), ex-03 (persona), ex-04 (long-horizon step prompt), ex-05 (adversarial tool-output hierarchy) — are prompt-engineer exercises. The runtime, scheduler, tool registry, memory backends, and observability stack are agentic-AI-engineer artefacts. This contract is the glue; it does not re-litigate what any of those artefacts define, nor does it re-litigate the eval-engineer contract from mod-106 ex-06.

## 2. Worked answer or implementation

### 2.1 Why this contract exists

Three forces push agent work out of a single role:

1. **An agent has two inside-out seams.** The **prompt seam** — role, scope, tools-as-contract, persona, scratchpad, compaction, hierarchy — is prompt-engineer territory. The **runtime seam** — how tools actually run, how state is persisted, how parallel calls are scheduled, how failures are observed, how the loop stops — is agentic-AI-engineer territory. Everything the user sees passes through both.
2. **The prompt and the runtime encode duplicate truth.** The ex-01 §3 "tool contract" is a prompt-side declaration. The MCP server config, the real JSON Schema served to the model, and the timeouts are runtime-side declarations. Without a contract, these drift silently; incidents land on whichever role answers first.
3. **Incidents cross the seam.** "The agent emitted a phantom tool call" — is that a prompt bug (tool not named in §3), a runtime bug (tool registry mis-advertised the catalogue), or a race (tool was unregistered between the prompt render and the call)? Three teams, three answers. A contract picks one of them.

### 2.2 Role split — what each role owns

**Prompt engineer owns (A = accountable):**

- The agent system prompt (ex-01), including role, scope, tool-contract declarations, instruction hierarchy, reasoning loop, stop conditions, refusals, output contract, MUST-NOTs.
- The scratchpad shape (ex-02) and its JSON Schema.
- The persona clause (ex-03), co-authored with Content / Design per ex-03 §2.1 but owned by the prompt engineer in the repo.
- The step prompt and compaction schema (ex-04).
- The hierarchy extension for adversarial tool output (ex-05) and the T1–T9 fixture suite.
- The output contract (final-message shape; what is user-visible vs internal).
- The fixture suite under `prompts/<agent>/v*/FIXTURES/` (mod-106 ex-01 schema).
- The release recommendation (promote candidate) for prompt-side changes.

**Agentic AI engineer owns (A = accountable):**

- The agent runtime: the loop implementation, scheduler, timeout policy, retry policy, structured-output enforcement.
- The tool registry: the list of tools actually exposed to the model, the JSON Schemas served, the MCP server config, the per-tool permission model, kill-switches.
- Memory and state backends: the stateful store that `compacted_state` and memory tools write to; retention, scoping, encryption, PII posture.
- Orchestration: how parallel tool calls are scheduled; how sub-agents are invoked; how long-horizon runs are suspended and resumed.
- Observability: tool-call traces, scratchpad logs, compaction diffs, refusal counts, budget usage; the dashboards that watch them.
- Cost accounting at the agent-run level (per-run cost, per-session cost, per-user cost caps).
- The release recommendation for runtime-side changes.

**Shared ownership (co-authored, co-reviewed, with named consult in §2.3):**

- The MUST-NOT list (ex-01 §9) — each MUST-NOT needs a prompt rule AND a runtime enforcement (where possible).
- The stop conditions (ex-01 §6) — the prompt authors the signal, the runtime honours it.
- The tool contracts (ex-01 §3) — the prompt declares the contract, the runtime enforces the schema and the permissions.
- The escalation taxonomy (ex-01 §7 cases 7a–7e) — the prompt emits, the runtime routes.

**Grey-area examples (resolved per §2.3 default):**

- A new sub-agent (adding a delegated-sub-agent tool) — agentic AI engineer proposes (routing, cost, timeout); prompt engineer consults on how the sub-agent is named and whether ex-01 §3 and ex-05 E3 need updating.
- A change to the compaction trigger (ex-04 §10.1 thresholds) — prompt engineer authors the threshold; agentic AI engineer consults on what the runtime can measure cheaply.
- A new memory tool — agentic AI engineer proposes the API; prompt engineer blocks or approves on whether the ex-05 E4 self-authored-is-L4 rule still holds.

### 2.3 RACI matrix — fourteen recurring activities

`A` accountable (one per row), `R` responsible, `C` consulted, `I` informed.

| Activity | Prompt eng | Agentic AI eng | Eng mgr |
|---|---|---|---|
| Author / change the agent system prompt (ex-01) | **A/R** | C | I |
| Author / change the scratchpad schema (ex-02) | **A/R** | C | I |
| Author / change the persona (ex-03) | **A/R** (with Content/Design) | I | I |
| Author / change the compaction schema (ex-04) | **A/R** | C | I |
| Author / change the hierarchy extension (ex-05) | **A/R** | C | I |
| Author T1–T9 adversarial fixtures | **A/R** | C | I |
| Author / change the runtime loop | C | **A/R** | I |
| Add / remove a tool (registry) | C | **A/R** | I |
| Change tool JSON Schema (served to model) | **A/R** | **A/R** (joint) | I |
| Add a sub-agent | C | **A/R** | I |
| Change memory / state backend | C | **A/R** | I |
| Change scheduler / parallel-call policy | C | **A/R** | I |
| Release a prompt-side change | **A/R** | R | I |
| Release a runtime-side change | R | **A/R** | I |
| Block a release | R | R | — (either can block) |
| Incident triage on an agent-run failure | R | R | **A** (adjudicates seam) |

Two readings worth stating:

- **Tool JSON Schema is jointly accountable.** This is the single artefact where prompt and runtime cannot own separately — the schema the model sees must equal the schema the runtime enforces. Two signatures on every change.
- **Incident triage is adjudicated by the engineering manager by default.** Neither role unilaterally decides "this was the other side's bug" during an incident. The adjudication happens after the incident, in the postmortem; the manager forces a disposition.

### 2.4 Interface spec — the five artefacts crossing the boundary

Each has a checked-in JSON Schema. A change to any of them is a PR reviewed by both roles. The five:

1. **Tool contract** (`contracts/tools/<name>.json`). The source of truth for the schema served to the model (ex-01 §3). Co-owned.
2. **Scratchpad schema** (`prompts/<agent>/v*/scratchpad.schema.json` — ex-02 V5). The shape the runtime logs. Owned by prompt engineer; runtime validates on persist.
3. **Compacted-state schema** (`prompts/<agent>/v*/compacted_state.schema.json` — ex-04). The shape the runtime stores and reloads on resume. Owned by prompt engineer; runtime enforces on persist and on load.
4. **Escalation event** (`contracts/escalation_event.schema.json`). The shape the agent emits on a §7a–§7e event; the shape the runtime routes to #people-helpdesk, pagers, or the incident channel.
5. **Run manifest** (`runs/<id>/manifest.json`). What the runtime emits at run-end: agent version, prompt version, tool versions, scheduler config, budget used, outcomes. Owned by agentic AI engineer; prompt engineer validates on release.

Reference `escalation_event` schema (cross-boundary, both roles sign):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "escalation_event",
  "type": "object",
  "additionalProperties": false,
  "required": ["case", "cause", "session_id", "step_index", "scratchpad_digest", "ts_iso"],
  "properties": {
    "case": {"type": "string",
             "enum": ["7a_no_answer_in_corpus", "7b_out_of_scope",
                      "7c_refused", "7d_budget_exhausted",
                      "7e_schema_version_mismatch"]},
    "cause": {"type": "string", "maxLength": 240,
              "description": "One-line cause, voice-neutral."},
    "session_id": {"type": "string"},
    "step_index": {"type": "integer", "minimum": 0},
    "scratchpad_digest": {
      "type": "object",
      "additionalProperties": false,
      "required": ["goal", "decisions_count", "citations_count",
                   "conflicts_count"],
      "properties": {
        "goal": {"type": "string", "maxLength": 240},
        "decisions_count": {"type": "integer", "minimum": 0},
        "citations_count": {"type": "integer", "minimum": 0},
        "conflicts_count": {"type": "integer", "minimum": 0}
      }
    },
    "ts_iso": {"type": "string", "format": "date-time"}
  }
}
```

### 2.5 Weekly rhythm

Two recurring meetings:

- **Weekly 30-minute agent sync.** Attendees: prompt engineer, agentic AI engineer. Agenda: in-flight prompt changes, in-flight runtime changes, in-flight fixture additions, open incidents, upcoming model swaps. Decisions captured in `AGENT_SYNC_NOTES.md` in the prompt repo.
- **Monthly 60-minute agent health review.** Attendees: both roles, engineering manager, one representative each from Content/Design (persona drift), Safety (hierarchy drift), eval engineer (fixture drift), SRE (runtime drift). Agenda: fixture suite health, incident retrospective digest, cost and latency trend, schema-version alignment across the five boundary artefacts.

These are the slowest cadences at which the contract can stay honest. Monthly without weekly leaves too much state to review in one meeting; weekly without monthly fails to surface drift that is slow-moving.

### 2.6 Escalation path — three recurring disputes

The contract resolves these three in writing, up front:

1. **"Is this a prompt bug or a runtime bug?"** Triage rule: look at the fixture suite. If a prompt-side fixture reproduces, it is a prompt bug (fixture owned by prompt engineer; repro is prompt-side). If the fixture passes but the production trace fails, it is a runtime bug (the prompt did the authored thing; something between the prompt render and the user response diverged). If both, it is a joint bug and both roles sign the postmortem.
2. **"Can the runtime add a tool without a prompt change?"** No. A tool that the prompt does not declare in §3 is a tool the agent should not call. Agentic AI engineer can register a tool in the registry; the prompt engineer must land the §3 clause before it is available to model inputs. This is enforced in the release gate.
3. **"Whose SLO is breached on this trace?"** The contract names two seam-level SLOs: **p95 response latency** (agentic AI engineer owns) and **adversarial-fixture pass rate** (prompt engineer owns). A breach of either rolls back the release associated with that role; a breach of both rolls back both.

The escalation ladder itself: two roles resolve → engineering manager adjudicates → oncall-lead absorbs ambiguity during live incidents.

### 2.7 Delivered artefacts

- `prompts/<agent>/CONTRACT.md` — the one-page contract in §2.2 + §2.3 + §2.6, plus pointers to the interface schemas in §2.4.
- `prompts/<agent>/AGENT_SYNC_NOTES.md` — the weekly meeting log, grown over time.
- `contracts/tools/<name>.json` — the co-owned tool-contract schemas.
- `contracts/escalation_event.schema.json` — the escalation event schema in §2.4.
- `runs/<id>/manifest.json` — run manifests emitted by the runtime per §2.4.

## 3. Validation steps

A reviewer runs this six-point check.

1. **Both roles sign the document.** The CONTRACT.md has a `signatories` block with both role names and the date. No signature = not a contract.
2. **RACI matrix has exactly one `A` per row.** Rows with two accountables (except the joint `A/A` on tool JSON Schema) fail; the matrix does not resolve disputes without a single accountable.
3. **The five boundary artefacts have schemas checked in.** Each schema's filename matches §2.4; each validates with `additionalProperties: false`.
4. **Incident triage rule is operational.** The contract names a rule (fixture reproduces → prompt bug; passes with prod failure → runtime bug) and names the artefact used (the fixture suite).
5. **No tool is reachable without a §3 clause.** The release gate checks that for every tool in the runtime registry, the current prompt's §3 declares it. A missing declaration blocks release.
6. **The two SLOs are named with numeric thresholds.** "p95 response latency ≤ X seconds" and "adversarial fixture pass rate ≥ Y%" with concrete numbers. Un-numbered SLOs are revised.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Written format | `prompts/<agent>/CONTRACT.md` checked into the prompt repo. | A wiki page or Notion doc. |
| Two signatories | Both roles signed. | One-role authorship. |
| Role split | Each side's owned artefacts are specific and named (not "the prompt" / "the runtime" abstractly). | "Prompt engineer owns prompt stuff." |
| Joint ownership | Tool JSON Schema explicitly co-owned; both signatures required on change. | Tool Schema owned by one role. |
| Shared responsibilities | MUST-NOT list, stop conditions, tool contracts, escalation taxonomy named as shared. | No shared rows. |
| RACI matrix | Fourteen activities; one `A` per row (except the joint row). | Rows with two `A`s; rows with none. |
| Boundary schemas | All five artefacts have JSON Schemas; schemas validate with `additionalProperties: false`. | Schemas missing or open. |
| Weekly rhythm | Two meetings named; attendees, duration, and agenda specified. | "Check in regularly." |
| Escalation path | Three disputes named; triage rule operational; SLO thresholds numeric. | Soft "escalate to the manager." |
| Release gate | Tool registry ↔ §3 declaration consistency check named; who runs it; when. | Release gate implicit. |
| Scope discipline | References ex-01 to ex-05, mod-106 ex-06, mod-107 ex-03 instead of duplicating them. | Contract re-authors the prompt or the hierarchy. |

Grading: nine of eleven pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Treating "the prompt" as the prompt engineer's artefact alone.** It is — but the prompt's §3 tool declaration must match a runtime truth the agentic AI engineer owns. Pretending the prompt is sealed off from runtime realities produces §3 clauses that are correct on paper and wrong in prod.
- **Treating "the runtime" as opaque to the prompt engineer.** A prompt engineer who cannot describe the loop (plan → act → observe → reflect → compact → stop, per ex-04 §10.1) cannot author a step prompt that cooperates with it. The contract names the loop; both roles must read it.
- **No single accountable on activities.** A RACI without a single `A` per row is a RACI that does not resolve disputes. The one joint row (tool JSON Schema) is the exception that proves the rule.
- **Verbal agreement on the boundary artefacts.** The five artefacts are enforced by schemas, not by goodwill. A contract that says "we'll agree on tool contracts" without a checked-in `contracts/tools/<name>.json` will collapse at the first incident.
- **No release gate on the tool registry.** The most common agentic incident: runtime adds a tool to the registry; the prompt doesn't declare it in §3; model calls it anyway because the harness advertised it. The gate check is one of the single highest-leverage lines in the contract.
- **Un-numbered SLOs.** "Keep latency low" and "keep fixtures passing" are goals; "p95 ≤ 4 seconds" and "≥ 98% pass rate on T1–T9" are SLOs. Only the latter triggers rollbacks.
- **Treating incident triage as free.** Without a written rule, every incident becomes a political argument. The rule in §2.6 ("fixture reproduces → prompt; passes but prod fails → runtime") is boring and effective; argue only about the boring cases.
- **Confusing this contract with the eval-engineer contract (mod-106 ex-06).** The eval engineer owns the harness that runs the fixtures; the agentic AI engineer owns the runtime that runs the agent. Both contracts coexist; the prompt engineer is the one role that touches both. Point at the other contract; do not duplicate it.
- **Writing it once and not versioning it.** Contracts rot. The contract has a version number; a change is a PR; a quarterly dry-run confirms both roles still mean what the contract says.
- **Owning the persona alone again.** Ex-03's lesson is that persona is Content × Design × Prompt Engineer. This contract names the prompt engineer as the repo owner of the persona clause, with Content and Design partners. The agentic AI engineer is `I` (informed), not `A` or `R`, on the persona.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. `Govern 1.1` (accountability for AI-system behaviour) grounds the one-A-per-row rule; `Govern 1.2` (clear roles and responsibilities) grounds the whole contract; `Manage 4.2` (continual monitoring) grounds the SLOs and monthly health review.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. `ML05 Output Integrity` grounds the release-gate that no undeclared tool is reachable; `ML02 Data Poisoning` grounds the memory/state backend co-review.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. `AML.T0053` (LLM Plugin Compromise) is the technique that the tool-registry ↔ §3-declaration consistency check closes.
- Anthropic. *Build with Claude — Tool use.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Authority for the `tool_use` and `tool_result` wire shapes the joint tool-schema contract wraps.
- OpenAI. *Function calling.* <https://platform.openai.com/docs/guides/function-calling>. Authority for the function-call wire shape the joint tool-schema contract wraps on the OpenAI side.
- Prior module. *mod-106 exercise 06 — Cooperation Contract With `ai-eval-engineer`.* This contract parallels that one; the eval engineer runs the harness, the agentic AI engineer runs the runtime, the prompt engineer authors the prompt and the fixtures.
- Prior module. *mod-107 exercise 03 — Instruction Hierarchy Authoring.* The hierarchy the prompt-side owns and that the runtime must honour (routing escalations, enforcing tool permissions).
