---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-todo-controller-find-by-id
kind: document
document_type: business-rule
title: 待办事项 · 查询已存在的待办事项 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-todo-controller-find-by-id
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.298Z'
  source_revision: 51f32ecc1e9c1343dd12bc2f9a5dc6da3353f36cf7e734babf196f9d818d9d8f
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-find-by-id.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-todo-controller-find-by-id
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T04:30:51.673Z'
---

# 待办事项 · 查询已存在的待办事项 · 业务不变量

> 调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-find-by-id.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情

## 来源依据

- [todo-controller-find-by-id](cdr:behavior/todo-controller-find-by-id)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 查询为只读操作，不修改待办事项的任何持久化数据 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo）：调用方按唯一标识查询一条已存在的待办事项，成功后返回其标题、完成状态与创建时间等详情，核心规则强调查询为只读操作、不修改任何持久化数据。该业务不变量承载「待办事项」能力中查询操作分支的决策边界，与 topic:todo 已收录的创建、更新、删除等 CRUD 入口同属一个业务对象与决策边界，因此复用 topic:todo 作为主要归属，而非为单个查询操作另建目录；它与条目管理（topic:item）、认证与用户画像（topic:auth）的业务对象不同，不散落到这些 sibling 主题。
