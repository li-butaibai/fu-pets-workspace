---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-item-create-item
kind: document
document_type: business-rule
title: 待办事项 · 提交条目信息 · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-item-create-item
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.228Z'
  source_revision: bf6f2486660b74a27462ac3dadac030dd5a8d136be2006744c5da0db1e203c5f
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-item-create-item.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-item-create-item
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · 提交条目信息 · 业务规则

> 成员提交条目信息后，前端调用条目创建接口，成功后返回新建的条目
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-item-create-item.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

成员提交条目信息后，前端调用条目创建接口，成功后返回新建的条目

## 来源依据

- [item-create-item](cdr:behavior/item-create-item)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 创建条目以 POST /items 提交 ItemPayload 请求体，返回类型为 Item；业务校验与持久化均由后端完成，前端入口不改变提交数据 |
