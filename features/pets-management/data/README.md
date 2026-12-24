# Data — 测试数据资产（证据）

> 本目录存放本 feature 测试验证用的数据：夹具、请求体、种子数据、期望输出、mock 响应。
> `validation.run` 的 executor 通过 `dataRef` / `expect.bodyFile` 引用这里的文件。

## 目录结构

| 子目录 | 内容 | 提交 |
| ------- | ---- | ---- |
| `fixtures/` | 文件夹具（样例文件、SQL dump、图片） | 是 |
| `payloads/` | 请求体样例（按场景组织） | 是 |
| `seed/` | 种子数据（json） | 是 |
| `expected/` | 期望输出（golden 基线，失败 diff 对照） | 是 |
| `mock/` | mock 响应（mock-server 读取） | 是 |
| `generated/` | 运行中间产物 | 否（.gitignore） |

## 约定

- 命名 kebab-case；大文件在 README 里登记来源
- `generated/` 只放可再生成数据，不进 git

> 当前为骨架。测试数据按需添加。