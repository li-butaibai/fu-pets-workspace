<!-- qabirc:generated capability-pack id=fabriq.tasks version=1 -->

# Capability Pack · 任务台账

## When to use

需要拆解工作、创建任务、更新执行状态、记录产物/证据或维护 acceptance criteria 时加载。

## Tools

- `fabriq.createTask`：在指定 stage 创建任务。
- `fabriq.updateTask`：更新状态、finding、outputs、evidence、子任务和验收信息。

## Rules

- `tasks/plan.yaml` 是任务唯一真源，不要手工编辑。
- `done` 必须对应真实产物或证据；没有交付物时使用 `skipped` 并填写 `skipReason`。
- 使用 `addOutput` 和 `addEvidenceRef` 记录可追踪结果，而不是只写一段总结。
- 默认只创建当前阶段任务；不要提前预填后续阶段任务。后续阶段任务在进入该阶段后再生成。
