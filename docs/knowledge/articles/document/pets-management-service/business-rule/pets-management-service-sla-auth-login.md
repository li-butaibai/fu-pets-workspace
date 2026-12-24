---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-sla-auth-login
kind: document
document_type: business-rule
title: 待办事项 · 提交账号密码 · 时效规则
repo: pets-management-service
source_id: pets-management-service-sla-auth-login
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.460Z'
  source_revision: 72f143b3af27a8f7991581b48684be78b19eb9baf6c5e2a70b5e9d2f6e8a947a
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-sla-auth-login.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-sla-auth-login
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T06:24:28.362Z'
---

# 待办事项 · 提交账号密码 · 时效规则

> 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 时效规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-sla-auth-login.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

## 来源依据

- [auth-login](cdr:behavior/auth-login)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 登录请求默认超时为 VITE_API_TIMEOUT（缺省 15000 毫秒），并受统一重试与指数退避策略约束 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：未登录访客在宠物社区前端提交账号密码触发登录时，登录请求默认超时为 VITE_API_TIMEOUT（缺省 15000 毫秒）并受统一重试与指数退避策略约束——该时效规则直接派生自 behavior auth-login（领域 domain:pets-community:auth），承载「认证与用户画像」业务能力中登录请求的时序与失败恢复边界，与 topic:auth 的职责（登录、令牌刷新、身份携带）一致，故归入 topic:auth；它与条目管理（topic:item）、待办事项（topic:todo）的业务对象与决策边界无关。机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，此处按直接 behavior 领域归属归入 auth。
