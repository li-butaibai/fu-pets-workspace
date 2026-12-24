---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-todo-controller-update
kind: document
document_type: business-rule
title: 待办事项 · 提交新的标题与完成状态 · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-todo-controller-update
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.255Z'
  source_revision: af379eff3d79ba008447160d02604f22124a5302949e0e84faf962791e845fe0
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-todo-controller-update.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-todo-controller-update
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T04:13:12.843Z'
---

# 待办事项 · 提交新的标题与完成状态 · 业务规则

> 调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 3 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-todo-controller-update.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项

## 来源依据

- [todo-controller-update](cdr:behavior/todo-controller-update)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 更新目标必须先存在——按标识查找不到待办事项时，更新被拒绝并返回 404 资源不存在，不会新建记录 |
| 2 | 标题为必填项且长度不超过 200 字符——不满足时请求被拒绝并返回 400，待办事项保持不变 |
| 3 | 完成状态字段缺省（未传）时按「未完成」处理——仅更新标题而不显式传 completed 会把该待办事项标记为未完成 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo）：调用方按唯一标识提交新的标题与完成状态以更新一条已存在的待办事项，该规则承载更新待办事项时「目标必须存在」「标题必填且不超过 200 字符」「完成状态缺省视为未完成」等约束边界，直接派生自 behavior todo-controller-update，与 topic:todo 已收录的待办事项创建、查询、更新、删除入口行为同属一个业务对象与决策边界，故归入 topic:todo；它与条目管理（topic:item）、认证与用户画像（topic:auth）的业务对象与决策边界不同，不散落到这些 sibling 主题。
