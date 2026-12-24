---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-authorization-todo-controller-find-all
kind: document
document_type: business-rule
title: 待办事项 · 查询全部待办事项 · 权限规则
repo: pets-management-service
source_id: pets-management-service-authorization-todo-controller-find-all
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.197Z'
  source_revision: 0c9bd7a23d888ac2df88569a40f74d5b049df5644390e216e91b3385e2577d12
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-find-all.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-authorization-todo-controller-find-all
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T03:06:59.338Z'
---

# 待办事项 · 查询全部待办事项 · 权限规则

> 客户端调用方查询全部待办事项时，系统返回所有待办事项的标题、完成状态与创建时间等详情的列表
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 权限规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-authorization-todo-controller-find-all.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

客户端调用方查询全部待办事项时，系统返回所有待办事项的标题、完成状态与创建时间等详情的列表

## 来源依据

- [todo-controller-find-all](cdr:behavior/todo-controller-find-all)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 查询端点未实施认证与授权校验，任何能访问该端点的调用方都可读取全部待办事项 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：待办事项（Todo）业务对象：调用方（任何能访问该查询端点的客户端）触发「查询全部待办事项」场景时，该端点未实施认证与授权校验、可读取全部待办事项——这是 Todo 查询能力的权限边界规则，直接派生自 pets-management-service 的 behavior todo-controller-find-all，其 domain_hint（domain:pets-management-service:todo，fact）与 topic:todo（待办事项）的职责一致，故归入该主题；它不涉及 pets-community 的条目管理（topic:item）或认证与用户画像（topic:auth）等 sibling，业务对象与决策边界无关。
