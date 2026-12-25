---
stage: design
summary: 定义 PLV AI Gateway 核心模块、统一调用、模型路由、供应商适配、数据模型、安全机制、异常处理及可观测性方案。
changes:
  - date: 2026-12-13
    note: |-
      建立系统详细设计，整合核心模块、API、数据模型、模型调用及资源管理方案。
  - date: 2026-12-14
    note: |-
      定稿 Adapter 接口边界；补充参数适配、Embedding 维度、路由约束、凭证字段、Free Plan 枚举、消失模型处理、Usage 字段、Key 哈希算法、重试语义、API 版本策略、限流、前端托管、测试隔离、术语表、单一事实来源、失败模式、可观测性、迁移回滚；同步决策状态表。
  - date: 2026-12-16
    note: |-
      可行性评审修订：补充 API Client 与审计模块/接口/表；密钥轮换改为密钥环配置；明确管理端认证；新增自适应扩展端口（目录发现、额度查询）与 PROVIDER_QUOTA_EXHAUSTED；补充 SSE 流内错误/注释行/慢消费处理；修正 PostgreSQL 不可用失败模式；补充 usage.retry_count、ESTIMATED 估算说明、数据保留清理与备份验收。
  - date: 2026-12-17
    note: |-
      免费额度与资源策略：补充 Embedding 批量输入与向量维度校验；明确免费层供应商的隐私边界；同步备选供应商池与真实调用预算门禁（见 development-plan.md §4.10）。
      执行评审修订：管理端令牌口径统一为仅内存保存，不写入 localStorage/sessionStorage 或其他持久/会话存储。
  - date: 2026-12-18
    note: |-
      完成 P0-3 数据模型定稿：第 8 章补充 V1–V3 迁移的字段、枚举、索引与约束清单，明确历史迁移不可修改。
  - date: 2026-12-21
    note: |-
      完成 P1-5 管理端认证基线：§10.3 明确频控落地口径（按客户端 IP 滑动窗口、非 GET 管理操作、阈值配置化、429 + Retry-After）；§11.1 新增 `ADMIN_RATE_LIMITED` 错误码。
  - date: 2026-12-22
    note: |-
      完成 P1-6 密钥轮换 Runbook：§10.2 第 6 条补充 Runbook 路径（`runbooks/credential-key-rotation.md`）与一次性回填机制（`GATEWAY_ENCRYPTION_BACKFILL`，单事务、幂等、失败快速中止）。
      完成 P1-7 API Client 与访问凭证管理：§10.1 补充落地口径（REVOKED 为终态、`last_used_at` 异步节流更新、scopes MVP 仅存储展示不做端点级执行、`/v1` 无业务端点时统一 400 与未认证 401 的区分）。
      完成 P1-8 审计日志：审计写入与业务同事务（`ADMIN`/`SYSTEM` 主体、MVP 仅记成功操作、`request_id` 随请求透传）；`GET /api/admin/audit-logs` 支持 action/target/时间窗口过滤与 limit/offset 分页（最终分页契约以 P1-10 冻结为准）。
  - date: 2026-12-23
    note: |-
      完成 P1-9 凭证连接验证：`POST /api/admin/credentials/{id}/verify` 采用两级探测（GET /models → chat/completions → embeddings 回退），应对模型列表公开类网关（NVIDIA NIM 实测）；401/403 标记 `INVALID`（脱敏 reason），验证通过自动恢复 `ENABLED` 并更新 `last_verified_at`；URL 拼接为 P2 Adapter `joinUrl` 的简化版。
---
# PLV AI Gateway 系统详细设计

## 1. 文档概述

### 1.1 编写目的

本文档基于《系统总体架构设计》，进一步明确 PLV AI Gateway 的核心模块实现方式、业务处理流程、数据组织、接口规范和安全策略。

本文档作为系统详细设计的主要依据，后续开发以此为基础实施。

### 1.2 设计范围

本次详细设计覆盖：

- 核心模块职责及协作关系。
- 统一模型调用 API。
- Provider Adapter 供应商适配机制。
- 模型映射与路由策略。
- 模型目录及免费政策管理。
- 账户与 API Key 管理。
- 使用量与额度跟踪。
- 数据模型及实体关系。
- 认证、安全与异常处理。
- 部署和测试要求。

### 1.3 基本约定

| 项目 | 设计约定 |
|---|---|
| 项目定位 | 独立部署的云端 AI 模型接入服务 |
| 开发语言 | Java 21 |
| 架构模式 | 模块化单体 |
| 对外接口 | REST API |
| 模型接口风格 | OpenAI Compatible |
| 数据库 | PostgreSQL |
| 前端 | Vue 3 + TypeScript |
| 模型来源 | 外部云端模型 API |
| 部署方式 | Docker |
| 主要调用方 | PLV RAG、PLV DevFlow |
| 应用框架版本 | Spring Boot 4.2.0 |
| HTTP 客户端 | WebClient |
| 流式响应 | WebClient + SseEmitter |

**单一事实来源约定**：本文档是系统决策与约束的权威来源；`project-overview.md`、`system-architecture.md`、`development-plan.md`、`README.md` 中涉及设计决策的内容仅为摘要，并应尽量引用本文档章节号；文档之间出现不一致时，以本文档为准，并优先回写修正其他文档。

术语统一见第 15 节术语表；正文首次出现时中英并列，之后统一使用首选词。

## 2. 核心模块设计

### 2.1 模块划分

| 模块 | 核心职责 | 主要数据 |
|---|---|---|
| Provider | 供应商基础信息及适配能力 | Provider |
| Account | 供应商账户管理 | Provider Account |
| Credential | API Key 管理及加解密 | Credential |
| Model | 模型目录和能力管理 | Model、Model Capability |
| Free Plan | 免费政策和限制信息 | Free Plan |
| Discovery | 模型发现、同步及来源管理 | Sync Job |
| Routing | 逻辑模型映射及账户选择 | Model Route |
| Adapter | 供应商 API 适配 | 外部 API 请求与响应 |
| Usage | 调用记录及 Token 统计 | Usage Record |
| Quota | 额度信息及使用情况 | Quota Snapshot |
| API Client | 调用方身份与访问凭证管理 | API Client、API Client Key 哈希 |
| Audit | 管理端敏感操作审计 | Audit Log |
| API | 统一模型 API 和管理 API | API Request / Response |
| Admin | 管理界面所需业务接口 | 管理数据视图 |

上述模块在同一个后端应用中运行，不独立部署。

### 2.2 核心模块协作关系

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:580px;max-width:760px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:13px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;font-weight:700;">API 接入层</div>
    <div style="text-align:center;color:#64748b;padding:5px;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;font-weight:700;">Application Services</div>
    <div style="text-align:center;color:#64748b;padding:5px;">↓</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;">
      <div style="padding:13px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong style="font-size:13px;">资源管理</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Provider<br/>Account<br/>Credential</div>
      </div>
      <div style="padding:13px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong style="font-size:13px;">模型管理</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Model<br/>Free Plan<br/>Discovery</div>
      </div>
      <div style="padding:13px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong style="font-size:13px;">调用管理</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Routing<br/>Usage<br/>Quota</div>
      </div>
    </div>
    <div style="text-align:center;color:#64748b;padding:5px;">↓</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;">
      <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">
        <strong>Provider Adapter</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">供应商 API 转换与调用</div>
      </div>
      <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
        <strong>Persistence</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">PostgreSQL 数据持久化</div>
      </div>
    </div>
    <div style="text-align:center;color:#64748b;padding:5px;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-weight:700;">外部云端模型供应商</div>
  </div>
</div>

模块协作原则：

1. API 层只负责接收请求、认证和响应，不实现核心业务规则。
2. Application Services 负责组织跨模块业务流程。
3. 资源管理、模型管理和调用管理模块通过明确接口协作。
4. Provider Adapter 负责外部 API 的协议适配。
5. 数据访问由各业务模块管理，不允许其他模块直接修改其内部数据。
6. Usage 和 Quota 采用独立的数据记录及处理逻辑。

## 3. 统一模型调用设计

### 3.1 接口设计

对外提供 OpenAI Compatible 风格接口，降低 PLV RAG、PLV DevFlow 等调用方的接入成本。

| 方法 | 接口 | 说明 |
|---|---|---|
| GET | `/v1/models` | 查询当前可调用模型 |
| POST | `/v1/chat/completions` | Chat 模型调用 |
| POST | `/v1/embeddings` | Embedding 模型调用 |
| GET | `/health` | 健康检查 |

MVP 优先实现上述接口。

**API 版本策略**：

- `/v1` 为 Gateway 对外 API 的版本标识，遵循语义化版本。
- 兼容性变更（新增字段、新增接口）不升版本。
- 破坏性变更（删除字段、改变字段语义、改变错误码契约）升级至 `/v2`，`/v1` 在过渡期内保留。
- OpenAI Compatible 风格作为 `/v1` 契约的一部分单独说明；与 OpenAI 原生接口的差异在接口文档中显式标注。

**Gateway 自身限流**：

- MVP 阶段 Gateway 不实现独立的 rate limiting，依赖供应商限流透传（`PROVIDER_RATE_LIMITED`）。
- 保留按 `api_client_id` 做限流扩展的字段与接口，后续按需启用。
- 管理 API 不做复杂限流，但需防止凭证创建等敏感操作的滥用（简单频控即可）。

### 3.2 模型标识

调用方使用 Gateway 内部配置的逻辑模型标识，而不是直接使用供应商模型标识。

示例：

```json
{
  "model": "free-chat-default",
  "messages": [
    {
      "role": "user",
      "content": "介绍一下 PLV AI Gateway"
    }
  ],
  "stream": false
}
```

逻辑模型示例：

| 逻辑模型 | 用途 |
|---|---|
| `free-chat-default` | 默认免费 Chat 模型 |
| `free-chat-fast` | 快速响应模型 |
| `free-embedding-default` | 默认 Embedding 模型 |

以上仅为配置命名示例，不代表已经确定具体供应商或模型。

逻辑模型与实际模型之间通过路由配置关联。

### 3.3 Chat API

请求参数采用 OpenAI Compatible 风格。

主要参数：

| 参数 | 类型 | 必需 | 说明 |
|---|---|---|---|
| model | String | 是 | Gateway 逻辑模型标识 |
| messages | Array | 是 | 对话消息 |
| stream | Boolean | 否 | 是否使用流式响应 |
| temperature | Number | 否 | 生成随机性参数 |
| top_p | Number | 否 | 采样参数 |
| max_tokens / max_completion_tokens | Number | 否 | 输出长度限制，按模型能力适配 |
| stop | Array / String | 否 | 停止条件 |

**`max_tokens` 与 `max_completion_tokens` 适配规则**：

- 调用方传入时，Gateway 保留原始字段名与值，不做静默改写。
- Adapter 根据目标 Model 的配置元数据（供应商支持的字段名）决定上游请求中发送哪个字段：
    - 若供应商/模型仅支持 `max_tokens`，则转换字段名后发送。
    - 若仅支持 `max_completion_tokens`，则转换字段名后发送。
    - 若两者都支持，优先使用调用方传入的字段名；调用方同时传入两者时以 `max_completion_tokens` 为准，并记录一次告警日志。
    - 若两者都不支持，按“不支持的参数”策略处理（见下）。
- **不支持的参数处理策略**：
    - 对于非关键参数（如 `top_p`、`stop`、`temperature`），默认忽略并在 Usage Record 中记录 `dropped_params`，同时返回可选警告字段（不改变 HTTP 成功语义）。
    - 对于具有重要业务意义的参数（`max_tokens` / `max_completion_tokens`、`stream`、`messages`），不支持时返回 `REQUEST_INVALID` 或 `MODEL_CAPABILITY_UNSUPPORTED`，不静默忽略。
- 供应商特有参数通过受控扩展字段处理，避免污染通用接口。

响应采用统一结构。

```json
{
  "id": "chatcmpl-gateway-example",
  "object": "chat.completion",
  "created": 1797180000,
  "model": "free-chat-default",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "PLV AI Gateway 是统一的云端模型接入服务。"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 120,
    "completion_tokens": 45,
    "total_tokens": 165
  }
}
```

示例用于说明统一响应形式，实际 Token 字段根据供应商返回情况提供，不可获取时应明确标记未知或不提供虚假数据。

### 3.4 Embedding API

请求示例：

```json
{
  "model": "free-embedding-default",
  "input": [
    "PLV AI Gateway",
    "统一云端模型接入服务"
  ]
}
```

响应采用统一向量结构：

```json
{
  "object": "list",
  "model": "free-embedding-default",
  "data": [
    {
      "object": "embedding",
      "index": 0,
      "embedding": [0.012, -0.024, 0.036]
    }
  ],
  "usage": {
    "prompt_tokens": 20,
    "total_tokens": 20
  }
}
```

Embedding 需要特别校验：

- 输入类型和数量。
- 模型是否具备 Embedding 能力。
- 向量维度是否符合实际模型输出。
- 批量输入限制。
- 供应商返回向量数量是否与输入对应。

向量维度不一致时，不允许静默截断或补齐。

**批量输入**：`/v1/embeddings` 的 `input` 必须支持一次提交多条文本（字符串数组），Gateway 按供应商批量限制拆分为一次或多次上游请求；调用方按批入库，不为每条文本单独发请求。批量输入降低请求次数，但不绕过供应商的 RPM/RPD/TPM 限制（免费层限额与资源策略见 `development-plan.md` §4.10）。

**维度可发现性**：

- Model 实体维护 `embedding_dimension` 字段（见 5.1）。
- `/v1/models` 返回的模型项中附带 `embedding_dimension`（对支持 Embedding 的模型），供调用方感知维度。
- 管理 API 的模型详情中暴露 `embedding_dimension`。
- 文档提示：调用方切换逻辑模型时，若目标模型的 `embedding_dimension` 与当前向量库不一致，需由调用方自行决定重建索引或维持原映射，Gateway 不做自动兼容。

**免费层供应商的隐私边界**：部分供应商的免费层会将输入内容用于改进其产品（如 Google Gemini 免费层）。使用此类免费层处理 PLV 自有文档或业务数据前，必须确认其数据处理条款；私有语料的 Embedding 入库应使用明确不训练用户的付费接口或本地离线方案。此项在接入任一供应商前按 `development-plan.md` §4.10 核实并记录。

### 3.5 SSE 流式响应

当 `stream=true` 时，Gateway 以 SSE 方式向调用方转发模型输出。

处理原则：

1. 接收调用请求并完成认证。
2. 解析模型及路由配置。
3. 建立供应商流式请求。
4. 将供应商流式事件转换为统一格式。
5. 持续向调用方输出事件。
6. 完成后发送结束事件。
7. 记录最终调用结果和使用量。

流式处理流程：

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:520px;max-width:680px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:12px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;"><strong>调用方发起 stream=true 请求</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>Gateway 建立供应商流式连接</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>事件转换与持续转发</strong><div style="font-size:11px;color:#64748b;margin-top:4px;">供应商事件 → 统一 SSE 事件</div></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;"><strong>调用方持续接收内容</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;"><strong>结束 / 超时 / 异常 / 客户端断开</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>收敛调用状态并写入 Usage Record</strong></div>
  </div>
</div>

补充要求：

- 不缓存完整流式响应后再统一返回。
- 客户端断开后，尽可能取消供应商侧未完成请求。
- 供应商连接超时和读取超时应分别控制。
- 发生错误时，使用统一错误事件或 HTTP 错误响应；响应开始后不能再修改 HTTP 状态码。
- 每次流式调用只生成一条最终 Usage Record。
- Token 数据以供应商最终 usage 信息为优先；无法获取时按未知或估算处理。
- 上游 SSE 中的注释行（如 `: OPENROUTER PROCESSING`）与空行必须被忽略或转为等价保活，不得视为 JSON 解析失败；必要时 Gateway 向调用方发送 SSE 注释行心跳。
- 上游在响应开始后返回的流内错误（如 OpenRouter SSE 中的 `error` 字段或 `finish_reason: "error"`）必须转换为统一 SSE 错误事件（包含统一错误码与 `request_id`）并收敛为一条失败/中断状态的 Usage Record，不得静默丢弃。

**Controller 与 Adapter 的桥接**：

- Adapter 的 `chatStream` 返回 `Flux<ChatStreamEvent>`（见 4.4）。
- Controller 返回 `SseEmitter`，在内部订阅 Flux，将 `ChatStreamEvent` 映射为统一 SSE 事件写入 `SseEmitter`。
- `SseEmitter` 的 `timeout` 显式设置为长于流式回答预期时长（建议 5 分钟），避免容器默认约 30 秒的掐断。
- `SseEmitter` 的 `onCompletion`、`onTimeout`、`onError` 回调中释放 Flux 订阅（`Disposable.dispose()`），确保客户端断开后上游请求被取消。
- **禁止在 Reactor Netty 事件循环线程上直接调用可能阻塞的 `SseEmitter.send()`**：需通过 `publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列写出；`send()` 抛出异常或发生超时时及时释放上游订阅，避免慢消费客户端阻塞上游读取。
- WebClient 的 `responseTimeout` 需大于预期最大流式时长（或与流式读取超时分别配置），与连接超时分别配置；流式请求不使用整包响应缓存。

### 3.6 模型列表接口

`GET /v1/models` 只返回当前允许通过 Gateway 调用的逻辑模型。

不直接暴露：

- 供应商 API Key。
- 供应商内部账户信息。
- 不可调用的模型凭证信息。
- 未授权访问的内部管理数据。

免费政策、账户额度及模型来源信息由管理 API 提供，不与 OpenAI Compatible 模型列表混合。

## 4. Provider Adapter 设计

### 4.1 设计目标

Provider Adapter 用于屏蔽不同模型供应商在以下方面的差异：

- API 地址和认证方式。
- 请求参数结构。
- 模型标识。
- Chat 响应结构。
- Embedding 响应结构。
- SSE 流式事件。
- 错误码和错误响应。
- Token 使用量字段。

核心业务模块不直接依赖具体供应商 SDK。

### 4.2 适配器结构

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:540px;max-width:720px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:13px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;font-weight:700;">Model Router</div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;font-weight:700;">Provider Adapter Interface</div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;">
      <div style="padding:14px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong>Adapter A</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">Provider A</div>
      </div>
      <div style="padding:14px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong>Adapter B</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">Provider B</div>
      </div>
      <div style="padding:14px 5px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong>Adapter C</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">Provider C</div>
      </div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-weight:700;">供应商原生 API</div>
  </div>
</div>

### 4.3 适配器能力

每个 Provider Adapter 根据供应商能力实现对应接口。

| 能力 | 说明 |
|---|---|
| Chat | 普通对话请求 |
| Chat Stream | 流式对话请求 |
| Embedding | 向量生成 |
| Model Discovery | 获取供应商模型目录，可选（通过 `ProviderModelCatalog` 扩展端口实现） |
| Quota Query | 获取供应商官方额度/限流信息，可选（通过 `ProviderQuotaSource` 扩展端口实现） |
| Usage Parsing | 解析供应商返回的 Token 数据 |
| Error Mapping | 将供应商异常转换为统一异常 |

适配器必须声明实际支持的能力，不能仅因为实现了接口就默认所有能力都可用。`ProviderCapabilities` 至少包含 `CHAT`、`CHAT_STREAM`、`EMBEDDING`，可选包含 `MODEL_DISCOVERY`、`QUOTA_QUERY`。

### 4.4 适配器统一接口

接口定稿如下（同步边界已确认：Adapter 内部使用 WebClient 返回 `Flux`，Controller 层通过 `SseEmitter` 桥接）：

```java
public interface ProviderAdapter {

    String providerCode();

    ProviderCapabilities capabilities();

    ChatResponse chat(
        ProviderRequestContext context,
        ChatRequest request
    );

    Flux<ChatStreamEvent> chatStream(
        ProviderRequestContext context,
        ChatRequest request
    );

    EmbeddingResponse embeddings(
        ProviderRequestContext context,
        EmbeddingRequest request
    );

    GatewayError mapError(
        ProviderError providerError,
        ProviderRequestContext context
    );
}
```

说明：

- `ProviderRequestContext` 提供实际模型、API 地址、凭证引用及供应商配置。
- `ProviderCapabilities` 描述适配器支持的能力（如 `CHAT`、`CHAT_STREAM`、`EMBEDDING`）。
- `ChatStreamEvent` 表示统一后的流式事件。
- `mapError` 将供应商错误转换为统一错误结构，不泄露供应商内部细节。
- 不支持的能力应明确返回 `MODEL_CAPABILITY_UNSUPPORTED`。
- 凭证解密和传递由受控的基础设施组件完成，不允许记录到日志。
- **Controller 桥接**：Controller 返回 `SseEmitter`，订阅 `Flux<ChatStreamEvent>`，在 `onCompletion` / `onTimeout` / `onError` 中释放订阅；详见 3.5。
- **同步边界**：Adapter 内部使用 WebClient；`chat` 与 `embeddings` 为阻塞式调用（Controller 线程等待），`chatStream` 为响应式 `Flux`。Servlet 服务器栈保持不变，不切换至 WebFlux。
- **错误映射覆盖范围**：`mapError` 至少覆盖 HTTP 400/401/402/403/404/408/429/5xx（含 529 过载）以及响应体内的内嵌错误（如 HTTP 200 响应中 `choices[].error`）；其中 402（余额/额度不足）与 403（预算/权限限制）映射为统一错误 `PROVIDER_QUOTA_EXHAUSTED`。流式响应开始后的流内错误事件由 `chatStream` 转换为统一错误事件并通过 `SseEmitter` 错误路径结束，同时记录最终状态。
- **可选扩展端口**：模型目录发现与额度查询不侵入核心调用接口，由 Adapter 按能力实现独立端口：
    - `ProviderModelCatalog`：`fetchModels(ProviderRequestContext)`，返回标准化模型描述（标识、能力、上下文长度、Embedding 维度等）；用于 OpenRouter `GET /api/v1/models`、Groq `GET /openai/v1/models`。
    - `ProviderQuotaSource`：`fetchQuota(ProviderRequestContext)`（主动查询，如 OpenRouter `GET /api/v1/key`）与 `parseRateLimitHeaders(headers)`（被动解析，如 Groq 响应头 `x-ratelimit-*`）。
    - 未实现扩展端口的适配器在 `ProviderCapabilities` 中不声明对应能力；同步与额度任务跳过该供应商并保持既有数据不变。

### 4.5 供应商接入流程

新增供应商时：

1. 创建 Provider 基础配置。
2. 实现 Provider Adapter。
3. 配置认证方式及 API 地址。
4. 配置模型能力及参数映射。
5. 执行连接和模型调用测试。
6. 将适配器注册到系统。
7. 配置可调用模型和路由。

新增供应商不应要求修改 PLV RAG 或 PLV DevFlow 的业务代码。

## 5. 模型与路由设计

### 5.1 模型管理

Model 表示 Gateway 可识别和管理的模型。

主要属性：

| 属性 | 说明 |
|---|---|
| id | 模型内部 ID |
| provider_id | 所属供应商 |
| model_code | 供应商原始模型标识 |
| name | 模型显示名称 |
| description | 模型说明 |
| status | 模型状态 |
| context_length | 上下文长度，允许未知 |
| embedding_dimension | Embedding 维度，仅对支持 Embedding 的模型有意义，允许未知 |
| capabilities | 支持的模型能力 |
| source | 信息来源 |
| last_verified_at | 最近确认时间 |
| last_seen_at | 最近一次在供应商目录中出现的时间（见 7.4） |

模型能力采用可扩展结构，不将模型类型限制为固定的单一枚举。

MVP 至少支持：

- CHAT
- EMBEDDING

未来可扩展：

- RERANK
- IMAGE
- AUDIO
- VIDEO

模型能力与模型是否免费是两个独立属性。

`embedding_dimension` 在 `/v1/models` 与管理 API 中暴露，供调用方感知切换模型时的维度变化（见 3.4）。

### 5.2 逻辑模型与实际模型映射

调用方只需要知道逻辑模型名称。

路由配置负责关联：

- 逻辑模型。
- 实际 Provider。
- 实际 Model。
- 可用 Account。
- 可用 Credential。
- 路由启用状态。

逻辑模型和实际模型之间不要求一一对应，后续可以支持一个逻辑模型配置多个候选路由。

MVP 默认一个逻辑模型配置一个明确的主路由，避免过早引入复杂调度。

### 5.3 路由策略

MVP 路由规则：

1. 根据请求中的逻辑模型查询路由。
2. 检查路由是否启用。
3. 检查实际模型是否可用。
4. 检查关联账户及凭证状态。
5. 检查必要的模型能力和使用限制。
6. 执行指定供应商调用。
7. 记录最终使用的模型、账户和凭证标识。

**MVP 路由约束**：

- 同一逻辑模型仅允许一条 `ENABLED` 路由；多条 `ENABLED` 路由在配置保存时拒绝并返回明确错误。
- 路由不可用时返回明确错误，由调用方决定是否更换逻辑模型或重试。
- 同一逻辑模型路由固定选择一个账户；Gateway 不自动跨账户切换。

不默认实现：

- 根据价格自动选择模型。
- 根据实时负载动态调度。
- 自动跨供应商切换。
- 通过多账户轮换规避供应商限额。

## 6. 供应商账户与免费政策设计

### 6.1 账户与凭证关系

一个 Provider 可以拥有多个 Account。

一个 Account 可以关联多个 Credential。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:500px;max-width:680px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:13px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;font-weight:700;">Provider</div>
    <div style="text-align:center;padding:5px;color:#64748b;">1 : N</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">Account A</div>
      <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">Account B</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">每个账户可以关联多个凭证</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:5px;">
        <div style="padding:10px 3px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:6px;font-size:11px;">Key A1</div>
        <div style="padding:10px 3px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:6px;font-size:11px;">Key A2</div>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:5px;">
        <div style="padding:10px 3px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:6px;font-size:11px;">Key B1</div>
        <div style="padding:10px 3px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:6px;font-size:11px;">Key B2</div>
      </div>
    </div>
  </div>
</div>

账户用于表达供应商侧的账户或组织归属；凭证用于表达具体 API Key。

不假设所有供应商都能通过 API 查询账户信息。账户名称和备注允许人工维护。

### 6.2 Credential 管理

Credential 主要属性：

| 属性 | 说明 |
|---|---|
| id | 凭证 ID |
| account_id | 所属账户 |
| name | 凭证名称 |
| secret_ciphertext | 加密后的 API Key |
| secret_nonce | 加密随机数 |
| secret_key_version | 加密密钥版本 |
| status | ENABLED / DISABLED / INVALID |
| last_used_at | 最近一次成功用于调用的时间，可为空 |
| last_verified_at | 最近一次连接验证时间，可为空 |
| invalid_reason | 标记为 INVALID 时的原因摘要，可为空 |
| created_at | 创建时间 |
| updated_at | 更新时间 |

管理要求：

- 新增凭证时加密保存。
- 查询接口不返回完整 API Key。
- 页面默认只展示脱敏后的 Key。
- 更新凭证时重新加密。
- 禁用凭证后不允许继续用于新请求。
- 删除凭证前检查其历史关联记录。
- 日志和异常信息禁止输出完整凭证。
- 上游返回认证失败时，可将凭证标记为 `INVALID` 并记录 `invalid_reason`（如上游状态码与简要信息），便于管理界面识别僵尸 Key。

### 6.3 免费政策管理

免费政策不能简单等同于某个模型的固定属性。

不同供应商可能按照以下维度限制：

- 供应商账户。
- 组织或项目。
- API Key。
- 模型。
- 模型能力。
- 时间窗口。
- 调用次数或 Token 数量。

因此 Free Plan 需要支持灵活的适用范围。

主要属性：

| 属性 | 说明 |
|---|---|
| id | 政策 ID |
| provider_id | 所属供应商 |
| model_id | 适用模型，可为空 |
| scope_type | 额度作用域，枚举见下 |
| scope_reference | 具体作用范围，语义随 scope_type 而定 |
| free_status | 免费状态 |
| quota_limit | 已知额度上限 |
| quota_unit | 额度单位 |
| rate_limit | 速率限制 |
| context_limit | 上下文限制 |
| effective_from | 生效时间 |
| effective_until | 失效时间 |
| source_url | 信息来源 |
| source_type | 官方 API / 官方文档 / 人工维护 |
| verified_at | 最近确认时间 |

**`scope_type` 枚举与 `scope_reference` 语义**：

| scope_type | scope_reference 语义 |
|---|---|
| `GLOBAL` | 空；适用于整个供应商 |
| `PROVIDER` | 供应商标识 |
| `ACCOUNT` | `provider_accounts.id` |
| `CREDENTIAL` | `credentials.id` |
| `MODEL` | `models.id` |
| `MODEL_CAPABILITY` | `models.id` + 能力标识（如 `CHAT`、`EMBEDDING`） |

`scope_type` 与 `scope_reference` 组合应能唯一标识政策的适用范围；保存时校验一致性。

免费状态建议：

- FREE：已确认免费。
- LIMITED：有条件限制的免费使用。
- PAID：付费。
- UNKNOWN：尚未确认。
- UNAVAILABLE：不可用。

未知数据保持未知，不以空值或零值冒充真实额度。

## 7. 模型发现与同步设计

### 7.1 发现方式

模型信息采用两种来源：

1. 官方 API 或官方模型目录接口。
2. 官方文档及人工维护。

不假设每个供应商都提供公开模型列表 API，也不将复杂网页爬取作为 MVP 的必要条件。

免费政策初期以人工维护和官方信息核对为主。

### 7.2 同步流程

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:520px;max-width:700px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:12px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;"><strong>触发同步</strong><div style="font-size:11px;color:#64748b;margin-top:4px;">定时任务 / 手动操作</div></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>识别供应商及发现能力</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;"><strong>获取官方模型信息</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>数据校验与标准化</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>更新 Model Catalog</strong></div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>更新同步记录及来源信息</strong></div>
    <div style="margin-top:10px;padding:10px;background:#fffbeb;border-left:3px solid #d97706;color:#92400e;font-size:12px;">同步失败：记录错误及失败时间，保留上一次成功数据，不覆盖有效目录。</div>
  </div>
</div>

**目录中消失的模型处理**：

- 同步时若某模型在供应商返回的目录中不再出现，不物理删除。
- 将该模型标记为 `status = UNAVAILABLE`，并保留 `last_seen_at` 作为最后一次出现在目录中的时间。
- 历史 Usage Record 仍引用该模型；不因模型状态变化而删除历史记录。
- 若路由指向该模型，调用时返回明确错误（`MODEL_DISABLED` 或 `MODEL_NOT_FOUND`，按模型是否存在但不可用区分）。
- 模型重新出现在目录中时，可恢复为 `AVAILABLE`（由同步任务判断，或由管理员手动启用）。

### 7.3 同步策略

| 内容 | 初始策略 |
|---|---|
| 模型目录 | 每日尝试同步，支持手动触发 |
| 免费政策 | 官方信息核对与人工维护 |
| 额度信息 | 根据供应商能力获取 |
| 同步失败 | 保留最后一次成功数据 |
| 同步记录 | 保存开始时间、结束时间、状态和错误信息 |

同步任务应支持单个供应商独立执行，避免某个供应商失败导致全部任务中断。

### 7.4 模型状态

模型需要区分：

- 是否存在于供应商目录（`AVAILABLE` / `UNAVAILABLE`）。
- 是否允许 Gateway 调用。
- 是否通过实际连接测试。
- 是否确认免费。
- 是否处于停用或不可用状态。

上述状态不可混为一个简单的 `enabled` 字段。

## 8. 数据模型设计

本章数据模型为 P0-3 定稿版本。Flyway 按历史迁移交付：V1 核心资源、V2 模型与路由、V3 用量与可观测性。后续阶段只允许为新增能力创建新版本迁移，不得修改或重写 V1–V3。

### 8.0 通用约定

| 约定 | 规则 |
|---|---|
| 主键 | 所有业务资源使用 `UUID` 主键，默认值 `gen_random_uuid()`。记录型表 `audit_logs` 也使用 `UUID` 主键 |
| 时间 | 统一使用 `TIMESTAMPTZ`；资源表包含 `created_at` 和 `updated_at`，一次性记录表只包含创建或发生时间 |
| 枚举 | 使用 `TEXT` 加具名 `CHECK` 约束。MVP 约束当前允许值，后续如需扩展能力或状态，按新增迁移调整对应约束 |
| JSON | 半结构化配置、原始额度响应或受限扩展参数使用 `JSONB`；不保存完整 Prompt、完整模型响应、完整 Authorization 头或凭证明文 |
| 删除 | 资源表使用软停用或业务校验控制删除；历史记录表引用资源时使用 `ON DELETE RESTRICT`，避免历史调用因资源停用而丢失 |
| 空值 | 未知数值保持 `NULL`，用来源字段区分“未获取”和“官方确认为 0” |

### 8.1 核心实体

| 实体 | 主要职责 |
|---|---|
| providers | 供应商基础信息 |
| provider_accounts | 供应商账户 |
| credentials | API Key 和凭证状态 |
| models | 模型基础信息 |
| model_capabilities | 模型能力 |
| model_routes | 逻辑模型与实际模型映射 |
| model_free_plans | 免费政策和限制 |
| api_clients | Gateway 调用方及访问凭证 |
| usage_records | 模型调用记录 |
| quota_snapshots | 额度数据快照 |
| sync_jobs | 模型发现及同步记录 |
| audit_logs | 管理端敏感操作审计记录 |

### 8.2 V1 核心资源

#### providers

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| code | TEXT | NOT NULL；同一 Provider 内唯一，用于配置和日志引用 |
| name | TEXT | NOT NULL |
| adapter_code | TEXT | NOT NULL；映射 Provider Adapter 实现 |
| base_url | TEXT | NOT NULL |
| supported_capabilities | TEXT[] | NOT NULL，默认空数组；元素仅允许 `CHAT`、`EMBEDDING` |
| status | TEXT | NOT NULL，默认 `ENABLED`；允许 `ENABLED`、`DISABLED` |
| config | JSONB | NOT NULL，默认 `{}`；仅存非敏感适配配置 |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束：`code`、`adapter_code`、`base_url` 不得为空字符串；`providers_code_key` 保证供应商代码唯一。

#### provider_accounts

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| external_account_id | TEXT | 可空；供应商侧组织或项目标识 |
| name | TEXT | NOT NULL |
| status | TEXT | NOT NULL，默认 `ENABLED`；允许 `ENABLED`、`DISABLED` |
| metadata | JSONB | NOT NULL，默认 `{}` |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`UNIQUE(provider_id, external_account_id)`；`UNIQUE(provider_id, id)` 供复合外键引用；`provider_accounts_provider_status_idx` 支持按供应商和状态筛选。

#### credentials

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| account_id | UUID | NOT NULL |
| name | TEXT | NOT NULL |
| secret_ciphertext | TEXT | NOT NULL；AES-256-GCM 密文 Base64 表示 |
| secret_nonce | TEXT | NOT NULL；GCM nonce Base64 表示 |
| secret_key_version | TEXT | NOT NULL；密钥环版本，如 `v1` |
| status | TEXT | NOT NULL，默认 `ENABLED`；允许 `ENABLED`、`DISABLED`、`INVALID` |
| last_used_at | TIMESTAMPTZ | 可空；最近一次成功调用 |
| last_verified_at | TIMESTAMPTZ | 可空；最近一次连接验证 |
| invalid_reason | TEXT | 可空；标记为 `INVALID` 时的脱敏摘要 |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`(provider_id, account_id)` 引用 `provider_accounts(provider_id, id)`；`UNIQUE(provider_id, account_id, id)` 供路由复合外键引用；密文字段、nonce 和密钥版本不得为空字符串；`credentials_status_idx` 支持可用凭证查询。禁止保存 API Key 明文。

#### api_clients

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| name | TEXT | NOT NULL |
| key_hash | TEXT | NOT NULL；SHA-256 十六进制哈希 |
| key_prefix | TEXT | NOT NULL；管理界面识别用 |
| key_suffix | TEXT | NOT NULL；管理界面识别用 |
| scopes | JSONB | NOT NULL，默认 `[]`；允许的逻辑模型或能力范围 |
| status | TEXT | NOT NULL，默认 `ENABLED`；允许 `ENABLED`、`DISABLED`、`REVOKED` |
| last_used_at | TIMESTAMPTZ | 可空 |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`api_clients_key_hash_key` 全局唯一；`key_hash` 长度为 64 且只允许十六进制；`key_prefix`、`key_suffix` 不得为空字符串；`api_clients_status_idx` 支持启用状态查询。数据库只保存哈希，不保存完整明文 Key。

#### audit_logs

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| actor_type | TEXT | NOT NULL；允许 `ADMIN`、`SYSTEM` |
| actor_id | TEXT | 可空 |
| action | TEXT | NOT NULL |
| target_type | TEXT | NOT NULL |
| target_id | TEXT | NOT NULL |
| outcome | TEXT | NOT NULL；允许 `SUCCESS`、`FAILURE` |
| result_summary | TEXT | NOT NULL；脱敏结果摘要 |
| request_id | TEXT | 可空 |
| created_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`action`、`target_type`、`target_id`、`result_summary` 不得为空字符串；`audit_logs_created_at_idx`、`audit_logs_action_idx` 和 `audit_logs_target_idx` 支持查询。审计记录不可更新，不保存完整请求体或凭证明文。

### 8.3 V2 模型与路由

#### models

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| model_code | TEXT | NOT NULL；供应商原始模型标识 |
| name | TEXT | NOT NULL |
| description | TEXT | 可空 |
| status | TEXT | NOT NULL，默认 `AVAILABLE`；允许 `AVAILABLE`、`UNAVAILABLE`、`DISABLED` |
| context_length | INTEGER | 可空；大于 0 |
| embedding_dimension | INTEGER | 可空；大于 0 |
| source | TEXT | NOT NULL，默认 `MANUAL`；允许 `OFFICIAL_API`、`OFFICIAL_DOC`、`MANUAL` |
| source_url | TEXT | 可空 |
| last_verified_at | TIMESTAMPTZ | 可空 |
| last_seen_at | TIMESTAMPTZ | 可空 |
| metadata | JSONB | NOT NULL，默认 `{}` |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`models_provider_model_code_key` 保证同一供应商内模型代码唯一；`models_provider_id_status_idx` 支持目录查询；`UNIQUE(provider_id, id)` 供路由复合外键引用。模型消失时用 `UNAVAILABLE` 表示，不物理删除。

#### model_capabilities

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| model_id | UUID | NOT NULL，`models(id)` |
| capability | TEXT | NOT NULL；MVP 允许 `CHAT`、`EMBEDDING`，后续通过迁移扩展 |
| config | JSONB | NOT NULL，默认 `{}`；能力级参数约束 |
| created_at | TIMESTAMPTZ | NOT NULL |

约束和索引：`model_capabilities_model_capability_key` 保证同一模型能力唯一；`model_capabilities_model_idx` 支持能力匹配查询。

#### model_routes

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| logical_model | TEXT | NOT NULL；调用方使用的逻辑模型标识 |
| provider_id | UUID | NOT NULL |
| model_id | UUID | NOT NULL |
| account_id | UUID | NOT NULL |
| credential_id | UUID | NOT NULL |
| enabled | BOOLEAN | NOT NULL，默认 `FALSE` |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：

1. `(provider_id, model_id)` 引用 `models(provider_id, id)`，确保模型属于同一供应商。
2. `(provider_id, account_id)` 引用 `provider_accounts(provider_id, id)`，确保账户属于同一供应商。
3. `(provider_id, account_id, credential_id)` 引用 `credentials(provider_id, account_id, id)`，确保凭证属于同一账户。
4. `model_routes_one_enabled_per_logical_model_idx` 是 `CREATE UNIQUE INDEX ON model_routes(logical_model) WHERE enabled = TRUE`，保证同一逻辑模型最多一条启用路由。
5. `model_routes_model_idx`、`model_routes_account_idx` 和 `model_routes_credential_idx` 支持资源变化前的引用检查。
6. 逻辑模型不得为空字符串。

### 8.4 V3 用量与可观测性

#### usage_records

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| request_id | TEXT | NOT NULL |
| api_client_id | UUID | NOT NULL，`api_clients(id)` |
| provider_id | UUID | NOT NULL，`providers(id)` |
| account_id | UUID | NOT NULL，`provider_accounts(id)` |
| credential_id | UUID | NOT NULL，`credentials(id)` |
| logical_model | TEXT | 可空；P2 阶段先记录实际模型，P3 起填值 |
| actual_model | TEXT | 可空；供应商实际模型快照 |
| capability | TEXT | NOT NULL；允许 `CHAT`、`EMBEDDING` |
| stream | BOOLEAN | NOT NULL |
| status | TEXT | NOT NULL；允许 `SUCCESS`、`FAILED`、`TIMEOUT`、`CLIENT_DISCONNECTED`、`INTERNAL_ERROR` |
| upstream_http_status | INTEGER | 可空；连接失败或未返回响应时为空 |
| upstream_request_id | TEXT | 可空 |
| prompt_tokens | INTEGER | 可空；大于等于 0 |
| completion_tokens | INTEGER | 可空；大于等于 0 |
| total_tokens | INTEGER | 可空；大于等于 0 |
| token_source | TEXT | NOT NULL；允许 `OFFICIAL`、`ESTIMATED`、`UNKNOWN` |
| retry_count | INTEGER | NOT NULL，默认 0；大于等于 0 |
| dropped_params | JSONB | 可空；被忽略的非关键参数列表 |
| duration_ms | INTEGER | NOT NULL；大于等于 0 |
| error_code | TEXT | 可空 |
| created_at | TIMESTAMPTZ | NOT NULL |

约束和索引：资源外键使用 `ON DELETE RESTRICT`；`usage_records_request_id_idx`、`usage_records_api_client_time_idx`、`usage_records_provider_time_idx`、`usage_records_model_time_idx`、`usage_records_status_time_idx` 和 `usage_records_capability_time_idx` 覆盖常用查询。记录完成后不更新完整 Prompt 或响应；不保存敏感请求体。

#### quota_snapshots

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| scope_type | TEXT | NOT NULL；允许 `GLOBAL`、`PROVIDER`、`ACCOUNT`、`CREDENTIAL`、`MODEL`、`MODEL_CAPABILITY` |
| scope_reference | TEXT | 可空；`GLOBAL` 为空，其他作用域为对应资源 ID 或 `model_id:capability` |
| account_id | UUID | 可空，`provider_accounts(id)` |
| credential_id | UUID | 可空，`credentials(id)` |
| model_id | UUID | 可空，`models(id)` |
| capability | TEXT | 可空；仅 `MODEL_CAPABILITY` 作用域使用 |
| source_type | TEXT | NOT NULL；允许 `OFFICIAL_API`、`OFFICIAL_DOC`、`MANUAL`、`UNKNOWN` |
| source_url | TEXT | 可空 |
| limit_value | NUMERIC | 可空；大于等于 0 |
| used_value | NUMERIC | 可空；大于等于 0 |
| remaining_value | NUMERIC | 可空；大于等于 0 |
| quota_unit | TEXT | 可空 |
| reset_at | TIMESTAMPTZ | 可空 |
| captured_at | TIMESTAMPTZ | NOT NULL |
| raw_data | JSONB | NOT NULL，默认 `{}`；保留官方响应的原始可观测字段 |
| created_at | TIMESTAMPTZ | NOT NULL |

约束和索引：作用域组合检查保证 `scope_reference` 与 `account_id`、`credential_id`、`model_id`、`capability` 一致；官方来源必须有 `source_url`；快照至少包含上限、已用或剩余之一；`quota_snapshots_provider_captured_idx`、`quota_snapshots_scope_idx` 和 `quota_snapshots_captured_at_idx` 支持追踪和查询。未知字段保持 `NULL`，不得伪造剩余额度。

#### model_free_plans

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| scope_type | TEXT | NOT NULL；允许 `GLOBAL`、`PROVIDER`、`ACCOUNT`、`CREDENTIAL`、`MODEL`、`MODEL_CAPABILITY` |
| scope_reference | TEXT | 可空；语义同 quota snapshot |
| account_id | UUID | 可空，`provider_accounts(id)` |
| credential_id | UUID | 可空，`credentials(id)` |
| model_id | UUID | 可空，`models(id)` |
| capability | TEXT | 可空；仅 `MODEL_CAPABILITY` 作用域使用 |
| free_status | TEXT | NOT NULL；允许 `FREE`、`LIMITED`、`PAID`、`UNKNOWN`、`UNAVAILABLE` |
| quota_limit | NUMERIC | 可空；大于等于 0 |
| quota_unit | TEXT | 可空 |
| rate_limit | JSONB | NOT NULL，默认 `{}`；结构化 RPM/RPD/TPM 等限制 |
| context_limit | INTEGER | 可空；大于 0 |
| effective_from | TIMESTAMPTZ | 可空 |
| effective_until | TIMESTAMPTZ | 可空 |
| source_url | TEXT | NOT NULL |
| source_type | TEXT | NOT NULL；允许 `OFFICIAL_API`、`OFFICIAL_DOC`、`MANUAL` |
| verified_at | TIMESTAMPTZ | NOT NULL |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

约束和索引：作用域组合检查与 quota snapshot 一致；`source_url` 和 `verified_at` 必填；生效结束时间晚于开始时间；`model_free_plans_provider_scope_idx`、`model_free_plans_model_idx` 和 `model_free_plans_effective_idx` 支持政策查询。

#### sync_jobs

| 字段 | 类型 | 约束 |
|---|---|---|
| id | UUID | PRIMARY KEY |
| provider_id | UUID | NOT NULL，`providers(id)` |
| trigger_type | TEXT | NOT NULL；允许 `MANUAL`、`SCHEDULED` |
| status | TEXT | NOT NULL；允许 `PENDING`、`RUNNING`、`SUCCESS`、`FAILED` |
| started_at | TIMESTAMPTZ | 可空 |
| finished_at | TIMESTAMPTZ | 可空 |
| error_code | TEXT | 可空 |
| error_message | TEXT | 可空 |
| model_count | INTEGER | 可空 |
| created_count | INTEGER | 可空 |
| updated_count | INTEGER | 可空 |
| unavailable_count | INTEGER | 可空 |
| created_at | TIMESTAMPTZ | NOT NULL |

约束和索引：计数和字段若存在则不得小于 0；`finished_at` 只在 `SUCCESS` 或 `FAILED` 状态写入；`sync_jobs_provider_started_idx` 和 `sync_jobs_status_idx` 支持任务状态查询。同步失败保留上一次成功目录，不物理删除模型。

### 8.5 实体关系

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:590px;max-width:780px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:12px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;"><strong>providers</strong></div>
      <div style="padding:12px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;"><strong>models</strong></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:7px;">
      <div style="font-size:11px;text-align:center;color:#64748b;">1 : N</div>
      <div style="font-size:11px;text-align:center;color:#64748b;">1 : N</div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:11px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>provider_accounts</strong></div>
      <div style="padding:11px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>model_free_plans</strong></div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:7px;">
      <div style="font-size:11px;text-align:center;color:#64748b;">1 : N</div>
      <div style="font-size:11px;text-align:center;color:#64748b;">模型适用范围可扩展</div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:11px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>credentials</strong></div>
      <div style="padding:11px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;"><strong>model_routes</strong></div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:11px;">调用关联</div>
    <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>usage_records</strong><div style="font-size:11px;color:#64748b;margin-top:4px;">关联调用方、逻辑模型、实际模型、账户及凭证</div></div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px;">
      <div style="padding:11px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>quota_snapshots</strong><div style="font-size:11px;color:#64748b;margin-top:4px;">额度数据快照</div></div>
      <div style="padding:11px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;"><strong>sync_jobs</strong><div style="font-size:11px;color:#64748b;margin-top:4px;">同步任务记录</div></div>
    </div>
  </div>
</div>

### 8.6 数据设计约束

1. 主键使用统一的数据类型和生成策略。
2. 业务表保留创建时间和更新时间。
3. 具有生命周期的资源需要状态字段。
4. 历史调用记录不因模型或凭证停用而删除。
5. API Key 不允许明文持久化。
6. 模型目录需要记录来源及更新时间。
7. 额度快照需要保留获取时间和数据来源。
8. 不可确定的数值允许为空，并使用来源状态区分未知与未获取。
9. 额度记录需要支持不同作用域，不能默认所有额度都归属于单个模型。
10. Usage 记录应保留调用发生时的必要模型和供应商快照信息，避免后续配置变化影响历史分析。
11. `embedding_dimension` 在 `models` 表可选存在；同步或人工维护时写入。
12. `credentials.secret_key_version` 在 P0 迁移中预留。
13. `model_routes` 通过部分唯一索引保证同一 `logical_model` 仅允许一条 `enabled = TRUE` 的路由（如 `CREATE UNIQUE INDEX ... ON model_routes(logical_model) WHERE enabled = TRUE`）。
14. 具体字段、枚举取值、索引与约束在 P0 的「数据模型定稿」任务中确认并回写本章；Flyway 按版本拆分交付：V1 核心资源（`providers`、`provider_accounts`、`credentials`、`api_clients`、`audit_logs`）、V2 模型与路由（`models`、`model_capabilities`、`model_routes`）、V3 用量与可观测性（`usage_records`、`quota_snapshots`、`model_free_plans`、`sync_jobs`）。
15. `audit_logs` 仅记录管理操作主体、时间、动作、目标标识与结果摘要，不保存 API Key 明文、完整 Authorization 头或完整请求体。
16. `usage_records`/`quota_snapshots` 的常用查询列（时间、模型、状态、`api_client_id`）需在 V3 迁移中建立索引；历史调用记录不随模型/凭证/调用方停用而删除。

### 8.7 Usage Record 主要字段

| 字段 | 说明 |
|---|---|
| id | 调用记录 ID |
| request_id | Gateway 请求 ID |
| api_client_id | 调用方 |
| provider_id | 实际供应商 |
| account_id | 实际账户 |
| credential_id | 实际凭证标识 |
| logical_model | 请求逻辑模型 |
| actual_model | 实际调用模型 |
| capability | Chat / Embedding |
| stream | 是否流式调用 |
| status | 调用状态 |
| upstream_http_status | 上游返回的 HTTP 状态码，可为空（连接失败时） |
| upstream_request_id | 上游返回的请求标识（如供应商提供），可为空 |
| prompt_tokens | 输入 Token |
| completion_tokens | 输出 Token |
| total_tokens | 总 Token |
| token_source | OFFICIAL / ESTIMATED / UNKNOWN |
| retry_count | 上游调用重试次数（未重试为 0，见 11.3） |
| dropped_params | 被忽略的非关键参数列表，可为空 |
| duration_ms | 调用耗时 |
| error_code | 错误代码 |
| created_at | 调用时间 |

完整 Prompt 和模型响应默认不持久化。

**`token_source` 口径**：`OFFICIAL` 表示 Token 数来自供应商响应；`ESTIMATED` 表示供应商未返回时由 Gateway 估算（MVP 采用可配置的近似规则，如按输入/输出字符数或本地 tokenizer 估算，并在实现说明中记录规则版本），仅用于内部观察，不得展示为官方用量；无法估算或供应商明确不提供时保持 `UNKNOWN`，不得将未知记为 0。

**估算规则版本（实现说明，2026-12-25）**：当前估算规则版本为 `v1`，适用范围为 Chat 与 Embedding 全部调用，规则内容为"不估算"——供应商未返回 usage 时一律记为 `UNKNOWN`，`ESTIMATED` 枚举保留给后续版本；未来启用估算时必须同步更新版本号、适用范围与算法说明，避免把估算值当作官方用量。

**Usage 写入方式**：在向调用方返回响应（流式为流收敛）后由有界线程池/有界队列异步写入；队列满或写入失败时记录错误日志并递增 `usage_write_failed` 指标，不改变已返回给调用方的响应，不伪造成功记录；应用优雅停机时需尽力 flush 队列。

**无法关联资源的失败**：路由或凭证解析失败（如 `ROUTE_UNAVAILABLE`、`CREDENTIAL_INVALID`）时没有可用的 `provider_id`/`account_id`/`credential_id`，而 `usage_records` 这三列为 NOT NULL 外键，因此不为这类失败伪造 Usage 记录；其可观测性由统一错误响应与结构化日志（含 `request_id`、`error_code`）承担。进入供应商调用阶段后的失败（含能力不支持的提前拒绝）均需写入记录。

流式调用需要记录最终状态，不能仅因为连接中断就丢弃已有调用记录。

## 9. 管理 API 与管理界面

### 9.1 管理 API

管理接口统一使用 `/api/admin` 前缀。

| 方法 | 接口 | 说明 |
|---|---|---|
| GET / POST | `/api/admin/providers` | 供应商查询与创建 |
| GET / PUT / DELETE | `/api/admin/providers/{id}` | 供应商维护 |
| GET / POST | `/api/admin/accounts` | 账户查询与创建 |
| GET / PUT / DELETE | `/api/admin/accounts/{id}` | 账户维护 |
| GET / POST | `/api/admin/credentials` | 凭证查询与创建 |
| PUT / DELETE | `/api/admin/credentials/{id}` | 凭证维护 |
| POST | `/api/admin/credentials/{id}/verify` | 凭证连接验证并更新 `last_verified_at` |
| GET / POST | `/api/admin/api-clients` | 调用方（API Client）查询与创建，明文 Key 仅在创建时返回一次 |
| PUT / DELETE | `/api/admin/api-clients/{id}` | 调用方维护、启用/停用/吊销访问凭证 |
| GET | `/api/admin/audit-logs` | 管理端审计记录查询（只读） |
| GET | `/api/admin/models` | 模型目录查询 |
| PUT | `/api/admin/models/{id}` | 模型维护 |
| GET / POST | `/api/admin/free-plans` | 免费政策查询与创建 |
| PUT | `/api/admin/free-plans/{id}` | 免费政策维护 |
| GET / POST | `/api/admin/routes` | 路由查询与创建 |
| PUT / DELETE | `/api/admin/routes/{id}` | 路由维护 |
| POST | `/api/admin/sync` | 手动触发同步 |
| GET | `/api/admin/sync-jobs` | 同步任务查询 |
| GET | `/api/admin/usage` | 调用记录查询 |
| GET | `/api/admin/quotas` | 额度信息查询 |
| POST | `/api/admin/playground/chat` | 管理界面 Chat 测试 |
| POST | `/api/admin/playground/embeddings` | 管理界面 Embedding 测试 |

接口路径是初步契约，字段级定义（请求/响应 DTO、分页与筛选参数、统一错误响应体）已由 P1-10 冻结于 `api/openapi.yaml`（OpenAPI 3.1.0，覆盖本节全部管理端路径与 `/v1`、`/health`），后续只允许兼容性新增，破坏性变更升级 `/v2`。

**管理端认证（已确认）**：管理 API 使用 `X-Admin-Token` 请求头，值来自环境变量 `GATEWAY_ADMIN_SECRET`，服务端使用常量时间比较；模型调用 API 使用 `Authorization: Bearer plvgw_...`（`api_clients` 凭证，按哈希验证），两套认证相互隔离。凭证新增/修改/禁用、API Client 创建/吊销等敏感管理操作执行简单的内存频控并写入 `audit_logs`。

### 9.2 管理界面功能

MVP 管理界面保持轻量，不建设复杂运营后台。

主要页面：

| 页面 | 核心内容 |
|---|---|
| Dashboard | 供应商数量、模型数量、调用量和近期使用情况 |
| Providers | 供应商管理 |
| Accounts | 账户管理 |
| Credentials | API Key 管理（含连接验证） |
| API Clients | 调用方及 Gateway 访问凭证管理（Key 仅创建时展示一次） |
| Audit Logs | 管理操作审计记录查询（只读） |
| Models | 模型目录及能力管理 |
| Free Plans | 免费政策和限制信息 |
| Routes | 逻辑模型及路由配置 |
| Usage | 调用记录和 Token 统计 |
| Quotas | 额度信息及数据来源 |
| Playground | 模型调用测试 |

管理界面只负责展示和操作，不重复实现模型路由、供应商适配等核心逻辑。

## 10. 认证与安全设计

### 10.1 调用方认证

外部项目通过 Gateway 分配的 API Key 进行认证。

请求头：

```http
Authorization: Bearer plvgw_xxxxxxxxxxxxxxxxx
```

API Client 主要属性：

- 客户端名称。
- API Key 哈希。
- 状态。
- 创建时间。
- 最近使用时间。
- 必要的访问范围。

**API Key 格式与哈希算法**：

- Key 格式：`plvgw_` 前缀 + 32 字节密码学安全随机值的 Base64URL 编码。
- 存储：SHA-256 哈希（Key 本身为高熵随机串，不需要 bcrypt/argon2 等慢哈希，也不加盐；验证时对请求 Key 做 SHA-256 后与库中哈希做**常数时间比较**）。可另存 Key 前缀/末四位用于管理界面识别，不得存储完整明文。
- API Key 只在创建时完整展示一次，数据库仅保存安全验证所需的哈希值。
- 调用方（API Client）的创建、启用/停用/吊销由管理 API `/api/admin/api-clients` 负责，敏感操作写入审计日志。P1-7 落地口径：状态机为 `ENABLED ↔ DISABLED` 手动流转、`POST /{id}/revoke` 置 `REVOKED`（幂等）；`REVOKED` 为终态，不可再修改；`last_used_at` 在 `/v1` 认证成功后异步更新并按客户端 60 秒节流；`scopes` MVP 仅存储与展示，不做端点级权限执行；`/v1/**` 在 P2 业务端点交付前，有效 Key 的请求按统一异常结构返回 400（与未认证 401 区分）。

### 10.2 供应商凭证安全

供应商 API Key 使用加密方式存储。

采用 AES-256-GCM，并通过独立的高强度主密钥进行加解密。

安全要求：

1. 主密钥以**密钥环**形式通过环境变量 `GATEWAY_ENCRYPTION_KEYS` 注入，格式为 `版本:Base64编码的32字节密钥`，多个版本用逗号分隔（如 `v1:...,v2:...`）；环境变量 `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 指定新写入密文使用的密钥版本。密钥不写入 Git 仓库。
2. 每个版本的密钥均为 32 字节，使用密码学安全方式生成（如 `openssl rand -base64 32`）。
3. 不在日志中记录明文 Key。
4. 不通过普通管理 API 返回明文 Key。
5. 加密数据保留 nonce 和 `secret_key_version`；`credentials.secret_key_version` 字段在 P0 迁移中预留。
6. 主密钥轮换按 P1-6 的 Runbook（`runbooks/credential-key-rotation.md`）执行：在密钥环中追加新版本并切换 `ACTIVE_KEY_VERSION` → 重启实例加载新配置（**MVP 允许短暂重启，不要求零重启轮换**）→ 对旧版本密文惰性重加密或一次性回填（`GATEWAY_ENCRYPTION_BACKFILL=true` 启动时执行，单事务、幂等、失败快速中止）→ 确认无旧版本密文后从密钥环移除旧版本并重启。MVP 不要求自动化轮换。
7. `ProviderConfig` 或等效配置对象的 `toString()` 必须对密钥相关字段脱敏，防止异常堆栈和调试日志泄露。

### 10.3 管理端安全

- 管理端与模型调用端使用不同的认证机制：管理端使用 `X-Admin-Token` 请求头（值来自环境变量 `GATEWAY_ADMIN_SECRET`，服务端常量时间比较）；模型调用端使用 `Authorization: Bearer plvgw_...`（按 `api_clients` 哈希验证）。
- 管理接口不对外暴露无认证访问；管理前端登录后仅在内存保存管理员令牌，不写入 localStorage/sessionStorage 或其他持久/会话存储；页面刷新后重新输入令牌。
- 凭证新增、修改、禁用及 API Client 创建/吊销等敏感操作需要权限校验，并执行简单的内存频控（防滥用）。P1-5 落地口径：对管理端全部非幂等操作（非 `GET`）按客户端 IP 滑动窗口限流，阈值经 `GATEWAY_ADMIN_RATE_LIMIT_*` 配置，超频返回 429 与 `ADMIN_RATE_LIMITED`（附 `Retry-After`）；进程内有界存储，多实例部署时频控按实例独立生效（R10，预留扩展）。
- 管理操作写入 `audit_logs` 审计记录（时间、操作主体、动作、目标 ID、结果摘要）；审计日志不得包含 API Key 明文、完整 Authorization 头或完整请求体。
- 生产环境通过 HTTPS 访问。
- 限制敏感信息在前端、日志和错误响应中的暴露。

### 10.4 数据最小化

默认不保存完整 Prompt 和模型响应。

Usage 主要保存：

- 请求标识。
- 调用方。
- 模型信息。
- 调用状态。
- Token 数据。
- 耗时。
- 错误信息。

日志中不得出现 API Key、完整 Authorization 请求头及其他敏感凭证。

## 11. 异常处理与容错

### 11.1 统一异常类型

| 错误类型 | 说明 |
|---|---|
| AUTHENTICATION_FAILED | 调用方认证失败 |
| MODEL_NOT_FOUND | 逻辑模型不存在 |
| MODEL_DISABLED | 模型已停用 |
| MODEL_CAPABILITY_UNSUPPORTED | 模型不支持请求能力 |
| ROUTE_UNAVAILABLE | 路由不可用 |
| CREDENTIAL_INVALID | 凭证无效或已禁用 |
| PROVIDER_RATE_LIMITED | 供应商限流 |
| PROVIDER_QUOTA_EXHAUSTED | 供应商余额、免费额度或预算不足（如 HTTP 402/403） |
| PROVIDER_AUTH_FAILED | 供应商认证失败 |
| PROVIDER_UNAVAILABLE | 供应商不可用 |
| PROVIDER_TIMEOUT | 供应商请求超时 |
| PROVIDER_ERROR | 供应商其他错误 |
| REQUEST_INVALID | 请求参数无效 |
| RESOURCE_NOT_FOUND | 管理资源不存在 |
| RESOURCE_CONFLICT | 管理资源唯一约束冲突或存在依赖 |
| ADMIN_RATE_LIMITED | 管理端敏感操作超频（附 `Retry-After`） |
| INTERNAL_ERROR | Gateway 内部异常 |

### 11.2 异常转换

供应商错误不能直接原样返回调用方。

由 Provider Adapter 转换为统一错误结构，并保留必要的供应商错误信息用于内部诊断。

响应示例：

```json
{
  "error": {
    "message": "The upstream provider is temporarily unavailable.",
    "type": "provider_error",
    "code": "PROVIDER_UNAVAILABLE",
    "request_id": "req-example-001"
  }
}
```

不得向调用方返回供应商 API Key、内部服务器信息或敏感配置。

### 11.3 容错策略

- 连接超时与读取超时分别配置。
- 供应商限流时保留原始限流语义，并记录错误。
- 同步任务失败不影响模型调用。
- 数据库不可用时，不伪造成功调用记录。
- 流式请求中断时尽可能终止上游请求，并保存最终状态。

**重试语义**：

- 仅对**连接建立失败或未收到响应头**的请求重试；已发送请求体后发生的超时不重试。
- Chat 非流式请求在 `temperature > 0` 时非幂等，重试会双倍消耗 Token；重试仅适用于明确可安全重放的场景。
- 流式请求不重试。
- 重试次数上限 1 次，且必须在 Usage Record 中记录 `retry_count` 与最终状态。
- 不默认跨账户或跨供应商自动切换。

### 11.4 失败模式与降级

| 场景 | 预期行为 |
|---|---|
| PostgreSQL 不可用 | 拒绝新的管理写操作；因 MVP 不引入跨请求路由/凭证缓存，无法解析路由与凭证时新的模型调用返回 `INTERNAL_ERROR`（不伪造成功）；Usage 写入失败并告警，不伪造成功记录 |
| 主密钥解密失败 | 返回 `CREDENTIAL_INVALID` 或 `INTERNAL_ERROR`；不暴露密钥信息；记录告警 |
| 路由指向已删模型 | 配置保存时校验；运行时返回 `MODEL_NOT_FOUND` 或 `MODEL_DISABLED` |
| 凭证全部禁用 | 路由解析阶段返回 `CREDENTIAL_INVALID`；不自动切换账户 |
| 供应商认证失败（401） | 标记凭证 `INVALID`（带 `invalid_reason`），返回 `PROVIDER_AUTH_FAILED` |
| 供应商限流（429） | 保留限流语义，返回 `PROVIDER_RATE_LIMITED`；不自动重试 |
| 供应商余额/额度/预算不足（402/403） | 返回 `PROVIDER_QUOTA_EXHAUSTED`；不自动重试、不自动切换账户；记录 `upstream_http_status` 与错误码 |
| 上游在响应开始后返回流内错误 | 转换为统一 SSE 错误事件（含错误码与 `request_id`），释放上游订阅，收敛一条失败/中断状态的最终 Usage Record |
| 客户端慢消费 | 通过有界队列与独立发送线程向 `SseEmitter` 写出；积压超限时取消上游并记录错误，不得阻塞 Reactor Netty 事件循环 |
| 同步任务失败 | 保留上次成功数据，记录失败状态；不影响调用链路 |
| 流式客户端断开 | 释放上游订阅，收敛写入一条最终 Usage Record |
| 流式容器超时 | 释放上游订阅，返回错误事件（如响应已开始），记录超时状态 |
| 同步时模型消失 | 标记 `UNAVAILABLE`，保留 `last_seen_at`；不物理删除 |

### 11.5 可观测性设计

- 暴露结构化日志字段：`request_id`、`api_client_id`、`logical_model`、`provider_id`、`status`、`duration_ms`、`error_code`。
- 暴露基础指标（如 `/actuator/metrics` 或等效端点）：
    - 请求量（按接口、状态）。
    - 错误率（按错误码）。
    - 上游延迟分布（P50 / P95 / P99）。
    - 同步任务成功率与最近执行时间。
    - Usage 写入失败次数。
- 日志中不出现 API Key、完整 Authorization 请求头、完整 Prompt/响应。
- MVP 不强制接入 Prometheus，但指标命名与暴露方式为后续接入预留兼容性。

**实现落点（P4-10，详见 `verification/P4-10-observability.md`）**：

- 结构化日志：`RequestObservabilityFilter` 在每个请求结束时输出 `request_completed`（上述 7 个字段 + `endpoint`）；`ChatCompletionService` / `EmbeddingService` / `SseStreamBridge` / `ModelDiscoveryService` 终态日志携带同组字段；`RequestTraceFilter` 负责生成 `request_id` 并在请求结束时清理 MDC。
- 指标命名（Micrometer dotted name，兼容后续 Prometheus 导出）：`gateway.requests`（tags `endpoint`、`status`）、`gateway.errors`（tag `error_code`）、`gateway.upstream.latency`（tags `provider`、`capability`）及 `gateway.upstream.latency.p50/p95/p99`（最近 1024 样本，毫秒）、`gateway.sync.jobs`（tag `status`）、`gateway.sync.success.rate`、`gateway.sync.last.execution.seconds`、`gateway.sync.last.success.seconds`、既有 `usage_write_failed`。
- 日志脱敏：Logback `%maskedMsg`（`SensitiveDataMessageConverter`）对 Authorization / X-Admin-Token / Bearer / `plvgw_` / `sk-` / `api_key` 字段做掩码；网关不记录 Prompt/响应体。

## 12. 部署设计

### 12.1 部署组成

MVP 使用 Docker 部署。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:520px;max-width:700px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-weight:700;">外部访问</div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:14px;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
      <div style="font-weight:700;text-align:center;">Gateway Application</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:8px;margin-top:10px;">
        <div style="padding:11px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Backend API</div>
        <div style="padding:11px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Admin Frontend</div>
      </div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
      <strong>PostgreSQL</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">持久化业务数据</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">
      <strong>External Cloud Providers</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">Chat / Embedding APIs</div>
    </div>
  </div>
</div>

部署原则：

- 后端和前端可以分别构建。
- PostgreSQL 独立持久化。
- 配置与密钥通过环境变量或安全配置注入。
- 数据库提供持久化卷和备份机制。
- 不要求本地部署模型服务。
- 不引入非必要的中间件。

**前端托管方式**：MVP 采用独立 Nginx 容器托管 Admin Frontend 静态资源，通过反向代理将 `/api/admin` 转发到后端；后端不托管前端静态资源。Docker Compose 中前后端为两个独立服务，共享网络。

### 12.2 环境配置

主要配置项：

| 配置 | 用途 |
|---|---|
| `SPRING_PROFILES_ACTIVE` | 运行环境 |
| `DATABASE_URL` | 数据库连接 |
| `DATABASE_USERNAME` | 数据库用户名 |
| `DATABASE_PASSWORD` | 数据库密码 |
| `GATEWAY_ENCRYPTION_KEYS` | 凭证加密密钥环（AES-256-GCM），格式 `版本:Base64编码的32字节密钥`，多版本逗号分隔 |
| `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` | 新写入凭证密文使用的密钥版本（如 `v1`） |
| `GATEWAY_ADMIN_SECRET` | 管理端 `X-Admin-Token` 认证令牌（常量时间比较） |
| `GATEWAY_BASE_URL` | Gateway 服务地址 |
| `USAGE_RETENTION_DAYS` / `QUOTA_RETENTION_DAYS` / `SYNC_JOB_RETENTION_DAYS` | 数据保留天数，默认 90 / 180 / 30，可配置 |

具体配置命名以本表为准；密钥环格式与版本选择见 §10.2，单个版本密钥使用 `openssl rand -base64 32` 生成。

禁止将生产环境密钥提交到代码仓库。Docker Compose 中通过 `env_file` 引用 `.env`，`.env` 在 `.gitignore` 中排除。

**数据迁移与回滚**：

- Flyway 迁移失败不自动回滚，需人工介入（先分析 `flyway_schema_history` 与失败 SQL）。
- 迁移脚本遵循“前向兼容”原则：新增列允许为空或有默认值；删除列需在多个版本后执行。
- 配置变更保留审计记录（谁、何时、改了什么）；配置回滚通过重新提交历史配置或恢复备份完成。

## 13. 测试设计

### 13.1 单元测试

重点覆盖：

- 模型映射规则。
- 路由选择规则。
- 供应商请求参数转换。
- 供应商响应参数转换。
- Token 数据解析。
- 凭证加密与解密。
- 免费政策状态处理。
- 额度数据来源标识。
- 异常转换。
- `max_tokens` / `max_completion_tokens` 适配规则。
- `scope_type` 与 `scope_reference` 组合校验。
- API Client Key 哈希与常数时间比较、管理端 `X-Admin-Token` 校验、审计日志脱敏。
- 供应商错误映射（含 402/403 → `PROVIDER_QUOTA_EXHAUSTED`、响应体内嵌错误、流内错误）。
- 密钥环多版本加解密与主动版本选择。

### 13.2 集成测试

重点覆盖：

- Provider、Account、Credential 管理。
- 模型目录维护。
- 路由配置与模型解析。
- Chat API。
- Embedding API。
- Embedding API（含批量输入：多条文本一次提交、向量数量与输入对应、维度校验）。
- SSE 流式响应（含客户端断开、容器超时、上游错误、超过 60 秒的长回答）。
- Usage 记录。
- Quota 快照。
- 模型发现及同步失败处理。
- 目录中消失模型的 `UNAVAILABLE` 处理。
- 重试语义（连接建立失败重试、已发送请求体后超时不重试、流式不重试，`retry_count` 落库）。
- API Client 管理、`/v1` Bearer 认证与管理端 `X-Admin-Token` 隔离、管理敏感操作频控。
- 审计日志写入与敏感字段脱敏。
- 供应商额度查询适配（OpenRouter `GET /api/v1/key` 字段映射、Groq `x-ratelimit-*` 响应头解析）与未知数据保持 `UNKNOWN`。
- 数据保留清理任务（默认 90/180/30 天，可配置）与异地/本地备份脚本说明。
- 可观测性指标（请求量、错误率、上游延迟、同步任务状态、Usage 写入失败计数）。
- SSE 上游注释行/空行、流内错误事件、慢消费客户端场景。

### 13.3 真实供应商验证

至少使用实际云端模型 API 验证：

1. 真实 Chat 请求。
2. 真实 Embedding 请求。
3. 流式响应。
4. 无效 API Key。
5. 供应商限流或异常。
6. Token 使用量返回情况。
7. 模型停用及凭证禁用后的调用行为。

**测试数据隔离**：

- 测试凭证应与正式使用凭证分离。
- 测试使用独立的 Provider Account 与独立的逻辑模型路由，避免污染生产 Usage 统计。
- 测试环境与生产环境的 Provider / Account / Credential 不共享。
- 集成测试使用 Testcontainers PostgreSQL，不连接开发或生产数据库。

### 13.4 外部项目集成测试

通过实际调用验证：

- PLV RAG 能够调用 Chat 和 Embedding。
- PLV DevFlow 能够通过统一 API 调用模型。
- 调用方不需要知道供应商原生 API 地址。
- 更换逻辑模型映射后，调用方无需修改业务代码。
- Gateway 不影响调用方自身的业务状态和工作流执行。

## 14. 设计约束与后续实施

### 14.1 MVP 实施优先级

1. 建立工程基础和数据库。
2. 实现 Provider、Account、Credential 管理。
3. 实现 Provider Adapter 和第一个真实供应商。
4. 实现统一 Chat API 和 SSE。
5. 实现 Embedding API。
6. 实现 Model Catalog 和逻辑模型路由。
7. 实现 Usage 记录。
8. 实现免费模型目录与政策维护。
9. 实现 Quota 信息管理。
10. 实现轻量管理界面。
11. 接入 PLV RAG 和 PLV DevFlow。

优先完成可实际使用的模型调用闭环，不因管理界面或自动化模型发现而延迟核心能力。

### 14.2 暂不实现的能力

- 智能模型自动评测和动态排名。
- 复杂成本优化和智能调度。
- 多租户及组织级权限体系。
- 自动化供应商网页爬取平台。
- 完整模型请求与响应内容审计。
- 本地模型部署与运行。
- 微服务拆分及独立消息队列。

### 14.3 设计决策状态

| 设计事项 | 当前状态 |
|---|---|
| 独立服务、模块化单体 | 已确认 |
| Java 21 | 已确认 |
| Spring Boot 4.2.0 | 已确认 |
| OpenAI Compatible API | 已确认方向 |
| Chat、Embedding、SSE | 已确认需求 |
| WebClient + `SseEmitter` 流式方案 | 已确认 |
| 多供应商、多账户、多 Key | 已确认需求 |
| 官方信息同步 + 人工维护 | 已确认方向 |
| 轻量管理界面 | 已确认方向 |
| PostgreSQL | 已确认 |
| AES-256-GCM 凭证加密 | 已确认（密钥环 `GATEWAY_ENCRYPTION_KEYS` + `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 注入，`secret_key_version` 预留，轮换 Runbook 定义，允许短暂重启） |
| API Client Key 哈希存储 | 已确认（无盐 SHA-256 + 常数时间比较，高熵随机 Key，不使用慢哈希） |
| 首个供应商 OpenRouter | 已确认 |
| 第二供应商 Groq | 已确认 |
| 免费额度与备选供应商策略 | 已确认（Embedding 走 Gemini 免费层并批量输入；OpenRouter 预留充值 ≥ 10 美元；备选池见 `development-plan.md` §4.10；免费层隐私边界已记录） |
| 路由不跨账户自动切换 | 已确认 |
| HTTP Client 最终实现 | 已确认（WebClient） |
| 管理端认证方式 | 已确认（`X-Admin-Token`，值来自 `GATEWAY_ADMIN_SECRET`，常量时间比较，与模型 API Bearer 认证隔离） |
| 凭证主密钥注入与轮换 | 已确认（密钥环 `GATEWAY_ENCRYPTION_KEYS` + `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION`；轮换允许短暂重启） |
| Provider 扩展端口（目录发现/额度查询） | 已确认（`ProviderModelCatalog` / `ProviderQuotaSource`，与核心调用接口分离） |
| Usage/Quota/Sync 清理与备份 | 已确认（定时清理默认 90/180/30 天可配置；Docker 部署包含每日备份脚本与说明） |
| 详细数据库字段与索引 | P0 的「数据模型定稿」任务确认并回写第 8 章 |

本文档是系统详细设计的统一维护入口。后续实施中如发生重要架构调整，应优先更新本文件，避免产生多份内容重复的设计文档。

## 15. 术语表

| 首选词 | 英文 | 说明 |
|---|---|---|
| 供应商 | Provider | 云端模型 API 提供方 |
| 账户 | Account | 供应商侧的账户或组织归属 |
| 凭证 | Credential | 供应商 API Key 及其元数据 |
| 模型 | Model | 供应商提供的具体模型 |
| 模型能力 | Model Capability | CHAT、EMBEDDING 等能力标识 |
| 逻辑模型 | Logical Model | 调用方使用的模型标识，经路由映射到实际模型 |
| 路由 | Route | 逻辑模型到实际 Provider/Model/Account/Credential 的映射 |
| 调用方 | API Client | 通过 Gateway 调用模型的客户端 |
| 调用记录 | Usage Record | 一次模型调用的记录 |
| 额度快照 | Quota Snapshot | 某一时刻获取或维护的额度数据 |
| 免费政策 | Free Plan | 供应商免费使用政策及限制 |
| 模型发现 | Model Discovery | 从供应商目录或人工维护获取模型信息 |
| 适配器 | Provider Adapter | 屏蔽供应商 API 差异的组件 |
| 流式响应 | SSE / Streaming | Server-Sent Events 流式输出 |
