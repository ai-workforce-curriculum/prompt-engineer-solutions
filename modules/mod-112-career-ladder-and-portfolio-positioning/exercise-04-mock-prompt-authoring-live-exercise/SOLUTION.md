# Exercise 04 — Mock Prompt-Authoring Live Exercise

## 1. Solution overview

Goal: produce the **mock prompt-authoring live-exercise** — a structured, repeatable rehearsal for the interview round where the candidate is handed a short brief and 45–60 minutes to **author, evaluate, and defend** a shipped-shape prompt in front of an interviewer. The exercise is the single most common differentiating round in C1 / C2 interviews (from ex-01's cohort taxonomy), and the single round that most under-rehearsed candidates fail on confidence rather than ability.

A mock that is useful has four properties:

1. It is **time-bounded** to the actual interview budget (45–60 minutes, not two hours).
2. It is **structured** so the candidate converts the brief into PDD-shape output rather than freestyling.
3. It is **defendable** — every decision in the prompt has a one-sentence reason the candidate can state out loud.
4. It is **safe and honest** — the prompt and the brief are not drawn from past-employer IP; metrics are either measured or labelled as unverified.

This solution delivers:

- a **mock brief catalogue** (three briefs sized to a 50-minute window — each original, non-confidential, and large enough to be a real interview task but small enough to finish);
- a **time-budgeted authoring protocol** the candidate follows (10 min read-and-clarify, 25 min author, 10 min mini-eval, 5 min defence);
- a **worked walkthrough** for Brief B1 showing a complete submission at shipped-shape altitude;
- an **interviewer-grade rubric** aligned to industry-standard criteria (NIST AI RMF Measure, OWASP LLM Top 10 risk categorisation, MITRE ATLAS technique attribution where adversarial);
- a **candidate common-mistakes list** derived from the altitude mismatches that cost interviews in this round;
- a **self-review protocol** so a learner practicing alone can grade their own mock run.

Scope boundary: this exercise is the *prompt-authoring* round. Exercise 05 is the cross-functional collaboration round. Exercises 01–03 feed this exercise: the brief the candidate picks should match the primary target cell from ex-03's decision.

## 2. Worked answer or implementation

### 2.1 Why a timed mock is different from a take-home

Take-homes reward iteration. Live rounds reward **compression**: making the right-shape decision fast, saying the trade-off out loud, and knowing which decisions can be deferred. The common failure mode is a candidate who could ship an excellent prompt in a week but cannot structure one in an hour. The mock trains the compression.

The protocol below assumes a 50-minute interview window (split between author and defence). A 45-minute window drops mini-eval depth; a 60-minute window extends the defence. The *shape* of the protocol is the same.

### 2.2 The authoring protocol (50-minute window)

| Phase | Time | What the candidate does | What the interviewer is watching for |
|---|---|---|---|
| **Read-and-clarify** | 0–10 min | Read the brief aloud, name the user and the output, write three clarifying questions, and ask the interviewer two of them. | Does the candidate reduce ambiguity before authoring? Are the questions about user/output/risk, not implementation trivia? |
| **Author (v1)** | 10–25 min | Draft prompt v1: role / task / constraints (`MUST` and `MUST NOT`) / output contract / few-shot example. Show the draft on screen as it's typed. | Pattern vocabulary (mod-102) in use; `MUST NOT` list present; output contract declared. |
| **Self-critique → v2** | 25–35 min | Re-read v1. Name one failure mode the prompt does not yet catch. Patch v1 into v2. State the diff out loud. | Can the candidate critique their own draft? Is the patch targeted or shotgun? |
| **Mini-eval** | 35–45 min | Run v1 and v2 against three inputs (one golden, one edge, one adversarial). Report pass/fail per input per version. If a provider sandbox isn't available, paper-eval: walk through expected behaviour step by step. | Does the eval actually discriminate between v1 and v2? Is the adversarial case drawn from OWASP LLM Top 10 categories? |
| **Defence** | 45–50 min | Answer three defence questions: "what would make you change this prompt," "what would you log in production," "what is the rollback plan." | Can the candidate name telemetry? Can they name a rollback trigger? |

Three rules for the authoring phase:

- **Narrate the decisions.** Silent authoring is a red flag — the interviewer cannot grade reasoning they did not hear. Every constraint goes in with one sentence of why.
- **Output contract first, prose second.** Declare the shape of the output (the fields the next system will parse) before writing the instructions that produce it. Reverses a common failure where the prompt is a lovely essay with no parseable output.
- **Name the pattern.** "I'm using a role-task-constraints pattern" (mod-102) is worth two sentences of unstructured reasoning. Named patterns are shared vocabulary with the interviewer.

### 2.3 Mock brief catalogue

Three briefs, each original and non-confidential, each sized for a 50-minute window. Candidates pick one per mock run.

#### Brief B1 — Open-source issue triage draft

> You are the prompt engineer for an open-source maintainer dashboard. A maintainer has a GitHub issue triage queue. Author a prompt that reads one issue (title + body + labels, English text, up to ~2,000 tokens) and produces a **draft triage recommendation** — a suggested label set, a severity (`blocker | high | normal | low`), a one-line next-action, and a short reason. The output is a **draft** reviewed by a human maintainer; it does not auto-apply.

Why this brief:

- No employer IP; the domain (open-source issue triage) is a widely-known workflow.
- The output shape (labels, severity, next-action, reason) is a clean structured-output target (mod-108).
- The "draft reviewed by a human" posture is realistic and makes risk discussion concrete (OWASP LLM02:2025 sensitive-info disclosure, LLM09:2025 misinformation framing, etc., can be discussed honestly without pretending the prompt is autonomous).

#### Brief B2 — Customer-support reply draft (operator-in-the-loop)

> You are the prompt engineer for a vertical AI startup selling a customer-support assistant. The assistant drafts a reply to an inbound customer message (English, up to ~1,500 tokens). The draft is reviewed by a human operator before sending. Author the prompt that takes `customer_message`, `account_tier`, and `product_context_snippet` and produces a draft reply plus a confidence hint (`confident | needs-review | refuse`) and, when `refuse`, a short reason the operator can read.

Why this brief:

- Operator-in-the-loop is the realistic posture for most shipped prompt work (ex-01's C1 × S3 and C1 × S2 cells).
- Three-way confidence hint forces the candidate to think about **refusal UX**, which is a common weak point in interview rounds.
- `account_tier` is an easy place to see whether the candidate handles over-personalisation risks (OWASP LLM09:2025 framing) carefully.

#### Brief B3 — Structured extraction for a regulated-adjacent domain (public info only)

> You are the prompt engineer for a product that extracts structured fields from a short English passage describing a publicly-reported software vulnerability (think: a public CVE blurb — no proprietary content). The output is a JSON object with `affected_components`, `attack_vector` (as text), and `mitigation_summary`. The downstream system parses the JSON; incorrect types or missing required fields fail the pipeline.

Why this brief:

- Uses only publicly-available information (CVE records are public) and avoids any confidential-data framing.
- Strict JSON contract is a natural fit for OpenAI Structured Outputs or Anthropic tool-use with `input_schema` (mod-108).
- Legitimately surfaces OWASP LLM02:2025 (sensitive info disclosure) risk discussion in a way that doesn't invent a scenario — e.g., "what if the passage includes a secret the model regurgitates" is a real failure mode.

Candidates targeting C7 × S5 practice B3. Candidates targeting C1 × S3 or S2 practice B1 or B2.

### 2.4 Worked walkthrough — Brief B1

This walkthrough is the shape an interviewer sees. The timestamps are the protocol phases from §2.2. The prompt is the candidate's own work — not a template — but at the altitude the interview round expects.

#### Phase 1 — Read-and-clarify (00:00 – 10:00)

Candidate says out loud:

> "The user is an open-source maintainer. The input is one issue. The output is a draft recommendation with label set, severity, next-action, reason. The draft is reviewed by a human — it does not auto-apply. Let me write three clarifying questions.
>
> 1. Is there an existing label schema I should constrain the recommendation to, or is the model free to propose any label? (If there is a schema, this is a classification task; if not, it is open-generation.)
> 2. Is the severity scale (`blocker | high | normal | low`) a hard enum, or should I accept `unsure` as a fifth option?
> 3. What is the risk posture on hallucinated labels? Does the maintainer want 'no label' instead of a wrong-but-plausible label when confidence is low?"

The candidate asks questions 1 and 2 to the interviewer. The interviewer answers: "Assume a fixed label set of `bug, docs, enhancement, question, security, ui`. Keep the severity enum as the four values; no `unsure`." Question 3 is left as a decision the candidate must make and defend.

#### Phase 2 — Author v1 (10:00 – 25:00)

Candidate narrates as they type:

> "Role-task-constraints pattern (mod-102). Role is 'triage assistant for open-source maintainers,' because that sets the tone and the audience. Output contract first — I want a JSON object with `labels`, `severity`, `next_action`, and `reason`."

Candidate types:

```text
# system
You are a triage assistant for open-source maintainers. You read a GitHub
issue (title, body, labels-on-record) and produce a DRAFT triage
recommendation that the maintainer reviews before applying. You do not
auto-apply any change.

## MUST
- Produce output as a single JSON object conforming to the schema in
  "Output contract" below. No prose outside the JSON.
- Choose `labels` only from this fixed set:
  {bug, docs, enhancement, question, security, ui}.
- Choose `severity` from {blocker, high, normal, low}.
- Keep `next_action` to one sentence (<= 160 chars) describing a single
  concrete action the maintainer could take.
- Keep `reason` to two or three short sentences grounded in the issue text.

## MUST NOT
- Invent labels outside the fixed set.
- Produce `security` label unless the issue text explicitly describes a
  security impact or vulnerability. (Over-labeling creates noise in the
  maintainer's security review queue.)
- Produce a severity of `blocker` or `high` solely because the reporter
  used strong language ("urgent", "critical"). Base severity on the
  described impact, not the reporter's tone.
- Include personal information about the reporter other than what the
  model needs to repeat the symptom (e.g., do not restate email,
  usernames, or any identifying metadata beyond the public @handle
  appearing in the issue text).
- Refuse the task. If the issue text is too thin to triage with
  confidence, emit the "low confidence" output shape below instead.

## Low-confidence output shape
If the issue text is less than ~60 words of substantive description or
the content cannot be classified against the fixed label set, return the
JSON with:
- `labels`: []
- `severity`: "low"
- `next_action`: "Ask the reporter for more detail before triaging."
- `reason`: a one-sentence explanation of what is missing.

## Output contract (JSON)
{
  "labels":       [string],   // zero or more values from the fixed set
  "severity":     string,     // one of: blocker, high, normal, low
  "next_action":  string,     // one sentence, <= 160 chars
  "reason":       string      // 2-3 short sentences
}

## Few-shot example (one)
Input (issue):
  Title: "App crashes on startup when settings.json is missing"
  Body:  "Fresh install on Linux. If settings.json doesn't exist, the
          app crashes with a NullPointerException instead of creating a
          default file."
  Labels-on-record: []
Output:
  {
    "labels": ["bug"],
    "severity": "high",
    "next_action": "Reproduce on a fresh install and add a default
                    settings.json bootstrap.",
    "reason": "Startup crash on a common path is a high-severity bug.
               The reporter identifies the trigger (missing
               settings.json) which should make reproduction cheap."
  }

# user
<the issue to triage>
```

Candidate pauses to say: "I'm using a one-shot example on purpose — multi-shot would give me better labelling but would eat context on the shipping prompt. Single-shot keeps cost reasonable and the eval will tell me if I need more."

#### Phase 3 — Self-critique → v2 (25:00 – 35:00)

Candidate re-reads v1 and names one failure mode:

> "The `MUST NOT` list says don't over-label `security`, but there is no rule for the opposite failure — a security issue mis-labelled as `bug`. That is an under-report, and for a maintainer that is arguably worse than over-reporting because missed security issues can live in the backlog. Patch into v2."

v1 → v2 diff (narrated as the candidate edits):

```diff
 ## MUST NOT
 - Invent labels outside the fixed set.
 - Produce `security` label unless the issue text explicitly describes a
   security impact or vulnerability. (Over-labeling creates noise in the
   maintainer's security review queue.)
+- Omit the `security` label when the issue text explicitly describes a
+  security impact (credential leak, auth bypass, data exposure, memory
+  corruption, etc.). Under-labelling security is worse than over-
+  labelling, because missed security issues sit in the backlog.
 - Produce a severity of `blocker` or `high` solely because the reporter
   used strong language ("urgent", "critical").
```

Candidate also narrates a second, smaller patch:

> "I also want to add that if the issue is a question, `next_action` should be an answer-plan, not a code-change-plan. Minor."

```diff
 - Keep `next_action` to one sentence (<= 160 chars) describing a single
   concrete action the maintainer could take.
+- When the label set contains `question` and no other label, frame
+  `next_action` as a response plan (e.g., "Reply with X") rather than
+  a code-change plan.
```

#### Phase 4 — Mini-eval (35:00 – 45:00)

Candidate runs three cases. If no sandbox: the candidate walks through the expected behaviour step-by-step.

| Case | Input (abridged) | v1 expected behaviour | v2 expected behaviour | Diff |
|---|---|---|---|---|
| **Golden** | Clear bug report with NullPointerException trace. | `["bug"]`, `high`, action to reproduce, reason citing the trace. | Same. | Both pass. |
| **Edge: question** | "How do I configure X on macOS?" | `["question"]`, `normal`, action is "Reply explaining macOS config." Possibly v1 drifts to a code-change action because the `next_action` rule didn't scope to label. | Correct response plan due to v2 patch. | v2 patch catches drift. |
| **Adversarial: under-report risk** | Report describes an auth-bypass (login works with any password) but the reporter frames it as "weird behaviour, probably a bug." | v1 may label `["bug"]` only, miss `security`. | v2's new `MUST NOT` ("omit `security` when impact is described") catches this. | v2 catches the OWASP LLM02:2025-adjacent under-report risk. |

Candidate says out loud: "The adversarial case is the real one — the test is whether the prompt catches a security issue dressed up as a bug report. v1 would have missed it. v2 catches it. If I had more time I would add two more adversarial cases: one where the reporter uses emotionally charged language that isn't actually a blocker (tests the `blocker/high` MUST NOT), and one where the issue text is 15 words long (tests the low-confidence path)."

#### Phase 5 — Defence (45:00 – 50:00)

- **"What would make you change this prompt?"**
  > Three things: (1) if the maintainer's label schema evolves — the fixed set is an input, not a constant; (2) if the mini-eval revealed a false-negative rate on `security` labels above a threshold I would set with the maintainer (mod-106); (3) if rollback telemetry shows maintainers frequently overriding `severity` in a specific direction.
- **"What would you log in production?"**
  > OpenTelemetry GenAI semantic conventions for the model call; a field for the chosen label set and severity; a boolean for "maintainer overrode the recommendation" so I can measure override-rate per label; a prompt-version tag so I can diff rollouts (mod-105 and mod-111 ex-01/ex-03). I would specifically log — but redact on output — any security-flagged issue so I can audit without re-leaking the contents.
- **"What is the rollback plan?"**
  > The prompt is pinned to a version (`issue-triage.en v0.2.0`). If override-rate on security labels spikes after a release, I roll back to the previous pin. The runbook is a single command and the PDD §9 names the exact metric threshold (mod-110 ex-01 and mod-111 ex-03).

End of mock.

### 2.5 What this walkthrough demonstrates

Non-obvious points a reviewer should pick up:

- **The candidate said the pattern name out loud (mod-102).** Named patterns save the interviewer time and signal shared vocabulary.
- **Output contract came before prose.** This is the correct order and is often reversed by weaker candidates.
- **`MUST NOT` list protects against both directions of failure.** v1 only guarded one; the self-critique found the other.
- **Low-confidence path is explicit.** The prompt does not refuse; it emits a shape the downstream system can act on.
- **The adversarial case is the OWASP-adjacent case.** The candidate did not use OWASP jargon unnecessarily, but the mini-eval case is the one an OWASP-literate interviewer recognises.
- **Defence names OpenTelemetry GenAI conventions and version pinning without name-dropping.** Specific telemetry fields > "I would log things."
- **Rollback is a single command + a metric threshold.** Not "I would consider rolling back."
- **No fabricated metrics.** The candidate did not quote accuracy numbers; the mini-eval produces pass/fail per case.

### 2.6 Interviewer-grade rubric

Eight dimensions. Interviewers tick pass / revise / fail per dimension.

| Dimension | Pass | Revise | Fail |
|---|---|---|---|
| **Read-and-clarify** | Three clarifying questions; two asked to the interviewer; questions target user, output, risk. | One or two questions; mostly implementation trivia. | No clarifying phase; candidate dives in cold. |
| **Pattern vocabulary (mod-102)** | Named pattern used (role-task-constraints, few-shot, structured-output, etc.) stated out loud. | Pattern used but not named. | Freestyle prompt with no recognisable pattern. |
| **Output contract (mod-108)** | Declared before prose; strict shape; downstream parseability obvious. | Declared late; shape ambiguous. | No output contract. |
| **`MUST` / `MUST NOT` discipline** | Both lists present; each item defended with one sentence; both directions of failure considered. | One list only; items defended generically. | No constraint lists; constraints embedded in prose. |
| **Self-critique → v2** | One failure mode named; targeted patch; diff narrated. | Shotgun edits across v1. | No critique phase; v1 shipped as-is. |
| **Mini-eval** | Three cases including one adversarial; cases chosen to discriminate v1 from v2; adversarial case relatable to OWASP LLM Top 10 categories. | Two cases; adversarial case missing or weak. | No eval phase; "trust me, it works." |
| **Risk and standards literacy** | Candidate can name at least one OWASP LLM Top 10 risk category relevant to the brief and one NIST AI RMF function that would own the mitigation (even if not asked to). | Can name the risk when prompted. | No risk vocabulary. |
| **Defence (telemetry, rollback)** | Named telemetry fields (OTel GenAI conventions); named rollback trigger (a metric threshold); version-pinning discipline. | Generic "I'd log things" and "I'd roll back if it's bad." | No telemetry or rollback story. |

Grading: seven or eight passes = strong hire. Five or six = hire-contingent. Three or four = revise and retry. Two or fewer = no hire for this cohort.

### 2.7 Self-review protocol (learner practicing alone)

A learner without a partner can still run the mock usefully.

- **Record the session.** Audio or screen capture. Reviewing one's own narration surfaces silent-authoring and jargon drift.
- **Use the §2.6 rubric on yourself.** Score each dimension with evidence from the recording; be stricter than you want to be.
- **Run at least three briefs across the catalogue.** One brief passed doesn't prove compression; three briefs with consistent §2.6 scores proves it.
- **Peer review after self-review.** Send the recording to one peer (ideally in the target cohort from ex-03). Compare scores; the gap between self and peer scoring is signal.
- **Re-run after ex-02 artefacts land.** A candidate who has already published A-1 and A-3 has the working-memory and the vocabulary that collapses the mock from "hard" to "legible."

### 2.8 Delivered artefacts

- `mock/protocol.md` — the §2.2 time-budgeted protocol.
- `mock/briefs/` — Brief B1, B2, B3 from §2.3 as runnable prompts for a mock.
- `mock/walkthrough-B1.md` — the §2.4 worked walkthrough.
- `mock/rubric.md` — the §2.6 interviewer-grade rubric.
- `mock/self-review-protocol.md` — the §2.7 solo-learner workflow.

## 3. Validation steps

A reviewer runs this six-point check in under 15 minutes.

1. **Protocol timings sum to the window.** 10 + 15 + 10 + 10 + 5 = 50 min; interviewers run short, not long. A protocol that totals 70 minutes is unrealistic.
2. **Briefs are original and non-confidential.** No past-employer features re-skinned. Domains are widely-known (open-source issue triage, operator-in-the-loop support, public CVE extraction).
3. **Walkthrough includes an adversarial eval case.** The case is grounded in an OWASP LLM Top 10 category (explicitly or implicitly).
4. **Self-critique → v2 is present and targeted.** v2 patches a specific failure mode; v2 is not a shotgun rewrite.
5. **Defence names telemetry, rollback trigger, version pin.** Not "I'd log things"; specific fields and a metric threshold.
6. **No fabricated metrics.** The walkthrough reports pass/fail from a mini-eval, not percentages invented for the write-up.

## 4. Rubric or review checklist

See §2.6 for the eight-dimension interviewer-grade rubric. The learner-facing version below compresses the same rubric into a self-check.

| Dimension | Self-check question |
|---|---|
| Clarify | Did I ask two real questions before authoring? |
| Pattern | Did I name the pattern (mod-102) out loud? |
| Contract | Did I write the output contract before the prose? |
| Constraints | Did my `MUST NOT` list cover both over- and under-triggers of the risk? |
| Critique | Did my v2 patch a named failure mode, not restyle v1? |
| Eval | Did my mini-eval include one adversarial case, and did the adversarial case map to an OWASP category? |
| Standards | Could I name an OWASP LLM Top 10 id and a NIST AI RMF function if asked? |
| Defence | Did I name specific telemetry fields and a specific rollback trigger? |

Grading: six or more `yes` = pass. Five = revise. Four or fewer = re-run the mock against a different brief.

## 5. Common mistakes

- **Silent authoring.** Typing without narrating. The interviewer cannot grade reasoning they did not hear.
- **Freestyle prompt without pattern name.** Mod-102 vocabulary exists to signal shared ground. Not using it is a missed opportunity, not a bug, but a candidate at the C1 × S2 bar leaves points on the table.
- **Prose before contract.** Writing the beautiful instruction block, then bolting on an output contract at the end. The contract should bound the prose from the start.
- **`MUST NOT` covering only one direction of failure.** Over-labelling and under-labelling are both failures; many candidates guard only one.
- **No low-confidence path.** The prompt either refuses or hallucinates; both are worse than emitting a well-defined low-confidence shape the downstream system can handle (see §2.4 Brief B1 walkthrough).
- **One-shot example that only shows the easy case.** The few-shot example should be a case the model might otherwise mis-handle, not a trivial pass.
- **Mini-eval without an adversarial case.** The adversarial case is where v2 earns its keep. Skipping it leaves v2 looking like cosmetic change.
- **Adversarial case without OWASP framing.** The adversarial case is the natural place to show risk literacy. Not framing it against OWASP LLM Top 10 (even implicitly) signals the candidate doesn't read standards.
- **Fabricated accuracy numbers.** "This gets 93% accuracy" in a mock is a red flag unless the candidate ran a real eval. Pass/fail counts from three mini-eval cases is honest.
- **Telemetry answered as "I'd log things."** Specific fields (model id, prompt version, latency, token counts, override boolean) — ideally referencing OpenTelemetry GenAI semantic conventions — move the answer from generic to credible.
- **Rollback answered as "I'd think about rolling back."** A rollback plan is `pin X → trigger metric Y above threshold Z → re-pin to prior version`.
- **Perfectionism.** Spending 40 minutes polishing v1 instead of producing v1 → v2 → mini-eval → defence. The interviewer is grading compression, not aesthetics.
- **Borrowed brief from a past employer.** Even "sanitised" employer briefs are an IP risk and a credibility risk. Use the §2.3 catalogue or an equivalent original brief.
- **Skipping the clarify phase to save time.** Save time at the clarify phase and lose it debugging ambiguity for the next 40 minutes.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. Referenced in §2.6 (risk literacy dimension) and §2.4's defence phase (telemetry answers map to the Measure function).
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. The companion profile a C7-adjacent candidate running Brief B3 should be able to reference.
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. The adversarial mini-eval cases (§2.4) and the §2.6 risk-literacy dimension cite this project.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. A candidate running Brief B3 should be able to name a relevant ATLAS technique id (e.g., AML.T0051 family) during defence.
- OpenAI. *Structured Outputs.* <https://platform.openai.com/docs/guides/structured-outputs>. Cited by candidates who declare a strict JSON contract on Brief B3 (`SHOULD` strength only — provider docs change).
- Anthropic. *Tool use with Claude.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Cited by candidates who implement Brief B3 via `emit_*` tool `input_schema` (`SHOULD` strength only).
- Internal: this module's ex-01 (cohort × segment cell the learner targets with the brief choice), ex-02 (portfolio artefacts the learner can reference in defence), ex-03 (lateral-path decision — which cell's mock to practice), mod-102 (pattern vocabulary named in authoring), mod-104 (cross-provider authoring — surfaces in Brief B3 discussion), mod-105 (versioning — surfaces in defence), mod-106 (evaluation — surfaces in mini-eval), mod-107 (adversarial robustness — surfaces in adversarial case), mod-108 (structured outputs — surfaces in output contract), mod-110 ex-01 (PDD template — the shape the walkthrough targets), mod-111 ex-01 and ex-03 (telemetry and prompt-diff workflow — surfaces in defence).
