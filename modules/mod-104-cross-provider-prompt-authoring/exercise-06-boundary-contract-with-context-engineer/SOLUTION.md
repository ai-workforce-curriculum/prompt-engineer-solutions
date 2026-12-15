# Exercise 06 — Boundary Contract With Context Engineer

## 1. Solution overview

Goal: produce the **authoring-side boundary contract** between the prompt engineer and the context engineer — the two roles that jointly ship anything that uses retrieved content, tool outputs, or long-lived memory inside a prompt. The prompt engineer owns the *shape and semantics of the slots* the context engineer fills; the context engineer owns the *content* that fills them. This exercise pins that contract on paper so there is no ambiguity at integration time.

The contract has to work across the four dialects exercised in 01–04. It is therefore defined on the task level (dialect-free), with per-dialect realisations.

This solution delivers:

- a **slot catalogue** — every retrieved-content slot in the prompt with its name, trust label, size budget, failure contract, and dialect realisation;
- a **responsibility matrix** showing which role owns which decisions (RACI-style);
- a **handoff protocol** that names the artefacts, review cadence, and change-control rules;
- a **worked integration example** following one real retrieval call through the contract end-to-end;
- a **rubric** for reviewing a learner's contract.

Scope boundary: this exercise is about the **interface** between the two roles. It is not a context-engineering tutorial (retrieval design, chunking, re-ranking live in the context-engineer track) and not a prompt-engineering tutorial (that was exercises 01–04).

## 2. Implementation — Worked answer

### 2.1 Why the boundary matters

Two roles touch the same prompt. Without a written contract:

- The prompt engineer tweaks the slot name (`<policy>` → `<source>`) and the context engineer's retrieval code silently fills the wrong slot.
- The context engineer raises the chunk size and the prompt overruns the model's context window.
- An untrusted content source is routed into a trusted slot and bypasses the trust-boundary rule from exercise 01.
- A retrieval fallback ("no sources found") has no documented handling in the prompt; the model confabulates.

The contract exists to make every one of those scenarios a review-time catch, not a runtime incident.

### 2.2 The slot catalogue

The prompt engineer owns this catalogue. Every retrieved-content slot must have:

| Field | Definition | Example (Support-Triage Copilot) |
|---|---|---|
| `slot_id` | Stable name used in the prompt across dialects. | `policy_excerpts` |
| `purpose` | What the model should do with it. | "Ground the `reason` field; the model may quote or paraphrase." |
| `trust_label` | One of `trusted`, `untrusted`, `mixed`. | `trusted` |
| `size_budget` | Max tokens the context engineer may place here; what happens if exceeded. | "≤ 400 tokens; truncate at paragraph boundary, keep the highest-scored." |
| `arity` | `required` / `optional`; min and max count of items. | "optional; 0–3 excerpts" |
| `shape` | Structural contract the context engineer must honour. | `[{"source_id": str, "text": str, "retrieved_at": iso8601}]` |
| `empty_contract` | Documented behaviour when the slot is empty. | "If zero excerpts, the model outputs label `defer` with `reason` = 'no policy applies'." |
| `freshness_contract` | How old content may be. | "`retrieved_at` must be within the last 30 days; older items are dropped by the context engineer." |
| `dialect_realisation` | How the slot appears in each provider's dialect. | See §2.3. |

The catalogue is a table, one row per slot, in `slot_catalogue.md`. For a routing task the catalogue is small (policy excerpts, optional image, optional history); for a richer agent it can run to a dozen rows.

### 2.3 Dialect realisations of a slot

The slot catalogue is dialect-free; each slot's realisation is named per dialect so the context engineer knows exactly where to inject bytes. For `policy_excerpts`:

| Dialect | Realisation |
|---|---|
| Anthropic | `<policy>...</policy>` block inside the `user` message, one `<excerpt source_id="...">` tag per item. |
| OpenAI (Responses) | `developer` role carries the catalogue schema reference; `user` role carries one `input_text` part whose body is the labelled excerpt list. |
| Gemini | One `text` part per excerpt inside `contents[].parts`, prefixed with a `[source: ...]` marker. |
| Open-weight (Llama/Mistral) | A plain-text "Policy excerpts:" section inside the `user` turn, each excerpt bulleted with its `source_id`. |

The prompt engineer owns the rendering function that turns the structured slot into the dialect-specific string. The context engineer calls that function; the context engineer **does not** author the dialect strings.

### 2.4 Responsibility matrix (RACI-style)

| Decision | Prompt engineer | Context engineer |
|---|---|---|
| Slot catalogue (names, trust labels, shapes) | **Owner** | Reviewer |
| Which sources are indexed (knowledge base, docs, tickets) | Reviewer | **Owner** |
| Retrieval algorithm (BM25, dense, hybrid, re-ranker) | Reviewer | **Owner** |
| Chunking strategy and chunk size | Reviewer | **Owner** |
| Rendering function (slot struct → dialect string) | **Owner** | Reviewer |
| Trust routing (which sources map to which trust label) | **Owner** | **Owner** (joint) |
| Behaviour when retrieval is empty / stale / over-budget | **Owner** (behaviour); **Owner** (detection) | **Owner** (detection); **Owner** (behaviour) |
| Evaluation of grounding quality (does `reason` actually cite the source?) | **Owner** | Contributor |
| Evaluation of retrieval quality (did we fetch the right sources?) | Contributor | **Owner** |
| Injection/jailbreak testing against the untrusted slot | **Owner** | Contributor |
| Logging + observability of the slot's content and size | Reviewer | **Owner** |

Two joint rows are deliberate: trust routing and empty/stale/over-budget handling require both roles agreeing. Everything else has a single owner so changes do not stall.

### 2.5 Handoff protocol

- **Artefacts the context engineer receives from the prompt engineer:**
  - `slot_catalogue.md` (the table from §2.2).
  - `render_slot.py` (the rendering function, one per dialect).
  - `golden/<slot_id>_examples.jsonl` — a dozen structured slot instances the context engineer can use to test rendering without running a real retrieval.
  - `expected_behaviour.md` — the model behaviour for each empty / stale / over-budget condition (so the context engineer knows when to escalate).

- **Artefacts the prompt engineer receives from the context engineer:**
  - `retrieval_contract.md` — latency SLO, recall target, and provenance of each source corpus.
  - `sample_retrievals.jsonl` — sampled production-shape retrievals for every slot, used to pressure-test the prompt against realistic content.
  - `trust_routing.md` — the mapping from source corpus to trust label (reviewed jointly).

- **Review cadence:**
  - Any change to `slot_catalogue.md` triggers a joint review (both roles sign off before merge).
  - Any change to `trust_routing.md` triggers a joint review and a mod-107-style injection re-run.
  - Retrieval-side changes (algorithm, chunking) that preserve the slot shape are a context-engineer solo change, provided an evaluation on `golden/*` passes.

- **Change-control rules:**
  - The slot catalogue is versioned (SemVer). A minor version bump is additive (new slot or new optional field); a major version bump is breaking (renaming a `slot_id`, changing a trust label, shrinking a size budget).
  - Breaking changes require a migration plan with both prompts and retrieval code updated in the same PR.

### 2.6 Worked integration example

Following one end-to-end call through the contract:

1. Ticket arrives at the application boundary.
2. Context engineer's retrieval service runs, produces three candidate policy excerpts from the knowledge base.
3. Context engineer applies trust routing: all three are from the trusted policy corpus, so `trust_label = trusted`.
4. Context engineer applies the size budget: total tokens 480 > 400 budget. Drops the lowest-scored excerpt (one with score 0.41); recomputes to 290 tokens.
5. Context engineer calls `render_slot("policy_excerpts", instances, dialect="anthropic")`, which returns a `<policy>...</policy>` block.
6. Prompt engineer's assembly code wraps the ticket, policy block, and `<output_schema>` into the Anthropic request body from exercise 01.
7. Model returns a `{label, reason}` object. The `reason` cites one of the three excerpts.
8. Logging stores: the three retrieved `source_id`s, their scores, the rendered block, the model's response, and the latency. The prompt engineer owns the `reason`-grounds-in-policy check; the context engineer owns the recall-of-correct-source check.

If any step fails:

- Retrieval returns zero excerpts → `empty_contract` kicks in, model returns `{"label": "defer", "reason": "no policy applies"}`.
- Retrieval returns stale excerpts (all over 30 days) → context engineer drops them *before* calling render; `empty_contract` kicks in. The `freshness_contract` lives on the context side, not in the prompt.
- Retrieval returns 10 excerpts totalling 2,000 tokens → context engineer truncates at the 400-token budget, highest-scored first. Over-budget should be alertable; a sustained pattern is a retrieval problem, not a prompt problem.

### 2.7 Governance anchoring

- **NIST AI RMF — Map.** The slot catalogue is the Map artefact: it names the content surfaces the model consumes.
- **NIST AI RMF — Measure.** The joint grounding/recall evaluations in §2.4 are the Measure artefacts.
- **NIST AI RMF — Manage.** The change-control rules in §2.5 are Manage controls.
- **NIST AI RMF — Govern.** The RACI-style responsibility matrix and joint-review requirement are Govern artefacts.
- **OWASP ML Top 10** — Trust labelling and `untrusted` slot handling map to ML01 (Input Manipulation) and ML02 (Data Poisoning) when the retrieval corpus is itself user-contributed.
- **MITRE ATLAS** — Retrieval poisoning and prompt injection tactics inform the joint `trust_routing.md` review.

### 2.8 Delivered artefacts

- `slot_catalogue.md` — the §2.2 table instantiated for the learner's app.
- `dialect_realisations.md` — §2.3 table for the learner's app.
- `raci.md` — §2.4 responsibility matrix.
- `handoff.md` — §2.5 artefacts, cadence, and change-control rules.
- `worked_example.md` — §2.6 end-to-end trace with real (or clearly labelled synthetic) content.
- `render_slot.py` — the rendering functions for all four dialects (or just the shipping subset).
- `golden/*.jsonl` and `sample_retrievals.jsonl` — the handoff artefacts.

## 3. Validation steps

1. **Slot-catalogue completeness.** Reviewer confirms every slot in the prompt has an entry in the catalogue and every field in §2.2 is filled. "TBD" is a revise.
2. **Trust-routing joint review.** Reviewer confirms `trust_routing.md` has sign-off from both roles. Unilateral trust-label changes are an immediate revise.
3. **Rendering-function ownership.** Reviewer confirms `render_slot.py` lives on the prompt-engineer side and the context engineer calls it rather than string-concatenating dialect-specific text.
4. **Dialect coverage.** Reviewer confirms each shipping dialect (per the exercise-05 decision) has a realisation row in `dialect_realisations.md`. Non-shipping dialects may be omitted but must be named as such.
5. **Empty / stale / over-budget behaviour.** Reviewer confirms all three conditions have documented behaviour and that `worked_example.md` traces at least one of them.
6. **Change-control rules.** Reviewer confirms a SemVer rule for the slot catalogue and a joint-review requirement for trust changes.
7. **Golden examples.** Reviewer confirms the `golden/*.jsonl` set covers trusted, untrusted, empty, stale, and over-budget cases.
8. **Observability.** Reviewer confirms the logging names (source IDs, scores, rendered content, model output) are specified on the context-engineer side.

## 4. Rubric / review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Slot catalogue | Every slot covered with trust, size, arity, shape, empty contract, freshness, and dialect realisation. | Any field "TBD"; or a slot in the prompt not in the catalogue. |
| Dialect realisations | At least the shipping dialect(s) realised; non-shipping dialects named as such. | Dialect missing with no note; or context engineer authoring dialect strings. |
| RACI clarity | Every row has a single owner or an explicit joint-ownership note. | Multiple owners or ambiguous ownership on non-joint rows. |
| Handoff artefacts | All five listed in §2.5 present. | Any missing. |
| Change control | SemVer on catalogue; joint-review requirement on trust; migration-plan rule on breaking changes. | Ad-hoc change rules. |
| Failure handling | Empty / stale / over-budget all documented; worked example traces one. | Only happy path covered. |
| Observability | Log fields enumerated; owner named. | Vague "we log everything". |
| Governance anchor | ≥ 2 NIST AI RMF functions tied to specific sections of the contract. | No governance anchor. |

Grading: seven of eight pass = accept. Six = revise. Five or fewer = reject.

## 5. Common mistakes

- **Letting the context engineer author dialect strings.** As soon as retrieval code emits `<policy>...` directly, the prompt engineer loses the ability to change the dialect without touching the retrieval service. Rendering is prompt-side.
- **One trust label for all sources.** The policy corpus (trusted) and the end-user's ticket (untrusted) often share a slot shape. They must *not* share a trust label. Separate slots or a per-item trust field.
- **Over-trusting retrieved content.** User-contributed knowledge bases are untrusted. ML02 (Data Poisoning) is the specific risk; name it in `trust_routing.md`.
- **No empty / stale / over-budget contracts.** Every production incident with retrieval starts here. The contract must name what the model does when retrieval fails.
- **Co-versioning retrieval and prompts.** Keeping retrieval algorithm changes behind the slot catalogue (SemVer) is the whole point; collapsing them into one version means every retrieval tweak forces a prompt review.
- **Ambiguous ownership.** Rows with "Both" everywhere are a design smell. Joint ownership is reserved for trust routing and failure handling; everything else needs a single owner.
- **No golden examples of failure cases.** A contract that only has happy-path goldens cannot be regression-tested when the context engineer changes the retrieval algorithm.
- **Skipping the injection re-run on trust changes.** A `trust_label` flip from `trusted` to `mixed` without a mod-107 injection re-run is a silent regression.
- **No logging specification.** Observability is often orphaned at role boundaries. The contract must name the fields and the owner.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. Map / Measure / Manage / Govern functions scaffold the boundary contract.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML01 (Input Manipulation) and ML02 (Data Poisoning) frame the trust-label and untrusted-slot rules.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. Retrieval-poisoning and prompt-injection tactics inform the joint trust-routing review.
- Anthropic. *Prompt engineering overview.* <https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview>. Dialect-specific realisation for XML-tag slots.
- OpenAI. *Responses API reference.* <https://platform.openai.com/docs/api-reference/responses>. Dialect-specific realisation for `developer`/`user` role split.
- Google. *Gemini API — text generation.* <https://ai.google.dev/gemini-api/docs/text-generation>. Dialect-specific realisation for `parts`-structured slots.
- Meta. *Llama Model Cards & Prompt Formats.* <https://www.llama.com/docs/model-cards-and-prompt-formats/>. Dialect-specific realisation for chat-template slots.
