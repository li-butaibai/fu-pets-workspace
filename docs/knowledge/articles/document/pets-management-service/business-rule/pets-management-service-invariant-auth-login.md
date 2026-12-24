---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-auth-login
kind: document
document_type: business-rule
title: 待办事项 · 提交账号密码 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-auth-login
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.260Z'
  source_revision: c9c2bb7016424b1d7b2a5e29b764304654f5fbca7a75fd76998a62c8247ffa29
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-auth-login.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-auth-login
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T04:16:09.345Z'
---

# 待办事项 · 提交账号密码 · 业务不变量

> 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-auth-login.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

## 来源依据

- [auth-login](cdr:behavior/auth-login)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 登录成功后 accessToken 与 refreshToken 必须同时写入本地缓存，认证状态以 accessToken 是否非空为准 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：登录用户在宠物社区前端提交账号密码成功后，需同时持久化 accessToken 与 refreshToken 并以 accessToken 是否非空判定登录态——该业务不变量承载「认证与用户画像」能力中登录成功后的 令牌持久化与状态判定边界，业务对象为登录会话与访问/刷新令牌，直接派生自 behavior auth-login， 与 topic:auth 已收录的登录入口行为、令牌刷新与身份携带规则同属一个决策边界，故复用 topic:auth； 机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，此处按直接 behavior 领域归属归入 auth，与条目管理（topic:item）、待办事项（topic:todo）的业务对象与决策边界无关。
