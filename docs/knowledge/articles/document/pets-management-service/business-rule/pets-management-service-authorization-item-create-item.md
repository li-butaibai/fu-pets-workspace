---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-authorization-item-create-item
kind: document
document_type: business-rule
title: 待办事项 · 提交条目信息 · 权限规则
repo: pets-management-service
source_id: pets-management-service-authorization-item-create-item
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.181Z'
  source_revision: 2411ca26edd3ed942ab1942983bd21fbdb06974c2c9653f45a72ed3c228ec98a
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-authorization-item-create-item.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-authorization-item-create-item
curation:
  status: curated
  primary_topic_id: topic:item
  related_topic_ids: []
  checked_at: '2026-12-24T02:41:42.413Z'
---

# 待办事项 · 提交条目信息 · 权限规则

> 成员提交条目信息后，前端调用条目创建接口，成功后返回新建的条目
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 权限规则

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-authorization-item-create-item.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

成员提交条目信息后，前端调用条目创建接口，成功后返回新建的条目

## 来源依据

- [item-create-item](cdr:behavior/item-create-item)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 创建条目需以已登录身份发起请求，令牌失效时由统一 HTTP 封装触发 401 刷新流程，而非直接放弃请求 |

## 在产品中的位置

- 所属目录：条目管理
- 归类理由：成员在宠物社区以已登录身份提交条目信息触发条目创建时，前端以已登录身份发起请求、令牌失效由统一 HTTP 封装触发 401 刷新流程——该权限规则承载条目管理（Item）能力中「创建条目」的身份与令牌刷新边界，业务对象为条目，直接派生自 behavior item-create-item；机器 domain_hint 因 pets-management-service 仓库唯一落地域为 todo 而误标，按直接 behavior 领域归属归入 topic:item，与认证（topic:auth）、待办事项（topic:todo）的业务对象与决策边界无关。
