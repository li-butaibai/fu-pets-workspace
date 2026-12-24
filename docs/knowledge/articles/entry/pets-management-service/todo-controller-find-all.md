---
schema_version: 2
id: entry:pets-management-service:todo-controller-find-all
kind: entry
title: 待办事项 · 查询全部待办事项
repo: pets-management-service
entry_id: todo-controller-find-all
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: medium
  analyzed_at: '2026-12-24T01:51:38.906Z'
  source_revision: 72ae717885ec05ee028cf93577c0816cbf01666c8a47a0da81e4110025500375
  source_files:
    - path: src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java
      symbols:
        - findAll
  evidence_refs:
    - behavior:todo-controller-find-all
    - entry:todo-controller-find-all
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T02:11:48.649Z'
---

# 待办事项 · 查询全部待办事项

> 待办事项中的“查询全部待办事项”：返回包含全部待办事项详情的列表。
> 所属领域：待办事项（todo · fact） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 客户端调用方（系统使用者）在“用户需要浏览全部待办事项时，通过查询接口一次性获取所有待办事项的当前内容与状态”中触发“查询全部待办事项”，返回包含全部待办事项详情的列表。完成一次可追溯的业务处理。 |
| 业务 / 运营 | 该能力包含 3 个业务动作、4 条显式规则和 2 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api findAll；未记录直接数据写入，0 个事件，包含 2 个下游调用。 |

### 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 业务结论

调用方通过查询接口发起全量查询请求，系统从持久化存储读取全部待办事项，并将每条待办事项的标题、完成状态与创建时间等详情组装为列表返回。该查询为只读操作，不修改任何待办事项数据；调用方无法指定过滤、排序或分页条件，返回内容与顺序由系统按存储中的全部记录决定。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 客户端调用方（系统使用者） |
| 触发场景 | 用户需要浏览全部待办事项时，通过查询接口一次性获取所有待办事项的当前内容与状态 |
| 进入条件 | - 调用方可访问该查询端点 |

## 业务主线

```mermaid
flowchart LR
  actor["客户端调用方（系统使用者）"]
  s1["发起待办事项全量查询"]
  actor --> s1
  s2["读取全部待办事项"]
  s1 --> s2
  s3["组装并返回待办事项列表"]
  s2 --> s3
```

1. 发起待办事项全量查询：调用方通过查询接口请求获取全部待办事项，不携带任何过滤、排序或分页条件
2. 读取全部待办事项：系统从持久化存储读取所有待办事项记录
3. 组装并返回待办事项列表：将每个待办事项转换为包含标题、完成状态与创建时间等详情的响应并组成列表返回；若不存在待办事项则返回空列表

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 不变量 | 查询为只读操作，不修改待办事项的任何持久化数据 |
| 约束 | 该查询不接受任何过滤、排序或分页参数，调用方无法指定返回集合的内容、顺序或数量 |
| 约束 | 当不存在任何待办事项时，返回空列表而非错误响应 |
| 权限 | 查询端点未实施认证与授权校验，任何能访问该端点的调用方都可读取全部待办事项 |

## 状态与结果

完成后应满足：

- 返回包含全部待办事项详情的列表
- 待办事项数据不发生任何变更，查询为只读操作

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 高 | 查询端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可读取全部待办事项，存在信息泄露风险 | 引入认证与授权机制，并在查询前校验调用方权限 |
| 中 | 查询无分页与数量上限，一次性加载全部待办事项，当数据量增大时可能导致响应变慢或占用较多内存 | 引入分页、数量上限或流式返回机制，控制单次返回的数据量 |

## 失败与恢复

回滚与补偿边界：查询为只读操作，不发生写入，无需回滚；执行期间的未预期异常由全局异常处理统一转换为 ProblemDetail 响应

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:todo-controller-find-all](cdr:behavior/todo-controller-find-all) |
| 入口 | [entry:todo-controller-find-all](cdr:entry/todo-controller-find-all) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L31) | findAll | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L31) | 31 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输出 | List<TodoResponse> (HTTP 200) | 查询成功，返回全部待办事项列表，每项包含 id、title、completed、createdAt 详情；不存在待办事项时返回空列表 |

### 下游实现

- 调用：TodoService#findAll (in-process)
- 调用：TodoResponse#from (in-process)

## 相关

- 行为模型：[[cdr:behavior/todo-controller-find-all]]
- 入口：[[cdr:entry/todo-controller-find-all]]

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：待办事项（Todo）业务对象的全量查询分支：客户端调用方在需要浏览全部待办事项时触发查询， 系统返回所有待办事项的标题、完成状态与创建时间列表，该查询为只读操作。它与待办事项的创建、 更新、删除及按标识查询同属 topic:todo「待办事项」这一业务对象与决策边界，作为查询入口行为 归入该主题，不另立子目录，避免同一业务对象的多个 API 散落为平级孤岛；其与「按 id 查询」 的区别仅是返回集合（全量 vs 单条），边界不足以支撑独立主题。
