---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-item-update-item
kind: document
document_type: business-rule
title: 待办事项 · 提交某一条目的更新内容 · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-item-update-item
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.265Z'
  source_revision: ea26016899488c934dadb48ae5cdf8646a2b66f8be6038e1cea1da9f1df366d0
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-item-update-item.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-item-update-item
curation:
  status: curated
  primary_topic_id: topic:item
  related_topic_ids: []
  checked_at: '2026-12-24T04:18:58.710Z'
---

# 待办事项 · 提交某一条目的更新内容 · 业务不变量

> 已登录用户提交某一条目的更新内容后，该条目的存储内容被整体替换，并返回更新后的条目
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-item-update-item.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

已登录用户提交某一条目的更新内容后，该条目的存储内容被整体替换，并返回更新后的条目

## 来源依据

- [item-update-item](cdr:behavior/item-update-item)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 仅当后端返回统一响应码 code 为 0 时更新才视为成功，否则抛出业务错误并提示用户，不返回更新后的条目 |

## 在产品中的位置

- 所属目录：条目管理
- 归类理由：已登录用户在宠物社区提交某一条目的更新内容时，后端整体替换该条目可编辑内容并返回更新后的条目，该不变量约束"仅当统一响应码 code 为 0 时更新才视为成功"——业务对象为条目（Item），直接派生自 behavior item-update-item，是条目管理（topic:item）更新分支的规则；机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，按直接 behavior 领域归属归入 topic:item，与待办事项（topic:todo）、认证（topic:auth）的业务对象与决策边界无关。
