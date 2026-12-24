---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-auth-fetch-profile
kind: document
document_type: business-rule
title: 待办事项 · 获取用户画像 · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-auth-fetch-profile
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.219Z'
  source_revision: ba13d06a3531417da6bbf72d5419e0b850390b6727d4be7a524e5a1dcb0f3a14
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-auth-fetch-profile.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-auth-fetch-profile
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T03:44:03.011Z'
---

# 待办事项 · 获取用户画像 · 业务规则

> 已登录用户获取当前用户画像，前端据此展示个人资料与身份信息
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 2 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-auth-fetch-profile.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

已登录用户获取当前用户画像，前端据此展示个人资料与身份信息

## 来源依据

- [auth-fetch-profile](cdr:behavior/auth-fetch-profile)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 画像查询以当前登录会话对应的用户为对象，前端不传入任意用户标识，返回的是登录者本人的画像 |
| 2 | 画像请求必须经统一 HTTP 封装发起，以保留访问令牌携带、取消与 401 自动刷新语义 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：已登录用户在宠物社区获取当前用户画像时，画像查询以当前登录会话为对象、前端不传入任意用户标识、返回登录者本人的画像，且请求必须经统一 HTTP 封装发起以保留访问令牌携带、取消与 401 自动刷新语义——该业务规则承载「认证与用户画像」能力中「获取当前用户画像」的边界，业务对象为用户画像（Profile/User），直接派生自 behavior auth-fetch-profile；机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，按直接 behavior 领域归属归入 topic:auth，与条目管理（topic:item）、待办事项（topic:todo）的业务对象与决策边界无关。
