---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-todo-controller-delete
kind: document
document_type: business-rule
title: 待办事项 · 删除已存在的待办事项 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-todo-controller-delete
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.359Z'
  source_revision: ae628c3ebe5bf9d906a43b2ad48447a51e2eff5dfe027cbc6f9f26da32649026
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-delete.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-todo-controller-delete
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T05:57:38.089Z'
---

# 待办事项 · 删除已存在的待办事项 · 风险

> 调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、2 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-delete.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容

## 来源依据

- [todo-controller-delete](cdr:behavior/todo-controller-delete)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 高 | 删除端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可删除任意待办事项，存在越权删除数据的风险 | 引入认证与授权机制，并在删除前校验调用方对目标待办事项的归属权 |
| 中 | 删除为物理删除，无软删除或回收站机制，误删后数据不可恢复 | 考虑软删除（标记删除）或引入审计日志与回收站，或对删除操作增加二次确认 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：调用方（待办事项使用者）按唯一标识删除一条已存在的待办事项，成功后该待办事项被移除并返回 204 无内容；该风险规则承载「删除待办事项」入口的两项风险——删除端点未做认证/授权/归属校验导致任意调用方可越权删除（高）、物理删除无软删除或回收站导致误删不可恢复（中）。业务对象为 Todo，直接派生自 behavior todo-controller-delete，其领域归属 domain:pets-management-service:todo 与 topic:todo 的职责（待办事项创建、查询、更新、删除）完全一致，故作为主目录归入 topic:todo；它与条目管理（topic:item）、认证与用户画像（topic:auth）的业务对象与决策边界无关。
