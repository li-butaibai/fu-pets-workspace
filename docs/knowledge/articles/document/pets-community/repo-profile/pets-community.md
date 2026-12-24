---
schema_version: 2
id: document:pets-community:repo-profile:pets-community
kind: document
document_type: repo-profile
title: pets-community · 代码库画像
repo: pets-community
source_id: pets-community
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:55:57.432Z'
  source_revision: 95c867c63f4ab01ac9dee9659e4f02168be9018d03ae0c6dbae4a32d52313bb7
  source_files:
    - path: .qabirc/artifacts/profiles/pets-community.yaml
      symbols: []
  evidence_refs:
    - repo-profile:pets-community
curation:
  status: curated
  primary_topic_id: topic:pets-community-platform-map
  related_topic_ids: []
  checked_at: '2026-12-24T06:43:22.995Z'
---

# pets-community · 代码库画像

## 01 · 系统概览

### 定位

面向前端工程师与 AI coding agent 的工程起点：它拥有前端展示层、路由权限、状态管理、HTTP 客户端封装与 MSW Mock，并提供测试、Lint、类型检查与 Docker 容器化交付。它不拥有服务端业务逻辑、数据持久化与数据库，后端由 pets-management-service（8080）提供，前端仅通过 VITE_API_BASE_URL 调用其 API。

### 系统结构与边界

**系统结构**：src（7 HTTP）。

## 02 · 架构与工程地图

### 架构结论

架构形态：`monolith`（🔍 已推断，来自模块 / 依赖结构）。

单页应用：视图层（src/views 与 src/components）依赖 Vue Router 路由与权限守卫、Pinia 全局状态，经 src/api 客户端函数与 src/utils/http 的 Axios 封装（重试、取消、401 刷新）访问后端，开发与测试阶段可由 MSW 在浏览器侧拦截 Mock。依赖方向为视图、路由与状态、store、api 客户端、axios 与 Mock，与后端通过 HTTP 异步通信，无服务端渲染或消息队列。

### 模块结论

构建单元为 `docker`、`docs`、`e2e`、`public`、`src`、`types`。模块内部文件、符号、分层和依赖边属于机器明细，请在代码库详情页查看。

### 技术栈结论

**核心框架**：Vue ^3.5.48、Vite ^8.4.5、TypeScript ^6.0.3、Pinia ^4.1.1、Vue Router ^5.7.6、Element Plus ^2.14.10、Axios ^1.23.0、MSW ^3.0.13、Zod ^3.25.76。

### 运行与环境结论

**运行结论**：需要 node、npm；运行命令由构建清单推导，数据组件包括 未识别。

| 可启动服务 | 启动命令 | 端口 | 依赖组件 |
|---|---|---|---|
| `app` | `npm run dev` | - | - |

### 横切关注点

- **authorization**：Vue Router 前端静态权限与路由守卫，未登录访问受保护页会被拦截；证据：src/router/guards.ts (setupRouterGuards)
- **auth**：登录令牌管理，401 时自动刷新 access token；证据：src/stores/auth.ts (refreshAccessToken), src/utils/http/refresh.ts (Unauthori...
- **exception_handling**：Axios 请求重试、取消与 401 刷新统一封装；证据：src/utils/http/index.ts, src/utils/http/cancel.ts, src/utils/http/retry.ts
- **validation**：Zod schema 与 VeeValidate 表单校验；证据：依赖 @vee-validate/zod 与 vee-validate
- **observability**：前端错误监控插件；证据：src/plugins/monitor.ts (setupErrorMonitoring)

### CI/CD 与交付推断（AI）

仓库具备完整的本地质量门禁（typecheck、lint、stylelint、test:unit、test:e2e）与 Dockerfile 容器化，但未检测到任何 CI 流水线配置，质量门禁与镜像构建未自动化。

- 流水线阶段：`build`、`typecheck`、`lint`、`unit-test`、`e2e-test`、`docker-image`
- 产物：`static-dist`、`docker-image`
- 缺失阶段：ci-pipeline；automated-deploy
- 置信度：inference

### 分支与协作策略（AI 推断）

- 模式：unknown
- 说明：仅观察到默认分支 main 与 2 次提交，无 tag、合并或 CI 证据，无法可靠推断协作模型；画像推荐的 gi...
- 证据：默认分支 main；提交 2 次（2026-12-24）；无 tag/合并记录；无 CI 配置
- 置信度：unknown

## 03 · 业务领域地图

> 这里只保留领域职责结论与行为覆盖。核心对象、状态流转、补偿策略在未建模前仍是未知，不把“域存在”扩大成“边界已确认”。

| 领域 | 结论 | 覆盖率 |
|---|---|---|
| **认证与用户画像** | 提供登录、令牌刷新与当前用户画像获取的前端能力。 | 2/2 |
| **条目管理** | 提供条目列表与增删改查的前端界面与 API 客户端调用。 | 4/4 |

## 04 · 核心业务流程

> ⚠️ 只有 7/12 个入口（58%）完成行为分析，以下链路**只反映已分析部分**；未分析入口的调用顺序、事务边界与失败路径尚未确认。

### 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

> 触发者：平台用户（未登录访客） · 业务域：`auth`

用户希望访问宠物社区的受保护功能（如个人画像、条目管理）时，通过登录界面提交账号密码完成身份认证。

**步骤结论**：1. 用户输入账号与密码，前端将其组装为登录凭证负载；2. 经统一 HTTP 封装以 POST /auth/login 发送到后端，请求基址由 VITE_API_BASE_URL 按环境注入；3. 后端校验账号与密码，成功时返回 code 为 0 及访问令牌与刷新令牌，失败时返回非 0 业务码；4. 前端将访问令牌与刷新令牌同时写入本地缓存，认证状态置为已登录；5. 应用标记已登录，后续受保护请求自动携带访问令牌，用户可访问受保护页面。

**影响结论**：数据写入：`TOKEN_KEY` set · `REFRESH_TOKEN_KEY` set；状态变化：`用户登录会话` 未登录 → 已登录；外部调用：`request`（http）。

**失败路径**：后端返回体 code 不为 0 时，统一请求封装抛出 AppHttpError 并通过反馈组件提示错误信息；网络异常或超时（默认 15000 毫秒）时归一化为 AppHttpError 并提示，不写入令牌；回滚/补偿：登录失败时不写入令牌，认证状态保持未登录。

> 证据：[^ref-1] [^ref-2] [^ref-3]

### 已登录用户提交某一条目的更新内容后，该条目的存储内容被整体替换，并返回更新后的条目

> 触发者：已登录用户（社区成员） · 业务域：`item`

社区用户需要修改某条已有条目的名称或描述信息时使用此能力

**步骤结论**：1. 以条目标识（id）定位需要修改的那一条条目；2. 提交新的名称（必填）与描述（可选），作为该条目最新的可编辑内容；3. 鉴权通过后，后端整体替换该条目的可编辑内容并返回更新后的条目；4. 前端以返回的条目刷新界面，展示最新的名称与描述。

**影响结论**：状态变化：`Item` 更新前的条目内容 → 更新后的条目内容；外部调用：`request（前端 HTTP 封装）`（http-client）。

**失败路径**：AppHttpError：后端返回业务码 code 不为 0 或发生网络异常时统一抛出，并由提示组件反馈错误信息；回滚/补偿：前端无显式回滚；更新失败时请求被拒绝、不落地局部变更，条目内容的最终一致性由后端保证。

> 证据：[^ref-4] [^ref-3] [^ref-5]

### 成员提交条目信息后，前端调用条目创建接口，成功后返回新建的条目

> 触发者：已认证成员（前端应用用户） · 业务域：`item`

成员在条目管理界面新增一条条目时使用本能力，用于把填写的条目信息提交给后端并取得新建条目。

**步骤结论**：1. 前端调用方将条目数据（ItemPayload）作为创建请求的请求体提交；2. 请求经由统一 HTTP 封装以 POST 方式发送到 /items 接口，并处理令牌、重试与 401 刷新；3. 请求成功后返回新建的 Item 对象，供界面展示。

**影响结论**：状态变化：`Item` 未创建 → 已创建；外部调用：`request（前端 HTTP 封装）`（http）。

**失败路径**：回滚/补偿：无本地回滚；失败由统一 HTTP 封装处理（重试、取消、401 令牌刷新），异常向上抛给调用方。

> 证据：[^ref-6] [^ref-7]

### 已登录用户删除指定条目，目标条目从条目列表中移除

> 触发者：已登录用户 · 业务域：`item`

用户在条目管理界面清理不再需要的条目，使其从列表中移除

**步骤结论**：1. 用户在条目管理界面选择目标条目并确认删除；2. 前端按条目 id 向后端发送 DELETE 请求，统一 HTTP 封装附带鉴权、重试、取消与 401 刷新语义；3. 后端处理删除并返回空响应体，前端据结果将条目从列表中移除。

**影响结论**：状态变化：`Item` 存在 → 已删除；外部调用：`request`（http）。

**失败路径**：回滚/补偿：前端不执行业务回滚；请求失败由统一 HTTP 封装（重试、取消、401 刷新）与调用方错误提示处理。

> 证据：[^ref-8]

### 前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值

> 触发者：平台前端应用（本地缓存读取模块） · 业务域：`storage` `auth`

应用需要读取此前持久化的本地数据（如登录令牌、用户偏好）时使用；条目过期或数据损坏时自动清理并返回空，保证调用方只拿到有效数据。

**步骤结论**：1. 以规范化后的 key 从底层本地存储取出原始值；若该 key 不存在，直接视为未命中并返回空；2. 将原始值解析为带过期时间的信封，检查其过期时间；若已过期或解析失败，则清除该条目并返回空；3. 对未过期条目返回信封内的业务值，供调用方继续后续业务（如判断登录态、读取用户偏好）。

**影响结论**：数据写入：`本地存储条目（以 buildKey(key) 定位）` remove。

**失败路径**：底层存储无对应条目（getItem 返回 null）时返回 null，不做清除；信封解析失败（JSON.parse 抛错）时移除该条目并返回 null；回滚/补偿：无回滚语义；失败与过期路径统一清除条目并返回空值。

> 证据：[^ref-9]

### 已认证成员按分页条件查询条目列表，后端返回分页的条目集合供界面展示

> 触发者：已认证成员（前端应用用户） · 业务域：`item`

成员在条目管理界面浏览或检索条目列表时使用本能力，用于把分页查询条件提交给后端并取得分页条目数据。

**步骤结论**：1. 前端调用方将分页查询参数（PageParams）作为列表查询请求的查询条件提交；2. 请求经由统一 HTTP 封装以 GET 方式发送到 /items 接口，并处理令牌、重试、取消与 401 刷新；3. 请求成功后返回分页条目集合（PageResult<Item>），供界面展示。

**影响结论**：外部调用：`request（前端 HTTP 封装）`（http）。

**失败路径**：回滚/补偿：无本地回滚；失败由统一 HTTP 封装处理（重试、取消、401 令牌刷新），异常向上抛给调用方。

> 证据：[^ref-10] [^ref-11]

## 05 · 业务规则与数据模型

### 业务规则库

> 共 21 条显式规则（约束 8 · 权限 5 · 不变量 3 · 补偿 3 · 时序 / SLA 2）。全部来自静态阅读，**未经运行验证**。

- **约束**：画像查询以当前登录会话对应的用户为对象，前端不传入任意用户标识，返回的是登录者本人的画像（来源 `auth-fetch-profile`；[^ref-12]）
- **约束**：画像请求必须经统一 HTTP 封装发起，以保留访问令牌携带、取消与 401 自动刷新语义（来源 `auth-fetch-profile`；[^ref-12]）
- **约束**：登录凭证经统一 HTTP 封装以 POST /auth/login 提交；后端返回体 code 不为 0 视为登录失败，前端提示错误且不进入已登录状态（来源 `auth-login`；[^ref-13]）
- **不变量**：登录成功后 accessToken 与 refreshToken 必须同时写入本地缓存，认证状态以 accessToken 是否非空为准（来源 `auth-login`；[^ref-13]）
- **权限**：本地已存在访问令牌时，请求拦截器自动为请求附加 Authorization: Bearer <accessToken> 头，用于后续受保护接口的身份携带（来源 `auth-login`；[^ref-13]）
- **时序 / SLA**：登录请求默认超时为 VITE_API_TIMEOUT（缺省 15000 毫秒），并受统一重试与指数退避策略约束（来源 `auth-login`；[^ref-13]）
- **补偿**：登录失败（业务码非 0、网络异常或请求取消）时不持久化任何令牌，保持未登录状态（来源 `auth-login`；[^ref-13]）
- **约束**：创建条目以 POST /items 提交 ItemPayload 请求体，返回类型为 Item；业务校验与持久化均由后端完成，前端入口不改变提交数据（来源 `item-create-item`；[^ref-14]）

> 另有 13 条未展开（完整规则随行为产物保存在 `.qabirc/artifacts/behavior/`）。

### 数据模型

> 数据模型扫描已完成，但当前没有从 DDL、migration、ORM 模型、Mapper XML 或 SQLAlchemy 声明中确认实体。

> 扫描来源：未命中支持来源。
> 这表示“扫描范围未发现”，不等价于系统没有数据模型。

## 06 · 质量、风险与验证

### 工程护栏（必须遵守）

- 不要手改 public/mockServiceWorker.js，它是 MSW 生成的产物；Mock 行为改在 src/mocks/handlers.ts，避免生成文件被覆盖时丢失改动。
- 前端 HTTP 调用统一走 src/api 导出的函数与 src/utils/http 的 Axios 封装，不要绕过封装直接实例化 axios 调用后端，否则丢失重试、取消与 401 刷新语义。
- 受保护页面的鉴权由 src/router/guards.ts 统一处理，不要在各组件内自行判断登录态，避免权限逻辑分散。

### 质量结论

- **可验证性**：测试文件 4/44（9%）；测试命令来自清单但未执行；行为覆盖 7/12。
- **missing-ci**：未检测到任何 CI 配置（无 .github/workflows、.gitlab-ci.yml、Jenkinsfile），typecheck、lint 与测试只能本地执行，无法在合并前强制质量门禁。
- **security**：README 快速开始中写死演示账号 admin / 123456，若模板直接上线而未替换默认凭证，存在默认口令风险。
- **churn**：public/mockServiceWorker.js 为生成产物却出现在提交热点，手改会导致与 MSW 配置漂移。

## 07 · 认知缺口与演进计划

- **入口覆盖**：7/12 已建模，其余流程、事务和失败路径仍未知。
- **missing-contract**：前端调用的后端 API 契约未在仓库声明（无 openapi、proto、graphql），实际接口路径与请求响应字段需对照 pets-management-service 后端入口核对。
- **missing-git-history**：提交历史仅 2 次且无 tag、合并记录，无法确认真实的分支协作与发布模型，需从团队流程或后续 CI 证据确认。
- **unverified-runtime**：单元与 E2E 测试从未执行，9% 覆盖率与可运行性均为扫描推断，需实际运行 npm run test:unit 与 test:e2e 验证。
- **ambiguous-boundary**：item 领域仅有 CRUD 入口与视图证据，无法确认其是否对应宠物相关实体及业务规则，业务语义尚未建立。

### 最近一次认知更新

- 画像生成：2026-12-24T01:55:57.432Z
- 数据来源：`.qabirc/artifacts/profiles/pets-community.yaml`（扫描事实）、`.qabirc/artifacts/behavior/`（行为分析）、`.qabirc/artifacts/entries/`（已确认入口）
- 增量更新原则：代码变更后先重扫**事实**（§02），再看哪些**知识**（§03–§05）受影响，只复核受影响的条目，而不是重跑全部分析。

---

_由 Qabirc CDR 自动生成 @ 2026-12-24T01:55:57.432Z_

_§01 定位、§03 领域描述、§04 流程摘要由 AI 辅助生成（🔍 已推断），可复算的结论以代码证据为准。_

## 参考资料

[^ref-1]: `src/api/auth.ts:4`

[^ref-2]: `src/stores/auth.ts:16`

[^ref-3]: `src/utils/http/index.ts:101`

[^ref-4]: `src/api/item.ts:12`

[^ref-5]: `src/api/types/item.ts:1`

[^ref-6]: `src/api/item.ts:8`

[^ref-7]: `src/api/item.ts:9`

[^ref-8]: `src/api/item.ts:16`

[^ref-9]: `src/utils/storage.ts:30`

[^ref-10]: `src/api/item.ts:4`

[^ref-11]: `src/api/item.ts:5`

[^ref-12]: [pets-community/src/api/auth.ts:8](code:pets-community/src/api/auth.ts#L8)

[^ref-13]: [pets-community/src/api/auth.ts:4](code:pets-community/src/api/auth.ts#L4)

[^ref-14]: [pets-community/src/api/item.ts:8](code:pets-community/src/api/item.ts#L8)

## 在产品中的位置

- 所属目录：pets-community · 平台地图
- 归类理由：pets-community 代码库画像承载该前端仓库的平台/工程事实（Vue 3 + Vite + TypeScript 技术栈、端口与运行命令、模块结构与依赖方向、CI/CD 与分支协作推断、质量风险），面向需要快速了解该前端服务技术栈、运行环境与工程约束的产品与研发团队。它不解释登录认证、条目管理或待办事项等单一业务能力，与业务主题 topic:auth、topic:item、topic:todo 的决策边界无关，因此归入 technical root 下的平台地图 topic:pets-community-platform-map；与同层的 topic:pets-management-service-platform-map 保持「按仓库区分的平台/工程事实」sibling 关系，不散落到业务主题。
