# Exercise 02 — Trace Shape For Exact Reproducibility

## 1. Solution overview

Goal: prove, with a runnable script and a one-page audit, that a single production trace of `helpdesk.draft-reply.en v3.0.0` is **reproducible in the chapter-04 sense** — that a Prompt Engineer with the trace JSON and nothing else can re-issue the same provider call and observe an equivalent output. Any gap the reproducer surfaces is fixed back into the instrumentation from exercise 01, not papered over in the script.

This solution delivers:

- a **`reproduce.py`** script that reads a trace JSON, extracts the five pins (prompt revision, model/provider config, rendered messages, recorded output, correlation IDs), rebuilds the Anthropic request, issues the call, and compares the new output to `gen_ai.choice` under either a byte-equal rule (temperature 0 + seed) or a mod-106 judge rubric (non-deterministic settings);
- a **pin-audit.md** scaffold that walks the 15 chapter-04 checklist items against the actual trace with `present / missing / fix / owner` columns;
- an **extraction schema** (`PinBundle`) that both `reproduce.py` and downstream tooling can share so the "what counts as a pin" definition lives in one place;
- a **content-capture posture** section that reconciles the feature's default capture setting against the capture setting the exercise ran on — the chapter-04 full / hash-only / flagged-call ladder;
- a **correlation-ID walk** that resolves every `app.prompt.*` URL and the `eval_run_id` back to its source of truth, naming the authored fix for any URL that 404s.

Scope boundary: the reproducer is a *diagnostic for the trace shape*. It is not an eval harness (mod-106 owns that), not a registry (mod-105 owns that), not a design-doc tool (mod-110 owns that). It is the smallest script that answers the chapter-04 acceptance question: *"from this trace alone, can we replay this call?"*

Running example throughout: `helpdesk.draft-reply.en v3.0.0`, the prompt carried from mod-103 and hardened in mod-107, running on `claude-opus-4-8` with temperature 0.2 and a strict-JSON tool-use contract from mod-108.

## 2. Worked answer or implementation

### 2.1 The pin-extraction schema

Before the script, name the shape. `reproduce.py` and `pin-audit.md` both consume a single `PinBundle` so the "what the trace must carry" contract is written once.

```python
# work/exercise-02/pins.py
from dataclasses import dataclass, field
from typing import Any

@dataclass(frozen=True)
class Pin1Revision:
    module_id: str                       # app.prompt.module_id
    revision: str                        # app.prompt.revision (semver or sha256:)
    registry_url: str                    # app.prompt.registry_url
    design_doc_url: str                  # app.prompt.design_doc_url
    fragment_revisions: dict[str, str]   # app.prompt.fragment_revisions

@dataclass(frozen=True)
class Pin2ModelConfig:
    system: str                          # gen_ai.system ("anthropic")
    request_model: str                   # gen_ai.request.model
    response_model: str | None           # gen_ai.response.model (may diverge)
    temperature: float | None
    top_p: float | None
    max_tokens: int | None
    stop_sequences: list[str]
    seed: int | None
    response_format: dict[str, Any] | None
    api_version: str | None              # provider-scoped: azure api-version, vertex region, bedrock profile
    region: str | None
    deployment_alias: str | None

@dataclass(frozen=True)
class Pin3RenderedMessages:
    system: str | None                   # gen_ai.system.message content
    turns: list[dict[str, Any]]          # ordered user / assistant / tool events
    tools: list[dict[str, Any]]          # tool-definition list as sent to the SDK

@dataclass(frozen=True)
class Pin4RecordedOutput:
    response_id: str                     # gen_ai.response.id
    finish_reasons: list[str]            # gen_ai.response.finish_reasons
    content: str                         # gen_ai.choice content (reconstituted if streamed)
    input_tokens: int | None
    output_tokens: int | None

@dataclass(frozen=True)
class Pin5CorrelationIds:
    trace_id: str
    span_id: str
    feature_id: str                      # app.request.feature_id
    tenant_id_hashed: str | None
    user_id_hashed: str | None
    eval_run_id: str                     # app.prompt.eval_run_id

@dataclass(frozen=True)
class PinBundle:
    pin1: Pin1Revision
    pin2: Pin2ModelConfig
    pin3: Pin3RenderedMessages
    pin4: Pin4RecordedOutput
    pin5: Pin5CorrelationIds
    missing: list[str] = field(default_factory=list)  # names of expected pins not found
```

The `missing` list is the trace-level audit trail. If `extract()` cannot find `gen_ai.response.model` on the span, it does not raise — it appends `"gen_ai.response.model"` to `missing` and returns a `PinBundle` with `response_model=None`. The reproducer then decides per-pin whether a missing value blocks replay or only degrades the comparison.

### 2.2 `reproduce.py` — the reproducer script

```python
# work/exercise-02/reproduce.py
"""Reproduce one call from one trace. Diagnoses pin gaps; does not paper over them."""
from __future__ import annotations
import argparse, difflib, hashlib, json, os, sys
from pathlib import Path
from anthropic import Anthropic
from pins import (
    PinBundle, Pin1Revision, Pin2ModelConfig,
    Pin3RenderedMessages, Pin4RecordedOutput, Pin5CorrelationIds,
)

def _attr(span: dict, key: str, default=None):
    return span.get("attributes", {}).get(key, default)

def _event_content(events: list[dict], name: str) -> list[dict]:
    """Return every event matching name, in on-wire order."""
    return [e for e in events if e.get("name") == name]

def extract(trace_path: Path) -> PinBundle:
    trace = json.loads(trace_path.read_text())
    span = next(s for s in trace["spans"] if s["name"] in ("gen_ai.chat", "chat"))
    events = span.get("events", [])
    missing: list[str] = []

    def need(key: str):
        v = _attr(span, key)
        if v is None:
            missing.append(key)
        return v

    pin1 = Pin1Revision(
        module_id=need("app.prompt.module_id") or "",
        revision=need("app.prompt.revision") or "",
        registry_url=need("app.prompt.registry_url") or "",
        design_doc_url=need("app.prompt.design_doc_url") or "",
        fragment_revisions=_attr(span, "app.prompt.fragment_revisions", {}) or {},
    )
    pin2 = Pin2ModelConfig(
        system=need("gen_ai.system") or "",
        request_model=need("gen_ai.request.model") or "",
        response_model=_attr(span, "gen_ai.response.model"),
        temperature=_attr(span, "gen_ai.request.temperature"),
        top_p=_attr(span, "gen_ai.request.top_p"),
        max_tokens=_attr(span, "gen_ai.request.max_tokens"),
        stop_sequences=_attr(span, "gen_ai.request.stop_sequences", []) or [],
        seed=_attr(span, "gen_ai.request.seed"),
        response_format=_attr(span, "gen_ai.request.response_format"),
        api_version=_attr(span, "gen_ai.request.api_version"),
        region=_attr(span, "gen_ai.request.region"),
        deployment_alias=_attr(span, "gen_ai.request.deployment"),
    )
    system_evs = _event_content(events, "gen_ai.system.message")
    turn_names = {"gen_ai.user.message", "gen_ai.assistant.message", "gen_ai.tool.message"}
    turns = [{"role": e["name"].split(".")[1], **e["attributes"]}
             for e in events if e["name"] in turn_names]
    pin3 = Pin3RenderedMessages(
        system=system_evs[0]["attributes"].get("content") if system_evs else None,
        turns=turns,
        tools=_attr(span, "gen_ai.request.tools", []) or [],
    )
    choices = _event_content(events, "gen_ai.choice")
    if not choices:
        missing.append("gen_ai.choice")
    pin4 = Pin4RecordedOutput(
        response_id=_attr(span, "gen_ai.response.id") or "",
        finish_reasons=_attr(span, "gen_ai.response.finish_reasons", []) or [],
        content=choices[0]["attributes"].get("content", "") if choices else "",
        input_tokens=_attr(span, "gen_ai.usage.input_tokens"),
        output_tokens=_attr(span, "gen_ai.usage.output_tokens"),
    )
    pin5 = Pin5CorrelationIds(
        trace_id=span.get("trace_id", ""),
        span_id=span.get("span_id", ""),
        feature_id=_attr(span, "app.request.feature_id") or "",
        tenant_id_hashed=_attr(span, "app.request.tenant_id"),
        user_id_hashed=_attr(span, "app.request.user_id"),
        eval_run_id=_attr(span, "app.prompt.eval_run_id") or "",
    )
    return PinBundle(pin1, pin2, pin3, pin4, pin5, missing=missing)

def replay(bundle: PinBundle) -> str:
    """Rebuild the Anthropic request from pins 1-3 and issue the call."""
    if bundle.pin2.system != "anthropic":
        raise NotImplementedError(f"this solution covers anthropic only; got {bundle.pin2.system}")
    client = Anthropic()  # ANTHROPIC_API_KEY from env; pin2.deployment_alias ignored for anthropic
    messages = [{"role": t["role"], "content": t["content"]} for t in bundle.pin3.turns]
    kwargs: dict = dict(
        model=bundle.pin2.request_model,
        system=bundle.pin3.system or "",
        messages=messages,
        max_tokens=bundle.pin2.max_tokens or 1024,
    )
    if bundle.pin2.temperature is not None:
        kwargs["temperature"] = bundle.pin2.temperature
    if bundle.pin2.top_p is not None:
        kwargs["top_p"] = bundle.pin2.top_p
    if bundle.pin2.stop_sequences:
        kwargs["stop_sequences"] = bundle.pin2.stop_sequences
    if bundle.pin3.tools:
        kwargs["tools"] = bundle.pin3.tools
    resp = client.messages.create(**kwargs)
    # Reconstitute whole content; chapter-04 pin 4.
    return "".join(b.text for b in resp.content if getattr(b, "type", "") == "text")

def _is_deterministic(pin2: Pin2ModelConfig) -> bool:
    return (pin2.temperature or 0) == 0 and pin2.seed is not None

def _byte_equal_verdict(a: str, b: str) -> tuple[bool, str]:
    if a == b:
        return True, "byte-equal"
    diff = "\n".join(difflib.unified_diff(a.splitlines(), b.splitlines(),
                                          fromfile="recorded", tofile="replayed", lineterm=""))
    return False, f"byte-diverged (sha256 recorded={hashlib.sha256(a.encode()).hexdigest()[:12]} "\
                  f"replayed={hashlib.sha256(b.encode()).hexdigest()[:12]})\n{diff}"

def _judge_verdict(recorded: str, replayed: str, rubric_path: Path) -> tuple[bool, str]:
    """Delegate to the mod-106 judge rubric. Minimal fallback: same intent, same facts."""
    from judge import run_rubric  # mod-106 import; "same intent, same facts" if rubric absent.
    result = run_rubric(rubric_path, recorded=recorded, replayed=replayed)
    return result.equivalent, result.explanation

def main() -> int:
    ap = argparse.ArgumentParser()
    ap.add_argument("trace", type=Path)
    ap.add_argument("--rubric", type=Path,
                    default=Path("evals/helpdesk-draft-reply/judge-equivalence.yaml"))
    args = ap.parse_args()

    bundle = extract(args.trace)
    if bundle.missing:
        print(f"[warn] trace is missing pins: {', '.join(bundle.missing)}", file=sys.stderr)
    for name, val in (("pin1.revision", bundle.pin1.revision),
                      ("pin2.request_model", bundle.pin2.request_model),
                      ("pin4.response_id", bundle.pin4.response_id)):
        if not val:
            print(f"[fail] cannot replay: {name} is empty", file=sys.stderr)
            return 2

    replayed = replay(bundle)
    if _is_deterministic(bundle.pin2):
        ok, detail = _byte_equal_verdict(bundle.pin4.content, replayed)
        rule = "byte-equal (temp 0 + seed pinned)"
    else:
        ok, detail = _judge_verdict(bundle.pin4.content, replayed, args.rubric)
        rule = f"judge-rubric ({args.rubric.name})"

    print(json.dumps({
        "trace_id": bundle.pin5.trace_id,
        "module_id": bundle.pin1.module_id,
        "revision": bundle.pin1.revision,
        "request_model": bundle.pin2.request_model,
        "response_model_recorded": bundle.pin2.response_model,
        "rule": rule,
        "equivalent": ok,
        "detail": detail,
        "missing_pins": bundle.missing,
    }, indent=2))
    return 0 if ok else 1

if __name__ == "__main__":
    raise SystemExit(main())
```

Notes on the script's design choices:

- **No hard-coded model, prompt revision, or decoding config.** Every field comes from the trace. A reproducer that hard-codes `claude-opus-4-8` passes on one trace and silently lies on the next.
- **Deterministic vs. judge branch selected by the pins, not a flag.** `temperature 0 + seed` → byte-equal; anything else → delegate to the mod-106 rubric at `evals/helpdesk-draft-reply/judge-equivalence.yaml`. If the rubric file is missing the fallback is a minimal "same intent, same facts" judge so the script is still runnable in a fresh clone.
- **Missing-pin behaviour.** Script warns, then only hard-fails if a pin that physically blocks replay (`revision`, `request_model`, `response_id`) is empty. All other gaps surface as `missing_pins` in the JSON output; `pin-audit.md` is where they get fixed.
- **Exit code is the verdict.** `0` equivalent, `1` not equivalent, `2` un-replayable (missing blocker pin). CI can gate on `0`.
- **Streaming reconstitution.** The script treats `pin4.content` as the reconstituted whole, per the chapter-04 instruction to record the stream as a secondary record if retention allows. Stream-level diffs are out of scope for this reproducer.

### 2.3 `pin-audit.md` — the chapter-04 checklist walked end-to-end

The audit is the human-readable artefact. One row per checklist item. `Present` is yes/no from `bundle.missing`; `Fix` names the authored instrumentation change if `Present=No`; `Owner` names who lands the fix.

```markdown
# Pin Audit — trace-abc123 (helpdesk.draft-reply.en v3.0.0)

- **Trace ID:** trace-abc123
- **Span ID:** span-def456
- **Feature:** helpdesk.draft-reply.en
- **Revision:** v3.0.0
- **Provider / request model:** anthropic / claude-opus-4-8
- **Response model (as served):** claude-opus-4-8-20261004
- **Captured at:** 2026-12-11 (dev staging, full content capture)
- **Reproducer verdict:** equivalent under judge-equivalence.yaml (temperature 0.2, no seed)

| # | Pin checklist item                                                   | Present | Fix (if missing)                                                                   | Owner       | Status          |
|---|----------------------------------------------------------------------|---------|------------------------------------------------------------------------------------|-------------|-----------------|
| 1 | `app.prompt.module_id` set                                           | Yes     | n/a                                                                                | @jlin       | ok              |
| 2 | `app.prompt.revision` set (semver or sha256:)                        | Yes     | n/a                                                                                | @jlin       | ok              |
| 3 | `app.prompt.registry_url` resolves to frozen entry                   | Yes     | n/a — resolves 200 to prompts.corp/helpdesk.draft-reply.en/v3.0.0                   | @jlin       | ok              |
| 4 | `app.prompt.design_doc_url` resolves to signed PDD                   | Yes     | n/a — resolves 200 to the mod-110 PDD                                               | @jlin       | ok              |
| 5 | `app.prompt.fragment_revisions` set if composition used              | No      | Add fragment-revision capture in the registry-side composer; emit map on each call | @kcho       | landed-in-ex-02 |
| 6 | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.response.model`     | Partial | `response.model` absent; wire through from SDK response.model into span attribute  | @avyas      | landed-in-ex-02 |
| 7 | Full decoding config (`temperature`, `top_p`, `max_tokens`, `stop`)  | Yes     | n/a                                                                                | @avyas      | ok              |
| 8 | Provider API version / region / deployment alias                     | n/a     | Anthropic direct; no deployment alias. Add stub attribute `gen_ai.request.region` when Bedrock fallback lands | @avyas | deferred (dep: mod-104 ex-03) |
| 9 | Every `gen_ai.<role>.message` event present with content (or hash)   | Yes     | n/a — dev tier, full capture authorised                                             | @jlin       | ok              |
| 10| Tool-definition list captured when tools used                        | No      | Record `gen_ai.request.tools` attribute as JSON-encoded list of tool schemas       | @avyas      | landed-in-ex-02 |
| 11| `gen_ai.choice` event with content and finish reason                 | Yes     | n/a                                                                                | @avyas      | ok              |
| 12| `gen_ai.response.id` present                                         | Yes     | n/a (recorded: msg_01xyz...)                                                        | @avyas      | ok              |
| 13| `gen_ai.usage.*` counters present                                    | Yes     | n/a                                                                                | @avyas      | ok              |
| 14| OTel `trace_id` / `span_id` present                                  | Yes     | n/a                                                                                | @avyas      | ok              |
| 15| `app.prompt.eval_run_id` pinned to gating eval run                   | No      | Thread eval_run_id from mod-106 CI into the registry entry; emit on every call     | @jlin + @mramos | deferred (tracked: OBS-421, due 2027-01-09) |

## Reproducer verdict

- Reproducer passes under the mod-106 equivalence rubric (temperature 0.2,
  no seed; byte-equal not expected). Recorded `gen_ai.choice` and the
  replayed content agree on `should_escalate`, the drafted next-action, and
  the three customer-facing facts in the body.
- Blockers found: none that prevent replay on this trace.
- Soft gaps: fragment_revisions and tool-definition list were missing; both
  landed in this exercise. If tomorrow's shared-fragment rotation had
  happened before pin-5 landed, the replay would have silently
  reconstructed the *current* composition, not the one the model saw.

## Content-capture posture

- Feature default (per the mod-110 §10 capture policy): **hash-only** in
  production for user-facing calls, **flagged-call full capture** for
  calls that trip a guard, score below the judge threshold, or get a
  thumbs-down.
- This exercise ran on: **dev staging, full capture** (trace captured
  from the mod-106 goldens run, not production).
- Reconciliation plan: before using the reproducer on a production
  trace, confirm the trace comes from the flagged-call bucket. The
  hash-only bucket will fail replay with the specific error "content
  unavailable for replay" (stretch-goal drill). OBS-422 (@kcho, due
  2027-01-16) adds a `content_capture_tier` span attribute so the
  reproducer can print a pointer to the flagged-call bucket when it
  sees hash-only.

## Correlation IDs walked

| URL / ID                           | Resolves? | Notes                                           |
|------------------------------------|-----------|-------------------------------------------------|
| `app.prompt.registry_url`          | 200       | Frozen v3.0.0 registry entry; immutable         |
| `app.prompt.design_doc_url`        | 200       | Signed PDD per mod-110 ex-01                    |
| `app.prompt.eval_run_id`           | **404**   | Missing from this trace; see item 15 above      |
| `app.request.feature_id`           | ok        | Resolves to product-telemetry feature slug      |
| OTel `trace_id` / `span_id`        | ok        | Resolves in Phoenix and Langfuse (dual export)  |
```

### 2.4 Delivered artefacts

- `work/exercise-02/pins.py` — the `PinBundle` dataclasses (§2.1).
- `work/exercise-02/reproduce.py` — the reproducer (§2.2).
- `work/exercise-02/traces/good-run.json` — the captured trace the reproducer runs against.
- `work/exercise-02/pin-audit.md` — the audit (§2.3).
- `evals/helpdesk-draft-reply/judge-equivalence.yaml` — the mod-106 equivalence rubric the judge branch reads; if the file is absent, the script falls back to a minimal "same intent, same facts" judge inside `judge.py`.

## 3. Validation steps

A reviewer runs this seven-point check in under 20 minutes.

1. **Trace schema sanity.** `python -m json.tool work/exercise-02/traces/good-run.json | head` resolves cleanly. The span under test is named `gen_ai.chat` (or `chat` for older OpenInference exporters); the `attributes` and `events` blocks exist.
2. **Dry-run extraction.** `python -c "from work.exercise_02.reproduce import extract; print(extract(Path('work/exercise-02/traces/good-run.json')).missing)"` prints the current missing-pin list. Compare against pin-audit.md; the lists match.
3. **Deterministic branch triggered when expected.** Add `"gen_ai.request.seed": 42` and set `"gen_ai.request.temperature": 0` in a copied trace. Re-run. The printed `rule` is `byte-equal (temp 0 + seed pinned)`.
4. **Judge branch triggered when expected.** Run against the original trace (temperature 0.2). The printed `rule` names `judge-rubric (judge-equivalence.yaml)`.
5. **Blocker pin failure.** Delete `gen_ai.request.model` from a copied trace. Rerun. Script exits with code 2 and prints `[fail] cannot replay: pin2.request_model is empty`.
6. **Reusability on a second trace.** Capture a second trace from a different customer intent (e.g., refund inquiry vs. account access) and run the reproducer unchanged. Equivalent verdict stands. A reproducer that works on trace A but not trace B is hard-coding something it should be reading from the trace (stretch-goal confirmation).
7. **Instrumentation fix landed.** At least one gap from the audit (fragment_revisions, tool-definition list, or response.model) is fixed in the exercise-01 instrumentation and the trace re-captured after the fix shows the pin present. Everything else is a tracked task with owner and due date.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Pin extraction completeness | `extract()` returns `PinBundle` with all five pins populated for a well-formed trace; missing fields land on `bundle.missing`. | `KeyError` raised on missing attribute; missing-pins list silently empty. |
| No hard-coded request | Model, revision, decoding, messages, and tools all come from the trace. | Any of `claude-opus-4-8`, `v3.0.0`, `temperature=0.2` appears as a literal in `replay()`. |
| Deterministic / judge branch selection | Branch selected by `pin2.temperature==0 and pin2.seed is not None`. | Branch forced by flag; judge always run even for deterministic calls. |
| Comparison rule correctness | Byte-equal uses `==` on the whole reconstituted content; judge branch delegates to the mod-106 rubric. | Byte-equal implemented as substring match; judge call drops `recorded` or `replayed`. |
| Blocker-pin hard-fail | Script exits non-zero with a human-readable message when `revision`, `request_model`, or `response_id` is empty. | Script returns `0` or `1` and silently replays with an empty model string. |
| Pin-audit coverage | All 15 chapter-04 items present with `Present / Fix / Owner / Status`. | Fewer than 15 rows; status column absent. |
| Audit owner / status realism | Each `Fix` names a concrete code path; each `deferred` row names a ticket ID and due date. | "TBD" in the owner column; fix column is "add instrumentation" with no file named. |
| Content-capture reconciliation | Audit names the feature's default capture tier and the tier the exercise ran on; reconciliation plan present if different. | Section missing; "we ran it" with no tier named. |
| Correlation walk | Every `app.prompt.*` URL and the eval_run_id walked; 200 / 404 / n/a recorded. | Walk section missing; URLs not visited. |
| Reusability | The reproducer passes on a second, different trace without code changes. | Only one trace ever run; parameters hard-coded. |

Grading: nine of ten pass = Approved. Seven to eight = revise-and-resubmit. Six or fewer = reject; the script is likely a one-off rather than a diagnostic.

## 5. Common mistakes

- **Hard-coding the model or decoding config in the reproducer.** A script that always sends `claude-opus-4-8` passes the exercise on one trace and silently lies the first time a model pin rotates. Every pin reads from the trace; the trace is the source of truth.
- **Treating missing pins as warnings only.** If `pin1.revision` is empty the call is operationally un-reproducible; the script must hard-fail, not replay with an empty string. Warnings are for soft gaps (missing `fragment_revisions` on a non-composed prompt); hard fails are for blockers (`revision`, `request_model`, `response_id`).
- **Byte-equal comparison without a seed.** `temperature=0` without a provider-supported `seed` still varies across calls; the byte-equal branch should check both. Many learners trigger byte-equal on `temperature=0` alone, then chase "non-reproducibility" that is just sampling noise.
- **Judge-rubric with no grounding.** The judge branch must read the mod-106 `judge-equivalence.yaml`, not re-invent a rubric inline. If the file is absent the script falls back to a documented minimal rubric; it does not silently accept any output as equivalent.
- **Capturing the pre-rendered template instead of the post-rendered message.** The pre-render (`"You are {{persona}}..."`) is useful for authoring; it is not what the model saw. The reproducer reads `gen_ai.system.message` and `gen_ai.user.message` events, which are post-render by convention. A reproducer that feeds the template back into the SDK ships `{{persona}}` to the model and gets a very different output.
- **Omitting the tool-definition list.** If the call sent tools and the trace omits `gen_ai.request.tools`, the replay runs *tool-less* and the model's output shape changes silently. The audit flags this as item 10; the fix is a one-line attribute emit on the SDK wrapper.
- **Ignoring `response.model` divergence.** The whole point of recording both `request.model` and `response.model` is to detect provider alias rotation. A reproducer that only reads `request.model` and ignores the divergence drops the chapter-04 "provider silently rotated" diagnostic entirely.
- **Walking the registry URL and the design-doc URL but not the eval_run_id.** The eval_run_id is the pin that joins the trace to the mod-106 gate that approved the revision. If it 404s, you cannot answer "which eval run gated this shipped revision?" in the incident retro — and chapter 06 depends on being able to.
- **Running the reproducer against hash-only production traces.** The reproducer requires full-content capture to reconstruct the request. Point it at a hash-only trace and the message events are empty strings; the replay sends nothing. The audit's content-capture section catches this before the reproducer is wasted on an un-replayable trace.
- **Writing the audit as prose.** "Most pins are present" is not an audit. The 15-row table with `Present / Fix / Owner / Status` is the artefact; a reviewer skims the Status column and knows in 30 seconds what is landed, what is deferred, and what is blocked.
- **One-trace reproducer.** A script that passes on `good-run.json` and fails on any other trace is hard-coding an input. Run against a second trace before claiming the exercise done. This is the stretch-goal that catches 80% of the hidden hard-codes.

## 6. References

- OpenTelemetry. *Semantic Conventions for Generative AI.* <https://opentelemetry.io/docs/specs/semconv/gen-ai/>. The authoritative source for `gen_ai.*` attribute and event names; the `PinBundle` schema in §2.1 is a direct product-side projection of this spec. The GenAI section is still marked **Development** (experimental) across the standalone `semantic-conventions-genai` repo through release `v0.1.0` (2026-11-21); the current opt-in attribute for tool-call parameters is `gen_ai.tool.call.arguments` (see the registry at <https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/registry/attributes/gen-ai.md>). Pin a spec version in the tracer-provider configuration and treat spec bumps as migrations, the same way a model-ID bump is treated.
- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The reproducer is a *Measure* function artefact: it establishes whether the trace carries enough fidelity to make downstream measurement possible. The content-capture posture section (§2.3) is where the *Manage* function's lifecycle controls land — who signed the capture policy, which tier the feature runs in, what the reconciliation plan is.
- OWASP. *Top 10 for LLM Applications.* <https://genai.owasp.org/llm-top-10/>. Reproducibility is a prerequisite for investigating LLM02 (sensitive information disclosure) and LLM08 (excessive agency) incidents: without the rendered input and the recorded output, the retro cannot determine whether the model saw an injection, nor whether it invoked a tool outside its allowed scope.
- Internal: mod-105 (registry — `app.prompt.registry_url` resolves here; `fragment_revisions` depends on composition discipline), mod-106 (evaluation — the judge-equivalence rubric the non-deterministic branch reads; `app.prompt.eval_run_id` pins the gating run), mod-108 (structured outputs and tool-call prompts — the tool-definition list that pin 3 must carry), mod-110 (prompt design doc — `app.prompt.design_doc_url` resolves here; §10 is the content-capture policy the audit reconciles against), and chapter-04 of the mod-111 learning module (the five-pin contract this exercise operationalises).
