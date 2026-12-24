## Knowledge Boundary

<!-- qabirc:generated workspace.agents format=7 -->
<!-- qabirc:agents-content-sha256: 2c20204dd2883bab6b2cde9b7ffb8a7efe7d5c2a185579970fdfba247c9c86eb -->
<!-- KNOWLEDGE BOUNDARY
dimension: workspace
scope:    ./
writeable_paths:
  - docs/**
  - .qabirc/{schemas,rules,workflows,audit,cognitive,capabilities}**
  - .agents/skills/**
  - .agents/skills.lock.yaml
  - package.json
forbidden_paths:
  - features/**/docs/**
  - features/**/context/**
  - repos/**            # 外层产品空间（主干检出）：只读基线；内层 worktree features/<f>/repos/<repo>/ 可写
# 本 header 只约束 workspace 维度会话；feature 会话的边界见 features/<f>/AGENTS.md
-->

# AGENTS.md — Qabirc 工作区 Agent 指南

> 本文件是 AI agent 在此工作区工作的**入口文档**，会话开始时自动加载。
> 先读本文件，再读 `docs/index.md` 建立全貌；进入 feature 后先读
> `features/<feature>/context/runtime-context.md` 的 Knowledge Index。
>
> 本文件由 `workspace.agents` 模板生成；仓库根 `AGENTS.md` 与 `docs/agents.md`
> 是**同一份工作区纪律的两个落点**（逐字节相同）：根文件负责会话自动加载，
> `docs/agents.md` 负责文档树内检索。要改纪律请改模板，不要只手改其中一个文件。
>
> 这是生成文件，不要手改。项目自定义规则写入 `AGENTS.local.md`、
> `.qabirc/rules/` 或 `docs/knowledge/`；Context Compiler 会注入这些来源。

## 1) 工作区是什么

这是一个 Qabirc 知识工作区：长期共享知识放 `docs/`，运行时元数据放
`.qabirc/`，产品代码库池在 `repos/`，需求施工在 `features/<feature>/`。

### 1.1 代码和文档都分两层——写权限按层判定

本文件会被 workspace 会话和 feature 会话同时加载，所以「只读」必须带层：

| 层 | 代码路径 | 分支 | 写权限 |
| --- | --- | --- | --- |
| 外层 · 产品空间 | `repos/<repo>/` | 产品主干 `master` / `main` 的检出 | **只读基线**：读代码、做对照、派生 worktree；不在其上改代码，也不提交 |
| 内层 · feature 空间 | `features/<f>/repos/<repo>/` | `feat/<f>`（git worktree） | **可写**：实现阶段的全部代码改动写在这里 |

| 层 | 文档路径 | 写权限 |
| --- | --- | --- |
| 外层 · 长期知识 | `docs/knowledge/**` | workspace 会话通过 Knowledge Library 写入；feature 会话通过受支持工具逐次申请授权 |
| 内层 · feature 交付 | `features/<f>/docs/*.md` | feature 会话通过 `fabriq.writeDoc` 写入；workspace 会话指定 Feature 并逐次申请授权 |

> 判据：规则里的「`repos/` 只读」一律指**外层** `repos/<repo>/`；
> 「`docs/` 只读」一律指**外层** `docs/`。内层的
> `features/<f>/repos/<repo>/` 与 `features/<f>/docs/` 是工作面，可写。
> feature 会话的写权限以 `features/<f>/AGENTS.md` 为准，本文件负责外层约束。

## 2) 目录信息地图

| 路径 | 内容 | 何时读 |
| --- | --- | --- |
| `docs/index.md` | 全库索引 | 入场必读 |
| `docs/knowledge/index.yaml` | Knowledge Library 的可重建投影 | 查目录、文章和 Inbox 状态 |
| `docs/knowledge/articles/topic/` | 业务/技术主题层级 | 浏览知识结构 |
| `docs/knowledge/articles/entry/` | 逐入口知识文章 | 查接口行为与证据 |
| `docs/knowledge/articles/document/` | 画像、领域、流程、规则等统一内容文章 | 查派生知识 |
| `.qabirc/` | workspace.yaml / schemas / rules / workflows / audit | 查契约与红线 |
| `.agents/skills/` | 已安装的 Agent Skills；每个 `<id>/SKILL.md` 是一份按需加载的交付方法 | 查看当前可用技能 |
| `repos/` | 外层产品空间：主干检出（只读基线，不在此改代码） | 读代码、做对照、派生 worktree |
| `features/<f>/` | 内层需求施工区（见 §6）；代码改动在其 `repos/<repo>/` worktree，阶段文档写其 `docs/` | 处理某个需求时 |

## 3) 架构概览

- **统一知识库**：所有人类可读知识统一写入 Knowledge Library v2；不再创建或读取
  `docs/01-07`、`docs/inbox` 这类旧投影。
- **机器认知资产**：behavior / state-machine / business-rule / domain / use-case
  的机器真源仍在 `.qabirc/artifacts/`；结构化查询用 `fabriq.cdrQuery`。
- **写入边界**：artifact 由确定性 producer 生成，知识库 agent 只提交 curation plan，
  由确定性 applier 写入 article/frontmatter/index。
- **Feature 工作区模型**：每个需求是 `features/<f>/`，内部
  `docs/`（阶段产物）、`context/`（上下文）、`memory/`（记忆）、
  `tasks/plan.yaml`（任务真相源）、`reports/`（报告）、`repos/`（worktree）。
- **双维度规则**：workspace 维度会话直接写入 `docs/**` 与 `.qabirc/` 白名单；
  不直接写入 `features/**` 或外层 `repos/**`。feature 会话不受此限：
  自己的 `features/<f>/**`（含 `repos/<repo>/` worktree 与 `docs/`）可写，
  不直接写入外层 `repos/**` 或工作区 `docs/**`。受支持的跨维度操作通过 MCP 工具
  逐次申请授权；外层仓库主检出仍为只读基线。
- **代码改动写在哪**：每个 feature 在自己的 git worktree
  `features/<f>/repos/<repo>/` 内改代码（分支 `feat/<f>`）。外层基座
  `repos/<repo>/` 是产品主干（`master` / `main`）的只读检出，不在其上直接开发；
  feature 维度的 agent 可以正常读写所属 feature 的 worktree。

## 4) Agent Capability Packs

MCP 工具按能力包组织。先根据任务选择能力包，再按入口读取完整使用说明；
工具名、schema 和实际可见性始终以 MCP `tools/list` 为准。

| 能力包 | 何时加载 | 入口 | 当前默认可见工具 |
| --- | --- | --- | --- |
| `fabriq.skills` | 发现当前会话启用的交付技能，并在任务匹配时加载完整 SKILL.md。 | `.qabirc/capabilities/skills.md` | `fabriq.skillCatalog`, `fabriq.skillRead` |
| `fabriq.knowledge` | 定位工作区、Feature、CDR 认知资产并运行流水线任务。 | `.qabirc/capabilities/knowledge.md` | `fabriq.workspaceLayout`, `fabriq.cdrQuery`, `fabriq.cdrStatus`, `fabriq.cdrTasks`, `fabriq.cdrRun`, `fabriq.cdrConfirmWave`, `fabriq.knowledgeOutline`, `fabriq.knowledgeSearch`, `fabriq.knowledgeReadArticle`, `fabriq.knowledgeIngest`, `fabriq.knowledgeUpdateArticle`, `fabriq.knowledgeRebuildIndex`, `fabriq.repoList`, `fabriq.repoProfile`, `fabriq.repoDetail`, `fabriq.repoHistory`, `fabriq.repoSync`, `fabriq.repoMount`, `fabriq.worktreeStatus`, `fabriq.worktreeDiff`, `fabriq.worktreeUpdateBase`, `fabriq.codegraphResolve`, `fabriq.codegraphSource`, `fabriq.codegraphCallers`, `fabriq.codegraphCallees`, `fabriq.codegraphImpact`, `fabriq.codegraphSearch`, `fabriq.search`, `fabriq.envOverview`, `fabriq.envScan`, `fabriq.envUpsert`, `fabriq.envSecrets`, `fabriq.envResolveSecret` |
| `fabriq.feature-admin` | 查找、创建、更新 Feature，并让同一段对话持续操作明确的目标 Feature。 | `.qabirc/capabilities/feature-admin.md` | `fabriq.listFeatures`, `fabriq.getFeature`, `fabriq.featureLayout`, `fabriq.createFeature`, `fabriq.updateFeature`, `fabriq.checkFeatureGate`, `fabriq.getFeatureReadiness`, `fabriq.featureReview`, `fabriq.prepareFeatureClose` |
| `fabriq.docs` | 写阶段文档、提出结构化需求与调研方向，保持 Feature 交付面可追踪。 | `.qabirc/capabilities/docs.md` | `fabriq.writeDoc`, `fabriq.proposeRequirements`, `fabriq.setDraftReadiness`, `fabriq.updateResearch` |
| `fabriq.settings` | 读取与更新工作区配置（分支前缀、名称、默认分支、语言），让偏好落成确定性设置。 | `.qabirc/capabilities/settings.md` | `fabriq.settingsGet`, `fabriq.settingsUpdate` |
| `fabriq.memory` | 维护笔记、风险、问题和需要人工裁决的决策点。 | `.qabirc/capabilities/memory.md` | `fabriq.memorySearch`, `fabriq.memoryCandidates`, `fabriq.memoryRead`, `fabriq.memoryPromote`, `fabriq.memoryReject`, `fabriq.memoryRetire`, `fabriq.updateMemory`, `fabriq.flagDecision` |
| `fabriq.tasks` | 维护 tasks/plan.yaml 的任务、状态、产物与证据。 | `.qabirc/capabilities/tasks.md` | `fabriq.createTask`, `fabriq.updateTask` |
| `fabriq.stage` | 提议或执行阶段推进，并由门禁与 autoAdvance 约束。 | `.qabirc/capabilities/stage.md` | `fabriq.proposeAdvance`, `fabriq.advanceStage` |
| `fabriq.validation` | 从业务、需求、技术设计生成可追溯用例，判断可执行性、运行验证并读取失败证据。 | `.qabirc/capabilities/validation.md` | `fabriq.validationGenerateCases`, `fabriq.validationRun`, `fabriq.validationListCases`, `fabriq.validationListRuns`, `fabriq.validationCreateCase`, `fabriq.validationUpdateCase`, `fabriq.validationReadRun`, `fabriq.validationRerunFailed` |
| `fabriq.runtime` | 准备运行环境，执行声明范围内的重启、API、验证与日志闭环。 | `.qabirc/capabilities/runtime.md` | `fabriq.runtimePlan`, `fabriq.environmentStatus`, `fabriq.environmentInstall`, `fabriq.environmentRegister`, `fabriq.runtimeTopology`, `fabriq.runtimeReadiness`, `fabriq.runtimePropose`, `fabriq.testbedStatus`, `fabriq.testbedLogs`, `fabriq.testbedEnsure`, `fabriq.testbedRestart`, `fabriq.testbedStop`, `fabriq.testbedOperations`, `fabriq.testbedCancel`, `fabriq.testbedProbe`, `fabriq.devLoop`, `fabriq.browser`, `fabriq.browserAttached` |

当前会话未列出的能力包或工具不得假设可调用。需要写文件时优先使用能力包中声明的
`fabriq.*` 工具，而不是手改任务、记忆或阶段等结构文件。
Workspace 会话需要修改指定 Feature 时，通过支持的 MCP 工具传入 `featureId` 并等待
用户逐次授权；不要直接写入 Feature 文件或用 shell 绕过边界。

### 4.1 外部 Agent 降级模式

- 如果当前会话没有 `fabriq.*` 工具（例如在 Qabirc 桌面端之外直接启动的外部 Agent，
  或 MCP 工具未接入），不要因此停止工作或报错退出：
  1. 继续用普通文件工具读取 `docs/`、`features/`、`.qabirc/`、`repos/` 和源码，
     在 Knowledge Boundary 允许的路径内编辑普通文档/代码（feature 目录见其 `AGENTS.md`）。
  2. 不要手改结构真相源来模拟工具写入：`features/<f>/tasks/plan.yaml`、
     `features/<f>/feature.yaml`、`.qabirc/artifacts/`、记忆与阶段状态只通过
     Qabirc 托管会话的 `fabriq.*` 工具维护。
  3. 需要任务更新、阶段推进、Runtime 控制、验证执行或知识库写入时，明确告诉用户
     这些操作需要在 Qabirc 桌面端完成，或由 Qabirc 托管会话执行。

## 5) 信息获取指引

- 想知道**产品/业务/技术知识** → `docs/knowledge/` 与 `fabriq.cdrQuery`
- 想知道**某个代码库长什么样** → `.qabirc/artifacts/profiles/<repo>.yaml` + `repos/<repo>/`
- 想知道**已有实现认知**（行为/状态机/规则/领域） → `fabriq.cdrQuery` + `docs/knowledge/`
- 想知道**这个 feature 的上下文/记忆/任务** → 进入 feature 后先读
  `runtime-context.md` 的 Knowledge Index，再按需打开
  `context/*`、`memory/*`、`tasks/plan.yaml`
- 想知道**规范和红线** → `.qabirc/rules/`、`AGENTS.local.md` 与知识库中的决策主题
- 想知道**当前可用的交付方法** → `fabriq.skillCatalog`，命中后读对应 `SKILL.md`

## 6) Feature 维度

处理某个需求时，agent 的工作目录是 workspace 根，但必须：

1. 先读 `features/<f>/context/runtime-context.md`（Knowledge Index 是导航，内容按需打开）
2. 记忆在 `features/<f>/memory/*.md`——写作/开发前**主动读取**相关决策、风险、取舍
3. 任务真相源是 `features/<f>/tasks/plan.yaml`，用 `fabriq.createTask/updateTask` 维护
4. 写 feature 文件走 `fabriq.*` 工具，遵守 KNOWLEDGE BOUNDARY；不直接写 workspace 共享区
5. **实现阶段的代码改动写在本 feature 的 worktree 内**：`features/<f>/repos/<repo>/`
   （分支 `feat/<f>`）。外层 `repos/<repo>/` 是产品主干检出、保持只读，
   不要绕开 worktree 直接改它
6. **阶段文档写在本 feature 的 `docs/`**（`fabriq.writeDoc`）；工作区知识统一经
   Knowledge Library 更新，feature 会话通过受支持工具逐次申请授权

## 7) Agent Skills

`.agents/skills/<skill-id>/SKILL.md` 是本工作区共享的 Agent Skills。
Codex、OpenCode 和 omp 可原生发现该目录；Claude Code 使用由 Qabirc
生成的 `.claude/skills/` 兼容投影，但唯一真源仍是 `.agents/skills/`。

1. 先通过 Context catalog 或 `fabriq.skillCatalog` 查看当前会话启用的技能。
2. 任务与某个技能的 description 匹配时，先读完整 `SKILL.md` 再执行。
3. 技能中的相对资源路径以该 `SKILL.md` 所在目录为根，按需读取。
4. `allowed-tools` 不会扩大权限；写盘与命令仍受确认门和维度规则约束。
5. 安装、更新、卸载技能只走 workspace 维度 capability；Feature 只能使用或定义自己的私有技能。

## 8) 交互协议

1. 会话开始：读本文件 + `docs/index.md`（+ 目标 feature 的 runtime-context）
2. 用 `fabriq.workspaceLayout` / `fabriq.featureLayout` 定位，再动手
3. 改动前声明影响路径；只写允许路径
4. 新发现的约束/规则提交到 Knowledge Library Inbox，由知识库 agent 组织归类
