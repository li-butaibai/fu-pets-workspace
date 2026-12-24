<!-- qabirc:generated capability-pack id=fabriq.memory version=1 -->

# Capability Pack · 记忆与决策

## When to use

发现长期约束、风险、待确认问题、取舍或需要人类裁决的决策点时加载。

## Tools

- `fabriq.updateMemory`：维护 `memory/{notes,decisions,risks,questions,tradeoff}.md`。
- `fabriq.flagDecision`：创建等待人类处理的决策点。
- `fabriq.memorySearch` / `memoryCandidates` / `memoryRead`：只读检索已确认的工作区记忆、查看待审候选队列、读取单条记忆及其来源。
- `fabriq.memoryPromote` / `memoryReject` / `memoryRetire`：确认候选（写入 `docs/knowledge/articles/memory/`）、驳回候选、或退役已确认记忆。

## Rules

- 写入前先读取相关记忆，避免重复和相互冲突的结论。
- 使用 topic / mention key 去重；同一事实不要反复追加。
- 需要人类裁决时使用 `flagDecision`，提供 2–5 个可直接选择的具体选项；不要只留下纯文本问题，也不要自行把未决事项写成已确认决策。
- 工作区记忆的写入是 workspace 维度：Feature 会话只能检索与回顾，不能确认/驳回/退役。
