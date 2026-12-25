---
stage: design
summary: 定义 PLV RAG 的 Docker 部署架构、运行环境、配置管理、持久化、运维机制以及 REST API 和 MCP 对外接口。
changes:
  - date: 2026-12-09
    note: 建立部署与接口设计文档，整理 Docker 部署、环境配置及多入口接口设计方向。
  - date: 2026-12-09
    note: 整合 S1-01 至 S1-06 已确认的部署与接口决策，补齐环境变量、网络、持久化、REST、MCP、SSE、认证和接口验收规范。
  - date: 2026-12-19
    note: 同步交付修复后的接口契约，补充质量评估 REST 入口、引用原文与流式引用语义，以及按操作隔离的幂等键规则。
  - date: 2026-12-25
    note: 同步 Web 控制台升级所依赖的全量索引重建、质量评估、任务跟踪与检索实验室接口能力。
---

# PLV RAG 系统部署与接口设计

## 1. 文档概述

### 1.1 编写目的

本文档定义 PLV RAG 的部署方式、运行环境、配置管理、数据持久化和运维要求，并统一规划 REST API 与 MCP 的外部调用方式。

为后续开发、部署、系统集成和运行维护提供统一依据。

### 1.2 设计范围

- Docker Compose 部署架构。
- 容器职责与网络关系。
- 环境变量及密钥管理。
- 数据持久化与备份恢复。
- 服务健康检查与日志。
- REST API 接口契约。
- MCP 工具契约。
- SSE 流式问答。
- 外部系统集成约束。
- 接口认证、错误处理和安全要求。

## 2. 部署架构

### 2.1 部署模式

采用 Docker Compose 进行单机部署。

应用和基础设施统一管理，数据库、文件资源通过持久化机制保存。

部署模式：

- Development：本地运行前后端，Docker 运行 PostgreSQL。
- Test：Docker Compose 启动完整服务。
- Production：Docker Compose 启动完整服务。

通过基础 Compose 文件和环境覆盖文件管理不同运行环境，避免在不同环境中维护完全独立的部署定义。

### 2.2 容器规划

初期采用三个核心容器：

| 容器名称 | 技术 | 职责 |
|---|---|---|
| plv-rag-web | Nginx | 前端静态资源、Web 访问、API 反向代理 |
| plv-rag-api | Spring Boot | 核心业务、REST API、MCP |
| plv-rag-postgres | PostgreSQL + pgvector | 业务数据、任务和向量索引 |

LLM 和 Embedding 通过外部云端 API 调用，不部署本地模型容器。

三个容器分别承担访问入口、业务处理和数据存储职责。

初期不将 REST API、MCP 和 Knowledge Core 拆分为独立服务。

### 2.3 部署架构图

<div style="width:100%;overflow-x:auto;padding:14px 0;">
  <div style="min-width:560px;max-width:820px;margin:auto;font-family:inherit;">
    <div style="padding:13px;border:1px solid #3b82f6;border-radius:8px;text-align:center;">
      <strong>外部访问</strong>
      <div style="font-size:12px;margin-top:4px;">浏览器 · PLV DevFlow · 外部 MCP 客户端</div>
    </div>
    <div style="text-align:center;padding:8px;opacity:.65;">↓ HTTPS</div>
    <div style="border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:10px;padding:12px;">
      <div style="font-size:12px;text-align:center;opacity:.7;margin-bottom:10px;">Docker Compose · plv-rag-network</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
        <div style="padding:13px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">
          <strong>plv-rag-web</strong>
          <div style="font-size:12px;margin-top:4px;">Nginx · Web · API Proxy</div>
        </div>
        <div style="padding:13px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">
          <strong>plv-rag-api</strong>
          <div style="font-size:12px;margin-top:4px;">Spring Boot · REST · MCP</div>
        </div>
      </div>
      <div style="text-align:center;padding:8px;opacity:.65;">↓ 内部网络</div>
      <div style="padding:13px;border:1px solid #16a34a;border-radius:7px;text-align:center;">
        <strong>plv-rag-postgres</strong>
        <div style="font-size:12px;margin-top:4px;">PostgreSQL + pgvector + 中文检索扩展</div>
      </div>
      <div style="font-size:12px;text-align:center;opacity:.7;margin-top:10px;">持久化：数据库数据 / 原始文档 / 临时文件 / 日志</div>
    </div>
    <div style="text-align:center;padding:8px;opacity:.65;">↕ HTTPS 出站调用</div>
    <div style="padding:13px;border:1px dashed #d97706;border-radius:8px;text-align:center;">
      <strong>云端模型服务</strong>
      <div style="font-size:12px;margin-top:4px;">LLM API · Embedding API</div>
    </div>
  </div>
</div>

### 2.4 暂不引入的中间件

| 组件 | 当前方案 | 说明 |
|---|---|---|
| Redis | 不引入 | 当前不需要独立缓存或分布式协调 |
| RabbitMQ | 不引入 | 使用数据库任务表和内部线程池 |
| Kafka | 不引入 | 当前没有消息流平台需求 |
| MinIO | 不引入 | 初期使用宿主机持久化文件目录 |
| Langfuse | 后续评估 | 初期先建设基础观测能力 |

后续是否增加中间件，以实际业务需求、性能证据和运维复杂度为依据。

## 3. 项目部署目录

```text
plv-rag/
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── Dockerfile
├── frontend/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
├── deploy/
│   ├── compose.yaml
│   ├── compose.dev.yaml
│   ├── compose.prod.yaml
│   ├── postgres/
│   │   └── init/
│   └── nginx/
│       └── default.conf
├── data/
│   └── .gitkeep
├── scripts/
│   ├── start.ps1
│   ├── stop.ps1
│   ├── restart.ps1
│   ├── logs.ps1
│   ├── backup.ps1
│   └── restore.ps1
├── docs/
│   └── api/
│       ├── openapi.yaml
│       ├── mcp-tools.md
│       └── error-codes.md
├── .env.example
├── .gitignore
├── README.md
└── pom.xml
```

目录职责：

| 目录 | 职责 |
|---|---|
| backend | Spring Boot 后端项目 |
| frontend | Web 前端项目 |
| deploy | Docker Compose、数据库初始化和 Nginx 配置 |
| data | 本地持久化数据目录 |
| scripts | 启动、停止、日志、备份和恢复脚本 |
| docs/api | REST、MCP 和错误码契约 |
| docs | 项目设计及技术文档 |

部署配置和业务代码分离。

`data/` 用于本地运行数据，不提交实际文档、数据库文件或敏感信息。

## 4. 环境与配置管理

### 4.1 环境划分

| 环境 | 运行方式 | 用途 |
|---|---|---|
| Development | 本地启动应用，Docker 启动 PostgreSQL | 日常开发 |
| Test | Docker Compose 启动完整服务 | 集成测试和验收 |
| Production | Docker Compose 启动完整服务 | 正式运行 |

不同环境使用 Spring Profile 管理应用配置。

### 4.2 配置原则

- 使用 Spring Profile 区分运行环境。
- 公共配置与环境配置分离。
- 不在源码中写入环境专属配置。
- 数据库连接地址通过环境变量提供。
- 模型服务地址和模型名称通过环境变量提供。
- 敏感密钥不得进入前端、镜像或代码仓库。
- 统一使用 `PLV_RAG_` 作为应用自定义环境变量前缀。
- 不同环境可以使用不同模型、数据库和文件存储配置。

配置优先级和默认值需要在后端配置类中统一管理。

### 4.3 API Key 管理

云端 API Key 和数据库敏感配置统一由宿主机系统环境变量提供，通过 Docker Compose 注入 Backend 容器。

<div style="width:100%;overflow-x:auto;padding:10px 0;">
  <div style="min-width:460px;max-width:650px;margin:auto;font-family:inherit;">
    <div style="padding:12px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">
      <strong>宿主机系统环境变量</strong>
      <div style="font-size:12px;margin-top:4px;">模型 API Key · 数据库密码 · 集成 Token</div>
    </div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓ Compose 变量注入</div>
    <div style="padding:12px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">
      <strong>Backend 容器环境变量</strong>
    </div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓ Spring 配置读取</div>
    <div style="padding:12px;border:1px solid #16a34a;border-radius:7px;text-align:center;">
      <strong>Model Adapter</strong>
      <div style="font-size:12px;margin-top:4px;">调用云端 LLM / Embedding</div>
    </div>
  </div>
</div>

统一环境变量约定：

| 变量 | 用途 |
|---|---|
| `PLV_RAG_DB_URL` | PostgreSQL JDBC 连接地址 |
| `PLV_RAG_DB_USERNAME` | 数据库用户名 |
| `PLV_RAG_DB_PASSWORD` | 数据库密码 |
| `PLV_RAG_API_TOKEN` | 外部 REST / MCP 集成 Token |
| `PLV_RAG_STORAGE_PATH` | 原始文档存储路径 |
| `PLV_RAG_LLM_API_KEY` | LLM API 密钥 |
| `PLV_RAG_LLM_BASE_URL` | LLM API 地址 |
| `PLV_RAG_LLM_MODEL` | LLM 模型名称 |
| `PLV_RAG_EMBEDDING_API_KEY` | Embedding API 密钥 |
| `PLV_RAG_EMBEDDING_BASE_URL` | Embedding API 地址 |
| `PLV_RAG_EMBEDDING_MODEL` | Embedding 模型名称 |

具体模型供应商、模型名称及 API 地址根据实际接入服务确定。

Compose 配置示例：

```yaml
services:
  plv-rag-api:
    environment:
      SPRING_PROFILES_ACTIVE: prod

      PLV_RAG_DB_URL: ${PLV_RAG_DB_URL:?DB_URL is required}
      PLV_RAG_DB_USERNAME: ${PLV_RAG_DB_USERNAME:?DB_USERNAME is required}
      PLV_RAG_DB_PASSWORD: ${PLV_RAG_DB_PASSWORD:?DB_PASSWORD is required}

      PLV_RAG_API_TOKEN: ${PLV_RAG_API_TOKEN:?API_TOKEN is required}

      PLV_RAG_LLM_API_KEY: ${PLV_RAG_LLM_API_KEY:?LLM_API_KEY is required}
      PLV_RAG_LLM_BASE_URL: ${PLV_RAG_LLM_BASE_URL}
      PLV_RAG_LLM_MODEL: ${PLV_RAG_LLM_MODEL}

      PLV_RAG_EMBEDDING_API_KEY: ${PLV_RAG_EMBEDDING_API_KEY:?EMBEDDING_API_KEY is required}
      PLV_RAG_EMBEDDING_BASE_URL: ${PLV_RAG_EMBEDDING_BASE_URL}
      PLV_RAG_EMBEDDING_MODEL: ${PLV_RAG_EMBEDDING_MODEL}
```

安全要求：

1. 不在代码和配置文件中提交真实密钥。
2. 不将密钥写入 Dockerfile。
3. 不向前端暴露模型密钥或集成 Token。
4. 不在日志中打印密钥。
5. `.env.example` 只保留变量名称和非敏感示例。
6. `.env` 等本地敏感配置加入 `.gitignore`。
7. 模型密钥和 REST / MCP 集成 Token 分开管理。
8. API Token 轮换采用手动更新方式，更新后重启或重新加载服务。
9. 日志中必须对 Authorization 请求头及敏感配置脱敏。

API Key 缺失或外部模型服务不可用，不应导致应用基础服务无法启动；实际模型调用时应返回明确错误。

## 5. 网络与访问控制

### 5.1 网络规划

使用独立 Docker 网络：

`plv-rag-network`

初期网络和端口规划：

| 服务 | 容器端口 | 宿主机映射 | 访问方式 |
|---|---:|---|---|
| Web | 8080 | 8080 或部署指定端口 | 外部访问 |
| Backend | 8080 | 不映射 | Web 内部代理 |
| PostgreSQL | 5432 | 不映射 | Backend 内部访问 |

Web 负责统一外部 HTTP 访问入口：

- `/`：返回 Web 静态资源。
- `/api/`：反向代理至 Backend。
- `/mcp`：反向代理至 Backend MCP Endpoint。

生产环境通过 HTTPS 对外提供访问，TLS 可由前置反向代理或部署入口负责终止。

### 5.2 访问原则

- PostgreSQL 仅允许 Docker 内部网络访问。
- 生产环境不映射 PostgreSQL 公网端口。
- Backend 与 PostgreSQL 使用内部网络通信。
- Web 通过 Backend 提供的 API 获取业务数据。
- 外部 DevFlow 通过 REST API 或 MCP 访问知识服务。
- 外部模型调用使用 HTTPS。
- 外部 REST API 和 MCP 必须进行 Bearer Token 认证。
- 对外接口应具备必要的请求限制和访问控制。

健康检查接口是否允许匿名访问，由部署配置控制，不得返回敏感配置信息。

### 5.3 MCP 运行方式

MCP 与 REST API 共用 Backend 进程和 Knowledge Core。

采用：

**Streamable HTTP 传输方式**

MCP Endpoint：

`/mcp`

基本约束：

- 使用 MCP Streamable HTTP 协议。
- 使用 JSON-RPC 消息格式。
- 通过 Bearer Token 进行访问认证。
- 初期采用无状态服务端处理，不保存长期 MCP Session。
- 不通过 HTTP loopback 调用自身 REST API。
- MCP 工具直接调用 Application Services。

如果后续需要 stdio 模式，再通过独立启动入口适配，不改变核心业务服务。

## 6. 数据持久化

### 6.1 存储规划

| 数据 | 容器路径 | 宿主机存储 | 持久化方式 |
|---|---|---|---|
| PostgreSQL 数据 | `/var/lib/postgresql/data` | Docker 管理 | Docker Named Volume |
| 原始文档 | `/app/data/documents` | `./data/documents` | 宿主机目录挂载 |
| 临时文件 | `/app/data/temp` | `./data/temp` | 宿主机目录挂载 |
| 应用日志 | `/app/logs` | `./data/logs` | 宿主机目录挂载 |

数据库和原始文档分别持久化，不依赖容器自身可写层保存业务数据。

### 6.2 数据存储原则

- PostgreSQL 保存业务数据、文档元数据、Chunk、向量和任务数据。
- 文件目录保存原始文档及必要的文件资源。
- 向量数据存储在 pgvector 中。
- 容器重建不得导致业务数据丢失。
- 临时文件需要具备清理机制。
- 文件删除必须与文档生命周期状态保持一致。
- 数据库备份和原始文件备份分别执行。
- 恢复时需要保证数据库与原始文件的对应关系。

文件存储路径由系统配置提供，不能依赖用户上传文件名直接拼接物理存储路径。

## 7. 健康检查与日志

### 7.1 健康检查

| 服务 | 检查方式 | 目标 |
|---|---|---|
| Web | HTTP 健康检查 | 确认 Nginx 正常提供服务 |
| Backend | Spring Boot Actuator Health | 确认应用运行状态及必要依赖 |
| PostgreSQL | `pg_isready` | 确认数据库可接受连接 |

Backend 应能识别数据库连接异常，并区分基础应用健康状态与外部模型调用可用状态。

外部模型服务暂时不可用不应直接导致整个应用无法启动，但模型调用能力应能够报告不可用状态。

健康检查不得暴露 API Key、数据库密码、内部路径或其他敏感信息。

### 7.2 日志要求

至少记录：

- 请求 ID。
- 业务操作类型。
- 文档处理任务状态。
- 模型调用耗时。
- 模型 Token 使用量。
- 异常类型和错误码。
- 检索耗时与结果数量。
- 请求处理结果。
- 必要的任务重试信息。

日志安全要求：

1. 不得记录 API Key、Bearer Token 和数据库密码。
2. 不记录完整 Authorization 请求头。
3. 避免将完整文档内容写入普通运行日志。
4. 对用户输入及模型响应中的敏感信息进行必要处理。
5. 使用 Request ID 关联一次请求中的多个模块调用。
6. 模型调用日志和模型用量统计分开考虑，避免将敏感内容作为统计数据持久化。

## 8. 备份与恢复

### 8.1 备份对象

1. PostgreSQL 数据库。
2. 原始文档文件。
3. 必要的系统配置和部署配置。

真实密钥不应直接纳入普通备份文件。

### 8.2 备份策略

初始策略：

- 每日执行备份。
- 默认保留最近 7 份。
- 重要版本或重大变更前可额外执行手动备份。

备份方式：

| 对象 | 备份方式 |
|---|---|
| PostgreSQL | `pg_dump` 逻辑备份 |
| 原始文档 | 文件级备份 |
| 部署配置 | 备份非敏感配置和 Compose 文件 |

数据库和文件目录分别备份，备份文件应记录对应的备份时间和版本标识。

### 8.3 恢复要求

恢复时必须保证数据库记录与原始文件一致。

不得仅恢复数据库而遗漏对应文件，也不得仅恢复原始文件而使数据库记录指向不存在的资源。

恢复流程：

1. 确认数据库备份及文件备份对应关系。
2. 停止可能修改相关数据的业务任务。
3. 恢复 PostgreSQL 数据。
4. 恢复原始文档文件。
5. 检查文件与数据库关联。
6. 启动应用并检查数据库连接和文件访问。
7. 验证文档、Chunk、索引和检索功能。

恢复流程和脚本应在测试环境验证后，才能用于正式环境。

## 9. REST API 设计

### 9.1 设计原则

- 统一使用 `/api/v1` 作为接口版本前缀。
- 使用资源化路径和明确的 HTTP 方法。
- 请求和响应使用统一的数据契约。
- 业务错误使用统一错误结构。
- 文档导入、更新、删除等耗时任务返回任务 ID。
- 检索和问答复用 Knowledge Core。
- 支持普通响应和 SSE 流式问答。
- 使用 Bearer Token 认证外部集成请求。
- REST API 不暴露内部模块和数据库结构。

### 9.2 认证机制

外部 REST API 采用：

**HTTP Bearer Token**

请求头：

```http
Authorization: Bearer <access_token>
```

认证约束：

- 初期使用单一系统级集成 Token。
- Token 由宿主机环境变量 `PLV_RAG_API_TOKEN` 注入 Backend。
- REST API 与 Web 管理端认证分开管理。
- 不在响应和日志中返回 Token。
- Token 采用手动轮换方式。
- 认证失败返回统一错误结构。

初期不建设多用户、多租户或 RBAC 权限体系。

### 9.3 通用请求规范

统一前缀：

`/api/v1`

基本规范：

| 项目 | 约定 |
|---|---|
| 协议 | HTTPS |
| 数据格式 | JSON |
| 字符编码 | UTF-8 |
| 主键 | UUID |
| 时间 | ISO 8601，包含时区 |
| 认证 | Bearer Token |
| 请求标识 | X-Request-Id |

`X-Request-Id`：

- 客户端可以提供。
- 未提供时由服务端生成。
- 用于关联请求、日志和异常信息。

分页参数：

| 参数 | 默认值 | 约束 |
|---|---:|---|
| page | 0 | 从 0 开始 |
| size | 20 | 最大 100 |

### 9.4 统一响应结构

普通 JSON 响应采用：

```json
{
  "success": true,
  "data": {},
  "error": null,
  "requestId": "uuid",
  "timestamp": "2026-12-09T10:00:00Z"
}
```

字段说明：

| 字段 | 类型 | 说明 |
|---|---|---|
| success | boolean | 是否成功 |
| data | object / array / null | 业务数据 |
| error | object / null | 错误信息 |
| requestId | string | 请求标识 |
| timestamp | string | 响应时间 |

失败响应示例：

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "DOCUMENT_NOT_FOUND",
    "message": "Document does not exist"
  },
  "requestId": "uuid",
  "timestamp": "2026-12-09T10:00:00Z"
}
```

SSE 流式响应不使用上述普通 JSON 包装结构。

### 9.5 REST 接口清单

#### 文档管理

| 方法 | 路径 | 用途 | 处理方式 |
|---|---|---|---|
| POST | `/api/v1/documents` | 上传并创建文档 | 异步 |
| GET | `/api/v1/documents` | 文档分页查询 | 同步 |
| GET | `/api/v1/documents/{id}` | 查询文档详情 | 同步 |
| GET | `/api/v1/documents/{id}/versions` | 查询文档版本 | 同步 |
| POST | `/api/v1/documents/{id}` | 上传新版本并触发处理 | 异步 |
| POST | `/api/v1/documents/{id}/reindex` | 重新索引文档 | 异步 |
| DELETE | `/api/v1/documents/{id}` | 删除文档 | 异步 |
| POST | `/api/v1/index/rebuild` | 全量重建索引代际 | 异步 |

上传接口采用 `multipart/form-data`。

主要参数：

- `file`：必填，原始文档文件。
- `title`：可选，文档标题。
- `metadata`：可选，文档元数据。

上传成功返回 HTTP 202，包含 `documentId` 和 `taskId`。文档更新与全量索引重建同样通过异步任务受理，返回 `taskId`，由任务中心或任务查询接口跟踪执行状态。

删除操作返回 HTTP 202 和任务 ID，不要求等待全部文件和索引资源清理完成。

文件上传必须校验文件大小、扩展名、MIME 类型及实际文件内容。物理存储路径由系统生成。

#### 知识服务

| 方法 | 路径 | 用途 |
|---|---|---|
| POST | `/api/v1/knowledge/search` | 知识检索 |
| POST | `/api/v1/knowledge/query` | RAG 普通问答 |
| POST | `/api/v1/knowledge/context` | 获取知识上下文 |
| POST | `/api/v1/knowledge/query/stream` | SSE 流式问答 |

知识服务接口统一使用相同的检索过滤规则和 Citation DTO。

#### 任务管理

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/api/v1/tasks/{id}` | 查询异步任务 |
| POST | `/api/v1/tasks/{id}/retry` | 重试失败任务 |
| POST | `/api/v1/tasks/{id}/cancel` | 取消允许取消的任务 |

任务进度字段可以根据实际处理情况返回。

如果无法可靠统计进度，应返回 `null`，不能生成虚假的进度百分比。

#### 质量评估（F-13 / D-4 运行时入口）

| 方法 | 路径 | 用途 | 处理方式 |
|---|---|---|---|
| GET | `/api/v1/evaluation/datasets` | 查询评估数据集概览 | 同步 |
| POST | `/api/v1/evaluation/datasets/seed` | 导入内置种子评估数据集（幂等） | 同步 |
| POST | `/api/v1/evaluation/datasets` | 导入自定义评估样本（幂等） | 同步 |
| POST | `/api/v1/evaluation/runs` | 触发质量评估 | 异步（返回 202 与 taskId） |
| GET | `/api/v1/evaluation/runs/{taskId}` | 查询评估结果 | 同步 |
| GET | `/api/v1/evaluation/runs` | 查询评估历史结果（可按 datasetName 过滤） | 同步 |

评估执行复用异步任务机制（任务类型 `EVALUATION_RUN`），结果尚未产出时查询返回 `RUNNING` 视图。

#### 系统接口

| 方法 | 路径 | 用途 |
|---|---|---|
| GET | `/api/v1/health` | 服务健康状态 |
| GET | `/api/v1/system/info` | 系统基本信息 |

系统信息接口不得返回密钥、数据库密码和敏感部署信息。

健康检查接口的匿名访问规则由部署配置决定。

### 9.6 知识检索请求与响应

知识检索主要输入：

- `query`：检索内容。
- `topK`：返回结果数量。
- `documentIds`：可选，限定文档范围。

检索响应应包含：

- 检索结果列表。
- 片段内容。
- 文档标识。
- 文档版本标识。
- Chunk 标识。
- 来源定位信息。
- 检索分数。

具体字段由 OpenAPI 契约定义。

### 9.7 RAG 问答请求与响应

普通问答请求主要包含：

- `question`：用户问题。
- `topK`：检索数量。
- `includeCitations`：是否返回引用。

RAG 响应至少包含：

- `requestId`
- `answer`
- `citations`
- `usage`

其中：

- `answer` 为模型生成的回答。
- `citations` 为真实检索结果对应的引用。
- `usage` 为模型使用量信息。
- `grounded` 可以用于表达回答是否具有足够检索依据。

`grounded` 只代表检索依据是否充足，不代表模型回答绝对正确。

引用对象统一采用以下字段：

| 字段 | 说明 |
|---|---|
| citationId | 引用标识 |
| documentId | 文档 ID |
| documentTitle | 文档标题 |
| documentVersionId | 文档版本 ID |
| chunkId | Chunk ID |
| content | 被引用的内容 |
| sourceLocator | 原始来源定位信息 |

引用必须来自真实检索结果，不能直接信任模型生成的引用 ID。

引用 `content` 取自真实 Chunk，经敏感信息脱敏并做长度控制（超限截断，F-03）；`includeCitations=false` 时 `citations` 为空数组（同步与流式一致）。

### 9.8 SSE 流式问答

独立接口：

`POST /api/v1/knowledge/query/stream`

请求 Body 与普通 `/knowledge/query` 保持一致。

响应类型：

`Content-Type: text/event-stream`

事件定义：

| 事件 | 用途 |
|---|---|
| message_start | 开始处理当前问答 |
| retrieval_complete | 检索完成 |
| content_delta | 返回增量回答内容 |
| citation | 返回引用信息 |
| message_complete | 当前问答正常完成 |
| error | 当前问答处理失败 |

处理规则：

1. 开始处理时发送 `message_start`。
2. 检索结束后发送 `retrieval_complete`。
3. 模型生成过程中通过 `content_delta` 返回增量内容。
4. 引用通过 `citation` 事件返回；`includeCitations=false` 时 `citations` 为空数组（与同步问答一致，事件序列不变）。
5. 正常完成时发送 `message_complete`。
6. 发生异常时发送 `error` 后关闭流。
7. 完成事件发出后不得继续发送内容事件。
8. 通过心跳维持长连接。

浏览器端采用 Fetch Streaming 消费 SSE，而不是直接使用原生 EventSource。

原因是当前接口使用 POST 请求，并且需要通过 Authorization 请求头传递 Bearer Token。

Nginx 对该接口关闭响应缓冲，避免流式内容被代理层集中缓存后才返回。

MCP 不复用上述 REST SSE 事件协议。

### 9.9 错误码规范

HTTP 状态码与业务错误码结合使用。

| HTTP 状态 | 错误码 | 含义 |
|---:|---|---|
| 400 | INVALID_REQUEST | 请求参数无效 |
| 401 | UNAUTHORIZED | 未提供认证信息 |
| 401 | INVALID_TOKEN | Token 无效 |
| 403 | ACCESS_DENIED | 无权访问 |
| 404 | DOCUMENT_NOT_FOUND | 文档不存在 |
| 404 | TASK_NOT_FOUND | 任务不存在 |
| 409 | RESOURCE_CONFLICT | 资源状态冲突 |
| 413 | FILE_TOO_LARGE | 文件超过大小限制 |
| 415 | UNSUPPORTED_FILE_TYPE | 不支持的文件类型 |
| 422 | PROCESSING_FAILED | 业务处理失败 |
| 429 | RATE_LIMITED | 请求过于频繁 |
| 500 | INTERNAL_ERROR | 内部错误 |
| 502 | MODEL_PROVIDER_ERROR | 模型供应商调用失败 |
| 503 | SERVICE_UNAVAILABLE | 服务暂不可用 |
| 504 | MODEL_TIMEOUT | 模型调用超时 |

错误响应必须包含可识别的错误码和请求标识。

不能将 API Key、Token、内部堆栈和敏感文件路径直接返回给调用方。

### 9.10 幂等与请求限制

对以下可能重复提交的操作支持 `Idempotency-Key`：

- 文档上传。
- 文档更新。
- 文档重新索引。
- 任务重试。

处理规则：

1. 客户端提交幂等键。
2. 服务端记录幂等键和对应业务结果。
3. 有效期内相同幂等键重复提交，返回原有结果。
4. 不重复创建任务或重复执行相同操作。
5. 幂等键与请求内容不匹配时返回明确冲突错误。
6. 幂等键按操作类型隔离：唯一约束为 `(operation, idempotency_key)`，同一幂等键用于不同接口互不影响。
7. 幂等重放返回首次请求保存的业务结果（如文档更新返回首次请求的版本号与任务 ID），不因后续操作改变。

请求限制：

- Backend 统一管理外部请求限流。
- 模型调用和文件上传可设置独立限制。
- 超出限制返回 HTTP 429。
- 不在初期引入独立限流中间件。

### 9.11 REST 契约管理

REST API 使用 OpenAPI 3.x 维护接口契约。

建议文件：

`docs/api/openapi.yaml`

开发约束：

- Java Request / Response DTO 与 OpenAPI 契约保持一致。
- 使用 Jakarta Validation 进行参数校验。
- 使用 Swagger UI 提供接口文档。
- 错误码统一维护。
- 不直接将内部领域对象作为对外响应 DTO。

## 10. MCP 接口设计

### 10.1 设计原则

MCP 用于向外部 Agent 提供标准工具调用能力。

MCP 工具直接调用 Knowledge Core 的 Application Services，不通过 HTTP 回环调用 REST API。

初期采用：

- Streamable HTTP。
- JSON-RPC。
- Bearer Token 认证。
- 无状态服务端处理。
- 统一的工具输入和输出 Schema。

MCP Endpoint：

`/mcp`

### 10.2 认证与传输

MCP 采用 Streamable HTTP 传输。

外部客户端通过 HTTP 请求调用 MCP 服务，使用 Bearer Token 进行认证。

认证请求头：

```http
Authorization: Bearer <access_token>
```

安全约束：

- 使用与 REST API 相同的系统级集成 Token。
- MCP 与 REST API 共用认证配置。
- 不保存长期 MCP Session。
- 按 MCP Streamable HTTP 协议要求处理消息和会话相关头部。
- 不允许绕过统一认证直接访问工具。
- MCP 错误按照 MCP Tool Error 或 JSON-RPC Error 返回，不直接将 HTTP 状态码作为工具业务错误。

### 10.3 初始工具范围

初期只提供三个知识服务工具：

| 工具 | 用途 |
|---|---|
| `knowledge_search` | 搜索知识片段 |
| `knowledge_query` | 基于知识库进行问答 |
| `knowledge_get_context` | 获取可供 Agent 使用的知识上下文 |

MCP 初期不提供以下工具：

- 文档上传。
- 文档更新。
- 文档删除。
- 任务重试。
- 任务取消。
- 模型配置管理。
- 系统管理。

文档管理能力由 REST API 承担。

### 10.4 工具输入 Schema

#### knowledge_search

用途：根据查询内容搜索知识片段。

| 参数 | 类型 | 必填 | 约束 | 默认值 |
|---|---|---|---|---|
| query | string | 是 | minLength=1 | - |
| topK | integer | 否 | 1～20 | 5 |
| documentIds | array[string] | 否 | UUID 数组 | - |

#### knowledge_query

用途：基于知识库检索并生成回答。

| 参数 | 类型 | 必填 | 约束 | 默认值 |
|---|---|---|---|---|
| question | string | 是 | minLength=1 | - |
| topK | integer | 否 | 1～20 | 5 |
| includeCitations | boolean | 否 | - | true |

#### knowledge_get_context

用途：获取适合外部 Agent 使用的知识上下文。

| 参数 | 类型 | 必填 | 约束 | 默认值 |
|---|---|---|---|---|
| query | string | 是 | minLength=1 | - |
| topK | integer | 否 | 1～20 | 5 |
| maxTokens | integer | 否 | 100～12000 | 4000 |

工具参数 Schema 必须与实际 Java 参数校验保持一致。

### 10.5 工具输出结构

MCP 工具结果建议同时包含：

- `structuredContent`：结构化业务数据。
- `content`：面向调用方的可读内容。
- `isError`：是否发生工具执行错误。

知识检索和问答结果应保留引用来源信息，方便外部 Agent 追溯回答依据。

### 10.6 错误处理

MCP 错误处理需要区分：

1. JSON-RPC 协议级错误。
2. MCP 工具调用错误。
3. 业务服务错误。
4. 外部模型调用错误。

错误信息应包含可识别的错误码和安全的错误说明。

不能将内部异常堆栈、密钥和敏感配置暴露给 MCP 调用方。

### 10.7 DevFlow 集成

PLV DevFlow 通过 REST API 或 MCP 使用知识服务。

双方保持职责独立：

| 系统 | 职责 |
|---|---|
| PLV RAG | 文档处理、知识管理、索引、检索、RAG、引用 |
| PLV DevFlow | 工作流编排、Agent 生命周期、研发任务执行、测试与交付 |

集成约束：

- PLV RAG 独立运行，不依赖 DevFlow。
- DevFlow 通过标准接口使用知识能力。
- MCP 和 REST API 复用同一 Application Services。
- 外部系统不依赖 PLV RAG 内部模块和数据库结构。
- 不自动将 DevFlow 全部执行日志写入知识库。
- 经过审查的长期经验可以作为知识文档导入。

## 11. 接口契约管理

### 11.1 设计状态

S1-06 接口契约设计已经完成。

| 设计项 | 已确认内容 | 状态 |
|---|---|---|
| REST 请求规范 | 请求头、参数、分页、校验 | 设计完成 |
| REST 响应规范 | 成功响应、错误响应 | 设计完成 |
| 文档接口 | 上传、查询、版本、重建索引、删除 | 设计完成 |
| 检索接口 | 查询条件、过滤参数、返回结构 | 设计完成 |
| RAG 接口 | 问答参数、引用、使用量 | 设计完成 |
| SSE 接口 | 事件类型、结束和异常事件 | 设计完成 |
| MCP Schema | 三个初始工具的输入输出 | 设计完成 |
| 认证机制 | Bearer Token | 设计完成 |
| DevFlow 契约 | REST / MCP 调用边界及错误约定 | 设计完成 |

设计完成不代表 OpenAPI 文件、Java DTO 或 MCP 工具代码已经实现。

### 11.2 契约文件

后续开发统一维护以下文件：

```text
plv-rag/
└── docs/
    └── api/
        ├── openapi.yaml
        ├── mcp-tools.md
        └── error-codes.md
```

文件职责：

| 文件 | 内容 |
|---|---|
| openapi.yaml | REST API 请求、响应、认证和错误契约 |
| mcp-tools.md | MCP 工具定义、输入 Schema、输出结构 |
| error-codes.md | 统一错误码、HTTP 状态和错误说明 |

接口契约应作为前后端、MCP 客户端和外部集成方共同遵循的协议依据。

### 11.3 开发约束

1. REST API 实现必须遵循 OpenAPI 契约。
2. MCP 工具必须遵循对应的 Input Schema。
3. Java DTO 与外部契约保持一致。
4. 错误码由统一定义管理。
5. 接口发生不兼容变更时，应同步更新契约和版本策略。
6. 契约变更不能擅自改变 Knowledge Core 的业务职责。

## 12. 部署与接口验收要求

### 12.1 部署验收

部署验收至少包括：

- Docker Compose 能够完整启动服务。
- Web 能够正常访问 Backend API。
- Backend 能够连接 PostgreSQL。
- pgvector 扩展可用。
- zhparser 安装和中文检索能力通过实际验证。
- 原始文件和数据库数据具备持久化能力。
- 容器重建后数据仍然存在。
- 系统能够通过环境变量读取模型配置。
- 敏感密钥不暴露给前端。
- PostgreSQL 生产环境不开放公网端口。
- 服务具备健康检查和基本日志。
- 数据库和原始文件可以分别备份及恢复。
- 恢复后数据库记录与原始文件关联正确。

### 12.2 REST 接口验收

接口验收至少包括：

- REST API 能够访问统一应用服务。
- Bearer Token 能够正确认证。
- 未认证请求返回 401。
- 无效 Token 返回明确错误。
- 文档上传能够创建异步任务。
- 文档任务能够查询处理状态。
- 文档删除能够正确进入异步清理流程。
- 检索结果能够返回真实来源。
- RAG 回答能够提供有效引用。
- 无足够知识依据时能够明确拒答。
- SSE 能够正确处理正常结束和异常情况。
- 重复提交幂等请求不会重复创建任务。
- 请求限流能够返回 HTTP 429。

### 12.3 MCP 接口验收

接口验收至少包括：

- MCP Streamable HTTP Endpoint 能够正常访问。
- MCP 能够通过 Bearer Token 认证。
- MCP 工具能够调用统一 Application Services。
- 三个工具的 Input Schema 与实现一致。
- 工具结果能够返回结构化数据和可读内容。
- 工具错误能够按照 MCP 协议正确返回。
- MCP 不通过 HTTP loopback 调用自身 REST API。
- MCP 检索及问答结果能够保留真实引用来源。

### 12.4 验收边界

本文件定义部署和接口设计要求。

上述内容是后续开发、集成测试和部署验收的依据，不代表系统已经完成部署、接口实现或生产环境验证。

实际验收需要结合：

- Docker Compose 启动记录。
- 数据库连接与扩展检查结果。
- 数据持久化和恢复测试。
- REST API 自动化测试。
- MCP Inspector 调用结果。
- SSE 实际流式调用记录。
- 模型调用及引用验证结果。