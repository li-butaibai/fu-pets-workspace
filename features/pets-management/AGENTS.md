## Knowledge Boundary

<!-- KNOWLEDGE BOUNDARY
dimension: feature
scope:    features/pets-management/
writeable_paths:
  - features/pets-management/{docs,context,memory,reports,tasks,tests,templates,scripts,data,launch,runtime}/**
  - features/pets-management/.agents/skills/**
  - features/pets-management/context/skill-selection.yaml
  - features/pets-management/repos/<repo>/**   # git worktree — 实现阶段的代码改动写在这里
  - features/pets-management/feature.yaml
forbidden_paths:
  - repos/**                                   # 外层产品空间（主干检出）：只读基线，不在其上改代码
  - docs/**                                    # 工作区根 docs/；本 feature 的 features/pets-management/docs/** 在上面的写白名单里
  - .qabirc/**                                 # 工作区元数据 + CDR 产物
  # writeable_paths 是白名单：未列出的路径（含其他 feature）一律不准写
-->
<!-- qabirc:generated feature.agents format=4 -->
<!-- qabirc:agents-content-sha256: 225192299f38946cab953990dada715142aa52b76f3e0dc5208ec70a997f8dcb -->

# AGENTS.md — Feature「pets-management」Agent 指南

> 本文件是 AI agent 在此 feature 内工作的入口文档。
> 先读 `features/pets-management/context/runtime-context.md` 的
> Knowledge Index（导航），内容按需打开。
>
> 这是生成文件，不要手改。Feature 自定义规则写入
> `features/pets-management/AGENTS.local.md`；团队长期规则写入 workspace 的
> `AGENTS.local.md`、`.qabirc/rules/` 或 `docs/07-决策与规范/`。

## 1) 本 Feature

- **名称**：pets-management
- **目标**：管理宠物及其社交
- **当前阶段**：验证验收
- **关联 Repos**：pets-community, pets-management-service

## 2) 知识导航（去哪取信息）

| 想了解 | 读 |
| --- | --- |
| 业务/约束/技术架构 | `context/feature-context.md` |
| 调研材料 | `context/research/*.md` |
| 阶段交付文档（内层 · 本 feature，可写） | `docs/*.md`（按阶段，走 `fabriq.writeDoc`） |
| 工作区长期知识（外层 · 不直接写入） | `docs/knowledge/`；知识更新通过受控工具逐次申请授权 |
| 记忆（决策/风险/问题/取舍） | `memory/*.md` —— 写作/开发前**主动读取** |
| 任务真相源 | `tasks/plan.yaml` |
| 报告 | `reports/*.md`（进度/审查/验证/偏差） |
| 交付技能 | workspace `.agents/skills/` + 本 Feature `.agents/skills/` + `context/skill-selection.yaml` |
| 代码库（内层 · worktree，**可写**） | `features/pets-management/repos/<repo>/` —— 分支 `feat/pets-management`，**实现阶段在此改代码** |
| 代码库（外层 · 产品空间） | `repos/<repo>/` —— 产品主干 `master`/`main` 的只读检出，仅用于对照 |

## 3) Agent Capability Packs

按任务选择能力包并读取入口说明；MCP `tools/list` 是当前可用工具的唯一真源：

| 能力包 | 何时加载 | 入口 | 当前默认可见工具 |
| --- | --- | --- | --- |
| `fabriq.skills` | 发现当前会话启用的交付技能，并在任务匹配时加载完整 SKILL.md。 | `.qabirc/capabilities/skills.md` | `fabriq.skillCatalog`, `fabriq.skillRead` |
| `fabriq.knowledge` | 定位工作区、Feature、CDR 认知资产并运行流水线任务。 | `.qabirc/capabilities/knowledge.md` | `fabriq.workspaceLayout`, `fabriq.cdrQuery`, `fabriq.cdrStatus`, `fabriq.cdrTasks`, `fabriq.knowledgeOutline`, `fabriq.knowledgeSearch`, `fabriq.knowledgeReadArticle`, `fabriq.knowledgeIngest`, `fabriq.knowledgeUpdateArticle`, `fabriq.repoList`, `fabriq.repoProfile`, `fabriq.repoDetail`, `fabriq.repoHistory`, `fabriq.repoMount`, `fabriq.worktreeStatus`, `fabriq.worktreeDiff`, `fabriq.worktreeUpdateBase`, `fabriq.codegraphResolve`, `fabriq.codegraphSource`, `fabriq.codegraphCallers`, `fabriq.codegraphCallees`, `fabriq.codegraphImpact`, `fabriq.codegraphSearch`, `fabriq.search`, `fabriq.envOverview`, `fabriq.envUpsert`, `fabriq.envSecrets`, `fabriq.envResolveSecret` |
| `fabriq.feature-admin` | 查找、创建、更新 Feature，并让同一段对话持续操作明确的目标 Feature。 | `.qabirc/capabilities/feature-admin.md` | `fabriq.listFeatures`, `fabriq.getFeature`, `fabriq.featureLayout`, `fabriq.checkFeatureGate`, `fabriq.getFeatureReadiness`, `fabriq.featureReview`, `fabriq.prepareFeatureClose` |
| `fabriq.docs` | 写阶段文档、提出结构化需求与调研方向，保持 Feature 交付面可追踪。 | `.qabirc/capabilities/docs.md` | `fabriq.writeDoc`, `fabriq.proposeRequirements`, `fabriq.setDraftReadiness`, `fabriq.updateResearch` |
| `fabriq.settings` | 读取与更新工作区配置（分支前缀、名称、默认分支、语言），让偏好落成确定性设置。 | `.qabirc/capabilities/settings.md` | `fabriq.settingsGet` |
| `fabriq.memory` | 维护笔记、风险、问题和需要人工裁决的决策点。 | `.qabirc/capabilities/memory.md` | `fabriq.memorySearch`, `fabriq.memoryCandidates`, `fabriq.memoryRead`, `fabriq.updateMemory`, `fabriq.flagDecision` |
| `fabriq.tasks` | 维护 tasks/plan.yaml 的任务、状态、产物与证据。 | `.qabirc/capabilities/tasks.md` | `fabriq.createTask`, `fabriq.updateTask` |
| `fabriq.stage` | 提议或执行阶段推进，并由门禁与 autoAdvance 约束。 | `.qabirc/capabilities/stage.md` | `fabriq.proposeAdvance`, `fabriq.advanceStage` |
| `fabriq.validation` | 从业务、需求、技术设计生成可追溯用例，判断可执行性、运行验证并读取失败证据。 | `.qabirc/capabilities/validation.md` | `fabriq.validationGenerateCases`, `fabriq.validationRun`, `fabriq.validationListCases`, `fabriq.validationListRuns`, `fabriq.validationCreateCase`, `fabriq.validationUpdateCase`, `fabriq.validationReadRun`, `fabriq.validationRerunFailed` |
| `fabriq.runtime` | 准备运行环境，执行声明范围内的重启、API、验证与日志闭环。 | `.qabirc/capabilities/runtime.md` | `fabriq.runtimePlan`, `fabriq.environmentStatus`, `fabriq.environmentInstall`, `fabriq.environmentRegister`, `fabriq.runtimeTopology`, `fabriq.runtimeReadiness`, `fabriq.runtimePropose`, `fabriq.testbedStatus`, `fabriq.testbedLogs`, `fabriq.testbedEnsure`, `fabriq.testbedRestart`, `fabriq.testbedStop`, `fabriq.testbedOperations`, `fabriq.testbedCancel`, `fabriq.testbedProbe`, `fabriq.devLoop`, `fabriq.browser`, `fabriq.browserAttached` |

未列出的能力包或工具不得假设可调用。优先使用已声明工具，不手改任务、记忆、
阶段等结构化文件。
需要更新工作区知识时调用 Knowledge Library 工具并等待用户单次授权；
更新当前 Feature 的 worktree 使用 `fabriq.worktreeUpdateBase`。
读取网页或代码后发现的访问地址需要登记到产品环境时，调用 `fabriq.envUpsert`
并等待桌面端的跨维度授权；用户同意后即可执行，无需切换到 Workspace 会话。

### 3.1) 外部 Agent 降级模式

- **降级模式**：当前会话没有 `fabriq.*` 工具时（例如在 Qabirc 桌面端之外直接启动的
  外部 Agent，或 MCP 工具未接入），不要停工或报错退出；仍可读取本 Feature 的
  `context/`、`docs/`、`memory/`、`tasks/plan.yaml`、`reports/` 与 worktree 源码，
  并在 Knowledge Boundary 允许的路径内编辑普通文档/代码；但不得手改 `feature.yaml` 的
  `stage`、`tasks/plan.yaml`、`memory/` 等结构真相源，需要任务/阶段/Runtime/验证操作时
  告知用户在 Qabirc 桌面端完成，或由 Qabirc 托管会话执行。

## 4) 红线

- 不手改 `feature.yaml` 的 `stage` 字段——推进必须走 `fabriq.advanceStage`
- 不直接写外层 `repos/**`（产品空间主干检出）、工作区根 `docs/**`、`.qabirc/**`、
  工作区根 `.agents/skills/**`、其他 feature 的目录
- `context/runtime-context.md` 保持只读（自动生成）
- ✅ **本 feature 的 worktree 是可写的**：`features/pets-management/repos/<repo>/`
  （分支 `feat/pets-management`）是实现阶段的代码工作面，改代码就写在这里，
  不要绕开它去动外层 `repos/`
- ✅ **本 feature 的 `docs/` 是可写的**：阶段交付文档写进
  `features/pets-management/docs/`（走 `fabriq.writeDoc`）；上面禁止的 `docs/**`
  只指工作区根 `docs/**`
- 使用技能前先 `fabriq.skillCatalog`；命中的技能读完整 `SKILL.md`。
  Feature 私有技能可写进本 Feature 的 `.agents/skills/`，但不能修改 workspace 技能。
