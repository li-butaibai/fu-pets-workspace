---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-todo-controller-delete
kind: document
document_type: business-rule
title: 待办事项 · 删除已存在的待办事项 · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-todo-controller-delete
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.250Z'
  source_revision: 37e385acd040af137af70b64985c0cb4f732c7cb411fc66de4be012417668688
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-todo-controller-delete.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-todo-controller-delete
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · 删除已存在的待办事项 · 业务规则

> 调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 3 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-todo-controller-delete.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容

## 来源依据

- [todo-controller-delete](cdr:behavior/todo-controller-delete)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 删除目标必须先存在——按标识查找不到待办事项时，删除被拒绝并返回 404 资源不存在，不会静默成功 |
| 2 | 删除仅移除与指定标识匹配的那一条待办事项，采用先查后删，避免误删其他记录 |
| 3 | 删除不具备幂等性——对已删除的待办事项再次删除会返回 404 资源不存在，而非重复成功 |
