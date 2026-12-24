---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-todo-controller-create
kind: document
document_type: business-rule
title: 待办事项 · 提交待办事项标题 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-todo-controller-create
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.275Z'
  source_revision: 580259067d6f25e5284cefb3222bb2ed545ebf593be30939d0fa84005818daf5
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-create.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-todo-controller-create
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T04:23:38.058Z'
---

# 待办事项 · 提交待办事项标题 · 业务不变量

> 客户端调用方提交待办事项标题后，系统创建一条未完成的待办事项记录并返回其唯一标识与创建信息
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 4 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-todo-controller-create.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

客户端调用方提交待办事项标题后，系统创建一条未完成的待办事项记录并返回其唯一标识与创建信息

## 来源依据

- [todo-controller-create](cdr:behavior/todo-controller-create)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 新创建的待办事项初始完成状态固定为未完成，请求体中的 completed 字段在创建时被忽略 |
| 2 | 待办事项的唯一标识由持久化层在保存时自动生成，调用方不能指定 |
| 3 | 待办事项的创建时间由系统在创建时刻确定，调用方不能指定 |
| 4 | 创建在单个事务边界内完成，写入失败时整体回滚，不会留下部分写入的记录 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象为待办事项（Todo），客户端调用方提交待办事项标题触发创建场景；该规则承载创建待办事项的四条业务不变量——初始完成状态固定为未完成、唯一标识与创建时间由系统生成、单事务内写入且失败整体回滚，是待办事项创建能力的关键规则边界。它与 topic:todo 已收录的待办事项查询/创建/更新/删除入口同属同一业务对象与决策边界，故归入「待办事项」；与条目管理（topic:item）、认证与用户画像（topic:auth）的业务对象无关，不散落到这些 sibling 主题。
