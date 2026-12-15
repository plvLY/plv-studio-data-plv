---
stage: development
summary: 基于需求分析和方案设计文档，整理 PLV RAG 项目的开发任务计划。PLV DevFlow 尚处于需求阶段，未开发，故本计划聚焦 PLV RAG 自身独立运行能力，REST API 与 MCP 仅作为预留集成接口，不包含与 DevFlow 的实质集成任务。
progressSource: true
progressPhases:
  - id: S0
    weight: 10
  - id: M1
    weight: 55
  - id: M2
    weight: 15
  - id: M3
    weight: 20
changes:
  - date: 2026-12-11
    note: 初始版本，根据《项目概览》《系统总体架构设计》《系统详细设计》《系统部署与接口设计》整理开发任务。
  - date: 2026-12-11
    note: 调整计划，PLV DevFlow 尚处于需求阶段未开发，移除 DevFlow 集成相关任务，M4 阶段改为质量完善与独立运行验证，REST API 与 MCP 仅保留预留集成接口能力。
  - date: 2026-12-11
    note: 接入 PLV Studio 开发进度：增加状态列与阶段权重配置；源文件保持不变。
  - date: 2026-12-15
    note: 完成 M2-01 前端项目初始化：前端技术栈确定为 Vue 3 + Naive UI + TypeScript + Vite 7，统一 HTTP 封装与主布局/路由骨架就绪，独立构建验证通过。
  - date: 2026-12-15
    note: 完成 M2-02 知识管理页面：文档上传/分页列表/详情版本/删除与处理状态轮询；后端按《系统部署与接口设计》9.5 补齐 GET /api/v1/tasks/{id} 任务查询接口（M3-05 的最小子集）。
  - date: 2026-12-15
    note: 完成 M2-03 智能问答页面：SSE 流式问答（Fetch Streaming）、来源引用展示、检索调试面板、多轮对话与拒答/错误提示；后端按《系统部署与接口设计》9.5-9.8 补齐知识服务最小子集（POST /api/v1/knowledge/query、/query/stream、/search），9.7 契约的 topK/includeCitations/usage 与 /knowledge/context、认证、限流留待 M3 完整实现。另发现 SSE 异步处理使用默认 SimpleAsyncTaskExecutor（Spring WARN），M3-04 须在 WebMvc 配置中设置专用 AsyncTaskExecutor。
  - date: 2026-12-15
    note: 完成 M2-05 基础运行状态查看：后端按《系统部署与接口设计》9.5/7.1 补齐系统接口最小子集（GET /api/v1/health 区分基础应用健康（数据库 SELECT 1 探测）与模型配置可用状态（CONFIGURED/NOT_CONFIGURED，不做真实模型探测），GET /api/v1/system/info 返回应用/版本/Java/Profile/启动时间/运行时长/JVM 概况，不含密钥与敏感部署信息）；部署探针语义由已暴露的 /actuator/health 承担（数据库异常返回 503），状态页面每 30 秒自动刷新；pom 启用 spring-boot-maven-plugin build-info 以提供应用版本。
  - date: 2026-12-15
    note: 完成 M2-04 模型配置页面：模型配置遵循设计经环境变量（PLV_RAG_*）提供，页面提供 LLM/Embedding 当前配置只读视图（供应商标识、API 地址、模型名称、密钥掩码、超时与重试）、真实调用连接测试及切换指引；后端新增 GET /api/v1/model-configs 与 POST /api/v1/model-configs/{llm|embedding}/connection-test（REST 不提供配置写入端点，切换 = 修改环境变量后重启，Embedding 切换后需重建索引代际），密钥不出接口（仅掩码），连接测试复用 Model 适配层并照常写入用量记录。
---

# PLV RAG 开发任务计划

## 1. 文档概述

### 1.1 编写目的

本文档基于《项目概览》《系统总体架构设计》《系统详细设计》《系统部署与接口设计》，整理 PLV RAG 项目的开发任务，明确任务拆分、开发顺序及交付节点，为后续逐个执行子任务提供依据。

### 1.2 设计依据

| 依赖文档 | 主要内容 |
|---|---|
| 项目概览 | 项目定位、功能需求、技术约束、验收标准、建设阶段（M1-M4） |
| 系统总体架构设计 | 架构模式、技术选型、核心模块划分、外部系统集成 |
| 系统详细设计 | 核心模块职责、业务流程、数据模型、异步任务机制 |
| 系统部署与接口设计 | Docker 部署、环境配置、REST API、MCP 接口契约 |

### 1.3 项目现状说明

- **PLV RAG**：需求分析与方案设计已完成，当前进入开发阶段。
- **PLV DevFlow**：尚处于需求阶段，未开发，不作为本计划的集成目标。
- 本计划聚焦 PLV RAG 自身的独立运行能力，REST API 与 MCP 接口仅作为预留集成能力，待 DevFlow 后续明确集成协议时再对接。

### 1.4 执行原则

- 采用逐个执行子任务的开发推进方式，完成一个子任务后再进入下一个。
- 每个阶段完成后须核对验收标准，确认达标后再进入下一阶段。
- 敏感密钥不得进入代码仓库，环境变量通过 `.env` 及宿主机系统变量注入。
- 项目采用单体 Spring Boot 应用，Java 基础包名统一使用 `plv.rag`。

## 2. 阶段划分

项目开发分为四个阶段：

| 阶段 | 名称 | 目标 | 优先级 |
|---|---|---|---|
| S0 | 项目初始化与基础设施 | 搭建 Maven 项目、Docker Compose 部署、数据库与环境配置 | P0 |
| M1 | 核心知识服务 | 完成 RAG 核心能力（文档管理、处理、索引、检索、问答等） | P0/P1 |
| M2 | 独立 Web 应用 | 提供完整的人工使用入口（知识管理、智能问答、模型配置等） | P0 |
| M3 | 标准化集成接口 | 提供 REST API 与 MCP 预留接口，供未来外部系统复用 | P0/P1 |
| M4 | 质量完善与独立运行验证 | 建立评估集，完成质量验收，验证独立运行能力 | P1/P2 |

## 3. 阶段 S0：项目初始化与基础设施

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| S0-01 | 初始化 Maven 单模块 Spring Boot 项目结构，包名 `plv.rag`，搭建 `backend/`、`frontend/`、`deploy/`、`scripts/` 目录 | 无 | P0 | completed | 项目可编译，Spring Boot 应用可启动 |
| S0-02 | 配置 Docker Compose 部署：`plv-rag-web` (Nginx)、`plv-rag-api` (Spring Boot)、`plv-rag-postgres` (PostgreSQL + pgvector) | S0-01 | P0 | completed | `docker compose up` 能完整启动三个容器，网络互通 |
| S0-03 | PostgreSQL 数据库初始化：创建 pgvector 扩展、中文分词扩展（zhparser 验证）、基础数据库连接配置 | S0-02 | P0 | completed | 数据库可连接，pgvector 可用，中文检索扩展验证通过 |
| S0-04 | 配置环境变量与 `.env.example`：数据库、模型服务（LLM/Embedding）、API Token、存储路径等 `PLV_RAG_*` 前缀变量 | S0-01 | P0 | completed | 环境变量注入正常，敏感密钥不进入代码仓库 |
| S0-05 | 配置 Spring Profiles（dev/test/prod）及应用配置类，统一管理配置优先级和默认值 | S0-01 | P0 | completed | 不同环境下配置正确加载，无硬编码环境专属配置 |

## 4. 阶段 M1：核心知识服务

### 4.1 文档管理模块（Document）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-01 | 设计并实现 `documents`、`document_versions` 数据表及 JPA/JDBC 实体类 | S0-03 | P0 | completed | 文档主记录和版本记录可持久化，支持软删除 |
| M1-02 | 实现文档导入接口：支持 Markdown、TXT、PDF 格式上传，文件校验（大小、扩展名、MIME 类型），保存原始文件 | M1-01 | P0 | completed | 支持约定格式文档导入，上传返回 `documentId` 和 `taskId` |
| M1-03 | 实现文档去重与幂等导入：基于文件 Hash 判断内容变化，避免重复索引 | M1-01 | P0 | completed | 重复导入不产生重复知识数据，内容未变化时不重复处理 |
| M1-04 | 实现文档更新流程：创建新版本、新版本独立处理、索引成功后原子切换活动版本 | M1-02 | P0 | completed | 新版本失败时旧版本继续可检索，切换保证版本指针一致性 |
| M1-05 | 实现文档删除流程：标记删除中、排除检索、异步清理版本/Chunk/向量/原始文件、失败重试 | M1-01 | P0 | completed | 删除状态文档不出现在检索结果，清理失败可重试，数据库与文件清理一致 |
| M1-06 | 实现文档查询接口：文档分页查询、文档详情、版本列表 | M1-01 | P0 | completed | 可查询文档列表、详情及历史版本 |

### 4.2 文档处理模块（Processing）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-07 | 实现文档解析器：Markdown、TXT、PDF 内容提取，保留标题层级、代码块、表格及上下文关系 | M1-01 | P0 | completed | 支持格式文档解析成功率 100%（针对明确支持的测试集） |
| M1-08 | 实现内容清洗：去除无效内容和格式噪声 | M1-07 | P0 | completed | 清洗后内容无明显噪声，保留有效知识 |
| M1-09 | 实现 Chunk 切分：基于文档结构切分，保存标题路径和来源定位信息，记录切分策略及版本 | M1-08 | P0 | completed | Chunk 能追溯到原始文档及具体段落，支持 Markdown 标题定位 |
| M1-10 | 实现 `document_chunks` 表及全文检索字段（`tsvector` + GIN 索引） | M1-09 | P0 | completed | Chunk 数据可持久化，中文关键词检索字段可用 |

### 4.3 知识索引模块（Indexing）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-11 | 集成云端 Embedding API：配置供应商、API 地址、模型名称、密钥，支持模型切换 | S0-04 | P0 | completed | 可调用云端 Embedding 生成向量，密钥安全保存不暴露 |
| M1-12 | 实现 `knowledge_embeddings` 表：保存 Chunk 向量，关联索引代际，`(chunk_id, generation_id)` 唯一约束 | M1-10 | P0 | completed | 向量可持久化，同一 Chunk 在一个索引代际中只有一个 Embedding |
| M1-13 | 实现索引代际管理：`knowledge_index_generations`、`knowledge_index_config` 表，支持 BUILDING/READY/ACTIVE/FAILED/RETIRED 状态 | M1-12 | P0 | completed | 索引代际可切换，新旧代际并存期间旧代际继续提供检索 |
| M1-14 | 实现索引构建与重建：新代际构建期间旧代际继续服务，构建成功后原子切换，失败时旧代际不受影响 | M1-13 | P0 | completed | 索引代际切换避免新旧模型向量混合检索，重建期间不提供不完整索引 |

### 4.4 知识检索模块（Retrieval）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-15 | 实现向量检索：基于 pgvector 相似度检索，支持配置 Top K | M1-12 | P0 | completed | 向量检索返回相关 Chunk 及匹配分数 |
| M1-16 | 实现关键词检索：基于 PostgreSQL 全文检索（tsvector + GIN），验证 zhparser 中文分词效果 | M1-10 | P0 | completed | 中文关键词检索通过实际测试验证，GIN 索引检索有效 |
| M1-17 | 实现混合检索：向量检索 + 关键词检索，RRF 融合排序，去重、过滤、Top K | M1-15, M1-16 | P0 | completed | 混合检索结果排序正确，支持按文档/分类/元数据过滤 |
| M1-18 | 实现统一检索结果 DTO：documentId、documentVersionId、chunkId、content、titlePath、score、sourceLocator | M1-17 | P0 | completed | 检索结果关联活动文档版本和活动索引代际，不返回失效数据 |

### 4.5 RAG 问答模块（RAG + Citation + Model）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-19 | 实现 Model 适配层：统一封装 LLM 和 Embedding 供应商差异，支持 API 地址、模型名称、密钥配置，调用失败处理和超时控制 | S0-04 | P0 | completed | 模型供应商可切换，调用失败返回明确错误，不生成虚假回答 |
| M1-20 | 实现 RAG 问答流程编排：问题预处理、检索、相关性判断、上下文构建、Prompt 组装、LLM 调用、回答生成 | M1-18, M1-19 | P0 | completed | 支持多轮问答、上下文相关问题，检索不足时明确拒答 |
| M1-21 | 实现来源引用构建：根据真实检索结果构建引用（documentId、chunkId、documentTitle、sourceLocator、documentVersionId），校验引用可信度 | M1-18, M1-20 | P0 | completed | 引用与实际检索内容对应，支持定位 Markdown 标题和 PDF 页码 |
| M1-22 | 实现 SSE 流式问答：message_start/retrieval_complete/content_delta/citation/message_complete/error 事件，Nginx 关闭响应缓冲 | M1-20, M1-21 | P0 | completed | SSE 流式问答支持增量输出，异常时返回明确错误事件 |

### 4.6 异步任务与可观测性（Task + Observability）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-23 | 实现异步任务机制：PostgreSQL 任务表 + Spring 内部线程池，任务状态 PENDING/PROCESSING/COMPLETED/FAILED，支持重试、幂等、异常恢复 | S0-03 | P0 | completed | 文档导入/更新/删除/索引重建均为异步，可通过任务 ID 查询状态 |
| M1-24 | 实现可观测性：记录请求 ID、业务操作类型、文档处理状态、模型调用耗时/Token 用量、检索耗时与结果数、异常错误码，脱敏敏感内容 | S0-04 | P0 | completed | 关键运行过程有日志记录，支持一次请求中的检索和模型调用关联 |
| M1-25 | 实现模型使用记录表 `model_usage_records`：记录供应商、模型、调用类型、Token 用量、耗时、结果，支持成本估算 | S0-04 | P0 | completed | 模型调用用量可统计，不保存 API Key 等敏感凭证 |

### 4.7 效果评估（Evaluation）

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M1-26 | 建立研发知识问答测试集，维护标准答案及预期来源 | M1-20 | P1 | completed | 测试集可用于评估检索和问答效果 |
| M1-27 | 实现检索质量评估：Recall@5、引用准确率、无依据问题拒答能力、回答与检索知识一致性 | M1-26 | P1 | completed | 可通过测试集评估检索及问答效果，记录配置版本 |

## 5. 阶段 M2：独立 Web 应用

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M2-01 | 前端项目初始化：确定前端框架（Vue/React 等），搭建构建和部署流程 | S0-01 | P0 | completed | 前端项目可独立构建，通过 Nginx 服务静态资源 |
| M2-02 | 知识管理页面：文档上传、文档列表、文档删除、处理状态查看 | M2-01, M1-02 | P0 | completed | 开发者可通过 Web 界面完成文档管理 |
| M2-03 | 智能问答页面：提问、查看回答、查看来源引用、检索调试 | M2-01, M1-20 | P0 | completed | 支持独立完成知识管理和问答操作 |
| M2-04 | 模型配置页面：Embedding 和 LLM 服务商、API 地址、模型名称配置 | M2-01, M1-19 | P0 | completed | 支持模型配置与切换 |
| M2-05 | 基础运行状态查看：服务健康状态、系统信息 | M2-01, M1-24 | P0 | completed | 可查看基础运行状态 |

## 6. 阶段 M3：标准化集成接口（REST API + MCP，预留能力）

REST API 与 MCP 作为预留集成接口，供未来外部系统（包括后续开发的 PLV DevFlow）复用，本阶段不与 DevFlow 进行实质集成。

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M3-01 | 编写 OpenAPI 3.x 契约文件 `openapi.yaml`：文档管理、知识检索、RAG 问答、SSE 流式、任务管理、系统接口 | M1-02, M1-18, M1-20, M1-23 | P0 | pending | REST API 契约与 Java DTO 保持一致，Swagger UI 可用 |
| M3-02 | 实现 REST API 控制层：统一 `/api/v1` 前缀，Bearer Token 认证，统一请求/响应结构，错误码规范 | M3-01 | P0 | pending | 外部程序可通过标准接口调用知识能力，未认证返回 401 |
| M3-03 | 实现文档管理 REST 接口：上传、分页查询、详情、版本、重建索引、删除 | M3-02 | P0 | pending | 文档上传返回任务 ID，任务状态可查询 |
| M3-04 | 实现知识服务 REST 接口：检索、普通问答、知识上下文获取、SSE 流式问答 | M3-02 | P0 | pending | 检索返回真实来源，RAG 回答提供有效引用，SSE 支持正常结束和异常 |
| M3-05 | 实现任务管理 REST 接口：查询任务、重试失败任务、取消任务 | M3-02 | P0 | pending | 异步任务可查询进度、重试、取消 |
| M3-06 | 实现系统接口：健康检查、系统基本信息（不返回敏感信息） | M3-02 | P0 | pending | 健康检查可匿名访问，系统信息不暴露密钥 |
| M3-07 | 实现 MCP 服务：Streamable HTTP 传输，`/mcp` 端点，Bearer Token 认证，三个工具（knowledge_search/knowledge_query/knowledge_get_context） | M1-18, M1-20 | P1 | pending | MCP 工具直接调用 Application Services，不通过 HTTP loopback 调用 REST API，结果保留引用来源 |
| M3-08 | 编写 MCP 工具契约文档 `mcp-tools.md` 和错误码文档 `error-codes.md` | M3-07 | P1 | pending | MCP 工具输入输出 Schema 与实现一致 |
| M3-09 | 实现请求限流：内存滑动窗口计数（不引入独立限流中间件），文件上传独立阈值，超限返回 429 + RATE_LIMITED | M3-02 | P2 | pending | 超限请求返回 HTTP 429，上传接口独立限流生效 |

## 7. 阶段 M4：质量完善与独立运行验证

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M4-01 | 建立检索及问答评估集，完成质量验收：Recall@5 ≥85%、引用准确率 ≥90%、解析成功率 100%、检索 P95 ≤1s | M1-26, M1-27 | P1 | pending | 质量指标基于固定评估集、明确计算方法和可复现测试记录 |
| M4-02 | 优化检索和问答质量：调整检索参数、切分策略、模型参数 | M4-01 | P1 | pending | 质量指标达到验收标准 |
| M4-03 | 完善调用观测及成本统计：Token 用量统计、按时间范围查看统计数据 | M1-24, M1-25 | P2 | pending | 可查看模型调用成本统计 |
| M4-04 | 验证独立运行：不依赖任何外部工作流系统，知识服务完整独立运行，文档管理、检索、问答、模型配置等核心功能正常 | M3-02, M3-07 | P1 | pending | 知识服务独立运行正常，不依赖 DevFlow Workflow 或 Agent Runtime |

## 8. 任务执行顺序建议

按照以下顺序逐个推进子任务：

1. **S0 阶段**：先搭建 Maven 项目、Docker Compose、数据库与环境配置，为后续所有开发奠定基础。
2. **M1 阶段**：按文档管理 → 文档处理 → 知识索引 → 知识检索 → RAG 问答 → 异步任务/可观测性 → 效果评估的顺序逐个完成。
3. **M2 阶段**：在核心能力完成后，开发前端页面。
4. **M3 阶段**：REST API 契约与实现，然后是 MCP 预留接口适配。
5. **M4 阶段**：评估集建立、质量验收、独立运行验证。

## 9. 交付节点

| 节点 | 对应阶段 | 交付结果 |
|---|---|---|
| 节点 1 | S0 完成 | 项目可编译启动，Docker Compose 完整启动三个容器，数据库与环境配置就绪 |
| 节点 2 | M1 完成 | 可通过基础接口完成知识导入、检索及问答，支持异步任务与可观测性 |
| 节点 3 | M2 完成 | 开发者能够独立使用系统完成日常知识管理和问答 |
| 节点 4 | M3 完成 | 外部程序及 MCP 客户端能够调用知识服务，REST API 与 MCP 为预留集成接口 |
| 节点 5 | M4 完成 | 知识服务质量指标达标，能够完全独立运行，不依赖任何外部工作流系统 |

## 10. 与 PLV DevFlow 的关系说明

- PLV DevFlow 尚处于需求阶段，未开发，本计划不包含与 DevFlow 的实质集成任务。
- PLV RAG 的 REST API 与 MCP 接口已按设计文档预留标准化契约，待 DevFlow 后续明确集成协议和调用场景时，再进行对接开发。
- PLV RAG 在整个开发周期内保持独立运行，不依赖 DevFlow 的 Workflow 引擎、Agent Runtime 或任何执行证据管理能力。
