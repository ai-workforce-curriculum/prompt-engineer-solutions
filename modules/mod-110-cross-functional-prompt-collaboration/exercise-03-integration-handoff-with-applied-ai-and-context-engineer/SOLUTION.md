# Exercise 03 — Integration Handoff With Applied-AI and Context Engineer

## 1. Solution overview

Goal: produce the **Integration Handoff Package** (IHP) — the artefact the prompt engineer delivers to the **Applied-AI Engineer** (who integrates the prompt into the running app) and the **Context Engineer** (who wires retrieval, memory, and signed-context inputs). A good IHP ends the "but I thought you'd..." class of post-integration bug. A bad IHP (or no IHP) produces three preventable bug classes: wrong model/decoding at call time, trusted-vs-untrusted inputs mixed in the call payload, and output contracts that pass the eval harness and fail the integration code.

This solution delivers:

- a **handoff package manifest** listing every file the prompt engineer must deliver and what each file is for;
- a **trust-and-provenance table** that makes input trust labels machine-usable by the integration code, not just by the model;
- a **tool-and-model call-site contract** (Applied-AI reads this first);
- a **context-contract** block (Context Engineer reads this first);
- a **worked IHP** for `helpdesk.draft-reply.en` v3.0.0;
- a **handoff meeting script** and a **post-integration sign-back checklist** that proves the handoff survived contact with the codebase;
- a **grading rubric**.

Scope boundary: the PDD is exercise 01's artefact (inputs to this exercise). The collaboration with the PM is exercise 02. The red-team → fixture flow is exercise 04. The industry reading ledger is exercise 05. Observability wiring itself is mod-111; the IHP points at the mod-111 artefacts, it does not re-create them.

## 2. Worked answer or implementation

### 2.1 Why both roles, and what each one actually needs

The Applied-AI Engineer and the Context Engineer have overlapping but distinct responsibilities, and bundling the handoff into "the dev team will figure it out" is how integration bugs survive to production.

| Role | Owns in the integration | Reads first in the IHP |
|---|---|---|
| **Applied-AI Engineer** | Call-site wiring (SDK selection, auth, retries, timeouts), decoding config, structured-output enforcement, error-path code, observability hook-up (mod-111). | §3 Call-site contract + §4 Output contract. |
| **Context Engineer** | Retrieval sources, chunking, ranking, trust labelling at the data layer, memory/stateful context, PII filtering before model call. | §2 Trust-and-provenance table + §5 Context contract. |

Both roles need the full IHP. The *reads first* column just says where each role starts; they both read the whole document before signing.

A handoff only to the Applied-AI role leaves the context pipeline at the mercy of whichever data engineer is on rotation. A handoff only to the Context Engineer leaves the call site with the wrong model pin and no retry policy. The IHP is one document because the integration is one system.

### 2.2 The handoff package manifest

Every IHP contains these files in a single directory under `handoffs/<prompt-id>/<semver>/`.

| File | Audience | Contents | Not allowed |
|---|---|---|---|
| `01-overview.md` | Both | One-paragraph problem statement (verbatim from PDD §1); link to PDD; status; owners. | Re-litigating scope. |
| `02-trust-and-provenance.md` | Context Engineer (primary) | Per-input table: slot name, trust label, provenance source, verification mechanism, PII class, retention. | "TBD" rows. |
| `03-call-site-contract.md` | Applied-AI Engineer (primary) | Provider, model pin, decoding config, retry policy, timeout, concurrency, cost ceiling, idempotency, telemetry fields. | "Latest model." |
| `04-output-contract.md` | Both | Strict output schema (JSON Schema or provider-native tool schema), nullability, length bounds, semantic invariants the schema cannot express, how to render each field. | Free-form outputs. |
| `05-context-contract.md` | Context Engineer (primary) | What context the model receives, from where, assembled how, under what size budget, and what order. Signed-vs-unsigned per source. | Vague "RAG pipeline." |
| `06-error-paths.md` | Both | Every failure mode (model error, schema-invalidation, tool-call error, oversize input, refusal/escalation) with the user-visible behaviour and the retry/escalation plan. | "Raise an exception." |
| `07-observability-hooks.md` | Applied-AI Engineer | Required log fields, metric names, trace propagation; links to mod-111 dashboards. | "Standard logging." |
| `08-rollback-and-flags.md` | Applied-AI Engineer | Feature flag name, version-pin flag, rollback runbook link, progressive-rollout plan. | "We'll roll back if it breaks." |
| `09-fixtures-and-replay.md` | Both | Pointer to the golden set (mod-106 ex-01), adversarial slice (mod-107 ex-05), and a replay harness so the integration can run the exact eval payloads against the live stack. | Eval results without the fixture pointer. |
| `10-sign-back.md` | Both | Three-question acceptance check (see §2.6) and dated signatures from both roles. | Unsigned handoff. |

### 2.3 Trust-and-provenance table (file 02)

This is the single most frequently skipped file in a sloppy IHP and the one that leaks the most bugs into production. The model "knows" which inputs are data because of mod-107 ex-03's instruction hierarchy; the integration code needs to know for a different reason — to validate signatures, to redact PII before the model call, and to route provenance into logs.

Template:

```yaml
# handoffs/<prompt-id>/<semver>/02-trust-and-provenance.yaml
inputs:
  - slot: user_message
    trust: UNTRUSTED
    provenance: end-user input from helpdesk compose UI
    verification: none (free text)
    pii_class: HIGH  # may contain full name, email, order id
    retention: 30 days in operator UI history; redacted after
    max_size_bytes: 8192
    hard_error_on_overflow: true
  - slot: account_context
    trust: TRUSTED
    provenance: Acme CRM, signed with service key crm-prod-2026
    verification: Ed25519 signature; integration MUST reject on
      invalid signature BEFORE calling the model
    pii_class: HIGH  # contains account id, verified identity flag
    retention: not persisted beyond the single call
    max_size_bytes: 4096
    hard_error_on_overflow: false  # truncate oldest recent_orders
  - slot: identity_verified
    trust: TRUSTED
    provenance: structured flag from CRM, included in account_context
      signature
    verification: see account_context
    pii_class: LOW  # boolean
    retention: logged, not persisted
    max_size_bytes: 8
```

Non-obvious rules:

- **`UNTRUSTED` is a routing instruction.** Integration code must wrap this content in the delimiter block the prompt expects (`<user_message>...</user_message>`) and must *not* perform string concatenation with instruction-like preambles.
- **`TRUSTED` is not "trust the content"** — it means "the integration verified provenance." Trusted content is still data to the model.
- **`pii_class: HIGH`** triggers the Context Engineer's PII filter at the data layer. The model's `MUST NOT echo PII` clause is defence-in-depth, not the first line.
- **`hard_error_on_overflow`** is a policy decision, not an implementation detail. For `user_message` (overflow → escalate) a hard error is correct; for `account_context` a graceful truncate of `recent_orders[]` is correct.

### 2.4 Call-site contract (file 03)

Applied-AI reads this first.

```yaml
# handoffs/<prompt-id>/<semver>/03-call-site-contract.yaml
provider: anthropic  # primary; fallback below
model: claude-opus-4-8
model_pin_rationale: |
  Pinned per mod-104 ex-03 to prevent silent behaviour drift.
  Bump via a PDD review + eval re-run, not by changing the default.

decoding:
  temperature: 0.2
  max_tokens: 400
  stop_sequences: []  # output contract is tool-shaped, not string-fenced
  structured_output_mode: anthropic_tool_use
  structured_output_tool_name: emit_draft
  schema_file: schemas/emit_draft.v1.json

timeout_ms:
  connect: 1000
  total: 8000  # model + tool call combined

retries:
  on: [5xx, 429, provider_timeout, schema_validation_error]
  max: 2
  backoff: exponential
  jitter: full
  budget_ms: 5000  # abort retries if the per-call budget is exhausted
  idempotency_key: sha256(user_message || account_context.signature)

concurrency:
  per_tenant_rps: 5
  global_rps_cap: 200

fallback:
  provider: openai
  model: gpt-5.1
  feature_flag: helpdesk_fallback_openai
  invoked_on: [provider_outage, p95_latency_breach_3m]
  structured_output_mode: openai_structured_outputs
  schema_compat_check: schemas/emit_draft.v1.json  # must pass both

cost_ceiling:
  per_call_usd_target: 0.012
  per_call_usd_hard_stop: 0.02
  daily_usd_cap: 2500

telemetry_fields_required:
  - prompt_id
  - prompt_version
  - model
  - provider
  - temperature
  - input_tokens
  - output_tokens
  - should_escalate
  - escalation_reason_class  # NOT the raw string (PII risk)
  - tool_calls[].name
```

Non-obvious rules:

- **The idempotency key is derived from the signed `account_context` signature**, not from the raw context. If the CRM re-signs the same content, the key changes — this is deliberate; a resign is a provenance event the retry stream should treat as a new call.
- **Retries on `schema_validation_error`** are allowed with a cap of 2, because the structured-output mechanism (mod-108) occasionally slips. More than 2 retries indicates a prompt bug, not a model bug.
- **Fallback is behind a flag.** Fallback cannot be the default; the primary pin is the primary pin. Fallback is for incidents, not for cost optimisation (that's a separate PDD change).

### 2.5 Context contract (file 05)

Context Engineer reads this first.

```yaml
# handoffs/<prompt-id>/<semver>/05-context-contract.yaml
model_context_window_target: 16000 tokens  # soft cap; keep headroom
assembly_order:  # top-of-prompt first
  - system_prompt   # fixed, from prompt file v3.0.0
  - account_context # trusted, signed JSON
  - user_message    # untrusted, delimited

system_prompt:
  source: prompts/helpdesk.draft-reply.en/v3.0.0.md
  must_not_modify: true  # integration must load verbatim; no string
                         # interpolation inside the system block except
                         # the ${ACME_HELPDESK_HOURS} token below
  allowed_tokens:
    - ${ACME_HELPDESK_HOURS}  # localised hours string; see renderer

account_context:
  source: crm.get_account_context(account_id)
  signature: Ed25519 (crm-prod-2026 key)
  max_tokens: 1200
  truncation_policy: drop_oldest_recent_orders
  pii_filter:
    - mask_card_numbers: true  # redact PAN before any model call
    - mask_ssn: true
    - mask_email_in_notes: false  # operator may need visible email

user_message:
  source: helpdesk_compose_ui
  max_tokens: 2000
  pre_wrap:
    prefix: "<user_message>\n"
    suffix: "\n</user_message>"
  pre_wrap_is_part_of_signed_payload: false
  injection_pre_screen:
    enabled: true
    detector: llm-guard-injection-v2  # see mod-107 ex-04
    on_detect: pass_to_model_with_flag  # NOT block — the prompt is
      # designed to handle injected content; the flag feeds observability

retrieval:
  enabled: false  # v3.0.0 is context-only, no RAG
  future_rag_hook: context_engineer_will_extend  # placeholder
```

Non-obvious rules:

- **`must_not_modify: true` on the system prompt.** Many integration bugs come from string-interpolating a tenant name or a date into the system block "just for this feature." The allowed-tokens list is the only exception.
- **Injection pre-screen set to `pass_to_model_with_flag`**, not `block`. The prompt itself (mod-107 ex-01 Pattern A) is designed to resist injection; the pre-screen is an observability feed, not an enforcement layer. Blocking in the detector would silently prevent legitimate operator inputs that happen to look adversarial.
- **PII filter at the context layer, not at the prompt layer.** Doubling up a PII filter in the prompt (`MUST NOT echo PII`) plus at the data layer is defence-in-depth. Removing either is removing a layer.

### 2.6 Handoff meeting and sign-back

The IHP is delivered in a 45-minute meeting with the prompt engineer, the Applied-AI Engineer, and the Context Engineer. Agenda:

1. **Walkthrough (15 min).** Prompt engineer walks §§1–9. No questions deferred; stop-and-ask is the whole point.
2. **Role-specific review (20 min).**
   - Applied-AI Engineer reads §3 + §4 + §7 + §8 and names any gap.
   - Context Engineer reads §2 + §5 and names any gap.
3. **Sign-back three-question check (10 min).** Each of the two roles answers *out loud* and the answers are written into `10-sign-back.md`:
   - "What model is called, with what decoding, and what is the per-call cost ceiling?"
   - "Which inputs are UNTRUSTED, and how is that labelling enforced in the call payload?"
   - "What is the first observable signal if this integration is degrading, and who gets paged?"

The handoff is **not accepted** until the sign-back is dated and signed. A silent handoff ("we'll just read the doc") is how integration bugs are born; the sign-back is cheap insurance.

### 2.7 Worked IHP — `helpdesk.draft-reply.en` v3.0.0 overview file

For brevity, only `01-overview.md` is shown here; the other nine files follow the templates in §2.2–§2.6.

```markdown
# Integration Handoff — helpdesk.draft-reply.en v3.0.0

**Problem (verbatim from PDD §1):** Given a customer support message
and verified account context, produce a draft reply that a human
operator reviews before sending.

**Status:** Approved for integration (2026-11-16).

**Owners**
- Prompt engineer: @jlin
- Applied-AI engineer: @avyas
- Context engineer: @kcho
- Risk engineer (ex-04 liaison): @mramos

**Linked artefacts**
- PDD: design/helpdesk.draft-reply.en/pdd-v3.0.0.md
- Prompt file: prompts/helpdesk.draft-reply.en/v3.0.0.md
- Output schema: schemas/emit_draft.v1.json
- Threat model: safety/helpdesk.draft-reply.en/threat-model.md
- Eval dashboard: evals/helpdesk-draft-reply/README.md
- Observability: dashboards/prompt-ops/helpdesk-draft-reply.json
- Rollback runbook: ops/runbooks/helpdesk-draft-reply-rollback.md

**Change summary vs. v2.x**
- MAJOR: output contract moved from free text to strict JSON
  (draft, should_escalate, escalation_reason).
- MAJOR: new input slot <account_context> (signed CRM JSON).
- MAJOR: new tool call refund_order (preconditioned).
- See mod-107 ex-01 §2.3 for the hardening diff.

**Sign-back**
- Applied-AI engineer: @avyas — signed 2026-11-16
- Context engineer: @kcho — signed 2026-11-16
```

### 2.8 Delivered artefacts

- `handoff/ihp-manifest.md` — the §2.2 file list with per-file contents and no-allowed rules.
- `handoff/trust-and-provenance-template.yaml` — the §2.3 schema.
- `handoff/call-site-contract-template.yaml` — the §2.4 schema.
- `handoff/context-contract-template.yaml` — the §2.5 schema.
- `handoff/meeting-and-signback.md` — the §2.6 protocol.
- `handoffs/helpdesk.draft-reply.en/v3.0.0/*.md` — the worked IHP (overview excerpted in §2.7; remaining nine files filled from the templates).

## 3. Validation steps

A reviewer runs this seven-point check in under 20 minutes.

1. **Manifest completeness.** All ten files per the §2.2 list are present. Any missing file is a blocker.
2. **Trust labels on every input.** Every input in `02-trust-and-provenance` has TRUSTED or UNTRUSTED, a provenance line, and a verification mechanism. "TBD" is a blocker.
3. **Model is pinned.** `03-call-site-contract` names a specific model version (e.g., `claude-opus-4-8`), a fallback behind a flag, and a decoding config. "Latest" is a blocker.
4. **Structured output path exists.** `04-output-contract` references a schema file, not a prose description. Semantic-invariant checks the schema cannot express are listed separately. Free-form output is a blocker.
5. **Error paths enumerate every failure class.** `06-error-paths` covers: model-side error, schema-validation failure, tool-call failure, oversize input, refusal/escalation. Each has a user-visible behaviour. Missing any class is a blocker.
6. **Observability hooks are named.** `07-observability-hooks` lists the required telemetry fields and the dashboard link. Missing fields that would hide a production regression is a blocker.
7. **Sign-back is dated and signed by both roles.** `10-sign-back` has both signatures and the three answers. Unsigned is a blocker.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Manifest adherence | All ten files present and named per §2.2. | Missing or renamed files. |
| Trust labelling | Every input has TRUSTED/UNTRUSTED, provenance, verification, PII class. | Trust labels missing; "mostly trusted." |
| Model pin + fallback | Specific model version pinned; fallback named and flag-gated. | "Latest Claude" or no fallback. |
| Decoding config | Temperature, max_tokens, structured-output mode, timeout, retries, idempotency key. | Any of these missing. |
| Output contract | Schema-file reference + semantic invariants listed. | Free-form; schema "TBD." |
| Context assembly order | System → trusted-context → untrusted-user, with delimiters prescribed by the prompt. | Ad-hoc concatenation. |
| PII filter location | Context layer (primary) + prompt-level `MUST NOT` echo (defence-in-depth). | Only one of the two. |
| Error path coverage | All five classes (model, schema, tool, overflow, refusal) covered with user-visible behaviour. | "Raise an exception." |
| Observability | Required telemetry fields enumerated; `escalation_reason` logged as class, not raw PII. | Raw PII in logs; fields missing. |
| Rollback + flags | Feature flag for version pin + rollback runbook link + progressive rollout plan. | "We'll roll back if it breaks." |
| Sign-back ritual | Three-question check recorded with both role signatures and date. | No sign-back; verbal only. |

Grading: ten of eleven pass = accept. Eight to nine = revise. Seven or fewer = reject.

## 5. Common mistakes

- **Handing off the prompt file and nothing else.** The prompt is one of ten files. The other nine are where production bugs live.
- **Letting the integration pick the model.** The PDD and the IHP pin the model. Applied-AI changing it at integration time is a MAJOR change to the prompt contract (mod-105 ex-02), not a dev-decision.
- **Interpolating into the system prompt.** Integration code that builds the system prompt by string concatenation with tenant or date values creates a new prompt without a version bump. The context contract names the only legal tokens; everything else is UNTRUSTED input, delimited.
- **Missing trust labels.** "We'll just not pass the model anything bad" is a wish, not an enforcement. The trust-and-provenance table drives the delimiter wrapping, the signature verification, and the PII filter — three separate pieces of integration code.
- **Pre-screening injection by blocking.** A detector that blocks on "possible injection" blocks the operator inputs the prompt was *designed* to handle. Pre-screens feed observability; the prompt handles the request.
- **Free-form output contract.** A `draft` string field with no length bound and no `should_escalate` boolean guarantees the integration has to parse model prose. mod-108's structured outputs exist to prevent this — use them.
- **Telemetry that logs raw escalation reason.** `escalation_reason` is operator-supplied prose and will contain PII. Log a class (`legal_threat`, `safety_concern`, `out_of_scope`, `oversized`) and keep the raw string only in the operator UI with a shorter retention. See mod-111 for the full observability shape.
- **Retry policy without a budget.** "Retry 3 times with backoff" without a wall-clock budget turns a latent incident into a reliability incident. Always pair retries with a ms budget and an idempotency key.
- **No fallback behind a flag, or fallback as the default.** Either omission is a problem. The primary pin is the primary pin; the fallback is for incidents; the flag lets ops flip the switch without a deploy.
- **Verbal sign-back.** "We talked and it seems fine" is not a sign-back. The three-question check and the two signatures are the proof the handoff was absorbed, not received.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. *Map 1.1* (system context) underwrites the trust-and-provenance table; *Measure 2.7* (logging, traceability) underwrites the observability hooks file.
- OWASP. *Top 10 for LLM Applications.* <https://genai.owasp.org/llm-top-10/>. The handoff's trust labelling and PII-filter placement implement the defence-in-depth posture the OWASP LLM01 and LLM06 entries require.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. The injection pre-screen ties findings in the observability stream back to ATLAS technique ids for cross-team traceability.
- Internal: mod-104 (cross-provider authoring; fallback contracts), mod-105 (versioning; the IHP is part of the version artefact), mod-106 (eval fixtures referenced in `09-fixtures-and-replay`), mod-107 (safety and injection patterns referenced throughout), mod-108 (structured outputs; `04-output-contract` points here), mod-111 (observability; `07-observability-hooks` points here).
