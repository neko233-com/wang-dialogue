# wang-dialogue

[English](README.md) | 简体中文

Wang 分支对话图运行器。纯 Wang 实现，JSON 校验复用二方库 `WangJson`。

## 功能
- 节点：`runner.AddNode(id, speaker, text, next, condition, action)`，要求 id 非空且唯一，重复/空 id 返回 false
- 选项：`runner.AddChoice(node_id, text, next, condition, action)`，选项文案非空，next 目标节点必须已存在（或留空），未知节点返回 false
- 变量与条件：`SetVar`、`GetVar`、`EvalCondition`，支持空条件、真值标记（`1`/`true`）、字符串 `==`/`!=`、数值 `>=` `<=` `>` `<`
- 执行：`runner.Start(id)`、`runner.Advance()`、`runner.CurrentChoices()`（按条件过滤）、`runner.Choose(index)`
- 诊断：`runner.VisitCount(id)`、`runner.LogText()` 审计日志（`enter:<id>`、`action:<name>`）、`LastError`（`unknown_node`、`condition_failed`）、`Finished`
- 转移失败会置 `Finished=true`、清空 `Current` 并保留 `LastError`；无后继且无选项的终态节点进入即结束

## 测试
```bash
CWANG=0 wang test tests/Dialogue.test.wang
CWANG=0 wang test --native tests/Dialogue.test.wang
CWANG=0 wang test tests/Resources.test.wang
CWANG=0 wang test tests/Fixture.test.wang
```

## 资源
- `src/resources/manifest.json`、`src/resources/default-story.json`；`src/Resources.wang`：`ManifestJson`、`ValidateManifest`、`ValidateStory`
- 测试夹具：`tests/resources/sample-story.json`。

通过 `Dialogue.New()` 创建独立 Runner，对话图、变量、转换和查询均由实例方法执行。选项查询结果为独立快照；数值比较仅接受可表示的有符号 int64 十进制，不合法或溢出均返回 false。
