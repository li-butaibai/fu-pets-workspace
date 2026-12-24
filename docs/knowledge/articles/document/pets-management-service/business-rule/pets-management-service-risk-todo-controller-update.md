---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-risk-todo-controller-update
kind: document
document_type: business-rule
title: 待办事项 · 提交新的标题与完成状态 · 风险
repo: pets-management-service
source_id: pets-management-service-risk-todo-controller-update
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.453Z'
  source_revision: 0561c7333a43b6a8db81eb58162229949b3c84d5ad25bdd797b2f7d9f89a1e54
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-update.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-risk-todo-controller-update
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T06:17:45.771Z'
---

# 待办事项 · 提交新的标题与完成状态 · 风险

> 调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 风险

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 0 条规则、3 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-risk-todo-controller-update.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

调用方按唯一标识提交新的标题与完成状态，更新一条已存在的待办事项，成功后返回更新后的待办事项

## 来源依据

- [todo-controller-update](cdr:behavior/todo-controller-update)

### 风险清单

| 严重度 | 风险 | 控制建议 |
| --- | --- | --- |
| 高 | 更新端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可修改任意待办事项，存在越权篡改数据的风险 | 引入认证与授权机制，并在更新前校验调用方对目标待办事项的归属权 |
| 中 | 完成状态字段缺省时被静默按「未完成」处理，仅更新标题而不显式传 completed 会把已完成的待办事项重置为未完成 | 采用局部更新（PATCH）语义或要求客户端显式传 completed，避免缺省字段被静默改写 |
| 中 | 待办事项实体未定义版本号或并发控制，多个调用方并发更新同一待办事项时可能互相覆盖，造成丢失更新 | 引入乐观锁（@Version）或条件更新，检测并拒绝基于过期版本的更新 |

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：调用方以唯一标识提交新的标题与完成状态来更新一条已存在的待办事项，该风险清单承载待办事项更新能力中的越权篡改、完成状态缺省改写与并发丢失更新三项风险；业务对象为待办事项（Todo），参与者为接口调用方，核心能力是待办事项更新，直接派生自 behavior todo-controller-update。机器 domain_hint 为 domain:pets-management-service:todo（fact 置信度），与 topic:todo 的职责（待办事项的创建、查询、更新与删除）完全一致，故复用该主题；与认证、条目管理等 sibling 主题的业务对象与决策边界无关。
