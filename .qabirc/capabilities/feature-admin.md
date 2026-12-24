<!-- qabirc:generated capability-pack id=fabriq.feature-admin version=1 -->

# Capability Pack · Feature 管理与目标

## When to use

用户从工作区调研自然进入 Feature 创建、查找、更新或后续交付时使用。不要要求用户退出当前对话再重新开始。

## Tools

- `fabriq.listFeatures`：列出工作区的 Feature、阶段、优先级与关联仓库。
- `fabriq.getFeature`：读取目标 Feature 的 manifest、阶段和任务摘要。
- `fabriq.featureLayout`：读取目标 Feature 的目录与交付文件结构。
- `fabriq.createFeature`（仅 Workspace）：通过标准 FeatureService 创建目录、模板和 worktree。
- `fabriq.updateFeature`（仅 Workspace）：更新标题、目标、优先级、负责人、备注或 autoAdvance。
- `fabriq.checkFeatureGate`：解释当前不能推进到下一阶段的原因。
- `fabriq.getFeatureReadiness`：汇总 Gate、Review、Validation 的完成度。
- `fabriq.featureReview`：执行结构化代码审查并写 review artifact。
- `fabriq.prepareFeatureClose`：生成关闭前回流清单，不执行关闭。

## Rules

- 在 Workspace 会话操作已有 Feature 时必须传 `featureId`；在 Feature 会话可省略。
- 创建或更新 Feature 会修改 Workspace 维度，只能在 Workspace 会话执行；Feature 会话不能创建或改其他 Feature。
- 创建前先从当前调研提炼 name、title、objective、repos 和 priority。
- Feature 创建成功后，只做当前阶段的只读评估，不自动起草、建任务或推进：
  1. 读取 `deliveryHandoff` 和 `fabriq.featureLayout`，确认当前阶段、Feature 目标、关联仓库和可用知识。
  2. 结合仓库/CDR 现状与 `docs/requirements.yaml`，说明当前阶段要回答的问题、已知事实、未知项、建议调研和可能需要的工作。
  3. 明确给出一个建议的主操作，并停下等待用户确认。创建动作本身不代表授权生成文档或开始交付。
  4. 用户明确确认后，再按当前阶段契约生成草案；业务设计必须由用户在 Feature 工作台点击开始时才写入。技术设计先摸排与本次变更相关的入口和约束，再按影响范围检查数据、并发、兼容、回滚、测试或 Runtime；不相关的专题不必为凑清单而展开。
  5. 阶段门禁和建议只用于提示风险，不把建议自动解释为用户批准；阶段推进仍由用户显式操作。
- 未决取舍使用 `fabriq.flagDecision` 或 `memory/questions.md`；不要把待确认事项写进 `memory/decisions.md`。
- 开发实现前不得修改业务源码；实现代码只写当前 Feature 的 worktree。
