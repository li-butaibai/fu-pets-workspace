---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-authorization-todo-controller-find-by-id
kind: document
document_type: business-rule
title: 待办事项 · 查询已存在的待办事项 · 权限规则
repo: pets-management-service
source_id: pets-management-service-authorization-todo-controller-find-by-id
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.201Z'
  source_revision: b47baf98fb837067fb07287d397f9406ea3eb6e4ee4a729b65c9dd7d3b90cfde
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-find-by-id.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-authorization-todo-controller-find-by-id
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T03:11:54.489Z'
---

# 待办事项 · 查询已存在的待办事项 · 权限规则

> 调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 权限规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-find-by-id.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情

## 来源依据

- [todo-controller-find-by-id](cdr:behavior/todo-controller-find-by-id)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 查询端点未实施认证与授权校验，任何能访问该端点的调用方都可以读取任意待办事项详情 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：该权限规则描述调用方（任何能访问查询端点的请求方）按唯一标识查询一条已存在的待办事项时的访问边界：查询端点未实施认证与授权校验，任何可访问该端点的调用方都能读取任意待办事项详情。 业务对象为待办事项（Todo），核心能力是待办事项查询的权限边界，直接派生自 behavior todo-controller-find-by-id，领域归属为 domain:pets-management-service:todo， 与 topic:todo 承载的待办事项创建、查询、更新与删除规则和入口行为一致，故归入 topic:todo。 它与 topic:item（pets-community 前端条目 Item 管理）及 topic:auth（认证与用户画像）的业务对象与决策边界不同，不应散落到这些 sibling 主题。
