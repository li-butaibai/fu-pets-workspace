---
schema_version: 2
id: entry:pets-management-service:todo-controller-update
kind: entry
title: 待办事项 · 提交新的标题与完成状态
repo: pets-management-service
entry_id: todo-controller-update
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:51:38.918Z'
  source_revision: 7b008bbea2455e20fa35f31af819630671c53621e197b100c4519c6a648af90e
  source_files:
    - path: src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java
      symbols:
        - update
  evidence_refs:
    - behavior:todo-controller-update
    - entry:todo-controller-update
curation:
  status: curated
  primary_topic_id: topic:todo
  related_topic_ids: []
  checked_at: '2026-12-24T02:28:44.634Z'
---

# 待办事项 · 提交新的标题与完成状态

> 待办事项中的“提交新的标题与完成状态”：指定唯一标识对应待办事项的标题与完成状态已更新为请求中的新值并持久化。
> 所属领域：待办事项（todo · fact） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 客户端调用方（系统使用者）在“用户需要修改一条待办事项的标题或完成状态（如将任务标记为完成或更正内容）时，通过更新接口按唯一标识提交新值”中触发“提交新的标题与完成状态”，指定唯一标识对应待办事项的标题与完成状态已更新为请求中的新值并持久化。状态推进到“已更新（新标题、新完成状态）”。 |
| 业务 / 运营 | 该能力包含 5 个业务动作、6 条显式规则和 3 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api update；影响 1 个数据对象，0 个事件，包含 4 个下游调用。 |

### 领域定位

提供待办事项的创建、查询、更新与删除能力，是当前仓库唯一落地的业务领域，用于演示六边形分层。

## 业务结论

调用方通过待办事项的唯一标识发起更新请求，提交新的标题与完成状态。系统先按标识确认待办事项存在：若不存在，更新被拒绝并返回资源不存在（404）错误；若存在，系统在单个事务内将该待办事项的标题与完成状态替换为请求中的新值并持久化，成功后返回更新后的待办事项。该能力是待办事项增删改查能力中的更新操作，用于修改待办事项的内容或完成状态。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 客户端调用方（系统使用者） |
| 触发场景 | 用户需要修改一条待办事项的标题或完成状态（如将任务标记为完成或更正内容）时，通过更新接口按唯一标识提交新值 |
| 进入条件 | - 目标待办事项已存在，且调用方持有其唯一标识 |

## 业务主线

```mermaid
flowchart LR
  actor["客户端调用方（系统使用者）"]
  s1["指定更新目标"]
  actor --> s1
  s2["校验输入"]
  s1 --> s2
  s3["确认目标存在"]
  s2 --> s3
  s4["应用更新"]
  s3 --> s4
  s5["返回更新结果"]
  s4 --> s5
```

1. 指定更新目标：调用方通过唯一标识指定要更新的待办事项，并在请求体中提交新的标题与完成状态
2. 校验输入：系统校验标题非空且不超过 200 字符；不满足则拒绝请求并返回 400
3. 确认目标存在：系统按唯一标识查找待办事项；若不存在则拒绝更新并返回 404 资源不存在
4. 应用更新：在事务内将标题与完成状态替换为请求中的新值并持久化
5. 返回更新结果：成功后返回更新后的待办事项

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 更新目标必须先存在——按标识查找不到待办事项时，更新被拒绝并返回 404 资源不存在，不会新建记录 |
| 约束 | 标题为必填项且长度不超过 200 字符——不满足时请求被拒绝并返回 400，待办事项保持不变 |
| 约束 | 完成状态字段缺省（未传）时按「未完成」处理——仅更新标题而不显式传 completed 会把该待办事项标记为未完成 |
| 不变量 | 更新采用整体替换语义，标题与完成状态均被设置为请求中的新值，其余属性（唯一标识、创建时间）保持不变 |
| 不变量 | 查找、更新与保存在单个事务边界内完成，保证不会出现半更新状态 |
| 权限 | 更新端点未实施认证与授权校验，任何能访问该端点的调用方都可以修改任意待办事项 |

## 状态与结果

```mermaid
stateDiagram-v2
  state "已存在（原标题、原完成状态）" as from_state
  state "已更新（新标题、新完成状态）" as to_state
  from_state --> to_state
```

业务对象：Todo

完成后应满足：

- 指定唯一标识对应待办事项的标题与完成状态已更新为请求中的新值并持久化
- 成功响应返回更新后的待办事项（包含唯一标识、标题、完成状态与创建时间）

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 高 | 更新端点未实施任何认证、授权或归属校验，任何能访问该端点的调用方都可修改任意待办事项，存在越权篡改数据的风险 | 引入认证与授权机制，并在更新前校验调用方对目标待办事项的归属权 |
| 中 | 完成状态字段缺省时被静默按「未完成」处理，仅更新标题而不显式传 completed 会把已完成的待办事项重置为未完成 | 采用局部更新（PATCH）语义或要求客户端显式传 completed，避免缺省字段被静默改写 |
| 中 | 待办事项实体未定义版本号或并发控制，多个调用方并发更新同一待办事项时可能互相覆盖，造成丢失更新 | 引入乐观锁（@Version）或条件更新，检测并拒绝基于过期版本的更新 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| TodoNotFoundException —— 目标待办事项不存在时抛出，由全局异常处理转换为 HTTP 404 ProblemDetail | 行为分析记录的异常路径 |
| MethodArgumentNotValidException —— 标题为空或超过 200 字符时由 Bean Validation 抛出，由全局异常处理转换为 HTTP 400 ProblemDetail | 行为分析记录的异常路径 |

回滚与补偿边界：更新在 @Transactional 事务边界内执行；按标识查找不到待办事项时抛出 TodoNotFoundException 并返回 404，不发生任何写入

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:todo-controller-update](cdr:behavior/todo-controller-update) |
| 入口 | [entry:todo-controller-update](cdr:entry/todo-controller-update) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L50) | update | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoController.java#L50) | 50 |
| pets-management-service | [src/main/java/com/fu/pets/todo/application/service/TodoService.java](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L44) | 44 |
| pets-management-service | [src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L20) | 20 |
| pets-management-service | [src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java](code:pets-management-service/src/main/java/com/fu/pets/common/web/GlobalExceptionHandler.java#L25) | 25 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | id (Long（路径参数）) | 待更新待办事项的唯一标识 |
| 输入 | title (String（请求体字段）) | 待办事项的新标题，必填且不超过 200 字符 |
| 输入 | completed (Boolean（请求体字段，可空）) | 待办事项的新完成状态；缺省时视为未完成 |
| 输出 | TodoResponse (HTTP 200 OK) | 更新成功，返回更新后的待办事项 |
| 输出 | ProblemDetail (HTTP 404) | 待办事项不存在时返回的资源不存在错误响应 |
| 输出 | ProblemDetail (HTTP 400) | 输入校验失败（标题为空或超过 200 字符）时返回的请求错误响应 |

### 数据影响

| 数据对象 | 操作 | 说明 |
| --- | --- | --- |
| todo | update | 更新指定唯一标识对应待办事项的标题与完成状态 |

### 下游实现

- 调用：[TodoService#update](code:pets-management-service/src/main/java/com/fu/pets/todo/application/service/TodoService.java#L42) (in-process)
- 调用：[TodoPersistenceAdapter#findById](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L25) (in-process)
- 调用：[TodoPersistenceAdapter#save](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/out/persistence/TodoPersistenceAdapter.java#L19) (in-process)
- 调用：[TodoResponse#from](code:pets-management-service/src/main/java/com/fu/pets/todo/adapter/in/web/TodoResponse.java#L9) (in-process)

## 相关

- 行为模型：[[cdr:behavior/todo-controller-update]]
- 入口：[[cdr:entry/todo-controller-update]]

## 在产品中的位置

- 所属目录：待办事项
- 归类理由：待办事项（Todo）由客户端调用方在需要修改标题或完成状态（如将任务标记为完成或更正内容）时触发， 通过唯一标识整体替换标题与完成状态并持久化，成功后返回更新后的待办事项；它是待办事项增删改查能力中的 「更新」操作分支，与创建、查询、删除同属同一业务对象与决策边界，因此归入「待办事项」主题，不另立目录。
