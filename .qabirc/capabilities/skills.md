<!-- qabirc:generated capability-pack id=fabriq.skills version=1 -->

# Capability Pack · Skills 与交付方法

## When to use

当任务可能受益于团队安装的调研、设计、实现、验证、评审或关闭方法时，先查看当前会话启用的 Skills。

## Tools

- `fabriq.skillCatalog`：列出当前 workspace / Feature 可见的 skills、版本、路径、阶段和排除原因。
- `fabriq.skillRead`：按 catalog 中的精确名称读取完整 `SKILL.md` 和相对资源清单。

## Rules

- 先看 catalog，再决定是否读取完整技能；不要预加载所有技能正文。
- 技能与任务 description 匹配时，先读取完整 `SKILL.md` 再执行。
- 技能内相对路径以 `SKILL.md` 所在目录为根。
- `references/`、`scripts/`、`assets/` 按需读取，不要一次性全部加载。
- `allowed-tools` 不扩大 Qabirc 权限；写文件和执行命令仍受确认门与维度规则约束。
- Feature 私有 skill 优先于同名 workspace skill。
