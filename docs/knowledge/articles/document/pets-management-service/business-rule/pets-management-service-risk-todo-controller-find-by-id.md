---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-todo-controller-find-by-id
kind: document
document_type: business-rule
title: 待办事项 · 查询已存在的待办事项 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-todo-controller-find-by-id
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.448Z'
  source_revision: 5092217d56a4d54baa9198f429aa5ee8f0b953b4481ca5fc982e306c029676a0
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-find-by-id.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-todo-controller-find-by-id
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T06:12:32.314Z'
---

# 待办事项 · 查询已存在的待办事项 · 风险

> 调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、1 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-find-by-id.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识查询一条已存在的待办事项，成功后返回该待办事项的标题、完成状态与创建时间等详情

## 来源依据

- [todo-controller-find-by-id](cdr:behavior/todo-controller-find-by-id)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 高 | 查询端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可读取任意待办事项详情，存在越权读取与信息泄露的风险 | 引入认证与授权机制，并在查询前校验调用方对目标待办事项的归属权 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：调用方（可访问该查询端点的任意客户端）按唯一标识查询一条已存在的待办事项（业务对象 Todo），系统返回其标题、完成状态与创建时间详情；该风险指出查询端点未实施认证、授权或归属校验，存在越权读取与信息泄露风险。该风险规则直接派生自 behavior todo-controller-find-by-id，业务对象与决策边界同属「待办事项」能力，因此复用 topic:todo；它与条目管理（topic:item）、认证与用户画像（topic:auth）的业务对象不同，无归属争议。
