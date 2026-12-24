<!-- qabirc:generated capability-pack id=fabriq.validation version=1 -->

# Capability Pack · 验证用例与执行

## When to use

设计测试、生成用例、运行验证、读取失败结果，或判断 Feature 是否达到验收条件时使用。

## Tools

- `fabriq.validationGenerateCases`：仅用于旧版 `tests/testability.md` 模板提取；它不是 AI 用例设计。
- `fabriq.validationCreateCase`：在阅读需求、业务设计、技术设计和可选实现证据后，逐个写入你设计好的结构化用例。
- `fabriq.validationRun`：运行全部或选定用例，写入 `tests/runs` 与 validation report。
- `fabriq.validationListCases`：读取当前用例。
- `fabriq.validationListRuns`：读取最近的运行结果，优先看失败与 blocked。

## Rules

- 生成用例前先阅读 `docs/requirements.yaml`、`docs/03-business-design.md` 和
  `docs/04-technical-design.md`；实现代码只作为可选证据。
- 每个用例必须关联 `REQ-n`，并在 metadata 中保留来源；不要只把 `testability.md` 逐行转换。
- 不要用任意 shell 测试结果替代结构化 validation run。
- 失败先看 run artifact 的 expected/actual、日志、截图和 blockedReason。
- 修复代码后重跑，直到验证结果与验收标准一致。
