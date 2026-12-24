---
schema_version: 2
id: document:workspace:product-environments:overview
kind: document
document_type: product-environments
title: fu-pets-workspace · 产品环境与访问信息
repo: workspace
source_id: overview
status: active
analysis:
  status: analyzed
  confidence: high
  analyzed_at: '2026-12-24T01:27:55.059Z'
  source_revision: 605996b628a900a3de98836aca78f935e151ccc9bf1ec3dd6b783232624e0bdd
  source_files:
    - path: .qabirc/product-environments.yaml
      symbols: []
  evidence_refs:
    - product-environments:overview
curation:
  status: curated
  primary_topic_id: topic:product-environments
  related_topic_ids: []
  checked_at: '2026-12-24T01:33:22.386Z'
---

# fu-pets-workspace · 产品环境与访问信息总览

> 本文档由「环境与拓扑」注册表（`.qabirc/product-environments.yaml`）自动同步。密钥仅保存在本机系统加密密钥库中，不写入工作区、不进入 Git；文中凭证项点击后由主进程按策略向本机密钥库单次换取。

## 1. 总览

| 维度 | 数量 | 说明 |
| --- | --- | --- |
| 应用 | 2 | 来自代码库配置与手工维护 |
| 配置中心 | 5 | Nacos / Apollo / ConfigMap / .env 等 |
| 运行环境 | 5 | local / dev / test / stage / prod |
| 服务调用边 | 1 | 前后端与微服务间 Client 调用拓扑 |
| 待补全缺口 | 0 | 占位符或未绑定密钥的项 |

## 2. 应用清单

| 应用 ID | 应用名 | 所属仓库 | 类型 | 默认端口 | 别名 |
| --- | --- | --- | --- | --- | --- |
| `pets-community` | pets-community | `pets-community` | frontend | 5173 | pets-community |
| `pets-management-service` | pets-management-service | `pets-management-service` | service | 8080 | pets-management-service |

## 3. 应用调用拓扑

```mermaid
flowchart LR
  svc_pets_community["pets-community"]
  svc_127_0_0_1["127.0.0.1"]
  svc_pets_community -->|http · 外部| svc_127_0_0_1
```

## 4. 配置中心

| 类型 | 名称 | 环境 | 所属应用 | 服务地址 | Namespace / Group | DataIds |
| --- | --- | --- | --- | --- | --- | --- |
| env-file | pets-community (.env) | local | pets-community (pets-community) | .env | — | .env |
| env-file | pets-community (.env.development) | dev | pets-community (pets-community) | .env.development | — | .env.development |
| env-file | pets-community (.env.test) | test | pets-community (pets-community) | .env.test | — | .env.test |
| env-file | pets-community (.env.staging) | stage | pets-community (pets-community) | .env.staging | — | .env.staging |
| env-file | pets-community (.env.production) | prod | pets-community (pets-community) | .env.production | — | .env.production |

## 5. 各环境访问信息与数据源

### 本地 (Local) (`local`)

- **环境等级**：`local`
- **Agent 密钥访问策略**：需用户确认授权 (`ask`)
- **推导依据**：`pets-management-service/compose.yaml:2`、`pets-management-service/src/main/resources/application.yml:18`、`pets-community/.`、`pets-community/.env`

#### 访问入口

| 入口 | 类型 | 访问 URL | 域名 | 所属应用 | 凭证引用 |
| --- | --- | --- | --- | --- | --- |
| pets-community 服务端口 | web | http://localhost:5173 | — | pets-community (pets-community) | — |
| pets-management-service 服务端口 | api | http://localhost:8080 | — | pets-management-service (pets-management-service) | — |

#### 数据库与中间件

| 名称 | 所属应用 | 引擎 | 主机 | 端口 | 库 / Schema | 只读 | 凭证引用 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| mysql (mysql) | — | mysql | 127.0.0.1 | 3306 | — | 否 | — |

### 开发 (Dev) (`dev`)

- **环境等级**：`non-prod`
- **Agent 密钥访问策略**：需用户确认授权 (`ask`)
- **推导依据**：`pets-community/package.json:7`、`pets-community/package.json:8`、`pets-community/package.json:22`、`pets-community/.env.development:2`、`pets-community/.env.development`

#### 访问入口

| 入口 | 类型 | 访问 URL | 域名 | 所属应用 | 凭证引用 |
| --- | --- | --- | --- | --- | --- |
| pets-community (VITE_API_BASE_URL) | api | /api | — | pets-community (pets-community) | — |

### 测试 (Test) (`test`)

- **环境等级**：`non-prod`
- **Agent 密钥访问策略**：需用户确认授权 (`ask`)
- **推导依据**：`pets-community/package.json:10`、`pets-community/.env.test:2`、`pets-community/.env.test`

#### 访问入口

| 入口 | 类型 | 访问 URL | 域名 | 所属应用 | 凭证引用 |
| --- | --- | --- | --- | --- | --- |
| pets-community (VITE_API_BASE_URL) | api | https://test-api.example.com | test-api.example.com | pets-community (pets-community) | — |

### 预发 (Stage) (`stage`)

- **环境等级**：`non-prod`
- **Agent 密钥访问策略**：需用户确认授权 (`ask`)
- **推导依据**：`pets-community/package.json:8`、`pets-community/package.json:11`、`pets-community/.env.staging:2`、`pets-community/.env.staging`

#### 访问入口

| 入口 | 类型 | 访问 URL | 域名 | 所属应用 | 凭证引用 |
| --- | --- | --- | --- | --- | --- |
| pets-community (VITE_API_BASE_URL) | api | https://staging-api.example.com | staging-api.example.com | pets-community (pets-community) | — |

### 生产 (Prod) (`prod`)

- **环境等级**：`prod`
- **Agent 密钥访问策略**：禁止 Agent 读取 (`deny`)
- **推导依据**：`pets-community/.env.production:2`、`pets-community/.env.production`

#### 访问入口

| 入口 | 类型 | 访问 URL | 域名 | 所属应用 | 凭证引用 |
| --- | --- | --- | --- | --- | --- |
| pets-community (VITE_API_BASE_URL) | api | https://api.example.com | api.example.com | pets-community (pets-community) | — |

## 在产品中的位置

- 所属目录：产品环境与访问信息
- 归类理由：该文章承载跨应用的产品环境与访问信息（应用清单、服务调用拓扑、配置中心、local/dev/test/stage/prod 访问入口与 MySQL 依赖），其参与者是需要在各环境定位服务地址与依赖关系的研发、测试与运维人员；它不是单一服务的工程画像，而是横跨 pets-community 与 pets-management-service 的环境矩阵，因此置于 technical root 下，与 pets-community · 平台地图、pets-management-service · 平台地图形成平级 sibling——后两者各自覆盖单一服务的框架、端口与构建方式，本文覆盖跨服务的环境与访问拓扑。
