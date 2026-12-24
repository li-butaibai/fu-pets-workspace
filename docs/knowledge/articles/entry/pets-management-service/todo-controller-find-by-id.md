---
schema_version: 2
id: entry:pets-management-service:todo-controller-find-by-id
kind: entry
title: 待办事项 · 查询已存在的待办事项
repo: pets-management-service
entry_id: todo-controller-find-by-id
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:51:38.915Z'
  source_revision: cf70bec589ac6b283817d2c6fc8870adb92decf1b7e8e81114e7dc408425f0f7
  source_files:
    - path: src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java
      symbols:
        - findById
  evidence_refs:
    - behavior:todo-controller-find-by-id
    - entry:todo-controller-find-by-id
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T02:24:11.535Z'
---

# 待办事项 · 查询已存在的待办事项

> 待办事项中的“查询已存在的待办事项”：存在时返回该待办事项的标题、完成状态与创建时间等详情。
> 所属领域：待办事项（todo · fact） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 客户端调用方（系统使用者）在“用户需要查看某一条待办事项的完整详情时，通过查询接口按待办事项唯一标识获取该待办事项的当前内容与状态”中触发“查询已存在的待办事项”，存在时返回该待办事项的标题、完成状态与创建时间等详情。完成一次可追溯的业务处理。 |
| 业务 / 运营 | 该能力包含 3 个业务动作、3 条显式规则和 1 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api findById；未记录直接数据写入，0 个事件，包含 3 个下游调用。 |

### 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 业务结论

调用方通过待办事项的唯一标识发起查询请求。系统按标识在持久化存储中查找待办事项：若不存在，查询被拒绝并返回资源不存在（404）错误；若存在，则将该待办事项的标题、完成状态与创建时间等详情返回给调用方。该能力是待办事项增删改查能力中的查询单条详情操作，属于只读查询，不会修改任何持久化数据。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 客户端调用方（系统使用者） |
| 触发场景 | 用户需要查看某一条待办事项的完整详情时，通过查询接口按待办事项唯一标识获取该待办事项的当前内容与状态 |
| 进入条件 | - 调用方持有目标待办事项的唯一标识 |

## 业务主线

```mermaid
flowchart LR
  actor["客户端调用方（系统使用者）"]
  s1["指定查询目标"]
  actor --> s1
  s2["按标识查找待办事项"]
  s1 --> s2
  s3["返回待办事项详情"]
  s2 --> s3
```

1. 指定查询目标：调用方通过待办事项唯一标识指定要查询的待办事项
2. 按标识查找待办事项：系统按唯一标识在持久化存储中查找待办事项；若不存在则拒绝查询并返回 404 资源不存在
3. 返回待办事项详情：存在时返回该待办事项的标题、完成状态与创建时间等详情

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 查询目标必须存在——按标识查找不到待办事项时，查询被拒绝并返回 404 资源不存在，不会返回空响应 |
| 不变量 | 查询为只读操作，不修改待办事项的任何持久化数据 |
| 权限 | 查询端点未实施认证与授权校验，任何能访问该端点的调用方都可以读取任意待办事项详情 |

## 状态与结果

完成后应满足：

- 存在时返回该待办事项的标题、完成状态与创建时间等详情
- 待办事项数据不发生任何变更，查询为只读操作

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 高 | 查询端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可读取任意待办事项详情，存在越权读取与信息泄露的风险 | 引入认证与授权机制，并在查询前校验调用方对目标待办事项的归属权 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| TodoNotFoundException —— 目标待办事项不存在时抛出，由全局异常处理转换为 HTTP 404 ProblemDetail | 行为分析记录的异常路径 |

回滚与补偿边界：查询为只读操作，不发生任何写入，无需回滚

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:todo-controller-find-by-id](cdr:behavior/todo-controller-find-by-id) |
| 入口 | [entry:todo-controller-find-by-id](cdr:entry/todo-controller-find-by-id) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L38) | findById | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L38) | 38 |
| pets-management-service | [src/main/java/com/fu/pets/todo/application/service/TodoService.java](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L31) | 31 |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoResponse.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoResponse.java#L9) | 9 |
| pets-management-service | [src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java](code:pets-management-service/src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java#L17) | 17 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | id (Long（路径参数）) | 待查询待办事项的唯一标识 |
| 输出 | TodoResponse (HTTP 200) | 查询成功，返回待办事项详情（id、title、completed、createdAt） |
| 输出 | ProblemDetail (HTTP 404) | 待办事项不存在时返回的资源不存在错误响应 |

### 下游实现

- 调用：[TodoService#findById](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L29) (in-process)
- 调用：[TodoPort#findById](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L31) (in-process)
- 调用：[TodoResponse#from](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoResponse.java#L9) (in-process)

## 相关

- 行为模型：[[cdr:behavior/todo-controller-find-by-id]]
- 入口：[[cdr:entry/todo-controller-find-by-id]]

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：客户端调用方（系统使用者）在需要查看某一条待办事项完整详情时，通过待办事项唯一标识发起只读查询，返回该待办事项的标题、完成状态与创建时间等详情；该能力操作同一业务对象「待办事项（Todo）」，属于待办事项增删改查能力中的「按标识查询单条详情」分支，与 topic:todo 已收录的查询全部、创建、删除等入口同属一个业务对象与决策边界，因此归入「待办事项」主题，不另立目录。
