---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-todo-controller-update
kind: document
document_type: business-rule
title: 待办事项 · 提交新的标题与完成状态 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-todo-controller-update
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.304Z'
  source_revision: 118f900de52c31f26cdb2235fd01bf04171f5f8fd198549a136fa4d518821d1f
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-update.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-todo-controller-update
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T04:33:12.989Z'
---

# 待办事项 · 提交新的标题与完成状态 · 业务不变量

> 调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 2 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-update.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项

## 来源依据

- [todo-controller-update](cdr:behavior/todo-controller-update)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 更新采用整体替换语义，标题与完成状态均被设置为请求中的新值，其余属性（唯一标识、创建时间）保持不变 |
| 2 | 查找、更新与保存在单个事务边界内完成，保证不会出现半更新状态 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo）：调用方按唯一标识提交新的标题与完成状态来更新一条已存在的待办事项， 承载的是待办事项「更新」操作的整体替换语义与事务不变量。该文章由 behavior todo-controller-update 派生，domain_hint 归属 domain:pets-management-service:todo（fact，behavior-signal），与既有 topic:todo 的 domain_refs 完全一致，属于同一业务能力「待办事项增删改查」下的更新分支，因此直接复用 topic:todo 而非新建目录；它与 topic:item（宠物社区前端 Item 条目管理）、topic:auth（认证与用户画像） 的业务对象与决策边界不同，不散落到这些 sibling 主题。
