---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-storage-get
kind: document
document_type: business-rule
title: 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-storage-get
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.246Z'
  source_revision: 8cf14f099f59497416403728c0d50122e2f64504885204364b2ddb47734f8464
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-storage-get.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-storage-get
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 业务规则

> 前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-storage-get.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值

## 来源依据

- [storage-get](cdr:behavior/storage-get)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 读取值必须为以 expiresAt 标注时效的信封结构，expiresAt 为空表示该条目永不过期 |
