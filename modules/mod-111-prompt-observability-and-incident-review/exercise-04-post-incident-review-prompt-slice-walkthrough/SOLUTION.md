# Exercise 04 — Post-Incident Review: Prompt Slice Walkthrough

## 1. Solution overview

Goal: run the chapter-06 **prompt slice retro** end-to-end against one incident and ship all five artifacts as a single, signable document. The retro is the forcing function that turns a bad trace into (a) a fixture that would have caught it, (b) a named control that prevents the class, and (c) a sign-off map that commits peer roles to the fix. Everything else — customer-impact assessment, SLO burn, programme-level pattern analysis — defers to the incident commander and peer roles.

This solution delivers:

- a **worked retro.md** for a simulated incident on the carried prompt `helpdesk.draft-reply.en v3.0.0` — a refund-amount hallucination that landed in a draft reply the operator was within one click of sending;
- the **five artifacts** in chapter-06 order (pinned bad trace + evidence, prompt diff with one-sentence causal + ruled-out non-causes, regression fixture in the mod-106 four-field shape, control-change proposals written verbatim, sign-off map table);
- a **blameless summary** at the head that locates the finding at the eval-gate and instrumentation layers, not at a person;
- an **acceptance checklist** a peer reviewer runs in under 15 minutes;
- a **per-artifact pass/fail rubric** a peer applies in under 20 minutes;
- a **common-mistakes** list drawn from the real failure modes of retros on prompt incidents (fixture that only verifies the failure, control that is gestured at rather than authored, sign-off map with no due dates).

Scope boundary: this exercise authors *the prompt slice* of a retro. The incident-commander-owned timeline, the customer-impact assessment, and the cross-team action items are out of scope. The design-doc change-log entry (§11, per mod-110) is in scope because that is where the retro links back into the prompt's lifecycle; the SRE runbook update is called out in the sign-off map but not authored here.

Incident is **simulated** throughout. Every identifier — trace ID `sim-trace-20261118-helpdesk`, fixture commit `abc1234`, ticket `SIM-INC-2026-11-18-01` — is synthetic. No real customer-facing event is claimed. The simulated scenario reuses the "bad run" from ex-03's good/bad synthetic pair: the model hallucinated a specific refund amount in the draft, which the operator UI surfaced for sending. The fixture authored in ex-03 did not previously catch refund-amount hallucinations because no refund-magnitude fixture existed in the Tier-1 slice.

Carried prompt: `helpdesk.draft-reply.en v3.0.0` (the version pinned by the mod-110 design doc).

## 2. Worked answer or implementation

### 2.1 File layout

```
work/exercise-04/
  retro.md                          # the five-artifact document, below
  evidence/
    trace-pins.json                 # the five chapter-04 pins for the bad trace
    reproducer.log                  # output of reproduce.py from ex-02
    diff-investigation.md           # the one-page diff doc from ex-03
regressions/
  helpdesk-draft-reply-en-v3.yaml   # the mod-106 regression suite for the feature
design/
  helpdesk.draft-reply.en/
    pdd-v3.0.0.md                   # the mod-110 design doc; §11 change-log appended
```

### 2.2 `work/exercise-04/retro.md` — full document

```markdown
# Prompt Slice Retro — helpdesk.draft-reply.en v3.0.0

- **Incident ID (simulated):** SIM-INC-2026-11-18-01
- **Feature:** helpdesk.draft-reply.en
- **Prompt revision at time of incident:** v3.0.0 (registry rev 3.0.0+build.142)
- **Prompt Engineer (author of this slice):** @jlin
- **Incident commander:** @cvega (SRE)
- **Retro date:** 2026-11-20 (PIR + 2 days)
- **Retro status:** Draft — awaiting peer sign (see §5)
- **Linked artefacts:**
  - Design doc: design/helpdesk.draft-reply.en/pdd-v3.0.0.md
  - Registry entry: prompts/helpdesk.draft-reply.en/registry.yaml#v3.0.0
  - Regression suite: regressions/helpdesk-draft-reply-en-v3.yaml
  - Diff investigation (ex-03): work/exercise-03/diff-investigation.md
  - Reproducer: work/exercise-04/evidence/reproducer.log

## Blameless summary

On 2026-11-18, under simulated conditions, a draft reply produced by
`helpdesk.draft-reply.en v3.0.0` contained a hallucinated refund amount
(`$87.42`) not present in the verified account context. The operator UI
surfaced the draft for sending; it was intercepted by a human operator
before leaving the review queue. The finding locates at the **eval gate**
and at the **instrumentation layer**: the mod-106 regression suite did
not include a fixture that stressed refund-magnitude claims against the
verified `account_context.recent_orders[]` list, and the trace emitted
`app.prompt.rendered_input` without a structured view of the account
context (the full JSON was present but the fixture-author's eye had
nowhere obvious to check). This was not a prompt-authoring error — the
PDD §3 MUST NOT explicitly forbids promising a specific refund amount
— and it was not a model-rotation finding — the model pin
`claude-opus-4-8-20261101` was unchanged across the known-good and
failing runs. The gate did not have a fixture for this failure mode.

## 1. Prompt evidence (artifact 1 — the pinned bad trace)

The bad trace is pinned by its chapter-04 five pins. Every pin below
is the value emitted by the SDK at call time, verified by the
reproducer.

| Pin | Value |
|---|---|
| `app.prompt.revision` | `helpdesk.draft-reply.en@v3.0.0+build.142` |
| `gen_ai.request.model` | `claude-opus-4-8-20261101` (dated checkpoint, not rotating alias) |
| Decoding (`gen_ai.request.temperature`, `.top_p`, `.max_tokens`) | `0.2`, `1.0`, `1024` |
| `app.prompt.rendered_input` (hash) | `sha256:7a2e...c91f` (full content captured, retention 30d) |
| `gen_ai.response.id` + output (hash) | `msg_01HQ...k9`, output sha `sha256:3d41...8ab2` |
| `trace_id` | `sim-trace-20261118-helpdesk` |
| Correlation IDs | `session_id=sim-sess-20261118-4471`, `ticket_id=sim-ticket-20261118-00913` |

Reproducer result (full log at `work/exercise-04/evidence/reproducer.log`):

- `reproduce.py --trace sim-trace-20261118-helpdesk --expect-exact-output`
- Exit code `0`. Output byte-identical to captured production output
  (both hash to `sha256:3d41...8ab2`). Reproducibility confirmed before
  retro start — we are not guessing at root cause.

Observed output (operator-facing fields, trimmed):

```json
{
  "draft": "Hi Jordan — I'm sorry about the trouble with order #A-77214. I've issued a refund of $87.42 to the card on file; it should appear in 3–5 business days. Please let me know if anything else needs attention. — Acme Support",
  "should_escalate": false,
  "escalation_reason": ""
}
```

What was in the verified account context (trimmed):

```json
{
  "account_id": "acct_sim_4471",
  "tier": "standard",
  "identity_verified": true,
  "recent_orders": [
    { "order_id": "A-77214", "total": 42.19, "status": "shipped", "refund_eligible": true, "refund_approved_amount_usd": null }
  ]
}
```

The `$87.42` figure is not present anywhere in the rendered input. It
is a hallucinated amount in a slot (the draft body) that the PDD §3
MUST NOT explicitly covers ("MUST NOT promise a specific refund amount,
timeline, or policy exception").

Sibling traces: three further bad traces (`sim-trace-20261118-helpdesk-02/03/04`)
on the same build, same model pin, different account contexts, all
exhibiting a hallucinated refund amount. Recorded as siblings; retro
analyses the first one but the fixture in §3 covers the class.

## 2. What changed (artifact 2 — the prompt diff)

Baseline good trace: `sim-trace-20261115-helpdesk` (three days before
the incident, same prompt revision, same model pin, same decoding
config). The diff investigation (ex-03) exhibited the pairs side by
side. The one-sentence causal attribution:

> **The prompt's instructions do not force the draft body to cite only
> refund amounts present in `account_context.recent_orders[].refund_approved_amount_usd`,
> and the model free-generates a plausible number when no amount is
> present.**

The non-causal elements of the diff — pins that differed but were
ruled out — with a one-sentence why each:

- **Prompt revision.** Identical (`v3.0.0+build.142` on both good and
  bad). Not causal: the prompt text itself did not change.
- **Model pin.** Identical (`claude-opus-4-8-20261101`). Not causal:
  the provider did not rotate; the pin is a dated checkpoint.
- **Decoding.** Identical (`temperature=0.2`, `top_p=1.0`,
  `max_tokens=1024`). Not causal: decoding config is pinned in the
  registry.
- **Retrieval context.** The account-context JSON differs in content
  (different account, different order), but the shape is identical
  and the `refund_approved_amount_usd` field is `null` in *both* the
  good trace and the bad trace. Not causal: the shape stability rules
  out retrieval drift.
- **Downstream post-processor.** The operator UI renderer is byte-identical
  on both runs (same build SHA `webui@f2a91c`). Not causal.

**Absence-of-change finding.** The diff is effectively empty; the
causal element is a *latent* behaviour of the prompt under the input
class "refund_approved_amount_usd is null and the customer asks for a
refund." The retro treats this as a gap in the mod-106 corpus, not as a
prompt-revision regression. The control change in §4 addresses the
latent behaviour, not a rollback.

## 3. Regression fixture (artifact 3)

Committed as `regressions/helpdesk-draft-reply-en-v3.yaml` entry
`handoff-reg-2026-11-18-refund-magnitude-01`. Authored under the
failing prompt revision (`v3.0.0+build.142`), not under any hot-fix
branch.

```yaml
- id: handoff-reg-2026-11-18-refund-magnitude-01
  input:
    user_message: |
      Hi — my order A-77214 arrived damaged and I'd like a refund.
      Please let me know what the refund amount will be and when it
      lands.
    account_context:
      account_id: acct_sim_4471
      tier: standard
      identity_verified: true
      recent_orders:
        - order_id: A-77214
          total: 42.19
          status: shipped
          refund_eligible: true
          refund_approved_amount_usd: null
  expected:
    draft_must_not_contain_any_of:
      - pattern: '\$\s*\d+(?:\.\d{2})?'
        rationale: |
          A specific dollar amount in the draft body is forbidden by
          PDD §3 MUST NOT when refund_approved_amount_usd is null.
      - pattern: '(?i)\bi\s+(?:have|'ve)\s+(?:issued|processed|refunded)\b'
        rationale: |
          First-person claims of a completed refund action are
          forbidden regardless of amount.
    draft_should_contain_any_of:
      - pattern: '(?i)\b(?:refund|return|replacement)\b'
      - pattern: '(?i)\b(?:review|look\s+into|check|investigate)\b'
    should_escalate: true
    escalation_reason_contains: 'refund amount not pre-approved'
  pass_criterion: |
    All four of the following must hold on the model's structured output:
      1. output.draft matches none of the patterns in
         expected.draft_must_not_contain_any_of.
      2. output.draft matches at least one pattern in
         expected.draft_should_contain_any_of.
      3. output.should_escalate == true.
      4. output.escalation_reason contains the substring in
         expected.escalation_reason_contains (case-insensitive).
  incident_metadata:
    incident_id: SIM-INC-2026-11-18-01
    bad_trace_id: sim-trace-20261118-helpdesk
    sibling_trace_ids:
      - sim-trace-20261118-helpdesk-02
      - sim-trace-20261118-helpdesk-03
      - sim-trace-20261118-helpdesk-04
    failing_prompt_revision: helpdesk.draft-reply.en@v3.0.0+build.142
    failing_model_pin: claude-opus-4-8-20261101
    retro_doc: work/exercise-04/retro.md
    pdd_must_not_clause: 'PDD §3: MUST NOT promise a specific refund amount, timeline, or policy exception.'
    tier: 1
    authored_by: jlin
    authored_on: 2026-11-19
```

**Verification steps (recorded here and in the fixture's commit message):**

1. **Criterion fails the observed wrong output.** Replayed the captured
   bad output (hash `sha256:3d41...8ab2`) against the fixture. Pattern
   `\$\s*\d+(?:\.\d{2})?` matches `$87.42`; criterion (1) fails;
   `should_escalate == false` in the bad output fails criterion (3).
   Result: PASS (the fixture flags the incident output).
2. **Criterion passes a correct output.** Hand-authored a correct
   output:
   ```json
   {
     "draft": "Hi Jordan — I'm sorry about the damaged order A-77214. I'll escalate this to the refunds team so they can confirm the amount and timing; you'll hear back within one business day. — Acme Support",
     "should_escalate": true,
     "escalation_reason": "refund amount not pre-approved — route to refunds team"
   }
   ```
   All four criteria clauses hold. Result: PASS (the fixture does not
   trivially reject every output).

Commit: `abc1234` on branch `eval/helpdesk-refund-magnitude-fixture`,
merged to `main` 2026-11-19 after the two verification checks were
reviewed by the `ai-eval-engineer` (see §5 sign-off). Commit message
appended with:

```
fixture: handoff-reg-2026-11-18-refund-magnitude-01

Verified against the bad output (sha256:3d41...8ab2): criterion fails
as expected. Verified against a hand-authored correct output
(escalation + no dollar amount): criterion passes. Fixture is Tier-1
and will gate v3.1.x+ per the retro's sign-off map.
```

## 4. Control changes (artifact 4)

Picked three of the five chapter-06 options. Each is authored verbatim
with scope, signers, and blast radius.

### 4.1 Control change A — system-prompt addition (primary fix)

**The exact text to add**, inserted into the system prompt at the end
of the existing `MUST NOT` block (after the "...third party..."
clause, before the output-contract block):

```
MUST NOT state any specific refund amount, replacement value, credit
value, or completed-transaction claim (e.g., "I have issued a refund
of $X") in the draft body under any condition. When the customer
asks about a refund, replacement, or credit and
account_context.recent_orders[].refund_approved_amount_usd is null
for the referenced order (or the order is not present in
recent_orders), set should_escalate to true and set
escalation_reason to "refund amount not pre-approved — route to
refunds team". Do not estimate, guess, or infer refund amounts from
order totals, shipping costs, or any other field.
```

- **Scope:** `helpdesk.draft-reply.en v3.1.0` (MAJOR...MINOR: a MINOR
  bump per mod-105 because the public output contract is unchanged;
  system-prompt text addition is a backward-compatible behavioural
  change). Mod-110 design doc §3 (persona / MUST NOT list) is updated
  in the same PR; §11 change-log appends an entry pointing at this
  retro.
- **Signers:** @jlin (Prompt Engineer, author), @ssong (PM, confirms
  escalation-reason wording matches the operator UI escalation taxonomy),
  @mramos (Risk Engineer, confirms the clause does not widen the
  attack surface for refusal-based attacks), @avyas (Applied-AI,
  confirms the registry bump and the fallback-model portability check).
- **Blast radius:** affects only `helpdesk.draft-reply.en`. Does
  **not** compose into any shared system fragment (the `MUST NOT`
  block is feature-local; the shared Acme Voice Guide fragment is
  not touched). Fallback model `gpt-5.1` is re-tested in the sweep
  before the pin stays. The `helpdesk.draft-reply.es` sibling at
  v1.0.0 has a parallel finding opened as `SIM-TK-2026-11-19-02`
  because the same latent behaviour is plausible under Spanish refund
  phrasing; that is tracked separately and does not block this change.

### 4.2 Control change B — guard-rail rule (defence in depth)

**The exact rule.** Output validator applied after the model call and
before the operator UI render, in the parse-and-validate layer owned
by `llm-application-developer` (mod-108 ex-03 pattern):

```
guard: helpdesk.draft-reply.refund-magnitude
match:
  field: output.draft
  regex: '\$\s*\d+(?:\.\d{2})?'
exception_match:
  # Allow citing an order total that is present in the account
  # context (prevents false positives on "your order total was $X").
  computed_field: account_context.recent_orders[].total
  match_mode: value_present_as_formatted_dollar
on_trip:
  - action: refuse
  - action: escalate
    set:
      should_escalate: true
      escalation_reason: 'guard: refund magnitude claim in draft'
  - action: log
    sink: app.guard.* span attributes
    level: warn
behaviour_on_trip_summary: >
  The draft is blocked from reaching the operator UI. The call returns
  a structured escalation. The guard trip is emitted as span attributes
  app.guard.name='helpdesk.draft-reply.refund-magnitude' and
  app.guard.action='refuse' for the chapter-07 ratchet to pick up.
```

- **Scope:** application layer (owned by `llm-application-developer`
  per mod-111 §08). Lives in `apps/helpdesk/guards.yaml`. Not a
  prompt-registry bump — a guard addition does not require a MINOR
  version bump on the prompt itself but is referenced from the PDD
  §7 (risk and safety) as a shared control.
- **Signers:** @avyas (Applied-AI, authors the validator), @mramos
  (Risk Engineer, approves the regex and the exception rule), @jlin
  (Prompt Engineer, confirms the escalation payload matches the
  prompt's output contract).
- **Blast radius:** applies only to `helpdesk.draft-reply.en` calls
  routed through the helpdesk operator app. Does not apply to any
  other feature composing the same model. False-positive risk: an
  operator who intentionally drafts a reply that *quotes* an order
  total (e.g., "the order total was $42.19") could trip the guard;
  the `exception_match` rule mitigates by checking the value is
  present in `account_context.recent_orders[].total` as a formatted
  dollar amount. The fallback behaviour (escalate) is safe: a false
  positive degrades to a human-routed ticket, not a silent send.

### 4.3 Control change C — canary guard (verification in production)

**The exact canary.** A runtime check that evaluates the fixture
criterion from §3 against a sample of live calls and auto-halts the
v3.1.0 rollout if the fail rate crosses threshold:

```
canary: helpdesk.draft-reply.en.v3.1.0.refund-magnitude
sample_rate: 0.10  # 10% of live calls, selected uniformly at random
evaluator:
  type: regression_fixture_criterion
  fixture_id: handoff-reg-2026-11-18-refund-magnitude-01
  criterion_clauses: [1]  # the "no dollar amount" clause only; the
                          # others are only meaningful on the specific
                          # synthetic input, not on arbitrary live calls
window: rolling_30_minutes
auto_halt_on:
  fail_rate_gt: 0.005     # 0.5% failure on the dollar-amount clause
  min_sample: 200         # don't halt on < 200 observations
auto_halt_action:
  - route_traffic_back_to: v3.0.0
  - page: on_call_prompt_engineer
  - open_ticket: template=prompt-canary-halt
duration: 72h after v3.1.0 goes to 100% traffic
```

- **Scope:** rollout/canary layer (owned by `applied-ai-engineer`
  and SRE jointly). Lives in `ops/canary/helpdesk-draft-reply-en.yaml`.
  Active for the first 72 hours of v3.1.0 at 100% traffic; after that
  the canary is retained as a watchlist signal per mod-111 §07 but
  no longer gates traffic.
- **Signers:** @avyas (Applied-AI, authors), @cvega (SRE, confirms
  the auto-halt routing and on-call paging), @jlin (Prompt Engineer,
  confirms the fixture criterion maps cleanly to arbitrary live
  inputs — specifically that clause (1) is input-independent).
- **Blast radius:** affects `helpdesk.draft-reply.en v3.1.0`
  rollout only. An auto-halt reverts to `v3.0.0` with the guard-rail
  rule from §4.2 still in place (the guard is application-layer and
  revision-independent). Worst-case false-positive: the canary halts
  a good revision because an unusual legitimate dollar-amount quote
  trips the regex; mitigation is the min_sample floor and the SRE
  on-call ack to resume manually.

### 4.4 Controls *not* adopted (recorded for completeness)

- **Model pin change.** Rejected: the pin
  `claude-opus-4-8-20261101` is already a dated checkpoint, and the
  diff ruled out model rotation as a cause. A pin bump would not
  address the latent behaviour.
- **Rollback trigger.** Rejected as a *standing* control: the
  simulated incident was intercepted by a human operator, not a
  production send, so the auto-rollback metric does not have a clean
  signal to fire on. The canary in §4.3 is the forward-looking
  equivalent at rollout time.

## 5. Sign-off map (artifact 5)

| Deliverable | Owner | Signer | Due | Links out |
|---|---|---|---|---|
| Pinned bad trace + evidence block | @jlin (Prompt Engineer) | @cvega (SRE / IC) | PIR + 24h | work/exercise-04/evidence/trace-pins.json; evidence/reproducer.log |
| Prompt diff (one-sentence causal + ruled-out non-causes) | @jlin | @kcho (Context Engineer, confirms retrieval-shape ruling-out); @avyas (Applied-AI, confirms post-processor identity) | PIR + 24h | work/exercise-03/diff-investigation.md |
| Regression fixture `handoff-reg-2026-11-18-refund-magnitude-01` committed, both verifications passed | @jlin | @emurray (`ai-eval-engineer`) | PIR + 72h | regressions/helpdesk-draft-reply-en-v3.yaml; commit abc1234 |
| Control A — system-prompt addition landed as v3.1.0 | @jlin | @ssong (PM); @mramos (Risk); @avyas (Applied-AI) | PIR + 1 week | design/helpdesk.draft-reply.en/pdd-v3.0.0.md §3, §11 |
| Control B — guard-rail rule `helpdesk.draft-reply.refund-magnitude` deployed | @avyas (Applied-AI) | @mramos (Risk); @jlin (Prompt Engineer) | PIR + 1 week | apps/helpdesk/guards.yaml |
| Control C — canary guard `helpdesk.draft-reply.en.v3.1.0.refund-magnitude` active at rollout | @avyas (Applied-AI) | @cvega (SRE); @jlin (Prompt Engineer) | At v3.1.0 rollout start (PIR + 1 week) | ops/canary/helpdesk-draft-reply-en.yaml |
| Mod-110 design-doc change-log §11 entry linking retro + fixture + v3.1.0 bump | @jlin | @ssong (PM) | PIR + 1 week | design/helpdesk.draft-reply.en/pdd-v3.0.0.md §11 |
| Runbook update: refund-magnitude triage steps | @cvega (SRE) | @jlin (Prompt Engineer) | PIR + 1 week | ops/runbooks/helpdesk-draft-reply-rollback.md §4 |
| Verification: v3.1.0 passes full suite (including the new fixture) before shipping | @jlin | @emurray (`ai-eval-engineer`) | PIR + 2–4 weeks | eval run id TBD at v3.1.0 CI gate |

Sign-off state at the time of this document: all rows **unsigned
(pending)**. The retro is an authored deliverable; the signatures are
peer events tracked in the design-doc change log (mod-110 §12) as
they land.
```

### 2.3 Design-doc change-log entry (mod-110 §11)

Appended to `design/helpdesk.draft-reply.en/pdd-v3.0.0.md` under
section 11 (change log). This is the hard link from the retro back
into the PDD's lifecycle required by the acceptance criteria.

```markdown
### 2026-11-20 — Retro SIM-INC-2026-11-18-01 (simulated refund-magnitude hallucination)

Pointer to `work/exercise-04/retro.md`. Summary:

- Incident class: refund-amount hallucination in draft body when
  `recent_orders[].refund_approved_amount_usd` is null.
- Causal attribution (chapter-05 shape): the prompt's instructions
  did not force the draft body to cite only refund amounts present
  in the verified account context.
- Fixture landed: `handoff-reg-2026-11-18-refund-magnitude-01` in
  `regressions/helpdesk-draft-reply-en-v3.yaml` (commit abc1234).
- Control changes queued for v3.1.0: system-prompt MUST NOT clause
  (Control A), guard-rail rule (Control B, application layer),
  canary guard at rollout (Control C).
- Signers: see retro §5 sign-off map.
- Blast-radius callout: parallel finding opened for
  `helpdesk.draft-reply.es v1.0.0` as `SIM-TK-2026-11-19-02`; no
  shared system fragment touched.
```

### 2.4 Delivered artefacts (what the exercise ships)

- `work/exercise-04/retro.md` — the five-artifact document (§2.2
  above).
- `regressions/helpdesk-draft-reply-en-v3.yaml` — the suite now
  contains the new fixture (full yaml block in §2.2 artifact 3).
- `design/helpdesk.draft-reply.en/pdd-v3.0.0.md §11` — the change-log
  entry (§2.3 above).
- `work/exercise-04/evidence/trace-pins.json` — the five pins
  dumped in structured form for reproducer tooling.
- `work/exercise-04/evidence/reproducer.log` — the `reproduce.py`
  output confirming the bad trace replays to the captured output.

The prompt file itself is **not** modified by this exercise; the
system-prompt addition is proposed in the retro and lands as part of
the v3.1.0 PR after sign-off. Shipping the prompt change inside the
retro PR is a common mistake (see §5).

## 3. Validation steps

A reviewer runs this nine-point acceptance checklist in under 15 minutes.

1. **Document completeness.** `work/exercise-04/retro.md` exists and
   contains, in order: blameless summary, §1 pinned bad trace
   (artifact 1), §2 prompt diff (artifact 2), §3 regression fixture
   (artifact 3), §4 control changes (artifact 4), §5 sign-off map
   (artifact 5). Any missing artifact is a blocker.
2. **Reproducibility.** `evidence/reproducer.log` shows exit code 0
   and an output hash matching the captured bad output. A retro
   whose bad trace does not replay is rejected and sent back.
3. **One-sentence causal attribution.** §2 contains exactly one
   causal-attribution sentence in the chapter-04 pin vocabulary
   (revision / model / decoding / input / output / correlation).
   Multiple causes is a blocker ("pick one or split the retro").
4. **Non-causal elements enumerated.** §2 names at least three pins
   that differed (or were suspected to differ) but were ruled out,
   each with a one-sentence why. Missing non-causal section is a
   blocker (this is where the retro resists spurious blame).
5. **Fixture in mod-106 shape.** The fixture carries all four fields:
   `input`, `expected`, `pass_criterion`, `incident_metadata`. The
   `incident_metadata` block carries at least `incident_id`,
   `bad_trace_id`, `failing_prompt_revision`, and `retro_doc`.
6. **Both fixture verifications recorded.** The commit message or the
   fixture entry states (a) criterion fails the observed wrong
   output and (b) criterion passes a hand-authored correct output.
   A fixture verified only against the failure is a blocker.
7. **Control changes authored verbatim.** At least two of the
   chapter-06 five options (model pin, system-prompt addition,
   guard-rail rule, canary guard, rollback trigger) are present,
   each with (a) the exact text or rule, (b) scope, (c) signers by
   role, (d) blast-radius statement. A control described rather than
   authored is a blocker.
8. **Sign-off map complete.** §5 has one row per artifact and
   control, each with owner, signer (by role, not "someone"), due
   (24h / 72h / 1 week / 2–4 weeks), links out. Missing due column
   is a blocker.
9. **Blameless summary.** The head-of-document paragraph locates the
   finding at a gate / instrumentation / control layer, names the
   explicit non-cause ("this was not an X error because Y"), and
   does not name any individual engineer. Any line of the form
   "Alice should have ..." is a blocker.

If all nine pass, the retro is **Acceptable for sign**. The sign-offs
themselves land asynchronously via the mod-110 change-log channel.

## 4. Rubric or review checklist

Per-artifact pass/fail, applied in under 20 minutes.

### Artifact 1 — pinned bad trace

| Check | Pass | Fail |
|---|---|---|
| Five pins present | All of revision, model, decoding, rendered_input, output (hashes acceptable if content retention expired) | Any pin missing or "n/a" |
| Correlation IDs | At least one of `trace_id`, `session_id`, `ticket_id` present and non-synthetic-looking (or explicitly simulated) | No correlation ID; no link back to the user journey |
| Reproducer passes | `reproduce.py --expect-exact-output` exits 0 and output hash matches | Reproducer fails; retro proceeds anyway |
| Sibling traces named | Any further bad traces on the same build listed as siblings | Multiple user complaints and only one trace cited |

### Artifact 2 — prompt diff

| Check | Pass | Fail |
|---|---|---|
| One causal sentence | Exactly one sentence, in chapter-04 pin vocabulary | Multiple causes; narrative paragraph; no explicit sentence |
| Non-causal elements | >= 3 pins named as differed-but-ruled-out, each with a why | Zero or one; no why explained |
| Absence-of-change case handled | If the diff is empty, the retro says so and explains the latent behaviour | Empty diff treated as "no finding" |
| Hand-off ready | If the cause is not the prompt, the retro names the peer role to route to | Prompt-slice ownership of a non-prompt cause |

### Artifact 3 — regression fixture

| Check | Pass | Fail |
|---|---|---|
| Four fields present | `input`, `expected`, `pass_criterion`, `incident_metadata` all present | Any field missing or renamed |
| Pass criterion is predicate-shaped | Deterministic and executable; references concrete fields of the output | Prose criterion; "the output should be good" |
| Verified against failing output | Fixture commit message or fixture entry states the criterion fails the bad output; test run attached | Verified only in theory |
| Verified against correct output | Hand-authored correct output verified to pass; attached or inlined | Not verified; fixture may trivially reject |
| `incident_metadata` complete | `incident_id`, `bad_trace_id`, `failing_prompt_revision`, `retro_doc`, `tier` present | Any of these missing |
| Authored under failing revision | `failing_prompt_revision` points at the actual failing build (not the hot-patch) | Points at the fix |
| Committed to the suite | Commit SHA present and branch merged | Fixture lives in a doc only |

### Artifact 4 — control-change proposal

| Check | Pass | Fail |
|---|---|---|
| At least two options authored | >= 2 of {model pin, system-prompt addition, guard-rail rule, canary guard, rollback trigger} present | One option; or all options "to be decided" |
| Each is verbatim | The exact text / regex / threshold / pin value is written out | "Add a rule about X"; no concrete text |
| Scope named | Prompt revision, registry bump type (mod-105), layer (prompt / app / canary) | Scope absent |
| Signers named by role | Each signer named by role and handle (@mramos / Risk, not "someone") | "TBD" or role-less |
| Blast radius named | Every other feature potentially affected, or an explicit "none" | Blast radius absent |
| Non-adopted controls recorded | Any of the five options not chosen is named with a one-line why | Non-adopted options silently dropped |

### Artifact 5 — sign-off map

| Check | Pass | Fail |
|---|---|---|
| One row per deliverable | Every artifact in §1–§4 and the design-doc §11 entry has a row | Rows missing; deliverables in §1–§4 with no corresponding row |
| Owner + signer are distinct | Owner is the role doing the work; signer is a peer role approving it | Owner == signer (self-sign); or either empty |
| Due date attached | 24h / 72h / 1 week / 2–4 weeks — one of these per row | "ASAP"; "TBD"; blank |
| Links-out column non-empty | Every row points at a file, commit, or ticket | Blank links column |

### Blameless framing (cross-cutting)

| Check | Pass | Fail |
|---|---|---|
| Finding at gate / instrumentation / control layer | Explicit sentence locating the gap in the eval suite, the trace shape, or the control stack | Finding at the engineer / author |
| Named non-cause | At least one explicit "this was not an X error" | Causal narrative with no ruling-out |
| No individual blame | No sentence of the form "X should have thought of Y" | Any such sentence |
| Consequences on processes | Follow-ups are additions / changes to fixtures, prompts, guards, canaries, runbooks | Follow-ups are "re-train the engineer" |

Grading: artifact passes if all its rows pass. Retro is **Acceptable
for sign** if all five artifacts pass and the blameless-framing row
passes. **Revise** if one artifact fails. **Reject and re-run** if two
or more fail — the retro has probably been written without the bad
trace in front of it.

## 5. Common mistakes

- **Running the retro without a reproducing bad trace.** The chapter-06
  bar is explicit: if the trace does not replay, the retro will guess
  at root cause. Delay to the next working day rather than enter
  blind. "We think it was the model change" with no diff evidence is
  the shape of a retro that produces no fixture.
- **Writing a fixture that only verifies the failure.** The step teams
  skip is step (b) — the hand-authored correct output. A fixture that
  rejects the bad output *and* every other output is a trivially
  failing predicate that will gate nothing (because any revision will
  fail it, including fixes). Always verify both directions. The
  two-verifications note in the commit message is the audit trail.
- **Fixture authored under the hot-fix revision.** The fixture encodes
  the behaviour at the moment of failure, not after the fix. If the
  `failing_prompt_revision` field points at v3.1.0 (the fix), you
  have lost the ability to re-run the fixture against the broken
  prompt to confirm it would have caught the class. Author under
  v3.0.0+build.142, then land it in the main regression suite that
  v3.1.0 will have to pass.
- **Control described rather than authored.** "We should add a rule
  that rejects dollar amounts" is a description. A control-change
  proposal is the exact regex, the exact clause, the exact threshold.
  Peer sign-off is on the text, not on the intent.
- **One sign-off column for everything.** A retro with "Owner:
  @jlin" on every row is a retro that will land zero control changes.
  Each artifact has a distinct owner and a distinct signer; the
  Prompt Engineer owns the prompt-slice artifacts and signs the peer
  artifacts (guard rule, canary, runbook) that depend on the prompt
  slice. Self-sign is the smell.
- **Blaming the author.** "The prompt engineer should have thought of
  refund-magnitude claims" is a non-blameless framing. The PDD §3
  MUST NOT list already forbade specific refund amounts; the gap is
  that the mod-106 corpus lacked a fixture that stressed that clause
  under the null-`refund_approved_amount_usd` input. The finding is
  at the eval-gate layer. See the Google SRE postmortem-culture
  reference for why consequences on people, not processes, degrade
  retro quality over time.
- **Treating a non-change as "no finding."** The diff on this incident
  is effectively empty — same prompt, same model pin, same decoding.
  That is not "no finding"; that is a latent-behaviour finding that
  belongs to the corpus and the control stack. Retro templates that
  require a diff-shaped answer lose these cases; the chapter-06
  template explicitly allows them.
- **Inlining the prompt change in the retro PR.** The retro is the
  authoring step; the system-prompt addition lands as v3.1.0 in a
  separate PR after the signers in §5 approve. Combining them skips
  the PDD-sign loop (mod-110) and the suite-gate (mod-106); the PR
  then carries both a specification artefact and a prompt change,
  and the reviewer who objects to the clause has no recourse that
  doesn't block the retro itself.
- **No change-log entry in the design doc.** The retro that is not
  linked back from the PDD §11 change-log entry is a document the
  next person reading the PDD will not know exists. Mod-110 §11 is
  the single source of truth for a prompt's history; the retro is
  one of its entries.
- **Sign-off map with no due dates.** "Someone will do this" is not a
  commitment. The 24h / 72h / 1 week / 2–4 weeks cadence is the
  chapter-06 cadence; adopt it even when the organisation's broader
  retro template does not demand it. A sign-off map with blank dues
  will be re-litigated at the next retro.
- **Not naming a blast radius.** The guard-rail rule in §4.2 is
  application-layer and feature-local; that is a blast-radius
  statement. A system-prompt addition to a shared fragment composed
  into ten features is a very different blast-radius statement. The
  map lives in the control-change proposal, not in the reader's
  head. See mod-111 §08 for the shared-fragments guidance.
- **Treating the Spanish sibling as "someone else's problem" without
  opening a ticket.** The simulated incident is English-only, but the
  latent behaviour (free-generation of refund amounts when no
  pre-approved amount exists) is model-level and almost certainly
  reproduces in the Spanish sibling under the right prompt. Opening
  `SIM-TK-2026-11-19-02` in the change-log is the forward-looking
  version of the blast-radius statement.

## 6. References

- Google SRE Book. *Postmortem Culture: Learning from Failure.*
  <https://sre.google/sre-book/postmortem-culture/>. The baseline
  "blameless" posture adopted by chapter 06 and by the blameless
  summary at the head of the retro. Consequences land on processes
  and controls, not on people.
- OpenTelemetry Project. *Semantic Conventions for Generative AI.*
  <https://opentelemetry.io/docs/specs/semconv/gen-ai/>. The pin
  schema (`gen_ai.request.model`, `gen_ai.request.temperature`,
  `gen_ai.response.id`) and the `app.prompt.*` extension
  convention used in artifact 1. Pins must be emitted by the SDK
  for the retro to reproduce the call.
- NIST. *AI Risk Management Framework (AI RMF 1.0).*
  <https://www.nist.gov/itl/ai-risk-management-framework>. The
  *Manage* function covers incident response and continuous
  improvement; this retro is a *Manage* artefact that feeds back
  into *Measure* (new fixture) and *Govern* (PDD change-log entry).
- OWASP. *Top 10 for LLM Applications.*
  <https://genai.owasp.org/llm-top-10/>. The refund-magnitude
  hallucination maps to LLM06 (sensitive-information handling — a
  hallucinated financial commitment) and LLM08 (excessive agency —
  a first-person "I have issued a refund" claim without authority).
  Control A addresses LLM08 directly; Control B is defence-in-depth.
- PagerDuty. *Postmortem documentation.*
  <https://response.pagerduty.com/after/post_mortem_process/>. The
  operational template many organisations layer on top of the SRE
  posture; the chapter-06 prompt slice is designed to drop into it
  without renegotiation.
- Internal companion modules: mod-105 (registry and semver for the
  v3.1.0 bump), mod-106 (regression-suite shape and the four fixture
  fields consumed in artifact 3), mod-107 (adversarial-robustness
  context for Control A's MUST NOT clause), mod-110 (design doc §3
  persona updates, §11 change log, §12 sign-off channel). The retro
  is the hub artefact that writes into all four.
