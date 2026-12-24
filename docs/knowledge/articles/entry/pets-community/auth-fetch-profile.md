---
schema_version: 2
id: entry:pets-community:auth-fetch-profile
kind: entry
title: 认证与用户画像 · 获取用户画像
repo: pets-community
entry_id: auth-fetch-profile
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:44:46.512Z'
  source_revision: fa27f7a4fbde66476173687d804c0233db52f2a3f112453675f19e39e0d1f1e8
  source_files:
    - path: src/api/auth.ts
      symbols:
        - fetchProfile
  evidence_refs:
    - behavior:auth-fetch-profile
    - entry:auth-fetch-profile
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T01:47:23.979Z'
---

# 认证与用户画像 · 获取用户画像

> 认证与用户画像中的“获取用户画像”：前端获得当前登录用户的画像数据并可用于界面渲染。
> 所属领域：认证与用户画像（auth · inference） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 已登录用户在“用户登录后进入个人中心或顶部导航等需要展示当前用户身份信息的场景，前端拉取画像以完成界面渲染”中触发“获取用户画像”，前端获得当前登录用户的画像数据并可用于界面渲染。完成一次可追溯的业务处理。 |
| 业务 / 运营 | 该能力包含 3 个业务动作、2 条显式规则和 1 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api fetchProfile；未记录直接数据写入，0 个事件，包含 1 个下游调用。 |

### 领域定位

提供登录、令牌刷新与当前用户画像获取的前端能力。

## 业务结论

用户在已登录会话中进入需要展示自身身份信息的界面时，应用向后端认证服务发起画像查询，以当前会话令牌所标识的用户为对象读取其画像数据。查询结果返回后，前端据此渲染个人资料、头像与角色等身份信息。若访问令牌已过期，查询会由统一 HTTP 通道在刷新令牌后自动重试，使用户无需重新登录即可继续获取画像。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 已登录用户 |
| 触发场景 | 用户登录后进入个人中心或顶部导航等需要展示当前用户身份信息的场景，前端拉取画像以完成界面渲染 |
| 进入条件 | - 用户已建立登录会话并持有有效的访问令牌<br>- 后端认证服务可用 |

## 业务主线

```mermaid
flowchart LR
  actor["已登录用户"]
  s1["确认用户会话"]
  actor --> s1
  s2["查询当前用户画像"]
  s1 --> s2
  s3["返回画像数据"]
  s2 --> s3
```

1. 确认用户会话：在受保护页面或已登录场景下，以当前会话身份发起画像查询
2. 查询当前用户画像：向后端认证服务请求当前登录用户的画像数据
3. 返回画像数据：前端获得用户画像，供个人中心或身份展示界面渲染

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 画像查询以当前登录会话对应的用户为对象，前端不传入任意用户标识，返回的是登录者本人的画像 |
| 约束 | 画像请求必须经统一 HTTP 封装发起，以保留访问令牌携带、取消与 401 自动刷新语义 |

## 状态与结果

完成后应满足：

- 前端获得当前登录用户的画像数据并可用于界面渲染

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 低 | 画像查询依赖后端认证服务与访问令牌有效性；若令牌刷新失败，前端无法取得用户画像，身份信息展示会失败或退化为未登录态 | 由统一 HTTP 封装的 401 刷新与错误监控插件兜底，并在界面层对画像获取失败提供降级展示 |

## 失败与恢复

回滚与补偿边界：纯查询无状态写入，无需回滚；令牌过期(401)与网络异常由统一 HTTP 封装的重试、取消与刷新机制处理

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:auth-fetch-profile](cdr:behavior/auth-fetch-profile) |
| 入口 | [entry:auth-fetch-profile](cdr:entry/auth-fetch-profile) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-community | [src/api/auth.ts](code:pets-community/src/api/auth.ts#L8) | fetchProfile | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-community | [src/api/auth.ts](code:pets-community/src/api/auth.ts#L8) | 8 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输出 | UserProfile | 当前登录用户的画像数据（含昵称、头像等身份展示字段） |

### 下游实现

- 调用：request（前端 HTTP 封装） (in-process)

## 相关

- 行为模型：[[cdr:behavior/auth-fetch-profile]]
- 入口：[[cdr:entry/auth-fetch-profile]]

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：已登录用户（参与者）进入个人中心或顶部导航等需要展示身份信息的场景（触发场景）时，以当前会话令牌所标识的用户为对象读取画像并供界面渲染（核心能力）。该能力属于「认证与用户画像」业务域（domain:pets-community:auth），当前目录没有承载该域的业务 topic：唯一业务 topic「待办事项」覆盖 pets-management-service 的 Todo 域，与本域业务对象不同；两个平台地图与产品环境 topic 均为 technical root、不承载业务能力。故新建 business 根目录「认证与用户画像」作为该域根，与「待办事项」形成平级 sibling，未来 auth-login 等同一域入口归入本主题。
