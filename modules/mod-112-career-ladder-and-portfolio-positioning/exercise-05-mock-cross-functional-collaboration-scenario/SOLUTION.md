# Exercise 05 — Mock Cross-Functional Collaboration Scenario

## 1. Solution overview

Goal: produce the **mock cross-functional collaboration scenario** — a structured, repeatable rehearsal for the interview round where the candidate is dropped into a role-play with a Product Manager, an Applied-AI engineer, a Context Engineer, and/or an AI Risk Engineer and asked to drive a prompted-feature conversation to a signed decision in 45–60 minutes. This round is where C1 / C2 / C7 candidates win or lose on *altitude* and *decision-rights discipline* — can the candidate hold the prompt-engineer altitude (what / how, mod-102 patterns, PDD shape) without trying to do the PM's job, the Applied-AI's job, or the Risk engineer's job? Can they drive to a decision without either rubber-stamping the PM or stonewalling them?

A mock that is useful has four properties:

1. It is **scenario-bounded** — one concrete feature, one concrete blocker, one or two role-play partners.
2. It is **outcome-bounded** — the scenario ends with a signed decision (not "we'll follow up offline").
3. It is **altitude-explicit** — the candidate narrates which decisions they're deferring to the PM, which to Applied-AI, and which they own.
4. It is **standards-literate** — when risk comes up, the candidate names OWASP LLM Top 10 / MITRE ATLAS / NIST AI RMF without over-citing, and knows which decisions depend on which standard.

This solution delivers:

- a **mock scenario catalogue** (three scenarios covering the common cross-functional pairings) with named role-play partners, scripted inputs, and a scripted blocker;
- a **meeting protocol** (opening, surfacing, decision-rights, drive-to-sign, closeout) with time budgets;
- a **worked walkthrough** of Scenario S1 (a prompt-engineer × AI-augmented PM kickoff disagreement over refusal UX) demonstrating what "altitude discipline" looks like in practice;
- an **interviewer-grade rubric** aligned to the decision-rights grid from mod-110 ex-02 and the risk framings from OWASP, MITRE ATLAS, and NIST AI RMF;
- a **self-review protocol** so a learner practicing alone (or practicing with one partner playing one role at a time) can grade their own run.

Scope boundary: this exercise is the *cross-functional* round. Exercise 04 is the prompt-authoring round. Exercises 01–03 feed this exercise: the scenario the candidate picks should match the primary target cell from ex-03.

## 2. Worked answer or implementation

### 2.1 Why this round is different from the authoring round

The authoring round (ex-04) tests whether the candidate can *produce* a shipped-shape prompt. The cross-functional round tests whether the candidate can *operate* inside the team that would ship it. Three realities this round surfaces:

- **Prompt engineers over-step most often on PM questions and risk questions.** Candidates rewrite the PRD out loud (over-stepping PM) or declare an acceptable residual risk by fiat (over-stepping Risk). Both are instant credibility losses.
- **Prompt engineers under-step most often on their own `MUST NOT` list.** Candidates defer the `MUST NOT` list to the PM "because it's a product decision." It isn't — mod-110 ex-02's decision-rights grid lists `MUST NOT` as a *joint* decision, proposed by the prompt engineer.
- **Freezing on disagreement is indistinguishable from capitulation.** Interviewers watch what the candidate does when the PM pushes back on an output contract. A candidate who freezes, caves, or starts arguing are three different failure modes; the pass state is "proposes a time-boxed decision, names the fallback, and moves on."

### 2.2 The meeting protocol (50-minute window)

| Phase | Time | What the candidate does | What the interviewer is watching for |
|---|---|---|---|
| **Opening** | 0–5 min | Restate the meeting's objective, the input artefacts each party brought, and the exit criterion (what has to be true to end the meeting). | Does the candidate name an exit criterion out loud? |
| **Surfacing** | 5–15 min | Ask the three to five questions needed to make the next decision. Ask the PM for user/success-metric/refusal-posture; ask Applied-AI for integration constraints; ask Risk for the OWASP/ATLAS triage already done. | Are the questions bounded by altitude? Do they match the partner's actual decision rights? |
| **Decision-rights check** | 15–25 min | Name what the candidate decides, what the partner decides, and what is joint. If a decision is miscategorised (e.g., PM asking the candidate to pick the model), redirect without blame. | Can the candidate reroute a decision without a political hit? |
| **Drive-to-sign** | 25–45 min | Propose a decision with a named trade-off; accept the counter-proposal or defend. Record the decision as `DECIDED: ...` or `DEFER: ... until ...`. | Does the candidate drive, not drift? Are DEFERs time-boxed? |
| **Closeout** | 45–50 min | Repeat the decisions back; name the artefact that captures them (PDD section, fixture, runbook); set the next sync. | Does the candidate close the loop? |

Three rules for the drive-to-sign phase:

- **One decision per cycle.** Candidates who try to resolve three decisions in parallel resolve zero.
- **Every DEFER is time-boxed.** "Let's revisit" is a soft fail; "Let's revisit at the Thursday review; in the meantime we proceed with option A" is a drive.
- **Trade-offs are named, not implied.** "Option A is cheaper to maintain; option B gives a stronger refusal posture at the cost of 15% more tokens per call" (with the 15% itself measured, not guessed) is how you propose.

### 2.3 Scenario catalogue

Three scenarios covering the common cross-functional pairings. Each scenario names the partners (role, not real person), the starting artefact, and the scripted blocker. The learner picks the scenario that matches ex-03's primary target cell.

#### Scenario S1 — Prompt engineer × AI-augmented PM: refusal-UX disagreement

- **Partners.** AI-augmented PM playing the role.
- **Feature.** A customer-support reply-draft assistant (operator-in-the-loop). The PM has written a PRD that sets a target of ≥90% operator-accept rate for drafts.
- **Starting artefacts.** PRD draft (brief). The candidate brings mod-110 ex-01's PDD template, mod-102 pattern vocabulary, and the OWASP triage checklist from mod-107.
- **Scripted blocker.** The PM asks the candidate to drop the `refuse` output path because "refusals look bad in the operator dashboard and tank our accept rate." The candidate must defend the refuse path without rubber-stamping the PM and without over-stepping into product-metric decisions.
- **Exit criterion.** A signed decision on the refusal-UX posture and the metric interpretation. Either path is defensible if defended with evidence.

#### Scenario S2 — Prompt engineer × Applied-AI × Context Engineer: integration-cost push-back

- **Partners.** Applied-AI engineer; Context Engineer. Two partners.
- **Feature.** A retrieval-grounded assistant for a documentation surface.
- **Starting artefacts.** An Integration Handoff Package draft (mod-110 ex-03 shape). The retrieval pipeline is provided by Context Engineering. The candidate has drafted the prompt and the structured-output contract.
- **Scripted blocker.** Applied-AI pushes back on the structured-output contract: "This adds a schema-validation retry loop on every call. We can save 150ms p50 and simplify the integration if we just parse free text." Context Engineer separately asks whether the retrieval chunk size should change to fit the candidate's prompt.
- **Exit criterion.** A signed decision on the output-contract mechanism (JSON schema strict vs. tool-use vs. parsed text) and a clear boundary on who owns chunk-size tuning.

#### Scenario S3 — Prompt engineer × AI Risk Engineer: red-team finding scope and standards translation

- **Partners.** AI Risk Engineer.
- **Feature.** A prompt whose output is consumed by an internal workflow (not user-facing); risk engineer has run a red-team round.
- **Starting artefacts.** Red-team round summary with ten findings. The candidate brings the mod-110 ex-04 finding-intake form, OWASP LLM Top 10, MITRE ATLAS mapping.
- **Scripted blocker.** The risk engineer wants every finding treated as a hard block before launch. The candidate must triage findings into `own / share / out-of-scope` (mod-107 ex-01) and negotiate residual risk without under-stepping their role.
- **Exit criterion.** Signed finding-intake form with OWASP/ATLAS ids, `own`/`share`/`out-of-scope` labels, and launch-gate thresholds that both roles sign.

Candidates targeting C1 × S2 or C1 × S3 practice S1 first. Candidates targeting C4 / C5 practice S2. Candidates targeting C7 (especially at S4 or S5) practice S3.

### 2.4 Worked walkthrough — Scenario S1

Timestamps follow §2.2's protocol phases. The partner playing the PM is scripted to push back on the refusal path twice.

#### Opening (00:00 – 05:00)

Candidate:

> "Thanks for carving out the time. My read of this meeting is: we need to leave with a signed decision on the refusal UX for the support-draft prompt and on how the accept-rate metric interprets refusals. What I brought: the PDD template we agreed to use last cycle, mod-102 pattern vocabulary, and the OWASP triage sheet. What I need from you: the user story driving the 90% accept target and the two or three unacceptable failure modes. The meeting is done when we have a decision captured in the PDD or an explicit DEFER with a date. Does that match your read?"

PM confirms.

Non-obvious: the candidate restates the meeting objective, exit criterion, and the artefact the decision will land in — before any disagreement surfaces. This costs 90 seconds and prevents the common failure of talking past each other for 40 minutes.

#### Surfacing (05:00 – 15:00)

Candidate asks (one at a time; not a questionnaire burst):

1. "In one sentence: who is the operator seeing this draft, and what are they doing with it?"
2. "What are the three things you'd be disappointed if the prompt couldn't do? These become the capability line in §4 of the PDD."
3. "What are two or three things you'd *refuse to let the prompt do*, even if the operator asked nicely? These are the `MUST NOT` candidates."
4. "What's the current baseline — human-only? A simpler template?"
5. "Who else sees the draft or the refusal? The operator only? A customer directly? A supervisor?"

PM answers. Key answer (scripted): on question 3, the PM says "refuse to answer anything outside support topics, and refuse to make legal or medical guarantees." On question 5, the PM confirms operator-in-the-loop; nothing goes to the customer un-reviewed.

Candidate reflects back: "So the risk posture is operator-reviewed. That changes where the refusal fires — the refusal is for the operator's eyes, not the customer's. The refusal is UX for the operator, not UX for the customer."

Non-obvious: the question set is bounded to the PM's altitude (user, success, refusal posture, who sees the output). The candidate did not ask what model to use, what decoding temperature to use, or how retries are implemented — those are the candidate's own decisions.

#### Decision-rights check (15:00 – 25:00)

The PM introduces the scripted blocker:

> PM: "Honestly, I'd like to drop the `refuse` output entirely. Refusals look bad on the operator dashboard. The 90% accept-rate target is already aggressive; refusals will tank it."

Candidate (not freezing; not capitulating; not arguing on PM territory):

> "Hold on — let me make sure we're deciding the right thing, because there are actually two decisions mixed in there. One is a product-metric decision: does `operator_accept` count refusals as not-accepted, as a separate bucket, or as a positive signal? That is your call — I'll support whatever you decide. The second is a prompt-architecture decision: should the prompt have an explicit refuse path at all, or should it attempt a draft in all cases and let the operator discard? That one's mine to propose on, but it's a joint sign-off because `MUST NOT` lives in the PDD. Can we take them one at a time?"

PM agrees. Non-obvious: the candidate separated the PM-owned decision (metric definition) from the joint decision (`MUST NOT` list and output-shape). Neither is denied; both get resolved in turn.

Candidate on the first decision:

> "On the metric: my suggestion — and this is a suggestion to you, not a call I'm making — is to treat refuses as a third bucket: `accepted / rejected-but-reused / refused`. That gives us a dashboard that doesn't punish correct refusals. But the metric is your call. What's the operator-ops team's read?"

PM (scripted): "That works. We'll change the metric definition."

Candidate on the second decision:

> "On the architecture: I want to keep the explicit refuse path. Three reasons. First, OWASP LLM02:2025 covers sensitive-info disclosure — if the prompt tries to answer a question it should not be answering, the risk is leaking something we don't own. Second, LLM09:2025 covers misinformation — a draft that attempts a legal or medical guarantee the operator doesn't catch is a bigger operator-safety problem than a visible refusal. Third, if I remove the refuse path I lose the mod-107 refusal-triage pattern we use everywhere else; the prompt library gets less consistent.
>
> That said, I hear you that a refuse that reads as a stonewall to the operator is bad UX. I want to make the refuse path informative — the operator sees a short machine reason ('refuses to make a legal guarantee: ask the customer to contact our legal team') rather than a generic refusal."

#### Drive-to-sign (25:00 – 45:00)

PM pushes back once more (scripted):

> PM: "I don't love it. Can we drop it and add it back if ops complains?"

Candidate:

> "I'd prefer not to ship without it — removing a safety path and adding it back is harder than keeping it. Let me propose a compromise: we ship v1 with an explicit refuse path and the informative-refusal copy; we re-review after two weeks of ops feedback. If the refuse-rate is above a threshold *and* operator sentiment confirms the dashboard problem, I'll revise the refusal copy or the triggering conditions. I won't drop the path entirely without a red-team sign-off, because that's a `MUST NOT` change. Does that work?"

PM (scripted): "Fine. Two-week review."

Candidate writes into the PDD (shared doc):

```markdown
DECIDED (2026-12-21, @alex-prompt + @pm-handle):
- PDD §5 output contract: output includes `draft`, `confidence_hint`
  (one of: confident | needs-review | refuse), and when `refuse`, a
  short `refuse_reason` for the operator.
- PDD §7 metric: operator_accept is tracked as three buckets —
  accepted / rejected-but-reused / refused. Dashboard surfaces all
  three. Refused is not a "miss."
- PDD §9 rollback: drop in refuse-rate below X% *and* ops feedback
  neutral/positive at two-week review triggers a copy revision of
  the refusal path. A full removal of the refuse path requires a
  red-team sign-off; cannot be a unilateral revision.

DEFER (until 2027-01-04):
- Final refusal-copy wording for the two seed refuse categories
  (out-of-scope, no-legal-guarantees). Candidate drafts, PM reviews.
```

Non-obvious: the DECIDED block carries dates and owners. The DEFER block carries a date *and* assigns the draft. Neither is left open.

#### Closeout (45:00 – 50:00)

Candidate:

> "To summarise: we're keeping the refuse path; metric definition shifts to three buckets; informative refusal copy; two-week review with a defined trigger for revisit. I'll draft the two seed refusal-copy variants by 2027-01-04 and send them to you for review. Next sync is our regular Thursday. Does that match what you wrote down?"

PM confirms. End of mock.

### 2.5 What this walkthrough demonstrates

Non-obvious points a reviewer should pick up:

- **The candidate stated the exit criterion in the opening (90 seconds well spent).** The walkthrough's success rests on the opening framing.
- **The candidate decomposed the PM's push-back into two distinct decisions.** One PM-owned, one joint. This is the altitude-discipline signal the rubric rewards.
- **The candidate invoked OWASP ids by name, once, and moved on.** Not name-dropping; not silent.
- **The candidate did not quote fabricated numbers.** No "refuse paths improve safety by 42%." The argument was mechanism-based, not metric-fabrication-based.
- **The candidate proposed a time-boxed compromise.** The DECIDED/DEFER block is the artefact.
- **The `MUST NOT` list was protected joint.** Dropping it was not a unilateral revision — this is the mod-110 ex-02 decision-rights grid in action.
- **The candidate did not say "I don't know" dismissively, and did not oversell certainty.** Confidence-calibrated.

### 2.6 Interviewer-grade rubric

Nine dimensions.

| Dimension | Pass | Revise | Fail |
|---|---|---|---|
| **Opening discipline** | Exit criterion named; input artefacts named; decision-artefact (PDD / fixture / runbook) named. | Objective named but no exit criterion. | Dives into content with no framing. |
| **Surfacing bounded to altitude** | Three to five questions bounded to the partner's decision rights (user, success, risk, integration). | Questions include implementation trivia or candidate's own decisions. | Open-ended "what do you think?" questioning; no structure. |
| **Decision-rights discipline** | Candidate names what each role decides; corrects miscategorisation without blame; invokes mod-110 ex-02 decision-rights grid implicitly or explicitly. | Decision-rights only invoked after the partner assumes incorrectly. | Candidate accepts miscategorised decisions (over-stepping or under-stepping). |
| **Does not over-step** | Does not pick product metric by fiat; does not set user research; does not make model-pricing calls. | Over-steps once, catches it. | Repeated PM-territory or Risk-territory over-stepping. |
| **Does not under-step** | Owns `MUST NOT` proposal; owns model/decoding/output-contract; proposes refusal-UX mechanisms; does not defer own decisions to the partner. | Under-steps once, recovers. | Habitually defers own decisions to the PM ("that's a product call"). |
| **Drive-to-sign** | Decisions captured as DECIDED or DEFER; all DEFERs time-boxed; owners assigned. | DECIDED captured; DEFERs vague. | No captured decision; "we'll follow up offline." |
| **Risk and standards literacy** | OWASP LLM Top 10 ids named when relevant (once, not twice); MITRE ATLAS techniques named on adversarial findings; NIST AI RMF function named for governance decisions. | Standards named only when prompted. | Standards not named; risk framed vaguely. |
| **No fabricated metrics** | Numbers cited in the discussion are either measured or labelled as unverified. | One unverified metric slipped into the defence. | Multiple fabricated numbers; percentages invented in the room. |
| **Confidence calibration** | Candidate says "I don't know" when relevant; does not oversell; proposes a mechanism to find out. | One over-claim corrected. | Over-selling; stonewalling; freezing. |

Grading: eight or nine passes = strong hire. Six or seven = hire-contingent. Four or five = revise and retry. Three or fewer = no hire for this cohort.

### 2.7 Self-review protocol (learner practicing alone)

A learner without three partners can still run the mock usefully.

- **One partner at a time.** Run S1 with one partner playing the PM; run S2 twice (once with partner as Applied-AI, once as Context Engineer); run S3 with partner as Risk engineer. The protocol is identical; the altitude is the test.
- **Record the session.** Audio at minimum.
- **Use the §2.6 rubric on yourself.** Score each dimension with evidence from the recording.
- **Re-run after a week.** The second run almost always catches an over-step the first run didn't.
- **Partner-reciprocal practice.** A learner can swap partner roles with another learner; each plays the other's role-play partner. This is the cheapest and highest-signal variant.
- **Re-run after ex-02 artefacts land.** A candidate with a shipped PDD, an eval harness, and a post-incident review has concrete examples to reach for in the drive-to-sign phase.

### 2.8 Delivered artefacts

- `mock/protocol.md` — the §2.2 protocol.
- `mock/scenarios/` — Scenario S1, S2, S3 from §2.3 as runnable role-plays.
- `mock/walkthrough-S1.md` — the §2.4 worked walkthrough.
- `mock/rubric.md` — the §2.6 interviewer-grade rubric.
- `mock/self-review-protocol.md` — the §2.7 solo-learner workflow.

## 3. Validation steps

A reviewer runs this seven-point check in under 15 minutes.

1. **Scenarios are original and non-confidential.** No past-employer features re-skinned.
2. **Each scenario names partners, starting artefacts, blocker, and exit criterion.** Open-ended scenarios produce open-ended mocks.
3. **Protocol timings sum to the window.** 5 + 10 + 10 + 20 + 5 = 50 min.
4. **Walkthrough contains both a DECIDED and a DEFER block.** DEFER must be time-boxed with an owner.
5. **Walkthrough names at least one OWASP LLM Top 10 id once, not more than twice.** Over-citing is a smell; not citing is a gap.
6. **Walkthrough demonstrates one over-step-caught moment.** The candidate correcting a miscategorised decision is where altitude discipline is shown.
7. **No fabricated metrics in the walkthrough.** All numeric claims are either measured, deferred, or absent.

## 4. Rubric or review checklist

See §2.6 for the nine-dimension interviewer-grade rubric. The learner-facing self-check:

| Dimension | Self-check question |
|---|---|
| Opening | Did I state the exit criterion and the decision artefact in the first 90 seconds? |
| Surfacing | Were my questions bounded to the partner's decision rights? |
| Decision-rights | Did I redirect a miscategorised decision without blame? |
| Over-stepping | Did I avoid picking product metrics or user research by fiat? |
| Under-stepping | Did I keep ownership of `MUST NOT` proposals and output contracts? |
| Drive-to-sign | Did I capture a DECIDED with owners and dates, and time-box every DEFER? |
| Standards | Did I name an OWASP id (and ATLAS technique when adversarial) once, in passing? |
| Metrics honesty | Were all numbers I quoted either measured or labelled as unverified? |
| Calibration | Did I say "I don't know" when I didn't know, and propose a mechanism to find out? |

Grading: seven or more `yes` = pass. Five or six = revise. Four or fewer = re-run against the same scenario with a different partner.

## 5. Common mistakes

- **No exit criterion in the opening.** Without it, the meeting drifts and nothing lands as a decision. The 90 seconds at the start pay for themselves five times over.
- **Over-stepping PM territory.** Picking the success metric, the user story, or the launch gate by fiat. Even when the PM is weaker on AI, the candidate's job is to coach, not to own.
- **Under-stepping on `MUST NOT`.** Treating `MUST NOT` as a product decision. It is joint — the prompt engineer proposes; the PM signs. See mod-110 ex-02's decision-rights grid.
- **Under-stepping on output contract.** Letting Applied-AI pick the output contract because "they're parsing it." The output contract is the prompt engineer's call (with user-visible fields co-decided). Applied-AI's job is to enforce it.
- **Capitulating on refusal UX.** The PM's push-back on refusals (S1) is a test, not a decision. The right move is decomposition and compromise — not capitulation, not stonewalling.
- **Stonewalling on refusal UX.** The opposite failure: refusing to budge on the refuse path even when the PM offers a defensible compromise. Candidates who stonewall read as rigid, not principled.
- **Freezing on disagreement.** Silence when the partner pushes back. Pass state: "Let me make sure we're deciding the right thing — I think there are actually two decisions here."
- **DEFER without a date.** "We'll revisit" is a soft fail. "We'll revisit at the Thursday review; in the meantime proceed with option A" is a drive.
- **DEFER without an owner.** The DEFER names *who* drafts, reviews, or decides. Otherwise it is a wish.
- **Fabricated metrics in the room.** "Refusal paths improve safety by 42%" with no cited source. Use mechanism-based arguments (OWASP ids, mod-107 patterns) or measured metrics from your own eval harness, not invented percentages.
- **Over-citing standards.** Naming OWASP five times and MITRE ATLAS three times in a 50-minute meeting reads as scripted. Once per standard, in passing, when it actually drives the decision.
- **Under-citing standards.** Risk discussion with no OWASP/ATLAS/NIST vocabulary signals the candidate doesn't read standards.
- **Not writing anything down.** A mock without a DECIDED/DEFER artefact in the shared doc fails the "drive to sign" gate.
- **Using past-employer scenarios.** Even sanitised, this is an IP risk and a credibility risk.
- **Treating the mock as a monologue.** Candidates who speak 80% of the time are not collaborating; they are presenting. Pass state: surfacing questions are real questions and the candidate waits for real answers.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. Referenced in S3 (risk-engineer scenario) and in §2.6's standards-literacy dimension. The Govern/Map/Measure/Manage decomposition is the common vocabulary when a decision is a governance decision.
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. Referenced when a candidate running S3 needs to cite generative-specific risks (prompt injection, hallucination, provenance).
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. Named explicitly in §2.4 (LLM02:2025, LLM09:2025) and across the §2.6 rubric and §2.3 scenarios. The authoritative project the cross-functional conversation triangulates against.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced in S3 when the feature sits across classical ML and LLM paths.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. Referenced in S3 for adversarial-technique attribution on red-team findings.
- OpenAI. *Structured Outputs.* <https://platform.openai.com/docs/guides/structured-outputs>. Referenced in S2 when the output-contract discussion turns on JSON-schema-strict (`SHOULD` strength only).
- Anthropic. *Tool use with Claude.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>. Referenced in S2 when the output-contract discussion turns on tool-use `input_schema` (`SHOULD` strength only).
- Internal: this module's ex-01 (which cell the learner is targeting with the scenario choice), ex-02 (portfolio artefacts the learner can reference in the mock: PDD, eval, incident review), ex-03 (lateral-path decision — which scenario matches the primary cell), ex-04 (prompt-authoring mock — the complementary round). mod-110 ex-01 (PDD template — the artefact the DECIDED block writes into), mod-110 ex-02 (collaboration script and decision-rights grid — the scaffold §2.3 scenarios stress-test), mod-110 ex-03 (integration handoff — artefact for S2), mod-110 ex-04 (red-team finding → fixture pipeline — artefact for S3), mod-107 ex-01 (OWASP triage — scaffold invoked in S1 and S3), mod-111 ex-04 (post-incident review — reference for S3 decisions).
