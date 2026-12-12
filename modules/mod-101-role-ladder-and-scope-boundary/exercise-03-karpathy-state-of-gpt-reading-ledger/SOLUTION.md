# exercise-03 — Karpathy "State of GPT" reading ledger — Reference Solution

## 1. Solution overview

This is a **reading-and-reflection** exercise. The deliverable is five
markdown files under `notes/` that together form a defensible stance the
learner can return to whenever the question "why did we structure the prompt
this way?" comes up in a review:

- `03-karpathy-ledger.md` — timestamped notes against the Karpathy talk.
- `03-prompt-programming-ledger.md` — section-anchored notes against the
  Reynolds & McDonell paper.
- `03-karpathy-x-reynolds.md` — a two-column crosswalk.
- `03-applied-stance.md` — a before/after rewrite of one of the learner's own
  prompts with semantic reframes flagged distinctly from wording changes.
- `03-stance.md` — a 300–500 word position statement.

A passing submission demonstrates:

1. **The learner watched and read the primary sources**, not a summary of them
   — evidenced by timestamps and section anchors that the grader can click
   through to.
2. **The learner can separate "wording change" from "semantic change"** in
   their own prompt — the Reynolds & McDonell test for whether you have
   internalised prompting-as-programming.
3. **The closing stance is an argument, not a book report** — it should read
   as something the learner would defend in a whiteboard interview.

What follows is a worked answer the grader can use as reference, plus a
rubric. Timestamps for the Karpathy video are **placeholders by design**:
videos get re-encoded, re-uploaded, or supplanted. The learner captures
actual timestamps at viewing; the grader verifies the shape and density, not
the specific numbers.

## 2. Worked answer or implementation

### 2.1 `03-karpathy-ledger.md` — the Karpathy watch ledger (worked example)

> **Source:** Andrej Karpathy — "State of GPT" (Microsoft Build 2023)
> <https://www.youtube.com/watch?v=bZQun8Y4L2A>

> **Note on timestamps.** The ledger below uses section-level labels
> (**Stage 1 — Pretraining**, **Stage 2 — SFT**, etc.) rather than
> hard-coded `MM:SS` references. When the learner watches, they fill in
> actual timestamps. Graders should check the ledger has ≥ 10 timestamped
> entries at least some of which point into the practical-advice arc (the
> "State of GPT, Part 2" section in the talk).

#### Claims about what prompting *is doing to the model*

| Ref | Section | Claim | Timestamp |
|---|---|---|---|
| K-W1 | Pretraining overview | The base model is a *document completion engine*; everything the fine-tuned model "knows" is first learned as next-token prediction over the pretraining corpus. | _(learner records timestamp at viewing)_ |
| K-W2 | SFT | Supervised fine-tuning teaches the model to prefer helpful completions on paired instruction/response data; this is where "assistant-shape" behaviour comes from. | _(learner records timestamp at viewing)_ |
| K-W3 | RLHF | The reward model is trained from human comparisons; RLHF shifts the distribution of completions without adding new knowledge. | _(learner records timestamp at viewing)_ |
| K-W4 | System-1 / System-2 | LLMs default to *system-1* (shallow, fast) continuations; eliciting *system-2* (deliberate reasoning) requires scaffolding — CoT, scratchpads, tool use. | _(learner records timestamp at viewing)_ |
| K-W5 | Conditioning, not commanding | The prompt *conditions the sampler*; instruction-following is a trained behaviour, not an architectural guarantee. | _(learner records timestamp at viewing)_ |
| K-W6 | Tools / retrieval | Tool use and retrieval *move work out of the model's weights* and into the context window the Prompt Engineer controls. | _(learner records timestamp at viewing)_ |

#### Practical-advice claims (Karpathy, Part 2 — "GPT in Practice")

| Ref | Section | Advice | Chapter 01 duty it maps to |
|---|---|---|---|
| K-P1 | — | Give models time to think (CoT, scratchpads). | Reasoning elicitation. |
| K-P2 | — | Use external tools heavily; the model should not do work a calculator can do better. | Tool-call prompt authoring (mod-108). |
| K-P3 | — | Experiment with few-shot carefully; a few good examples > many mediocre ones. | Examples. |
| K-P4 | — | Specify the desired output format; the model will not infer the shape the application wants. | Output shaping. |
| K-P5 | — | Retrieve and ground; prefer in-context evidence over model recall when stakes are real. | Context grounding. |
| K-P6 | — | Fine-tune only if you really have to; prompting is cheaper, faster, reversible. | The prompt-vs-train escalation decision. |
| K-P7 | — | Think of the model as a "colleague with uneven skills" — fast, broad, unreliable, occasionally brilliant, sometimes confidently wrong. Manage it the way you'd manage such a colleague. | Role framing + test-and-iterate discipline. |

#### Concepts flagged `[?]` as mod-102 entry points

Representative list the learner might capture. `[?]` markers point at terms
mod-102 unpacks:

- `[?]` *Self-consistency sampling* — "majority vote over many CoT samples." How is the voting threshold chosen?
- `[?]` *Tree-of-thoughts* (mentioned indirectly) — decomposition beyond a linear CoT.
- `[?]` *Mode collapse under RLHF* — Karpathy notes RLHF narrows the output distribution. What does that imply for creativity-style prompts?
- `[?]` *System-1 vs. system-2 framing* — Kahneman reference; how literally should it be read?
- `[?]` *Base model vs. assistant model prompting differences* — when is each one actually accessible to a Prompt Engineer at a product company?

**Grader check:** at least 10 timestamped entries across the "what prompting
is doing" and "practical advice" buckets combined. At least 3 `[?]` entries.

### 2.2 `03-prompt-programming-ledger.md` — Reynolds & McDonell (worked example)

> **Source:** Reynolds & McDonell — "Prompt Programming for Large Language
> Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350, 2021)
> <https://arxiv.org/abs/2102.07350>

#### The paper's core argument, in one sentence

> *Prompting is not a configuration hack and not merely few-shot learning;
> it is a programming discipline whose "programs" are natural-language task
> descriptions whose semantics are defined by the pre-trained model.*

#### The four framings from chapter 05, mapped to the paper

| Framing (chapter 05) | Where argued in the paper | One-line gloss |
|---|---|---|
| **"The prompt is the task description, not the training set."** | The paper opens by arguing few-shot examples *reorient* the model to pretraining-implicit tasks rather than teaching the task at inference time. See the paper's **"Few-shot examples as task location, not training" / Introduction & §2** discussion. _(Learners should confirm the exact section header against their copy of the PDF when writing it up.)_ | Examples remind the model of a known task; they do not teach a new one. |
| **"The prompt is a program whose semantics is defined by the model."** | The paper's **"prompt programming" framing in §1 and §3** — each model is an *interpreter* with its own semantics for the same prompt text. | Same prompt, different interpreter, different program behaviour. |
| **"Prompt engineering is the design of task framings."** | The paper's **"task reframing" examples in §4** — translation framed as fill-in-the-blank, Q&A framed as monologue, etc. | Reframe the task before you tune the wording. |
| **"Prompt programs have semantics beyond the literal instructions."** | The paper's **"meta-prompts" and persona-style conditioning discussion in §5** — tone, register, and discourse convention condition the sampler. | The words around the instruction matter as much as the instruction. |

> Learners should open the PDF and annotate the exact section each claim is
> sourced to. The headings above are representative; graders should check
> that *some* section anchor is cited per framing and that the anchor
> plausibly contains the argument.

#### Three concrete task-reframing examples from the paper (with gloss)

| Example | Reframing move | Gloss |
|---|---|---|
| **Translation as a fill-in-the-blank** | "Translate X" → "The French for X is …" | Converts the task to a continuation shape that pretraining has seen in bilingual corpora; model performance improves without the instruction being clearer. |
| **Question-answering as monologue** | "Q: … A: …" → "An expert on X explains: …" | Reframes Q&A as expository prose, activating a different pretraining slice (encyclopedia-shaped text). |
| **Reasoning as self-dialogue / self-prompting** | "Solve problem X" → "I'll walk through this step by step. First …" | The *first-person reasoning voice* recruits a different reasoning distribution than imperatives aimed at the model. |

**Grader check:** all four framings named and each cites *some* paper section;
≥ 3 reframing examples with a one-line gloss each.

### 2.3 `03-karpathy-x-reynolds.md` — the crosswalk (worked example)

Two-column table mapping each major Karpathy claim to the closest claim (or
absence) in Reynolds & McDonell:

| Karpathy (2023) | Reynolds & McDonell (2021) | Relation |
|---|---|---|
| "Give models time to think" (CoT, scratchpad) | Self-dialogue / self-prompting reframing examples, §5 | **Same move, different vocabulary.** Karpathy names it CoT after Wei et al. 2022 — a result that post-dated Reynolds & McDonell. Reynolds & McDonell set up the *frame* that makes CoT make sense (task reframing). |
| "Use external tools heavily" | Not emphasised; the paper predates the tool-use wave | **Karpathy has incorporated empirical evidence Reynolds & McDonell do not pick up.** Tools are a 2023 practice; 2021 is pre-ReAct, pre-Toolformer. |
| "Experiment with few-shot" | Few-shot reframed as "task location, not training," §2 | **Karpathy practitioner summary; Reynolds & McDonell theoretical argument.** Same stance, different altitude. |
| "Specify desired output format" | Output structure as *discourse-level semantics* (§5) | **Agreement, different vocabulary.** |
| "Retrieve and ground" | Reynolds & McDonell discuss *context-length* constraints and in-prompt grounding; retrieval-augmentation per se is post-2021 | **Karpathy incorporates a post-2021 practice** (RAG came of age 2022–2023). |
| "Prompting conditions the sampler, doesn't command it" | The paper's central framing — prompt programs have semantics beyond literal instructions | **Same move; Reynolds & McDonell state it more formally.** |
| "System 1 / System 2" framing | Reynolds & McDonell do not use Kahneman vocabulary; they frame it as *task reframing* and *meta-prompts* | **Karpathy repackages a 2021 insight in a 2023 pop-cognitive vocabulary.** |
| "Finetune only if you really have to" | Not addressed (fine-tune / prompt tradeoff is largely a 2022+ practitioner concern) | **Karpathy practitioner heuristic absent from the earlier research paper.** |
| — | *Interpreter semantics vary by model* (Reynolds & McDonell §3) | **Reynolds & McDonell make a theoretical claim Karpathy does not pick up on** — cross-provider authoring (mod-104) picks it up directly. |
| — | *Meta-prompts* and persona-style conditioning as semantics-affecting moves | **Reynolds & McDonell theoretical claim** — mod-109 operationalises it for agent personas. |

**Grader check:** ≥ 8 crosswalk rows; each row is one of {same-vocabulary,
different-vocabulary, Karpathy-post-2021-addition, Reynolds-McDonell-only}.

### 2.4 `03-applied-stance.md` — the before/after rewrite (worked example)

The exercise asks the learner to pick any prompt they have written. The grader's
job is to check the *shape* of the rewrite, not the specific prompt. Below is
a worked example on a plausible learner prompt to demonstrate the shape.

#### Original prompt (verbatim)

```
System: You are an assistant that summarises PR descriptions.

User: Summarise this PR description into a one-paragraph summary suitable
for release notes.

<pr_description>
{{pr_description}}
</pr_description>
```

#### Score against the ten day-to-day behaviours (chapter 05)

| # | Behaviour | Original prompt | Finding |
|---|---|---|---|
| 1 | Never ship without an eval delta | n/a (not shippable as-is) | **Not applicable to a one-off.** |
| 2 | Name each prompt variant | No variant naming | **Violates.** |
| 3 | Decompose into reusable blocks | Monolithic prompt | **Violates.** |
| 4 | Write the expected output format down before writing the prompt | "One-paragraph" is weakly specified | **Violates.** |
| 5 | Write failure-mode cases | No empty-PR-description branch | **Violates.** |
| 6 | Keep provider wording in a thin layer | Uses no provider-specific features | **Practises** (accidentally). |
| 7 | Reframe before you tweak | "Summarise … into release notes" is a direct instruction, not reframed | **Violates.** |
| 8 | Elicit reasoning explicitly | No reasoning step | **Violates.** |
| 9 | Compose tools as context | n/a | **Not applicable.** |
| 10 | Version in a registry | Inline in a notebook | **Violates.** |

#### Rewrite — applying the violated behaviours

```
System: You draft release-note paragraphs from pull-request descriptions.

Your reader is a user of the product, not an engineer on the team.
Omit implementation detail; name user-visible changes; name any required
user action; name any deprecation.

For each PR description, produce the output in exactly this shape:

  Reasoning: <2-3 sentences identifying which parts of the PR are
             user-visible vs. implementation detail, and which (if any)
             require the user to act>
  Summary:   <one paragraph suitable for the release notes, written in
             the voice of the product>

If the PR description contains no user-visible change, output exactly
"Reasoning: no user-visible change. Summary: (omit from release notes)".

<pr_description>
{{pr_description}}
</pr_description>
```

#### Semantic vs. wording annotation

| Change | Kind | Why |
|---|---|---|
| Role reframed from "assistant that summarises" → "drafter writing for a user, not an engineer" | **Semantic** — recruits a release-notes-shape slice of pretraining rather than a code-summary slice (Reynolds & McDonell "task framing"). |
| Added `Reasoning:` → `Summary:` structure | **Semantic** — this is Karpathy's "give it time to think" applied to a classification-shaped sub-decision (user-visible vs. implementation detail). |
| Added "omit implementation detail; name user-visible changes" | **Wording** — tightens an under-specified "release notes" into concrete criteria. |
| Added the "no user-visible change" fall-through | **Semantic** — the prompt now has a *degenerate-case policy* (Reynolds & McDonell "programs are defined by what they refuse as much as what they produce"). |
| Preserved the `<pr_description>` tag | **Wording** — structural consistency only. |

**Grader check:** before/after prompt present; ≥ 1 change flagged
*semantic*; ≥ 1 flagged *wording*; the distinction is defensible.

### 2.5 `03-stance.md` — the one-page stance (worked example, ~ 400 words)

> **How I think prompts work, and how it shapes my daily practice.**
>
> A prompt is not a configuration knob and it is not a few-shot training
> procedure. It is a *program in natural language whose interpreter is the
> model*. Karpathy's "State of GPT" names the four programming layers the
> engineer meets — pretraining, SFT, RLHF, and (fourth and only one at
> runtime) the prompt. Reynolds & McDonell's "Prompt Programming" names the
> missing primitive that makes the fourth layer work: *task framing*. The
> prompt doesn't instruct a computer; it *locates* a task the pretraining
> corpus has implicitly already performed, and it *biases* the sampler
> toward the slice of pretraining that performed the task well.
>
> Three practical consequences fall out for me daily.
>
> First, I write the *expected output format down before the prompt*. If I
> cannot describe the output shape in a sentence, the prompt is not yet a
> program — it is a wish. The output contract is the type signature; the
> rest of the prompt is the function body. This maps directly to Reynolds &
> McDonell's claim that prompt programs have *semantics beyond the literal
> instructions*: the shape of the output is as much of the program as the
> words of the instruction.
>
> Second, I *reframe before I tweak*. Mishra et al. and Reynolds & McDonell
> both argue the same point from different directions: reaching for the
> adjective ("be more concise", "be more specific") is cheap but almost
> always weaker than reframing the task into a shape pretraining has seen
> more often. A "triage this feedback" prompt beats a "classify this
> feedback" prompt not because triage is clearer — they're equally clear —
> but because *triage* activates a more useful pretraining slice. Karpathy's
> "colleague with uneven skills" framing is a reminder that part of the job
> is choosing which colleague-skill to summon.
>
> Third, I *elicit reasoning explicitly* when the task has more than one
> plausible answer. Karpathy's "give it time to think" is not a magic
> incantation; it's a programming move that forces a system-2 pass before
> commitment. If I don't add it on tasks where humans would reach for a
> scratchpad, I am asking for shallow answers and accepting them.
>
> Treating prompts as programs changes what work surrounds them. Programs
> need version control; prompts land in a registry. Programs need tests;
> prompts have eval sets. Programs need reviewers; prompts have design
> docs. Programs are defined as much by what they refuse as what they
> produce; prompts carry explicit failure-mode clauses. This is the
> operational core of the Prompt Engineer role, and it starts from the
> stance.

Count: ~400 words. Both Karpathy and Reynolds & McDonell cited in their own
vocabulary. Position: argued, not hedged.

## 3. Validation steps

1. Open each of the five expected files under `notes/`. Any missing file is
   an automatic fail against the acceptance criteria.
2. **Karpathy ledger density check**: count timestamped entries across the
   "what prompting does" and "practical advice" buckets. Fail if < 10.
3. **Karpathy `[?]` check**: ≥ 3 concepts flagged as unresolved entry-points
   for mod-102.
4. **Reynolds & McDonell completeness check**: all four framings named; each
   framing cites some paper section (not just the arXiv URL).
5. **Crosswalk density check**: ≥ 8 rows; each row labelled with the type of
   relation (same vocabulary / different vocabulary / post-2021 Karpathy
   addition / Reynolds-only theoretical claim).
6. **Applied-stance rewrite check**: original prompt present verbatim;
   behaviour-by-behaviour scoring present; rewrite present; at least one
   change flagged *semantic* and at least one *wording*; the distinction is
   defensible.
7. **Stance statement check**: single file, 300–500 words, no bullet points,
   argues a position, cites both Karpathy and Reynolds & McDonell at least
   once each using their vocabulary ("task framing", "conditioning", "system
   1/2", "prompt as program").

## 4. Rubric or review checklist

| Dimension | Weight | Pass | Fail |
|---|---|---|---|
| All five notes files present | 10% | Yes | Any missing |
| Karpathy ledger: ≥ 10 timestamped entries, both buckets covered | 15% | Yes | < 10, or only one bucket |
| Karpathy ledger: ≥ 3 `[?]` entries pointing at mod-102 entry-points | 5% | Yes | < 3 |
| Reynolds & McDonell ledger: all four framings named + section anchors | 15% | Yes | Any framing missing |
| Reynolds & McDonell ledger: ≥ 3 reframing examples with gloss | 10% | Yes | < 3 |
| Crosswalk: ≥ 8 rows labelled with relation type | 15% | Yes | < 8 or unlabelled |
| Applied stance: before/after rewrite with semantic-vs-wording distinction | 15% | Yes, defensible | Missing or distinction undefended |
| Stance statement: 300–500 words, argues a position, cites both sources in their vocabulary | 15% | Yes | Summary instead of argument; off word count; one or both sources uncited |

Pass ≥ 70%.

## 5. Common mistakes

- **Treating the ledger as a summary of Karpathy's talk rather than the
  learner's own notes.** The grader should be able to read the ledger and
  see *the learner thinking*, not a transcript. A ledger with timestamps but
  no `[?]` entries is almost always a transcription rather than a reading.
- **Citing only the arXiv URL for Reynolds & McDonell.** The paper is short;
  each of the four framings lives in a specific section. "The paper argues
  X" without a section anchor is a sign the learner did not actually locate
  the argument.
- **Confusing "clearer wording" with "semantic reframe."** The Reynolds &
  McDonell test: if the rewrite could plausibly change which slice of
  pretraining the model draws from, it is semantic; if it only clarifies the
  same request, it is wording. Learners who flag every change as "semantic"
  have not internalised the distinction.
- **Writing the stance as a book report.** Signs: starts with "Karpathy
  argues…"; uses passive voice throughout; never says "I." A stance is a
  position — first-person, argued, specific about daily practice.
- **Skipping the applied-stance rewrite because "my old prompt was bad."**
  The exercise is more valuable the worse the original prompt was. The
  rewrite is where learning lives.
- **Hard-coding fake Karpathy timestamps.** A ledger with suspiciously
  round timestamps (`04:00`, `08:00`, `12:00`) is a tell for guessed
  timestamps. Graders should fail this on sight; the fix is a re-watch.
- **Treating the "three reframings from the paper" as the same reframing
  three times.** The paper offers reframing moves of different *types*
  (translation-as-fill-in-blank, Q&A-as-monologue, reasoning-as-self-prompt).
  Three variations of the same move is one example, not three.

## 6. References

Primary sources (required reading / viewing):

- [Andrej Karpathy — "State of GPT" (Microsoft Build 2023)](https://www.youtube.com/watch?v=bZQun8Y4L2A)
- [Reynolds & McDonell — "Prompt Programming for Large Language Models: Beyond the Few-Shot Paradigm" (arXiv:2102.07350)](https://arxiv.org/abs/2102.07350)

Stretch-goal sources cited in the exercise:

- [Lilian Weng — "Prompt Engineering"](https://lilianweng.github.io/posts/2023-03-15-prompt-engineering/)
- [Mishra et al. — "Reframing Instructional Prompts to GPTk's Language" (arXiv:2109.07830)](https://arxiv.org/abs/2109.07830)

Local lesson context:

- `lessons/mod-101-role-ladder-and-scope-boundary/05-prompting-as-programming.md`
  — the "ten day-to-day behaviours" list the applied-stance rewrite is
  scored against.
- `lessons/mod-101-role-ladder-and-scope-boundary/resources.md` — the full
  reading list.
