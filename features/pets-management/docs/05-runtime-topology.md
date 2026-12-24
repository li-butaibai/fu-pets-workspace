# 运行拓扑设计

> 本文件是运行配置的可视化视图，不是配置真源。请直接修改
> `features/<feature>/launch/manifest.yaml` 与 `launch/environment.yaml`；
> 下次生成或检测到 YAML 变化时，本文件会重新投影并撤销过期的审阅标记。
<!-- qabirc:runtime-topology-source:sha256:bd51739605e2cf1e41957890509415d17e1eb45fc6d2edee1aa38694002f4635 -->
<!-- qabirc:runtime-topology:begin -->
## 本次需求要做什么

> **运行准备速览**：范围状态 **待确认候选** · 选中服务 **2** 个 · 依赖/Mock **1** 项 · 阻塞诊断 **1** 项

**标题**：pets-management

**目标**：管理宠物及其社交

## 计划怎么干

- 业务方案：`docs/03-business-design.md`
- 技术方案：`docs/04-technical-design.md`
- 技术方案覆盖：
  - 设计目标与范围
  - 技术现状与约束
  - 目标架构
  - 详细设计
  - 参考资料
- 交付顺序：预检 → 业务方案 → 技术方案 → 运行设计 → 实现/验证

## 候选启动拓扑

以下 2 个服务是仓库运行画像给出的候选，不代表本需求都需要启动。请在 Runtime 页面按技术影响范围选择并确认服务。

| 依赖 / 数据 / Mock | 角色 | Provider | 状态 | 置信度 |
| --- | --- | --- | --- | --- |
| mysql | 数据库 | repo-compose:mysql | planned | fact |

## 需要安装 / 准备什么

> 来自仓库运行画像；版本以仓库 toolchain 为准，不要用 PATH 里的任意版本猜。

| 仓库 | 工具 | 版本 | 原因 |
| --- | --- | --- | --- |
| pets-community | node | — | package.json 存在 |
| pets-community | npm | — | 由 package-lock.json 判定 |
| pets-management-service | jdk | >=21 | pom.xml 声明编译级别 |
| pets-management-service | mvnw | — | 仓库自带 ./mvnw，无需全局 mvn |
| pets-management-service | docker | — | 仓库自带 compose.yaml 起中间件 |

## 本地环境与建议

- 仓库依赖使用 Compose provider：优先安装 Docker Desktop/Compose；如果本机已有 MySQL/Redis，请在「运行环境」登记为 external/local provider，而不是继续依赖手工进程。
- JDK 以仓库 toolchain 为准（>=21）；安装后在「运行环境」登记 JDK 路径或设置 JAVA_HOME，避免探针只查 PATH 造成假缺失。
- 先启动依赖并确认健康，再启动应用；如果端口已经监听，直接复用并跑健康检查，不要重复启动。
- 设计完成后必须实际启动一次并记录结果；失败时先修正本机绑定或 provider，再重新生成此文档。

## 拓扑架构

> 下图与摘要由 `launch/manifest.yaml`、`launch/environment.yaml` 确定性生成；本块不是运行配置真源。

<!-- qabirc:runtime-topology-graph:begin -->
```mermaid
flowchart LR
  subgraph services["服务与 API"]
    n0["pets-community/app（服务）"]
    n1["pets-management-service/app（服务）"]
  end
  subgraph infrastructure["依赖、数据与 Mock"]
    n2[("mysql（数据库）")]
  end
  n1 -.->|需要 · 推断| n2
```
<!-- qabirc:runtime-topology-graph:end -->

## 拓扑摘要

| 节点 | 角色与类型 | Provider | 状态 | 置信度 |
| --- | --- | --- | --- | --- |
| pets-community/app | 服务（service） | — | planned | fact |
| pets-management-service/app | 服务（service） | — | planned | inference |
| mysql | 数据库（dependency） | repo-compose:mysql | planned | fact |

| 上游 | 下游 | 关系 | 置信度 |
| --- | --- | --- | --- |
| pets-management-service/app | mysql | 需要 | inference |

## 服务参数

| 服务 | 端口 | 健康检查 | 依赖 |
| --- | --- | --- | --- |
| pets-community/app | — | — | — |
| pets-management-service/app | 8080 | HTTP http://127.0.0.1:8080/actuator/health · 200 | provider:pets-management-service:mysql |

**启动命令与工作目录**：
- **pets-community/app**（cwd: `.`）：`npm` `run` `dev`
- **pets-management-service/app**（cwd: `.`）：`./mvnw` `spring-boot:run`

## 服务纳入理由

> 理由由服务角色、依赖方向、启动依赖和 manifest 置信度确定性生成；推断项不会被写成已验证事实。

| 服务 | 为什么纳入拓扑 | 依据 | 置信度 |
| --- | --- | --- | --- |
| pets-community/app | 仓库运行配置声明了可启动进程，是 Feature 运行与验证链路的候选组件；仓库运行画像将其声明为 run 启动项 | `launch/manifest.yaml#repos.pets-community.services.app`；未发现更强角色信号，按运行服务纳入；`profile.runtime.start.app`；`package.json:scripts.dev` | fact |
| pets-management-service/app | 仓库运行配置声明了可启动进程，是 Feature 运行与验证链路的候选组件；仓库运行画像将其声明为 run 启动项；运行依赖 provider：pets-management-service:mysql；角色或启动命令仍为推断项，审阅时需要确认 | `launch/manifest.yaml#repos.pets-management-service.services.app`；未发现更强角色信号，按运行服务纳入；`profile.runtime.start.app`；`pom.xml` | inference |

## 诊断

- **error / RUNTIME_SERVICE_SCOPE_UNRESOLVED**：当前服务范围来自仓库运行画像的候选集合，尚未按 Feature 确认；请在 Runtime 页面选择本次实际需要的服务，确认依赖闭包后再审批和启动

<!-- qabirc:runtime-topology:end -->
## 确认说明

- 审阅架构图、服务参数、诊断与上述两份 YAML。
- 可在 Feature Runtime 页面或 ACP 对话中确认这份运行设计；确认前不会启动/写入运行契约。
- YAML 变化后需要重新审阅；已审阅状态只对当前 YAML 内容有效。
