---
name: runtime-analysis
description: 为 Feature 仓库做技术栈感知的 Runtime 分析，从清单与配置中推导服务、启动参数、端口、健康检查、依赖和数据库，再用受控启动探针验证并形成可执行的 launch YAML 与 Runtime 文档。用于技术设计、创建/更新 runtime 契约，或排查“代码看起来能跑但环境起不来”时。
---

# Runtime Analysis

目标：把“这个仓库大概怎么运行”变成**当前 Feature、当前工作树、当前本机可复核的启动契约**。Runtime 文档是契约的投影，不是配置真源。

## 硬约束

- `launch/manifest.yaml` 描述怎么启动；`launch/environment.yaml` 描述依赖、Mock、数据与绑定。`docs/05-runtime-topology.md` 只能确定性展示这两份 YAML，不能另存一份可编辑配置。
- 仓库画像描述**需求侧**：需要哪些工具、服务、端口和中间件。本机是否具备属于环境体检；不要把本机绝对路径、版本或“已验证”写进提交的画像。
- 每条结论必须落到 `fact`、`inference` 或 `unknown`。只从启动成功的事实推导健康；只从端口监听推导协议可用是不成立的。
- 自动探针可以临时启动并停止声明范围内的服务，但不能批准/提升 Runtime Contract，也不能伪造正式 Runtime Readiness Proof。
- 不运行任意 shell 字符串、不自行拼接破坏性数据库命令、不执行 reset/seed/migration down。探针只走已经解析出的 argv 和声明配置。

## 工作顺序

1. **先确定仓库形态。** 读 `package.json`、构建文件、Dockerfile/Compose、Procfile、部署配置、`.env.example`、启动脚本、README 运行段和 CI 启动步骤。识别真服务、worker、cron、前端、反向代理与共享模块。
2. **按技术栈读取一个参考。** 只读命中的参考，不要把全部技术栈规则一起塞进上下文：
   - Node / TypeScript / 前端：[references/node.md](references/node.md)
   - JVM / Spring / Quarkus / Micronaut：[references/jvm.md](references/jvm.md)
   - Python / Django / Flask / FastAPI / Celery：[references/python.md](references/python.md)
   - Go：[references/go.md](references/go.md)
   - Rust / Ruby / Dart / .NET / PHP / Elixir 或无法识别：[references/other-ecosystems.md](references/other-ecosystems.md)
3. **拆服务，而不是拆仓库。** 一个仓库可能有多个可启动模块。为每个服务记录：服务 ID、cwd、argv、端口、健康检查、启动依赖、数据依赖和是否需要构建。
4. **先做只读一致性检查。** 交叉核对：
   - manifest 声明的端口是否与配置一致；
   - start dependency 是否指向真实服务；
   - 数据库/MQ/缓存地址是宿主机、容器网络还是远端；
   - secret 只保留引用名，不读取或输出值；
   - 一个命令是否会同时启动多个冲突实例。
5. **生成候选契约。** 优先沿用仓库已有脚本和 Compose；只有缺失时才根据框架约定推断。新增推断必须写清来源与置信度。
6. **执行受控验证。** 在 Qabirc 中优先使用现有能力：
   - `fabriq.environmentStatus`：只读盘点当前 Feature 仓库缺少的宿主工具，返回固定 argv 的安装计划和本机 binding 现状；
   - `fabriq.environmentInstall`：仅在用户明确同意修改当前机器后传入 `confirm: true`，按受控包管理器计划安装、重新体检并登记本机路径；
   - `fabriq.environmentRegister`：工具已由用户安装时，登记 `executablePath` 或 `installDir` 并复核版本；
   - `fabriq.runtimeTopology`：只读生成候选拓扑；
   - `fabriq.testbedProbe`：按声明执行 precheck → init → build → 端口/参数检查 → 启动 → 健康检查，并停止本次启动的服务；
   - `fabriq.runtimeReadiness`：仅在契约审批与授权允许时执行正式协议级 readiness；
   - `fabriq.testbedEnsure` / `fabriq.testbedRestart`：已经声明服务的生命周期操作。
     如果工具不可用，只执行仓库内已有、无破坏性的测试命令，并明确哪些结论未验证。
7. **按证据修正。** 启动失败时先读脱敏日志和 failure code，再判断是参数、工具、端口、依赖、配置、迁移还是应用自身问题。不要反复盲重试。
8. **写结果。** 更新底层 YAML 与准备度报告；Runtime 文档只反映当前 YAML。未执行或环境变化的项目重新标为 `unknown/stale`。

## 证据判定

| 证据                                                           | 可写成                              |
| -------------------------------------------------------------- | ----------------------------------- |
| 显式启动脚本、Compose command、Procfile 或 CI 中真实执行的命令 | `fact`                              |
| 框架约定映射出的命令，如有 ASGI app 但无启动脚本               | `inference`                         |
| 仅从 README 文案、文件夹名、依赖名或端口号猜测                 | `unknown`，先核实                   |
| 探针完成启动且健康检查通过                                     | 本机当次 `fact`，不是跨机器事实     |
| 端口可连接，但未验证协议、schema、凭据                         | `inference`，不能写“数据库 ready”   |
| 命令执行失败、健康超时、依赖缺失                               | `blocked`，保留失败码和最小修复提示 |

## 最小可执行契约

一个服务只有同时满足以下条件，才适合被描述为“可启动”：

- 启动 argv 与 cwd 来自真实文件，不依赖当前 shell 碰巧在哪；
- 所需工具版本已检查；
- 应用端口与依赖端口不混淆；
- 健康检查有明确 URL/TCP 端口，或诚实标记缺失；
- 数据库/缓存/MQ/上游依赖有 provider 或明确的 `host-service`；
- secret 通过引用注入；
- init/build 有幂等边界，探针结束后能停止自己启动的进程；
- 报告保留失败码、脱敏日志摘要和下一步。

## 遇到不确定时

- 多个可启动模块时，不要默认根目录就是服务；按 main class、bin、framework plugin、脚本和端口逐个确认。
- 开发服务器能启动不等于生产构建可启动；需要构建时分别记录 dev 与 production 路径。
- 前端 dev server 的 `/` 返回 HTML 只能证明进程可用；API、WebSocket、worker 和数据库仍需各自证据。
- 只有 worker/cron 时不要伪造 HTTP 健康检查；使用进程存活、日志 readiness 或明确的队列检查。
- 本机已有用户服务时，不自动 reset、清数据或杀死工作树外进程。
- 安装宿主机工具属于显式副作用：先展示 `environmentStatus` 的计划，得到用户同意后才调用 `environmentInstall`；不得用任意 shell 字符串替代固定 argv。
- 不允许把本机工具路径、版本或 binding 写回仓库画像；`environmentRegister` 只写 `.qabirc/runtime/testbed/environment-bindings.json`。
