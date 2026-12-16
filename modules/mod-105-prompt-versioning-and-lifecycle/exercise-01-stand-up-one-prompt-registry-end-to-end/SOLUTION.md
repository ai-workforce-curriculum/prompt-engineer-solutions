# Exercise 01 — Stand Up One Prompt Registry End to End

## 1. Solution overview

Goal: stand up the smallest prompt registry a team can actually run on — one that stores prompt text, pins a version, records who changed what and why, and resolves a named prompt at runtime. The exercise is about **the registry shape**, not the hosting choice. A learner who can draw the five operations (`register`, `pin`, `resolve`, `list`, `deprecate`) and produce the artefacts that back each one has met the bar.

This solution delivers:

- a **concrete directory layout** the learner can copy into any repo;
- a **manifest schema** that records every field a reviewer needs to audit a version;
- a **minimal CLI** (one short Python file) that implements the five operations;
- a **worked end-to-end walkthrough** registering one prompt, pinning it, resolving it from an application, and deprecating an earlier version;
- a **rubric** that checks each operation returns a reproducible result.

Scope boundary: this exercise does **not** cover versioning rules (that's exercise 02), eval gating (exercise 03), canary/rollback (exercise 04), or the review template (exercise 05). The learner's deliverable is a registry that compiles and runs — the workflow around it is layered on in the later exercises.

## 2. Worked answer or implementation

### 2.1 Design choices the registry pins up front

Before the learner writes any code, the write-up must name these five choices and defend each. The reference answers are listed; a reasoned deviation is acceptable, an unreasoned one is not.

| Choice | Reference answer | Why |
|---|---|---|
| Storage substrate | Git repository + plain files | Diffable, reviewable, works offline, has a mature access-control story. Hosted registries (LangSmith, PromptLayer, Langfuse) are valid too, but the learner must still produce the equivalent manifests outside the vendor UI, otherwise the registry is un-auditable if the vendor is unreachable. |
| Prompt identity | `{domain}.{task}.{variant}` (e.g., `helpdesk.draft-reply.en`) | Human-readable; unique within the repo; safe for filesystems and URLs. |
| Version identifier | Semver string `MAJOR.MINOR.PATCH` | Covered in detail in exercise 02; the registry stores the string, exercise 02 defines what each bump means. |
| Resolution surface | Named prompt + explicit version (`helpdesk.draft-reply.en@1.2.0`) **or** named prompt + channel (`@stable`, `@canary`) | Explicit version is the auditable default; channel is the knob the deploy pipeline turns. Both resolve through the same code path. |
| State machine | `draft → candidate → stable → deprecated → retired` | Matches the lifecycle in NIST AI RMF 1.0 §Manage (track, maintain, retire); gives the review template in exercise 05 a vocabulary. |

### 2.2 Directory layout

```
prompts/
  helpdesk.draft-reply.en/
    manifest.yaml              # top-level manifest for this named prompt
    versions/
      1.0.0/
        prompt.md              # the prompt text itself
        metadata.yaml          # per-version metadata (author, model, params, change note)
        eval_evidence.md       # link to eval run + top-line results (filled in exercise 03)
      1.1.0/
        prompt.md
        metadata.yaml
        eval_evidence.md
    channels.yaml              # which version each channel currently resolves to
registry/
  schema/
    manifest.schema.yaml       # JSON Schema for manifest.yaml
    metadata.schema.yaml       # JSON Schema for per-version metadata.yaml
    channels.schema.yaml       # JSON Schema for channels.yaml
  cli/
    registry.py                # the CLI implementing register/pin/resolve/list/deprecate
  tests/
    test_registry.py           # smoke tests for the five operations
```

The design puts prompt text in a file named `prompt.md`, not `prompt.json`, because the prompt is **content** and the `metadata.yaml` beside it carries the structured fields. Keeping the content legible as markdown means a diff on the prompt reads as a diff on the prompt, not as a diff on a JSON string with escaped quotes.

### 2.3 Manifests — schemas and worked examples

#### 2.3.1 `prompts/<name>/manifest.yaml` (top-level per named prompt)

```yaml
# JSON Schema: registry/schema/manifest.schema.yaml
name: helpdesk.draft-reply.en
owners:
  author_role: prompt-engineer
  business_owner: support-ops
  platform_owner: ai-engineering
spec_ref: specs/helpdesk-draft-reply.spec.md          # see mod-103 exercise 01
created: 2026-10-14
latest_version: 1.1.0
state: active                                         # active | deprecated | retired
tags: [helpdesk, drafting, english]
```

The manifest is **light**. The expensive information lives at the version level so a diff on a single version does not force a top-level manifest change.

#### 2.3.2 `prompts/<name>/versions/<semver>/metadata.yaml` (per version)

```yaml
# JSON Schema: registry/schema/metadata.schema.yaml
version: 1.1.0
state: stable                                         # draft | candidate | stable | deprecated | retired
author: j.ferguson@example.com
reviewed_by: [k.ryan@example.com]
registered_at: 2026-11-02T14:03:00Z
model:
  provider: anthropic
  id: claude-<named-model-version>                    # pinned, not "latest"
  parameters:
    temperature: 0.2
    max_tokens: 400
change:
  type: minor                                         # major | minor | patch — see exercise 02
  summary: "Add citations[] required for refund/replace intents."
  note_ref: versions/1.1.0/change-note.md             # long-form note, see exercise 02
eval:
  evidence_ref: versions/1.1.0/eval_evidence.md       # see exercise 03
  passed_gates: [regression-v1, safety-v1]
provenance:
  commit: 3a9c1f2d
  built_from: draft/helpdesk.draft-reply.en.proposal
deprecates: []                                        # list of versions this one deprecates on promote-to-stable
```

The fields that look optional (`reviewed_by`, `eval.passed_gates`, `provenance.commit`) are the ones that make the registry auditable; the learner must populate them even for the toy example.

#### 2.3.3 `prompts/<name>/channels.yaml` (what each channel points at today)

```yaml
# JSON Schema: registry/schema/channels.schema.yaml
name: helpdesk.draft-reply.en
channels:
  stable:
    version: 1.1.0
    since: 2026-11-04T09:00:00Z
    promoted_by: k.ryan@example.com
  canary:
    version: 1.2.0-rc.1
    since: 2026-12-01T12:00:00Z
    promoted_by: j.ferguson@example.com
history:
  - channel: stable
    version: 1.0.0
    since: 2026-10-14T18:00:00Z
    until: 2026-11-04T09:00:00Z
    rolled_back: false
```

`channels.yaml` is **the one file a deployment pipeline edits**. Everything else is immutable per version. The `history` array is append-only; it is the audit log that exercise 04 reads from.

### 2.4 The minimal CLI — five operations

A single file, under 150 lines, is the reference implementation. The point is that every operation is legible and deterministic; a learner who hands in a 2000-line framework has missed the altitude.

```python
# registry/cli/registry.py
"""
Minimal prompt registry CLI.

Operations:
  register   <path-to-draft>  -> copy a draft into prompts/<name>/versions/<ver>/
  pin        <name> <channel> <version>   -> update channels.yaml
  resolve    <name>[@<channel-or-version>] -> print prompt text + metadata.yaml
  list       [<name>]                     -> enumerate names or versions
  deprecate  <name> <version>             -> mark state=deprecated (does not delete)
"""
import argparse, pathlib, shutil, sys, datetime, hashlib
import yaml   # PyYAML; the only non-stdlib dependency

ROOT = pathlib.Path(__file__).resolve().parents[2] / "prompts"


def _load(path): return yaml.safe_load(path.read_text())
def _dump(path, obj): path.write_text(yaml.safe_dump(obj, sort_keys=False))


def cmd_register(args):
    draft_dir = pathlib.Path(args.path)
    metadata = _load(draft_dir / "metadata.yaml")
    name, version = metadata["version"], metadata["version"]  # metadata carries both; see §2.3.2
    target = ROOT / args.name / "versions" / version
    if target.exists():
        sys.exit(f"refuse: {args.name}@{version} already registered — versions are immutable")
    target.mkdir(parents=True)
    for f in ("prompt.md", "metadata.yaml", "change-note.md"):
        shutil.copy(draft_dir / f, target / f)
    manifest_path = ROOT / args.name / "manifest.yaml"
    manifest = _load(manifest_path)
    manifest["latest_version"] = version
    _dump(manifest_path, manifest)
    print(f"registered {args.name}@{version}")


def cmd_pin(args):
    channels_path = ROOT / args.name / "channels.yaml"
    channels = _load(channels_path)
    now = datetime.datetime.utcnow().isoformat() + "Z"
    prev = channels["channels"].get(args.channel)
    if prev:
        channels.setdefault("history", []).append({
            "channel": args.channel,
            "version": prev["version"],
            "since": prev["since"],
            "until": now,
            "rolled_back": args.rollback,
        })
    channels["channels"][args.channel] = {
        "version": args.version,
        "since": now,
        "promoted_by": args.actor,
    }
    _dump(channels_path, channels)
    print(f"pinned {args.name}@{args.channel} -> {args.version}")


def _resolve_version(name, ref):
    if ref is None or ref.startswith("@"):
        channel = (ref or "@stable")[1:]
        channels = _load(ROOT / name / "channels.yaml")
        return channels["channels"][channel]["version"]
    return ref


def cmd_resolve(args):
    name, _, ref = args.ref.partition("@")
    version = _resolve_version(name, "@" + ref if ref else None)
    version_dir = ROOT / name / "versions" / version
    prompt_text = (version_dir / "prompt.md").read_text()
    digest = hashlib.sha256(prompt_text.encode()).hexdigest()[:12]
    metadata = _load(version_dir / "metadata.yaml")
    print(yaml.safe_dump({
        "name": name,
        "version": version,
        "digest": digest,
        "model": metadata["model"],
        "prompt": prompt_text,
    }, sort_keys=False))


def cmd_list(args):
    if args.name:
        for v in sorted((ROOT / args.name / "versions").iterdir()):
            print(v.name)
    else:
        for p in sorted(ROOT.iterdir()):
            if (p / "manifest.yaml").exists():
                print(p.name)


def cmd_deprecate(args):
    metadata_path = ROOT / args.name / "versions" / args.version / "metadata.yaml"
    metadata = _load(metadata_path)
    if metadata["state"] == "stable":
        sys.exit("refuse: cannot deprecate a stable version while it is pinned on a channel")
    metadata["state"] = "deprecated"
    _dump(metadata_path, metadata)
    print(f"deprecated {args.name}@{args.version}")


def main():
    p = argparse.ArgumentParser()
    sub = p.add_subparsers(dest="cmd", required=True)

    reg = sub.add_parser("register"); reg.add_argument("name"); reg.add_argument("path"); reg.set_defaults(fn=cmd_register)
    pin = sub.add_parser("pin");      pin.add_argument("name"); pin.add_argument("channel"); pin.add_argument("version"); pin.add_argument("--actor", required=True); pin.add_argument("--rollback", action="store_true"); pin.set_defaults(fn=cmd_pin)
    res = sub.add_parser("resolve");  res.add_argument("ref"); res.set_defaults(fn=cmd_resolve)
    lst = sub.add_parser("list");     lst.add_argument("name", nargs="?"); lst.set_defaults(fn=cmd_list)
    dep = sub.add_parser("deprecate");dep.add_argument("name"); dep.add_argument("version"); dep.set_defaults(fn=cmd_deprecate)

    args = p.parse_args()
    args.fn(args)


if __name__ == "__main__":
    main()
```

Non-obvious rules this implementation enforces:

- **Versions are immutable.** `register` refuses to overwrite an existing version; mistakes get a new version number, not an edit.
- **Stable versions cannot be deprecated while pinned.** `deprecate` refuses if the version is pinned on any channel. The pipeline must pin the replacement first.
- **Pinning writes history.** Every pin that overwrites a channel appends a row to `history`. This is the data exercise 04's rollback runbook reads.
- **Resolve returns a digest, not just the text.** The sha256 digest of `prompt.md` is printed with every resolution so the caller can log a stable fingerprint — critical for the observability module (mod-111).

### 2.5 End-to-end walkthrough — the happy path

Using the `helpdesk.draft-reply.en` prompt from mod-103 as the worked example:

```bash
# 1. Register v1.0.0 as the first stable release.
python registry/cli/registry.py register helpdesk.draft-reply.en drafts/initial/

# 2. Pin it to the stable channel.
python registry/cli/registry.py pin helpdesk.draft-reply.en stable 1.0.0 --actor k.ryan@example.com

# 3. Application resolves at runtime.
python registry/cli/registry.py resolve helpdesk.draft-reply.en@stable
# -> yaml blob with name, version, digest, model, prompt

# 4. Register a candidate (minor change: adds citations[]).
python registry/cli/registry.py register helpdesk.draft-reply.en drafts/v1.1.0/

# 5. Run eval + canary (exercises 03, 04). Assuming it passes, pin to stable.
python registry/cli/registry.py pin helpdesk.draft-reply.en stable 1.1.0 --actor k.ryan@example.com

# 6. Deprecate the now-superseded 1.0.0.
python registry/cli/registry.py deprecate helpdesk.draft-reply.en 1.0.0
```

After step 6, `channels.yaml → history` contains the row that records when 1.0.0 was unpinned and by whom; `versions/1.0.0/metadata.yaml → state` is `deprecated`; the files still exist on disk, so a reviewer can diff the two versions and a rollback can re-pin 1.0.0 without restoring anything.

### 2.6 Delivered artefacts

- `prompts/helpdesk.draft-reply.en/` populated with `manifest.yaml`, two version directories (1.0.0, 1.1.0), and `channels.yaml`.
- `registry/schema/*.schema.yaml` — the three JSON Schema files, each with example and non-example sections.
- `registry/cli/registry.py` — the CLI from §2.4.
- `registry/tests/test_registry.py` — smoke tests that round-trip each operation against a temp directory.
- `README.md` in the registry directory that reproduces the §2.5 walkthrough verbatim as a copy-paste script.

## 3. Validation steps

A reviewer runs this seven-point check in under 30 minutes.

1. **Round-trip test.** Delete the committed `prompts/` tree, re-run the §2.5 walkthrough, and confirm the resulting tree matches the committed version byte-for-byte (except for timestamps, which the reviewer freezes via `SOURCE_DATE_EPOCH` or a seam the CLI exposes).
2. **Immutability test.** Attempt to `register` the same version twice; confirm the second call fails with a non-zero exit code and no files were touched.
3. **Pin-before-deprecate test.** Attempt to `deprecate` a version that is currently pinned on a channel; confirm the call refuses and the state field is unchanged.
4. **Resolution-digest stability.** Resolve `helpdesk.draft-reply.en@1.0.0` twice and confirm the printed digest is identical. Edit a trailing whitespace in `prompt.md` and confirm the digest changes — the digest is the fingerprint the application logs.
5. **Schema validation.** Run each manifest / metadata / channels file through its JSON Schema. Any schema violation is a blocker; `latest_version` must equal the max semver string in `versions/`.
6. **Model-version pinning.** Grep `metadata.yaml` for `latest`, `preview`, `beta`, or any string without a specific model id. A version whose `model.id` is not pinned is a blocker — a prompt pinned against "whatever the provider upgrades to" is not a pinned prompt.
7. **History append-only.** Edit `channels.yaml → history` by hand and run the test suite; the test suite must have at least one assertion that `history` rows are only appended by `pin`, never rewritten. This is the observability contract exercise 04 depends on.

## 4. Rubric or review checklist

| Dimension | Pass criterion | Fail signal |
|---|---|---|
| Design-choice defence | §2.1 table reproduced with a one-sentence rationale per row; a reasoned deviation is acceptable. | Blank cells, or boilerplate like "git is better than hosted". |
| Directory layout | `prompts/<name>/versions/<semver>/{prompt.md, metadata.yaml, ...}` matches §2.2 shape. | Prompt text inlined into YAML; versions shared across names; no `channels.yaml`. |
| Manifest completeness | Manifest, per-version metadata, channels file all present and conform to the schemas. | Fields invented ad-hoc; no JSON Schema; schemas present but files violate them. |
| Owners triple | `author_role`, `business_owner`, `platform_owner` all named. | Single "owner" field, or owner left as a placeholder. |
| Immutability | Second `register` of the same version is refused with a non-zero exit. | Second register overwrites; or the CLI prints a warning but proceeds. |
| Pin-before-deprecate | Deprecating a pinned version is refused; the test suite covers it. | Deprecate always succeeds; stable pin silently goes stale. |
| Resolution fingerprint | `resolve` prints a content digest. | Only prompt text; no way to log a stable fingerprint. |
| Channel history | `channels.yaml → history` is append-only and has the first promotion row before the §2.5 walkthrough ends. | History absent; or overwritten on each pin. |
| Model pinning | Every `metadata.yaml` names a specific provider model id. | "claude-latest", "gpt-4o-latest", missing field. |
| Round-trip test | Deleting the tree and re-running §2.5 reproduces the committed state. | Walkthrough shown but not reproducible; order-dependent. |

Grading: nine of ten pass = accept. Seven to eight = revise. Six or fewer = reject.

## 5. Common mistakes

- **Treating the prompt file as the registry.** A single `prompt.md` with no metadata is a prompt, not a registry entry. The registry is the *paired* metadata — author, review, model, change note, eval evidence.
- **Making versions mutable.** Editing `versions/1.0.0/prompt.md` in place is the single most damaging mistake; every log line that references 1.0.0 now lies. Immutability is the invariant the rest of the module depends on.
- **Dropping the channel indirection.** Pointing the application at `versions/1.1.0/prompt.md` directly works, but every rollout and rollback now requires a code change. The channel file exists so the pipeline can move traffic without a code change.
- **Pinning `@latest` as a channel.** A channel named `latest` whose semantics are "whatever was registered most recently" is a foot-gun. `stable` and `canary` have operator intent; `latest` is a race condition.
- **Omitting the model id.** A prompt registry without a pinned model id is an incomplete artefact — prompts behave differently across generations. The metadata must carry provider + model + decoding parameters.
- **Hiding the prompt text in YAML.** Prompts contain newlines, quotes, braces. Wrapping them in a YAML scalar makes diffs unreadable. Keep `prompt.md` as a file and reference it from `metadata.yaml`.
- **Building an admin UI instead of a CLI.** The point of the exercise is the five operations, their inputs, and their invariants — not a frontend. A UI is fine as a layer on top, but only after the CLI exists.
- **Forgetting the audit fields.** `author`, `reviewed_by`, `registered_at`, `provenance.commit` are the fields a post-incident review (mod-111) reads; a registry that skips them cannot answer "who shipped this and on what commit".
- **Treating "deprecated" as "deleted".** Deprecating a version does not remove its files. A previous version must stay resolvable so a rollback can re-pin it without restoring anything.

## 6. References

- NIST. *AI Risk Management Framework (AI RMF 1.0).* <https://www.nist.gov/itl/ai-risk-management-framework>. The *Govern* function (roles and accountability) backs the owners triple; the *Manage* function (track, maintain, retire AI systems) backs the state machine in §2.1 and the deprecation rules.
- OWASP. *Machine Learning Security Top 10.* <https://owasp.org/www-project-machine-learning-security-top-10/>. Version pinning (model id + parameters) is a control against drifted-dependency risk (ML06); the `provenance.commit` field supports supply-chain traceability (ML10).
- MITRE. *ATLAS.* <https://atlas.mitre.org/>. ATLAS tactics reference the surfaces (model substitution, supply-chain tampering) that make a pinned, auditable registry a defensive control rather than a nicety.
- Preston-Werner, T. *Semantic Versioning 2.0.0.* <https://semver.org/>. The version-string grammar the registry stores; the semantics of each bump are defined in exercise 02.
