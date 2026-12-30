---
name: wang-dialogue
description: "Build deterministic branching dialogue graphs with variables and choices."
---

<!-- wang-library-agent-skill:v1 -->
# wang-dialogue

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-dialogue`, manifest version `0.1.0`, entry `src/Dialogue.wang`.
- Source revision: `14682f8450ee8f8ace8be3a9fd75775f5eea74c0` (reviewed source, not a release tag).
- Catalog source evidence: `not catalogued (not a runtime proof)` (historical proof may differ from the source revision).
- Declared dependency aliases: WangJson. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Dialogue.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Dialogue = { git = "https://github.com/neko233-com/wang-dialogue", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Dialogue;`. Do not silently update an existing lock.

## Choose the API

`New`, `AddNode`, `AddChoice`, `Start`, `CurrentChoices`, `Choose`

- Validate IDs/targets before starting, set explicit variables and choose only available options; inspect transition log.

## Boundaries

- Lightweight condition/action subset; no arbitrary script evaluation or LLM execution. Check JSON dependency compatibility.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Dialogue.test.wang`, `tests/Fixture.test.wang`, `tests/Resources.test.wang`.
- Example from repo root: `CWANG=0 wang test tests/Dialogue.test.wang --strict -j 1` and `CWANG=0 wang test tests/Dialogue.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.

## Canonical ownership and condition boundary

Construct with `Dialogue.New()`; all mutable operations are owning Runner methods. `CurrentChoices()` returns independent copies (caller changes cannot affect the graph). Numeric conditions reject invalid/overflowing signed decimal int64 operands; equality remains string equality. Existing branch targets, visit counters, terminal/error and audit log behavior unchanged. This is a dialogue condition grammar, not general code execution.

Current source receipt: immutable f8303db4 stock0 strict project root ownership0; exact installed graph `wang.lock` v3 pins WangJson public main `773cb30ac82968053c8108b3193bffce6f522b84` (normal `get --install WangJson --commit`). Separate TestFile VM tests 6+1+1=8/8. Ordinary single-file check is not the installed graph mode; use project-root check and explicit test selectors. Native execution not repeated in this source-only stage.
