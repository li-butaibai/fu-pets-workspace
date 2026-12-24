---
schema_version: 2
id: document:pets-management-service:business-rule:pets-management-service-invariant-storage-get
kind: document
document_type: business-rule
title: 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 业务不变量
repo: pets-management-service
source_id: pets-management-service-invariant-storage-get
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.269Z'
  source_revision: 389eef2ecfcd5ee2d895cf742c0764321eeafefbd3a054904164c1d2ee194e9a
  source_files:
    - path: .qabirc/artifacts/business-rules/pets-management-service-invariant-storage-get.yaml
      symbols: []
  evidence_refs:
    - business-rule:pets-management-service-invariant-storage-get
curation:
  status: curated
  primary_topic_id: topic:auth
  related_topic_ids: []
  checked_at: '2026-12-24T04:21:13.882Z'
---

# 待办事项 · 前端应用从本地缓存读取带过期时间的条目，过期或… · 业务不变量

> 前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值
> 所属领域：待办事项（todo · fact） · 类型：规则与风险 · 业务不变量

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 1 条规则、0 项风险；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/business-rules/pets-management-service-invariant-storage-get.yaml`；由 1 个 behavior 派生；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 概览

前端应用从本地缓存读取带过期时间的条目，过期或损坏的条目被自动清除并视为未命中，返回空值

## 来源依据

- [storage-get](cdr:behavior/storage-get)

### 规则清单

| # | 规则 |
| --- | --- |
| 1 | 返回给调用方的业务值一定来自未过期的信封，已过期条目绝不会被返回 |

## 在产品中的位置

- 所属目录：认证与用户画像
- 归类理由：平台前端应用在读取本地缓存（如登录令牌 TOKEN_KEY / REFRESH_TOKEN_KEY）时，storage-get 从带过期时间的信封取值并保证只返回未过期的业务值，该业务不变量支撑认证状态判断（accessToken 非空）所需的本地令牌读取；业务对象是认证会话的本地令牌缓存，直接派生自 behavior storage-get， 其领域归属为 domain:pets-community:auth，因此复用「认证与用户画像」（topic:auth），与条目管理、 待办事项的业务对象与决策边界无关。机器 domain_hint 因 pets-management-service 仓库唯一落地域 为 todo 而误标，按直接 behavior 领域归属归入 auth。
