# exercise-04 — Cross-provider authoring toolchain bootstrap and smoke test — Reference Solution

## 1. Solution overview

This is an **implementation** exercise. The deliverable is a sandbox repo
(`prompt-engineering-sandbox/`) laid out exactly as chapter 06 specifies, with
four passing smoke tests: three managed providers, one open-weight runtime,
a Promptfoo cross-provider eval, and a round-trip against one prompt
registry.

This solution ships copy-pasteable, statically valid Python, YAML, and
`.gitignore` content for every artifact the exercise asks for, plus a
documentation template (`04-toolchain.md`) and a validation script the
learner (or a grader) can run to verify each step.

Model IDs in example SDK calls (`claude-sonnet-4-6`, `gpt-5`,
`gemini-2.5-pro`, `llama3.2:3b`) match the chapter 06 reference. These IDs
change over time; the acceptance criteria require the learner to *verify
current generally-available IDs in each provider's docs at run time* and
substitute if necessary. The code shape is portable; the model ID is not.

Registry choice is left to the learner. This solution shows the **Langfuse**
path because Langfuse is open-source, free-tier-sufficient for smoke tests,
and has a stable Python SDK (`langfuse`). The exercise accepts any of the
five listed registries; the shape of the round-trip is identical, only the
import and constructor differ.

## 2. Worked answer or implementation

### 2.1 Directory layout

```
prompt-engineering-sandbox/
├── .env                 # gitignored; never committed
├── .env.example         # committed; placeholder values only
├── .gitignore
├── pyproject.toml
├── justfile             # optional; stretch goal target
├── prompts/
├── evals/
│   └── smoke/
│       └── promptfooconfig.yaml
├── fixtures/
├── scripts/
│   ├── smoke_test_managed_providers.py
│   ├── smoke_test_open_weight.py
│   └── smoke_test_registry.py
└── notes/
    ├── 04-toolchain.md
    └── 04-promptfoo-smoke.md   # screenshot + one-paragraph note
```

### 2.2 `.gitignore`

Written **before anything else** per the exercise's "add `.env` to
`.gitignore` before anything else" instruction. This is the single most
common failure mode on this exercise — the learner commits an API key — and
`.gitignore` ordering is the defence.

```gitignore
# Secrets — never commit
.env
.env.*
!.env.example

# Python
__pycache__/
*.pyc
.venv/
.pytest_cache/
*.egg-info/

# Node (promptfoo)
node_modules/
.npm/

# Promptfoo state
.promptfoo/

# OS cruft
.DS_Store
Thumbs.db

# Editor cruft
.vscode/
.idea/
*.swp

# Open-weight model caches (large)
.ollama/
models/
```

### 2.3 `.env.example` — committed; placeholders only

```bash
# Anthropic — https://console.anthropic.com/account/keys
ANTHROPIC_API_KEY=sk-ant-REPLACE_ME

# OpenAI — https://platform.openai.com/api-keys
OPENAI_API_KEY=sk-REPLACE_ME

# Google Gemini — https://aistudio.google.com/app/apikey
GEMINI_API_KEY=REPLACE_ME

# Langfuse (replace with your chosen registry's credentials)
LANGFUSE_PUBLIC_KEY=pk-lf-REPLACE_ME
LANGFUSE_SECRET_KEY=sk-lf-REPLACE_ME
LANGFUSE_HOST=https://cloud.langfuse.com
```

### 2.4 `pyproject.toml`

Minimal, pinned to the PEP 621 standard. Pinning major versions only so the
exercise's examples continue to work when the SDKs patch.

```toml
[project]
name = "prompt-engineering-sandbox"
version = "0.1.0"
description = "mod-101 cross-provider authoring sandbox"
requires-python = ">=3.11"
dependencies = [
  "anthropic>=0.40,<1.0",
  "openai>=1.50,<2.0",
  "google-genai>=0.3,<1.0",
  "python-dotenv>=1.0,<2.0",
  "langfuse>=2.50,<3.0",       # swap for your chosen registry's SDK
]

[tool.ruff]
line-length = 100
```

### 2.5 `scripts/smoke_test_managed_providers.py`

```python
"""Cross-provider smoke test.

Runs the same 'ping -> ok' prompt against Anthropic, OpenAI, and Google Gemini
and prints the response from each. Any failure surfaces as a non-zero exit code
so the test is CI-friendly.
"""

from __future__ import annotations

import os
import sys

import anthropic
from dotenv import load_dotenv
from google import genai
from openai import OpenAI

load_dotenv()

PROMPT = (
    "You are a cross-provider smoke test. Reply with exactly the string "
    "'ok' and nothing else."
)
USER = "ping"

CLAUDE_MODEL = os.environ.get("CLAUDE_MODEL", "claude-sonnet-4-6")
OPENAI_MODEL = os.environ.get("OPENAI_MODEL", "gpt-5")
GEMINI_MODEL = os.environ.get("GEMINI_MODEL", "gemini-2.5-pro")


def run_claude() -> str:
    client = anthropic.Anthropic()
    resp = client.messages.create(
        model=CLAUDE_MODEL,
        max_tokens=16,
        system=PROMPT,
        messages=[{"role": "user", "content": USER}],
    )
    return resp.content[0].text.strip()


def run_openai() -> str:
    client = OpenAI()
    resp = client.chat.completions.create(
        model=OPENAI_MODEL,
        messages=[
            {"role": "developer", "content": PROMPT},
            {"role": "user", "content": USER},
        ],
    )
    return (resp.choices[0].message.content or "").strip()


def run_gemini() -> str:
    client = genai.Client()
    resp = client.models.generate_content(
        model=GEMINI_MODEL,
        config={"system_instruction": PROMPT},
        contents=USER,
    )
    return (resp.text or "").strip()


def main() -> int:
    providers = [
        ("claude", run_claude),
        ("openai", run_openai),
        ("gemini", run_gemini),
    ]
    failures: list[str] = []
    for name, fn in providers:
        try:
            out = fn()
        except Exception as exc:
            print(f"{name}: ERROR {type(exc).__name__}: {exc}")
            failures.append(name)
            continue
        print(f"{name}: {out!r}")
        if out.lower() != "ok":
            failures.append(name)
    if failures:
        print(f"FAIL — providers off-spec: {failures}", file=sys.stderr)
        return 1
    print("OK — all three providers returned 'ok'.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.6 `scripts/smoke_test_open_weight.py`

Targets Ollama via its OpenAI-compatible HTTP API (per chapter 06). The
exact runtime is the learner's choice; the test shape is identical on any
runtime that exposes a chat-completions-compatible endpoint.

```python
"""Open-weight smoke test against a locally-running Ollama instance.

Prereqs:
  $ ollama pull llama3.2:3b
  $ ollama serve   # usually already running after install

The test issues the same ping -> ok prompt against the local model via
Ollama's OpenAI-compatible HTTP API.
"""

from __future__ import annotations

import os
import sys

from openai import OpenAI

LOCAL_BASE_URL = os.environ.get("OLLAMA_BASE_URL", "http://localhost:11434/v1")
LOCAL_MODEL = os.environ.get("OLLAMA_MODEL", "llama3.2:3b")

PROMPT = "You are a smoke test. Reply with exactly the string 'ok' and nothing else."
USER = "ping"


def main() -> int:
    client = OpenAI(base_url=LOCAL_BASE_URL, api_key="ollama")
    try:
        resp = client.chat.completions.create(
            model=LOCAL_MODEL,
            messages=[
                {"role": "system", "content": PROMPT},
                {"role": "user", "content": USER},
            ],
        )
    except Exception as exc:
        print(f"ollama: ERROR {type(exc).__name__}: {exc}", file=sys.stderr)
        print(
            "Hint: is `ollama serve` running? Did you `ollama pull "
            f"{LOCAL_MODEL}`?",
            file=sys.stderr,
        )
        return 1

    out = (resp.choices[0].message.content or "").strip()
    print(f"ollama ({LOCAL_MODEL}): {out!r}")

    # Small local models sometimes decorate the answer ("ok.", "'ok'").
    # Normalise before the pass/fail check.
    normalised = out.strip(" .'\"").lower()
    if normalised != "ok":
        print(f"FAIL — expected 'ok', got {out!r}", file=sys.stderr)
        return 1
    print("OK — open-weight runtime returned 'ok'.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.7 `evals/smoke/promptfooconfig.yaml`

Per the exercise: three managed providers, `ping -> ok`, one `contains: ok`
assertion. The `description` and `tests[*].description` fields make the
Promptfoo UI self-documenting.

```yaml
description: "mod-101 exercise-04 — cross-provider ping -> ok smoke test"

providers:
  - id: anthropic:messages:claude-sonnet-4-6
    label: claude
  - id: openai:chat:gpt-5
    label: openai
  - id: google:gemini-2.5-pro
    label: gemini

prompts:
  - |
    You are a cross-provider smoke test. Reply with exactly the string
    'ok' and nothing else.
    {{user}}

tests:
  - description: "ping returns ok"
    vars:
      user: "ping"
    assert:
      - type: contains
        value: "ok"

  - description: "ping is case-insensitive"
    vars:
      user: "PING"
    assert:
      - type: icontains
        value: "ok"
```

Run and view:

```bash
cd evals/smoke
npx promptfoo@latest eval
npx promptfoo@latest view
# screenshot the results UI into ../../notes/04-promptfoo-smoke.md
```

### 2.8 `scripts/smoke_test_registry.py` — Langfuse flavour

Reference implementation targeting Langfuse. For PromptLayer / Humanloop /
Latitude / LangSmith, see §2.9 below for the one-line import swap; the
remainder of the script is identical in shape.

```python
"""Prompt-registry round-trip smoke test (Langfuse flavour).

Prereqs:
  1. Create a free account at https://cloud.langfuse.com.
  2. Create a project; copy LANGFUSE_PUBLIC_KEY and LANGFUSE_SECRET_KEY
     into your .env.
  3. In the Langfuse UI, create a prompt named 'mod-101-smoke' with content
     "Reply with exactly 'ok' and nothing else." and tag it 'v1.0.0'.
     (Alternatively, run this script once with CREATE_IF_MISSING=1 and it
     will create the prompt for you.)

The script then:
  - fetches the prompt by name + version from Langfuse,
  - sends it to one of the managed providers,
  - prints the result.
"""

from __future__ import annotations

import os
import sys

from dotenv import load_dotenv
from langfuse import Langfuse
from openai import OpenAI

load_dotenv()

PROMPT_NAME = "mod-101-smoke"
PROMPT_VERSION = "v1.0.0"
DEFAULT_PROMPT_TEXT = "Reply with exactly 'ok' and nothing else."

CREATE_IF_MISSING = os.environ.get("CREATE_IF_MISSING", "0") == "1"
OPENAI_MODEL = os.environ.get("OPENAI_MODEL", "gpt-5")


def ensure_prompt(client: Langfuse) -> str:
    """Return the prompt text for mod-101-smoke@v1.0.0, creating it if missing."""
    try:
        prompt = client.get_prompt(PROMPT_NAME, label=PROMPT_VERSION)
        return prompt.prompt
    except Exception as exc:
        if not CREATE_IF_MISSING:
            raise
        print(
            f"Prompt not found ({type(exc).__name__}); "
            "CREATE_IF_MISSING=1 → creating it."
        )
        client.create_prompt(
            name=PROMPT_NAME,
            prompt=DEFAULT_PROMPT_TEXT,
            labels=[PROMPT_VERSION, "production"],
        )
        return DEFAULT_PROMPT_TEXT


def main() -> int:
    try:
        registry = Langfuse()
    except Exception as exc:
        print(f"registry init: ERROR {type(exc).__name__}: {exc}", file=sys.stderr)
        return 1

    prompt_text = ensure_prompt(registry)
    print(f"fetched: {PROMPT_NAME}@{PROMPT_VERSION} → {prompt_text!r}")

    openai_client = OpenAI()
    resp = openai_client.chat.completions.create(
        model=OPENAI_MODEL,
        messages=[
            {"role": "developer", "content": prompt_text},
            {"role": "user", "content": "ping"},
        ],
    )
    out = (resp.choices[0].message.content or "").strip()
    print(f"roundtrip ({OPENAI_MODEL}): {out!r}")
    if out.lower() != "ok":
        print(f"FAIL — expected 'ok', got {out!r}", file=sys.stderr)
        return 1
    print("OK — registry roundtrip returned 'ok'.")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 2.9 Registry swap-outs — one-line changes for each supported platform

If the learner picked a different registry, the script shape above remains
identical. Only the import and the `get_prompt(...)` call change. All five
platforms expose a *fetch-prompt-by-name-and-version* primitive; pattern it
the same way every time.

| Platform | Import | Fetch call |
|---|---|---|
| [PromptLayer](https://docs.promptlayer.com/) | `from promptlayer import PromptLayer; pl = PromptLayer()` | `pl.templates.get("mod-101-smoke", version=1)["prompt_template"]` |
| [Humanloop](https://humanloop.com/docs) | `from humanloop import Humanloop; hl = Humanloop()` | `hl.prompts.get(path="mod-101-smoke", version_id="v1.0.0")` |
| [Latitude](https://docs.latitude.so/) | `from latitude_sdk import Latitude; lat = Latitude(...)` | `await lat.prompts.get("mod-101-smoke", version="v1.0.0")` |
| [Langfuse](https://langfuse.com/docs/prompts/get-started) | `from langfuse import Langfuse; lf = Langfuse()` | `lf.get_prompt("mod-101-smoke", label="v1.0.0")` |
| [LangSmith](https://docs.smith.langchain.com/) | `from langsmith import Client; ls = Client()` | `ls.pull_prompt("mod-101-smoke:v1.0.0")` |

Verify the exact call against the chosen registry's current SDK docs; these
one-liners are the shape, not a drop-in guarantee. Confirm each SDK call
against the chosen registry's current docs at install time.

### 2.10 `notes/04-toolchain.md` — template

```markdown
# mod-101 exercise-04 — Toolchain record

## SDKs and runtimes installed

| Component | Version |
|---|---|
| Python | (fill in from `python --version`) |
| Node.js | (fill in from `node --version`) |
| `anthropic` (pip) | (fill in from `pip show anthropic \| grep Version`) |
| `openai` (pip) | ... |
| `google-genai` (pip) | ... |
| `python-dotenv` (pip) | ... |
| `langfuse` (pip) | ... |
| `promptfoo` (npm, global or npx) | (fill in from `npx promptfoo@latest --version`) |
| Open-weight runtime | Ollama / llama.cpp / vLLM (one of) |
| Runtime version | (fill in from `ollama --version` / equivalent) |
| Open-weight model | `llama3.2:3b` (or chosen) |

(Append the raw output of `pip freeze` and `npm list -g --depth=0` below as
appendices.)

## Picks and rationale

- **Open-weight runtime:** Ollama — single-binary install, OpenAI-compatible
  HTTP API, small-model friendly.
- **Prompt registry:** Langfuse — open-source, free-tier-sufficient for
  smoke tests, SDK matches the chapter 06 template.

## Installation gotchas (log as hit)

- (empty — fill in as encountered; e.g. "on macOS Sonoma `google-genai`
  requires xcode-select to be installed before `pip install`").
```

### 2.11 `notes/04-promptfoo-smoke.md` — template

```markdown
# Promptfoo smoke-test results

![promptfoo results UI showing three providers passing contains:ok](./04-promptfoo-smoke.png)

Date: `<YYYY-MM-DD>`
Config: `evals/smoke/promptfooconfig.yaml`

All three providers (claude / openai / gemini) pass the `contains: ok` and
`icontains: ok` assertions. No skipped rows.
```

### 2.12 Optional `justfile` — stretch goal

```justfile
# just <target>

default:
    @just --list

smoke-managed:
    python scripts/smoke_test_managed_providers.py

smoke-open-weight:
    python scripts/smoke_test_open_weight.py

smoke-promptfoo:
    cd evals/smoke && npx promptfoo@latest eval

smoke-registry:
    python scripts/smoke_test_registry.py

smoke-all: smoke-managed smoke-open-weight smoke-promptfoo smoke-registry
    @echo "All smoke tests passed."
```

## 3. Validation steps

A grader can run this end-to-end checklist from a clean clone:

```bash
# 1. Repo cleanliness — API keys are NOT in git history
git clone <sandbox-url> /tmp/pe-sandbox && cd /tmp/pe-sandbox
grep -r "sk-ant-\|sk-\|AIza" .git/ --include="*.pack" || echo "no keys in git"
test -f .env && echo "FAIL: .env tracked" || echo "OK: .env not tracked"
grep -q "^\.env$" .gitignore && echo "OK: .env gitignored"

# 2. Toolchain installable
python -m venv .venv && source .venv/bin/activate
pip install -e .

# 3. Managed-provider smoke test
cp .env.example .env    # then fill in real keys locally
python scripts/smoke_test_managed_providers.py   # expect: 3 lines, exit 0

# 4. Open-weight smoke test (requires `ollama serve` + pulled model)
ollama pull llama3.2:3b
python scripts/smoke_test_open_weight.py   # expect: 1 line, exit 0

# 5. Promptfoo cross-provider eval
cd evals/smoke && npx promptfoo@latest eval
# expect all three rows pass; take screenshot for notes/04-promptfoo-smoke.md

# 6. Registry roundtrip
cd /tmp/pe-sandbox
CREATE_IF_MISSING=1 python scripts/smoke_test_registry.py   # first run
python scripts/smoke_test_registry.py                        # idempotent

# 7. Notes present
test -f notes/04-toolchain.md && test -f notes/04-promptfoo-smoke.md && echo "OK"
```

### Verifying no secrets leaked into git

The single non-recoverable failure on this exercise is a committed API key.
Run both of these before accepting a submission:

```bash
# Current working tree
git grep -E "sk-ant-[A-Za-z0-9_-]+|sk-[A-Za-z0-9]{30,}|AIza[0-9A-Za-z_-]{30,}" || echo "no keys in tree"

# Entire git history
git log -p -- .env .env.* 2>/dev/null | grep -iE "key|secret" && echo "FAIL: keys in history" || echo "OK: no keys in history"
```

## 4. Rubric or review checklist

| Dimension | Weight | Pass | Fail |
|---|---|---|---|
| **No secrets in git** (tree or history) | 20% (automatic-fail if violated) | Clean | Any leak |
| `.gitignore` written and includes `.env`, `__pycache__/`, `.venv/`, `node_modules/` | 5% | Yes | Any missing |
| Three managed-provider smoke test runs end-to-end with three `ok` lines | 15% | Yes | Any provider fails |
| Open-weight smoke test runs locally, returns `ok` | 15% | Yes | Not runnable or wrong answer |
| `promptfoo eval` on `evals/smoke/promptfooconfig.yaml` passes on all three providers | 15% | Yes + screenshot | Fails any provider or no screenshot |
| Registry round-trip script fetches `mod-101-smoke@v1.0.0` and returns `ok` | 15% | Yes | Not runnable or wrong answer |
| `notes/04-toolchain.md` records exact versions + picks + gotchas | 10% | Yes | Missing versions / missing rationale |
| Directory layout matches chapter 06 (`prompts/`, `evals/`, `fixtures/`, `scripts/`, `notes/`) | 5% | Yes | Deviates materially |

Pass ≥ 70% **and** no secrets leak. A secret leak is an automatic fail
regardless of other dimensions.

## 5. Common mistakes

- **Committing `.env`.** The single highest-cost mistake. Mitigation: write
  `.gitignore` before any other file, and keep `.env.example` as the
  committed template.
- **Hard-coding an API key in a smoke-test script "for debugging".** Keys
  live in environment variables, loaded via `python-dotenv`. If a key
  appears in a Python file, fail.
- **Using an old model ID that the provider has deprecated.** The chapter 06
  examples name specific model IDs; providers retire old IDs. If a smoke
  test fails with a `model_not_found` error, update the ID and record the
  substitution in `notes/04-toolchain.md`.
- **Passing a prompt into `anthropic.messages.create(...)` via `messages[0]`
  with `role=system`.** Anthropic's SDK takes `system=` as a top-level
  parameter, separate from `messages`. The `system` key inside `messages`
  is not honoured.
- **Running `promptfoo` from the repo root with no config.** Promptfoo
  resolves `promptfooconfig.yaml` from the working directory; `cd` into
  `evals/smoke/` first (or pass `-c evals/smoke/promptfooconfig.yaml`).
- **Skipping the open-weight step because "I have managed-provider
  access."** The open-weight runtime is the mod-107 red-team sandbox and
  the mod-104 dialect-breadth target. Not optional for the track.
- **Creating the prompt in the registry UI but never fetching it via
  SDK.** The point is the *round-trip*; a UI-only creation does not satisfy
  the acceptance criteria. Run the script.
- **Picking two registries "to compare."** Pick one. Comparing is a
  mod-105 exercise; this bootstrap wants one working path.
- **Treating "`ok`" strictly equal when the local model emits `ok.` or
  `'ok'`.** Small open-weight models decorate answers. The open-weight
  smoke test should normalise before pass/fail (see §2.6).
- **Skipping `notes/04-toolchain.md` because "the code is the
  documentation."** Future-you grading a six-month-old sandbox will not
  remember which `llama3.2` tag was pulled. Record it.

## 6. References

Official provider SDK documentation:

- [Anthropic Python SDK](https://github.com/anthropics/anthropic-sdk-python)
- [Anthropic — Models overview](https://docs.anthropic.com/en/docs/about-claude/models)
- [OpenAI Python SDK](https://github.com/openai/openai-python)
- [OpenAI — Models](https://platform.openai.com/docs/models)
- [Google — Gen AI SDK (`google-genai`)](https://ai.google.dev/gemini-api/docs/quickstart)
- [Google — Gemini models](https://ai.google.dev/gemini-api/docs/models/gemini)

Open-weight runtimes (pick one; Ollama used in this solution):

- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggerganov/llama.cpp)
- [vLLM](https://docs.vllm.ai/)

Eval runner:

- [Promptfoo — getting started](https://www.promptfoo.dev/docs/intro/)
- [Promptfoo — providers](https://www.promptfoo.dev/docs/providers)
- [Promptfoo — custom / HTTP providers](https://www.promptfoo.dev/docs/providers/http) (used by the stretch-goal fourth-column open-weight line)

Registries (pick one):

- [PromptLayer](https://docs.promptlayer.com/)
- [Humanloop](https://humanloop.com/docs)
- [Latitude](https://docs.latitude.so/)
- [Langfuse — prompt management](https://langfuse.com/docs/prompts/get-started) *(used in this solution)*
- [LangSmith](https://docs.smith.langchain.com/)

Local lesson context:

- `lessons/mod-101-role-ladder-and-scope-boundary/06-cross-provider-authoring-toolchain.md`
  — the chapter the sandbox layout and smoke tests follow.
