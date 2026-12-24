---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-compensation-storage-get
kind: document
document_type: business-rule
title: 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 补偿规则
repo: pets-management-service
source_id: pets-management-service-compensation-storage-get
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.215Z'
  source_revision: 678788a998f8aa1add36a5ec8d36b3081c76e0aa42c6007a3d39b99916a95d2e
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-compensation-storage-get.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-compensation-storage-get
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T03:39:56.363Z'
---

# 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 补偿规则

> 前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 补偿规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-compensation-storage-get.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值

## 来源依据

- [storage-get](cdr:behavior/storage-get)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 条目已过期或数据无法解析时，从本地存储移除该条目并返回空，保持缓存自清洁 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：平台前端应用在本地缓存读取模块中读取带过期时间的持久化条目（主要为登录令牌 TOKEN_KEY / REFRESH_TOKEN_KEY）， 条目过期或数据损坏时自动移除该条目并返回空，保持缓存自清洁。该补偿规则直接由 behavior storage-get 派生， storage-get 属于 domain:pets-community:auth（支撑登录令牌读取与认证状态判断），与 topic:auth 的职责 （登录、令牌刷新、身份携带）一致，故归入 topic:auth；它与条目管理（topic:item）、待办事项（topic:todo） 的业务对象与决策边界无关，不散落到这些 sibling 主题。机器 domain_hint 因 pets-management-service 仓库 唯一落地域为 todo 而误标，此处按直接 behavior 领域归属归入 auth。
