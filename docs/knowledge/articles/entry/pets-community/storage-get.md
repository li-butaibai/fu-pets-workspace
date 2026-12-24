---
schema_version: 2
id: entry:pets-community:storage-get
kind: entry
title: 认证与用户画像 · get
repo: pets-community
entry_id: storage-get
entry_type: api
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:44:46.523Z'
  source_revision: b3005570626d31b58dfca0fd3be36b6812c33294e5bd787b985d1de1afc1cc10
  source_files:
    - path: src/utils/storage.ts
      symbols:
        - get
  evidence_refs:
    - behavior:storage-get
    - entry:storage-get
curation:
  status: pending
  primary_topic_id: null
  related_topic_ids: []
  checked_at: null
---

# 认证与用户画像 · get

> 认证与用户画像中的“get”：返回未过期信封内的业务值，或返回空值表示未命中、已过期或数据损坏。
> 所属领域：认证与用户画像（auth · inference） · 入口：api

## 30 秒读懂

| 读者 | 先看什么 |
| --- | --- |
| 产品 / 设计 | 平台前端应用（本地缓存读取模块）在“应用需要读取此前持久化的本地数据（如登录令牌、用户偏好）时使用；条目过期或数据损坏时自动清理并返回空，保证调用…”中触发“get”，返回未过期信封内的业务值，或返回空值表示未命中、已过期或数据损坏。完成一次可追溯的业务处理。 |
| 业务 / 运营 | 该能力包含 3 个业务动作、3 条显式规则和 1 项已识别风险；读者可据此判断业务边界、异常处理和人工介入点。 |
| 研发 / 测试 | api get；影响 1 个数据对象，0 个事件，包含 1 个下游调用。 |

### 领域定位

提供登录、令牌刷新与当前用户画像获取的前端能力。

## 业务结论

当前端应用需要读取持久化到本地的数据时，本地缓存模块按规范化后的 key 取出原始值：若条目不存在则直接返回空；若存在，则解析带过期时间的信封并校验其时效。未过期时返回信封内的业务值；已过期或数据无法解析时，模块清除该条目并返回空。该能力保证调用方（如登录态判断、用户偏好读取）始终拿到未过期且可用的本地数据。

## 业务场景

| 维度 | 说明 |
| --- | --- |
| 参与者 | 平台前端应用（本地缓存读取模块） |
| 触发场景 | 应用需要读取此前持久化的本地数据（如登录令牌、用户偏好）时使用；条目过期或数据损坏时自动清理并返回空，保证调用方只拿到有效数据。 |
| 进入条件 | - 底层本地存储（localStorage）可用，且目标 key 已由写入方以信封结构持久化<br>- 传入的 key 可经规范化得到实际的底层存储 key |

## 业务主线

```mermaid
flowchart LR
  actor["平台前端应用（本地缓存读取模块）"]
  s1["读取本地缓存条目"]
  actor --> s1
  s2["解析并校验条目时效"]
  s1 --> s2
  s3["返回有效业务值"]
  s2 --> s3
```

1. 读取本地缓存条目：以规范化后的 key 从底层本地存储取出原始值；若该 key 不存在，直接视为未命中并返回空
2. 解析并校验条目时效：将原始值解析为带过期时间的信封，检查其过期时间；若已过期或解析失败，则清除该条目并返回空
3. 返回有效业务值：对未过期条目返回信封内的业务值，供调用方继续后续业务（如判断登录态、读取用户偏好）

## 关键业务规则

| 规则类型 | 业务规则 |
| --- | --- |
| 约束 | 读取值必须为以 expiresAt 标注时效的信封结构，expiresAt 为空表示该条目永不过期 |
| 不变量 | 返回给调用方的业务值一定来自未过期的信封，已过期条目绝不会被返回 |
| 补偿 | 条目已过期或数据无法解析时，从本地存储移除该条目并返回空，保持缓存自清洁 |

## 状态与结果

完成后应满足：

- 返回未过期信封内的业务值，或返回空值表示未命中、已过期或数据损坏
- 已过期或损坏的条目被从底层存储移除

## 影响与风险

| 严重度 | 业务影响 | 控制建议 |
| --- | --- | --- |
| 低 | 数据解析失败与过期共用同一条清除并返回空的路径，调用方无法区分未命中、已过期与数据损坏，本地数据可能被静默清除 | 对解析失败与过期分别记录或上报，仅确认损坏时才执行清除，避免误删业务数据 |

## 失败与恢复

| 异常情形 | 证据说明 |
| --- | --- |
| 底层存储无对应条目（getItem 返回 null）时返回 null，不做清除 | 行为分析记录的异常路径 |
| 信封解析失败（JSON.parse 抛错）时移除该条目并返回 null | 行为分析记录的异常路径 |
| 信封过期时间非空且早于当前时间时移除该条目并返回 null | 行为分析记录的异常路径 |

回滚与补偿边界：无回滚语义；失败与过期路径统一清除条目并返回空值

## 证据与参考实现

| 类型 | 引用 |
| --- | --- |
| 行为模型 | [behavior:storage-get](cdr:behavior/storage-get) |
| 入口 | [entry:storage-get](cdr:entry/storage-get) |

### 代码定位

| 仓库 | 文件 | 符号 | 入口类型 |
| --- | --- | --- | --- |
| pets-community | [src/utils/storage.ts](code:pets-community/src/utils/storage.ts#L30) | get | api |

### 源码证据

| 仓库 | 文件 | 行号 |
| --- | --- | --- |
| pets-community | [src/utils/storage.ts](code:pets-community/src/utils/storage.ts#L30) | 30 |

### 输入与输出

| 方向 | 类型 | 说明 |
| --- | --- | --- |
| 输入 | key (string) | 缓存条目的业务 key，读取时经 buildKey 规范化为底层存储 key |
| 输出 | T \| null | 未过期信封内的业务值；未命中、已过期或解析失败时返回 null |

### 数据影响

| 数据对象 | 操作 | 说明 |
| --- | --- | --- |
| 本地存储条目（以 buildKey(key) 定位） | remove | 条目过期或解析失败时从底层存储移除对应 key |

### 下游实现

- 调用：[TtlStorage#buildKey](code:pets-community/src/utils/storage.ts#L14) (in-process)

## 相关

- 行为模型：[[cdr:behavior/storage-get]]
- 入口：[[cdr:entry/storage-get]]
