# wang-dialogue

English | [简体中文](README-CN.md)

Branching dialogue graph runner for Wang. Pure Wang, JSON validation reuses `WangJson`.

## Features
- Nodes: `runner.AddNode(id, speaker, text, next, condition, action)` — unique non-empty ids, duplicate/empty rejected
- Choices: `runner.AddChoice(node_id, text, next, condition, action)` — non-empty text, target node must already exist (or empty next), unknown node rejected
- Variables and conditions: `SetVar`, `GetVar`, `EvalCondition` supporting empty condition, truthy flag (`1`/`true`), string `==` / `!=`, numeric `>=` `<=` `>` `<`
- Execution: `runner.Start(id)`, `runner.Advance()`, `runner.CurrentChoices()` (filtered by condition), `runner.Choose(index)`
- Diagnostics: `runner.VisitCount(id)`, `runner.LogText()` audit trail (`enter:<id>`, `action:<name>`), `LastError` (`unknown_node`, `condition_failed`), `Finished`
- Failed transition sets `Finished=true`, clears `Current`, preserves `LastError`; terminal nodes with no next/choices finish immediately

## Test
```bash
CWANG=0 wang test tests/Dialogue.test.wang
CWANG=0 wang test --native tests/Dialogue.test.wang
CWANG=0 wang test tests/Resources.test.wang
CWANG=0 wang test tests/Fixture.test.wang
```

## Resources
- `src/resources/manifest.json`, `src/resources/default-story.json`; `src/Resources.wang`: `ManifestJson`, `ValidateManifest`, `ValidateStory`
- Test fixture: `tests/resources/sample-story.json`.

Create one owning runner with `Dialogue.New()`. All graph, variable, transition and query operations are runner methods. Choice query results are independent snapshots. Numeric comparison accepts only representable signed decimal int64 operands; malformed or overflowing operands return false.
