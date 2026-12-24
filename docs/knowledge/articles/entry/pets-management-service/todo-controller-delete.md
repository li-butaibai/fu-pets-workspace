---
schema_version: 2
id: entry:pets-management-service:todo-controller-delete
kind: entry
title: 待办事项 · 删除已存在的待办事项
repo: pets-management-service
entry_id: todo-controller-delete
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:51:38.912Z'
  source_revision: 1e704d84948d305381025f38e7f810c5551128a3d216ce40c8d8a88c637ea28d
  source_files:
    - path: src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java
      symbols:
        - delete
  evidence_refs:
    - behavior:todo-controller-delete
    - entry:todo-controller-delete
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T02:21:07.870Z'
---

# 待办事项 · 删除已存在的待办事项

> 待办事项中的“删除已存在的待办事项”：指定唯一标识对应的待办事项记录已从持久化存储中删除。
> 所属领域：待办事项（todo · fact） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 客户端调用方（系统使用者）在“用户需要清理一条不再需要的待办事项时，通过删除接口按待办事项唯一标识执行删除”中触发“删除已存在的待办事项”，指定唯一标识对应的待办事项记录已从持久化存储中删除。状态推进到“已删除（不存在）”。 |
| 业务 / 运营 | 该能力包含 4 个业务动作、5 条显式规则和 2 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api delete；影响 1 个数据对象，0 个事件，包含 3 个下游调用。 |

### 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 业务结论

调用方通过待办事项的唯一标识发起删除请求。系统先按标识确认待办事项存在：若不存在，删除被拒绝并返回资源不存在（404）错误；若存在，系统在单个事务内移除该待办事项的持久化记录，成功后返回 204 无内容且不携带响应体。该能力是待办事项增删改查能力中的删除操作，用于清理不再需要的待办事项。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 客户端调用方（系统使用者） |
| 触发场景 | 用户需要清理一条不再需要的待办事项时，通过删除接口按待办事项唯一标识执行删除 |
| 进入条件 | - 目标待办事项已存在，且调用方持有其唯一标识 |

## 业务主线

```mermaid
flowchart LR
  actor["客户端调用方（系统使用者）"]
  s1["指定删除目标"]
  actor --> s1
  s2["确认目标存在"]
  s1 --> s2
  s3["移除待办事项"]
  s2 --> s3
  s4["返回删除结果"]
  s3 --> s4
```

1. 指定删除目标：调用方通过待办事项唯一标识指定要删除的对象
2. 确认目标存在：系统按唯一标识查找待办事项；若不存在则拒绝删除并返回 404 资源不存在
3. 移除待办事项：在事务内删除该待办事项的持久化记录
4. 返回删除结果：成功后返回 204 无内容，不携带响应体

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 删除目标必须先存在——按标识查找不到待办事项时，删除被拒绝并返回 404 资源不存在，不会静默成功 |
| 约束 | 删除仅移除与指定标识匹配的那一条待办事项，采用先查后删，避免误删其他记录 |
| 约束 | 删除不具备幂等性——对已删除的待办事项再次删除会返回 404 资源不存在，而非重复成功 |
| 不变量 | 删除在单个事务边界内完成，先确认目标存在再执行删除，保证不会出现半删除或删除不存在记录的状态 |
| 权限 | 删除端点未实施认证与授权校验，任何能访问该端点的调用方都可以删除任意待办事项 |

## 状态与结果

```mermaid
stateDiagram-v2
  state "已存在" as from_state
  state "已删除（不存在）" as to_state
  from_state --> to_state
```

业务对象：Todo

完成后应满足：

- 指定唯一标识对应的待办事项记录已从持久化存储中删除
- 成功响应为 204 无内容，不返回响应体

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 高 | 删除端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可删除任意待办事项，存在越权删除数据的风险 | 引入认证与授权机制，并在删除前校验调用方对目标待办事项的归属权 |
| 中 | 删除为物理删除，无软删除或回收站机制，误删后数据不可恢复 | 考虑软删除（标记删除）或引入审计日志与回收站，或对删除操作增加二次确认 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| TodoNotFoundException —— 目标待办事项不存在时抛出，由全局异常处理转换为 HTTP 404 ProblemDetail | 行为分析记录的异常路径 |

回滚与补偿边界：删除在事务边界内执行；当按标识查找不到待办事项时抛出 TodoNotFoundException 并返回 404，不发生任何删除写入

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:todo-controller-delete](cdr:behavior/todo-controller-delete) |
| 入口 | [entry:todo-controller-delete](cdr:entry/todo-controller-delete) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L57) | delete | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L57) | 57 |
| pets-management-service | [src/main/java/com/fu/pets/todo/application/service/TodoService.java](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L54) | 54 |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L38) | 38 |
| pets-management-service | [src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java](code:pets-management-service/src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java#L17) | 17 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | id (Long（路径参数）) | 待删除待办事项的唯一标识 |
| 输出 | HTTP 204 No Content | 删除成功，无响应体 |
| 输出 | ProblemDetail (HTTP 404) | 待办事项不存在时返回的资源不存在错误响应 |

### 数据影响

| 数据对象 | 操作 | 说明 |
| --- | --- | --- |
| todo | delete | 删除指定唯一标识对应的待办事项记录 |

### 下游实现

- 调用：TodoService#delete (in-process)
- 调用：TodoPersistenceAdapter#findById (in-process)
- 调用：TodoPersistenceAdapter#deleteById (in-process)

## 相关

- 行为模型：[[cdr:behavior/todo-controller-delete]]
- 入口：[[cdr:entry/todo-controller-delete]]

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：调用方（系统使用者）在需要清理不再需要的待办事项时，按唯一标识删除 Todo 业务对象，成功后该记录从持久化存储移除并返回 204 无内容。这是「待办事项」业务域增删改查生命周期中的删除分支，与 topic:todo 已收录的创建、查询等入口操作同一 Todo 业务对象、共享同一决策边界（待办事项的创建/查询/更新/删除），因此复用 topic:todo，而非按接口另立「删除接口」实现主题；它与 topic:item（宠物社区的条目管理）分属不同仓库与业务对象，边界清晰。
