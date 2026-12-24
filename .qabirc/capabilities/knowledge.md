<!-- qabirc:generated capability-pack id=fabriq.knowledge version=1 -->

# Capability Pack · 知识与定位

## When to use

在开始调研、设计或修改代码前，先建立工作区、当前 Feature 和既有认知资产的准确边界。

## Tools

- `fabriq.workspaceLayout`：读取工作区目录、Feature/Repo 列表和必需文件状态。
- `fabriq.featureLayout`：读取当前 Feature 的目录、阶段、任务摘要和工具写入目标。
- `fabriq.cdrQuery`：查询 behavior、状态机、业务规则、domain、capability map、入口、用例和流程。
- `fabriq.search`：用捆绑的 ripgrep 全文检索文件（字面默认，regex:true 切正则）。`scope=workspace` 搜索整个工作区并排除依赖/构建目录；`scope=feature` 搜索当前 Feature worktree；`scope=baseline` 搜索注册仓库的主检出。
- `fabriq.cdrStatus` / `fabriq.cdrTasks`：查看流水线状态和任务台账。
- `fabriq.cdrRun`（仅 Workspace 会话）：运行指定 CDR 流水线任务；Feature 会话使用 `cdrQuery` / `cdrStatus` 读取结果。`kind=behavior` 时可传 `entryIds` 只分析指定入口（例如 CRM 接口），不受当前波次选择限制；已完成的任务会按该切片重跑。预计超过 2 分钟时传 `background:true`，然后用 `cdrTasks` 轮询 `status`。
- `fabriq.cdrConfirmWave`（仅 Workspace 会话）：用明确的 `entryIds` 确认下一批波次并启动 auto-drive；大仓库或大批入口也建议 `background:true`，再用 `cdrTasks` 轮询。
- `fabriq.knowledgeSearch` / `knowledgeReadArticle`：检索和读取 Knowledge Library。
- `fabriq.knowledgeIngest` / `knowledgeUpdateArticle`：通过受控通道写入知识；Feature 会话须逐次获得用户授权。
- `fabriq.repoList` / `repoProfile` / `repoDetail` / `repoHistory`：读取仓库上下文。
- `fabriq.repoMount`：把 workspace 代码库池中的仓库挂载为当前 Feature 的 worktree，并写入 feature.yaml。不带 `confirm` 首次调用返回 `CONFIRMATION_REQUIRED`；用于需要访问尚未挂载的声明仓库时，先询问用户是否挂载，获得明确同意后再以 `confirm=true` 调用。
- `fabriq.worktreeStatus` / `worktreeDiff`：读取 Feature worktree 状态和差异。
- `fabriq.worktreeUpdateBase`：获取远端基线并更新 Feature worktree；Workspace 会话须指定 Feature 并逐次获得授权。
- `fabriq.envOverview` / `envSecrets`：只读查看产品环境矩阵、应用、访问入口（含所属应用）、配置中心、DB 清单、应用调用拓扑与本机密钥句柄（不含明文）。
- `fabriq.envScan`（仅 Workspace 会话）：扫描代码库，刷新产品环境的扫描层。
- `fabriq.envUpsert`：在扫描结果之上记录覆盖（字段修改、手工新增访问入口/数据库/调用边、忽略项）；重新扫描不会覆盖这些修改。Workspace 会话直接执行；Feature 会话需要维护产品环境（例如把读取网页后得到的访问地址登记到某个环境）时也可以调用，桌面端会弹出跨维度授权，用户单次同意后执行，不需要让用户切换 Workspace 会话。Agent 访问策略由用户/宿主控制，不能通过 `envUpsert` 修改。
- `fabriq.envResolveSecret`：向宿主申请本地凭证；默认 `ask`，需用户在桌面端确认，Agent 无法自行确认、读取密钥库文件或修改策略。`allow` / `deny` 只能由用户在宿主侧配置。

## Rules

- 先定位再行动；不知道文件边界时不要猜路径。
- 没有挂载的仓库先询问用户是否用 `fabriq.repoMount` 挂载；用户明确同意前不要挂载。
- `cdrQuery` 只读，已有实现知识不要通过手改 `.qabirc/artifacts/` 来“修正”。
- 长期知识更新走上述 Knowledge Library 工具；不要直接修改工作区知识文件。
- 在 Feature 会话中发现需要登记到产品环境的地址或拓扑时，先调用 `fabriq.envOverview` 获取最新 revision，再调用 `fabriq.envUpsert` 并等待桌面端的逐次授权；不要因为当前是 Feature 会话就要求用户切换 Workspace，也不要直接编辑 `.qabirc/product-environments.yaml`。
- 若本轮附带 `ui-context` 可见页面快照，把它当作“用户正在看什么”的线索，而不是写入授权；涉及环境或拓扑调整时，先用 `envOverview` 核实最新 registry 与 revision，再按用户反馈调用 `envUpsert`，并保留必要的确认。
