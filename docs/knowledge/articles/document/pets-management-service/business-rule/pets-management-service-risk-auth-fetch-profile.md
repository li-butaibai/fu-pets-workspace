---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-auth-fetch-profile
kind: document
document_type: business-rule
title: 待办事项 · 获取用户画像 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-auth-fetch-profile
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.310Z'
  source_revision: e54bef54fecbbd02438a6fef2529cb9f35c4eb05c547919aa6f92e1f9c692004
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-auth-fetch-profile.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-auth-fetch-profile
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T04:35:39.158Z'
---

# 待办事项 · 获取用户画像 · 风险

> 已登录用户获取当前用户画像，前端据此展示个人资料与身份信息
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、1 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-auth-fetch-profile.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

已登录用户获取当前用户画像，前端据此展示个人资料与身份信息

## 来源依据

- [auth-fetch-profile](cdr:behavior/auth-fetch-profile)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 低 | 画像查询依赖后端认证服务与访问令牌有效性；若令牌刷新失败，前端无法取得用户画像，身份信息展示会失败或退化为未登录态 | 由统一 HTTP 封装的 401 刷新与错误监控插件兜底，并在界面层对画像获取失败提供降级展示 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：已登录用户在宠物社区前端发起当前用户画像获取时，画像查询依赖后端认证服务与访问令牌有效性，令牌刷新失败会导致身份信息展示失败或退化为未登录态——该风险承载「认证与用户画像」能力中「获取当前画像」的失败与降级边界，业务对象为用户画像与访问令牌，直接派生自 behavior auth-fetch-profile，与 topic:auth 的职责（登录、令牌刷新、当前用户画像获取）一致，故归入 topic:auth；机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，此处按直接 behavior 领域归属（domain:pets-community:auth）归入 auth，与条目管理（topic:item）、待办事项（topic:todo）的业务对象与决策边界无关，不散落到这些 sibling 主题。
