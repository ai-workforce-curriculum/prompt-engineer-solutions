# Exercise 01 — Instrument One App With OTel GenAI Conventions

## 1. Solution overview

Goal: take one running LLM call — the `helpdesk.draft-reply.en` v3.0.0 drafting feature carried from mod-110 — and wire it up so **one real call emits a single OTel span that satisfies the chapter-04 reproducer checklist end-to-end**, and so a peer opening the trace in Langfuse can read every chapter-02 pin by eye without asking the author a question.

The deliverable is not "we have tracing." Every project has tracing. The deliverable is **a trace that passes the reproducer test** — the five pins from chapter 04 (prompt revision, provider/model/decoding, rendered input, full output, correlation IDs) present, labelled with the OTel GenAI attribute names, and visible in the vendor UI. A trace with 80% of the pins is operationally broken: it is exactly the trace that stalls a retro four weeks later on "we don't know what was in there."

This solution delivers:

- a **worked instrumentation** — ~60 lines of Python that set up a tracer provider, wrap the Anthropic `messages.create` call in a `gen_ai.chat` span, and emit the full attribute and event set per chapter 02;
- a **work/exercise-01/README.md sketch** naming Langfuse as the chosen platform, `claude-opus-4-7` as the pinned model, and the attribute-mapping notes that let a peer reproduce the setup;
- a **pin-to-UI landing table** showing where each chapter-02 pin surfaces in Langfuse, with the Phoenix and LangSmith equivalents annotated so the choice is portable;
- a **seven-point smoke test** the prompt engineer runs in the UI before signing off;
- a **grading rubric** reviewers apply at the integration review;
- a **common-mistakes** section covering the gaps that show up in practice (pre-render vs. post-render, "latest" model aliases, redacted content, missing correlation IDs).

Scope boundary. This exercise is the *emission* side — one app, one call, every pin landed. Trace-shape policy at the fleet level (sampling, retention, flagged-call capture) is exercise 02. The diff workflow against a known-good run is exercise 03. The retro that cites the trace is exercise 04. The tabletop on a public incident is exercise 05. Each downstream exercise assumes this one passes.

Carried feature. The running example is `helpdesk.draft-reply.en` v3.0.0 — the Tier-1 helpdesk drafting assistant from mod-110 ex-01. It has a signed design doc, a frozen registry entry, a mod-106 golden set, and a mod-107 injection corpus. That means every `app.prompt.*` pin resolves to a real artefact, which is the point: the trace is *useless* if the registry URL 404s.

## 2. Worked answer or implementation

### 2.1 Platform choice and version pins

Chosen platform: **Langfuse** (self-hosted, Docker Compose). OTLP-first, framework-agnostic, open-source, and the lowest-friction fit when the app is not LangChain-native. Mentioned alternatives:

- **Arize Phoenix** — the right pick if the team practises trace-driven eval or wants a local-first developer experience. Phoenix speaks OpenInference natively and renders OTel GenAI attributes through the compatibility layer.
- **LangSmith** — the right pick if the feature is built on LangChain / LangGraph and the team already uses LangSmith for the mod-106 eval harness.

Version pins (record these in the app's `pyproject.toml` and in `work/exercise-01/README.md` — spec version drift is a migration):

- OTel GenAI semantic conventions: **v1.37.0 experimental** (the GenAI section is marked experimental; pin the version your attribute keys target so an SDK upgrade does not silently rename them).
- `opentelemetry-sdk`, `opentelemetry-exporter-otlp-proto-http`: pinned to the latest minor compatible with the above.
- `anthropic` Python SDK: pinned to a recent minor.
- Model: `claude-opus-4-7` (pinned per mod-104 ex-03's cross-provider wrapper; the alias `claude-opus-4` is deliberately *not* used — provider aliases silently rotate and break the chapter-04 Pin 2).

Spec status note: the GenAI section moved out of `open-telemetry/semantic-conventions` in v1.42.0 (2026-06-12) into the dedicated `open-telemetry/semantic-conventions-genai` repo; the first standalone release `v0.1.0` (2026-11-21) carries breaking changes and every `gen_ai.*` attribute is still marked **Development** (experimental). Re-pin and treat spec bumps as migrations before shipping. See <https://github.com/open-telemetry/semantic-conventions-genai/releases/tag/v0.1.0>.

### 2.2 The instrumented app (`work/exercise-01/app.py`)

A single file that reads one golden-set input, issues one real call, and emits one span. Content capture is `full` because the input is a synthetic fixture (mod-106 ex-01); production would consult the chapter-04 envelope table.

```python
"""helpdesk.draft-reply.en v3.0.0 — instrumented one-call demo.

Emits a single OTel span `gen_ai.chat` carrying every chapter-02 pin
plus the app.prompt.* extensions required for the chapter-04 reproducer
test. Exports to Langfuse over OTLP/HTTP.

OTel GenAI semantic-conv version targeted: v1.37.0 (experimental).
Treat upgrades to this spec as a migration (mod-105 discipline).
"""
from __future__ import annotations

import base64
import hashlib
import json
import os
from pathlib import Path

import anthropic
from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import (
    OTLPSpanExporter,
)
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# ---------- 1. Tracer provider --------------------------------------------

LANGFUSE_HOST = os.environ["LANGFUSE_HOST"]  # e.g. http://localhost:3000
LANGFUSE_PUBLIC = os.environ["LANGFUSE_PUBLIC_KEY"]
LANGFUSE_SECRET = os.environ["LANGFUSE_SECRET_KEY"]
_auth = base64.b64encode(f"{LANGFUSE_PUBLIC}:{LANGFUSE_SECRET}".encode()).decode()

resource = Resource.create(
    {
        "service.name": "helpdesk-draft-reply",
        "service.version": "3.0.0",
        "deployment.environment": "exercise-01",
    }
)
provider = TracerProvider(resource=resource)
provider.add_span_processor(
    BatchSpanProcessor(
        OTLPSpanExporter(
            endpoint=f"{LANGFUSE_HOST}/api/public/otel/v1/traces",
            headers={"Authorization": f"Basic {_auth}"},
        )
    )
)
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("helpdesk.draft-reply.en", "3.0.0")

# ---------- 2. Load the pinned revision from the mod-105 registry ---------

REGISTRY_ROOT = "https://prompts.corp/helpdesk.draft-reply.en"
PROMPT = {
    "module_id": "helpdesk.draft-reply.en",
    "revision": "v3.0.0",
    "registry_url": f"{REGISTRY_ROOT}/v3.0.0",
    "design_doc_url": "https://docs.corp/pdd/helpdesk.draft-reply.en/v3.0.0",
    "eval_run_id": "pf_2026_11_14_helpdesk_v3_0_0",
    "fragment_revisions": {
        "system/base": "v2.0.0",
        "feature/helpdesk-draft": "v3.0.0",
        "persona/acme-support": "v1.3.0",
    },
}
system_prompt = Path("prompts/helpdesk.draft-reply.en/v3.0.0/system.md").read_text()
user_msg = Path("fixtures/golden/happy-path/001-order-status.txt").read_text()

# ---------- 3. One call under one span ------------------------------------

client = anthropic.Anthropic()

REQUEST_MODEL = "claude-opus-4-7"  # pinned; see mod-104 ex-03
DECODING = {"temperature": 0.2, "max_tokens": 512, "top_p": 1.0}

with tracer.start_as_current_span("gen_ai.chat") as span:
    span.set_attribute("gen_ai.system", "anthropic")
    span.set_attribute("gen_ai.operation.name", "chat")
    span.set_attribute("gen_ai.request.model", REQUEST_MODEL)
    span.set_attribute("gen_ai.request.temperature", DECODING["temperature"])
    span.set_attribute("gen_ai.request.max_tokens", DECODING["max_tokens"])
    span.set_attribute("gen_ai.request.top_p", DECODING["top_p"])

    # app.prompt.* extensions — chapter-04 Pin 1 + Pin 5
    span.set_attribute("app.prompt.module_id", PROMPT["module_id"])
    span.set_attribute("app.prompt.revision", PROMPT["revision"])
    span.set_attribute("app.prompt.registry_url", PROMPT["registry_url"])
    span.set_attribute("app.prompt.design_doc_url", PROMPT["design_doc_url"])
    span.set_attribute("app.prompt.eval_run_id", PROMPT["eval_run_id"])
    span.set_attribute(
        "app.prompt.fragment_revisions",
        json.dumps(PROMPT["fragment_revisions"]),
    )
    span.set_attribute("app.request.feature_id", "helpdesk.draft-reply")
    span.set_attribute("app.request.tenant_id",
                       hashlib.sha256(b"acme-tenant-42").hexdigest()[:16])

    # Pin 3 — the post-rendered input, as events
    span.add_event(
        "gen_ai.system.message",
        attributes={"content": system_prompt, "role": "system"},
    )
    span.add_event(
        "gen_ai.user.message",
        attributes={"content": user_msg, "role": "user"},
    )

    response = client.messages.create(
        model=REQUEST_MODEL,
        system=system_prompt,
        messages=[{"role": "user", "content": user_msg}],
        **DECODING,
    )

    # Pin 2 (response side) + Pin 4
    span.set_attribute("gen_ai.response.model", response.model)
    span.set_attribute("gen_ai.response.id", response.id)
    span.set_attribute(
        "gen_ai.response.finish_reasons",
        [response.stop_reason] if response.stop_reason else [],
    )
    span.set_attribute("gen_ai.usage.input_tokens", response.usage.input_tokens)
    span.set_attribute("gen_ai.usage.output_tokens", response.usage.output_tokens)

    choice_text = "".join(
        block.text for block in response.content if block.type == "text"
    )
    span.add_event(
        "gen_ai.choice",
        attributes={
            "content": choice_text,
            "finish_reason": response.stop_reason or "",
            "index": 0,
        },
    )

provider.force_flush()
print(f"ok: trace emitted for {PROMPT['module_id']}@{PROMPT['revision']}")
```

Notes a reviewer should catch at code review:

- `gen_ai.request.model` records what the request *asked for*; `gen_ai.response.model` records what the provider *served*. Keeping both is non-negotiable per chapter-04 Pin 2 — provider aliases silently rotate.
- The `system_prompt` and `user_msg` are attached **post-render**. If the template engine had un-substituted `{{variable}}` holes in it, the model never saw that — the trace has to carry the thing the model saw (chapter-04 Pin 3).
- `fragment_revisions` is serialised as JSON because OTel attribute types are flat (string/number/bool and homogeneous arrays). Any multi-level structure gets JSON-encoded before it rides as an attribute.
- `app.request.tenant_id` is hashed before emission. The raw tenant ID lives in the product telemetry; the trace carries a stable correlation value.
- `BatchSpanProcessor` plus an explicit `force_flush()` at exit — otherwise the one-call CLI exits before the exporter drains, and nothing lands in the UI.

### 2.3 `work/exercise-01/README.md` sketch

```markdown
# exercise-01 — instrumented one-call demo

**Feature:** helpdesk.draft-reply.en
**Revision:** v3.0.0 (mod-105 registry entry; signed PDD per mod-110)
**Model:** claude-opus-4-7 (pinned; Anthropic Messages API)
**Observability platform:** Langfuse 3.x (self-hosted via docker compose)
**OTel GenAI semantic-conv version:** v1.37.0 experimental
**Content-capture mode:** full (fixture inputs, no real PII)

## How to run

    docker compose -f ops/langfuse/docker-compose.yml up -d
    export LANGFUSE_HOST=http://localhost:3000
    export LANGFUSE_PUBLIC_KEY=pk-lf-...
    export LANGFUSE_SECRET_KEY=sk-lf-...
    export ANTHROPIC_API_KEY=sk-ant-...
    python app.py

Expected output: `ok: trace emitted for helpdesk.draft-reply.en@v3.0.0`
Then open Langfuse → project `helpdesk-draft-reply-ex01` → the most
recent trace.

## Attribute mapping — emitted key -> Langfuse UI label

| Emitted (OTel GenAI)                | Langfuse UI surface                                    |
|-------------------------------------|--------------------------------------------------------|
| gen_ai.system                       | Observation -> Provider                                |
| gen_ai.request.model                | Observation -> Model (input)                           |
| gen_ai.response.model               | Observation -> Model (output)                          |
| gen_ai.request.temperature          | Observation -> Model parameters                        |
| gen_ai.request.max_tokens           | Observation -> Model parameters                        |
| gen_ai.request.top_p                | Observation -> Model parameters                        |
| gen_ai.response.id                  | Observation -> Metadata -> gen_ai.response.id          |
| gen_ai.response.finish_reasons      | Observation -> Metadata -> gen_ai.response.finish_...  |
| gen_ai.usage.input_tokens           | Observation -> Usage -> Input tokens                   |
| gen_ai.usage.output_tokens          | Observation -> Usage -> Output tokens                  |
| gen_ai.system.message (event)       | Observation -> Input -> role=system                    |
| gen_ai.user.message (event)         | Observation -> Input -> role=user                      |
| gen_ai.choice (event)               | Observation -> Output                                  |
| app.prompt.module_id                | Observation -> Metadata                                |
| app.prompt.revision                 | Observation -> Metadata (also surfaced as a Tag)       |
| app.prompt.registry_url             | Observation -> Metadata (clickable URL)                |
| app.prompt.design_doc_url           | Observation -> Metadata (clickable URL)                |
| app.prompt.eval_run_id              | Observation -> Metadata                                |
| app.prompt.fragment_revisions       | Observation -> Metadata (JSON string)                  |
| app.request.feature_id              | Trace -> Tag                                           |
| app.request.tenant_id               | Trace -> Metadata (hashed)                             |

## Traces committed

- traces/2026-12-20-helpdesk-v3.0.0-happy-001.json

<!-- needs-research: confirm Langfuse's current rendering surface for
     app.prompt.fragment_revisions when the value is JSON-encoded —
     some versions parse JSON strings on the metadata panel. -->
```

### 2.4 Pin landing table — Langfuse / Phoenix / LangSmith

The chapter-02 pin list, with where each pin surfaces in each vendor's UI. Use this table during the one-call smoke test: walk it top-to-bottom, tick each row, and the trace is accepted. A row that does not resolve is a pin gap, not a UI complaint.

| Chapter-02 pin                              | Langfuse                          | Phoenix (OpenInference)            | LangSmith                               |
|---------------------------------------------|-----------------------------------|------------------------------------|-----------------------------------------|
| gen_ai.system                               | Provider field                    | `llm.provider`                     | Run metadata -> provider                |
| gen_ai.operation.name                       | Observation type (generation)     | `openinference.span.kind = LLM`    | Run type = llm                          |
| gen_ai.request.model                        | Model (input)                     | `llm.model_name`                   | Run metadata -> model                   |
| gen_ai.response.model                       | Model (output)                    | `llm.model_name` (on response)     | Run outputs -> model                    |
| gen_ai.request.temperature / top_p / max_tokens | Model parameters panel        | `llm.invocation_parameters`        | Run inputs -> params                    |
| gen_ai.response.id                          | Metadata                          | `llm.response.id`                  | Run metadata                            |
| gen_ai.response.finish_reasons              | Metadata                          | `llm.response.finish_reasons`      | Run outputs -> stop_reason              |
| gen_ai.usage.input_tokens                   | Usage panel                       | `llm.token_count.prompt`           | Run outputs -> token_usage              |
| gen_ai.usage.output_tokens                  | Usage panel                       | `llm.token_count.completion`       | Run outputs -> token_usage              |
| gen_ai.system.message (event)               | Input list, role=system           | `llm.input_messages.{i}.message.role` + content | Run inputs -> messages      |
| gen_ai.user.message (event)                 | Input list, role=user             | ditto                              | Run inputs -> messages                  |
| gen_ai.assistant.message (event, prior turn)| Input list, role=assistant        | ditto                              | Run inputs -> messages                  |
| gen_ai.tool.message (event)                 | Input list, role=tool             | ditto                              | Run inputs -> messages                  |
| gen_ai.choice (event)                       | Output                            | `llm.output_messages.{i}.*`        | Run outputs -> generations              |
| app.prompt.module_id                        | Metadata + optional Tag           | Metadata                           | Run metadata                            |
| app.prompt.revision                         | Metadata + Tag (recommended)      | Metadata                           | Prompt object (LangSmith prompts) or metadata |
| app.prompt.registry_url                     | Metadata (clickable)              | Metadata                           | Metadata                                |
| app.prompt.design_doc_url                   | Metadata (clickable)              | Metadata                           | Metadata                                |
| app.prompt.fragment_revisions               | Metadata (JSON string)            | Metadata                           | Metadata                                |
| app.prompt.eval_run_id                      | Metadata; link to eval dataset    | Metadata; link to `arize-phoenix-evals` | Metadata; link to Experiment       |
| OTel trace / span IDs                       | Trace ID (URL), span ID (panel)   | trace/span IDs on each node        | Run ID + trace ID                       |
| app.request.feature_id / tenant_id          | Tag + Metadata                    | Metadata                           | Tags / Metadata                         |

Vendor mapping drifts; re-verify each cell against the vendor's current docs before shipping. The surface is actively moving: Phoenix added automatic `gen_ai.*` → OpenInference conversion in v15.10.0 (May 2026); Langfuse ingests `gen_ai.input.messages` / `gen_ai.output.messages` from the v1.37+ events-based format but has had rendering gaps against the newer event shape; LangSmith accepts OTLP from any client at `${LANGSMITH_ENDPOINT}/otel` and maps `gen_ai.*` alongside OpenInference / Traceloop / Logfire attributes. Pin the mapping to the vendor version your trace actually lands against.

### 2.5 Delivered artefacts

- `work/exercise-01/app.py` — the §2.2 instrumented script.
- `work/exercise-01/README.md` — the §2.3 sketch; names platform, model, mapping.
- `work/exercise-01/traces/2026-12-20-helpdesk-v3.0.0-happy-001.json` — the exported trace (committed, PII-scrubbed per the fixture policy).
- `work/exercise-01/pin-landing-table.md` — the §2.4 table as a standalone reference.
- `work/exercise-01/smoke-test.md` — the §3 seven-point check as a printable checklist.

## 3. Validation steps

The one-call smoke test, run in the chosen UI before sign-off. A trace that does not pass is not shipped; a shipped feature with an unpassed trace *will* fail incident reproduction when it is needed, which is the expensive moment to find out.

1. **Pipeline identity resolves.** Open the trace in Langfuse. The Provider field reads `anthropic`; the observation type is `generation`. If either is blank, `gen_ai.system` or `gen_ai.operation.name` was not set.
2. **Both model pins present and compared.** The Model (input) field reads `claude-opus-4-7`; the Model (output) field reads a dated snapshot ID (e.g. `claude-opus-4-7-20261101`). If they are the same string, the provider either did not return a dated model ID or the SDK did not surface it — chapter-04 Pin 2 says record both.
3. **Full decoding config present.** Temperature 0.2, max_tokens 512, top_p 1.0, visible in the Model parameters panel. A missing parameter is a Pin 2 gap; the replay step in exercise 02 will fail without it.
4. **Usage counters present.** Input tokens and output tokens both have non-zero integers. If they are missing, the SDK was called but the usage branch of the response was not read.
5. **Rendered input events present with content.** The Input list shows exactly two messages, roles `system` and `user`, with the post-render content. The pre-render template (`{{customer_name}}`, etc.) must not appear — if it does, the SDK was given the wrong string and chapter-04 Pin 3 is broken.
6. **Choice event present with content.** The Output panel shows the draft reply text; the finish reason field reads `stop` (or `end_turn` for Anthropic; map through the OTel finish-reason vocabulary during emission).
7. **Every `app.prompt.*` URL resolves.** Click `registry_url`, click `design_doc_url`. Both should open their respective artefacts. If either 404s, the registry entry is not actually frozen (mod-105) or the design doc was moved after shipping (mod-110). Neither is a trace bug; both make the trace useless.

Export the trace from Langfuse (JSON) and commit it to `work/exercise-01/traces/`. The commit is what makes the exercise reviewable asynchronously.

## 4. Rubric or review checklist

| Dimension                       | Pass criterion                                                                                   | Fail signal                                                            |
|---------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| Tracer provider setup           | `service.name`, `service.version`, `deployment.environment` all set on the Resource.             | Default `unknown_service` resource; app anonymous in the UI.           |
| Span name                       | Span named per chapter 02 (e.g. `gen_ai.chat`).                                                  | Span named after a function (`_do_llm_call`); unqueryable at fleet scale. |
| Pipeline identity               | `gen_ai.system` and `gen_ai.operation.name` set.                                                 | One or both missing; UI shows "unknown provider."                      |
| Model pins (both)               | `gen_ai.request.model` **and** `gen_ai.response.model` set and comparable.                       | Only one recorded; silent provider-alias rotation becomes invisible.   |
| Decoding config completeness    | Every decoding parameter the SDK sent is on the span.                                            | Temperature set, max_tokens missing — replay will diverge.             |
| Response identifiers            | `gen_ai.response.id`, `gen_ai.response.finish_reasons` set.                                      | Missing; provider support can't be given a handle.                     |
| Usage counters                  | Both `input_tokens` and `output_tokens` set from the response usage branch.                      | Zeros or missing; FinOps dashboards can't roll up this feature.        |
| Message events with content     | One event per turn, each with `content` populated (or hash + length under policy, documented).   | Content blank with no documented hash-only policy.                     |
| Prompt pins                     | `app.prompt.module_id`, `revision`, `registry_url`, `design_doc_url` all set; URLs resolve.      | Any pin missing or 404; trace is unreproducible at retro time.         |
| Fragment composition pin        | `app.prompt.fragment_revisions` pinned if the prompt is composed (mod-105).                      | Prompt uses composition but pin omitted; shared-fragment rotation invisible. |
| Correlation IDs                 | OTel trace/span IDs present; `app.request.feature_id` and hashed `tenant_id` present.            | Traces exist but can't be grouped by feature or cohort.                |
| Content-capture policy declared | README names the capture mode (full / hash-only / none) and the fixture rationale.               | Content captured without a documented policy; privacy peer blocks.     |
| Spec version pinned             | README names the OTel GenAI semconv version the attribute keys target.                           | No pin; silent SDK upgrade renames keys and the pin table stops matching. |
| Export flushed                  | `force_flush()` or equivalent; trace visible in UI within 30s of run completion.                 | One-call script exits before exporter drains; trace never appears.     |
| UI mapping notes                | README table maps emitted key -> UI label for every pin that doesn't land as first-class.        | Peer reproducing the setup has to re-discover where each pin surfaces. |

Grading: twelve of fourteen pass = Approved. Ten to eleven = revise-and-resubmit. Nine or fewer = reject; the trace will not survive its first retro.

## 5. Common mistakes

- **Capturing the pre-rendered template instead of the post-rendered message.** The `{{customer_name}} wants a refund` string is a design artefact. The string the model saw is `Jane Lin wants a refund`. Chapter-04 Pin 3 requires the post-render; a reproducer that replays the template without substitutions hits a different behaviour and the retro stalls.
- **Recording `gen_ai.request.model` but not `gen_ai.response.model`.** Anthropic (and every other major provider) returns the specific dated snapshot that served the call on the response object. Alias routing is a *silent* behaviour change; if both pins aren't captured, the regression surfaces as "the prompt got worse" with no root cause.
- **Using `"latest"` or an un-dated alias as `gen_ai.request.model`.** Chapter-04 Pin 2 and mod-104's cross-provider wrapper both insist on a pinned model ID. "Latest Claude" today is not "latest Claude" tomorrow, and the trace that recorded `latest` is un-replayable the moment the alias rotates.
- **`BatchSpanProcessor` without `force_flush()` on a one-shot CLI.** The processor buffers; the process exits before the buffer drains; the UI sees nothing; the author concludes the instrumentation is broken when it is working perfectly. Either call `force_flush()` or use `SimpleSpanProcessor` for one-call demos.
- **Omitting `app.prompt.fragment_revisions` for composed prompts.** A pin on `revision = v3.0.0` without the fragment map says "this feature was v3.0.0" but says nothing about the shared system fragment it was composed with. When `system/base` rotates from v2.0.0 to v2.1.0, the behaviour changes and the trace is silent about why. Chapter-04 Pin 1 depends on the full composition.
- **Registry URL pinned to a mutable path.** `https://prompts.corp/helpdesk.draft-reply.en/latest` is as bad as `claude-latest`. Pin to the frozen path (`.../v3.0.0`). If the registry doesn't support frozen paths, that's a mod-105 bug, not an instrumentation decision.
- **Content capture on without a declared policy.** A trace with full user content is fine for a synthetic fixture and legally fraught for a real user. The `work/exercise-01/README.md` must name the capture mode and the data source. Silent full-capture in production is how privacy incidents happen.
- **Treating OTel attribute types like JSON.** Attributes are strings, numbers, booleans, or homogeneous arrays. A dict goes on the span as a JSON string, not as a nested structure; an array of dicts goes on as a JSON string. Phoenix and Langfuse pretty-print JSON-encoded strings on the metadata panel — attach the JSON and move on.
- **Losing finish reasons on streamed responses.** If the app streams the response, reconstitute the whole for the `gen_ai.choice` event and set `finish_reasons` from the final chunk. Streaming without a consolidated event is a chapter-04 Pin 4 gap; the trace shows input and tokens but not what the model said.
- **Not pinning the OTel GenAI spec version.** The GenAI section of OTel semconv is experimental. Keys have moved before and will move again. Pin the spec version in the README; treat a spec version bump the same way mod-105 treats a model-ID bump — as a bounded migration, not a background refactor.
- **Instrumenting a mock call to "test the wiring."** The acceptance criterion names *one real call* against the shipped model. A trace of a stub does not confirm that the response-side pins (model, finish reason, usage) flow correctly. Spend the dozen tokens on the real provider.
- **Signing off because the pins are *emitted* without confirming they are *rendered*.** Emission is half the integration. The Prompt Engineer's veto per chapter 03 is "I can read every pin in the UI." Walk the §3 seven-point test every time; the UI mapping is where the gap usually hides.

## 6. References

- OpenTelemetry. *Semantic Conventions for Generative AI.* <https://opentelemetry.io/docs/specs/semconv/gen-ai/>. The authoritative vocabulary for `gen_ai.*` attributes and events. Pin the spec version used by the implementation; the GenAI section is experimental and keys have shifted as the spec matured.
- OpenTelemetry. *Trace Semantic Conventions.* <https://opentelemetry.io/docs/specs/semconv/general/trace/>. Context for the span/attribute/event data model the GenAI spec extends.
- OpenTelemetry. *General Attributes.* <https://opentelemetry.io/docs/specs/semconv/general/attributes/>. Resource conventions (`service.name`, `service.version`, `deployment.environment`) used in §2.2.
- Langfuse. *Tracing* and *OpenTelemetry integration.* <https://langfuse.com/docs/tracing>, <https://langfuse.com/docs/opentelemetry/get-started>. The §2.4 mapping targets Langfuse's rendering of OTLP-ingested `gen_ai.*` spans.
- Arize. *Phoenix documentation* and *OpenInference spec.* <https://docs.arize.com/phoenix>, <https://github.com/Arize-ai/openinference>. OpenInference is the parallel convention Phoenix renders natively; the §2.4 table cites its equivalent keys.
- LangChain. *LangSmith Observability.* <https://docs.smith.langchain.com/observability>. The LangSmith column in §2.4 cites the run-shape surface this product exposes.
- OWASP. *ML Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Reinforces that content-capture policy decisions (§2.3 README) are privacy-sensitive and belong on the risk peer's review, not the author's.
- MITRE. *ATLAS — Adversarial Threat Landscape for AI Systems.* <https://atlas.mitre.org/>. Cited for the broader context that trace content can carry adversarial inputs (prompt injection corpus, exfiltration attempts) and must be handled per the content-capture envelope in chapter 04.
- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Measure* function in the RMF is what observability work directly supports; this exercise is the smallest *Measure*-aligned artefact.
- Internal: mod-101 (role ladder), mod-105 (registry / revisions / composition), mod-106 (golden-set fixtures and eval run IDs), mod-107 (adversarial corpus references), mod-108 (structured outputs — informs tool-call attribute capture), mod-109 (persona pins the prompt revision carries), mod-110 (signed design doc the `app.prompt.design_doc_url` resolves to). This exercise is the observability hub those modules spoke to.
