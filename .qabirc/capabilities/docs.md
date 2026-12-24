<!-- qabirc:generated capability-pack id=fabriq.docs version=1 -->

# Capability Pack · 文档交付

## When to use

需要创建或更新当前 Feature 的阶段文档、调研方向或可审阅交付物时加载。

## Tools

- `fabriq.writeDoc`：写入 `features/<f>/docs/**`，内容自动标记为 AI draft。
- `fabriq.updateResearch`：写入 `features/<f>/context/research/<slug>.md`。

## Rules

- 只写当前 Feature 的文档面，不写工作区根 `docs/**`。
- 文档正文遵守产品维度排版规范；业务结论用段落、表格或 Mermaid，不贴大段源码。
- Mermaid 版本为 13：只用稳定关键字（`flowchart`、`swimlane`、`sequenceDiagram`、`stateDiagram-v2`、`classDiagram`、`erDiagram` 等），不写 `-beta` 后缀；跨角色职责交接用 `swimlane LR`/`TB`（每个角色一个顶层 `subgraph` 泳道，节点放在泳道内）；不确定语法时退回 `flowchart LR` 或表格。
- 阶段交付物必须与当前阶段和任务 acceptance 对齐。
