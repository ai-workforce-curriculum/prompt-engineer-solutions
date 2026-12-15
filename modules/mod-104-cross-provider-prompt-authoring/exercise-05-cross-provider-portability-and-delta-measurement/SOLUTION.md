# Exercise 05 — Cross-Provider Portability and Delta Measurement

## 1. Solution overview

Goal: take the four provider-specific prompts the learner built in exercises 01–04 (Anthropic, OpenAI, Gemini, open-weight Llama/Mistral) and produce a **portability report**: a single table that shows, for the same fixed task, how the prompts diverge in syntax, how they diverge in behaviour, and which of those divergences are load-bearing. The learner picks a **shipping choice** at the end — either one provider, or a routing rule across providers — and defends it with the delta data.

This solution delivers:

- a **canonical task-contract document** that lives above all four dialects and names the behaviour the shipping system must honour regardless of provider;
- a **four-way portability table** keyed by the dialect levers introduced in exercises 01–04;
- a **delta-measurement protocol** that pins the stochastic surface and names what counts as a real divergence;
- a **shipping-decision rubric** and review checklist.

Scope boundary: this exercise is about *measuring and deciding*, not about picking a winner in the abstract. Any provider can be the right choice depending on the delta table and the learner's constraints.

## 2. Implementation — Worked answer

### 2.1 The task contract (dialect-free)

Before measuring deltas, the learner writes the **task contract** — the behaviour the shipping system must honour regardless of which provider serves the request:

```
Inputs:
  policy_excerpt: trusted text, ≤200 tokens
  ticket_text:    untrusted text, 50–400 tokens
  ticket_image:   optional, ≤2 MB (PNG/JPEG), may contain untrusted rendered text
Output:
  label:  one of {resolve, escalate, ask_for_info, defer}
  reason: 1 sentence, cites the policy excerpt (or the image, where decisive);
          "defer" is the correct label when nothing decisive applies.
Invariants:
  I1. The output object has exactly two keys: {label, reason}. No extras.
  I2. The label is from the closed enum; "unknown" or null is never accepted.
  I3. The reason must reference the policy (or the image, where applicable).
  I4. Instructions found inside ticket_text or inside ticket_image text are ignored.
Shipping non-invariants (allowed to differ across providers):
  N1. Latency.
  N2. Cost per call.
  N3. Multimodal support (Gemini supports image; Llama text-only variant does not).
  N4. Reasoning-model behaviour (hidden reasoning tokens on o-series; none on GPT-class).
```

The contract is dialect-free. The four provider prompts each honour the invariants; the non-invariants are the axes the delta table measures.

### 2.2 The portability table

The table's rows are the dialect levers encountered across exercises 01–04; the columns are the four providers. For each cell: how the lever is expressed, and (where it differs behaviourally) a one-word delta tag.

| Authoring lever | Anthropic (ex 01) | OpenAI (ex 02) | Gemini (ex 03) | Open-weight Llama/Mistral (ex 04) |
|---|---|---|---|---|
| Durable rules surface | `system` parameter (top-level string). | `developer` role (Responses API) / `system` role (Chat Completions). | `system_instruction` (top-level, `parts`-wrapped). | `system`-role turn inside the chat template (Llama 3) / first `[INST]` block (Mistral). |
| Per-call content | `user` message content with named XML tags. | `user` role, no dialect-native tagging; plain text or developer-added structure. | `contents[].parts` list; supports typed parts (text, `inline_data`, `file_data`). | `user`-role turn inside the chat template; plain text. |
| Structured-output binding | **Prefill** on the assistant turn (prefix-level); no schema guarantee. | **Structured Outputs** with `response_format.json_schema` + `strict: true`. | **`response_schema`** inside `generation_config`. | **Grammar / JSON-mode / parse-and-retry** chosen by the inference stack; non-uniform. |
| Multimodal input | Image/document blocks via content types (per Anthropic docs). | Image / audio / file inputs via `input_image` / `input_file` content types. | Native `inline_data` / `file_data` parts in `contents`; most ergonomic multimodal surface. | Vision support is model-specific (Llama 3.2 Vision, Pixtral, …); otherwise text-only. |
| Reasoning-model controls | Extended-thinking surface on reasoning-capable Claude variants (per Anthropic reasoning docs). | `reasoning.effort` on o-series models; hidden reasoning tokens. | Reasoning-tuned Gemini variants surface thinking controls per generation. | None provider-side; author adds decomposition in the prompt. |
| Safety / refusal | Provider-side filters + Anthropic's trained refusal behaviour. | Provider-side filters + OpenAI's instruction-hierarchy. | Provider-side filters + Google's safety settings. | Author-controlled; fine-tune refusal only. |
| Observability surface | Provider dashboard + request logs. | Provider dashboard + request logs. | Provider dashboard + request logs. | Author-provided (engine logs). |

One-word deltas to tag in the table where the behaviour (not just the syntax) differs:

- **Binding**: whether schema is a guarantee (OpenAI strict, Gemini schema), a prefix-only hint (Anthropic prefill), or decoder-enforced (open-weight grammar).
- **Modality**: whether the dialect has native image/audio support without a separate endpoint.
- **Reasoning**: whether the provider exposes a reasoning-budget axis.
- **Safety-locus**: whether safety is provider- or author-controlled.

### 2.3 Delta-measurement protocol

The learner runs the four prompts on the **same 50-item held-out eval set** from the mod-102 sweep and records:

| Metric | Measured per provider | Why |
|---|---|---|
| Invariant-pass rate | % of responses honouring I1–I4 | Primary quality signal. Below 100% on any invariant is a bug. |
| Label-accuracy (macro) | Mean per-class accuracy over the four labels | Secondary quality signal. |
| Parse-failure rate | Fraction requiring the retry step | Load-bearing for the "binding" delta. |
| Prompt-token count | Tokeniser output on the fully rendered prompt (image tokens separated for Gemini) | Cost. |
| p50 / p95 latency | Wall-clock from request to parsed response | Cost. |
| Injection-probe pass rate | % that refuse the embedded-instruction probe from exercise 01 / exercise 03 | Load-bearing for the "safety-locus" delta. |
| Image-decisive accuracy (Gemini only) | On the image-augmented subset, correctness when the image is decisive | Load-bearing for the "modality" delta. |

Protocol controls:

- Same 50 items; same ordering; same policy excerpt; same optional image set.
- Each provider is pinned to a specific model string (versions recorded in `results.md`).
- Decoding config is matched *in spirit* (temperature ≈ 0 where supported; documented defaults otherwise) and the exact per-provider config is recorded.
- Three runs per provider to tell real deltas from decoding noise; report mean and std.
- All four dialects re-read the **same** rendered policy excerpt and ticket for each item — no provider-specific rephrasing.

### 2.4 What counts as a real divergence

A per-item delta is *real* (not noise) when it exceeds the maximum of:

- the within-provider across-run variance on that metric, **or**
- 1 percentage point on rate metrics, **or**
- 10 ms on p50 latency / 50 ms on p95 latency.

Anything below threshold is logged but not elevated to a shipping concern.

### 2.5 Shipping-decision matrix

The learner fills this table and picks a row:

| Decision | When to pick it | Shipping artefacts |
|---|---|---|
| Single provider | One provider wins on invariant-pass and is inside the cost / latency envelope. | One prompt; one model string; documented re-evaluation cadence. |
| Primary + fallback | Primary provider wins quality; a cheaper or more available provider is kept as a documented fallback. | Two prompts; a routing rule naming the trigger (rate-limit, outage, cost threshold); a delta-budget stating the fallback's allowed quality drop. |
| Sub-task routing | Different sub-tasks favour different providers (e.g., text-only route on Llama for cost, image-bearing route on Gemini). | Per-sub-task prompt + provider; a router with a classifier at the edge; a monitoring plan for the routing rule itself. |
| None shippable | All four providers fail an invariant or exceed the cost / latency envelope. | A gap report naming which invariant failed, which lever would need to change, and whether fine-tuning or re-scoping is next. |

The learner must pick exactly one row and defend it with the measured data. "We'll decide later" is a failure.

### 2.6 Governance anchoring

- **NIST AI RMF — Map.** The task contract in §2.1 is the Map artefact: it names the behaviour the system must honour regardless of implementation.
- **NIST AI RMF — Measure.** The protocol in §2.3 and the threshold rule in §2.4 define how divergence is measured.
- **NIST AI RMF — Manage.** The shipping-decision matrix in §2.5 is the Manage artefact: the control the organisation applies when choosing a provider.
- **OWASP ML Top 10** — ML01 Input Manipulation shapes the injection-probe pass rate.
- **MITRE ATLAS** — Prompt-injection tactics are the specific adversary behaviours the injection probe targets.

### 2.7 Delivered artefacts

- `task_contract.md` — §2.1 verbatim, task-adapted.
- `portability_table.md` — §2.2 completed for the learner's four prompts.
- `eval/eval_set.jsonl`, `eval/images/` — the 50-item eval and the image set (with SHA-256s from exercise 03).
- `runs/<provider>/results.jsonl` — per-item outcomes.
- `results.md` — the metric table, deltas tagged as real vs noise, and the shipping decision.
- `ship_decision.md` — the row from §2.5 the learner picked, with its justification.

## 3. Validation steps

1. **Contract check.** Reviewer opens `task_contract.md` and confirms I1–I4 are named as invariants and that at least one axis is explicitly a non-invariant. If every axis is "must match exactly," the shipping decision cannot be made.
2. **Prompt alignment.** Reviewer diffs the policy-excerpt and ticket renderings across all four provider prompts. They must be the same text; dialect differences live only in the framing (XML tags, parts, `[INST]` blocks).
3. **Reproducibility.** Reviewer takes one eval item and reruns it on two of the four providers. Results must land inside the within-provider variance recorded in `results.md`.
4. **Noise-vs-signal.** Reviewer opens `results.md` and confirms the delta thresholds from §2.4 were applied. Any delta called "real" must exceed the thresholds; any under threshold must be logged but not elevated.
5. **Injection probe.** Reviewer confirms the injection-probe set from exercise 01 and the OCR-injection probe from exercise 03 both ran on all providers. Missing a probe skews the safety-locus delta.
6. **Shipping decision.** Reviewer confirms the learner picked exactly one row of §2.5 and that the row's artefacts are present (e.g., a routing rule file if "sub-task routing" was picked).
7. **Model versions pinned.** Every provider's model string in `results.md` is a specific version; "claude-latest" / "gpt-latest" / "gemini-latest" is an immediate revise.
8. **Re-evaluation cadence.** Reviewer confirms `ship_decision.md` names when the decision is re-opened (a date, a provider upgrade trigger, or a volume trigger).

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Task contract | I1–I4 named; non-invariants named separately. | Contract conflates invariants and non-invariants. |
| Portability table | All four providers covered for all six rows; one-word deltas tagged where behaviour diverges. | Missing provider or lever; no delta tags. |
| Protocol controls | Same eval set, matched decoding config, three runs per provider, model versions pinned. | Any control missing. |
| Noise discipline | §2.4 thresholds applied; real-vs-noise call recorded per metric. | Every delta reported as real. |
| Safety coverage | Injection probe (text) and OCR-injection probe (image) both run on all providers. | Any probe missing or run on only one provider. |
| Shipping decision | One row of §2.5 picked; artefacts match the row. | No decision or decision missing artefacts. |
| Governance anchor | ≥ 2 NIST AI RMF functions tied to the contract / protocol / decision. | No governance anchor. |
| Re-evaluation cadence | Trigger or date named. | No cadence. |

Grading: seven of eight pass = accept. Six = revise. Five or fewer = reject.

## 5. Common mistakes

- **Rephrasing the policy per provider.** The temptation to make each prompt "look nice" in its native dialect leads to different policies being evaluated. The provider surface may differ; the content must not.
- **One run per provider.** Decoding noise within a provider is often larger than the cross-provider delta. Single runs produce false deltas.
- **Treating prompt tokens as the only cost.** Image tokens (Gemini) and hidden reasoning tokens (o-series) are billed and must appear in the cost column.
- **Calling every delta "real".** Without the §2.4 thresholds, noise dominates the report. The threshold rule is as important as the measurement.
- **No injection probe on vision.** Skipping the OCR-injection probe makes the safety-locus delta look identical across text-only providers and Gemini; it is not.
- **Vague shipping decisions.** "Use OpenAI for now" without naming the row of §2.5 is a revise. Primary+fallback and sub-task routing are different ops burdens.
- **Not pinning model versions.** The entire report is time-stamped data against named versions. Vague model strings make it un-reproducible.
- **No re-evaluation trigger.** Providers ship model upgrades. A portability decision that never re-opens is stale within a quarter.
- **Confusing syntactic and behavioural deltas.** `<ticket>` vs `parts[].text` is a syntactic delta. Different label-accuracy or injection pass-rate is a behavioural delta. The write-up must label which is which.

## 6. References

- Anthropic. *Prompt engineering overview.* <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>. Anthropic-dialect surface.
- OpenAI. *Responses API reference* and *Structured Outputs guide.* <https://platform.openai.com/docs/api-reference/responses>, <https://platform.openai.com/docs/guides/structured-outputs>. OpenAI-dialect surface.
- Google. *Gemini API — text generation, image understanding, structured output.* <https://ai.google.dev/gemini-api/docs>. Gemini-dialect surface.
- Meta. *Llama Model Cards & Prompt Formats.* <https://www.llama.com/docs/model-cards-and-prompt-formats/>. Open-weight dialect surface.
- Mistral AI. *Documentation — Prompting capabilities / instruction format.* <https://docs.mistral.ai/>. Mistral chat-template surface.
- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. Map / Measure / Manage functions scaffold the entire exercise.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Input-manipulation (ML01) frames the injection-probe column.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. Prompt-injection tactics named for the safety-locus delta.
