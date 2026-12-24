---
schema_version: 2
id: entry:pets-management-service:todo-controller-create
kind: entry
title: 待办事项 · 提交待办事项标题
repo: pets-management-service
entry_id: todo-controller-create
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:51:38.910Z'
  source_revision: e7546b812ebfe8ce532e6a92e5149ae9d97f273dd78c5106e013f3665c89f56f
  source_files:
    - path: src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java
      symbols:
        - create
  evidence_refs:
    - behavior:todo-controller-create
    - entry:todo-controller-create
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T02:17:58.976Z'
---

# 待办事项 · 提交待办事项标题

> 待办事项中的“提交待办事项标题”：新的待办事项记录已持久化，并具有数据库生成的唯一标识。
> 所属领域：待办事项（todo · fact） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 客户端调用方（系统使用者）在“用户需要记录一条新的待办事项时，通过创建接口提交待办事项标题”中触发“提交待办事项标题”，新的待办事项记录已持久化，并具有数据库生成的唯一标识。状态推进到“已创建（未完成）”。 |
| 业务 / 运营 | 该能力包含 5 个业务动作、5 条显式规则和 2 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api create；影响 1 个数据对象，0 个事件，包含 5 个下游调用。 |

### 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 业务结论

调用方通过创建接口提交待办事项标题。系统先校验标题非空且不超过 200 字符，校验失败则拒绝创建并返回请求无效错误；校验通过后，系统以未完成状态、系统当前时间创建一条新的待办事项，并在单个事务内将其写入持久化存储，由数据库生成唯一标识。成功后调用方获得 201 创建成功响应，其中包含唯一标识、标题、完成状态与创建时间。该能力是待办事项增删改查能力中的创建操作，用于新增一条待办事项记录。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 客户端调用方（系统使用者） |
| 触发场景 | 用户需要记录一条新的待办事项时，通过创建接口提交待办事项标题 |
| 进入条件 | - 待办事项标题已提供且非空、不超过 200 字符 |

## 业务主线

```mermaid
flowchart LR
  actor["客户端调用方（系统使用者）"]
  s1["提交待办事项标题"]
  actor --> s1
  s2["校验输入"]
  s1 --> s2
  s3["创建未完成待办事项"]
  s2 --> s3
  s4["持久化待办事项"]
  s3 --> s4
  s5["返回创建结果"]
  s4 --> s5
```

1. 提交待办事项标题：调用方提交待办事项标题及可选的完成状态字段，进入创建流程
2. 校验输入：校验标题非空且不超过 200 字符，校验失败则拒绝创建并返回 400，不产生任何写入
3. 创建未完成待办事项：系统以未完成状态、系统当前时间创建新的待办事项，唯一标识留待持久化时生成
4. 持久化待办事项：在单个事务内写入待办事项记录，由数据库生成唯一标识
5. 返回创建结果：返回 201 与包含唯一标识、标题、完成状态、创建时间的响应

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 待办事项标题必须非空且不超过 200 字符，校验失败时创建被拒绝并返回 400 请求无效，不会创建任何记录 |
| 不变量 | 新创建的待办事项初始完成状态固定为未完成，请求体中的 completed 字段在创建时被忽略 |
| 不变量 | 待办事项的唯一标识由持久化层在保存时自动生成，调用方不能指定 |
| 不变量 | 待办事项的创建时间由系统在创建时刻确定，调用方不能指定 |
| 不变量 | 创建在单个事务边界内完成，写入失败时整体回滚，不会留下部分写入的记录 |

## 状态与结果

```mermaid
stateDiagram-v2
  state "不存在" as from_state
  state "已创建（未完成）" as to_state
  from_state --> to_state
```

业务对象：Todo

完成后应满足：

- 一条新的待办事项记录已持久化，并具有数据库生成的唯一标识
- 新待办事项的初始完成状态为未完成，创建时间由系统记录
- 调用方获得 201 创建成功响应及完整的待办事项信息

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 中 | 创建端点未实施认证与授权校验，任何能访问该端点的调用方都可创建任意待办事项，存在数据被滥用或污染的风险 | 引入认证与授权机制，并校验调用方对待办事项资源范围的创建权限 |
| 低 | 请求体包含 completed 字段但创建用例只读取标题，调用方若期望创建已完成状态的待办事项会得到未完成结果，存在接口语义与调用方预期不一致的风险 | 在接口文档中明确该字段在创建时被忽略，或扩展创建用例以支持初始完成状态 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| MethodArgumentNotValidException —— 标题为空或超过 200 字符时抛出，由全局异常处理转换为 HTTP 400 ProblemDetail，并携带逐字段错误信息 | 行为分析记录的异常路径 |

回滚与补偿边界：创建在事务边界内执行，持久化失败时整体回滚，不产生部分写入

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:todo-controller-create](cdr:behavior/todo-controller-create) |
| 入口 | [entry:todo-controller-create](cdr:entry/todo-controller-create) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L43) | create | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L43) | 43 |
| pets-management-service | [src/main/java/com/fu/pets/todo/application/service/TodoService.java](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L25) | 25 |
| pets-management-service | [src/main/java/com/fu/pets/todo/domain/Todo.java](code:pets-management-service/src/main/java/com/fu/pets/todo/domain/Todo.java#L22) | 22 |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L20) | 20 |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoRequest.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoRequest.java#L6) | 6 |
| pets-management-service | [src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java](code:pets-management-service/src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java#L25) | 25 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | title (String) | 待办事项标题，非空且不超过 200 字符 |
| 输入 | completed (Boolean) | 请求体中的完成状态字段，创建时被忽略 |
| 输出 | HTTP 201 Created (TodoResponse) | 创建成功，返回包含 id、title、completed、createdAt 的待办事项信息 |
| 输出 | ProblemDetail (HTTP 400) | 标题校验失败时返回的请求无效错误响应，含逐字段错误信息 |

### 数据影响

| 数据对象 | 操作 | 说明 |
| --- | --- | --- |
| todo | insert | 新增一条待办事项记录，唯一标识由数据库自增生成 |

### 下游实现

- 调用：[TodoService#create](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L25) (in-process)
- 调用：[Todo#create](code:pets-management-service/src/main/java/com/fu/pets/todo/domain/Todo.java#L22) (in-process)
- 调用：[TodoPersistenceAdapter#save](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L20) (in-process)
- 调用：TodoJpaRepository#save (in-process)
- 调用：[TodoResponse#from](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoResponse.java#L9) (in-process)

## 相关

- 行为模型：[[cdr:behavior/todo-controller-create]]
- 入口：[[cdr:entry/todo-controller-create]]

> 主主题：topic:todo

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：业务对象 Todo：客户端调用方（系统使用者）在需要记录一条新的待办事项时，通过创建接口提交待办事项标题；系统校验标题非空且不超过 200 字符后，以未完成状态在单个事务内持久化并由数据库生成唯一标识，返回 201 创建结果。这是待办事项增删改查能力中的「创建」分支，与查询、更新、删除分支共享同一业务对象 Todo 与同一决策边界，因此归入 topic:todo 而不另立独立主题。
