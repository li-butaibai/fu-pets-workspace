---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-constraint-item-delete-item
kind: document
document_type: business-rule
title: 待办事项 · 删除指定条目 · 业务规则
repo: pets-management-service
source_id: pets-management-service-constraint-item-delete-item
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.233Z'
  source_revision: f4e85082b719ca187a1f397467fee18310d00c1c7393a994b2ae98112aa37739
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-constraint-item-delete-item.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-constraint-item-delete-item
curation:
  status: curated
  primary_topic_id: topic:item
  related_topic_ids: []
  checked_at: '2026-12-24T03:57:03.940Z'
---

# 待办事项 · 删除指定条目 · 业务规则

> 已登录用户删除指定条目，目标条目从条目列表中移除
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-constraint-item-delete-item.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

已登录用户删除指定条目，目标条目从条目列表中移除

## 来源依据

- [item-delete-item](cdr:behavior/item-delete-item)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 删除以条目唯一标识 id 定位目标，请求发送至 /items/{id}，删除成功时后端返回空响应体 |

## 在产品中的位置

- 所属目录：条目管理
- 归类理由：已登录用户在宠物社区删除指定条目时，系统按条目唯一标识 id 定位目标并发送删除请求至 /items/{id}，删除成功后返回空响应体——该业务规则承载条目管理（Item）能力中「删除条目」的请求定位与返回语义， 业务对象为条目，直接派生自 behavior item-delete-item；机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，按直接 behavior 领域归属归入 topic:item，与认证（topic:auth）、待办事项（topic:todo）的业务对象与决策边界无关。
