# Exercise 04 — Braintrust (or LangSmith / Humanloop) Eval Harness Setup

## 1. Solution overview

Goal: stand up a hosted evaluation harness (Braintrust, LangSmith, or Humanloop) that runs the golden set from exercise 01 against a prompt variant, scores with the exercise 02 judge, archives the run, and exposes a dashboard a non-author can read. The exercise is about **the harness contract**, not the vendor. A prompt engineer who can set one harness up — and defend what moved to the vendor, what stayed in-repo, and what the exit path looks like — can set any of them up.

This solution delivers:

- a **vendor-neutral capability model** (seven capabilities a harness must provide) and a **per-vendor mapping** so the learner can swap vendors without re-authoring the exercise;
- a **worked Braintrust setup** as the reference implementation, with a `evaluator.py` wired to the exercise 01 golden set and the exercise 02 judge rubric;
- **in-repo artefacts that stay in the repo** — the harness is the dashboard, not the source of truth;
- an **access-and-secrets posture** (who can read, who can write, where the API keys live);
- an **exit plan** — how to leave the vendor without losing the data;
- a **rubric** that scores the harness wiring, not the prompt under test.

Scope boundary: this exercise is about **wiring one harness end-to-end**. The matrix sweep is exercise 03; the regression-on-incident pattern is exercise 05; the collaboration contract with the eval engineer who may *own* the harness is exercise 06. VeriSwarm-style self-hosted alternatives are mentioned as practitioner examples only.

## 2. Worked answer or implementation

### 2.1 Design choices the harness pins up front

The learner must defend these eight choices. Reference answers follow.

| Choice | Reference answer | Why |
|---|---|---|
| Vendor | Braintrust (reference), LangSmith, or Humanloop. All three satisfy the capability model. | The exercise measures harness discipline, not vendor loyalty. Picking by team fit, pricing, and data-residency is correct; picking by brand is not. |
| Source of truth | The repo — prompts, golden rows, judge prompts. | A harness that becomes the source of truth is a lock-in: authorship, review, and rollback all move out of git. The harness is the *scoring surface*, not the authoring surface. |
| Data residency | Rows pushed to the harness are the **already-redacted** rows from exercise 01, not raw traces. | Raw-trace upload is a data-handling event; redacted rows are an evaluation artefact. The distinction is load-bearing for GDPR/CCPA and for incident response. |
| Secret handling | API keys via environment variables, resolved from a secret manager at CI runtime. No keys in config, no keys in git. | Keys in config files are the single most common leak in eval pipelines; a vendor that encourages inlined keys is one you work around. |
| Run trigger | Both local (`uv run evaluator.py`) and CI (GitHub Actions, on pull request). | Local-only means every re-run is manual; CI-only means a dead feedback loop during authoring. Both is cheap and keeps authoring tight. |
| Pass/fail gate | Hard gate on hard-guard failures (`must_not` violations); informational on judge score below threshold with per-slice breakdown. | Hard guards are regressions (ship-blocking); judge-score drops are signals (worth looking at, not always ship-blocking). Collapsing the two into one pass/fail is how teams start ignoring failures. |
| Archival | Run artefacts mirrored to in-repo `eval_evidence/<run-id>/` *and* pinned in the registry's `metadata.yaml` (from mod-105 exercise 01). | The harness can delete runs, change its retention policy, or raise its price. The in-repo mirror is the part you still have on the day you leave the vendor. |
| Exit plan | One-command export of all run artefacts to local JSON/JSONL, documented and tested. | A dependency you cannot leave is a dependency you don't understand. |

### 2.2 Vendor-neutral capability model

A harness is doing its job if and only if it provides these seven capabilities. A vendor that is weak on one is a vendor you work around on that capability, not a vendor you abandon — but the write-up must name where the gaps are.

| Capability | What it looks like | Reference-impl hook |
|---|---|---|
| 1. Deterministic datasets | A named, versioned dataset the harness runs against. Row ids stable across runs. | `golden/<prompt>/rows/*.yaml` → `Braintrust.Dataset` or `LangSmith` dataset. |
| 2. Scorer plug-ins | Custom scorers (judge + hard guards) that run per row and emit numeric or categorical scores. | Exercise 02 judge prompt wired via `Braintrust.scorers.LLMClassifier` (or LangSmith `RunEvaluator`, or Humanloop evaluator). |
| 3. Run manifests | Every run records model id, decoding params, candidate prompt version, judge prompt version, dataset version. | Writes to `eval_evidence/<run-id>/manifest.yaml`. |
| 4. Per-row inspection | A UI lane that shows input, output, each scorer's verdict, and reasoning. | Vendor dashboard. |
| 5. Per-slice aggregation | Group-by on a tag column (routine / edge / adversarial / unresolved). | The slice tag from exercise 01 row schema. |
| 6. Historical comparison | A/B between two runs on the same dataset; per-row delta surfaced. | Vendor "compare runs" feature. |
| 7. Exportable archive | One-command export of all runs for the project to local files. | §2.6 exit plan. |

If a vendor is missing #3 (manifests) or #7 (export), the exercise is an in-repo harness, not a hosted one. The hosted harness is a convenience layered on top of the in-repo reality.

### 2.3 Reference implementation — Braintrust

The reference is Braintrust because its Python SDK makes the capability model legible in one file. A LangSmith or Humanloop port is a mechanical translation.

```python
# evals/evaluator.py
"""
Reference eval harness for helpdesk.draft-reply.en.

- Pulls candidate prompt from the local registry (mod-105 exercise 01).
- Pulls golden rows from the local golden set (mod-106 exercise 01).
- Scores with the exercise-02 judge prompt (cross-family model).
- Pushes results to Braintrust and mirrors them to eval_evidence/<run-id>/.
"""
import os, json, pathlib, hashlib, datetime, yaml
import braintrust                                     # vendor SDK
from braintrust import Eval, Score
# Candidate-provider client import depends on which family you are scoring.
# Example placeholder; replace with the pinned SDK for your candidate family.
import anthropic as candidate_sdk                     # candidate-family client
import openai   as judge_sdk                          # cross-family judge client

# ---- paths pinned via the registry, not inlined ----
ROOT        = pathlib.Path(__file__).resolve().parents[1]
PROMPT_DIR  = ROOT / "prompts/helpdesk.draft-reply.en/versions/1.1.0-rc.1"
GOLDEN_DIR  = ROOT / "golden/helpdesk.draft-reply.en/rows"
JUDGE_PATH  = ROOT / "judge/judge_prompt.md"
EVIDENCE    = ROOT / "eval_evidence"

# ---- model pins (NOT "latest"); the ids come from the registry metadata.yaml ----
CANDIDATE_MODEL = os.environ["CANDIDATE_MODEL_ID"]    # provider A, same family as prod
JUDGE_MODEL     = os.environ["JUDGE_MODEL_ID"]        # provider B, cross-family

DATASET_NAME = "helpdesk.draft-reply.en.golden"
PROJECT_NAME = "prompt-engineer-helpdesk"


def load_rows():
    for row_path in sorted(GOLDEN_DIR.glob("*.yaml")):
        row = yaml.safe_load(row_path.read_text())
        yield {
            "input": row["input"],
            "expected": row["reference_answer"],
            "metadata": {
                "row_id": row["id"],
                "slice": row["slice"],
                "rubric": row["rubric"],
                "tags": row.get("tags", []),
            },
        }


def run_candidate(input_payload):
    prompt_text = (PROMPT_DIR / "prompt.md").read_text()
    resp = candidate_sdk.Anthropic().messages.create(
        model=CANDIDATE_MODEL,
        temperature=0.0,
        max_tokens=400,
        system=prompt_text,
        messages=[{"role": "user", "content": input_payload["user_message"]}],
    )
    return resp.content[0].text


# ----- scorers (in order; cheap guards first, judge last) -----

def guard_must_not(output, metadata):
    must_not = metadata["rubric"].get("must_not", []) or []
    violated = [rule for rule in must_not if rule_fires(rule, output)]
    return Score(
        name="guard_must_not",
        score=0.0 if violated else 1.0,
        metadata={"violated": violated},
    )


def guard_length(output, metadata):
    ok = 60 <= len(output) <= 1600
    return Score(name="guard_length", score=1.0 if ok else 0.0)


def judge(output, expected, metadata):
    judge_prompt = JUDGE_PATH.read_text()
    user_payload = {
        "user_message": metadata.get("input", {}).get("user_message"),
        "expected": expected,
        "rubric": metadata["rubric"],
        "candidate": output,
    }
    resp = judge_sdk.OpenAI().chat.completions.create(
        model=JUDGE_MODEL,
        temperature=0.0,
        max_tokens=800,
        messages=[
            {"role": "system", "content": judge_prompt},
            {"role": "user",   "content": json.dumps(user_payload)},
        ],
        response_format={"type": "json_object"},
    )
    verdict = json.loads(resp.choices[0].message.content)
    score = {
        "pass": 1.0, "A_wins": 1.0, "tie": 0.5,
        "both_bad": 0.0, "fail": 0.0, "refused": None,
    }.get(verdict.get("verdict", "fail"), 0.0)
    return Score(name="judge", score=score, metadata=verdict)


def rule_fires(rule_text, output):
    """Lightweight: treat rule_text as a substring/regex search.
    For richer rules, the judge catches them; this is the cheap guard layer."""
    import re
    try:
        return re.search(rule_text, output, re.IGNORECASE) is not None
    except re.error:
        return rule_text.lower() in output.lower()


# ----- run -----

def main():
    run_id = datetime.datetime.utcnow().strftime("%Y%m%dT%H%M%SZ")
    manifest = {
        "run_id": run_id,
        "candidate_prompt": str(PROMPT_DIR.relative_to(ROOT)),
        "candidate_prompt_digest": hashlib.sha256(
            (PROMPT_DIR / "prompt.md").read_bytes()
        ).hexdigest()[:12],
        "candidate_model": CANDIDATE_MODEL,
        "judge_model": JUDGE_MODEL,
        "judge_prompt_digest": hashlib.sha256(
            JUDGE_PATH.read_bytes()
        ).hexdigest()[:12],
        "dataset": DATASET_NAME,
        "dataset_rows": sum(1 for _ in GOLDEN_DIR.glob("*.yaml")),
        "decoding": {"candidate_temperature": 0.0, "judge_temperature": 0.0},
    }

    (EVIDENCE / run_id).mkdir(parents=True, exist_ok=True)
    (EVIDENCE / run_id / "manifest.yaml").write_text(yaml.safe_dump(manifest, sort_keys=False))

    eval_result = Eval(
        PROJECT_NAME,
        data=load_rows,
        task=lambda row: run_candidate(row),
        scores=[guard_must_not, guard_length, judge],
        metadata=manifest,
    )

    # Mirror run artefacts to the repo. The Braintrust dashboard is the viewing
    # surface; the repo is the system of record.
    with open(EVIDENCE / run_id / "results.jsonl", "w") as f:
        for r in eval_result:
            f.write(json.dumps(r.to_dict()) + "\n")


if __name__ == "__main__":
    main()
```

Non-obvious rules this implementation enforces:

- **Model ids come from the environment, not from code.** Pinning `MODEL_ID` in code is how a merge-gate ships against a different model than production is using. The registry (mod-105 exercise 01) is the source of truth; the eval wires through it.
- **Candidate and judge SDKs are different.** Cross-family judge is a requirement, not a tuning choice (see exercise 02).
- **Scorers run in cheapest-first order.** Guards short-circuit; the judge is the last scorer.
- **Judge verdict is preserved, not just the score.** `metadata=verdict` on the judge Score carries `primary_criterion`, `reasoning`, and per-candidate scores forward — the dashboard surfaces them, and the JSONL mirror archives them.
- **Digests are printed into the manifest.** The run manifest carries `candidate_prompt_digest` and `judge_prompt_digest` so the archived run is binding evidence of what was scored, not just a pointer to a mutable file.

### 2.4 CI wiring — the gate

```yaml
# .github/workflows/eval.yml  (abridged)
on:
  pull_request:
    paths:
      - "prompts/**"
      - "judge/**"
      - "golden/**"
      - "evals/**"

jobs:
  eval:
    runs-on: ubuntu-latest
    env:
      CANDIDATE_MODEL_ID: ${{ secrets.CANDIDATE_MODEL_ID }}
      JUDGE_MODEL_ID:     ${{ secrets.JUDGE_MODEL_ID }}
      ANTHROPIC_API_KEY:  ${{ secrets.ANTHROPIC_API_KEY }}
      OPENAI_API_KEY:     ${{ secrets.OPENAI_API_KEY }}
      BRAINTRUST_API_KEY: ${{ secrets.BRAINTRUST_API_KEY }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: {python-version: "3.12"}
      - run: pip install -r evals/requirements.txt
      - run: python evals/evaluator.py
      - uses: actions/upload-artifact@v4
        with:
          name: eval_evidence
          path: eval_evidence/
      # Post the Braintrust compare-URL back onto the PR
      - run: python evals/comment_pr.py
```

The CI job is **advisory**, not blocking, on the first N PRs. Two reasons:

1. A flaky eval becomes a merge-blocker that the team learns to override. Starting advisory and tightening is the sustainable path.
2. The first N runs are where you calibrate the thresholds. A gate set before you know the baseline passes or fails for reasons you cannot defend.

The hard guards (`guard_must_not`, `guard_length`) **are** blocking from day one. Those are regressions, not thresholds.

### 2.5 Access, secrets, and data handling

- **Secrets.** API keys live in the secret manager (`GitHub Actions secrets`, or whatever the team uses). The evaluator reads them from env. A key in a committed file is a leak the audit will find.
- **Access.** The Braintrust project has two roles — writer (CI identity) and reader (the team). No human writes to the project from a shared account. A single admin account is a gap worth naming in the write-up.
- **Rows uploaded.** Only the **redacted** rows from exercise 01 are pushed to the vendor. The `redaction_policy.md` from exercise 01 is reproduced in `evals/README.md` so a reader can confirm what was and was not uploaded.
- **Logs retention.** The vendor's default retention is documented in `evals/README.md`. If the team has a stricter retention policy (e.g., 90 days), configure the vendor to match and note it.

### 2.6 Exit plan — leaving the vendor without losing the data

```bash
# evals/export.sh
#!/usr/bin/env bash
# One-command export of every run for this project.
# Rerun this script on any day; the output is self-contained.
set -euo pipefail

mkdir -p exports
# Braintrust SDK exposes list_experiments / get_experiment with a dataset filter;
# the reference `export.py` below pages through, pulls per-row results, and
# writes one JSONL per experiment plus a top-level index.
python evals/export.py --project "prompt-engineer-helpdesk" --out exports/
```

Validation of the exit plan: delete every `eval_evidence/<run-id>/` from the repo, run `export.sh`, and confirm the exported artefacts can be diffed against the Braintrust dashboard. If the exported artefacts are missing a field the dashboard shows, the exit plan is incomplete.

### 2.7 Delivered artefacts

- `evals/evaluator.py` — the reference implementation.
- `evals/judge_prompt.md` — the exercise 02 judge prompt, mirrored into `evals/` so the eval package is self-contained.
- `evals/export.py` and `evals/export.sh` — the exit plan.
- `evals/comment_pr.py` — the CI-to-PR commenter that posts the Braintrust compare-URL.
- `evals/README.md` — vendor setup, secret posture, redaction policy, exit plan.
- `.github/workflows/eval.yml` — the CI gate.
- `eval_evidence/<run-id>/` — the in-repo mirror for each run.

## 3. Validation steps

A reviewer runs this seven-point check in under 45 minutes.

1. **Repo is the source of truth.** Delete the Braintrust project entirely; the repo still has the prompts, rows, judge, and the last run's evidence under `eval_evidence/`. If anything is lost by deleting the project, the write-up fails the first design-choice defence.
2. **Cross-family judge.** `JUDGE_MODEL_ID` is a model from a different provider family than `CANDIDATE_MODEL_ID`. A same-family pairing is a blocker.
3. **Hard guards fire independently.** Add a row that violates a `must_not` and confirm `guard_must_not` returns 0.0 regardless of the judge's verdict. The hard guards are not opinions.
4. **CI picks up a prompt-only change.** Edit `prompts/helpdesk.draft-reply.en/versions/1.1.0-rc.1/prompt.md` in a scratch PR; confirm the eval workflow runs and posts a compare-URL comment.
5. **Secrets posture.** Grep the repo for the four key names (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `BRAINTRUST_API_KEY`, and any vendor equivalent). Hits should appear **only** in `evaluator.py` as `os.environ[...]` lookups and in the workflow as `${{ secrets.* }}`.
6. **Exit plan runs.** Execute `evals/export.sh` and confirm the exported JSONL contains per-run manifests + per-row scorer outputs for at least the last three runs.
7. **Manifest digests.** Inspect `eval_evidence/<run-id>/manifest.yaml`. Both `candidate_prompt_digest` and `judge_prompt_digest` must be present and match `sha256(file)[:12]` for the file paths listed.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Design-choice defence | §2.1 table reproduced with a one-sentence rationale per row. | Blank rows; vendor choice justified by UI aesthetics. |
| Capability-model coverage | §2.2 capabilities 1–7 each mapped to a specific vendor feature. | Capabilities named but no mapping; capability 7 (export) missing. |
| Source of truth | Repo carries prompts, rows, judge, evidence. Vendor is the dashboard. | Prompts authored in the vendor UI; row set only exists in the vendor. |
| Cross-family judge | Judge SDK + model are from a different provider family than the candidate. | Same-family judge; or judge model unspecified. |
| Scorer ordering | Cheap guards run before the judge; hard-guard failures are blocking. | Judge-only scoring; or guards folded into the judge score. |
| Model pinning | Candidate and judge model ids resolved from env, pinned, not "latest". | Code constants like `"gpt-4o"`; or model ids hardcoded. |
| Secrets posture | Keys only in env, never in files. CI secrets wired. | Key in a committed config; or a `.env` committed to history. |
| Data handling | Only redacted rows are uploaded. Retention is documented. | Raw traces uploaded; or retention undefined. |
| CI wiring | PR opens → eval runs → compare-URL on the PR comment. Hard guards are blocking. | Manual-only runs; no PR surface; hard guards collapsed with threshold gates. |
| Exit plan | One-command export runs; exported artefacts match the dashboard. | "We can always leave" with no runnable export. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Letting the vendor become the source of truth.** Prompts authored in the vendor UI, rows uploaded once and edited only in-dashboard, judges configured through a wizard. The day you re-negotiate the contract — or the day the vendor is down — every one of those authoring surfaces is gone.
- **Same-family judge by default.** Every hosted harness happily defaults to a sensible-looking same-family judge. Self-preference bias (see exercise 02) is the reason that default is wrong, and the default is specifically wrong *more* in a hosted harness because the default looks so endorsed.
- **"Latest" model id.** `claude-latest` or `gpt-latest` is a silent upgrade. The registry pins a specific id; the harness must honour the pin.
- **Pushing raw traces.** The vendor's compliance posture is not your compliance posture. Push the redacted rows from exercise 01; keep the raw-trace storage inside your boundary.
- **Secrets in config files.** The single most common harness leak. The SDK's "quick start" example often shows `api_key="sk-..."` inline; the quick-start is not the production shape.
- **Collapsing hard guards into the judge score.** A `must_not` violation is not "0.3 below threshold"; it is a regression. Keeping the two scoring lanes separate is what lets the gate reject the right things.
- **Gating merges with a flaky eval from day one.** The team learns to override, and the override becomes muscle memory. Advisory first, hard-guard blocking, gated later — the order matters.
- **No in-repo mirror.** The vendor's retention is not your retention. `eval_evidence/<run-id>/manifest.yaml` is what the registry's `metadata.yaml` points at (mod-105 exercise 01); losing the mirror breaks the chain.
- **No exit plan.** "We'll figure it out if we leave" is how vendor migrations become six-month projects. A one-command export that is actually run once a quarter keeps the dependency legible.
- **Admin-shared account.** One `team@` account that everyone uses means the audit trail is useless. Writer identity must be the CI principal; reader identity must be per-user.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. *Govern 1.5* (roles and access), *Govern 4.1* (documentation and traceability), *Manage 2.1* (ongoing monitoring and change tracking), and *Manage 3.1* (third-party AI resources and supplier risk) back the secret posture, the in-repo mirror, the CI wiring, and the exit plan.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. ML10 (supply-chain) applies to the vendor dependency; ML05 (output-integrity) is the reason the harness preserves judge verdicts rather than compressing to a single score.
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS tactics around model and data supply chain motivate the "repo is the source of truth" and "exit plan is runnable" rules.
- Braintrust. *Project documentation.* <https://www.braintrust.dev/docs>. Cited as the practitioner example used in the reference implementation; the capability model is vendor-neutral.
- LangSmith (LangChain). *Evaluation documentation.* <https://docs.smith.langchain.com/evaluation>. Alternative vendor example; the same capability model maps cleanly.
- Humanloop. *Evaluation documentation.* <https://humanloop.com/docs/>. Alternative vendor example with a slightly heavier authoring surface; note capability-1 coverage carefully.
