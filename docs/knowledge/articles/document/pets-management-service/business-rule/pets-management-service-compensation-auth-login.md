---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-compensation-auth-login
kind: document
document_type: business-rule
title: 待办事项 · 提交账号密码 · 补偿规则
repo: pets-management-service
source_id: pets-management-service-compensation-auth-login
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.207Z'
  source_revision: a17b4fb20bad99426f2c20d6e752a567b89453dfcf1b100a6852bf2e343a524b
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-compensation-auth-login.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-compensation-auth-login
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · 提交账号密码 · 补偿规则

> 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 补偿规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-compensation-auth-login.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

## 来源依据

- [auth-login](cdr:behavior/auth-login)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 登录失败（业务码非 0、网络异常或请求取消）时不持久化任何令牌，保持未登录状态 |
