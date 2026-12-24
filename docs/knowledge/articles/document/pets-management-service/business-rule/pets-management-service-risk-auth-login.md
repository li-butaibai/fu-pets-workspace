---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-auth-login
kind: document
document_type: business-rule
title: 待办事项 · 提交账号密码 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-auth-login
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.315Z'
  source_revision: c2cef64db7eecfa107f0aa12a3e9021697827881ae2065db9f85ca086b210dec
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-auth-login.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-auth-login
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · 提交账号密码 · 风险

> 用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、3 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-auth-login.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

用户在宠物社区前端提交账号密码后，后端校验凭证并返回访问令牌与刷新令牌，前端持久化令牌并进入已登录状态

## 来源依据

- [auth-login](cdr:behavior/auth-login)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 高 | 访问令牌与刷新令牌明文持久化在本地缓存（localStorage），可被同源前端脚本读取，存在 XSS 令牌泄露与账户冒用风险 | 改用 HttpOnly Cookie 承载令牌，或配合严格 CSP 与短期令牌降低暴露面 |
| 中 | 仓库 README 快速开始写死演示账号 admin/123456，若上线未替换，存在默认口令风险 | 部署前强制替换或禁用默认演示凭证 |
| 中 | 认证状态仅由前端本地访问令牌存在性判断（isAuthenticated），前端静态路由守卫可被绕过或篡改，真正的访问控制仍须由后端强制 | 后端对每个受保护接口执行令牌校验与授权，前端守卫仅作为体验优化 |
