---
schema_version: 2
id: document:pets-management-service:cross-repo:cross-links
kind: document
document_type: cross-repo
title: 待办事项 · cross-links · 跨仓关系
repo: pets-management-service
source_id: cross-links
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:52:31.476Z'
  source_revision: 970e4cddcb0f46380748eec64e48ab9182fcaa03e50226ed5951e5322790e0c2
  source_files:
    - path: .qabirc/artifacts/cross-repo/cross-links.yaml
      symbols: []
  evidence_refs:
    - cross-repo:cross-links
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 待办事项 · cross-links · 跨仓关系

> 该知识条目尚缺业务摘要。
> 所属领域：待办事项（todo · fact） · 类型：跨仓关系

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 | 提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。 |
| 业务 | 业务结构尚未完整归纳；正文列出具体规则、流转与风险。 |
| 研发 / 测试 | 机器产物来源 `.qabirc/artifacts/cross-repo/cross-links.yaml`；包结构 com.fu.pets.todo、数据模型 todo 表（4 字段，主键 id）、TodoController 五个 CRUD 入口 |

## 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。
