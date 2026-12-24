---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-todo-controller-create
kind: document
document_type: business-rule
title: 待办事项 · 提交待办事项标题 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-todo-controller-create
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.353Z'
  source_revision: a2c7244b77b45fa10ffc32d5c1419c54250ac006f042c858c3fad1aba608f447
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-create.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-todo-controller-create
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T05:00:53.155Z'
---

# 待办事项 · 提交待办事项标题 · 风险

> 客户端调用方提交待办事项标题后，系统创建一条未完成的待办事项记录并返回其唯一标识与创建信息
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、2 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-create.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

客户端调用方提交待办事项标题后，系统创建一条未完成的待办事项记录并返回其唯一标识与创建信息

## 来源依据

- [todo-controller-create](cdr:behavior/todo-controller-create)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 中 | 创建端点未实施认证与授权校验，任何能访问该端点的调用方都可创建任意待办事项，存在数据被滥用或污染的风险 | 引入认证与授权机制，并校验调用方对待办事项资源范围的创建权限 |
| 低 | 请求体包含 completed 字段但创建用例只读取标题，调用方若期望创建已完成状态的待办事项会得到未完成结果，存在接口语义与调用方预期不一致的风险 | 在接口文档中明确该字段在创建时被忽略，或扩展创建用例以支持初始完成状态 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo）：客户端调用方提交待办事项标题触发创建，该风险规则承载待办事项创建入口 「未认证/授权即创建」与「请求体 completed 字段在创建时被忽略」的风险与语义不一致边界。 归入 topic:todo，因为其 domain_hint 为 domain:pets-management-service:todo（fact 置信度）， 与 topic:todo 职责「承载待办事项业务能力的规则、生命周期与入口行为」一致， 且 topic:todo 的 domain_refs 已包含该领域；它与认证（topic:auth）、条目管理（topic:item）的 业务对象与决策边界无关，不散落到这些 sibling 主题。
