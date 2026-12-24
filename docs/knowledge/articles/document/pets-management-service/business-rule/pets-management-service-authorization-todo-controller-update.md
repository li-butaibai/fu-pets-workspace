---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-authorization-todo-controller-update
kind: document
document_type: business-rule
title: 待办事项 · 提交新的标题与完成状态 · 权限规则
repo: pets-management-service
source_id: pets-management-service-authorization-todo-controller-update
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.204Z'
  source_revision: 9acd783999c9ac48848176b3abcdb0c2014cd0552bc245504df9c609548adade
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-update.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-authorization-todo-controller-update
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T03:15:06.560Z'
---

# 待办事项 · 提交新的标题与完成状态 · 权限规则

> 调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 权限规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-update.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项

## 来源依据

- [todo-controller-update](cdr:behavior/todo-controller-update)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 更新端点未实施认证与授权校验，任何能访问该端点的调用方都可以修改任意待办事项 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo）：调用方按唯一标识提交新的标题与完成状态以更新一条已存在的待办事项，该权限规则揭示「更新端点未实施认证与授权校验，任何能访问该端点的调用方都可修改任意待办事项」的权限边界风险。该规则直接派生自 behavior todo-controller-update，属于 topic:todo 已承载的待办事项增删改查能力中「更新」操作的分支权限规则，与认证与用户画像（topic:auth）、条目管理（topic:item）的业务对象和决策边界无关，故复用 topic:todo 而不新建目录。
