# exercise-01 — Read Anthropic and OpenAI prompt overviews side-by-side and annotate — Reference Solution

## 1. Solution overview

This exercise is a **design / reading** task. The deliverable is a single annotated note
(`notes/01-provider-overview-annotations.md`) that cross-walks the two primary
provider-authored prompt-engineering overviews so the learner can author in either
dialect fluently from mod-102 onward.

A passing submission demonstrates three things:

1. **Coverage.** Every one of the seven duties catalogued in
   `lessons/mod-101-role-ladder-and-scope-boundary/01-what-a-prompt-engineer-owns.md`
   (role / goal framing, examples, decomposition, reasoning elicitation, output
   shaping, context grounding, test and iterate) shows up as its own row with
   both providers quoted. "Refusal and safety", "cross-provider portability",
   and "instructions" are added as three more rows for a minimum of eight.
2. **Precision.** Each row cites a *specific* sub-page or section — not the top-level
   overview URL. Links are deep links.
3. **Position.** Divergences are flagged with a hypothesis about *why* the two
   providers' guidance diverges, and the closing synthesis argues a view rather
   than hedging.

What follows is a worked answer the grader can diff a learner's submission against,
plus a rubric and a list of mistakes graders see repeatedly.

## 2. Worked answer or implementation

### 2.1 The annotated side-by-side table

The following is a representative, complete table. Learners may paraphrase
differently, cite different sub-pages within the same hierarchy, or weight
takeaways differently — those variations are fine so long as the shape is
preserved and the cited URL resolves to a specific section the learner actually
read.

| # | Topic | Anthropic says | OpenAI says | Agreement / divergence | My takeaway |
|---|---|---|---|---|---|
| 1 | Role / goal framing | Give Claude a clear persona and define its job ("You are…"); a role framing anchors tone and increases on-task adherence. See [Anthropic — Giving Claude a role](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts). | Write clear instructions: tell the model who it is and what it should do, up-front and in the system/developer message. See [OpenAI — Prompt engineering: Write clear instructions](https://platform.openai.com/docs/guides/prompt-engineering#write-clear-instructions). | **Agreement.** Both treat role framing as table stakes. | Open every new prompt with a one-sentence role plus the job-to-be-done. |
| 2 | Instructions (be clear and direct) | "Be clear and direct"; use short declarative sentences and tell Claude exactly what you want the output to look like. See [Anthropic — Be clear, direct, and detailed](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-direct). | "Include details in your query to get more relevant answers"; longer, more specific queries beat terse ones. See [OpenAI — Tactic: Include details in your query](https://platform.openai.com/docs/guides/prompt-engineering#tactic-include-details-in-your-query-to-get-more-relevant-answers). | **Agreement, different emphasis.** Anthropic emphasises *directness*; OpenAI emphasises *specificity*. Different vocabulary, same move. | When in doubt, add a worked constraint, not another adjective. |
| 3 | Examples (few-shot / multishot) | Use multishot prompting to show the pattern; 3–5 well-chosen examples usually beat verbal instructions. See [Anthropic — Use examples (multishot prompting)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting). | "Provide examples" — show the desired format with worked examples; useful for format adherence and edge cases. See [OpenAI — Tactic: Provide examples](https://platform.openai.com/docs/guides/prompt-engineering#tactic-provide-examples). | **Agreement.** | Prefer two or three *diverse* examples (including a boundary case) over a stack of near-duplicates. |
| 4 | Decomposition of complex tasks | "Chain complex prompts for stronger performance" — split the task into stages, feed each stage's output into the next. See [Anthropic — Chain complex prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts). | "Split complex tasks into simpler subtasks"; use intent classification and summarisation to keep each call simple. See [OpenAI — Strategy: Split complex tasks into simpler subtasks](https://platform.openai.com/docs/guides/prompt-engineering#strategy-split-complex-tasks-into-simpler-subtasks). | **Agreement.** Anthropic frames it as prompt chaining; OpenAI frames it as subtask decomposition. | Chain before you ask for a longer response. |
| 5 | Reasoning elicitation | "Let Claude think (chain-of-thought)"; make the model think before it answers, with an optional `<thinking>` tag. See [Anthropic — Let Claude think (CoT)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought). | "Give models time to think" — ask for the model's reasoning or work before the final answer. See [OpenAI — Strategy: Give models time to think](https://platform.openai.com/docs/guides/prompt-engineering#strategy-give-models-time-to-think). | **Agreement.** | Add a visible reasoning step whenever the task has more than one plausible answer. |
| 6 | Output format shaping / prefill | "Use XML tags" to delimit input and desired output regions; "Prefill Claude's response" for strict shape adherence. See [Anthropic — Use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags) and [Prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response). | "Specify the desired format"; if structure matters, name the structure and prefer the Structured Outputs feature. See [OpenAI — Tactic: Specify the desired format](https://platform.openai.com/docs/guides/prompt-engineering#tactic-ask-the-model-to-specify-the-desired-format) and [OpenAI — Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs). | **Divergence** on *mechanism*: Anthropic leans on XML tags + prefill; OpenAI leans on JSON Schema via Structured Outputs. Both reach the same place (strict output shape). | On Anthropic, prefer XML tags + prefill; on OpenAI, prefer Structured Outputs; on Gemini, prefer `responseSchema`. Keep the schema portable; keep the delivery provider-specific. |
| 7 | Context grounding (reference text) | "Long context tips": place long reference material near the top of the message, between XML tags, and tell the model to quote it. See [Anthropic — Long context tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips). | "Use reference text" to reduce fabrication; ask the model to cite the reference it drew from. See [OpenAI — Strategy: Provide reference text](https://platform.openai.com/docs/guides/prompt-engineering#strategy-provide-reference-text). | **Agreement.** Different placement advice (Anthropic prefers *top*; OpenAI is placement-neutral). | Always inject reference text in a named tag / section and ask for citation of exact spans. |
| 8 | Refusal and safety | System prompts carry the refusal and safety clauses — override language, PII handling, refusal patterns — and belong in the `system` parameter. See [Anthropic — System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts). | Put policy and refusal instructions in the `developer` (ex-`system`) role; the `developer` instructions outrank user instructions in the instruction hierarchy. See [OpenAI — Prompt engineering: Write clear instructions](https://platform.openai.com/docs/guides/prompt-engineering#write-clear-instructions) and the [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html). | **Agreement on *where*, divergence on *role name*** (`system` vs. `developer`). | Keep refusal and safety wording in the top-of-stack role regardless of what each provider names it. |
| 9 | Test and iterate | "Define success criteria" and "Develop test cases"; evaluate prompt changes against the test cases before shipping. See [Anthropic — Define your success criteria](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/define-success) and [Create strong empirical evaluations](https://docs.anthropic.com/en/docs/build-with-claude/develop-tests). | "Test changes systematically" and evaluate model outputs against known-good answers. See [OpenAI — Strategy: Test changes systematically](https://platform.openai.com/docs/guides/prompt-engineering#strategy-test-changes-systematically). | **Agreement.** Both tell the Prompt Engineer: no eval, no ship. | Never change a system prompt without an eval delta — the eval is the diff review. |
| 10 | Cross-provider portability note | Anthropic treats prompts as largely portable but asks authors to re-tune around XML tags and Claude's response-prefill behaviour. (Portability is not called out as its own page; it is implied by the "Techniques" structure.) | OpenAI does not call out portability as a top-level topic; the guide is framed as advice for OpenAI models. | **Divergence (absence).** Neither provider makes portability a headline duty — the gap is the reason mod-104 exists. | Keep provider idiom in a thin adapter layer. The prompt program is portable; the prompt delivery is not. |

> Grader note: deep links above resolve against the product docs as published at the
> time of writing. If a link 404s during grading, that is a *document drift* finding,
> not a learner failure — accept any sibling link in the same section.

### 2.2 Hypotheses for the three divergences

The exercise asks for at least three divergences with a written hypothesis. The
worked answer flags rows 6, 8, and 10. Representative hypotheses:

- **Row 6 — XML tags + prefill vs. Structured Outputs.** Anthropic trained Claude
  on heavy XML-tagged internal data and ships `prefill` as a first-class API knob;
  the docs route authors toward the technique the model is best at. OpenAI
  invested in a JSON-Schema-constrained decoding feature (Structured Outputs)
  and ships it as a server-side guarantee; the docs route authors to the
  mechanism that bypasses prompt-level format drift entirely. Different
  interpreters, different idioms.
- **Row 8 — `system` vs. `developer` role.** OpenAI's rename from `system` to
  `developer` is a surface-level consequence of the published instruction
  hierarchy (platform → developer → user → tool) in the [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html).
  Anthropic kept `system` to preserve API continuity. The authoring move
  underneath is identical: the top-of-stack role carries refusal wording.
- **Row 10 — Portability not called out.** Each provider's docs are written for
  authors building *on that provider*. Portability becomes a concern only when
  the author owns a feature that may swap providers, which is a third-party
  concern. The open-source canon ([DAIR.AI](https://www.promptingguide.ai/))
  and the AI Workforce curriculum (this track, mod-104) carry portability; no
  provider doc will.

### 2.3 Three cross-provider translation examples

Learners pick any three examples from the overview docs; these are worked
examples the grader can compare against. Each translation names which choices
were *mechanical* (API-surface equivalents with no semantic effect) and which
were *judgment* (choices that materially change what the model does).

#### Example A — Summarisation ("summarise this meeting transcript in bullets")

**Anthropic idiom (as shipped in docs):**

```python
system = (
    "You summarise meeting transcripts. Produce <summary> containing 3–5 "
    "concise bullet points. Use <quote> tags around any direct quotes."
)
user = f"<transcript>\n{transcript}\n</transcript>"
```

**OpenAI translation:**

```python
developer = (
    "You summarise meeting transcripts. Return a JSON object with field "
    "'bullets' (3–5 strings) and 'quotes' (array of exact quoted spans)."
)
user = f"Transcript:\n{transcript}"
# request structured outputs with a JSON schema
```

| Decision | Kind | Why |
|---|---|---|
| `system` → `developer` role name | Mechanical | API surface rename only. |
| XML tags → JSON Schema fields | Judgment | Changes how the application downstream parses the output. |
| `<quote>` tag → `quotes[]` array | Judgment | Provider-specific extraction idiom. |
| "3–5 concise bullet points" | Mechanical | Instruction text is portable. |

#### Example B — Classification ("classify a support ticket into one of N categories")

**OpenAI idiom (as shipped in docs):**

```
system: You classify support tickets.
Available categories: bug | feature-request | praise | support-question.
Reply with ONLY the category label.
```

**Anthropic translation:**

```
system: You classify support tickets. Reply with exactly one of the labels
below, wrapped in <category> tags, and nothing else.

<labels>
bug
feature-request
praise
support-question
</labels>
```

| Decision | Kind | Why |
|---|---|---|
| Inline enum → XML `<labels>` | Mechanical | Same list, different delimiter. |
| "Reply with ONLY the label" → `<category>` wrap + "nothing else" | Judgment | Claude benefits from an explicit delimiter to prefill against. |
| Order of labels preserved | Mechanical | No semantic effect. |
| No reasoning step requested | Judgment | Deliberately kept; the OpenAI example did not elicit CoT and the Anthropic translation preserves that choice. |

#### Example C — Structured extraction ("pull the entities from this invoice")

**Anthropic idiom:**

```
Extract from <invoice> the following fields and return them inside
<extracted> tags: vendor_name, invoice_number, total_amount, line_items.
If a field is missing, output <field name="...">unknown</field>.
```

**OpenAI translation:**

```
Extract from the invoice below the fields vendor_name, invoice_number,
total_amount, and line_items. Return a JSON object matching the provided
schema. For any missing field, use the literal string "unknown".
# use Structured Outputs with a JSON schema
```

| Decision | Kind | Why |
|---|---|---|
| XML tags → JSON schema | Mechanical where schemas align; **judgment** where schemas introduce stricter typing than the XML version did (e.g. `total_amount` as `number` vs. free-text string). | Structured Outputs enforces types server-side; the XML version does not. |
| `unknown` sentinel | Mechanical | Same sentinel, both sides. |
| Few-shot invoice example | Judgment (either side) | If added to one, should be added to both; otherwise comparison is unfair. |

### 2.4 Closing synthesis (one paragraph)

> Across both provider overviews, the three behaviours a Prompt Engineer must
> perform regardless of provider are: *shape the program, not the wording*
> (role, goal, output contract, refusal clauses are the instructions that
> survive translation; tags, format sentinels, and SDK keywords are the
> dialect); *elicit reasoning before commitment* (both providers converge on
> chain-of-thought as the technique that most reliably raises quality on
> non-trivial tasks); and *test every change against a fixed suite before it
> ships* (both providers frame prompt-authoring as iteration with evals in the
> loop, not configuration). Everything else — XML tags vs. JSON schema,
> `system` vs. `developer`, prefill vs. Structured Outputs — is translatable
> dialect, which is why mod-104 exists.

## 3. Validation steps

A grader (or the learner self-grading) can run through this checklist:

1. Open the learner's `notes/01-provider-overview-annotations.md`.
2. **Count rows**: ≥ 8 topic rows, each with both columns populated plus a
   takeaway. Fail if < 8 rows or if any row leaves a column empty.
3. **Click each cited link**: each row cites a sub-page or anchor, not just the
   top-level `/prompt-engineering/overview` URL. If three or more rows cite only
   the top-level URL, fail (precision).
4. **Count flagged divergences**: ≥ 3 rows marked as divergence or mixed; each
   divergence has a one-or-two-sentence written hypothesis. Fail if < 3.
5. **Count translation examples**: exactly 3 cross-provider translations, each
   with an explicit *mechanical vs. judgment* annotation per decision.
6. **Read the synthesis**: one paragraph, no bullets, argues a position (names
   three invariants or similar). Fail if the synthesis is a summary rather than
   an argument.
7. **Smell test for inventions**: reject any row that cites provider docs for a
   claim you cannot locate in the docs. The exercise is a reading exercise;
   fabricated citations defeat the point.

## 4. Rubric or review checklist

| Dimension | Weight | Pass | Fail |
|---|---|---|---|
| Coverage of the seven duties from chapter 01 | 20% | All seven duties mapped to a row | Any duty unmapped |
| Minimum row count and column completeness | 10% | ≥ 8 rows, every row complete | < 8 rows, or empty cells |
| Precision of citations | 15% | Every row cites a sub-page or anchor | ≥ 3 rows cite only the top-level URL |
| Divergence hypotheses | 15% | ≥ 3 divergences, each with a 1–2 sentence hypothesis | < 3, or hypotheses are empty / hand-waved |
| Cross-provider translations | 20% | 3 translations, each with mechanical-vs-judgment annotation on every decision | Fewer than 3, or annotation missing |
| Synthesis is an argument | 15% | Single paragraph, no bullets, argues a position | Multiple paragraphs, bullets, or hedged summary |
| Honesty about uncertainty | 5% | Learner flags claims they could not verify in the source docs with an explicit research-TODO marker (HTML comment or equivalent) | Hallucinated specifics presented as fact |

A passing submission scores ≥ 70%. A submission that invents citations fails
automatically regardless of other dimensions — fabrication is the only
non-recoverable fault at this altitude.

## 5. Common mistakes

- **Citing the top-level overview URL for every row.** The point of the
  exercise is to drive the learner *into* the provider doc sub-pages. If
  Anthropic's row cites `/prompt-engineering/overview` and OpenAI's row cites
  `/guides/prompt-engineering`, no sub-reading happened. Fail precision.
- **Paraphrasing in the provider's words rather than the learner's.** The
  learner should restate each claim in their own voice; verbatim quotes bypass
  comprehension. Grader sanity check: does the paraphrase read like the
  learner understood or like they CTRL-F'd a heading?
- **Making every row an agreement row.** Reality is messier. If the learner
  flagged zero divergences, they did not read with enough care. The
  `system`/`developer` rename and the XML-vs-Structured-Outputs difference are
  the two divergences every attentive reader finds.
- **Listing wording differences as "divergence" when both docs make the same
  authoring move.** "Give Claude a role" and "Write clear instructions" are
  different sentences, not divergent advice.
- **Treating the synthesis as a TL;DR summary.** The synthesis must take a
  position — three invariants, the three must-dos, an argument. A list of
  "both providers agree on X, Y, Z" is not an argument.
- **Inventing a Gemini column with made-up citations.** The stretch goal is
  optional; if the learner adds Gemini, it must be cited with the same
  precision as the primary columns. Do not accept a Gemini column written from
  memory.
- **Forgetting that OpenAI's "system" role is now called `developer`.**
  Learners who have not read the [OpenAI Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html)
  often miss this rename. The row-8 answer should name both.

## 6. References

Official provider documentation (primary sources for every claim above):

- [Anthropic — Prompt engineering overview](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- [Anthropic — Be clear, direct, and detailed](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/be-clear-direct)
- [Anthropic — Use examples (multishot prompting)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/multishot-prompting)
- [Anthropic — Let Claude think (chain of thought)](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-of-thought)
- [Anthropic — Use XML tags](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags)
- [Anthropic — Prefill Claude's response](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/prefill-claudes-response)
- [Anthropic — Chain complex prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- [Anthropic — Long context tips](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/long-context-tips)
- [Anthropic — System prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/system-prompts)
- [Anthropic — Define your success criteria](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/define-success)
- [OpenAI — Prompt engineering guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [OpenAI — Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs)
- [OpenAI — Model Spec](https://cdn.openai.com/spec/model-spec-2024-05-08.html)

Local lesson context:

- `lessons/mod-101-role-ladder-and-scope-boundary/01-what-a-prompt-engineer-owns.md` — the seven duties the table rows must cover.
- `lessons/mod-101-role-ladder-and-scope-boundary/05-prompting-as-programming.md` — motivates the synthesis's "invariants across providers" framing.
- `lessons/mod-101-role-ladder-and-scope-boundary/resources.md` — the full list of provider doc entry points.
