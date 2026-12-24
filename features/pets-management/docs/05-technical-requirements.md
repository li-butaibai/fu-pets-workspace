# 05 技术需求清单 — pets-management

> 本文档把已确认的技术设计落成**可执行、可验收的技术需求清单**：与业务需求清单（REQ-1～REQ-10、AC-1～AC-46）互补，业务需求回答「做什么」，技术需求回答「工程上必须交付什么才能支撑它」[^ref-1][^ref-2]。每条技术需求给出编号、完成定义（DoD）、关联业务需求与优先级，可直接转化为实现任务与验收用例。
>
> 本清单一等来源为技术设计，业务范围边界以业务方案为准[^ref-3]；逐条可核对出处收敛到文末「参考资料」。

## 设计目标与范围

### 目标

1. 把六大业务能力——宠物档案、分享日常、关注与信息流、约遛、举报拉黑、后台管理——落成可逐条判定的技术需求（TREQ）与非功能需求（NFR），覆盖 10 条业务需求（REQ-1～REQ-10）的 46 条验收标准（AC-1～AC-46）[^ref-1][^ref-2]。
2. 补齐两个仓库的工程缺口：后端认证/授权、统一返回体、领域数据模型、跨仓库对接，使前端既有认证客户端骨架能接通真实后端。
3. 给出可直接执行的实施切片（S1～S8）与逐条验证口径。

### 范围

- 涉及两个仓库：pets-community（前端，Vue 3）与 pets-management-service（后端，Spring Boot 4）。
- 覆盖：横切地基（统一返回体、认证、鉴权、跨仓库对接）、数据迁移、六个业务域（宠物档案、分享日常、关注拉黑、约遛、举报、后台管理）、非功能需求。
- 明确不做（对齐业务方案范围边界）：视频动态、站内私信（以约遛留言顶替）、非狗约遛、系统自动匹配约遛、字典后台维护页面[^ref-3]。

## 技术现状与约束

### 现状盘点

| 维度 | 现状 |
| --- | --- |
| 前端技术栈 | Vue 3 + TypeScript + Vite；Pinia、Vue Router、Element Plus + Tailwind；Axios；Vitest + Playwright |
| 后端技术栈 | Spring Boot 4 + Java 21，Maven，六边形分层；JPA + Flyway + MySQL；H2 测试；springdoc OpenAPI |
| 后端现有业务 | 仅 todo 待办 CRUD（/api/todos），无任何鉴权 |
| 数据库 | 仅 todo 表；ddl-auto: validate + Flyway |
| 前端认证客户端 | 已内建 Bearer 双令牌 + RBAC 客户端骨架：/auth/login、/auth/refresh、/auth/profile，统一返回体 {code,message,data}，401 自动刷新 |
| 前端 RBAC | roles + permissions（资源:动作 编码），hasRole/hasPermission、路由守卫、v-permission 指令 |

### 关键工程缺口

缺口清单与技术现状依据见技术设计[^ref-1]：

| # | 缺口 | 等级 | 处理决策 |
| --- | --- | --- | --- |
| G1 | 后端缺 /auth/login、/auth/refresh、/auth/profile | P0 | 新增认证域 |
| G2 | 后端零鉴权，/api/todos 不带令牌可访问 | P0 | 引入 Spring Security + JWT 过滤器，后端强制鉴权 |
| G3 | 返回体契约不一致：前端 {code,message,data} vs 后端 RFC 7807 ProblemDetail | P0 | 统一为 ApiResponse，改造异常处理器 |
| G4 | 无 user/role/permission 表 | P1 | 新增认证数据模型 |
| G5 | 默认口令 admin/123456 写死前端 | P1 | 生产禁用默认口令，仅 dev 保留演示账号 |
| G6 | 令牌明文存 localStorage | P1 | MVP 沿用现有方案 + CSP/短 TTL/refresh 轮换缓解；HttpOnly Cookie 列为后续加固 |
| G7 | 前端 RBAC 纯静态，后端不强制 | P1 | 后端 @PreAuthorize 强制，前端仅体验优化 |
| G8 | 无 dev 代理 / Nginx 代理占位 | P2 | vite 增加 server.proxy，Nginx 开启 /api/ 转发 |
| G9 | CDR 认知资产与代码偏差 | P2 | 实现后重新生成 CDR |
| G10 | 资源不对齐：前端 /items vs 后端 /api/todos | P2 | 退役 demo 模块，替换为真实领域接口 |

### 约束

- 复用既有技术栈与六边形分层约定，不引入全新框架或重写现有骨架。
- 统一返回体 {code,message,data}（code=0 成功），与前端 HTTP 层对齐。
- 后端必须强制鉴权与授权；前端路由守卫仅作体验优化。
- Flyway 版本化迁移；ddl-auto: validate 禁 Hibernate 自动建表。
- 绿地项目、无历史数据，迁移以纯新增为主，回滚成本低。

## 目标架构

系统层面维持「前端 SPA → Nginx 网关 → Spring Boot 后端 → MySQL」的现有形态，后端内部按六边形分层扩展出六个业务域，并新增横切的认证授权、统一返回体与 Flyway 迁移：

```mermaid
flowchart LR
    A[前端 SPA] -->|/api| B[Nginx 网关]
    B --> C[Spring Boot 后端]
    C --> D[(MySQL)]
    C --> E[认证授权]
    C --> F[统一返回体]
    C --> G[Flyway 迁移]
```

后端业务域划分：auth（认证/授权）、pet（宠物档案）、post（动态/点赞/评论/信息流）、follow（关注/拉黑）、walk（约遛组局）、report（举报）、admin（后台检索筛选）；各域在前端落地对应 views/、api/、stores/，与现有骨架同构。

## 详细设计

> 以下为技术需求清单主体。横切地基先于业务域实施，阻塞后续所有切片；各业务域在后端按 com.fu.pets.<domain> 六边形分层实现，接口统一挂 /api 前缀、返回 ApiResponse。

### 一、基础设施与横切需求

| 编号 | 技术需求 | 完成定义（DoD） | 关联 REQ | 优先级 |
| --- | --- | --- | --- | --- |
| TREQ-1 | 统一返回体 ApiResponse{code,message,data}，code=0 成功；改造全局异常处理器返回统一体而非 ProblemDetail | 前端 normalizeError 能读取 body.code；错误码落表并被前端映射为提示文案 | 全部 | P0 |
| TREQ-2 | 认证接口 POST /auth/login（BCrypt 校验，JWT access 15 分钟 + refresh 随机串哈希落库 30 天）、POST /auth/refresh（轮换）、GET /auth/profile | 与前端既有 /auth/* 契约零改动接通；登录返回 code=0 与双令牌 | 全部（前置） | P0 |
| TREQ-3 | 鉴权框架：Spring Security + JWT 过滤器，roles/permissions 注入 authorities，控制器 @PreAuthorize 强制校验 | 未带令牌访问受保护接口返回 40101；越权返回 40301 | 全部 | P0 |
| TREQ-4 | 权限模型：角色 user/admin；权限码 资源:动作 | 权限码与前端路由 meta.permissions、v-permission 同源一致 | 全部 | P0 |
| TREQ-5 | 令牌与口令安全：生产禁用默认口令；CSP、短 TTL、refresh 轮换缓解 XSS；HttpOnly Cookie 后续加固 | 生产环境无法用默认口令登录 | 前置 | P1 |
| TREQ-6 | 前端对接：vite server.proxy 转发 /api；Nginx 开启 /api/ 反向代理；下线登录/条目 MSW mock | dev 与生产均能连真实后端，不再依赖 mock | 全部 | P0 |

错误码约定（前端据此映射提示文案）：

| code | 含义 | 典型场景 |
| --- | --- | --- |
| 40001 | 参数校验失败 | 字段缺失/格式错误 |
| 40101 / 40102 | 未认证 / 令牌过期 | 未登录 / accessToken 过期 |
| 40301 | 无权限 | 越权访问 |
| 40401 | 资源不存在 | 宠物/动态/邀约不存在 |
| 40901 | 冲突 | 重复关注、重复报名、删除当前宠物 |
| 42201 | 业务规则拒绝 | 必填缺失、超字数、最多 9 张、非狗发起 |

### 二、数据与迁移需求

全部为 Flyway 增量迁移（V2 起），纯新增表 + 幂等字典种子，ddl-auto: validate 禁 Hibernate 自动建表：

| 编号 | 迁移 | 内容 | 完成定义（DoD） | 关联 REQ | 优先级 |
| --- | --- | --- | --- | --- | --- |
| TREQ-7 | V2 认证 | users、roles、permissions、user_roles、user_permissions、refresh_tokens；删除 demo todo 表 | 认证表落库，种子角色/权限可查询；todo 表移除且发布说明显式标注 | 前置 | P0 |
| TREQ-8 | V3 宠物+字典 | pets；breed_dict/region_dict 品种词表与标准行政区划，数据脚本预置 | 宠物建档字段落库；字典可查询、不提供后台维护页 | REQ-1/2 | P0 |
| TREQ-9 | V4 动态 | posts、likes（唯一键 post_id+pet_id）、comments | 图文动态、点赞/评论落库，可见性枚举可写 | REQ-3/4/6 | P0 |
| TREQ-10 | V5 关注/拉黑 | follows、pet_settings、blocks | 单向关注、关注审核、拉黑落库 | REQ-5/9 | P0 |
| TREQ-11 | V6 约遛 | walk_invitations、walk_participations、walk_comments | 邀约/报名/签到/留言落库，状态枚举可写 | REQ-7/8 | P0 |
| TREQ-12 | V7 举报 | reports | 宠物/动态/邀约举报记录落库 | REQ-9 | P1 |
| TREQ-13 | 兼容与回滚 | 迁移顺序 V2→V7；纯新增向后兼容；唯一破坏性步骤 drop todo 显式标注 | 旧版本代码可运行于新库；drop todo 可经 git 恢复重建 | 全部 | P1 |
| TREQ-14 | 枚举与约束 | species/visibility/follow.status/invitation.status/participation.status/report.target_type/report.status 等枚举 | 枚举值与约束（唯一键、非空）在库与代码两侧一致 | 全部 | P1 |

### 三、业务域技术需求

| 编号 | 业务域 | 技术需求（关键接口与规则） | 完成定义（DoD） | 关联 REQ |
| --- | --- | --- | --- | --- |
| TREQ-15 | 宠物档案 | POST/GET/PUT/DELETE /pets、/pets/{id}、POST /pets/{id}/switch；种类/昵称/头像必填、品种仅猫狗、当前宠物不可删（40901） | 建档/编辑/删除/切换闭环，AC-1/2/20/21/22/23/3/4/5/24/25 可验 | REQ-1/2 |
| TREQ-16 | 分享日常 | POST /posts、GET /posts/feed、GET /posts/discover、GET/DELETE /posts/{id}、/posts/{id}/like、/posts/{id}/comments；可见性三档、无内容/超 9 张拒绝 | 发布/信息流/点赞/评论闭环，AC-6/7/26/27/28/8/9/29/12/13 可验 | REQ-3/4/6 |
| TREQ-17 | 关注 | POST/DELETE /pets/{id}/follow、GET /follows/requests、/follows/requests/{id}/approve 与 reject、GET /follows/followers | 单向关注/审核/拒绝/撤回闭环，AC-10/11/30/31/32 可验 | REQ-5 |
| TREQ-18 | 拉黑与举报 | POST/DELETE /blocks、POST /reports；拉黑后双向互动阻断 | 拉黑/举报兜底，AC-18/19 可验 | REQ-9 |
| TREQ-19 | 约遛 | POST /walks、GET /walks、/walks/{id}/cancel、apply、withdraw、check-in、/walks/{id}/applications、/walks/applications/{id}/confirm、/walks/{id}/comments；仅狗可发起 | 发起/筛选/报名/确认/签到闭环，AC-14/15/16/17 可验 | REQ-7/8 |
| TREQ-20 | 约遛状态机 | 邀约+报名双实体建模；状态迁移与定时任务（每分钟扫描到期邀约） | 取消/撤回/过期/签到/爽约异常闭环，AC-33/34/35/36/37/38 可验 | REQ-8 |
| TREQ-21 | 后台管理 | GET /admin/pets、/admin/pets/{id}、/admin/walks、/admin/walks/{id}；按用户名/手机号检索，区域/种类/品种（宠物）与区域/发起人/时间/状态（约遛）筛选；admin 角色绕过可见性裁剪 | 后台检索/筛选/私密可见，AC-39～46 可验 | REQ-10 |
| TREQ-22 | 站内通知 | 通知表 + 站内信列表；被关注/被点赞评论/约遛报名确认/取消/撤回触发 | 若本期范围调整则不阻断其余切片 | REQ-5/8（可选） |

约遛生命周期状态机（TREQ-20 的对外状态，异常闭环已在技术设计中完整建模[^ref-1]）：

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

### 四、非功能需求

| 编号 | 类别 | 技术需求 | 完成定义（DoD） |
| --- | --- | --- | --- |
| NFR-1 | 安全 | 密码 BCrypt 哈希；access/refresh 双令牌 + 服务端吊销；后端强制鉴权 | 无未鉴权可访问的受保护接口；令牌可吊销 |
| NFR-2 | 性能 | 信息流时间倒序 + 分页；点赞/评论不阻塞主流程 | 分页接口返回 PageResult 形态，首屏无全表扫描 |
| NFR-3 | 可观测 | 复用 actuator health/info；结构化日志 + 请求 trace id；错误码统一 | 异常可经 trace id 定位到单次请求 |
| NFR-4 | 兼容与回滚 | 纯新增迁移向后兼容；demo todo/items 退役无旧消费者 | 代码可回滚到上一版本而不受新表影响 |
| NFR-5 | 并发幂等 | 约遛定时任务过期/爽约判定用乐观锁或唯一约束防重复迁移 | 并发扫描不产生重复状态迁移 |

### 五、实施与验证

| 切片 | 覆盖技术需求 | 验证命令/证据 |
| --- | --- | --- |
| S1 地基 | TREQ-1～6、TREQ-7 | 后端 mvn test；前端 npm run test:unit；手工 POST /auth/login 返回 code=0 |
| S2 宠物 | TREQ-8、TREQ-15 | pet 服务单测 + 控制器集成测试（H2） |
| S3 动态 | TREQ-9、TREQ-16 | post 服务单测 + 可见性裁剪用例 |
| S4 关注 | TREQ-10、TREQ-17、TREQ-18 | follow 状态机单测 + block/report 单测 |
| S5 约遛 | TREQ-11、TREQ-19、TREQ-20 | walk 状态迁移单测（覆盖取消/撤回/过期/签到/爽约） |
| S6 举报 | TREQ-12、TREQ-18 | report 单测 |
| S7 后台 | TREQ-21 | admin 集成测试（检索/组合筛选/私密可见） |
| S8 收尾 | TREQ-6、TREQ-13、NFR-4 | 前端 npm run test:e2e（登录→建档→发动态→关注→约遛组局→签到→后台） |

追溯关系：TREQ-15↔REQ-1/2，TREQ-16↔REQ-3/4/6，TREQ-17↔REQ-5，TREQ-18↔REQ-9，TREQ-19/20↔REQ-7/8，TREQ-21↔REQ-10；横切 TREQ-1～6 支撑全部 REQ。逐条可判定验收标准以需求清单的 AC 为唯一真源。

### 六、待确认

以下业务层未拍板项不改变本清单编号，仅影响对应项的 DoD 细节（来源同技术设计的待确认与风险）：

- 举报审核流程与时效 → TREQ-18 的 report 后续状态流转
- 注册方式（手机号验证码 + 第三方登录）→ TREQ-7 的 users 表是否新增第三方绑定字段
- 宠物数量上限、单条动态照片上限 9 张 → TREQ-16 的上限常量取值
- 站内通知是否纳入本期 → TREQ-22 的启用与否
- 头像/相册文件存储（本地 vs 对象存储）→ TREQ-8 的 URL 字段的外部依赖

## 参考资料

[^ref-1]: [技术设计（docs/04-technical-design.md）](artifact:pets-management/docs/04-technical-design.md)
[^ref-2]: [业务需求清单（docs/requirements.yaml）](artifact:pets-management/docs/requirements.yaml)
[^ref-3]: [业务方案（docs/03-business-design.md）](artifact:pets-management/docs/03-business-design.md)

<!-- fabriq:ai-draft -->
