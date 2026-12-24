---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-todo-controller-find-all
kind: document
document_type: business-rule
title: 待办事项 · 查询全部待办事项 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-todo-controller-find-all
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.365Z'
  source_revision: 227187bc9e7ed0b964c9f5aeec4a3e1f0e59cdab42cbe398bffa98b697f1986d
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-find-all.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-todo-controller-find-all
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T06:04:07.222Z'
---

# 待办事项 · 查询全部待办事项 · 风险

> 客户端调用方查询全部待办事项时，系统返回所有待办事项的标题、完成状态与创建时间等详情的列表
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、2 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-find-all.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

客户端调用方查询全部待办事项时，系统返回所有待办事项的标题、完成状态与创建时间等详情的列表

## 来源依据

- [todo-controller-find-all](cdr:behavior/todo-controller-find-all)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 高 | 查询端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可读取全部待办事项，存在信息泄露风险 | 引入认证与授权机制，并在查询前校验调用方权限 |
| 中 | 查询无分页与数量上限，一次性加载全部待办事项，当数据量增大时可能导致响应变慢或占用较多内存 | 引入分页、数量上限或流式返回机制，控制单次返回的数据量 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：该文章承载「查询全部待办事项」入口的风险规则：客户端调用方查询全部待办事项时， 查询端点未实施认证授权导致信息泄露、无分页导致性能退化的风险。业务对象为待办事项（Todo）， 直接派生自待办事项域 behavior todo-controller-find-all（domain:pets-management-service:todo，fact）， 与 topic:todo 已收录的 Todo 五个 CRUD 入口同属一个业务对象与决策边界，故复用 topic:todo 而不另立主题； 它与认证与用户画像（topic:auth）、条目管理（topic:item）的业务对象与决策边界无关，不散落到这些 sibling 主题。
