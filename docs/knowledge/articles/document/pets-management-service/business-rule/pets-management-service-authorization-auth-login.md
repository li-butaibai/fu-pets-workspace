---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-authorization-auth-login
kind: document
document_type: business-rule
title: 待办事项 · 提交账号密码 · 权限规则
repo: pets-management-service
source_id: pets-management-service-authorization-auth-login
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.179Z'
  source_revision: 4b70687b339851dfeff612862e2b80cfb08981324f6e88bd794af49afdc9d6ca
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-authorization-auth-login.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-authorization-auth-login
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T02:37:41.470Z'
---

# 待办事项 · 提交账号密码 · 权限规则

> 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 权限规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-authorization-auth-login.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

## 来源依据

- [auth-login](cdr:behavior/auth-login)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 本地已存在访问令牌时，请求拦截器自动为请求附加 Authorization: Bearer <accessToken> 头，用于后续受保护接口的身份携带 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：已登录用户在宠物社区前端提交账号密码完成登录后，系统下发访问令牌与刷新令牌，后续受保护请求由请求拦截器自动附加 Authorization: Bearer <accessToken> 头以证明身份——该规则承载「认证与用户画像」业务能力（登录、令牌刷新、身份携带），直接由 behavior auth-login 派生，其直接领域归属为 domain:pets-community:auth，与 topic:auth 的职责（登录、令牌刷新、当前用户画像获取）一致，故归入 topic:auth；它与条目管理（topic:item）、待办事项（topic:todo）的业务对象与决策边界无关，不散落到这些 sibling 主题。机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，此处按直接 behavior 领域归属归入 auth。
