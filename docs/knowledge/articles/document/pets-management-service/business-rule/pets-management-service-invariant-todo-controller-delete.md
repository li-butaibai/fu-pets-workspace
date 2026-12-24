---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-todo-controller-delete
kind: document
document_type: business-rule
title: 待办事项 · 删除已存在的待办事项 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-todo-controller-delete
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.280Z'
  source_revision: a57569091906532d0c899091c6139af5a744e77719077203a03ee11adcadc796
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-delete.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-todo-controller-delete
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T04:26:15.214Z'
---

# 待办事项 · 删除已存在的待办事项 · 业务不变量

> 调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-delete.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容

## 来源依据

- [todo-controller-delete](cdr:behavior/todo-controller-delete)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 删除在单个事务边界内完成，先确认目标存在再执行删除，保证不会出现半删除或删除不存在记录的状态 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象是待办事项（Todo）；调用方按唯一标识删除一条已存在的待办事项时，系统在单事务边界内先确认目标存在再执行删除并返回 204 无内容，保证不出现半删除或删除不存在记录的状态。该业务不变量承载「待办事项」删除操作的原子性与数据一致性边界，与 topic:todo 已收录的创建、查询、更新、删除入口行为同属一个业务对象与决策边界，因此归入「待办事项」；它与认证与用户画像（topic:auth）、条目管理（topic:item）的业务对象和决策边界无关，不散落到这些 sibling 主题。
