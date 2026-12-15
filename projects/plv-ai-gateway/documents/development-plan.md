---
stage: development
summary: 定义 PLV AI Gateway 从工程初始化到 MVP 交付的分阶段开发计划、任务拆解与验收标准。
changes:
  - date: 2026-12-14
    note: 基于 project-overview、system-architecture、system-design 制定 MVP 开发计划。
  - date: 2026-12-14
    note: 关闭 Q1–Q4 待确认事项，锁定 Spring Boot 4.2.0、SSE 实现方案、密钥注入方案与首个供应商选型。
---
# PLV AI Gateway 开发计划

## 1. 计划概述

### 1.1 编写目的

本文档将《系统详细设计》中已确认的模块边界与 MVP 实施优先级转化为可执行、可验收的开发阶段与任务清单。

计划遵循“先调用闭环、后管理完善”的原则：优先打通真实供应商的统一调用链路，再逐步补齐模型目录、免费政策、额度统计与管理界面。

### 1.2 前提与约束

- 本计划以 `system-design.md` 第 14.1 节的 MVP 实施优先级为基线，不引入超出该范围的自动化评测、智能调度或多租户能力。
- **Spring Boot 版本锁定为 4.2.0**，Java 21 LTS。WebClient 在 Servlet 栈中通过 `spring-boot-starter-webclient` 引入，不切换 WebFlux 服务器。
- **流式响应采用 WebClient + `SseEmitter`**，在生命周期回调中显式取消上游订阅（详见 Q2 结论）。
- **首个真实供应商为 OpenRouter**，第二个供应商为 Groq（详见 Q4 结论）。
- **凭证加密主密钥通过环境变量注入**，`key_version` 字段在 P0 迁移中预留（详见 Q3 结论）。
- 以下任务状态均为 **待开发**，不将设计描述为已实现内容。
- 外部项目（PLV RAG、PLV DevFlow）的接入工作安排在核心闭环验证通过之后，避免调用方成为 Gateway 开发的阻塞因素。

### 1.3 已确认的设计决策

| 编号 | 事项 | 结论 | 影响阶段 |
|---|---|---|---|
| Q1 | Spring Boot 具体版本 | **4.2.0** | P0 |
| Q2 | 流式响应实现方式 | **WebClient（客户端依赖）+ `SseEmitter`，生命周期回调显式取消上游订阅** | P2-4 |
| Q3 | 凭证主密钥注入与轮换 | **环境变量 `GATEWAY_ENCRYPTION_KEY` 注入；`key_version` 字段预留；轮换以 Runbook 定义，MVP 不要求自动化** | P0-3、P1-3 |
| Q4 | 首个真实供应商选型 | **OpenRouter（覆盖 Chat / SSE / Embedding）；Groq 作为第二供应商验证能力声明机制** | P2 |

## 2. 阶段划分与依赖关系

| 阶段 | 目标 | 前置依赖 | 主要交付 |
|---|---|---|---|
| P0 | 工程基础与数据层 | 无 | 可启动的多模块 Maven 工程、Flyway 迁移、Testcontainers 测试基座 |
| P1 | 资源管理（Provider / Account / Credential） | P0 | 供应商、账户、API Key 的持久化与管理 API |
| P2 | Adapter 与首个真实供应商调用闭环 | P1 | Chat / Embedding 统一调用、SSE 透传、OpenRouter 真实链路 |
| P3 | 模型目录、路由与统一 API 补全 | P2 | 逻辑模型映射、`/v1/models`、Chat/Embedding 完整契约 |
| P4 | 可观测性（Usage / Quota / Free Plan） | P2 | 调用记录、Token 数据来源标记、额度快照、免费政策数据模型 |
| P5 | 管理界面与外部项目集成 | P3、P4 | 轻量 Admin Console、PLV RAG / DevFlow 接入验证 |

**关键路径**：P0 → P1 → P2 → P3 → P5。P4 可在 P2 完成后与 P3 并行推进，但 P5 的管理界面部分依赖 P4 的数据接口就绪。

## 3. 分阶段任务清单

### 3.1 P0 — 工程基础与数据层

**目标**：建立可构建、可测试、可迁移数据库的工程骨架，使后续每个阶段都具备自动化验证条件。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P0-1 | Maven 多模块结构初始化 | 父 POM + `gateway-core`、`gateway-adapter`、`gateway-admin`、`gateway-web` 等模块（按实际职责收敛） | `mvn clean verify` 通过；模块间依赖单向；无空壳模块 |
| P0-2 | Spring Boot 4.2.0 + Java 21 基线配置 | `pom.xml`、`application.yml`、Profile 配置 | 应用可本地启动；`/health` 返回 200；依赖 BOM 锁定 4.2.0 |
| P0-3 | Flyway 迁移基线与核心表结构 | `V1__init_core.sql` 覆盖 providers、provider_accounts、credentials（含 `secret_key_version`）、models、model_routes、usage_records、quota_snapshots、sync_jobs | 迁移可重复执行；`credentials.secret_key_version` 列存在；`flyway_schema_history` 记录完整 |
| P0-4 | Testcontainers PostgreSQL 测试基座 | 共享的 `PostgreSQLContainer` 配置与 `@ServiceConnection` 用法 | 集成测试使用真实 PostgreSQL 18 而非 H2；`@DataJdbcTest` 可正常运行 |
| P0-5 | 统一异常结构与 `request_id` 透传 | `GatewayException` 体系与请求 ID 过滤器 | 任意模块抛出异常时，响应中包含 `request_id` 且不泄露内部堆栈 |

**P0 退出条件**：任意新模块可通过继承测试基座编写持久化集成测试；数据库表结构与 `system-design.md` 第 8 章一致；`credentials` 表包含 `secret_key_version` 列。

### 3.2 P1 — 资源管理

**目标**：完成 Provider、Account、Credential 的 CRUD 与安全存储，为 Adapter 提供可用的供应商配置。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P1-1 | Provider 管理 | Provider 实体、Repository、Application Service、`/api/admin/providers` | 可创建/查询/更新/停用 Provider；`providerCode` 唯一约束生效 |
| P1-2 | Account 管理 | Account 实体与 `/api/admin/accounts` | 同一 Provider 下可创建多个 Account；账户可独立启用/停用 |
| P1-3 | Credential 加密存储 | AES-256-GCM 加解密组件、`Credential` 实体、脱敏输出；主密钥经 `GATEWAY_ENCRYPTION_KEY` 环境变量注入 | 数据库中仅存密文、nonce 与 `key_version`；API 响应和日志中不出现完整 Key；`ProviderConfig.toString()` 对密钥字段脱敏 |
| P1-4 | 凭证状态与选择规则 | `ENABLED / DISABLED / INVALID` 状态机；禁用后不可用于新请求 | 禁用凭证后，路由解析应排除该凭证并返回明确错误 |
| P1-5 | 管理端认证基线 | 管理 API 独立认证（如 `X-Admin-Token` 或 Session），与模型调用 API 的 Bearer Token 隔离 | 未认证请求返回 401；模型调用 Key 不能访问管理 API |
| P1-6 | 密钥轮换 Runbook | 文档化的密钥版本共存与惰性重加密流程（`v1` → `v2`） | Runbook 可在不重启服务的情况下完成新版本启用；旧密文按 `key_version` 正确解密 |

**P1 退出条件**：可通过管理 API 完整配置一个 Provider + Account + Credential 组合，且凭证明文不出现在任何持久化或响应中；主密钥仅通过环境变量注入；轮换 Runbook 已文档化并完成一次演练（可在测试环境）。

### 3.3 P2 — Adapter 与首个真实供应商调用闭环

**目标**：打通“统一请求 → Adapter 转换 → 真实供应商 → 统一响应”的最小可行链路。这是 MVP 的核心阶段。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P2-1 | Provider Adapter SPI 定义 | `ProviderAdapter` 接口：`capabilities()`、`chat()`、`chatStream()`、`embeddings()`、`mapError()` | 接口不依赖任何具体供应商 SDK；`capabilities()` 声明支持的能力集合 |
| P2-2 | OpenRouter Adapter 实现 | `OpenAICompatibleAdapter`，含 URL 归一化（处理 `baseUrl` 是否自带 `/v1`）与错误映射；首个供应商指向 OpenRouter | OpenRouter 的 Chat 非流式调用返回统一响应；错误码映射到统一异常；`mapError` 覆盖 401/429/5xx |
| P2-3 | Chat 同步调用闭环 | `POST /v1/chat/completions` 路由到 Adapter 并返回 OpenAI Compatible 响应 | 使用 OpenRouter 真实 API Key 完成一次成功调用；`usage` 字段在供应商返回时正确映射 |
| P2-4 | SSE 流式透传 | WebClient 流式读取 + `SseEmitter` 转发；`onCompletion` / `onTimeout` 显式释放上游订阅；不缓存完整响应 | 流式调用逐事件到达调用方；客户端断开后上游请求被取消（连接日志可验证）；仅生成一条最终 Usage Record；**超过 60 秒的流式调用仍能正常完成** |
| P2-5 | Embedding 调用闭环 | `POST /v1/embeddings` 路由到 Adapter；向量数量与输入对应校验 | OpenRouter 真实 Embedding 调用成功；输入数量与返回向量数量不匹配时返回明确错误，不静默截断 |
| P2-6 | 适配器能力校验 | 调用前检查 `capabilities()` 是否包含请求能力 | 对不支持的能力返回 `MODEL_CAPABILITY_UNSUPPORTED`，而非调用供应商后失败 |
| P2-7 | Groq Adapter 接入（第二供应商） | 复用 `OpenAICompatibleAdapter`，配置 Groq 的 `baseUrl` 与凭证；能力声明为仅 Chat | 可通过同一逻辑模型接口切换至 Groq Chat；对 Groq 请求 Embedding 时返回 `MODEL_CAPABILITY_UNSUPPORTED` |

**P2 退出条件**：外部可通过统一 API 完成至少一次真实 Chat 非流式、一次 SSE 流式和一次 Embedding 调用（OpenRouter）；Groq Chat 链路可切换；流式调用在正常完成、客户端中断、超过 60 秒三种情况下均产生正确的 Usage Record。

> **Q2 落点说明**：`SseEmitter` 的 `timeout` 需显式设置为长于流式回答预期时长（建议 5 分钟），避免容器默认约 30 秒的掐断。WebClient 的 `responseTimeout` 与连接超时分别配置；不在流式链路中做任何完整响应缓存。

### 3.4 P3 — 模型目录、路由与统一 API 补全

**目标**：将 P2 的“硬编码单供应商链路”升级为可配置的逻辑模型路由，补齐 `/v1/models`，使调用方可以按逻辑模型名称稳定调用。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P3-1 | Model 与 Model Capability 管理 | `models`、`model_capabilities` 持久化与 `/api/admin/models` | 可维护模型标识、能力、上下文长度、状态；能力支持 `CHAT` / `EMBEDDING` 及后续扩展 |
| P3-2 | 逻辑模型路由配置 | `model_routes` 表与 `/api/admin/routes`；逻辑模型 ↔ Provider + Model + Account + Credential 映射 | 调用方使用逻辑模型名称；修改路由后，调用方代码无需改动 |
| P3-3 | 路由解析与可用性检查 | 路由启用状态、模型状态、凭证状态、能力匹配的串联校验 | 任一环节不可用时返回明确错误码；不默认跨账户轮换；Groq 不支持 Embedding 的能力校验生效 |
| P3-4 | `/v1/models` 接口 | 仅返回当前允许通过 Gateway 调用的逻辑模型 | 不暴露供应商内部模型标识、API Key、账户信息；与 OpenAI 模型列表格式兼容 |
| P3-5 | 调用链路重构 | P2 的 Chat / Embedding 入口切换为经 `ModelRouter` 解析，Adapter 调用通过路由结果执行 | 原有 P2 验收用例在路由模式下全部通过；Usage Record 记录逻辑模型与实际模型 |

**P3 退出条件**：新增一个逻辑模型映射时，仅需管理 API 配置，调用方无感知；`/v1/models` 返回的模型集合与实际可调用集合一致；OpenRouter 与 Groq 在同一逻辑模型接口下可切换。

### 3.5 P4 — 可观测性：Usage、Quota 与 Free Plan

**目标**：建立调用记录、Token 统计、额度快照与免费政策的数据基础。本阶段可在 P2 完成后与 P3 并行启动，但 Usage Record 的完整字段（含逻辑模型、实际模型）在 P3 完成后补全。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P4-1 | Usage Record 写入 | 成功、失败、超时、客户端中断均生成记录；`token_source` 标记 `OFFICIAL / ESTIMATED / UNKNOWN` | 流式调用仅一条记录；供应商返回 usage 时优先采用；不保存完整 Prompt/响应 |
| P4-2 | Usage 查询 API | `/api/admin/usage` 支持按时间、模型、状态、调用方筛选与分页 | 查询结果包含 `request_id`、耗时、状态、Token 数据及来源 |
| P4-3 | Quota Snapshot 模型 | `quota_snapshots` 实体与写入逻辑；区分官方查询、人工维护、未知 | 不伪造剩余额度；每条快照记录 `source_type` 与 `fetched_at` |
| P4-4 | Free Plan 数据模型与管理 | `model_free_plans` 支持 `scope_type`、`scope_reference`；`free_status` 使用 `FREE / LIMITED / PAID / UNKNOWN / UNAVAILABLE` | 免费政策可关联到 Provider / Model / Account 等作用域；`source_url` 与 `verified_at` 必填；OpenRouter 免费层限额以控制台实际显示为准记录 |
| P4-5 | 数据来源标识贯穿 | Usage 与 Quota 的 `source` 字段在管理 API 与后续管理界面中透出 | 估算值与官方值在响应中可区分；未知数据保持 `UNKNOWN` 而非 0 |
| P4-6 | 同步任务与调用链路隔离验证 | `ModelDiscovery` 手动触发同步；同步失败保留上次成功数据 | 同步任务异常时，P2/P3 的调用链路不受影响（集成测试显式验证） |

**P4 退出条件**：完成一次真实调用后，Usage Record 和至少一条 Quota Snapshot（或明确的 `UNKNOWN` 记录）可被管理 API 查询，且数据来源字段不为空；同步任务失败不影响调用链路。

### 3.6 P5 — 管理界面与外部项目集成

**目标**：交付轻量 Admin Console 并完成 PLV RAG、PLV DevFlow 的首次接入验证。

| 编号 | 任务 | 产出 | 验收标准 |
|---|---|---|---|
| P5-1 | Admin Console 脚手架 | Vue 3 + TypeScript + Vite 工程，管理 API 客户端封装 | 可构建并连接本地后端；管理端认证可用 |
| P5-2 | 资源管理页面 | Providers、Accounts、Credentials、Models、Routes 的列表与表单 | 凭证展示为脱敏形式；操作反馈明确 |
| P5-3 | Usage / Quota / Free Plans 页面 | 调用记录列表与筛选、额度快照展示、免费政策维护 | 数据来源列可见；未知额度不以 0 展示 |
| P5-4 | Playground | Chat / Embedding 测试入口，可指定逻辑模型 | 可完成一次真实调用并展示返回内容与 usage（如供应商返回） |
| P5-5 | PLV RAG 接入验证 | PLV RAG 通过 Gateway 的 Chat + Embedding 接口完成一次实际调用 | RAG 不直接持有供应商 API Key；切换逻辑模型映射后 RAG 代码无改动 |
| P5-6 | PLV DevFlow 接入验证 | DevFlow 通过 Gateway 调用 Chat 接口 | 调用记录中可识别 DevFlow 的 `api_client_id`；Gateway 不介入 Agent/Workflow 状态 |
| P5-7 | Docker 部署打包 | Dockerfile 与 `docker compose` 配置（Gateway + PostgreSQL）；密钥经 `env_file` 或环境变量注入，不写入 `docker-compose.yml` 明文 | `docker compose up` 可启动完整服务；环境变量注入生效；仓库中无密钥明文 |

**P5 退出条件**：管理界面可完成从供应商配置到一次 Playground 调用的完整操作；PLV RAG 与 PLV DevFlow 至少各有一条真实调用记录；Docker Compose 可一键启动且不包含密钥明文。

## 4. 跨阶段关注事项

### 4.1 凭证安全贯穿

AES-256-GCM 加解密、脱敏输出、日志过滤不是 P1 的一次性任务，应在 P2–P5 的每个涉及 Credential 的路径上持续验证。`ProviderConfig` 或等效配置对象的 `toString()` 必须返回脱敏值，防止异常堆栈和调试日志泄露明文。主密钥仅通过 `GATEWAY_ENCRYPTION_KEY` 环境变量注入，`credentials.secret_key_version` 列在 P0 迁移中预留，轮换按 P1-6 的 Runbook 执行。

### 4.2 Adapter 复杂度集中在归一化

Adapter 的核心工作不是“协议转换”，而是协议归一化加边界防守：`baseUrl` 是否自带 `/v1`、错误响应的状态码与 body 结构、SSE 分帧与结束标记的差异，是主要复杂度来源。P2 阶段应优先把 `joinUrl` 和 `mapError` 做对，而非追求覆盖供应商的全部参数。OpenRouter 与 Groq 均使用 OpenAI Compatible 风格，第二供应商的接入重点验证 `ProviderCapabilities` 能力声明机制，而非协议差异。

### 4.3 同步任务与调用链路隔离

`ModelDiscovery` 的同步任务从 P4 开始引入（至少支持手动触发和失败保留上次成功数据）。同步任务的任何异常不得影响 P2/P3 的调用链路；这是 `system-architecture.md` 中已明确的架构约束，应在 P4-6 的集成测试中显式验证。

### 4.4 不提前引入的基础设施

P0–P5 不引入消息队列、Redis 或独立缓存集群。如果 P4 的 Usage 写入成为性能瓶颈，优先评估异步写入或批量写入，而非直接引入新中间件。

### 4.5 流式调用的生命周期语义

P2-4 是 MVP 中技术风险最高的任务。`SseEmitter` 的 `onCompletion`、`onTimeout`、`onError` 必须全部绑定 WebClient 订阅的 `Disposable.dispose()`；`SseEmitter` 的 `timeout` 需显式设置为长于流式回答预期（建议 5 分钟）。测试用例需覆盖：正常完成、客户端主动断开、容器超时、上游错误、超过 60 秒的长回答。

## 5. 验收标准（MVP 整体）

MVP 完成需同时满足以下条件，与 `project-overview.md` 的验收标准对应：

| 验收项 | 对应阶段 | 验证方式 |
|---|---|---|
| 独立部署运行 | P0、P5-7 | `docker compose up` 后 `/health` 可达，不依赖 RAG/DevFlow；仓库无密钥明文 |
| 多个真实供应商统一接入 | P2、P3 | OpenRouter 与 Groq 通过 Adapter 接入，同一逻辑模型接口可切换 |
| 模型目录与路由可维护 | P3 | 新增逻辑模型映射仅需管理 API 配置，调用方无改动 |
| 账户与凭证集中安全管理 | P1 | 数据库无明文 Key；API 响应脱敏；禁用凭证后调用被拒绝；主密钥经环境变量注入 |
| Chat / Embedding / SSE 可用 | P2 | OpenRouter 真实调用通过；流式正常完成、客户端中断、超过 60 秒均产生正确 Usage Record |
| 调用与额度数据可信 | P4 | `token_source`、`source_type` 字段可区分官方/估算/未知 |
| 外部项目接入 | P5-5、P5-6 | PLV RAG 与 PLV DevFlow 各至少一条真实调用记录 |
| 新增供应商不要求调用方改代码 | P3、P5 | 接入 Groq 时，调用方请求参数不变；不支持的 Embedding 能力返回明确错误 |

## 6. 风险与已关闭事项

### 6.1 已关闭的待确认事项

| 编号 | 事项 | 结论 | 关闭阶段 |
|---|---|---|---|
| Q1 | Spring Boot 具体补丁版本 | **4.2.0** | P0 启动前 |
| Q2 | WebClient 与 Servlet 栈流式响应实现方式 | **WebClient（客户端依赖）+ `SseEmitter`，生命周期回调显式取消上游订阅；`timeout` 显式设为 5 分钟** | P2-4 启动前 |
| Q3 | AES-256-GCM 主密钥注入与轮换 | **环境变量 `GATEWAY_ENCRYPTION_KEY` 注入；`credentials.secret_key_version` 列在 P0 预留；轮换以 P1-6 Runbook 定义，MVP 不要求自动化** | P1-3 启动前 |
| Q4 | 首个真实供应商选型 | **OpenRouter 为首个供应商（覆盖 Chat / SSE / Embedding）；Groq 为第二供应商（仅 Chat，用于验证能力声明机制）** | P2 启动前 |

### 6.2 剩余风险与应对

| 编号 | 事项 | 影响 | 应对 |
|---|---|---|---|
| R1 | Spring Boot 4.2.0 与 Flyway / Testcontainers 的版本兼容性 | P0 进度 | P0 阶段锁定 BOM 版本；Testcontainers 使用 `@ServiceConnection` 减少手动配置；如遇不兼容，优先调整 Flyway/Testcontainers 版本而非降低 Boot 版本 |
| R2 | OpenRouter 免费层限额随时间调整（历史上在 50–1,000 req/day 间变动） | P2 开发体验、P4 数据准确性 | P2 启动前以控制台实际显示为准；Free Plan 记录 `source_url` 与 `verified_at`；开发测试使用独立 Key，避免耗尽正式额度 |
| R3 | OpenRouter / Groq 的 API 行为（错误码、SSE 格式、usage 字段）与文档不一致 | P2 验收 | P2 预留调试窗口；`mapError` 与流式解析以实际响应为准迭代；必要时启用供应商提供的调试日志 |
| R4 | 流式调用在客户端断开、网关超时、上游中断等路径上产生不一致的 Usage Record | P4-1 | P2-4 完成后即编写流式异常路径的集成测试，覆盖取消、超时、上游错误、超过 60 秒长回答 |
| R5 | `SseEmitter` 在 Servlet 容器下的默认超时导致长回答被掐断 | P2-4 | 显式设置 `timeout`（建议 5 分钟）；验收用例包含超过 60 秒的流式调用 |
| R6 | 免费政策信息需要持续人工维护，容易过时 | P4 数据质量 | Free Plan 强制 `source_url` 与 `verified_at`；管理界面突出“最近确认时间”和“数据来源” |
| R7 | Docker Compose 中密钥明文误提交 Git | 安全 | P5-7 使用 `env_file` 引用 `.env`（`.gitignore` 排除）；README 明确生产环境禁止将密钥写入 `docker-compose.yml` 并提交 |

### 6.3 阶段启动前置检查

| 阶段 | 启动前需确认 |
|---|---|
| P0 | Spring Boot 4.2.0 与 Flyway / Testcontainers 版本兼容性已通过最小工程验证 |
| P1 | `credentials.secret_key_version` 列已在 P0 迁移中创建；密钥生成方式已确定（`openssl rand -base64 32`） |
| P2 | OpenRouter API Key 已获取并确认免费层限额；Groq API Key 已获取（P2-7 使用） |
| P3 | 至少两个逻辑模型（Chat / Embedding）的映射配置已规划 |
| P4 | 供应商是否支持额度查询已在 OpenRouter / Groq 上确认 |
| P5 | PLV RAG 与 PLV DevFlow 的调用方 API Key 已分配；管理端认证方式已与前端确认 |