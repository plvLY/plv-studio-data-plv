---
summary: 面向 PLV 自有研发项目的统一云端 AI 模型接入与管理服务，以 Provider Adapter、逻辑模型路由、凭证加密与预算门禁为核心，提供统一 API、管理控制台、用量额度治理、Playground 与 Docker 部署能力。
type: software
featured: false
techStack:
  - Java
  - Spring Boot
  - Maven
  - WebClient
  - PostgreSQL
  - Flyway
  - Vue
  - TypeScript
  - Vite
  - OpenAPI
  - Nginx
  - Docker
owner: 吖飘
startedAt: 2026-12-13
releasedAt: null
cover: /images/project-preview.svg
links: []
documents:
  - project-overview
  - system-architecture
  - system-design
  - development-plan
stages:
  - id: requirements
    status: completed
    startedAt: 2026-12-13
    completedAt: 2026-12-14
    summary: 完成项目定位、目标用户、核心能力、功能边界与验收标准定义。
  - id: design
    status: completed
    startedAt: 2026-12-13
    completedAt: 2026-12-17
    summary: 完成总体架构、详细设计与 MVP 开发计划，补充 API Client、审计、密钥环、管理端认证与真实调用预算门禁等决策。
  - id: development
    status: in_progress
    startedAt: 2026-12-17
    completedAt: null
    summary: P0 至 P4 全部完成任务，P5 已完成 Admin Console、资源管理、Usage/Quota、Playground 与 Docker 部署备份；剩余 PLV RAG 与 PLV DevFlow 外部项目接入验证，开发进度 96%。
  - id: iteration
    status: not_applicable
    startedAt: null
    completedAt: null
    summary: 软件交付项目，交付后不单设运行与迭代阶段。

changelog:
  - date: 2026-12-13
    title: 项目启动
    type: project-start
    note: 明确 AI Gateway 定位：为 PLV RAG、PLV DevFlow 等自有项目提供统一云端模型接入与管理能力。
  - date: 2026-12-14
    title: 方案设计完成
    type: stage-completed
    note: 总体架构与详细设计定稿，完成 MVP 开发计划；锁定 Spring Boot 4.2.0、WebClient + SseEmitter、凭证加密存储，以及 OpenRouter / Groq 供应商选型。
  - date: 2026-12-16
    title: 可行性评审修订
    type: architecture-change
    note: 补充 API Client 生命周期、审计日志与凭证连接验证；密钥轮换改为密钥环方案并允许短暂重启；管理端认证定为 X-Admin-Token；最小用量写入前移，并补充目录发现、额度查询、SSE 异常路径与数据治理要求。
  - date: 2026-12-17
    title: 开发计划定稿
    type: stage-completed
    note: 开发计划按六个优先级阶段重构并接入 PLV Studio 进度；统一 API 契约在调用闭环启动前冻结，任务表补充状态、规模与优先级，新增真实调用预算门禁与备选供应商池策略。
  - date: 2026-12-19
    title: P0 工程基础与数据层里程碑完成
    type: stage-completed
    note: P0 6 项任务全部完成并通过验证：Spring Boot 4.2.0 + Java 21 运行基线、V1–V3 数据模型与 Flyway 迁移、Testcontainers PostgreSQL 18 测试基座、统一异常与 request_id 透传、离线构建门禁与测试分层；mvn clean verify 与离线模式均通过，12 张核心表与迁移幂等性在真实 PostgreSQL 验证。下一步进入 P1 Provider 与账户资源管理。
  - date: 2026-12-24
    title: P1 资源管理与 P2 真实调用闭环里程碑完成
    type: stage-completed
    note: P1 10 项任务完成，落地 Provider/Account/Credential/API Client 管理、密钥环加密与轮换、管理端认证、审计日志、凭证连接验证与 OpenAPI 契约冻结；P2 8 项任务完成，打通 Provider Adapter SPI、OpenRouter 与 Groq 双供应商、Chat/SSE/Embedding 统一调用及异步 Usage 写入，OpenRouter 与 Groq 真实调用验证通过。
  - date: 2026-12-25
    title: P3/P4 里程碑完成与 Admin Console 部署能力就绪
    type: stage-completed
    note: |-
      P3 5 项任务完成，建立模型目录、逻辑模型路由与可用性校验，/v1/models 输出逻辑模型目录，调用链路切换为纯路由模式；P4 10 项任务完成，补齐 Usage 查询、配额快照、Free Plans、来源标识、模型发现同步、供应商额度与限流采集、数据保留清理和可观测性指标，全量门禁 247 个测试通过。
      P5 完成管理前端与部署能力：Admin Console 覆盖登录、资源管理、Usage/Quota 与 Playground，支持内存令牌与凭证脱敏；Docker Compose 集成后端、Nginx 前端与 PostgreSQL 18，提供每日备份、恢复脚本与 Runbook。剩余 P5-5、P5-6 两项外部项目接入验证。
---
# PLV AI Gateway

面向独立开发者的统一云端 AI 模型接入与管理服务。通过统一 API 隔离供应商差异，集中管理 Provider、账户、API Key、模型目录与调用统计，为 PLV RAG、PLV DevFlow 提供可复用的模型能力。

## 概览

- **问题**：不同模型供应商的 API 协议、模型标识、认证方式、调用限制和免费政策各不相同，项目独立接入会重复开发，且难以统一掌握模型资源、API Key 与使用情况。
- **方案**：建设独立部署的 AI Gateway，通过 Provider Adapter 隔离供应商差异，通过模型目录与静态路由解析逻辑模型，通过账户与凭证管理集中维护接入资源；引入 API Client 与审计，记录调用、额度数据，并以预算门禁约束真实供应商调用。
- **价值**：统一接入、集中管理、资源发现、使用可观测、降低调用方耦合，并沉淀可复用的模型网关能力。
- **受众**：第一阶段面向 PLV 自有研发项目，主要包括 PLV RAG、PLV DevFlow，以及兼任管理员的独立开发者。
- **范围**：包含供应商管理、账户与凭证管理、模型目录、免费模型发现、统一模型调用、用量统计与轻量管理界面；不含本地模型部署、多租户、复杂 RBAC、智能调度与商业化平台能力。

**当前进度**：需求、总体架构与详细设计已完成，开发进度 **96%**（P0–P4 全部完成，P5 完成 5/7）。已交付 Spring Boot 4.2.0 + Java 21 运行基线、V1–V3 数据模型与 Testcontainers 基座；P1 完成 Provider / Account / Credential / API Client 管理、密钥环加密与轮换、管理端认证、审计与 OpenAPI 契约；P2 打通 OpenRouter 与 Groq 双供应商的 Chat、SSE、Embedding 统一调用与异步 Usage 写入；P3 建立模型目录与纯路由模式，P4 补齐 Usage/Quota 查询、Free Plans、模型发现同步、数据保留清理与可观测性；P5 已交付 Admin Console、Playground 与 Docker Compose 部署备份。剩余 P5-5、P5-6 两项外部项目（PLV RAG / PLV DevFlow）接入验证，尚未正式发布。

## 核心功能

- **供应商管理**：维护 Provider 及其接入信息，通过 Adapter 隔离不同供应商 API 差异。
- **账户与凭证管理**：支持同一供应商下多账户、多 API Key，管理调用方 API Client，凭证加密存储并脱敏输出，关键操作写入审计记录。
- **模型目录与路由**：统一维护模型标识、能力、可用状态与信息来源，通过逻辑模型路由解析实际供应商与凭证，并提供 `/v1/models`。
- **免费模型发现**：从官方 API / 文档同步模型目录与免费政策，记录来源与同步任务，并支持人工补充与修正。
- **统一模型调用**：提供 OpenAI Compatible 风格的 Chat、Embedding 与 SSE 流式接口，支持能力校验与统一错误映射。
- **使用量与额度统计**：记录调用次数、状态、耗时、Token 数据来源与官方额度快照，支持筛选查询与数据保留清理。
- **轻量管理界面**：Vue 3 Admin Console 覆盖登录、资源管理、Usage/Quota、审计日志与 Playground，令牌仅内存保存、凭证与 Key 脱敏。
- **部署与备份**：Docker Compose 集成后端、Nginx 前端与 PostgreSQL 18，提供每日备份、恢复脚本与 Runbook。

## 架构决策

- **模块化单体**：初期采用单一 Spring Boot 应用，通过包结构与模块接口管理边界，不提前微服务化。
- **Provider Adapter**：供应商差异集中在适配层，调用方只依赖统一 API 与逻辑模型标识。
- **显式静态路由**：MVP 按预配置映射解析 Provider、Model、Account 与 Credential，不基于价格或负载动态调度，也不自动跨账户切换。
- **凭证安全**：API Key 加密存储，主密钥以密钥环方式通过环境变量注入，日志和响应中不暴露完整凭证。
- **管理端隔离**：管理 API 使用独立的 `X-Admin-Token` 认证，令牌仅保存在内存，与模型调用凭证分离。
- **数据可信**：免费政策、额度与使用量均标记数据来源，估算值与官方值明确区分。
- **预算门禁**：真实供应商调用有每日与阶段预算上限，Embedding 使用批量输入，免费额度不足时按备选供应商池处理。
- **渐进建设**：优先打通真实调用闭环，再补齐模型目录、统计、管理界面与外部项目接入。
