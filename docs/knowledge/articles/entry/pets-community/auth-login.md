---
schema_version: 2
id: entry:pets-community:auth-login
kind: entry
title: 认证与用户画像 · 提交账号密码
repo: pets-community
entry_id: auth-login
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:44:46.516Z'
  source_revision: 58661f954239135cab4ac1de3ad82e1fb3bbce1692c437d9143bea2ae6baf695
  source_files:
    - path: src/api/auth.ts
      symbols:
        - login
  evidence_refs:
    - behavior:auth-login
    - entry:auth-login
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T01:58:55.346Z'
---

# 认证与用户画像 · 提交账号密码

> 认证与用户画像中的“提交账号密码”：前端收到后端返回的 accessToken 与 refreshToken。
> 所属领域：认证与用户画像（auth · inference） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 平台用户（未登录访客）在“用户希望访问宠物社区的受保护功能（如个人画像、条目管理）时，通过登录界面提交账号密码完成身份认证”中触发“提交账号密码”，前端收到后端返回的 accessToken 与 refreshToken。状态推进到“已登录”。 |
| 业务 / 运营 | 该能力包含 5 个业务动作、5 条显式规则和 3 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api login；影响 2 个数据对象，0 个事件，包含 2 个下游调用。 |

### 领域定位

提供登录、令牌刷新与当前用户画像获取的前端能力。

## 业务结论

用户在宠物社区前端输入账号与密码并提交登录。前端将凭证发送到后端认证接口；后端校验凭证，成功时返回访问令牌与刷新令牌，前端将两个令牌保存到本地缓存并标记为已登录，后续受保护请求自动携带访问令牌以证明身份。若后端校验失败、网络异常或请求取消，前端提示错误且不保存任何令牌，用户保持未登录状态。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 平台用户（未登录访客） |
| 触发场景 | 用户希望访问宠物社区的受保护功能（如个人画像、条目管理）时，通过登录界面提交账号密码完成身份认证。 |
| 进入条件 | - 用户持有后端认可的账号与密码凭证<br>- 后端认证接口经 VITE_API_BASE_URL 注入的基址可达<br>- 后端登录接口遵循统一返回体约定，code 为 0 表示成功 |

## 业务主线

```mermaid
flowchart LR
  actor["平台用户（未登录访客）"]
  s1["提交登录凭证"]
  actor --> s1
  s2["发起登录请求"]
  s1 --> s2
  s3["后端校验凭证"]
  s2 --> s3
  s4["持久化令牌"]
  s3 --> s4
  s5["进入已登录态"]
  s4 --> s5
```

1. 提交登录凭证：用户输入账号与密码，前端将其组装为登录凭证负载
2. 发起登录请求：经统一 HTTP 封装以 POST /auth/login 发送到后端，请求基址由 VITE_API_BASE_URL 按环境注入
3. 后端校验凭证：后端校验账号与密码，成功时返回 code 为 0 及访问令牌与刷新令牌，失败时返回非 0 业务码
4. 持久化令牌：前端将访问令牌与刷新令牌同时写入本地缓存，认证状态置为已登录
5. 进入已登录态：应用标记已登录，后续受保护请求自动携带访问令牌，用户可访问受保护页面

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 登录凭证经统一 HTTP 封装以 POST /auth/login 提交；后端返回体 code 不为 0 视为登录失败，前端提示错误且不进入已登录状态 |
| 不变量 | 登录成功后 accessToken 与 refreshToken 必须同时写入本地缓存，认证状态以 accessToken 是否非空为准 |
| 权限 | 本地已存在访问令牌时，请求拦截器自动为请求附加 Authorization: Bearer <accessToken> 头，用于后续受保护接口的身份携带 |
| 时效 | 登录请求默认超时为 VITE_API_TIMEOUT（缺省 15000 毫秒），并受统一重试与指数退避策略约束 |
| 补偿 | 登录失败（业务码非 0、网络异常或请求取消）时不持久化任何令牌，保持未登录状态 |

## 状态与结果

```mermaid
stateDiagram-v2
  state "未登录" as from_state
  state "已登录" as to_state
  from_state --> to_state
```

业务对象：用户登录会话

完成后应满足：

- 前端收到后端返回的 accessToken 与 refreshToken
- accessToken 与 refreshToken 持久化到本地缓存，应用进入已登录状态
- 后续请求自动携带 Bearer accessToken 以证明身份

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 高 | 访问令牌与刷新令牌明文持久化在本地缓存（localStorage），可被同源前端脚本读取，存在 XSS 令牌泄露与账户冒用风险 | 改用 HttpOnly Cookie 承载令牌，或配合严格 CSP 与短期令牌降低暴露面 |
| 中 | 仓库 README 快速开始写死演示账号 admin/123456，若上线未替换，存在默认口令风险 | 部署前强制替换或禁用默认演示凭证 |
| 中 | 认证状态仅由前端本地访问令牌存在性判断（isAuthenticated），前端静态路由守卫可被绕过或篡改，真正的访问控制仍须由后端强制 | 后端对每个受保护接口执行令牌校验与授权，前端守卫仅作为体验优化 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| 后端返回体 code 不为 0 时，统一请求封装抛出 AppHttpError 并通过反馈组件提示错误信息 | 行为分析记录的异常路径 |
| 网络异常或超时（默认 15000 毫秒）时归一化为 AppHttpError 并提示，不写入令牌 | 行为分析记录的异常路径 |
| 请求被取消（ERR_CANCELED）时返回 AppHttpError(-1, 请求已取消) | 行为分析记录的异常路径 |

回滚与补偿边界：登录失败时不写入令牌，认证状态保持未登录

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:auth-login](cdr:behavior/auth-login) |
| 入口 | [entry:auth-login](cdr:entry/auth-login) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-community | [src/api/auth.ts](code:pets-community/src/api/auth.ts#L4) | login | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-community | [src/api/auth.ts](code:pets-community/src/api/auth.ts#L4) | 4 |
| pets-community | [src/stores/auth.ts](code:pets-community/src/stores/auth.ts#L16) | 16 |
| pets-community | [src/utils/http/index.ts](code:pets-community/src/utils/http/index.ts#L101) | 101 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | payload (LoginPayload) | 登录凭证负载；具体字段未在本仓库源码中定义，推断包含账号与密码，与演示账号 admin/123456 一致 |
| 输出 | LoginResult | 登录结果，包含 accessToken 与 refreshToken，由 setTokens(result.accessToken, result.refreshToken) 证实 |

### 数据影响

| 数据对象 | 操作 | 说明 |
| --- | --- | --- |
| TOKEN_KEY | set | 将访问令牌写入本地缓存（localCache，底层为 localStorage） |
| REFRESH_TOKEN_KEY | set | 将刷新令牌写入本地缓存（localCache，底层为 localStorage） |

### 下游实现

- 调用：[request](code:pets-community/src/utils/http/index.ts#L101) (http)
- 调用：[setTokens](code:pets-community/src/stores/auth.ts#L16) (in-process)

## 相关

- 行为模型：[[cdr:behavior/auth-login]]
- 入口：[[cdr:entry/auth-login]]

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：业务对象为用户登录会话（accessToken/refreshToken 凭证）：平台用户（未登录访客）在需要访问受保护功能（个人画像、条目管理）时通过登录界面提交账号密码完成身份认证，前端持久化访问令牌与刷新令牌并进入已登录态。该入口是「认证与用户画像」业务域中登录能力的核心操作，与 topic:auth 已承载的当前用户画像获取、令牌刷新同属认证域；与条目管理、待办事项主题边界清晰，因此直接归入现有 topic:auth 而非新建目录。
