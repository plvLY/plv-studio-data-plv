---
stage: development
summary: 定义 PLV AI Gateway 从工程初始化到 MVP 交付的分阶段开发计划、任务拆解与验收标准。
progressSource: true
progressPhases:
  - id: P0
    weight: 10
  - id: P1
    weight: 15
  - id: P2
    weight: 35
  - id: P3
    weight: 10
  - id: P4
    weight: 15
  - id: P5
    weight: 15
changes:
  - date: 2026-12-14
    note: |-
      基于 project-overview、system-architecture、system-design 制定 MVP 开发计划。
      关闭 Q1–Q4 待确认事项，锁定 Spring Boot 4.2.0、SSE 实现方案、密钥注入方案与首个供应商选型。
  - date: 2026-12-16
    note: |-
      可行性评审修订：补充 API Client 生命周期、审计日志、凭证连接验证任务；密钥轮换改为密钥环并允许短暂重启；管理端认证定为 X-Admin-Token（Q5）；最小 Usage 写入前移至 P2；Groq 路由切换验收移至 P3；补充 SSE 注释行/流内错误/慢消费、错误映射扩展、额度查询与目录发现适配、异步 Usage、数据保留清理、可观测性指标、备份与阶段验收对齐。
  - date: 2026-12-17
    note: |-
      文档评审修订：补充统一 API 契约任务（P1-10）与构建门禁/测试分层（P0-6）；`usage_records` 字段随 V3 迁移一次定稿，消除 P4 追加迁移的歧义；补 Free Plans 管理页面、NFR 抽样对照、R10 内存频控与令牌存储局限、异步 Usage 写入溢出策略；同步任务补齐端点命名；明确本计划为优先级排序而非排期。
      接入 PLV Studio 开发进度：frontmatter 增加 progressSource 与 progressPhases（P0–P5 阶段权重），任务表增加状态列；源任务内容保持不变。
      免费额度与资源策略修订：新增 §4.10（真实调用预算门禁、Embedding 批量输入、OpenRouter 充值阈值、备选供应商池）与 Q6；R2 按官方实测数据改写；MVP 验收拆分为核心验收与集成里程碑；P2 增加返工缓冲、P0 增加版本验证时间盒。
      执行评审修订：按任务规模校准阶段权重；固化 P2 建议执行顺序；补充 Testcontainers 离线镜像策略、性能抽样口径、备份恢复演练、API Client 最近使用时间；凭证连接验证与目录/额度查询纳入真实调用预算；统一管理端令牌仅内存存储口径。
      编号与分级体系修订：按《工程文档编号与分级体系设计方法》将阶段统一迁移为 P0–P5、任务编号统一为 P{n}-{m}；为任务表补充规模与优先级独立列，状态改为统一状态值；风险表补充优先级；集成里程碑补充覆盖任务。
  - date: 2026-12-18
    note: |-
      完成 P0-2 运行基线验证：Boot 4.2.0、WebClient、Flyway 12.11.0、Testcontainers 2.0.5 与 PostgreSQL 18 最小组合通过；补充独立进程、重复迁移与 Maven 离线验证，结论见 `verification/P0-2-baseline.md`。
      完成 P0-3 数据模型定稿与正式 V1–V3 迁移；字段、枚举、索引与约束回写 `system-design.md` 第 8 章，真实 PostgreSQL 18 验证结论见 `verification/P0-3-data-model.md`。
      完成 P0-4 Testcontainers PostgreSQL 测试基座：共享 `PostgreSQLContainer` / `@ServiceConnection` 基座、`@DataJdbcTest` 验证、离线镜像导入与内网镜像切换说明，验证结论见 `verification/P0-4-testcontainers.md`。
      完成 P0-5 统一异常结构与 `request_id` 透传：新增 `GatewayException` 体系、统一错误响应、请求 ID 过滤器与防堆栈泄露测试，验证结论见 `verification/P0-5-unified-exceptions.md`。
  - date: 2026-12-19
    note: |-
      完成 P0-6 构建门禁与测试分层：新增 Java/Maven 环境校验、离线门禁脚本、WireMock 契约依赖与 stub 约定、测试分层与 CI/镜像策略文档，离线构建和门禁脚本均通过，结论见 `verification/P0-6-build-gate.md`。
---
# PLV AI Gateway 开发计划

## 1. 计划概述

### 1.1 编写目的

本文档将《系统详细设计》中已确认的模块边界与 MVP 实施优先级转化为可执行、可验收的开发阶段与任务清单。

计划遵循“先调用闭环、后管理完善”的原则：优先打通真实供应商的统一调用链路，再逐步补齐模型目录、免费政策、额度统计与管理界面。

本计划按优先级与依赖排序，不构成排期；各阶段目标周期在阶段启动时按实际产能确定，阶段门禁以退出条件为准。

### 1.2 前提与约束

- 本计划以 `system-design.md` 第 14.1 节的 MVP 实施优先级为基线，不引入超出该范围的自动化评测、智能调度或多租户能力。
- **Spring Boot 版本锁定为 4.2.0**，Java 21 LTS。WebClient 在 Servlet 栈中通过 `spring-boot-starter-webclient` 引入，不切换 WebFlux 服务器。
- **工程形态为单一 Spring Boot 应用、单 Maven 模块**，按 `plv.gateway.*` 业务领域分包（与 `system-architecture.md` §5.1/§6.1 一致），不提前拆分多模块或空壳模块。
- **流式响应采用 WebClient + `SseEmitter`**，在生命周期回调中显式取消上游订阅，并在事件循环线程之外写出 SSE（详见 Q2 结论）。
- **首个真实供应商为 OpenRouter**，第二个供应商为 Groq（详见 Q4 结论）。OpenRouter 覆盖 Chat / SSE / Embedding（含免费 Embedding 模型）；Groq 仅 Chat，无 Embedding。
- **凭证加密采用密钥环方案**：主密钥经环境变量 `GATEWAY_ENCRYPTION_KEYS`（`版本:Base64编码的32字节密钥`，多版本逗号分隔）与 `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 注入；`credentials.secret_key_version` 在 P0 迁移中预留；轮换允许短暂重启，MVP 不要求自动化或零重启轮换（详见 Q3 结论）。
- **管理端认证采用 `X-Admin-Token`**（值来自环境变量 `GATEWAY_ADMIN_SECRET`，常量时间比较），与模型调用 API 的 Bearer Token 隔离（详见 Q5 结论）。
- **对外与管理端 API 契约在 P2 启动前一次冻结**：统一请求/响应 DTO、分页与筛选参数、统一错误响应体以 OpenAPI 文档交付（对应 P1-10）；P2 起只允许兼容性新增，破坏性变更按 `system-design.md` §3.1 的版本策略升级 `/v2`。
- 以下任务状态均为 **待开发（`Todo`）**，不将设计描述为已实现内容；任务表已接入 PLV Studio 开发进度（`progressSource` + `progressPhases`），完成情况以任务表的 `状态` 列为准。
- 外部项目（PLV RAG、PLV DevFlow）的接入工作安排在核心闭环验证通过之后，避免调用方成为 Gateway 开发的阻塞因素。**接入验证是独立里程碑，不属于 Gateway 核心交付的阻塞项**（见 §5.2）。
- **真实供应商调用受预算门禁约束**：每日/每阶段真实调用次数有上限（§4.10），Embedding 一律批量输入，OpenRouter 免费层只承担 Chat 与 SSE 验收。

### 1.3 已确认的设计决策

| 编号 | 事项 | 结论 | 影响阶段 |
| --- | --- | --- | --- |
| Q1 | Spring Boot 具体版本 | **4.2.0** | P0 |
| Q2 | 流式响应实现方式 | **WebClient（客户端依赖）+ `SseEmitter`，生命周期回调显式取消上游订阅；`SseEmitter.send()` 不在 Reactor Netty 事件循环线程直接调用（`publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列）；`timeout` 显式设为 5 分钟** | P2-4 |
| Q3 | 凭证主密钥注入与轮换 | **密钥环 `GATEWAY_ENCRYPTION_KEYS` + `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 环境变量注入；`secret_key_version` 字段预留；轮换以 Runbook 定义，允许短暂重启；MVP 不要求自动化** | P0-3、P1-3、P1-6 |
| Q4 | 首个真实供应商选型 | **OpenRouter（覆盖 Chat / SSE / Embedding）；Groq 作为第二供应商验证能力声明机制（仅 Chat）** | P2 |
| Q5 | 管理端认证方式 | **`X-Admin-Token`（`GATEWAY_ADMIN_SECRET` 环境变量注入，服务端常量时间比较）；前端令牌仅保存在内存（不写入 localStorage/sessionStorage，刷新后重新输入）；敏感管理操作简单频控并写审计日志** | P1-5、P1-8 |
| Q6 | 免费额度不足时的资源策略 | **Embedding 优先走 Google Gemini 免费层（批量输入，独立账号）；OpenRouter 预留充值 ≥ 10 美元作为日常与集成测试的保底；真实调用以预算门禁控制次数。备选供应商池按 §4.10 排序，接入一个到两个即可满足双供应商验收** | P2、P5-5 |

### 1.4 编号与属性约定

本约定遵循《工程文档编号与分级体系设计方法》：编号只承载对象身份，规模、优先级、状态与里程碑归属通过独立属性表达。

| 规则项 | 约定 |
| --- | --- |
| 阶段编号 | `P{n}`，`P` 仅表示 Phase；本文档使用 P0–P5 |
| 任务编号 | `P{n}-{m}`，阶段内连续；本文档不保留 `S0` / `M1`–`M5` 阶段别名 |
| 里程碑编号 | `M{n}`，按需引入；当前 M1 / M2 仅表示外部集成里程碑，不表示阶段 |
| 风险编号 | `R{n}`，文档内全局连续，关闭后不回收 |
| 优先级 | 独立列，取 `Must / Should / Could` |
| 规模 | 独立列，取 `S / M / L`；`L` 在阶段启动时优先评估拆分 |
| 状态 | 独立列，取 `Todo / In Progress / Done / Blocked / Cancelled / Split / Migrated` |
| 编号作用域 | 本文档内唯一；跨文档引用时提供文档名称或链接 |
| 编号稳定性 | 一经分配不因优先级、规模、状态、排序或文档版本变化而修改 |
| 验收项编号 | 默认不引入 `AC{n}`；验收表通过阶段/任务编号引用 |

当前 `L` 任务保留原因：P0-3 将数据模型定稿与迁移基线绑定为一个数据库门禁；P2-4 的流式生命周期、取消语义与 Usage 收敛强耦合；P5-2 的资源管理页面共享同一批 API 与组件上下文。进入对应阶段时若评估可稳定拆分，再按 `P{n}-{m}a` 方式拆分。

## 2. 阶段划分与依赖关系

| 阶段 | 目标 | 前置依赖 | 主要交付 |
| --- | --- | --- | --- |
| P0 | 工程基础与数据层 | 无 | 可启动的单 Maven 模块工程、数据模型定稿、V1–V3 Flyway 迁移、Testcontainers 测试基座、构建门禁与测试分层 |
| P1 | 资源管理（Provider / Account / Credential / API Client） | P0 | 供应商、账户、API Key、调用方访问凭证的持久化管理 API；管理端认证、审计与凭证验证；统一 API 契约（OpenAPI + DTO + 错误响应体） |
| P2 | Adapter 与首个真实供应商调用闭环 | P1 | Chat / Embedding 统一调用、SSE 透传、OpenRouter 真实链路、Groq Adapter、最小 Usage 写入 |
| P3 | 模型目录、路由与统一 API 补全 | P2 | 逻辑模型映射、`/v1/models`、Chat/Embedding 完整契约、OpenRouter/Groq 同一逻辑模型切换验证 |
| P4 | 可观测性与数据治理（Usage / Quota / Free Plan / Discovery） | P2 | 完整 Usage 字段、额度快照及供应商查询适配、免费政策数据模型、模型同步、保留清理、指标 |
| P5 | 管理界面、部署与集成里程碑 | P3、P4 | Admin Console、Docker Compose（后端 + Nginx 前端 + PostgreSQL）、备份脚本、PLV RAG / DevFlow 集成里程碑（§5.2） |

> **阶段权重**：`progressPhases` 权重已按各阶段任务规模、实施复杂度与返工风险校准（P0 10%、P1 15%、P2 35%、P3 10%、P4 15%、P5 15%），仅用于 Studio 进度展示的比例分配，不改变 §3 的优先级排序。
> **进度口径**：`状态` 列使用统一状态值 `Todo` / `In Progress` / `Done` / `Blocked` / `Cancelled` / `Split` / `Migrated`；其中 `Done` 计入完成数，`In Progress` 与 `Blocked` 不计入，`Cancelled`、`Split`、`Migrated` 不重复统计。阶段完成率 = 该阶段 `Done` 任务数 ÷ 该阶段任务总数；项目总进度 = 各阶段完成率按权重求和 ÷ 权重之和。当前 P0 全部任务为 `Done`，其余任务为 `Todo`。

**关键路径**：P0 → P1 → P2 → P3 → P5。P4 可在 P2 完成后与 P3 并行推进，但 P5 的管理界面部分依赖 P4 的数据接口就绪。

## 3. 分阶段任务清单

### 3.1 P0 — 工程基础与数据层

**目标**：建立可构建、可测试、可迁移数据库的工程骨架，使后续每个阶段都具备自动化验证条件。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P0-1 | 单 Maven 模块工程初始化 | M | Must | Done | 单个 Spring Boot 应用工程，按 `plv.gateway.*` 业务领域分包（`provider`、`account`、`credential`、`client`、`model`、`freeplan`、`discovery`、`routing`、`adapter`、`usage`、`quota`、`audit`、`api`、`admin`、`shared`）；模块间依赖单向，不创建空壳包 | `mvn clean verify` 通过；包结构与依赖方向符合 `system-architecture.md` §6.1；无空壳目录 |
| P0-2 | Spring Boot 4.2.0 + Java 21 基线配置 | S | Must | Done | `pom.xml`、`application.yml`、Profile 配置；引入 Spring Boot Actuator；**版本验证时间盒：1 个工作日**，期间只验证 Boot + WebClient + Flyway + Testcontainers + PG 驱动的最小组合能否启动并跑通一个迁移与一个集成测试 | 应用可本地启动；`/health` 返回 200；依赖 BOM 锁定 4.2.0；Actuator 指标端点可用（供 P4-10 使用）；时间盒到期未通过时按 R1 应对（调整 Flyway/Testcontainers 版本）并记录结论 |
| P0-3 | 数据模型定稿与 Flyway 迁移基线 | L | Must | Done | 先定稿字段、枚举、索引与约束并回写 `system-design.md` 第 8 章；交付 `V1__init_core.sql`（`providers`、`provider_accounts`、`credentials`（含 `secret_key_version`）、`api_clients`、`audit_logs`）、`V2__models_routes.sql`（`models`、`model_capabilities`、`model_routes`，含同一 `logical_model` 仅允许一条 `enabled = TRUE` 路线的部分唯一索引）、`V3__usage_observability.sql`（`usage_records`〔字段与 `system-design.md` §8.4 全量对齐，`logical_model`/`actual_model`/`dropped_params` 等按阶段填值的列建为可空〕、`quota_snapshots`、`model_free_plans`、`sync_jobs` 及常用查询索引） | 迁移可在空库干净执行且重复启动幂等（不修改历史迁移脚本）；`flyway_schema_history` 记录完整；`credentials.secret_key_version` 列存在；路由部分唯一索引生效；`usage_records` 字段与 §8.4 全量对齐，后续阶段只填值不建列；第 8 章数据模型清单已更新为定稿状态 |
| P0-4 | Testcontainers PostgreSQL 测试基座 | S | Must | Done | 共享的 `PostgreSQLContainer` 配置与 `@ServiceConnection` 用法；断网环境下 PostgreSQL 18 镜像的预拉取或本地镜像仓库加载说明 | 集成测试使用真实 PostgreSQL 18 而非 H2；`@DataJdbcTest` 可正常运行；断网环境可从本地镜像缓存或内部镜像仓库加载 PostgreSQL 18 镜像 |
| P0-5 | 统一异常结构与 `request_id` 透传 | S | Must | Done | `GatewayException` 体系与请求 ID 过滤器 | 任意模块抛出异常时，响应中包含 `request_id` 且不泄露内部堆栈 |
| P0-6 | 构建门禁与测试分层 | M | Must | Done | `mvn clean verify` 门禁脚本/Maven profile；测试分层约定（单元 / Testcontainers 集成 / WireMock 供应商契约 / 真实供应商门禁留痕）；WireMock 依赖与 stub 目录约定；Testcontainers 镜像预加载策略 | `mvn clean verify` 在无外网环境可完整执行并通过；测试分层在文档中明确，新增用例按分层落位；供应商 HTTP 调用不进入 CI，仅阶段门禁手动执行并留痕；CI 文档明确 PostgreSQL 18 镜像的预拉取、导入或本地镜像仓库加载方式 |

**P0 退出条件**：任意新模块可通过继承测试基座编写持久化集成测试；全部 12 张核心表（含 `api_clients`、`model_capabilities`、`model_free_plans`、`audit_logs`）与 `system-design.md` 第 8 章一致；`credentials` 表包含 `secret_key_version` 列；数据模型字段/枚举/索引/约束已完成定稿；`mvn clean verify` 门禁可用且测试分层约定明确（P0-6）。

### 3.2 P1 — 资源管理

**目标**：完成 Provider、Account、Credential、API Client 的 CRUD 与安全存储，建立管理端认证、审计与凭证验证能力，为 Adapter 与调用 API 提供可用的资源与身份基础。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P1-1 | Provider 管理 | M | Must | Todo | Provider 实体、Repository、Application Service、`/api/admin/providers` | 可创建/查询/更新/停用 Provider；`providerCode` 唯一约束生效 |
| P1-2 | Account 管理 | S | Must | Todo | Account 实体与 `/api/admin/accounts` | 同一 Provider 下可创建多个 Account；账户可独立启用/停用 |
| P1-3 | Credential 加密存储 | M | Must | Todo | AES-256-GCM 加解密组件（密钥环）、`Credential` 实体、脱敏输出；密钥经 `GATEWAY_ENCRYPTION_KEYS` 与 `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 环境变量注入 | 数据库中仅存密文、nonce 与 `secret_key_version`；新写入使用 ACTIVE 版本；API 响应和日志中不出现完整 Key；`ProviderConfig.toString()` 对密钥字段脱敏；旧版本密文仍可按版本正确解密 |
| P1-4 | 凭证状态与选择规则 | S | Must | Todo | `ENABLED / DISABLED / INVALID` 状态机；禁用后不可用于新请求；上游 401 可标记 `INVALID` 并记录 `invalid_reason` | 禁用凭证后凭证不再出现在可用凭证查询结果中；状态字段更新正确；端到端路由解析拒绝禁用凭证在 P3-3 验收（依赖路由落地） |
| P1-5 | 管理端认证基线 | S | Must | Todo | 管理 API 使用 `X-Admin-Token`（值来自 `GATEWAY_ADMIN_SECRET`，常量时间比较）；对凭证新增/修改/禁用、API Client 创建/吊销等敏感操作做简单内存频控 | 未认证或错误 Token 返回 401；模型调用 Key 不能访问管理 API，管理 Token 不能调用模型 API（与 P1-7 一起验证）；敏感操作超频返回 429 |
| P1-6 | 密钥轮换 Runbook | M | Should | Todo | 文档化的密钥环版本共存与惰性重加密流程（`v1` → `v2`，允许短暂重启） | Runbook 已文档化并在测试环境完成一次演练：在 `GATEWAY_ENCRYPTION_KEYS` 追加 v2 并切换 `ACTIVE_KEY_VERSION=v2` → 重启 → 惰性重加密/一次性回填 → 移除 v1 并重启；v1/v2 共存可正确解密，新写入使用 v2，回填后无 v1 密文残留 |
| P1-7 | API Client 与访问凭证管理 | M | Must | Todo | `api_clients` 持久化、SHA-256 哈希（无盐、高熵随机 Key、常数时间比较）、`/api/admin/api-clients` CRUD/吊销/启用停用；模型 API `/v1/**` Bearer 认证过滤器；认证成功后更新 `last_used_at`（可异步写入） | 可创建/查询/停用/吊销调用方；`plvgw_` 明文 Key 仅在创建响应中展示一次；数据库仅存哈希；未认证或已吊销 Key 调用 `/v1/**` 返回 401；管理端 Token 与模型 API Key 互不通用；有效调用后 `last_used_at` 更新 |
| P1-8 | 审计日志 | S | Must | Todo | `audit_logs` 表与写入机制；`GET /api/admin/audit-logs` 查询接口 | 关键管理操作（Provider/Account/Credential 变更、API Client 创建/吊销等）产生审计记录；审计记录可按时间/动作查询；不包含 API Key 明文、完整 Authorization 头或完整请求体 |
| P1-9 | 凭证连接验证 | S | Should | Todo | `POST /api/admin/credentials/{id}/verify`，调用供应商轻量校验（如 OpenRouter `GET /api/v1/key`、Groq `GET /openai/v1/models`），更新 `last_verified_at` / `invalid_reason` | 有效凭证返回成功并更新 `last_verified_at`；无效 Key（401）返回明确失败并标记 `INVALID`；验证过程不泄露 Key；验证调用计入 §4.10 真实调用预算门禁 |
| P1-10 | 统一 API 契约定义 | M | Must | Todo | OpenAPI 文档（`/v1` 与管理端 API）、统一请求/响应 DTO、分页与筛选参数约定、统一错误响应体（含 `request_id`，错误码对应 `system-design.md` §11.1） | 契约在 P2 启动前冻结并评审；`system-design.md` §9.1 的初始路径均有字段级定义；后续只允许兼容性新增，破坏性变更升级 `/v2`；DTO 与 §11.1 错误码一一对应 |

**P1 退出条件**：可通过管理 API 完整配置一个 Provider + Account + Credential + API Client 组合；凭证明文与调用方密钥明文不出现在任何持久化或响应中（Key 仅创建响应展示一次）；管理端认证可用且与模型 API 认证隔离；密钥轮换 Runbook 已文档化并完成一次演练（允许短暂重启）；关键管理操作产生可查询的审计记录；统一 API 契约已冻结并通过评审（P1-10）。

### 3.3 P2 — Adapter 与首个真实供应商调用闭环

**目标**：打通“统一请求 → Adapter 转换 → 真实供应商 → 统一响应”的最小可行链路，并具备最小可用的 Usage 记录能力。这是 MVP 的核心阶段。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P2-1 | Provider Adapter SPI 定义 | M | Must | Todo | 核心接口 `ProviderAdapter`：`providerCode()`、`capabilities()`、`chat()`、`chatStream()`、`embeddings()`、`mapError()`；独立可选扩展端口 `ProviderModelCatalog`（`fetchModels`）与 `ProviderQuotaSource`（`fetchQuota` / `parseRateLimitHeaders`），实现可在 P4 落地；`ProviderCapabilities` 支持 `CHAT` / `CHAT_STREAM` / `EMBEDDING` 及可选 `MODEL_DISCOVERY` / `QUOTA_QUERY` | 核心接口不依赖任何具体供应商 SDK；`capabilities()` 声明支持的能力集合；扩展端口与核心调用接口分离且可选实现 |
| P2-2 | OpenRouter Adapter 实现 | M | Must | Todo | `OpenAICompatibleAdapter`，含 URL 归一化（处理 `baseUrl` 是否自带 `/v1`）与错误映射；首个供应商指向 OpenRouter（`https://openrouter.ai/api/v1`） | OpenRouter 的 Chat 非流式调用返回统一响应；`mapError` 覆盖 HTTP 400/401/402/403/404/408/429/5xx（含 529）以及 HTTP 200 响应体内嵌错误（`choices[].error`）；401 → `PROVIDER_AUTH_FAILED`，402/403 → `PROVIDER_QUOTA_EXHAUSTED`，429 → `PROVIDER_RATE_LIMITED`，5xx/529 → `PROVIDER_UNAVAILABLE`；不泄露供应商敏感信息 |
| P2-3 | Chat 同步调用闭环 | M | Must | Todo | `POST /v1/chat/completions` 以 P1-7 的 API Client Bearer 认证，路由到 Adapter 并返回 OpenAI Compatible 响应；按 `system-design.md` §11.3 实现重试语义并记录 `retry_count` | 使用 OpenRouter 真实 API Key 完成一次成功调用（阶段门禁留痕），同一链路以 WireMock 契约测试进入 `mvn clean verify`；`usage` 字段在供应商返回时正确映射；仅连接建立失败/未收到响应头时重试且最多 1 次，已发送请求体后超时不重试，流式不重试；Usage 记录包含 `retry_count` 与最终状态；未认证/已吊销 Key 请求被拒绝 |
| P2-4 | SSE 流式透传 | L | Must | Todo | WebClient 流式读取 + `SseEmitter` 转发；`onCompletion` / `onTimeout` / `onError` 显式释放上游订阅；`timeout` 设为 5 分钟；**禁止在 Reactor Netty 事件循环线程直接调用 `SseEmitter.send()`**，通过 `publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列写出，慢消费积压超限时取消上游；忽略上游 SSE 注释行/空行并可向调用方发送注释行心跳；上游流内错误（`error` 字段或 `finish_reason: "error"`）转为统一 SSE 错误事件 | 流式调用逐事件到达调用方；客户端断开后上游请求被取消（连接日志可验证）；仅生成一条最终 Usage Record；超过 60 秒的流式调用仍能正常完成；上游注释行/空行不导致解析失败；流内错误产生统一错误事件（含错误码与 `request_id`）并记录最终状态；慢消费客户端不阻塞上游读取 |
| P2-5 | Embedding 调用闭环 | M | Must | Todo | `POST /v1/embeddings` 路由到 Adapter；向量数量与输入对应校验；**Embedding 一律批量输入**（一个请求携带多条文本，减少请求数而非 token 数）；初始配置使用 Google Gemini 免费层（`gemini-embedding-2`，8192 token 输入上限，3072 维默认输出），OpenRouter Embedding 作为可切换的备选 | OpenRouter 或 Gemini 真实 Embedding 调用成功（按 §4.10 选定供应商，阶段门禁留痕），WireMock 契约测试进入 `mvn clean verify`；输入数量与返回向量数量不匹配时返回明确错误，不静默截断；模型需具备 EMBEDDING 能力；批量输入场景有测试覆盖 |
| P2-6 | 适配器能力校验 | S | Must | Todo | 调用前检查 `capabilities()` 是否包含请求能力 | 对不支持的能力返回 `MODEL_CAPABILITY_UNSUPPORTED`，而非调用供应商后失败 |
| P2-7 | Groq Adapter 接入（第二供应商） | S | Must | Todo | 复用 `OpenAICompatibleAdapter`，配置 Groq 的 `baseUrl` 与凭证；能力声明为仅 Chat（不含 Embedding） | 通过 P2 的显式供应商配置可完成 Groq Chat 调用；对 Groq 请求 Embedding 时返回 `MODEL_CAPABILITY_UNSUPPORTED` 且不发起上游调用；同一逻辑模型接口下的 OpenRouter/Groq 路由切换在 P3-2/P3-3 验收 |
| P2-8 | 最小 Usage Record 写入与异步写入器 | M | Must | Todo | `usage_records` 持久化与异步写入器（有界线程池 + 有界队列）；成功、失败、超时、客户端中断、流内错误均生成记录；流式仅一条最终记录；复用 P0-3 表中基础字段（`request_id`、`api_client_id`、`provider_id`、`account_id`、`credential_id`、模型字段（P2 可为空/实际模型，P3 补全逻辑模型）、`capability`、`stream`、`status`、`upstream_http_status`、`upstream_request_id`、Token 字段、`token_source`、`retry_count`、`duration_ms`、`error_code`、`created_at`）；响应/流收敛后异步写入，写入失败不改变已返回响应，记录错误日志并递增 `usage_write_failed` 指标；优雅停机尽力 flush 队列；不保存完整 Prompt/响应 | 正常、失败、超时、客户端中断、流内错误路径均产生正确记录；流式仅一条最终记录；异步写入不阻塞响应返回；队列溢出或写入失败时指标递增且不伪造成功记录；停机 flush 有测试覆盖；不保存完整 Prompt/响应 |

**P2 执行顺序**：建议按 `P2-1 → P2-2 → P2-6 → P2-3 → P2-4 → P2-7 → P2-5 → P2-8` 推进。先完成 SPI 与 OpenRouter 基础适配，再保证非流式 Chat 闭环；随后攻 SSE 生命周期与异常路径；Groq、Embedding 与最小 Usage 收尾。若缓冲不足，优先保住 Chat 非流式与 SSE。

**P2 返工缓冲**：P2 是本计划技术风险最高的阶段（R4、R5），按任务量预留约 20% 返工缓冲，不计入阶段目标；`mapError` 与流式解析以实际响应迭代，缓冲耗尽时优先保证 Chat 非流式与 SSE 闭环，Embedding 与 Groq 顺延。

**P2 退出条件**：外部可通过统一 API（API Client Bearer 认证）完成至少一次真实 Chat 非流式、一次 SSE 流式和一次 Embedding 调用（Chat/SSE 走 OpenRouter，Embedding 按 §4.10 选择供应商，阶段门禁留痕）；Groq Chat 可经显式供应商配置调用且 Embedding 能力校验生效；流式调用在正常完成、客户端中断、超过 60 秒、流内错误情况下均产生正确的 Usage Record；`/v1/**` 认证与吊销生效；真实供应商调用与 CI 契约测试按 P0-6 分层落实。

> **Q2 落点说明**：`SseEmitter` 的 `timeout` 需显式设置为长于流式回答预期时长（建议 5 分钟），避免容器默认约 30 秒的掐断。WebClient 的 `responseTimeout` 需大于预期最大流式时长（或与流式读取超时分别配置），连接超时单独配置；不在流式链路中做任何完整响应缓存；`SseEmitter.send()` 不得在 Reactor Netty 事件循环线程直接调用，需 `publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列，慢消费积压超限时取消上游订阅并记录错误。

### 3.4 P3 — 模型目录、路由与统一 API 补全

**目标**：将 P2 的“显式供应商链路”升级为可配置的逻辑模型路由，补齐 `/v1/models`，使调用方可以按逻辑模型名称稳定调用，并验证 OpenRouter/Groq 在同一逻辑模型接口下可切换。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P3-1 | Model 与 Model Capability 管理 | M | Must | Todo | `models`、`model_capabilities` 持久化与 `/api/admin/models` | 可维护模型标识、能力、上下文长度、`embedding_dimension`、状态、来源与确认时间；能力支持 `CHAT` / `EMBEDDING` 及后续扩展 |
| P3-2 | 逻辑模型路由配置 | M | Must | Todo | `model_routes` 表与 `/api/admin/routes`；逻辑模型 ↔ Provider + Model + Account + Credential 映射；同一逻辑模型仅允许一条 ENABLED 路由 | 调用方使用逻辑模型名称；修改路由后调用方代码与请求参数无需改动；同一逻辑模型接口下可从 OpenRouter Chat 切换至 Groq Chat 成功（同一请求参数） |
| P3-3 | 路由解析与可用性检查 | M | Must | Todo | 路由启用状态、模型状态、凭证状态、能力匹配的串联校验 | 任一环节不可用时返回明确错误码；不默认跨账户轮换；禁用凭证后调用端到端被拒绝（闭环 P1-4）；经路由向 Groq 请求 Embedding 返回 `MODEL_CAPABILITY_UNSUPPORTED` |
| P3-4 | `/v1/models` 接口 | S | Must | Todo | 仅返回当前允许通过 Gateway 调用的逻辑模型 | 不暴露供应商内部模型标识、API Key、账户信息；与 OpenAI 模型列表格式兼容，对 Embedding 模型附带 `embedding_dimension`；需 API Client Bearer 认证 |
| P3-5 | 调用链路重构 | M | Must | Todo | P2 的 Chat / Embedding 入口切换为经 `ModelRouter` 解析，Adapter 调用通过路由结果执行 | 原有 P2 验收用例在路由模式下全部通过；Usage Record 完整记录逻辑模型与实际模型；不再依赖硬编码供应商链路 |

**P3 退出条件**：新增一个逻辑模型映射时，仅需管理 API 配置，调用方无感知；`/v1/models` 返回的模型集合与实际可调用集合一致；OpenRouter 与 Groq 在同一逻辑模型接口下切换验证通过；禁用凭证的调用被端到端拒绝。

### 3.5 P4 — 可观测性与数据治理：Usage、Quota、Free Plan、Discovery、清理与指标

**目标**：建立完整调用记录、Token 统计、额度快照与免费政策的数据基础，补齐模型目录同步、数据保留清理与基础可观测性。本阶段可在 P2 完成后与 P3 并行启动；`usage_records` 字段已在 V3 迁移定稿，逻辑模型、实际模型等字段的取值在 P3 完成后填全，不新增迁移。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P4-1 | Usage Record 完整字段与写入加固 | M | Must | Todo | `usage_records` 全字段（`logical_model`、`actual_model`、`dropped_params`）已在 V3 迁移定稿，本任务只补填写逻辑与写入加固，不新增迁移；`token_source` 标记 `OFFICIAL / ESTIMATED / UNKNOWN`，并文档化 ESTIMATED 估算规则（规则版本、适用范围）；异步写入队列容量、溢出策略（溢出丢最新并计数）、失败策略与停机 flush 可配置 | 成功、失败、超时、客户端中断、流内错误均生成记录；流式调用仅一条记录；供应商返回 usage 时优先采用；估算值必须标记 `ESTIMATED`，未知保持 `UNKNOWN` 不记为 0；队列溢出时丢弃最新记录并递增计数，丢弃窗口在实现说明中记录；不保存完整 Prompt/响应；写入失败计数指标可观测 |
| P4-2 | Usage 查询 API | M | Must | Todo | `/api/admin/usage` 支持按时间、模型（逻辑/实际）、状态、调用方筛选与分页 | 查询结果包含 `request_id`、耗时、状态、Token 数据及来源、`retry_count` |
| P4-3 | Quota Snapshot 模型 | S | Should | Todo | `quota_snapshots` 实体与写入逻辑；区分官方查询、人工维护、未知 | 不伪造剩余额度；每条快照记录 `source_type` 与 `fetched_at` |
| P4-4 | Free Plan 数据模型与管理 | M | Must | Todo | `model_free_plans` 支持 `scope_type`、`scope_reference`（保存时一致性校验）；`free_status` 使用 `FREE / LIMITED / PAID / UNKNOWN / UNAVAILABLE` | 免费政策可关联到 Provider / Model / Account 等作用域；`source_url` 与 `verified_at` 必填；OpenRouter 免费层限额以控制台或 `GET /api/v1/key` 实际显示为准记录 |
| P4-5 | 数据来源标识贯穿 | S | Must | Todo | Usage 与 Quota 的 `source` 字段在管理 API 与后续管理界面中透出 | 估算值与官方值在响应中可区分；未知数据保持 `UNKNOWN` 而非 0 |
| P4-6 | 模型发现同步与隔离验证 | M | Must | Todo | `ModelDiscovery` 支持手动触发与每日定时同步（Spring `@Scheduled`，可配置开关，默认开启；单个 Provider 独立执行）；提供手动触发端点 `POST /api/admin/sync` 与任务查询 `GET /api/admin/sync-jobs`；通过 `ProviderModelCatalog` 实现 OpenRouter `GET /api/v1/models` 与 Groq `GET /openai/v1/models`；消失模型标记 `UNAVAILABLE` 并保留 `last_seen_at`；同步失败保留上次成功数据并记录 `sync_jobs` | 手动与定时同步均可记录开始/结束时间、状态与错误；同步失败保留上次成功目录且不影响 P2/P3 调用链路（集成测试显式验证）；目录中消失的模型标记 `UNAVAILABLE` 而非物理删除 |
| P4-7 | OpenRouter 额度查询适配 | M | Should | Todo | OpenRouter 实现 `ProviderQuotaSource.fetchQuota`：基于 `GET /api/v1/key` 返回的 `free_model_daily_requests`、`limit_remaining`、`usage`、`budgets` 等字段写入 `quota_snapshots`（`source_type = OFFICIAL`，按账户/Key 作用域记录）；`GET /api/v1/credits` 仅在配置 Management Key 时作为可选数据源 | 快照字段包含 `source_type` 与 `fetched_at`；接口未提供的字段保持空/UNKNOWN，不推断、不伪造剩余额度；供应商返回 402/403 不被当作额度查询结果 |
| P4-8 | Groq 限流信息采集适配 | S | Should | Todo | Groq 实现 `ProviderQuotaSource.parseRateLimitHeaders`：从响应头 `x-ratelimit-limit-requests` / `remaining-requests` / `limit-tokens` / `remaining-tokens` / `reset-*` 解析并写入 `quota_snapshots`（`source_type = OFFICIAL`，作用域为组织级/账户级） | 响应头信息可落库并标明来源与获取时间；无响应头数据时保持 `UNKNOWN`；不将响应头解读为账户剩余金额 |
| P4-9 | 数据保留清理任务 | S | Should | Todo | 定时清理任务：`usage_records` 默认保留 90 天、`quota_snapshots` 180 天、`sync_jobs` 30 天，分别通过 `USAGE_RETENTION_DAYS` / `QUOTA_RETENTION_DAYS` / `SYNC_JOB_RETENTION_DAYS` 配置；到期后归档或删除 | 清理任务按配置执行并有执行记录；不影响未到期的历史 Usage；停用模型/凭证不触发历史记录删除 |
| P4-10 | 可观测性落地 | M | Should | Todo | 结构化日志字段：`request_id`、`api_client_id`、`logical_model`、`provider_id`、`status`、`duration_ms`、`error_code`；基于 Actuator 暴露基础指标（请求量按接口/状态、错误率按错误码、上游延迟 P50/P95/P99、同步任务成功率与最近执行时间、`usage_write_failed` 计数）；日志过滤 API Key、完整 Authorization 头、完整 Prompt/响应 | `/actuator/metrics` 可达（MVP 不要求 Prometheus）；日志包含约定字段且无敏感明文；对照 `system-architecture.md` §8 做一次抽样记录（自身开销 P95 ≤ 200ms、SSE 首字节 P95 ≤ 500ms、50 QPS 并发容量）；50 QPS 并发容量抽样使用 WireMock/Mock 上游，不消耗真实供应商额度；真实供应商仅做小规模延迟采样并计入预算门禁；未达标项记录偏差原因；关键指标可查询 |

**P4 退出条件**：完成一次真实调用后，Usage Record 和至少一条 Quota Snapshot（或明确的 `UNKNOWN` 记录）可被管理 API 查询，且数据来源字段不为空；同步任务失败不影响调用链路；保留清理任务与指标基线通过验证；NFR 抽样记录完成（P4-10）。

### 3.6 P5 — 管理界面、部署与外部项目集成

**目标**：交付轻量 Admin Console、可一键启动的 Docker 部署（后端 + Nginx 前端 + PostgreSQL）与备份方案，并完成 PLV RAG、PLV DevFlow 的首次接入验证。

| 编号 | 任务 | 规模 | 优先级 | 状态 | 产出 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- |
| P5-1 | Admin Console 脚手架 | M | Must | Todo | Vue 3 + TypeScript + Vite 工程，管理 API 客户端封装；管理员令牌登录页（令牌仅保存在内存，不写入 localStorage/sessionStorage，刷新后重新输入；请求携带 `X-Admin-Token`） | 可构建并连接本地后端；未登录不可调用管理接口；管理端认证可用 |
| P5-2 | 资源管理页面 | L | Must | Todo | Providers、Accounts、Credentials（含验证按钮）、API Clients（创建时仅展示一次明文 Key）、Models、Routes、Free Plans（含 `source_url` 与 `verified_at` 维护）、Audit Logs（只读）的列表与表单 | 凭证展示为脱敏形式；调用方 Key 仅创建时展示一次；操作反馈明确；审计记录可查询 |
| P5-3 | Usage / Quota / Free Plans 页面 | M | Must | Todo | 调用记录列表与筛选、额度快照展示、免费政策与来源展示 | 数据来源列可见；未知额度不以 0 展示 |
| P5-4 | Playground | M | Should | Todo | 后端 `/api/admin/playground/chat`、`/api/admin/playground/embeddings`（复用应用服务与调用链路，不复制核心逻辑）；前端 Chat / Embedding 测试入口，可指定逻辑模型 | 可完成一次真实调用并展示返回内容与 usage（如供应商返回） |
| P5-5 | PLV RAG 接入验证 | M | Should | Todo | PLV RAG 通过 Gateway 的 Chat + Embedding 接口完成一次实际调用 | RAG 不直接持有供应商 API Key；切换逻辑模型映射后 RAG 代码无改动；接入验证使用独立 Provider Account 与专用逻辑模型路由，不污染正式 Usage 统计 |
| P5-6 | PLV DevFlow 接入验证 | S | Should | Todo | DevFlow 通过 Gateway 调用 Chat 接口 | 调用记录中可识别 DevFlow 的 `api_client_id`；Gateway 不介入 Agent/Workflow 状态 |
| P5-7 | Docker 部署与备份 | M | Must | Todo | 后端 Dockerfile、Admin Frontend 独立 Nginx 容器（反向代理 `/api/admin` 到后端）、`docker compose`（gateway-backend + gateway-frontend + PostgreSQL 及持久化卷）；密钥经 `env_file`/环境变量注入，不写入 `docker-compose.yml` 明文；每日 PostgreSQL 备份脚本与说明（`pg_dump` 定时方案、备份保留策略、恢复演练步骤、RPO ≤ 24h / RTO ≤ 4h 目标文档化） | `docker compose up` 可启动完整服务（含 Admin Console 前端）；环境变量注入生效；`/health` 可达且前端可访问管理 API；仓库中无密钥明文；备份脚本可执行并产出备份文件；完成一次从备份恢复到空库/测试容器的演练，并记录恢复步骤与验证结果 |

**P5 退出条件**：管理界面可完成从供应商配置、API Client 分配到一次 Playground 调用的完整操作；Docker Compose 可一键启动完整服务（后端 + Nginx 前端 + PostgreSQL）且不包含密钥明文；备份脚本可执行且已文档化；PLV RAG 与 PLV DevFlow 的接入里程碑（§5.2 M1/M2）已启动并完成 Gateway 侧验证。

## 4. 跨阶段关注事项

### 4.1 凭证安全贯穿

AES-256-GCM 加解密、脱敏输出、日志过滤不是 P1 的一次性任务，应在 P2–P5 的每个涉及 Credential 的路径上持续验证。`ProviderConfig` 或等效配置对象的 `toString()` 必须返回脱敏值，防止异常堆栈和调试日志泄露明文。主密钥以密钥环形式通过 `GATEWAY_ENCRYPTION_KEYS` 与 `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 环境变量注入，`credentials.secret_key_version` 列在 P0 迁移中预留，轮换按 P1-6 的 Runbook 执行（允许短暂重启）。审计日志、错误响应与调试日志均不得出现 API Key 明文或完整 Authorization 头。

### 4.2 Adapter 复杂度集中在归一化

Adapter 的核心工作不是“协议转换”，而是协议归一化加边界防守：`baseUrl` 是否自带 `/v1`、错误响应的状态码与 body 结构（含 402/403、200 响应体内嵌错误）、SSE 分帧与结束标记/注释行/流内错误事件的差异，是主要复杂度来源。P2 阶段应优先把 `joinUrl` 与 `mapError` 做对，而非追求覆盖供应商的全部参数。OpenRouter 与 Groq 均使用 OpenAI Compatible 风格，第二供应商的接入重点验证 `ProviderCapabilities` 能力声明机制，而非协议差异。目录发现与额度查询通过独立扩展端口 `ProviderModelCatalog` / `ProviderQuotaSource` 实现，不侵入核心调用接口。

### 4.3 同步任务与调用链路隔离

`ModelDiscovery` 从 P4 开始引入，支持手动触发与每日定时同步（可配置开关，默认开启，单个 Provider 独立执行），失败保留上次成功数据。同步任务的任何异常不得影响 P2/P3 的调用链路；这是 `system-architecture.md` 中已明确的架构约束，应在 P4-6 的集成测试中显式验证。

### 4.4 不提前引入的基础设施

P0–P5 不引入消息队列、Redis 或独立缓存集群。Usage 异步写入通过应用内有界线程池/有界队列实现（见 P2-8/P4-1）。MVP 不引入跨请求的路由/凭证内存缓存，PostgreSQL 不可用时拒绝新的模型调用（见 `system-design.md` §11.4）；如未来需要缓存，应单独设计与评审其失效刷新与密钥明文安全策略。

### 4.5 流式调用的生命周期语义

P2-4 是 MVP 中技术风险最高的任务。`SseEmitter` 的 `onCompletion`、`onTimeout`、`onError` 必须全部绑定 WebClient 订阅的 `Disposable.dispose()`；`SseEmitter` 的 `timeout` 需显式设置为长于流式回答预期（建议 5 分钟）。`SseEmitter.send()` 属于阻塞写，不得在 Reactor Netty 事件循环线程直接调用，需通过 `publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列写出；慢消费积压超限时应取消上游并记录错误。测试用例需覆盖：正常完成、客户端主动断开、容器超时、上游错误（含流内错误事件）、上游 SSE 注释行/空行、慢消费客户端、超过 60 秒的长回答。

### 4.6 管理端认证与审计

管理端采用 `X-Admin-Token`（值来自 `GATEWAY_ADMIN_SECRET`，常量时间比较），与模型调用 API 的 Bearer Token 完全隔离。前端令牌仅保存在内存（不写入 localStorage/sessionStorage，刷新后重新输入）。凭证新增/修改/禁用、API Client 创建/吊销等敏感管理操作执行简单内存频控，并写入 `audit_logs`（不含 API Key 明文或完整请求体）。

### 4.7 调用方 API Client 与访问凭证

调用方（PLV RAG、PLV DevFlow 等）通过 `/api/admin/api-clients` 创建，Key 格式为 `plvgw_` 前缀 + 32 字节密码学安全随机值的 Base64URL 编码；数据库仅保存无盐 SHA-256 哈希，验证使用常数时间比较；明文 Key 仅在创建响应中展示一次；支持启用/停用/吊销，吊销后 `/v1/**` 调用立即被拒绝。

### 4.8 数据模型与迁移

P0-3 先完成字段、枚举、索引与约束清单定稿并回写 `system-design.md` 第 8 章，再编写 Flyway 迁移；迁移按 V1（核心资源）、V2（模型与路由）、V3（用量与可观测性）分版本交付，历史迁移脚本不修改，遵循前向兼容原则；`usage_records` 字段随 V3 一次定稿（含 `logical_model`、`actual_model`、`dropped_params`，按阶段填值的列建为可空），P2/P3/P4 只填值不建列。

### 4.9 验证分层与真实供应商留痕

验证分四层：单元测试覆盖规则与转换；Testcontainers 集成测试覆盖持久化与 API 链路；WireMock 契约测试固定供应商响应样例，覆盖错误映射、SSE 注释行与流内错误等边界；真实供应商调用只作为阶段门禁手动执行并留痕（记录时间、账户、请求与响应摘要），不进入 `mvn clean verify`。P2-3、P2-5、P5-5、P5-6 的真实调用验收按此执行；免费层限额紧张时（见 R2）可用录制样例替代门禁中的重复调用，但首次真实调用必须留痕。

### 4.10 免费额度与资源策略

OpenRouter 免费层按账户全局限额（累计充值 < 10 美元为 20 RPM / 50 RPD，≥ 10 美元为 20 RPM / 1000 RPD），新增 Key 不能隔离或增加额度，是本计划最现实的执行约束。以下策略在 P2 启动前落实：

1. **能力与供应商错位**：Chat 与 SSE 验收走 OpenRouter；Embedding 验收走 Google Gemini 免费层。两者使用**独立供应商账号**，互不消耗对方额度。
2. **真实调用预算门禁**：真实供应商调用只用于阶段门禁，按阶段设定次数上限（建议每个阶段门禁 ≤ 10 次真实调用、日常调试 ≤ 5 次/日），超出即改用 WireMock 录制样例；每次真实调用在留痕中记录消耗。P1-9 凭证连接验证与 P4 的模型目录/额度查询同样计入预算，优先复用录制样例、最近快照或共享查询结果；可与模型调用共享上限，或单独配置更低额度。次数上限可由环境变量配置，默认值写入 §4.9 的留痕模板。
3. **Embedding 批量输入**：`/v1/embeddings` 的 `input` 数组必须支持多文本一次提交（Gemini `gemini-embedding-2` 支持单请求 8192 token 输入），RAG 入库按批调用；批量输入使 RPD 上限只约束请求次数，不约束入库文本量。
4. **OpenRouter 充值阈值**：P2 启动前若账户累计充值 < 10 美元，按 R2 决定是否充值到 ≥ 10 美元（免费模型 RPD 由 50 提升到 1000）。充值只提高 RPD，不改变 RPM；日常开发与集成测试默认使用此账户。
5. **备选供应商池**：按以下优先级准备，接入其中一至两家即可满足“至少两家真实供应商”的验收，不追求全部接入。

| 优先级 | 供应商 | 能力 | 官方免费额度（2026-12 核对） | 接入成本 | 备注 |
| --- | --- | --- | --- | --- | --- |
| 主 | OpenRouter | Chat / SSE / Embedding | 账户级：20 RPM / 50 RPD（< 10 美元）或 1000 RPD（≥ 10 美元） | 低（OpenAI 兼容） | 免费模型目录丰富，`GET /api/v1/models` 可发现 |
| 主 | Groq | Chat | 组织级：10 RPM / 100 RPD / 8K TPM（各模型略有差异） | 低（OpenAI 兼容） | 无 Embedding，无官方额度接口，仅响应头限流 |
| 备 | Google Gemini（AI Studio） | Chat / SSE / Embedding | Free tier：免费输入输出 token，模型与速率受限（以 AI Studio 页面为准）；免费层内容会用于改进产品 | 低（OpenAI 兼容：`https://generativelanguage.googleapis.com/v1beta/openai/`，beta） | Embedding 免费层可用性需在 AI Studio 页面确认；`gemini-embedding-2` 默认 3072 维、支持 128–3072 |
| 备 | Cerebras | Chat | 免费试用 5 美元额度（30 天有效）；按模型 5–300 RPM，部分模型 1M TPD | 低（OpenAI 风格接口，兼容性需实测） | 仅适合短期验证，不适合长期免费使用 |
| 备 | 其他 OpenAI 兼容服务 | Chat / 可能 Embedding | 因供应商而异 | 中 | 只通过 `OpenAICompatibleAdapter` 接入，不为其定制 |

**接入约束**：备选供应商同样通过 `OpenAICompatibleAdapter` 接入，验证 `ProviderCapabilities` 能力声明；不因选择某家供应商而修改调用方代码。**隐私注意**：Gemini 免费层数据会被用于改进产品，故 Gemini 仅用于公开或脱敏语料，不用于 PLV 自有文档的 Embedding 入库；此类场景使用 OpenRouter 付费 Embedding 或本地离线方案。

## 5. 验收标准（MVP 整体）

### 5.1 核心验收（Gateway 自身可完成）

以下条件全部满足即视为 Gateway 核心交付完成，其验证不依赖 PLV RAG / PLV DevFlow 的配合（其中“构建门禁与验证分层”“非功能性目标抽样”为工程保障项，其余对应 `project-overview.md` 的验收标准）：

| 验收项 | 对应阶段 | 验证方式 |
| --- | --- | --- |
| 独立部署运行 | P0、P5-7 | `docker compose up` 后 `/health` 可达且 Admin Console 可访问，不依赖 RAG/DevFlow；仓库无密钥明文；备份脚本可执行且完成一次恢复演练 |
| 多个真实供应商统一接入 | P2、P3 | 至少两家真实供应商（OpenRouter + Groq，或按 §4.10 备选池替换一家）通过 Adapter 接入，同一逻辑模型接口可切换 |
| 模型目录与路由可维护 | P3 | 新增逻辑模型映射仅需管理 API 配置，调用方无改动 |
| 账户与凭证集中安全管理 | P1 | 数据库无明文 Key；API 响应脱敏；禁用凭证后调用被拒绝（P3 端到端）；主密钥经密钥环环境变量注入 |
| 调用方凭证集中管理 | P1-7 | 调用方 Key 仅创建时展示一次；库中仅存哈希；吊销/停用后 `/v1` 调用被拒绝；与管理端 Token 隔离 |
| 管理端安全与审计 | P1-5、P1-8 | 未认证管理请求返回 401；敏感操作有频控；关键管理操作可审计查询且不含密钥明文 |
| Chat / Embedding / SSE 可用 | P2 | 真实调用通过（Chat/SSE 走 OpenRouter，Embedding 按 §4.10）；流式正常完成、客户端中断、超过 60 秒、流内错误均产生正确 Usage Record |
| 调用与额度数据可信 | P4 | `token_source`、`source_type` 字段可区分官方/估算/未知；官方额度/限流信息来源可追溯 |
| 运维可观测与数据治理 | P4-9、P4-10 | 保留清理任务可配置生效；Actuator 指标与结构化日志可用且无敏感明文 |
| 构建门禁与验证分层 | P0-6 | `mvn clean verify` 断网可执行并通过，PostgreSQL 18 镜像已预加载或可由本地镜像仓库获取；真实供应商调用仅阶段门禁留痕 |
| 非功能性目标抽样 | P4-10 | 自身开销、首字节延迟与并发容量做一次抽样对照并记录偏差；并发容量抽样使用 Mock 上游，不消耗真实供应商额度 |
| 新增供应商不要求调用方改代码 | P3、P5 | 接入第二供应商时，调用方请求参数不变；不支持的 Embedding 能力返回明确错误 |

### 5.2 集成里程碑（独立跟踪）

以下两项依赖外部项目配合，**不阻塞核心验收**，由 Gateway 侧提供专用 API Client 与逻辑模型路由后，以独立里程碑跟踪：

| 里程碑 | 覆盖任务 | 依赖 | 完成标志 |
| --- | --- | --- | --- |
| M1 · PLV RAG 接入 | P5-5 | P3（路由与 `/v1/models` 就绪）、P5-7（可访问部署）、RAG 侧排期 | RAG 通过 Gateway 的 Chat + Embedding 完成真实调用；RAG 不持有供应商 Key；切换逻辑模型映射后 RAG 无改动 |
| M2 · PLV DevFlow 接入 | P5-6 | P3、P5-7、DevFlow 侧排期 | DevFlow 通过 Gateway 调用 Chat；Usage 中可识别其 `api_client_id` |

外部项目尚未就绪时，M1/M2 可用 Gateway 侧录制的等价调用样例先行验证接口契约（P5-5、P5-6 的 Gateway 部分），外部项目实际接入后再关闭里程碑。

## 6. 风险与已关闭事项

### 6.1 已关闭的待确认事项

| 编号 | 事项 | 结论 | 关闭阶段 |
| --- | --- | --- | --- |
| Q1 | Spring Boot 具体补丁版本 | **4.2.0** | P0 启动前 |
| Q2 | WebClient 与 Servlet 栈流式响应实现方式 | **WebClient（客户端依赖）+ `SseEmitter`，生命周期回调显式取消上游订阅；`timeout` 显式设为 5 分钟；`send()` 不在 Reactor Netty 事件循环线程直接调用** | P2-4 启动前 |
| Q3 | AES-256-GCM 主密钥注入与轮换 | **密钥环 `GATEWAY_ENCRYPTION_KEYS` + `GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION` 注入；`credentials.secret_key_version` 列在 P0 预留；轮换以 P1-6 Runbook 定义，允许短暂重启；MVP 不要求自动化** | P1-3 启动前 |
| Q4 | 首个真实供应商选型 | **OpenRouter 为首个供应商（覆盖 Chat / SSE / Embedding）；Groq 为第二供应商（仅 Chat，用于验证能力声明机制）** | P2 启动前 |
| Q5 | 管理端认证方式 | **`X-Admin-Token`（`GATEWAY_ADMIN_SECRET` 环境变量注入，常量时间比较）；前端令牌仅保存在内存（不写入 localStorage/sessionStorage，刷新后重新输入）；敏感操作简单频控并写审计日志** | P1-5 启动前 |
| Q6 | 免费额度不足时的资源策略 | **Embedding 走 Google Gemini 免费层（批量输入）；OpenRouter 预留充值 ≥ 10 美元；备选供应商池见 §4.10** | P2 启动前 |

### 6.2 剩余风险与应对

| 编号 | 事项 | 优先级 | 影响 | 应对 |
| --- | --- | --- | --- | --- |
| R1 | Spring Boot 4.2.0 与 Flyway / Testcontainers / PostgreSQL 18 的版本兼容性 | Medium | P0 进度 | 已核验 4.2.0 BOM 管理 Spring Framework 7.1.0、Flyway 12.11.0、Testcontainers 2.0.5、PostgreSQL 驱动 42.7.14；P0 仍以最小工程验证并锁定 BOM；如遇不兼容，优先调整 Flyway/Testcontainers 版本而非降低 Boot 版本 |
| R2 | 免费额度紧张：OpenRouter 免费层按账户全局限额（< 10 美元：20 RPM / 50 RPD；≥ 10 美元：20 RPM / 1000 RPD；新 Key 不能隔离或增加免费额度）；Groq Free 为组织级 10 RPM / 100 RPD / 8K TPM；免费政策随时可能调整 | High | P2 开发体验、P5 RAG Embedding 入库、P4 数据准确性 | 按 §4.10 执行：Chat/SSE 走 OpenRouter、Embedding 走 Gemini 免费层（批量输入）；真实调用受预算门禁约束；开发/集成测试使用独立 Provider Account 与专用逻辑模型路由（遵守供应商条款，不用于规避限额）；OpenRouter 免费层与配额以 `GET /api/v1/key` 实际显示为准；需要大量 Embedding 入库时选择 Gemini 免费层批量输入、OpenRouter 低价付费 Embedding 或充值 ≥ 10 美元；免费层不可用时按 §4.10 备选供应商池切换 |
| R3 | OpenRouter / Groq 的 API 行为（错误码含 402/403/529、SSE 注释行/流内错误、usage 字段）与文档不一致 | High | P2 验收 | P2 预留调试窗口；`mapError` 与流式解析以实际响应为准迭代，覆盖 401/402/403/429/5xx/529、HTTP 200 响应体内嵌错误、流内 error 事件（`finish_reason:"error"`）；必要时启用供应商调试日志 |
| R4 | 流式调用在客户端断开、网关超时、上游中断、流内错误、慢消费等路径上产生不一致的 Usage Record | High | P4-1 | P2-4 完成后即编写流式异常路径的集成测试，覆盖取消、超时、上游错误、流内错误、慢消费、超过 60 秒长回答 |
| R5 | `SseEmitter` 在 Servlet 容器下的默认超时导致长回答被掐断；阻塞 `send()` 在事件循环线程导致慢消费阻塞上游 | High | P2-4 | 显式设置 `timeout`（建议 5 分钟）；`publishOn(Schedulers.boundedElastic())` 或专用发送线程/有界队列写出；慢消费积压超限取消上游；验收用例包含超过 60 秒的流式调用与慢消费场景 |
| R6 | 免费政策信息需要持续人工维护，容易过时 | Medium | P4 数据质量 | Free Plan 强制 `source_url` 与 `verified_at`；管理界面突出“最近确认时间”和“数据来源” |
| R7 | Docker Compose 中密钥明文误提交 Git | High | 安全 | P5-7 使用 `env_file` 引用 `.env`（`.gitignore` 排除）；README 明确生产环境禁止将密钥写入 `docker-compose.yml` 并提交 |
| R8 | Groq 无官方额度查询接口，仅有响应头限流信息；OpenRouter 额度字段随 API 版本可能调整 | Medium | P4 额度数据完整性 | Groq 通过 `parseRateLimitHeaders` 采集并按 `source_type=OFFICIAL`、组织级作用域记录；OpenRouter 通过 `GET /api/v1/key` 映射并保留原始字段；缺失字段保持 UNKNOWN，不伪造剩余额度 |
| R9 | MVP 不引入跨请求路由/凭证缓存，PostgreSQL 不可用会拒绝新的模型调用 | Medium | 可用性 | 接受单实例 + 单数据库部署边界；优先落实 P5-7 每日备份脚本与恢复说明（RPO ≤ 24h / RTO ≤ 4h 目标）；后续按实际可用性需求再评估缓存或高可用方案 |
| R10 | 管理端内存频控与仅内存令牌的局限：多实例部署下进程内频控失效；令牌不持久化导致刷新需重新输入，若改用 sessionStorage 则有关闭标签页仍留存与 XSS 暴露风险 | Medium | P1-5、P5-1 | MVP 按单实例边界实现并在此明示；频控为进程内实现，预留按实例配置的扩展点；令牌仅存内存，不落地 localStorage/sessionStorage；多实例或持久化需求后续单独评审 |

### 6.3 阶段启动前置检查

| 阶段 | 启动前需确认 |
| --- | --- |
| P0 | Spring Boot 4.2.0 与 Flyway 12.11.0 / Testcontainers 2.0.5 / PostgreSQL 18 的最小工程验证通过；数据模型字段/枚举/索引/约束清单定稿并回写 `system-design.md` 第 8 章；CI 的 PostgreSQL 18 镜像预拉取/导入或本地镜像仓库方案已确认 |
| P1 | `credentials.secret_key_version` 列已在 P0 迁移中创建；密钥环环境变量（`GATEWAY_ENCRYPTION_KEYS`、`GATEWAY_ENCRYPTION_ACTIVE_KEY_VERSION`）可注入且密钥生成方式已确定（`openssl rand -base64 32`）；管理端认证方式已确认为 `X-Admin-Token`（`GATEWAY_ADMIN_SECRET`）；API Client Key 哈希方案已确认（SHA-256 无盐 + 常数时间比较） |
| P2 | 按 §4.10 落实额度策略：OpenRouter API Key 已获取并在控制台或 `GET /api/v1/key` 确认账户免费层限额（< 10 美元 20 RPM / 50 RPD，≥ 10 美元 1000 RPD）及可用免费 Chat 模型；Groq API Key 已获取（Free Plan：10 RPM / 100 RPD / 8K TPM）；Embedding 供应商（默认 Google Gemini AI Studio）API Key 已获取并确认免费层可用、批量输入上限与向量维度；如 RAG Embedding 入库量超过免费额度，已决定充值或选用付费 Embedding；测试使用独立 Provider Account 与独立逻辑模型路由（遵守供应商条款，不用于规避限额）；真实调用预算门禁已写入留痕模板；统一 API 契约（P1-10）已冻结并通过评审 |
| P3 | 至少两个逻辑模型（Chat / Embedding）的映射配置已规划；同一逻辑模型下切换 Groq Chat 的验证方案已确认 |
| P4 | 供应商是否支持额度查询已确认：OpenRouter `GET /api/v1/key`（以及可选 `/api/v1/credits`，需 Management Key）；Groq 响应头 `x-ratelimit-*`；保留天数默认值（90 / 180 / 30 天）已确认 |
| P5 | Docker 部署包含后端 + Nginx 前端 + PostgreSQL；备份与恢复演练方案已确认；管理端认证方式已与前端确认（`X-Admin-Token`，前端仅内存保存令牌，不落 localStorage/sessionStorage）。PLV RAG 与 PLV DevFlow 的调用方 API Client 已按需分配（对应 P1-7），两项目的实际接入作为独立集成里程碑跟踪（见 §5.2），不作为 Gateway 交付的阻塞项 |
