## Solution overview

Goal: produce a short, defensible **decision memo** that picks between the three
mechanisms a prompt engineer actually has for pinning an LLM's output shape —
(a) a **JSON Schema in the prompt** (describe the shape in natural language and
let the model comply), (b) **provider-side constrained decoding** (the provider
enforces the schema at decode time; e.g., OpenAI Structured Outputs' `strict`
mode or token-grammar implementations in open-weight runtimes), and (c) a
**post-hoc validator** (generate freely, parse against a validator such as
Pydantic / `ajv`, retry or repair on failure). The exercise is about the
*decision*, not about re-explaining any single mechanism; the artefact is the
one-page memo the team pins to a specific prompt.

This solution delivers:

- a **decision frame** naming the four properties on which the three mechanisms
  actually differ (correctness, cost, portability, failure surface);
- a **side-by-side comparison** scoring each mechanism on each property;
- a **decision tree** the author follows to reach a shipping choice in under
  ten minutes;
- a **worked memo** for the `helpdesk.draft-reply.en` prompt carried from
  mod-103, picking one mechanism and defending the pick;
- a **rubric** reviewers apply to accept, revise, or reject the memo.

Scope boundary: this is the **decision** exercise. The actual authoring of a
schema against OpenAI Structured Outputs and Anthropic `tool_use` is exercise
02. Tool-call recovery is exercise 03. The memo must *point at* those
exercises, not re-implement them.

## Worked answer or implementation

### 1. The three mechanisms, named precisely

Loose vocabulary is where this decision goes wrong. The memo must use these
definitions.

| Mechanism | What it is | Where the guarantee lives |
|---|---|---|
| **A — JSON Schema in the prompt** | The prompt describes the required shape in words (optionally embedding a JSON Schema literal) and asks the model to comply. | In the model's willingness to follow instructions. No API contract. |
| **B — Provider-side constrained decoding** | The provider enforces the shape at decode time by masking or grammar-constraining tokens. Examples: OpenAI Structured Outputs with `strict: true` (JSON Schema), OpenAI function calling with a JSON Schema on `tools[].function.parameters`, Anthropic `tool_use` with a JSON Schema on `tools[].input_schema`, open-weight runtimes using a regex/CFG grammar. | In the sampler. The API returns an instance of the declared schema or an error. |
| **C — Post-hoc validator** | The model generates free text; the application parses it against a validator (Pydantic, JSON Schema via `ajv`, a hand-written parser). On failure the application retries, repairs, or returns an error. | In the application code *after* the model call. |

Two facts the memo must state up front:

1. **B ⊃ A.** When constrained decoding is on, you still author a schema; the
   authoring in the prompt describes what the fields *mean*. B is not a
   replacement for A — it is A with an enforcement layer added.
2. **C composes with A and B.** Even with constrained decoding on, the
   application must validate semantic invariants the schema cannot express
   (e.g., "the quoted policy span appears in the policy excerpt"). The
   decision is not "which one," it is "which one as the floor."

Official references that pin these mechanisms:

- OpenAI *Structured Outputs* guide — JSON Schema with `strict: true`
  (<https://platform.openai.com/docs/guides/structured-outputs>).
- OpenAI *Function calling* guide — tool parameters schema
  (<https://platform.openai.com/docs/guides/function-calling>).
- Anthropic *Tool use* docs — `input_schema` on each tool
  (<https://docs.anthropic.com/en/docs/build-with-claude/tool-use>).
- JSON Schema spec, Draft 2020-12 (<https://json-schema.org/>).
- NIST AI RMF 1.0, *Measure 2.5* (reliability) and *Manage 4.2*
  (continual monitoring) frame the memo's "why" clauses
  (<https://www.nist.gov/itl/ai-risk-management-framework>).

### 2. The four properties the memo scores on

Any decision frame with more than four axes becomes a scoring essay. The memo
restricts itself to these four.

| Property | Definition the memo uses |
|---|---|
| **Correctness floor** | On a schema-conformance eval of N≥100 items, what fraction of outputs are *structurally* valid instances of the declared schema? Semantic validity is a separate check. |
| **Cost** | Per-call latency and token overhead relative to the free-text baseline. Retry loops are counted (if you retry on parse failure, the median hides the tail). |
| **Portability** | Does the same artefact run across providers / model families / self-hosted runtimes without rewriting? |
| **Failure surface** | When the mechanism fails, what does the application see, and what must it handle? "Malformed JSON" vs "API 400" vs "schema-valid but semantically wrong" are three different failure surfaces, not one. |

### 3. Side-by-side scoring

The table below is the reference scoring. The learner must reproduce it in
their memo with a one-line justification per cell.

| Property | A — JSON Schema in prompt | B — Constrained decoding | C — Post-hoc validator |
|---|---|---|---|
| Correctness floor | Low–medium. Shape compliance depends on model and run; silent drift on edge cases is the norm. Documented by OpenAI as the problem Structured Outputs was introduced to solve. | **High.** On OpenAI Structured Outputs with `strict: true`, outputs are guaranteed instances of the schema by the API contract. Anthropic `tool_use` enforces the `input_schema` at tool-call time. | Medium at best. The validator catches shape errors but does not prevent them; correctness floor equals A's floor minus validator misses. |
| Cost | Zero mechanism overhead; schema description costs prompt tokens. | Modest. First-call latency may be higher on Structured Outputs (schema compilation on first use per OpenAI's guide); steady-state cost is comparable. | **Highest at the tail.** Every parse failure triggers a retry; the p99 can double or triple. |
| Portability | **Highest.** A natural-language schema travels across providers and self-hosted models, at the cost of a lower floor on each. | Lower. Each provider has its own surface: OpenAI `response_format.json_schema` (strict), OpenAI function calling schema, Anthropic `tool_use.input_schema`, open-weight grammar engines. The *schema itself* is portable; the enforcement wiring is not. | High. The validator is your code; it runs regardless of provider. |
| Failure surface | Silent: malformed JSON, missing fields, extra fields, enum drift. The caller discovers the problem. | Loud: provider returns an error (schema violation, unsupported schema feature, or a `refusal` field on OpenAI reasoning paths). Easier to detect, needs handling. | Explicit: parse exception, schema violation, or application-level retry-exhausted error. |
| Semantic validity | Not provided. | Not provided. | **Only mechanism** that can enforce "the quoted span appears in the source", cross-field invariants, or policy checks. |

Two cells that commonly trip learners:

- "Constrained decoding is highest correctness floor" is only true for the
  *schema-conformance* metric. It says nothing about whether the JSON is
  *right*. A prompt that structured-outputs a hallucinated citation is still
  wrong.
- "Portability of A is highest" is a double-edged compliment: the prompt
  travels, but the floor travels with it. Portability without a floor is a
  decision to re-eval on every model swap.

### 4. The decision tree

```
Q1. Is schema-conformance an invariant the next hop (downstream service,
    tool-call router, database write) will trust without re-checking?

      yes → require B (constrained decoding) as the floor. Proceed to Q2.
      no  → A is acceptable as the floor; still proceed to Q2 for C.

Q2. Are there invariants the schema cannot express?
    (quoted-span-must-exist, cross-field consistency, policy compliance,
     redaction check, cost caps per call)

      yes → add C (post-hoc validator) on top of whatever Q1 chose.
      no  → stop; Q1's choice is the shipping mechanism.

Q3. Does the prompt have to run on providers / runtimes that do not support
    constrained decoding for the declared schema (e.g., open-weight model
    with no grammar engine, provider without strict JSON Schema)?

      yes → ship A + C and record B as "available where supported, degrade
            gracefully elsewhere." Name the degradation in the memo.
      no  → ship B + C (where Q2 required C) or B alone.
```

Three deliberate consequences:

- **B is the default when the output is a contract, not a suggestion.** Agent
  tool-call arguments, database writes, routing labels — the next hop trusts
  shape, so the shape must be guaranteed.
- **C is almost always present.** A schema is a shape check; semantic checks
  (quoted-span, redaction, policy) belong in C. A memo that ships with "B
  alone" is only valid if the output has no semantic invariants beyond its
  shape — rare.
- **A alone is a shipping choice, not a bug.** Portability-critical prompts
  (one authoring, four runtimes) can legitimately ship A + C, as long as the
  memo names the floor delta per provider.

### 5. Worked memo — `helpdesk.draft-reply.en`

> **Prompt**: `helpdesk.draft-reply.en` (from mod-103 exercise 02).
> **Output contract**: `{"label": "resolve|escalate|ask_for_info|defer",
> "reason": "<=240 chars, must paraphrase a span from the policy excerpt"}`.
> **Downstream consumer**: `ticket-router` service, which routes on `label`
> and writes `reason` to the audit log.

**Q1 — Will the next hop trust the shape?** Yes. `ticket-router` pattern-matches
`label` against four strings and writes `reason` as-is. A malformed response
causes a routing miss and an audit-log gap. → **B required.**

**Q2 — Are there invariants the schema cannot express?** Yes. The `reason`
field must paraphrase or quote a span from the policy excerpt. The schema can
cap length and require non-empty; it cannot verify the span. → **C required.**

**Q3 — Does the prompt have to run on providers that lack strict schema
support?** We ship against two providers (OpenAI, Anthropic) and both support
schema enforcement at the call site OpenAI Structured Outputs on
`response_format` and Anthropic `tool_use.input_schema`. Portability to
open-weight runtimes is a *nice-to-have* flagged for mod-104 exercise 04. →
**B + C is the shipping choice.** A separate A + C variant is checked in for
the open-weight path and flagged as "lower floor; re-eval before promotion."

**Shipping artefacts** (pointers; the schemas themselves live in exercise 02):

- `prompts/helpdesk.draft-reply.en/schemas/ticket_decision.schema.json` — the
  single JSON Schema used by both providers.
- `prompts/helpdesk.draft-reply.en/openai/request.json` — the OpenAI request
  body with `response_format.type = "json_schema"` and `strict: true`.
- `prompts/helpdesk.draft-reply.en/anthropic/request.json` — the Anthropic
  request body with `tool_use` and matching `input_schema`.
- `prompts/helpdesk.draft-reply.en/validators/ticket_decision.py` — the
  Pydantic model + the `quoted_span_in_excerpt` check.
- `prompts/helpdesk.draft-reply.en/open_weight/README.md` — the A + C variant
  for the portability path, with its re-eval requirement.

**What the memo does *not* decide:**

- Which model id to use (mod-104).
- Which judge scores semantic validity (mod-106 exercise 02).
- The release gate on schema-conformance pass rate (mod-105 exercise 03).

### 6. Delivered artefacts

- `memo.md` — the one-page decision memo for a single prompt, sections 1–5 of
  this walkthrough compressed to ≤800 words plus one table and one tree.
- `decision_matrix.md` — the §3 scoring reproduced for the learner's own
  prompt, with a one-line justification per cell.
- `followups.md` — the exercises the memo points at (02, 03, 04 in this
  module; 02 and 03 in mod-106; 03 in mod-105).

## Validation steps

A reviewer runs this five-point check in under fifteen minutes.

1. **Mechanisms named with discipline.** The memo uses the three names from §1
   (JSON Schema in prompt, constrained decoding, post-hoc validator) and
   states the two composition facts (B ⊃ A, C composes with either). A memo
   that treats "Structured Outputs" and "JSON Schema" as synonyms is revised.
2. **Four-property frame present.** The memo scores on correctness floor,
   cost, portability, and failure surface — not on "accuracy", "speed", "ease
   of use", or other soft axes. A score cell without a one-line justification
   is revised.
3. **Decision tree executed, not reproduced.** The memo picks a mechanism by
   walking Q1/Q2/Q3 against *this* prompt, not by quoting the tree. A memo
   that lists all three mechanisms with no pick is a reject.
4. **Downstream-consumer clause.** The memo names the next hop (service,
   router, database, UI) and justifies B by reference to what the next hop
   trusts. "We want valid JSON" is not a justification; "the router pattern
   matches on `label`" is.
5. **Degradation path if portability is in scope.** If the prompt must run on
   a runtime that does not support constrained decoding for the schema, the
   memo names the degradation (A + C) and the re-eval gate that promotes it.
   If portability is out of scope, the memo says so explicitly.

## Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Mechanism vocabulary | §1 names used; A vs B vs C distinction holds throughout. | "Structured output" used as a noun without specifying provider feature. |
| Four properties | Correctness floor / cost / portability / failure surface — all four scored for all three mechanisms. | Fewer than four axes, or all four axes but one is left blank. |
| Score justification | One-line reason per cell, grounded in official provider docs or the JSON Schema spec. | "Better" / "Worse" / blog-post citation. |
| Decision tree walk | Q1/Q2/Q3 answered explicitly for this prompt, with a yes-or-no on each. | Tree is quoted but not executed. |
| Shipping choice | Exactly one mechanism (or layered combination) picked and named as "ship." | Three options listed with no pick. |
| Downstream-consumer clause | Next hop named; shape trust requirement stated. | "We like valid JSON" with no consumer. |
| Semantic-invariant clause | Every semantic invariant (quoted span, cross-field, policy, cost cap) lands in C, not in the prompt. | Invariant stated but assigned to A ("we tell the model to do it"). |
| Portability stance | If portability is in scope, degradation path named; otherwise explicitly out of scope. | Portability mentioned but left dangling. |
| Scope discipline | Memo ≤800 words + one table + one tree; points at exercises 02–04 instead of re-implementing them. | Memo re-authors the schemas from exercise 02. |
| Primary sources | At least one explicit citation each to OpenAI Structured Outputs guide, Anthropic tool-use docs, JSON Schema spec, and NIST AI RMF (Measure or Manage). | Citations are blog posts or vendor landing pages. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer =
reject.

## Common mistakes

- **Treating "JSON Schema" as a synonym for "Structured Outputs."** The schema
  is the artefact; Structured Outputs is OpenAI's enforcement surface for the
  artefact. Anthropic's enforcement surface is `tool_use.input_schema`. Open
  weights enforce via a grammar engine. Collapsing them hides the portability
  decision.
- **Picking B because "the model is more reliable with it."** The correct
  reason is that the next hop trusts the shape. Reliability without a consumer
  is a vague goal.
- **Omitting the validator layer.** A memo that ships B alone is only correct
  when the output has zero semantic invariants beyond its shape. That is
  rare. The common failure mode is a schema-valid response with a hallucinated
  field.
- **Scoring on "ease of use."** Not a property that survives a model swap.
  Stick to the four axes.
- **Writing a tutorial instead of a memo.** The memo is a decision document.
  Explaining how `strict: true` works belongs in exercise 02; the memo cites
  the doc and moves on.
- **Ignoring the first-call latency on OpenAI Structured Outputs.** OpenAI's
  guide documents a first-call compile-of-the-schema latency; teams that keep
  many ephemeral schemas pay it on every warm path. Flag it in the cost
  column if it applies.
- **Confusing "schema-valid" with "correct."** The schema guarantees shape,
  not meaning. Ship a semantic check in C or argue in writing why none is
  needed.
- **Assuming constrained decoding is universal.** Not every provider supports
  it for every schema feature (e.g., `oneOf`, `$ref`, recursive schemas have
  varying support). The memo must either stay inside the supported subset or
  degrade explicitly.

## References

- OpenAI. *Structured Outputs.* <https://platform.openai.com/docs/guides/structured-outputs>.
  Defines `response_format.type = "json_schema"` with `strict: true` and the
  schema-conformance guarantee.
- OpenAI. *Function calling.* <https://platform.openai.com/docs/guides/function-calling>.
  Defines the `tools[].function.parameters` schema and its enforcement at
  tool-call time.
- Anthropic. *Tool use.* <https://docs.anthropic.com/en/docs/build-with-claude/tool-use>.
  Defines `tools[].input_schema` and `tool_use` content blocks; the schema
  enforcement happens on the `tool_use.input` payload.
- JSON Schema. *Draft 2020-12 Specification.* <https://json-schema.org/>.
  The shared vocabulary all three mechanisms author against.
- NIST. *AI Risk Management Framework (AI RMF 1.0).*
  <https://www.nist.gov/itl/ai-risk-management-framework>.
  *Measure 2.5* (reliability) is the floor claim; *Manage 4.2* (continual
  monitoring) justifies the C layer's role after the shape is guaranteed.
- OWASP. *Machine Learning Security Top 10.*
  <https://owasp.org/www-project-machine-learning-security-top-10/>.
  *ML05* (output integrity) and the output-handling guidance ground the
  "validator layer is not optional" argument.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. Technique catalogue for the
  prompt-injection surface the C layer must still guard against when the
  output shape is user-adjacent.
