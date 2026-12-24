# 04 技术设计 — pets-management

> 本文件将已确认的业务方案落成可实施的技术方案：给出目标架构、领域数据模型、接口契约、权限模型、数据迁移与回滚策略、实施切片与验证方式。读者为承接实现的工程师或 Agent，读完后无需再猜测模块归属、迁移顺序或验证口径。
>
> 结论与设计决策全部写在正文或图表中，可核对出处统一收敛到文末「参考资料」。凡业务层尚未拍板的假设（举报审核流程、注册方式、数量/照片上限默认值）不阻塞本设计，但会在「待确认与风险」中显式标注，未确认前不得作为验收依据。

## 设计目标与范围

### 目标

1. 把业务方案中的六大能力——宠物档案、分享日常、关注与信息流、约遛、举报拉黑、后台管理——落成 10 条需求（REQ-1～REQ-10）、46 条验收标准（AC-1～AC-46）可追溯的技术设计[^ref-1][^ref-2]。
2. 补齐当前两个仓库的工程缺口：后端认证/授权、统一返回契约、领域数据模型、跨仓库对接，使前端既有认证客户端骨架能接通真实后端。
3. 交付一条可直接执行的实现路径：模块归属、数据迁移顺序、接口契约、回滚与验证命令。

### 范围

- 涉及两个仓库：`pets-community`（前端，Vue 3）、`pets-management-service`（后端，Spring Boot 4）。
- 明确不做（对齐业务方案 Out of Scope）：视频动态、站内私信（以约遛下留言顶替）、非狗约遛、系统自动匹配约遛、字典后台维护页面[^ref-1]。
- 本设计不改变 Feature 交付策略：`feat/pets-management` 分支开发、squash 合入 `main`、合入后删除分支。

### 验收口径

设计成败以「是否让 46 条 AC 可被验证」为准：每个领域模块都给出对应的验证切片与命令（见「实施切片与验证策略」）；约遛异常闭环（取消/撤回/过期/签到/爽约）作为状态机重点单独建模[^ref-5]。

## 技术现状与约束

### 现状盘点

| 维度 | 现状 | 依据 |
| --- | --- | --- |
| 前端技术栈 | Vue 3.5 + TypeScript + Vite 8，Pinia、Vue Router、Element Plus + Tailwind，Axios + vee-validate/zod，Vitest + Playwright | [^ref-4] |
| 后端技术栈 | Spring Boot 4.2.1 + Java 21，Maven，六边形分层（adapter.in.web → application.port.in → application.service → application.port.out → adapter.out.persistence → domain），JPA + Flyway + MySQL，H2 测试，springdoc OpenAPI | [^ref-12][^ref-17] |
| 后端现有业务 | 仅 `todo` 待办 CRUD（`/api/todos`），无任何鉴权 | [^ref-10] |
| 数据库 | 仅 `todo` 表，`ddl-auto: validate` + Flyway | [^ref-13][^ref-14] |
| 前端认证客户端 | 已内建 Bearer 双令牌 + RBAC 客户端骨架：`/auth/login`、`/auth/refresh`、`/auth/profile`，`{code,message,data}` 统一返回体，401 自动刷新 | [^ref-6][^ref-7] |
| 前端 RBAC | roles + permissions（`资源:动作` 编码），`hasRole/hasPermission`、路由守卫、`v-permission` 指令 | [^ref-8][^ref-9] |

### 关键工程缺口（必须在本 Feature 内解决）

| # | 缺口 | 等级 | 处理决策 |
| --- | --- | --- | --- |
| G1 | 后端缺 `/auth/login`、`/auth/refresh`、`/auth/profile` | P0 | 新增认证域（见「认证与授权」） |
| G2 | 后端零鉴权，`/api/todos` 不带令牌可访问 | P0 | 引入 Spring Security + JWT 过滤器，后端强制鉴权 |
| G3 | 返回体契约不一致：前端 `{code,message,data}` vs 后端 RFC 7807 ProblemDetail | P0 | 统一为 `ApiResponse`，改造异常处理器 |
| G4 | 无 user/role/permission 表 | P1 | 新增认证数据模型 |
| G5 | 默认口令 admin/123456 写死前端 | P1 | 生产禁用默认口令，仅 dev 保留演示账号 |
| G6 | 令牌明文存 localStorage | P1 | MVP 沿用现有方案 + CSP/短 TTL/refresh 轮换缓解，HttpOnly Cookie 列为后续加固 |
| G7 | 前端 RBAC 纯静态，后端不强制 | P1 | 后端 `@PreAuthorize` 强制，前端仅体验优化 |
| G8 | 无 dev 代理 / Nginx 代理占位 | P2 | vite 增加 `server.proxy`，Nginx 开启 `/api/` 转发 |
| G9 | CDR 认知资产与代码偏差（授权规则由前端 behavior 跨服务派生） | P2 | 实现后重新生成 CDR，不改本设计范围 |
| G10 | 资源不对齐：前端 `/items` vs 后端 `/api/todos` | P2 | 退役 demo 模块，替换为真实领域接口 |

缺口清单来自权限/登录调研[^ref-4]，是本设计「技术现状」的主要输入。

### 约束

- 复用既有技术栈与六边形分层约定，不引入全新框架或重写现有骨架[^ref-17]。
- 统一返回体 `{code,message,data}`（`code===0` 成功），与前端 HTTP 层对齐[^ref-6]。
- 后端必须强制鉴权与授权；前端路由守卫仅作体验优化[^ref-8]。
- Flyway 版本化迁移，`ddl-auto: validate` 禁 Hibernate 自动建表[^ref-13]。
- 绿地项目、无历史数据，迁移以纯新增为主，回滚成本低[^ref-1]。

## 目标架构

系统层面维持「前端 SPA → 网关 → 后端 → MySQL」的现有形态，在后端内部按六边形分层扩展出六个业务域，并新增横切的认证/授权与统一返回体。

```mermaid
flowchart LR
    A[Vue3 前端 SPA] -->|HTTP JSON| B[Nginx 网关]
    B -->|/api 代理| C[Spring Boot 后端]
    C --> D[(MySQL)]
    C --> E[认证授权]
    C --> F[统一返回体]
    C --> G[Flyway 迁移]
```

后端内部沿用 `com.fu.pets.<domain>` 的六边形分层，每个业务域自成模块：

```mermaid
flowchart LR
    A[Web 控制器] --> B[输入端口]
    B --> C[应用服务]
    C --> D[领域聚合]
    C --> E[输出端口]
    E --> F[持久化适配器]
    F --> G[(MySQL)]
    A --> H[统一返回体]
    C --> I[领域异常]
```

业务域划分：`auth`（认证/授权）、`pet`（宠物档案）、`post`（动态/点赞/评论/信息流）、`follow`（关注/拉黑）、`walk`（约遛组局）、`report`（举报）、`admin`（后台检索筛选）。各域同时在前端落地对应 `views/`、`api/`、`stores/`，与现有 `auth`、`items` 骨架同构。

## 详细设计

### 1. 认证与授权（地基，先于业务域实施）

**登录/刷新/画像**：后端实现前端既定的三个接口，保持请求与响应契约不变，做到「前端骨架零改动即可接通」[^ref-7]：

- `POST /auth/login`：校验 username + password（BCrypt），签发 `accessToken`（JWT，短 TTL 15 分钟）+ `refreshToken`（随机串，服务端哈希落库，30 天），返回 `{code:0, data:{accessToken, refreshToken}}`。
- `POST /auth/refresh`：校验 refreshToken（哈希比对 + 未吊销 + 未过期），轮换新令牌对。
- `GET /auth/profile`：返回 `{id, username, nickname, avatar, roles[], permissions[]}`，与前端 `UserProfile` 类型一致。

**鉴权链路**：引入 Spring Security，注册 JWT 过滤器校验 `Authorization: Bearer <accessToken>`，将 `roles`（前缀 `ROLE_`）与 `permissions`（`资源:动作`）注入为 authorities；控制器用 `@PreAuthorize` 声明权限。令牌吊销通过 `refresh_tokens` 表标记 `revoked`，refresh 时校验。

**决策与取舍**：

| 决策点 | 选择 | 理由 |
| --- | --- | --- |
| 认证框架 | Spring Security + JWT 过滤器（而非自研拦截器） | 复用成熟的方法级鉴权，避免自研安全漏洞 |
| 令牌存储 | MVP 沿用 localStorage + Bearer（复用前端骨架） | 最小改动；以 CSP、短 TTL、refresh 轮换缓解 XSS；HttpOnly Cookie 列为后续加固项 |
| 默认口令 | 生产禁用 admin/123456；dev profile 保留演示账号 | 消除 G5 默认口令风险 |

### 2. 统一返回体与错误码（解决 G3）

后端新增 `ApiResponse<T> { code:int, message:string, data:T }`，所有接口成功返回 `code=0`；HTTP 状态码仍语义化（200/201/204/400/401/403/404/409）。改造 `GlobalExceptionHandler`，使其返回 `ApiResponse`（而非 `ProblemDetail`），但保留对应 HTTP 状态，前端 `normalizeError` 据此读取 `body.code` 展示错误[^ref-6][^ref-11]。

错误码约定（前端据此映射提示文案）：

| code | 含义 | 典型场景 |
| --- | --- | --- |
| 40001 | 参数校验失败 | 字段缺失/格式错误 |
| 40101 / 40102 | 未认证 / 令牌过期 | 未登录 / accessToken 过期 |
| 40301 | 无权限 | 越权访问 |
| 40401 | 资源不存在 | 宠物/动态/邀约不存在 |
| 40901 | 冲突 | 重复关注、重复报名、删除当前宠物 |
| 42201 | 业务规则拒绝 | 必填缺失、超字数、最多 9 张、非狗发起 |

### 3. 数据模型与迁移

全部为 Flyway 增量迁移（`V2` 起），纯新增表 + 幂等字典种子，兼容性说明见第 7 节。

| 域 | 表/实体 | 关键字段 | 迁移 |
| --- | --- | --- | --- |
| 认证 | `users` | id, username(uniq), password_hash, phone(uniq), nickname, avatar, status, created_at | V2 |
| 认证 | `roles` / `permissions` | id, code(uniq), name；permissions.code 为 `资源:动作` | V2 |
| 认证 | `user_roles` / `user_permissions` | user_id, role_id / permission_id | V2 |
| 认证 | `refresh_tokens` | id, user_id, token_hash, expires_at, revoked | V2 |
| 宠物 | `pets` | id, user_id, species(enum cat/dog/other), breed, name, avatar_url, photos(json), age, age_unit, gender, hobbies(json), bio, neutered, vaccinated, weight_kg, adoption, city, district, is_current, created_at, updated_at | V3 |
| 字典 | `breed_dict` / `region_dict` | code, name, parent_code（品种词表 / 标准行政区划，数据脚本预置） | V3 |
| 动态 | `posts` | id, pet_id, owner_user_id, content, visibility(enum public/followers/private), images(json), created_at | V4 |
| 互动 | `likes` / `comments` | likes 唯一键 post_id+pet_id；comments 含 pet_id、content | V4 |
| 关注 | `follows` | id, follower_pet_id, followee_pet_id, status(enum active/pending), created_at | V5 |
| 关注 | `pet_settings` | pet_id, require_follow_approval(bool) | V5 |
| 拉黑 | `blocks` | id, pet_id, blocked_pet_id, created_at | V5 |
| 约遛 | `walk_invitations` | id, host_pet_id, host_user_id, start_at, end_at, city, district, park, description, status(enum recruiting/confirmed/fulfilled/cancelled/expired), created_at | V6 |
| 约遛 | `walk_participations` | id, invitation_id, pet_id, user_id, status(enum applied/confirmed/withdrawn/attended/no_show), applied_at, confirmed_at, checked_in_at | V6 |
| 约遛 | `walk_comments` | id, invitation_id, pet_id, user_id, content, created_at | V6 |
| 举报 | `reports` | id, reporter_user_id, target_type(enum pet/post/walk), target_id, reason, status(enum pending/resolved), created_at | V7 |

宠物「头像 + 相册」只存图片 URL（可空），文件存储本身（本地/对象存储）属外部依赖，不影响模型，见「待确认与风险」。

### 4. 领域模块与接口设计

接口统一挂在 `/api` 前缀下，返回 `ApiResponse`。权限码为 `资源:动作`（`pet:create`、`post:create`、`follow:manage`、`walk:apply`、`admin:pet:read` 等），前端路由 `meta.permissions` 与后端 `@PreAuthorize` 共用同一编码[^ref-9]。

**宠物档案（REQ-1、REQ-2）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| POST | /pets | 建档（种类/昵称/头像必填，品种仅猫狗，其他种类留空） | pet:create |
| GET | /pets | 我的宠物列表 | 登录 |
| GET | /pets/{id} | 档案详情（按可见性裁剪私有字段） | 登录 |
| PUT | /pets/{id} | 编辑档案 | pet:update |
| DELETE | /pets/{id} | 删除（二次确认；当前宠物不可删，返回 40901） | pet:delete |
| POST | /pets/{id}/switch | 切换当前宠物身份 | pet:switch |

**分享日常（REQ-3、REQ-4、REQ-6）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| POST | /posts | 发布图文动态（可见性三档；无文字且无照片、超 9 张拒绝） | post:create |
| GET | /posts/feed | 首页关注流（已关注宠物动态，时间倒序） | 登录 |
| GET | /posts/discover | 发现广场（全部公开动态） | 公开 |
| GET | /posts/{id} | 动态详情（按可见性裁剪） | 登录 |
| DELETE | /posts/{id} | 删除自己动态 | post:delete |
| POST / DELETE | /posts/{id}/like | 点赞 / 取消（以宠物身份） | like:manage |
| GET / POST | /posts/{id}/comments | 评论列表 / 发表评论（以宠物身份） | comment:create |

**关注与拉黑（REQ-5、REQ-9）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| POST | /pets/{id}/follow | 关注（默认直接生效；对方设审核则 pending；被拉黑不可关注） | follow:manage |
| DELETE | /pets/{id}/follow | 取消关注 | follow:manage |
| GET | /follows/requests | 待处理关注请求 | 登录 |
| POST | /follows/requests/{id}/approve | 同意关注请求 | follow:approve |
| POST | /follows/requests/{id}/reject | 拒绝关注请求 | follow:approve |
| GET | /follows/followers | 粉丝列表 | 登录 |
| POST / DELETE | /blocks | 拉黑 / 解除拉黑 | block:manage |

**约遛（REQ-7、REQ-8）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| POST | /walks | 发起邀约（仅狗可发起；含时间/地点/参与宠物/说明） | walk:create |
| GET | /walks | 邀约列表（按位置、时间筛选） | 登录 |
| GET | /walks/{id} | 邀约详情 | 登录 |
| POST | /walks/{id}/cancel | 发起人取消（任意时刻，站内通知参与者） | walk:manage |
| POST | /walks/{id}/apply | 报名「想参加」 | walk:apply |
| POST | /walks/{id}/withdraw | 撤回报名（签到前，含组局成功后） | walk:apply |
| GET | /walks/{id}/applications | 报名列表 | 发起人 |
| POST | /walks/applications/{id}/confirm | 确认报名 → 组局成功 | walk:manage |
| POST | /walks/{id}/check-in | 签到（活动前后各 1 小时窗口内） | walk:checkin |
| GET / POST | /walks/{id}/comments | 邀约留言（顶替站内私信） | comment:create |

**举报（REQ-9）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| POST | /reports | 对宠物/动态/邀约举报 | report:create |

**后台管理（REQ-10）**

| 方法 | 路径 | 说明 | 权限 |
| --- | --- | --- | --- |
| GET | /admin/pets | 全量宠物列表（按用户名/手机号检索；区域/种类/品种筛选） | admin:pet:read |
| GET | /admin/pets/{id} | 宠物详情（含私密字段） | admin:pet:read |
| GET | /admin/walks | 全量邀约（按用户名/手机号检索；区域/发起人/时间/状态筛选） | admin:walk:read |
| GET | /admin/walks/{id} | 邀约详情 | admin:walk:read |

管理员可见性：`admin` 角色绕过内容可见性裁剪，可查看「仅自己」动态与私有字段（对齐 BR-9）[^ref-1]。

### 5. 约遛生命周期状态机

约遛状态机是业务方案已确认的异常闭环[^ref-5]，技术上细化为「邀约状态 + 报名状态」两个实体，但对外状态与业务方案一一对应：

```mermaid
flowchart TD
    A[招募中] -->|报名| P[待确认]
    A -->|发起人取消| E[已取消]
    A -->|时间到未组局| G[已过期]
    P -->|撤回| A
    P -->|确认组局| C[组局成功]
    C -->|签到前撤回| A
    C -->|双方签到| D[已履约]
    C -->|未签到| F[已爽约]
    C -->|发起人取消| E
```

业务状态到数据模型的映射：

| 业务状态 | 数据建模 | 触发条件 |
| --- | --- | --- |
| 招募中 | invitation.status=recruiting | 发起邀约 |
| 待确认 | invitation=recruiting + participation=applied | 他人报名 |
| 组局成功 | invitation=confirmed，相关 participation=confirmed | 发起人确认 |
| 已履约 | invitation=fulfilled | 双方在签到窗口内完成签到 |
| 已爽约 | participation=no_show | 窗口关闭仍未签到且未撤回 |
| 已取消 | invitation=cancelled | 发起人任意时刻取消 |
| 已过期 | invitation=expired | 时间到未组局（定时任务自动关闭） |

规则要点：发起人取消不限时；参与者撤回开放到签到前（含组局成功后）；签到窗口为活动开始前 1 小时至开始后 1 小时；爽约仅打标记、无惩罚；取消/撤回触发站内通知（通知表 + 前端站内信，若本期范围调整见「待确认与风险」）。过期与爽约的自动判定由定时任务驱动（每 1 分钟扫描到期邀约）。

### 6. 权限模型与编码

- 角色：`user`（普通用户）、`admin`（系统管理员，并入「平台/审核」角色）[^ref-1]。
- 权限码（`资源:动作`）：`pet:create/update/delete/switch`、`post:create/delete`、`like:manage`、`comment:create`、`follow:manage/approve`、`block:manage`、`walk:create/apply/manage/checkin`、`report:create`、`admin:pet:read`、`admin:walk:read`。
- 前端沿用 `hasPermission`/路由 `meta.permissions`，后端用 `@PreAuthorize` 强制校验同一编码，消除「前端静态控制即等于无控制」的 G7 风险[^ref-8][^ref-9]。

### 7. 迁移、兼容与回滚

- **迁移顺序**：V2 认证 → V3 宠物+字典 → V4 动态 → V5 关注/拉黑 → V6 约遛 → V7 举报。V2 同时删除 demo `todo` 表（绿地演示数据，无生产负担）。
- **兼容性**：新接口全为净新增；前端既有 `/auth/*` 契约保持不变，故认证客户端向前兼容；demo `item`/`todo` 模块退役（前端 `items` 路由与后端 `todo` 域移除），不存在需保留的旧消费者[^ref-10][^ref-15]。
- **回滚**：代码回滚到上一版本即可；数据库因纯新增表 + 幂等种子，旧版本运行不受新表影响；唯一破坏性步骤（drop `todo`）在发布说明中显式标注，且可通过 git 恢复迁移脚本重建。
- **发布**：沿 `feat/pets-management` 分支开发，squash 合入 `main`，合入后删除分支（遵循 feature 交付策略）。

### 8. 跨仓库对接与部署

- vite 开发代理：在 `vite.config.ts` 增加 `server.proxy`，将 `/api` 转发到 `http://localhost:8080`，消除 G8 断链[^ref-16]。
- 生产代理：Nginx 开启 `/api/` 反向代理到后端服务（当前为注释占位）。
- Mock 下线：移除/关闭登录与条目的 MSW 拦截，dev 默认对接真实后端；`admin/123456` 演示账号仅 dev profile 保留。
- 字典种子：品种词表与标准行政区划由数据脚本预置到数据库，MVP 不提供后台字典维护页面（对齐 BR-11）[^ref-1]。

### 9. 实施切片与验证策略

| 切片 | 内容 | 验证命令/证据 |
| --- | --- | --- |
| S1 地基 | ApiResponse + 异常处理器改造；Spring Security + JWT；认证表 V2；`/auth/*`；vite 代理 | 后端 `mvn test`；前端 `npm run test:unit`；手工 `POST /auth/login` 返回 `code=0` |
| S2 宠物 | pet 域 + V3；建档/编辑/删除/切换 | 后端 pet 服务单测 + 控制器集成测试（H2） |
| S3 动态 | post/like/comment + V4；信息流 | post 服务单测 + 可见性裁剪用例 |
| S4 关注 | follow/block + V5；关注审核 | follow 状态机单测 |
| S5 约遛 | walk + V6；状态机 + 定时任务 | walk 状态迁移单测（覆盖取消/撤回/过期/签到/爽约） |
| S6 举报 | report + V7 | report 单测 |
| S7 后台 | admin 检索筛选 + 管理员权限 | admin 集成测试（用户名/手机号检索、组合筛选、私密可见） |
| S8 收尾 | 退役 demo todo/item；下线 mock；端到端 | 前端 `npm run test:e2e`（登录→建档→发动态→关注→约遛组局→签到→后台） |

每条切片对应用验收标准：S2↔REQ-1/2，S3↔REQ-3/4/6，S4↔REQ-5，S5↔REQ-7/8，S6↔REQ-9，S7↔REQ-10。验收的逐条可判定用例以需求清单 AC 为唯一真源，验证用例由验证能力包从本设计与需求清单生成并运行。

### 10. 待确认与风险

以下为业务层尚未拍板的假设（源自业务方案「风险与假设」），不阻塞本技术设计，但落地验收前须确认[^ref-1]：

| 待确认项 | 对本设计的影响 |
| --- | --- |
| 举报审核流程与时效 | 仅影响 report 状态流转的后续处理，当前按「提交记录供平台处理」建模 |
| 注册方式（手机号验证码 + 第三方登录） | 影响 `users` 表是否新增第三方绑定字段，模型已预留扩展 |
| 宠物数量上限、单条动态照片上限 9 张 | 上限作为可配置常量，默认按业务方案取值 |
| 站内通知是否纳入本期 | 已建模通知表 + 站内信；若出范围，取消/撤回仍写状态，仅不触发通知 |
| 头像/相册文件存储（本地 vs 对象存储） | 模型只存 URL，存储选型为外部依赖，不阻塞开发 |

技术风险：令牌存 localStorage 的 XSS 暴露（MVP 以 CSP + 短 TTL + refresh 轮换缓解，HttpOnly Cookie 列为后续加固）；约遛定时任务的并发幂等（用乐观锁/唯一约束防重复迁移）。

## 参考资料

[^ref-1]: [业务方案（docs/03-business-design.md）](artifact:pets-management/docs/03-business-design.md)
[^ref-2]: [需求清单（docs/requirements.yaml）](artifact:pets-management/docs/requirements.yaml)
[^ref-3]: [宠物管理 PRD（context/external/宠物管理-PRD.md）](artifact:pets-management/context/external/%E5%AE%A0%E7%89%A9%E7%AE%A1%E7%90%86-PRD.md)
[^ref-4]: [调研：当前两个代码库的权限登录（context/research）](artifact:pets-management/context/research/%E5%BD%93%E5%89%8D%E4%B8%A4%E4%B8%AA%E4%BB%A3%E7%A0%81%E5%BA%93%E7%9A%84%E6%9D%83%E9%99%90%E7%99%BB%E5%BD%95.md)
[^ref-5]: [调研：约遛邀约完整生命周期异常闭环（context/research）](artifact:pets-management/context/research/%E5%90%91%E4%B8%9A%E5%8A%A1%E6%96%B9%E7%A1%AE%E8%AE%A4%E7%BA%A6%E9%81%9B%E9%82%80%E7%BA%A6%E7%9A%84%E5%AE%8C%E6%95%B4%E7%94%9F%E5%91%BD%E5%91%A8%E6%9C%9F%E5%BC%82%E5%B8%B8%E9%97%AD%E7%8E%AF%E5%8F%96%E6%B6%88%E6%92%A4%E5%9B%9E%E8%BF%87%E6%9C%9F%E7%88%BD%E7%BA%A6%E7%BB%84%E5%B1%80%E5%90%8E%E5%B1%A5%E7%BA%A6.md)
[^ref-6]: [前端统一返回体与错误处理（pets-community/src/utils/http/index.ts:85）](code:pets-community/src/utils/http/index.ts#L85)
[^ref-7]: [前端登录接口（pets-community/src/api/auth.ts:4）](code:pets-community/src/api/auth.ts#L4)
[^ref-8]: [前端路由守卫 RBAC（pets-community/src/router/guards.ts:41）](code:pets-community/src/router/guards.ts#L41)
[^ref-9]: [前端权限 Store（pets-community/src/stores/permission.ts:15）](code:pets-community/src/stores/permission.ts#L15)
[^ref-10]: [后端 Todo 控制器（pets-management-service/.../TodoController.java:22）](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L22)
[^ref-11]: [后端异常处理器（pets-management-service/.../GlobalExceptionHandler.java:18）](code:pets-management-service/src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java#L18)
[^ref-12]: [后端 pom.xml（Spring Boot 4.2.1）](code:pets-management-service/pom.xml#L8)
[^ref-13]: [后端 application.yml（ddl-auto: validate）](code:pets-management-service/src/main/resources/application.yml#L13)
[^ref-14]: [初始迁移（V1__init_todo.sql）](code:pets-management-service/src/main/resources/db/migration/V1__init_todo.sql#L1)
[^ref-15]: [前端条目 API（pets-community/src/api/item.ts:4）](code:pets-community/src/api/item.ts#L4)
[^ref-16]: [前端 vite 配置（无 server.proxy）](code:pets-community/vite.config.ts#L15)
[^ref-17]: [后端领域聚合约定（pets-management-service/.../Todo.java:5）](code:pets-management-service/src/main/java/com/fu/pets/todo/domain/Todo.java#L5)

<!-- fabriq:ai-draft -->

<!-- fabriq:accepted -->
