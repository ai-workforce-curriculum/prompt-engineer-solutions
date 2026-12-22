# Exercise 03 — Lateral Path Decision Tree

## 1. Solution overview

Goal: produce the **Lateral Path Decision Tree** — a short, structured artefact that lets a prompt engineer decide which adjacent role to move into next, when to move, and when to stay. The tree is not a career-coaching document and not a market trend essay. It is a decision aid that takes the learner's ex-01 self-positioning and ex-02 portfolio thesis as inputs and produces a signed, dated **primary lateral target**, a **secondary lateral target**, and a **do-not-pursue list** with reasons.

A prompt engineer who cannot answer "which adjacent role next, and why" ends up doing one of three things, all expensive:

1. **Staying put by default** past the point of personal and skill growth, because no alternative has been named.
2. **Chasing the latest-posted title** on job boards, because the thinking was never done.
3. **Over-indexing on a single lateral path** (usually the one that sounds prestigious) without checking whether the evidence exists to be credible there.

The tree makes the decision tractable. It is small enough to re-run at the start of each cycle (job search, promo packet, re-org).

This solution delivers:

- a **decision-tree structure** with named nodes, criteria, and outputs;
- a set of **lateral-path options** relative to each cohort (C1–C7) from ex-01, with the evidence each path demands and the typical trigger that opens it;
- a **worked tree** for the hypothetical learner from ex-01 §2.7, carried through to a signed primary target;
- a **stay / go / defer rubric** that is explicit about when "stay" is the correct answer;
- a **review checklist** reviewers use to accept, revise, or reject the submitted tree.

Scope boundary: this exercise picks the path. It does *not* close the evidence gap for that path — exercise 02 does. It does not run the interview for that path — exercises 04 and 05 do.

## 2. Worked answer or implementation

### 2.1 Why a tree, not a list

A list of "jobs I could do next" is easy to produce and useless. It does not force the learner to confront the interactions between evidence, trigger, and cost. Three realities the tree is designed to surface:

- **Lateral paths are not symmetric.** Moving from C1 (shipped-prompt author) to C3 (eval / red-team engineer) is cheap for a candidate whose portfolio already contains an eval harness. Moving in the opposite direction is often expensive.
- **The trigger matters.** A move motivated by "the current role is capped" is a different trajectory than a move motivated by "the current product is sunsetting." Triggers predict how long the candidate has and how patient the next employer will be about ramp.
- **"Stay" is a legitimate output.** A tree that always produces "move" is a decision aid for recruiters, not for the candidate. The rubric in §2.5 makes "stay" a first-class outcome with its own criteria.

### 2.2 Decision-tree structure

The tree has three layers. Each node is a yes/no question; each leaf is an output.

```text
                      ┌─────────────────────────────────────┐
                      │ Root — is a move warranted now?     │
                      │   (§2.3 trigger table)              │
                      └─────────────────────────────────────┘
                     yes │                             no │
                         ▼                                ▼
         ┌────────────────────────────┐        ┌──────────────────────┐
         │ Layer 1 — what cohort move │        │ LEAF "stay" — §2.5   │
         │   is the primary target?   │        │   with named         │
         │   (§2.4 options per cohort)│        │   re-review date.    │
         └────────────────────────────┘        └──────────────────────┘
                 │  for each candidate cohort:
                 ▼
         ┌────────────────────────────────────────────────┐
         │ Layer 2 — is the evidence gap closable within  │
         │   one portfolio cycle (ex-02)?                 │
         └────────────────────────────────────────────────┘
          yes │                                        no │
              ▼                                           ▼
     ┌────────────────────┐                   ┌─────────────────────────┐
     │ Layer 3 — is the   │                   │ LEAF "defer — add to    │
     │   segment move     │                   │   do-not-pursue list    │
     │   also warranted?  │                   │   for this cycle."      │
     └────────────────────┘                   └─────────────────────────┘
    yes │                 │ no
        ▼                 ▼
┌────────────────┐  ┌────────────────────────┐
│ LEAF "move,    │  │ LEAF "move, hold       │
│   change cell" │  │   segment — change     │
│   (§2.6).      │  │   cohort only."        │
└────────────────┘  └────────────────────────┘
```

Each leaf names an output: `stay`, `defer`, `move same segment`, or `move change cell`. The tree is explicit that "move" has two shapes — a cohort change inside the same segment is often less expensive than a cohort-and-segment change.

### 2.3 Root node — is a move warranted now?

Six candidate triggers. If at least one is `yes`, the root advances to Layer 1. If all are `no`, the tree exits at `stay`.

| Trigger | Meaning | Honest signal (not a reason to move alone) |
|---|---|---|
| **T1. Scope cap** | My current role cannot credibly give me more scope for the next 6–12 months (the senior slot is filled; the surface is saturated). | Scope-ceiling hunch without a conversation with my manager. |
| **T2. Product sunset / re-org** | The product or team I own is being wound down, re-prioritised, or re-staffed. | A single rumour; wait for public signal. |
| **T3. Cohort mismatch** | My current role has drifted into a cohort I don't want to be in (e.g., I was hired as C1 but the work is now C4 and I don't want to grow into C4). | One quarter of unusual work; wait and see. |
| **T4. Segment misalignment** | My current employer segment is pushing values/pace I cannot sustain (not a market trend; a personal line). | Frustration with one incident; take it to 1:1s first. |
| **T5. Comp / growth plateau** | Comp has lagged market by more than one band for more than two cycles **and** internal recourse has been attempted. | Comp is below market as a vibe; pull a public source first. |
| **T6. Life change** | A non-work factor (location, caregiving, health) requires a role change. | Minor life changes that a short conversation can accommodate. |

A trigger is counted only if the candidate can name the **evidence** behind it in one sentence. "I feel scope-capped" is not a trigger; "the senior slot was filled last cycle and my manager said there is no new one this year" is a trigger.

### 2.4 Layer 1 — lateral-path options per cohort

For each cohort from ex-01, the table lists the typical cheap lateral moves (reachable within one ex-02 portfolio cycle), the expensive moves (multiple cycles), and the common anti-patterns. Anti-patterns are moves people make because the title sounds similar, where the hiring bar is actually in a different cohort.

**From C1 (shipped-prompt author):**

| Direction | Cheap lateral (one portfolio cycle) | Expensive lateral (multi-cycle) | Common anti-pattern |
|---|---|---|---|
| Toward evaluation | **C3 (eval / red-team).** Portfolio adds a public eval harness + a red-team fixture derived from OWASP LLM Top 10. | Moving directly to a research-adjacent evaluation role at a lab (S1). Hiring bar is closer to ML research there. | Calling a small eval script an "eval harness" without goldens or regression catches. |
| Toward integration | **C4 (applied-AI / integration).** Portfolio adds integration code around a prompt with retries, schema validation, provider failover, and telemetry. | Moving to a platform-engineering role whose primary work is infra, not AI. | Treating "I used the SDK" as integration-engineering evidence. |
| Toward agents | **C2 (agent / system-prompt designer).** Portfolio adds one multi-turn agent prompt stack with tool contracts and refusal posture. | Moving to a full agent-engineering role before any agent artefact exists. | Calling a chained prompt sequence an "agent" without tool contracts or state handling. |
| Toward risk | **C7 (AI risk / policy engineer).** Portfolio adds OWASP + MITRE ATLAS + NIST AI RMF translations landed as actual controls on A-1 and A-3. | Moving to a C7 role at S5 (regulated) without sector-specific standards experience. | Namedropping NIST AI RMF without having mapped a control. |
| Toward retrieval | **C5 (context / RAG).** Expensive from C1 alone — needs a retrieval artefact with ablation evidence, not just a prompt that uses retrieved context. | Direct move to an information-retrieval-heavy role. | Claiming RAG experience because the prompt had a context window. |
| Toward design | **C6 (AI product / content).** Depends on the candidate's voice/flow instincts; cheap for some C1s, expensive for others. | Direct move to conversation-design leadership. | Treating prompt wording as product writing without user-research grounding. |

**From C2 (agent / system-prompt designer):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C1 | Trivial — C2 implies C1 competence. | — | Assuming C1 work is a step down rather than a change of altitude. |
| To C3 | Cheap if the C2 artefact already has an eval harness for the agent. | — | "The agent works" ≠ an eval harness. |
| To C4 | Cheap — agent stacks force integration thinking. | — | — |
| To C7 | Cheap if the C2 artefact already carries refusal posture and risk controls. | — | — |

**From C3 (eval / red-team):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C1 | Needs a shipped prompt the candidate owns, not just evaluated. | — | Evaluator credentials without authorship credentials. |
| To C4 | Cheap if eval harnesses have been integrated into CI. | — | — |
| To C7 | Cheap — red-team findings → controls is already the work. | — | — |
| To C2 | Needs an agent stack artefact. | — | — |

**From C4 (applied-AI / integration):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C1 | Needs authored prompts with PDDs, not just prompts invoked from app code. | Moving to a C1 role at a vertical startup where the prompt *is* the product. | "I called the API" ≠ C1. |
| To C5 | Cheap if retrieval is already in the integration. | — | Retrieval-adjacent ≠ retrieval-owning. |
| To C7 | Cheap on the telemetry axis — OWASP-tagged telemetry is a C7 credential. | — | — |

**From C5 (context / RAG):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C4 | Trivial — C5 implies C4 competence. | — | — |
| To C1 | Needs authored prompts; retrieval-engineered prompts are not the same as authored prompts. | — | — |
| To C3 | Cheap — retrieval evals are evals. | — | — |

**From C6 (AI product / content):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C1 | Needs engineering altitude evidence (PDD, eval, versioning); voice/flow alone is insufficient. | Moving to a C1 role at S2 (platform) without engineering artefacts. | Treating prompt-writing craft as C1 evidence without eval discipline. |

**From C7 (AI risk / policy engineer):**

| Direction | Cheap lateral | Expensive | Anti-pattern |
|---|---|---|---|
| To C3 | Cheap — red-team work is adjacent to evaluation. | — | — |
| To C1 | Needs authored shipped prompts. | — | Policy expertise as a substitute for shipping. |
| To S5 (as a segment move inside C7) | Cheap when the candidate has translated OWASP/ATLAS/NIST into controls on a shipped feature. | S5 roles at highly-regulated sectors (health, finance) often require sector-specific standards experience as well. | Namedropping NIST AI RMF without having applied sector-specific standards. |

Non-obvious points:

- **"Cheap" means one portfolio cycle (ex-02's 6–10 weeks).** Not "trivially easy." Cheap moves still require the artefact.
- **Most cheap moves stay inside the segment.** A C1 → C3 move at the same S2 employer is often the cheapest useful move a candidate can make.
- **Cohort-and-segment moves compound cost.** C1 × S3 → C7 × S5 is not two cheap moves; it is one expensive move. The tree surfaces this in Layer 3.

### 2.5 Leaf — `stay` criteria

"Stay" is a first-class output, not a failure of nerve. A disciplined `stay` has these characteristics:

- **A named trigger would open the move.** The candidate writes the specific trigger (e.g., "if the senior slot is not filled by 2027-Q2").
- **A re-review date is set.** No open-ended stay. The default is six months from the tree's date.
- **The current role has one or two concrete growth bets.** "Stay" is accompanied by "and do X at the current role" — a specific scope ask or a specific project.
- **The portfolio plan (ex-02) is still executed.** The portfolio is useful inside the current role as a growth artefact, a promo-packet supplement, and insurance against unseen triggers (T2). `stay` does not mean "do nothing visible."

If `stay` cannot meet these four criteria, re-run the root — the trigger evidence may have been under-stated.

### 2.6 Leaf — `move same segment` vs `move change cell`

The two "move" leaves differ in cost and timeline.

- **`move same segment` (cohort change only).** The candidate changes cohort but stays inside the same employer segment, often inside the same employer. Cost: one portfolio cycle (ex-02) plus one round of internal conversations. Timeline: 2–4 months typical.
- **`move change cell` (cohort and segment change).** The candidate changes both. Cost: a portfolio cycle *plus* a credible-to-new-segment framing of existing experience. Timeline: 6–12 months typical, in part because recruiter screening at the new segment is less kind to segment-swapping candidates.

The tree makes the choice explicit. Candidates often default to `move change cell` because it feels like a bigger reset; the tree surfaces whether the segment change is actually justified or just stylistically attractive.

### 2.7 Worked tree (carried from ex-01 §2.7)

The learner from ex-01 §2.7 (hypothetical `@alex-prompt`, C1 × S3 today, targeting C1 × S2 primary and C3 × S2 secondary) runs the tree.

**Root — is a move warranted now?**

| Trigger | Status | Evidence (one sentence) |
|---|---|---|
| T1 scope cap | yes | The senior C1 slot was filled last quarter and the current product has one AI surface, saturated. |
| T2 product sunset | no | Current product is not being wound down. |
| T3 cohort mismatch | no | Current work is C1 and I want to stay C1. |
| T4 segment misalignment | no | I like the vertical startup segment; I want more scale next, not escape. |
| T5 comp plateau | not assessed | T1 already triggers advancement; the learner would check their own current market band before relying on T5. |
| T6 life change | no | — |

At least one trigger (T1) holds → advance to Layer 1.

**Layer 1 — what cohort move is the primary target?**

The candidate evaluates lateral options from C1:

| Option | Cheap/Expensive | Cycle to portfolio-close? | Notes |
|---|---|---|---|
| C1 → C3 | Cheap | Yes — A-3 in ex-02 closes it. | Secondary target in ex-01. |
| C1 → C4 | Cheap | Yes — but no current motivation; segment move would be required to make this useful. | Deprioritise. |
| C1 → C2 | Medium | Partial — A-2 touches C2; full C2 evidence (A-5 stretch) is a second cycle. | Keep as stretch, not primary. |
| C1 → C7 | Medium-Expensive | Partial — A-4 carries OWASP/ATLAS translations but not C7-level control ownership. | Deprioritise for this cycle. |
| C1 → C5 or C6 | Expensive | No — out of current evidence scope. | Add to do-not-pursue list. |

Primary candidate: C1 **stay-cohort** (deepen C1, not change cohort). Secondary: C3 reach.

**Layer 2 — is the evidence gap closable within one portfolio cycle?**

For the primary (deepen C1 for a cell change, not a cohort change): yes. A-1 cross-provider + rollback + A-2 structured outputs close the C1 × S2 gap.

For the secondary (C3 reach): yes. A-3 is already planned in ex-02.

**Layer 3 — is the segment move also warranted?**

The candidate is moving C1 × S3 → C1 × S2 — same cohort, segment change. Is the segment change warranted beyond the T1 trigger?

- S3 → S2 is a scale move (more AI surfaces per employer, more cohorts legible, C1 × S2 is the cell the portfolio already targets).
- The candidate explicitly ruled out S5 and S7 in ex-01. S4 is adjacent but the posting language is harder for a C1-authored portfolio.
- Conclusion: segment change is warranted; `move change cell`.

**Primary output.**

```markdown
# Lateral Path Decision — @alex-prompt
# Date: 2026-12-21. Re-review: 2027-06-21.

## Trigger
- T1 (scope cap) is the active trigger. Evidence: senior C1 slot filled 2026-Q3; no new slot planned 2027.
- T5 (comp) is flagged for research before accepting an offer; not an active trigger yet.

## Primary target
- Cell: C1 × S2 (platform vendor shipped-prompt author).
- Leaf: `move change cell` — cohort stays C1; segment moves S3 → S2.
- Rationale: Scale and cohort-legibility improvement without a cohort jump the portfolio does not yet justify.
- Dependencies: ex-02 artefacts A-1 (cross-provider + rollback) and A-2 (structured outputs) must publish before outbound recruiter conversations.
- Target timeline: outreach begins week 10 of ex-02 cycle; interviews begin at week 12.

## Secondary target
- Cell: C3 × S2 (eval / red-team at platform vendor).
- Leaf: `move change cell` — contingent on A-3 publishing with a public OWASP/ATLAS-tagged red-team fixture.
- Rationale: natural adjacent cohort; portfolio already targets the evidence.
- Treated as reach, not primary.

## Stretch target
- Cell: C2 × S2. Deferred to a second portfolio cycle (A-5-equivalent agent artefact).

## Do-not-pursue (this cycle)
- C5 and C6 × any segment — evidence gap is larger than one cycle.
- S5 (regulated) — ruled out in ex-01; standards translation at sector depth not available yet.
- S7 (agency) — not aligned with the work I want to do next.

## Stay-track fallback
- If primary target has no offer by end of month 6 after outreach:
  - Re-evaluate T5 (comp) with a live levels.fyi pull.
  - Re-evaluate T1 — the current employer may have opened a scope opportunity.
  - Do not panic-apply to S5 or S7; add a second portfolio cycle instead.

## Signed-off by
- @alex-prompt, 2026-12-21.
- Peer review: @reviewer-handle (optional, but strongly recommended before executing).
```

Non-obvious points this worked tree demonstrates:

- **Trigger accounting is honest.** Only one real trigger (T1); T5 is flagged for research, not asserted.
- **Primary target is a cell, not a title.** "C1 × S2" is more useful than "Prompt Engineer at a platform vendor" because it names the work and the segment.
- **Secondary is treated as contingent.** C3 × S2 depends on A-3 publishing. If A-3 slips, the secondary is not credible yet.
- **Do-not-pursue list is explicit.** Removing options is as important as choosing them; a tree without a do-not-pursue list produces non-decisions.
- **Stay-track fallback exists even for a move decision.** If the outreach does not produce an offer by month 6, the fallback is `stay + re-evaluate`, not `panic + lower bar`.

### 2.8 Delivered artefacts (tree output)

- `lateral-path/triggers.md` — the §2.3 trigger table filled in.
- `lateral-path/layer-1-options.md` — the §2.4 lateral-option tables scoped to the candidate's current cohort.
- `lateral-path/layer-2-evidence-gap.md` — one-cycle closure analysis for each candidate.
- `lateral-path/layer-3-segment-move.md` — segment-change reasoning.
- `lateral-path/decision.md` — the §2.7 signed decision with primary, secondary, stretch, do-not-pursue, and stay-track fallback.

## 3. Validation steps

A reviewer runs this seven-point check in under 15 minutes.

1. **Root trigger evidence is present and concrete.** Every claimed trigger carries a one-sentence named evidence; "I feel X" is not evidence.
2. **At least one trigger evaluates to `yes`, or the output is `stay` with §2.5's four criteria.** Non-decisions get rejected.
3. **Layer-1 options reference the candidate's actual current cohort.** A tree that lists options from C3 for a candidate who has never been C3 is a tree for someone else.
4. **Layer-2 one-cycle closure is defended per candidate option.** The portfolio cycle timeline matches ex-02's 6–10 weeks.
5. **Layer-3 segment move is explicit.** The decision names either `move same segment` or `move change cell` and defends it.
6. **Do-not-pursue list exists.** Cells ruled out this cycle are named with one-sentence reasons.
7. **Re-review date and stay-track fallback are present.** The decision does not leave itself open-ended.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Trigger specificity | Named triggers with one-sentence evidence each. | "I want a change." |
| Stay-as-first-class-outcome | `stay` leaf meets §2.5's four criteria when selected. | "Not ready to move" with no re-review date. |
| Option analysis | Candidate's current cohort used as the pivot; cheap vs expensive labelled. | Options list copied verbatim from §2.4. |
| Portfolio-cycle closure test | Layer-2 test applied per option, with reference to ex-02. | "I'll figure out the portfolio later." |
| Segment-move discipline | Layer-3 explicitly chosen and defended. | Segment change treated as decoration. |
| Primary / secondary / stretch structure | Cells named with portfolio dependencies and timeline. | A single target with no fallback. |
| Do-not-pursue honesty | Cells ruled out with named reasons. | "Open to anything." |
| Compensation and sensitive numbers | No fabricated comp claims; `<!-- needs-research: ... -->` where needed. | Specific comp numbers without a cited public source. |
| Re-review cadence | Signed date + re-review date; six-month default. | "Will revisit someday." |
| Standards and taxonomy consistency | Cells and cohorts consistent with ex-01's taxonomy; standards (OWASP / MITRE / NIST) cited where the cell demands them (C3, C7, S5). | Cohort names drifting from ex-01. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Trigger-as-feeling.** "I'm bored" is not a trigger. "The senior slot was filled last cycle; no new slot in 2027" is a trigger. The difference changes the decision.
- **Prestige-chasing.** Picking S1 (foundation-model lab) because it sounds impressive, with no evidence for the hiring bar there. S1 is a distinct segment with its own bar (see ex-01 §2.3).
- **Treating "stay" as failure.** A disciplined `stay` with re-review date and named growth bets outperforms an undisciplined move. The tree makes stay legitimate.
- **Chasing the title, not the cell.** "I want to be a Prompt Engineer at X" is title-matching. "I want to be C1 × S2 inside the compliance-adjacent product line" is cell-targeting.
- **Collapsing cohort-move and segment-move.** The two have different costs and different recruiter dynamics. Collapsing them under-estimates how hard a double-change is.
- **No do-not-pursue list.** Without ruling things out, the candidate ends up applying broadly and signalling incoherence. The do-not-pursue list is what makes the portfolio and the outreach narrow enough to be credible.
- **Open-ended re-review.** "I'll see how it goes" is not a plan; six months with a specific date is.
- **Fabricated compensation triggers.** T5 (comp plateau) is the easiest trigger to assert and the easiest to over-state. `<!-- needs-research: ... -->` with a named public source (e.g., levels.fyi for S1/S2 titles) is the correct posture until a real pull happens.
- **Panic-applying as fallback.** If the primary has no offer by month 6, the correct fallback is `stay + re-evaluate + second portfolio cycle`, not lowering the segment bar to S5 / S7 without evidence.
- **Ignoring segment-change recruiter cost.** Segment-swapping candidates are screened harder; the tree underweights this if Layer 3 is treated as cosmetic.
- **Treating ex-02's portfolio as finished before Layer 2 is run.** A candidate who starts ex-03 before ex-02 lands has no evidence to test Layer 2 against; the tree then conflates aspiration with ability.
- **No peer review.** A tree with "signed by me, nobody else" is weaker than a tree reviewed by one trusted peer in the current cohort. The peer-review line in §2.7 exists for this reason.
- **Standards silence on C7 / S5 candidates.** Candidates listing C7 × S5 as a target without citing NIST AI RMF 1.0, NIST AI 600-1, OWASP LLM Top 10, or MITRE ATLAS as the standards they already read are not credible in that cell yet.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The framework C7 lateral-path options cite; S5 target cells read it as part of the job.
- NIST. *Artificial Intelligence Risk Management Framework — Generative Artificial Intelligence Profile (NIST AI 600-1).* Linked from the AI RMF resources page. Referenced in C7 and S5 lateral options.
- OWASP. *Top 10 for Large Language Model Applications.* <https://genai.owasp.org/llm-top-10/>. The authoritative project the tree expects C3 and C7 lateral candidates to have translated into fixtures or controls.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced for completeness alongside the LLM Top 10.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. Referenced in C3 and C7 lateral options for adversarial-technique attribution.
- Internal: this module's ex-01 (title cohort and segment taxonomy; self-positioning worksheet — the tree's input), ex-02 (portfolio plan — the one-cycle evidence closure referenced in Layer 2), ex-04 (live prompt-authoring mock — rehearsal for the primary cell interview), ex-05 (cross-functional mock — rehearsal for integration-cohort cells). mod-110 ex-05 (reading ledger and source-triage rubric — the C7 standards-translation evidence pattern).
- Practitioner leads (CONSIDERED, not authority): compensation-data aggregators (e.g., levels.fyi for S1/S2 titles, BLS for cross-industry roles) used at the time of a real search. Pinned URLs are intentionally not fixed here because comp-data snapshots age quickly; the learner pulls fresh data when a T5 trigger is evaluated.
