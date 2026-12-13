# Exercise 05 — ReAct Scratchpad and Self-Refine Authoring

## 1. Solution overview

Goal: author two prompt scaffolds that sit at the boundary of "prompt" and "agent" and show how each handles its failure modes: (A) a **ReAct** loop with a scratchpad that interleaves Thought / Action / Observation and a strict stop rule; (B) a **Self-Refine** loop where the model critiques and revises its own output under an explicit stop rule. The learner is not building an agent framework — they are writing the prompts a framework will host.

This solution delivers:

- a **ReAct template** with the trace grammar, an allowed-tool list, an error-contract for tool failures, and the stop rule;
- a **Self-Refine template** with the critic schema, the revise schema, the delta contract, and the stop rule;
- **worked traces** on a shared "research a company's refund policy" task so the two scaffolds can be compared on the same input;
- a **rubric** that grades the *prompt text*, the *stop rules*, and the *failure-mode handling* — not the final answer quality.

Scope boundary: the exercise is prompt authoring, not framework integration. The learner writes the scaffolds, names the host-side responsibilities (tool execution, trace storage, loop control), and stops. Full agent infra is in module 109.

## 2. Implementation — Worked answer

### 2.1 Shared task

> Given a company name, return the refund policy's maximum refund window in days, with the source URL. Return `{"days": <int|null>, "source": <url|null>, "reason": <string>}`. If the policy is not findable, days=null, source=null, reason explains why.

This task is chosen because (a) it benefits from tool use (the policy is on a website), (b) it has an auditable ground truth (the URL), and (c) it fits a one-page trace.

### 2.2 Variant A — ReAct template

Design decisions encoded in the template:

1. **Trace grammar is strict.** Each step is exactly `Thought: … / Action: tool_name(args_json) / Observation: …`. A deviation is a parse error, not a judgment call.
2. **Tool list is closed and typed.** The model may call `search(query: string)` and `fetch(url: string)` only. Any other action name is rejected by the host and the host emits an `Observation: ERROR: unknown tool` so the loop stays well-formed.
3. **Stop conditions are explicit.** The model emits `Final:` with a JSON object matching the task schema. Alternatively the host stops after `MAX_STEPS=8` or on `MAX_SECONDS=30`, injects a final observation, and asks the model to emit `Final:` based only on what is already in the trace.
4. **Tool errors are first-class.** Host returns `Observation: ERROR: <code> <msg>`, and the template instructs the model to treat errors as information, not retry-until-success.
5. **Scratchpad is never shown to the end user.** The template is explicit: the scratchpad is for control flow and audit only.

Template (verbatim):

```
SYSTEM:
You are a research agent. You interact with the world ONLY through the tools
in the <tools> section. Your output follows the <trace_grammar> strictly.
You stop when (a) you emit a Final: block, or (b) the host sends
"Observation: BUDGET_EXHAUSTED".

<tools>
  search(query: string)  -> returns top-5 result titles+snippets+urls
  fetch(url: string)     -> returns plaintext of the page (truncated to 8kB)
</tools>

<trace_grammar>
  Each step is exactly three lines:
    Thought: <one sentence of reasoning>
    Action: <tool_name>(<json args>)
    Observation: <returned by host; you never write this>
  After an Observation you may either take another step or emit:
    Final: <JSON matching the schema below>
</trace_grammar>

<output_schema>
  {"days": <int|null>, "source": <url|null>, "reason": <string>}
</output_schema>

<rules>
  1. Do not call tools other than those in <tools>. Unknown tool calls will
     return "Observation: ERROR: unknown tool".
  2. On any error observation, treat it as information. Do not retry the
     same action more than twice in a row.
  3. When "Observation: BUDGET_EXHAUSTED" arrives, emit Final: using only
     the information already in the trace. If nothing is grounded, emit
     days=null, source=null, reason="budget exhausted before policy found".
  4. source MUST be a URL you actually fetched (visible in an earlier
     Observation). Do not cite a URL you only saw in search snippets.
</rules>

USER:
Company: <<COMPANY_NAME>>
```

Example compact trace (one path, three steps):

```
Thought: Start with a search for the refund policy page.
Action: search({"query": "ExampleCo refund policy max days"})
Observation: [{"title":"Refund Policy","url":"https://exampleco.com/returns", ...}, ...]

Thought: Fetch the top result and look for the refund window.
Action: fetch({"url": "https://exampleco.com/returns"})
Observation: "... You may request a refund within 30 days of purchase ..."

Thought: 30 days, URL confirmed, emit Final.
Final: {"days": 30, "source": "https://exampleco.com/returns",
        "reason": "page states 'within 30 days of purchase'"}
```

Host-side responsibilities the learner must list in the write-up (so the reviewer knows the prompt is not expected to carry them):

- Enforce the trace grammar on every step; on parse failure, return `Observation: ERROR: PARSE: <message>` and continue.
- Enforce `MAX_STEPS` and `MAX_SECONDS`; inject `Observation: BUDGET_EXHAUSTED` exactly once when exceeded.
- Enforce the closed tool list; return `Observation: ERROR: unknown tool` for anything else.
- Persist the trace for audit (required by the governance anchors in §2.5).

### 2.3 Variant B — Self-Refine template

Design decisions encoded in the template:

1. **Three named stages: produce → critique → revise.** Each stage has its own prompt and its own JSON schema.
2. **Critic has a closed defect set.** Free-form "this could be better" critiques destabilise the loop. The critic must mark defects from an enumerated list.
3. **Revise is scoped by the critique.** The revise stage edits only the fields the critic flagged, and emits a diff description so a reviewer can see what moved.
4. **Stop rule is explicit.** Stop when the critic returns `defects: []`, or when `MAX_ITERATIONS=3` is reached, whichever comes first. No "until the model says it's done" without a hard cap.
5. **Convergence check.** If the critic flags the same defect in two consecutive rounds, the host stops and routes to human review. Infinite self-correction is a known failure mode.

Produce prompt (Stage 1):

```
SYSTEM: You draft refund-policy summaries.
Return only:
  {"days": <int|null>, "source": <url|null>, "reason": <string>}
USER: Company: <<COMPANY_NAME>>
Source material (plaintext): <<FETCHED_PAGE>>
```

Critic prompt (Stage 2):

```
SYSTEM: You are a strict reviewer. Inspect the DRAFT against the SOURCE.
Return only:
  {"defects": [ {"code": <enum>, "field": <"days"|"source"|"reason">,
                 "evidence": <string quoted from source or draft>} ],
   "ok": <bool>}
Allowed defect codes:
  NOT_IN_SOURCE          - draft claim not present in source
  WRONG_FIELD_TYPE       - field value fails schema
  UNSUPPORTED_SOURCE_URL - source URL not mentioned anywhere in the fetched text
  OVERCONFIDENT_NULL     - source clearly states the value but draft said null
  OVERCONFIDENT_VALUE    - source is ambiguous but draft gave a hard value
"ok" MUST be true iff defects is empty.
USER: DRAFT: <<DRAFT_JSON>>
      SOURCE: <<FETCHED_PAGE>>
```

Revise prompt (Stage 3):

```
SYSTEM: Apply the critique to the draft. Edit only the fields named in
the defects list. Return:
  {"draft": <new JSON matching the schema>,
   "diff": <one-sentence description of what changed>}
USER: DRAFT: <<DRAFT_JSON>>
      DEFECTS: <<DEFECTS_JSON>>
      SOURCE: <<FETCHED_PAGE>>
```

Host-side responsibilities (named in the write-up):

- Enforce `MAX_ITERATIONS=3`.
- Deduplicate the defect set across rounds; if a defect code+field repeats, stop and route to review.
- Store every (draft, defects, revised, diff) tuple for audit.

### 2.4 ReAct vs. Self-Refine — when to reach for each

| Signal | Reach for ReAct | Reach for Self-Refine |
|---|---|---|
| The missing information lives outside the model (web, DB, codebase). | ✔ | — |
| The task is "produce the right shape of output under constraints", source material is already in-context. | — | ✔ |
| Audit requirement names *actions taken*. | ✔ (trace is an action log) | — |
| Audit requirement names *quality controls applied*. | — | ✔ (critic log) |
| Latency budget is tight (one network round trip). | avoid | avoid (both loop) |
| Reviewer-visible second-pass quality control is mandated (e.g., compliance). | — | ✔ |

A learner may compose both (ReAct to gather, Self-Refine to tighten the final JSON). That composition is called out but not required by this exercise.

### 2.5 Governance anchors

- **NIST AI RMF** — ReAct traces and Self-Refine logs are *measurement artefacts* (the *Measure* function). Both scaffolds must persist their intermediate output; a scaffold with no stored trace is effectively unmeasurable.
- **OWASP ML Top 10** — ReAct's tool loop is directly exposed to ML01 Input Manipulation via the content returned by `fetch`. The template's rule "treat errors as information, do not retry" is a mitigation. Self-Refine is exposed to a subtler failure: the critic can be tricked into stamping a poisoned draft as `ok: true` if the source material contains an injected instruction.
- **MITRE ATLAS** — Prompt injection against a ReAct agent maps to ATLAS *AI Model Access* and *Execution* tactics. The template's closed tool list and typed args are the defensive controls.

### 2.6 Delivered artefacts

- `variant-a/react_template.txt`, `variant-a/example_trace.md`, `variant-a/host_responsibilities.md`
- `variant-b/produce.txt`, `variant-b/critic.txt`, `variant-b/revise.txt`, `variant-b/example_run.md`
- `report.md`: when-to-use table, chosen variant (or composition) for a learner-owned task, named stop rules, named failure modes.

## 3. Validation steps

1. **Grammar strictness (A).** Reviewer attempts a parse of the example trace with a tiny regex; any line that does not match `Thought|Action|Observation|Final` is a defect.
2. **Closed tool list (A).** Reviewer greps the template; the tool list must be verbatim and host-enforced.
3. **Stop-rule explicitness (A, B).** Reviewer finds the two stop paths (self-stop and host-stop) and confirms what the model does when the host-stop fires.
4. **Closed defect set (B).** Reviewer confirms the critic's output schema enumerates defect codes; free-form critiques are rejected.
5. **Revise scope (B).** Reviewer confirms the revise prompt limits edits to flagged fields and emits a one-sentence diff.
6. **Convergence guard (B).** Reviewer confirms the write-up names the "same defect two rounds in a row ⇒ route to review" rule.
7. **Trace persistence (A, B).** Reviewer confirms the write-up names *where* the trace lives after the call ends.
8. **Injection section.** Reviewer confirms the write-up names at least one prompt-injection path per variant and the control that mitigates it.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Trace grammar (A) | Three-line step grammar, parseable by regex. | Free-form "thought:" lines or markdown headers inside the loop. |
| Tool closure (A) | Tools named, args typed, unknown tools returned as ERROR. | "The model may call any helpful tool." |
| Stop rules (A, B) | Self-stop and host-stop both named; graceful behaviour on host-stop. | "The loop ends when the model is done." |
| Critic schema (B) | Closed defect enum; `ok` tied to `defects` empty. | Free-form string critique. |
| Revise scope (B) | Edits only flagged fields; emits a diff sentence. | Full rewrite every round. |
| Convergence guard (B) | Same-defect-twice ⇒ human routing, named. | No guard; `MAX_ITERATIONS` is the only backstop. |
| Governance anchoring | ≥ 1 anchor named per variant (NIST / OWASP / ATLAS). | None cited. |
| Threats to validity | Names ≥ 1 injection path per variant. | None named. |

Grading: seven of eight pass = accept. Six = revise. Five or fewer = reject.

## 5. Common mistakes

- **Letting the model name new tools.** "If no tool fits, invent one" is how agents call fictional APIs. The tool list is closed.
- **No host-stop.** A ReAct loop with only a self-stop runs until the model emits `Final:` — or until budget drains silently.
- **Free-form critic.** Without an enumerated defect set, the critic gets more verbose each round and the revise stage starts introducing new errors.
- **Revise rewrites everything.** If revise is not scoped to flagged fields, each round is essentially a fresh draft, and convergence is accidental.
- **Trusting the critic's `ok: true`.** The critic can be manipulated by content in the source material. Do not promote a draft solely on `ok: true`; the governance control is persisting the trace and routing on repeated defects.
- **Treating the scratchpad as user-facing output.** The ReAct scratchpad is control-flow text. Showing it to end users exposes intermediate reasoning that was never meant to be surface-quality.
- **Retry-until-success on tool errors.** The template's "do not retry more than twice" rule exists because without it, a flaky tool creates a runaway loop.
- **Skipping host-side responsibilities in the write-up.** The reviewer must be able to tell what the prompt expects the framework to do. A prompt that silently relies on unstated host behaviour is unreproducible.

## 6. References

- Schulhoff, S. et al. *The Prompt Report: A Systematic Survey of Prompting Techniques*. arXiv:2406.06608. §Self-Criticism (Self-Refine) and §Agents (ReAct) sections.
- Yao, S. et al. *ReAct: Synergizing Reasoning and Acting in Language Models*. arXiv:2210.03629. Original ReAct paper.
- Madaan, A. et al. *Self-Refine: Iterative Refinement with Self-Feedback*. arXiv:2303.17651. Original Self-Refine paper.
- NIST. *AI Risk Management Framework (AI RMF 1.0)*. <https://www.nist.gov/itl/ai-risk-management-framework>. *Measure* function underwrites trace persistence; *Manage* function underwrites stop rules and human routing.
- OWASP. *Machine Learning Security Top 10*. <https://owasp.org/www-project-machine-learning-security-top-10/>. Input-manipulation surface for ReAct's `fetch` tool; critic-manipulation surface for Self-Refine.
- MITRE. *ATLAS*. <https://atlas.mitre.org/>. Adversary tactic mapping for ReAct's tool loop and Self-Refine's critic.
