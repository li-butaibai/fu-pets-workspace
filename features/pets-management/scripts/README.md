# Scripts — 验证脚本（可执行资产）

> 本目录存放本 feature 的验证编排脚本：环境准备、种子数据、mock server、一次性验证 helper。
> 执行由服务层 `validation.run` 负责；脚本内容由 AI/用户维护。

## 目录结构

| 文件 | 用途 |
| ---- | ---- |
| `setup.ts` | 环境准备（docker compose up / migrate） |
| `teardown.ts` | 环境清理（缺资源不报错） |
| `seed.ts` | 写入种子数据（读 `data/seed/`） |
| `mock-server.ts` | 本地 mock server（`api` 用例的 target） |
| `helpers/*.ts` | 断言 / 数据生成 helper |

## 约定

- 幂等、可重入、无副作用（重复执行不炸、不污染）
- 本机专用/含凭据的脚本加 `.local.` 后缀（如 `setup.local.ts`），不提交
- 脚本执行默认不做（仅用例显式引用时运行）

> 当前为骨架。需要 mock / seed / 准备脚本时在此添加。