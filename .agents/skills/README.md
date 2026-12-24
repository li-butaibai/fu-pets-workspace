# Qabirc Workspace Skills

此目录存放当前工作区共享的 Agent Skills。

- 标准入口：`.agents/skills/<skill-id>/SKILL.md`
- 版本、来源和 digest：`.agents/skills.lock.yaml`
- 安装或更新技能应通过 Qabirc Skills 市场；不要直接修改已安装技能的来源信息。
- `SKILL.md` 中的 `allowed-tools` 不会扩大 Qabirc 权限；工具调用仍受确认门和维度规则约束。
- Claude Code 兼容入口由 `.claude/skills/` 生成；它以 `.agents/skills/` 为唯一真源。
