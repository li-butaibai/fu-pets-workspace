<!-- qabirc:generated capability-pack id=fabriq.settings version=1 -->

# Capability Pack · 工作区设置

## When to use

当用户表达应当长期生效的工作区偏好时加载，例如分支前缀用 `feature` 全称、命名格式带 Jira/雪球卡号、默认分支或工作区语言。把这类偏好落成确定性设置，而不是只记在记忆里。

## Tools

- `fabriq.settingsGet`：只读读取 `.qabirc/workspace.yaml` 的配置（名称、描述、默认分支、语言、feature 分支前缀、仓库拓扑）。
- `fabriq.settingsUpdate`：更新工作区配置字段（name / description / defaultBranch / locale / branchPrefix），只改传入的字段。

## Rules

- 更新前先用 `settingsGet` 读取现值，确认要改的字段。
- `branchPrefix` 仅接受小写字母、数字、连字符，可用 `/` 分段（如 `feat`、`feature/team`）；非法值会被拒绝，不要绕过校验。
- 记忆负责记住并召回用户的意图；设置负责让意图在之后新建的 Feature 上真正生效。用户纠正命名偏好时，先记下意图，再确认后更新对应设置。
- 写设置是 workspace 维度操作：Feature 会话只能读取，不能更新。
- `branchPrefix` 只影响之后新建的 Feature，不会重命名已存在的分支；已创建的分支需要单独的改名操作。
