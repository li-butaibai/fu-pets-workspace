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
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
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
