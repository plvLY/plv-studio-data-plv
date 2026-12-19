---
stage: testing
summary: 对照需求、设计、开发计划与 OpenAPI/MCP 契约核对代码实现，并执行后端全量测试与前端构建。隔离库回归 356/356、前端构建通过；交叉核对后记录 25 项问题，结论为「有条件通过、交付风险高」。报告发布后已完成两轮共 49 项缺陷修复，全量回归 435 用例 0 失败，MVP 版本已交付。
changes:
  - date: 2026-12-18
    note: 首次发布全项目符合性测试报告，含自动化测试、设计-代码符合性矩阵与问题清单。
  - date: 2026-12-18
    note: 与 source-code-review-report.md 交叉核对，补充 F-08~F-25 并修正 F-01/F-02/F-24 的证据与结论，问题总数更新为 25。
  - date: 2026-12-19
    note: 追加修复闭环章节：两轮复查修复 F-01~F-25 与 R-01~R-24 共 49 项全部完成，全量回归 435 用例 0 失败，MVP 版本交付；本报告第 1~7 章为测试当时的客观快照，未改写。
---

# PLV RAG 全项目符合性测试报告

## 1. 测试结论摘要

| 测试维度 | 结果 | 说明 |
|---|---|---|
| 后端全量自动化测试 | ✅ 通过 | 隔离数据库 `plv_rag_verify_20261218` 中执行 **356/356** 用例通过，BUILD SUCCESS |
| 前端类型检查与生产构建 | ✅ 通过 | `vue-tsc --noEmit` + `vite build` 通过，4036 模块转换 |
| 设计-代码主体一致性 | ⚠️ 部分符合 | 模块架构、REST/MCP 入口、数据模型、任务机制、认证限流、可观测性等主体实现符合设计 |
| 质量验收指标 | ❌ 未完全达标 | Recall@5 83.3% < 85%，引用准确率 38.7%（样本级 70.6%）< 90%（依据既有 M4-02 报告） |
| 契约一致性 | ⚠️ 存在偏差 | `SearchHit.vectorScore` 与 `Citation.content` 在代码/契约间不一致 |
| 文档生命周期语义 | ❌ 存在偏差 | 文档导入/更新任务只完成解析切分，未在同一任务内写入向量，依赖后续全量重建或单文档重建 |
| 源码审查交叉核对 | ❌ 存在大量遗漏 | 初版测试报告仅覆盖源码审查报告中的索引闭环与 2 项契约字段；补充后共记录 25 项问题，含 Docker 部署链路、dev 配置、状态机、并发与前端缺陷 |

**总体判定：有条件通过，但交付风险高于初版结论。** 项目可编译、可构建、自动化测试在干净隔离环境中全量通过，核心功能链路具备实现证据；结合源码审查报告交叉核对后，Docker 部署链路不可用、索引闭环缺失、dev 配置失效等问题表明尚不能判定为“完全按设计文档正确编码并通过验收”，需处理本报告第 5 章列出的 25 项问题后复测或完成设计/契约回写。

本次测试**未修改任何业务代码**，仅生成测试日志、构建产物与本报告。

---

## 2. 测试依据与范围

### 2.1 依据文档

| 文档 | 用途 |
|---|---|
| `doc/project-overview.md` | 功能需求 F1-F12、验收标准 AC-01~AC-17、质量指标 |
| `doc/system-architecture.md` | 模块化单体、多入口统一 Knowledge Core、模块边界 |
| `doc/system-design.md` | 文档生命周期、检索/RAG 流程、任务机制、数据模型 |
| `doc/deployment-and-api-design.md` | 部署、配置、REST/MCP/SSE 契约、安全与验收要求 |
| `doc/development-plan.md` | S0~M4 任务清单、完成记录与各阶段验收标准 |
| `doc/api/openapi.yaml` | REST API 权威契约 |
| `doc/api/mcp-tools.md`、`doc/api/error-codes.md` | MCP 工具与错误码契约 |
| `doc/evaluation-m4-01-report.md`、`doc/evaluation-m4-02-report.md` | 质量指标基线与优化结果 |
| `doc/verification-m4-04-report.md` | 独立运行与 E2E 验证记录 |
| `doc/source-code-review-report.md` | 全量源码审查报告，用于本次交叉核对与遗漏 BUG 补充 |

### 2.2 代码范围

- `backend/src/main/java/plv/rag/**`（199 个 Java 源文件）、`backend/src/main/resources/db/migration/**`（10 个 Flyway 迁移）
- `backend/src/test/java/**`（共 356 个自动化用例）
- `frontend/src/**`、`frontend/package.json`
- `deploy/**`、`scripts/**` 中的部署与运行配置

### 2.3 测试环境

| 项目 | 版本/值 |
|---|---|
| 操作系统 | Windows 11 |
| JDK | Oracle JDK 21.0.5 |
| Maven | 3.9.9 |
| Node.js / npm | 22.23.4 / 10.9.9 |
| 数据库 | Docker 容器 `plv-rag-postgres`，PostgreSQL 17.12 + pgvector + zhparser |
| 隔离验证库 | `plv_rag_verify_20261218`（按部署初始化脚本先创建 `vector` 扩展，测试完成后已清理） |
| 测试时间 | 2026-12-18 20:28–20:37 GMT+8 |

> 工作区不存在 `.env`，未配置真实 LLM/Embedding API Key，因此本次**未重新执行**消耗真实模型额度的 `RealIntegrationIT`、`EvaluationQualityIT` 与真实 E2E；相关结论引用项目内既有 M4-02/M4-04 报告，并在第 6 章明确标注为“未本次复现”。

---

## 3. 自动化测试执行结果

### 3.1 后端全量测试

**命令（共享开发库基线）：**

```bash
cd backend
mvn -B test
```

结果：`Tests run: 356, Failures: 2, Errors: 1`。失败项：

| 用例 | 现象 | 定位 |
|---|---|---|
| `UsageStatsApiTest.statsWithoutParamsReturnsOkWithDefaultRange` | `requests` 期望 1、实际 25 | 前次 E2E 在共享 `plv_rag` 库留下用量记录 |
| `KnowledgeIndexGenerationTest.activeGenerationEmptyBeforeAnyActivation` | 期望无活动代际，实际存在 ACTIVE 代际 | 共享库已建立活动索引代际 |
| `HybridSearchServiceTest.vectorPathEmptyStillReturnsKeywordResults` | `NullPointerException: vector is null` | 用例假设无活动代际；共享库存在活动代际后走了向量路，Mockito 的 `EmbeddingService` 未 stub |

上述 3 项均为**测试数据/环境状态依赖**，与开发计划中“排除 3 个存量环境失败类”的记录一致。

**命令（隔离库复跑）：**

```bash
# 按 deploy/postgres/init/01-init.sql 语义先创建 vector 扩展
CREATE EXTENSION IF NOT EXISTS vector;

cd backend
PLV_RAG_DB_URL="jdbc:postgresql://localhost:5432/plv_rag_verify_20261218" \
mvn -B test -Dspring.datasource.url="jdbc:postgresql://localhost:5432/plv_rag_verify_20261218"
```

结果：

```text
Tests run: 356, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

日志证据：`backend/target/mvn-test-isolated2.log`、`backend/target/surefire-reports/**`。

> 补充观察：首次用完全裸库（未创建 `vector` 扩展）执行 Flyway 时，`V5__create_knowledge_embeddings.sql` 因 `type "vector" does not exist` 失败。这说明 Flyway 迁移依赖 Docker 初始化脚本先安装 pgvector；符合部署设计中扩展初始化与镜像绑定的约定，但“裸库自举”表述需附带该前置条件。

### 3.2 前端构建

**命令：**

```bash
cd frontend
npm run build
```

结果：`vue-tsc --noEmit` 与 `vite build` 均通过；`✓ 4036 modules transformed`，`✓ built in 22.35s`。产物位于 `frontend/dist/**`，构建日志为 `frontend/npm-build-report.log`。

### 3.3 既有真实集成与质量报告（本次未复现）

| 报告 | 结论摘要 | 本次处理 |
|---|---|---|
| `doc/verification-m4-04-report.md` | 37 个 E2E 场景 + 5 个前端页面走查全部符合预期；AC-15/AC-16 达成 | 静态核对实现证据，未重跑 E2E |
| `doc/evaluation-m4-02-report.md` | 拒答 100%、P95 183ms、解析 100%、一致性 100%；Recall@5 83.3%、引用准确率 38.7%/70.6% 未达标 | 引用其指标作为质量验收依据 |

---

## 4. 设计-代码符合性矩阵

| 设计领域 | 结论 | 关键证据与说明 |
|---|---|---|
| 总体架构与模块边界 | ✅ 符合 | `plv.rag.*` 按 document/processing/indexing/retrieval/rag/citation/model/api/integration(MCP)/evaluation/observability 分包；控制器与 MCP 均调用 Application Services；无 DevFlow/AgentRuntime 依赖（M4-04 报告 2.1/2.2） |
| 数据模型与迁移 | ✅ 符合（有前置条件） | 10 个 Flyway 迁移覆盖设计 8.1 十张表；`knowledge_embeddings` 具备 `(chunk_id, generation_id)` 唯一约束；`document_chunks.search_vector` 由 V10 切至 `zhparser` 并建 GIN；HNSW 索引在索引构建时按代际动态创建（`KnowledgeEmbeddingDao`）。裸库需先安装 `vector` 扩展 |
| 文档上传/校验/幂等 | ✅ 符合 | `DocumentController` 支持 multipart、`title`/`metadata`、`Idempotency-Key`；`DocumentUploadValidator` 校验大小、扩展名、MIME 与 PDF magic/文本编码；`IdempotencyService` 记录幂等键 |
| 文档版本与删除 | ✅ 符合 | `DocumentUpdateTaskHandler` 先处理新版本再原子切换活动指针；`DocumentDeleteService` 先置 DELETING、取消 PENDING 任务、异步清理文件与版本，FK `ON DELETE CASCADE` 清理 Chunk/Embedding |
| 文档导入/更新的向量写入 | ❌ 不符合 | 见 F-01：处理管线明确“Embedding 生成与向量索引写入由 INDEX_REBUILD 执行，不在本管线内” |
| 文档解析/清洗/切分 | ✅ 符合 | Markdown/TXT/PDF 解析器保留标题路径、代码块、表格、页码/行号；M4-02 增加 frontmatter 剥离与行号补偿；`DocumentCleaningService`、`ContentChunker` 有对应测试 |
| 索引代际与一致性 | ✅ 符合 | `IndexBuildService` 创建 BUILDING 代际、整体事务写入、锁定维度、建 HNSW、READY→ACTIVE 原子切换；失败标记 FAILED 且旧代际不变；`DocumentReindexTaskHandler` 支持单文档覆盖重建与维度守卫 |
| 检索（向量/关键词/混合） | ✅ 符合（契约字段偏差另见 F-02） | `VectorSearchDao` 限定活动代际与文档活动版本；`KeywordSearchDao` 使用 zhparser/GIN；`HybridSearchService` 使用 RRF 融合、去重、过滤与 Top K；`SearchHit` 含 `vectorScore` |
| RAG 问答与拒答 | ✅ 符合 | `RagService` 统一编排检索→相关性→预算→Prompt→LLM；低相关时返回拒答话术且不调用 LLM；多轮历史有上限；LLM 失败上抛错误码 |
| 来源引用 | ⚠️ 部分符合 | `CitationBuilder` 按真实检索结果校验 chunk 存在性与版本一致性，支持 Markdown 标题路径与 PDF 页码；但契约要求的 `content` 字段未实现（F-03） |
| SSE 流式问答 | ✅ 符合 | `KnowledgeController` 输出 `message_start`/`retrieval_complete`/`content_delta`/`citation`/`message_complete`/`error`，15 秒心跳，终态后关闭；Nginx 关闭代理缓冲 |
| 异步任务机制 | ✅ 符合 | PostgreSQL 任务表 + 受控线程池；`claimForProcessing` 原子领取；有限重试与退避；启动恢复；CANCELED 状态与 retry/cancel 接口 |
| 认证、限流与错误码 | ✅ 符合 | `BearerTokenAuthFilter` 统一 REST/MCP 认证、401 双码与常量时间比较；`RateLimitFilter` 三维度滑动窗口、429 + Retry-After；`ErrorCode` 覆盖设计 9.9 全表 |
| 可观测性与脱敏 | ✅ 符合 | 请求 ID 贯穿过滤器、任务 MDC、模型调用记录与用量统计；`SensitiveMasker` 脱敏 Bearer/密钥/密码；系统信息接口无敏感字段 |
| REST/MCP 契约 | ⚠️ 部分符合 | 17 个 OpenAPI 路径与控制器映射一致；MCP 三工具 Schema 与 10.4 对齐且直连 Application Services；但存在 F-02/F-03 字段漂移 |
| 部署与前端 | ❌ 不符合（部署阻断） | Compose 三容器与独立网络结构符合设计，但相对路径、healthcheck、Nginx 前缀与上传大小存在阻断问题（F-08），dev 数据源配置失效（F-09），凭据硬编码（F-04）；前端 5 个页面存在且构建通过，但多项能力入口缺失（F-16） |

---

## 5. 问题清单

### F-01【高】文档导入/更新任务未包含 Embedding 与向量写入

- **设计依据**：`system-design.md` 3.1 步骤 7-9（生成 Embedding、保存 Chunk 和向量、确认索引代际后才可标记导入完成）、3.2 步骤 4-6（新版本独立执行解析/切片/Embedding，全部成功后切换）、10.1（文档导入/更新/删除异步）。
- **实现证据**：`DocumentProcessingPipeline.java:28-31` 明确“Embedding 生成与向量索引写入由索引重建任务（INDEX_REBUILD）执行，不在本管线内”；`DocumentImportTaskHandler.java:52-63`、`DocumentUpdateTaskHandler.java:49-63` 只执行管线并置 COMPLETED/切换版本；全仓库仅 `IndexRebuildTaskHandler` 消费 `TaskType.INDEX_REBUILD`，没有任何 Controller/Service/前端创建该任务；`verification-m4-04-report.md:2.4/3.2` 记录空库需手动向任务表插入 PENDING 行并重启才建立活动代际。
- **影响**：新导入或更新的文档在 COMPLETED 后仅能被关键词路检索；全新部署无法通过任何公开接口建立首个活动索引（鸡生蛋问题），与设计“任务完成即索引完成”语义不一致。
- **建议**：在导入/更新任务内为当前活动代际写入该版本向量，或新增全量索引重建 REST/前端入口并允许空库直接建立首代际；若视为设计演进，需同步回写设计文档与契约。

### F-02【中】`SearchHit.vectorScore` 未进入 REST/MCP 公开契约

- **实现证据**：`SearchHit.java:32-40` 含 `Double vectorScore`；E2E 报告记录了 `vectorScore=0.7508`。
- **契约证据**：`openapi.yaml:1256-1284` 的 `SearchHit` 未定义该字段；`doc/api/mcp-tools.md` 全文无 `vectorScore`；前端 `frontend/src/types/knowledge.ts:31-39` 的 `SearchHit` 类型也未同步。
- **影响**：按契约生成的客户端与前端类型都看不到该字段，契约驱动测试无法校验；M4-02 新增字段后文档与前端未同步。
- **建议**：将 `vectorScore` 写入 OpenAPI `SearchHit`、MCP 工具文档与前端类型，或改为不对外输出。

### F-03【中】`Citation.content` 为契约必填但实现未提供

- **契约依据**：`deployment-and-api-design.md` 9.7、`openapi.yaml:1363-1395` 将 `content`（被引用的内容）列为 `Citation.required`。
- **实现证据**：`RagCitation.java:23-31` 字段为 citationId/documentId/documentVersionId/chunkId/documentTitle/sourceLocator/titlePath/location，无 `content`；`KnowledgeControllerTest` 也未断言该字段。
- **影响**：REST 响应不满足契约必填字段；调用方无法从引用对象直接获得原文片段。
- **建议**：在 `CitationBuilder` 中从真实 Chunk 填充 `content`，或将契约改为可选并说明可通过检索接口按 chunkId 获取。

### F-04【中】Compose 硬编码数据库凭据

- **设计依据**：`deployment-and-api-design.md` 4.3 要求数据库敏感配置由宿主机环境变量注入，示例使用 `${PLV_RAG_DB_USERNAME:?...}` / `${PLV_RAG_DB_PASSWORD:?...}`。
- **实现证据**：`deploy/compose.yaml:16-19` 固定 `POSTGRES_USER: plv_rag`、`POSTGRES_PASSWORD: plv_rag`。
- **影响**：环境配置与设计不一致，生产环境存在弱口令与密钥管理风险。
- **建议**：改为环境变量引用，并在 `.env.example` 中保留非敏感示例。

### F-05【低】README 与开发计划状态不一致

- **证据**：`README.md:172-175` 仍写 M3/M4“未开始”、质量基线 77.8%；REST API 概览缺少 `/knowledge/context`、任务 retry/cancel、`/usage/stats`、MCP 等已完成能力；而 `development-plan.md` 记录 M3/M4 全部 completed。
- **影响**：使用者对当前能力与质量状态产生误判。
- **建议**：同步 README 的 Roadmap、接口清单与质量指标（并标注未达标项）。

### F-06【中】自动化测试依赖共享开发库，缺少干净库隔离

- **证据**：测试用例多使用 `@ActiveProfiles("dev")`（连接 `plv_rag` 共享库），`application-test.yml` 未被这些用例启用；首轮 `mvn test` 因库中残留 E2E 数据失败 3 个用例；开发计划以“排除 3 个存量环境失败类”方式记录。
- **影响**：CI/本地直接执行 `mvn test` 会因历史数据产生假阴性；测试结果不可复现。
- **建议**：让集成测试使用隔离库/事务回滚/Testcontainers，并在每个用例前清理活动代际、用量记录等状态；或显式启用 `application-test.yml` 并准备 schema。

### F-07【高】质量指标未达项目验收标准

- **验收依据**：`project-overview.md` 9.3、`system-design.md` 9：Recall@5 ≥85%、引用准确率 ≥90%。
- **实际结果**（`evaluation-m4-02-report.md:13-20`）：Recall@5 83.3%（15/18），引用准确率 38.7%（12/31，逐条）/70.6%（12/17，样本级）。
- **影响**：M4-01/M4-02 在计划中标记 completed，但“质量指标达到验收标准”未实质达成。
- **建议**：按报告建议引入 rerank/标题加权并统一引用口径后重跑评估；若调整验收口径，需走需求/设计变更并记录批准。

### 5.1 与 `source-code-review-report.md` 的交叉核对

初版测试报告仅覆盖了源码审查报告中的“索引闭环缺失”和 2 项契约字段。本次逐项核对后，补充情况如下：

| 源码审查报告项 | 初版测试报告覆盖 | 本次处理 |
|---|---|---|
| P0-1 导入/更新不生成向量且无重建入口 | F-01 部分覆盖 | 已扩充 F-01：补充“无任何公开 INDEX_REBUILD 入口/空库鸡生蛋问题” |
| P0-2 Docker 部署配置多处不可用 | 仅 F-04 覆盖数据库凭据硬编码 | 新增 F-08（含路径、healthcheck、Nginx 转发、上传大小、jar 构建 5 项） |
| P0-3 `application-dev.yml` 覆盖环境变量 | 未覆盖 | 新增 F-09（并核实：仅 DB URL 失效，storage path 环境变量可覆盖 profile 文件） |
| P1-1 文档/版本 FAILED 状态与 chunkCount 未回写 | 未覆盖 | 新增 F-10 |
| P1-2 vector/keyword 忽略 documentIds | 未覆盖 | 新增 F-11 |
| P1-3 流式忽略 includeCitations | 未覆盖 | 新增 F-12 |
| P1-4 引用/检索契约不一致 | F-02/F-03 覆盖 2 项 | F-02 扩充前端类型缺失；契约项已完整覆盖 |
| P1-5 评估能力无运行时入口 | 未覆盖 | 新增 F-13 |
| P1-6 标题路径跳级计算错误 | 未覆盖 | 新增 F-14 |
| P1-7 文档版本任务并发竞态 | 未覆盖 | 新增 F-15 |
| P1-8 前端缺少多项后端能力入口 | 未覆盖 | 新增 F-16 |
| P1-9 前端不识别 CANCELED 终态 | 未覆盖 | 新增 F-17 |
| P1-10 流式异常结束光标不复位 | 未覆盖 | 新增 F-18 |
| P1-11 Embedding 超时配置未生效 | 未覆盖 | 新增 F-19 |
| P1-12 流式 MDC 未恢复 | 未覆盖 | 新增 F-20 |
| P1-13 脱敏规则漏 JSON/引号形态 | 未覆盖 | 新增 F-21 |
| P1-14 幂等键未按操作隔离 / 更新重放版本号错误 | 未覆盖 | 新增 F-22 |
| P1-15 超长代码块/表格不切分 | 未覆盖 | 新增 F-23 |
| P1-16 索引代际历史无清理 | 未覆盖 | 新增 F-24（并修正审查报告中“失败向量不回滚”的表述） |
| P2-1~P2-7 次要问题 | 未覆盖 | 合并新增 F-25 |
| 已知未达标质量指标 | F-07 已覆盖 | 无需重复 |

初版测试报告另有两项源码审查报告未覆盖的问题，予以保留：F-05（README 状态滞后）、F-06（自动化测试依赖共享库）。

### 5.2 补充问题清单（F-08 ~ F-25）

#### F-08【高】Docker 部署链路多处不可用

- **证据**：
  - `deploy/compose.yaml:28,51-53,77` 的 `../../backend`、`../../data/*`、`../../frontend/dist` 相对 `deploy/` 目录解析后指向仓库外，应为 `../`。
  - `backend/Dockerfile:1` 使用 `eclipse-temurin:21-jre-alpine`，未安装 `curl`，但 `compose.yaml:54-58` 的 API healthcheck 使用 `curl -sf`；Web 依赖 `service_healthy`，API 将始终 unhealthy。
  - `deploy/nginx/templates/default.conf.template:22-23` 的 `location /api/ { proxy_pass http://plv-rag-api:8080/; }` 末尾斜杠剥离 `/api/` 前缀，后端收到 `/v1/...` 而 404。
  - 同文件 `:22-31` 未设置 `client_max_body_size`，Nginx 默认 1MB，与后端 50MB 上传上限不匹配。
  - `backend/Dockerfile:9` 要求预先 `mvn package` 生成 jar，干净检出直接 `docker compose up --build` 会失败。
- **影响**：按 README 流程无法完成 Docker 部署；M4-04 使用本机实例 + Vite 代理验证，未覆盖此链路。
- **建议**：修正 relative path；healthcheck 改用 `wget` 或镜像安装 curl；`proxy_pass` 去掉末尾斜杠或改指 `http://plv-rag-api:8080/api/`；增加 `client_max_body_size 55m;`；后端 Dockerfile 改为多阶段构建或文档中前置构建步骤。

#### F-09【高】dev profile 硬编码数据源，业务环境变量不生效

- **证据**：`application-dev.yml:4-6` 写死 `spring.datasource.url/username/password` 为 localhost；业务约定 `PLV_RAG_DB_URL` 绑定的是 `plv.rag.db.url`（`application.yml:75-78`），并不会覆盖 `spring.datasource.url`；`compose.dev.yaml:12-13` 启用 dev profile。
- **核实修正**：源码审查报告称 `PLV_RAG_STORAGE_PATH` 也完全失效；实际该变量绑定 `plv.rag.storage.path`，与 profile 文件同名，环境变量优先级更高，因此**可以覆盖**。真正失效的是 DB URL（属性名不同）。
- **影响**：dev 容器内后端固定连接容器自身 localhost:5432，无法访问 `plv-rag-postgres`，dev 容器部署启动失败。
- **建议**：将 profile 文件改为 `${PLV_RAG_DB_URL:jdbc:postgresql://localhost:5432/plv_rag}` 形式，或直接依赖 `spring.datasource.*` 的环境变量映射。

#### F-10【中】文档/版本失败状态与 chunkCount 永不回写

- **证据**：`DocumentStatus.FAILED`、`DocumentVersionStatus.FAILED` 在 `backend/src/main` 中无赋值点；`TaskExecutionService.handleFailure`（`:182-228`）只把任务置 FAILED；`DocumentVersion.chunkCount`（`DocumentVersion.java:89`）默认 0 且无 setter 调用。
- **影响**：解析失败重试耗尽后文档/版本仍停留 PROCESSING，前端持续显示“处理中”；版本详情的 chunk 数始终为 0。
- **建议**：任务失败时联动文档/版本状态，并在处理管线成功后回写 `chunkCount`。

#### F-11【中】`mode=vector/keyword` 忽略 `documentIds` 过滤

- **证据**：`KnowledgeController.search`（`:150-161`）仅 hybrid 分支传 `filter`，vector/keyword 分支丢弃；`RetrievalService.searchVector/searchKeyword` 无过滤参数。
- **影响**：契约 `KnowledgeSearchRequest.documentIds` 未限定仅 hybrid 生效，指定文档范围做纯向量/关键词检索会返回范围外数据。
- **建议**：为单路检索增加过滤参数并在 SQL 层施加 `document_id IN (...)` 条件。

#### F-12【中】SSE 问答忽略 `includeCitations=false`

- **证据**：同步 `RagService.answer`（`:120-122`）按 `includeCitations` 过滤；流式 `answerStream`（`:185-189`）无条件发出 `citation` 事件。
- **影响**：同一请求参数在同步/流式接口行为不一致，违反 9.7 契约。
- **建议**：流式分支同样应用 `includeCitations`，为 false 时发送空引用列表或不发 citation 事件（需与契约统一）。

#### F-13【中】评估能力没有运行时入口

- **证据**：`EvaluationRunService.requestRun()` 与 `EvaluationDatasetService.importSeedDataset()` 仅在测试/IT 中调用，全仓库无 Controller 暴露。
- **影响**：F9 效果评估只能通过 `mvn` + `PLV_RAG_REAL_INTEGRATION=true` 触发，产品运行态不可用。
- **建议**：新增评估任务 REST/前端入口，或明确定位为离线工具并在需求/计划中调整范围。

#### F-14【中】Markdown 标题路径在跳级/非 h1 起始时计算错误

- **证据**：`HeadingPathTracker.enter`（`:17-21`）用 `path.size() >= level` 出栈；`### A → #### B → ### C` 实际得到 `[A,B,C]`，期望 `[C]`。
- **影响**：`titlePath` 污染检索上下文与引用定位；M4-02 的 frontmatter 剥离也无法消除该结构性错误。
- **建议**：跟踪每个标题的 level 而非仅用列表长度，按“最后一个 level >= 当前 level”出栈。

#### F-15【中】文档版本任务存在并发竞态

- **证据**：任务表未绑定 `versionId`；`DocumentImportTaskHandler.java:58` 取最新版本，`DocumentUpdateTaskHandler.java:55` 取最高 PROCESSING 版本。
- **影响**：导入后立即更新（或并发更新）时，任务可能处理/激活错误版本，后续任务因找不到 PROCESSING 版本失败。
- **建议**：任务受理时写入目标 `versionId`，处理器按固定版本执行，并对同文档并发任务做状态守卫。

#### F-16【中】前端缺少多项已实现后端能力入口

- **证据**：`frontend/src/api/**` 无 `reindex`、`update`（`POST /documents/{id}`）、`retry`、`cancel`、`context` 调用；`frontend/src/types/knowledge.ts` 的 `RagCitation` 缺 `citationId`、`RagQueryResult` 缺 `usage`。
- **影响**：文档更新、单文档重建、任务重试/取消、`/knowledge/context` 调试在 UI 上不可用；引用与用量信息无法完整展示。
- **建议**：补齐前端 API、类型与页面交互。

#### F-17【中】前端任务轮询不识别 CANCELED 终态

- **证据**：`KnowledgeManage.vue:197-229` 的 `followTask` 仅处理 COMPLETED/FAILED，CANCELED 落入继续轮询分支，最多 200 次 × 3 秒 ≈ 10 分钟。
- **影响**：删除文档会取消其 PENDING 导入任务，前端上传轮询空转 10 分钟。
- **建议**：将 CANCELED 纳入终态并给出明确提示。

#### F-18【中】SSE 异常结束但收到流关闭时，消息光标不复位

- **证据**：`Chat.vue:112-135` 仅在 `onComplete`/`onError`/catch 中重置 `assistant.streaming`，`finally` 只重置全局 `streaming`。
- **影响**：服务端崩溃或代理截断导致未收到 `message_complete` 时，界面持续显示“▍”和“正在生成回答…”。
- **建议**：在 `finally` 中也复位单条消息的 streaming 状态，并标记异常结束。

#### F-19【中】Embedding 调用超时配置未生效

- **证据**：`EmbeddingConfiguration.java:56-69` 构建 `OpenAiEmbeddingOptions` 时未设置 `callTimeout`；`EmbeddingService.embedAll`（`:63-89`）仅做重试，没有超时控制；`plv.rag.embedding.call-timeout` 仅在 `ModelConfigController` 展示。
- **影响**：设计 F7/M1-19 要求的 Embedding 超时控制缺失，异常供应商可能长时间挂起索引任务（LLM 侧已配置 timeout）。
- **建议**：将 `callTimeout` 传入模型客户端或包装调用超时。

#### F-20【中】流式问答异步阶段 MDC 未恢复

- **证据**：`RagService.answerStream`（`:160,210-211`）在请求线程捕获快照，但仅在 `doFinally` 恢复；`Flux.defer` 与 `LlmService.streamChat` 订阅阶段未恢复。
- **影响**：流式阶段日志与 `LLM_STREAM` 用量记录的 `request_id` 可能为空，破坏一次请求的链路关联（F8/7.2）。
- **建议**：在 `Flux.defer` 开头恢复 MDC，并在每个异步信号边界维持/还原上下文。

#### F-21【中】敏感信息脱敏漏 JSON/引号形态

- **证据**：`SensitiveMasker.java:28-30` 的键值正则要求值不含引号，且遇 `&` 提前截断；`{"api_key":"abc123"}`、`api_key="abc123"` 不会匹配。
- **影响**：供应商异常中的凭证形态可能进入任务 `error_message` 与模型调用日志，存在密钥泄漏风险。
- **建议**：增加 JSON 字符串值、引号包裹值与 URL 查询参数形态的脱敏规则，并补充单测。

#### F-22【中】幂等键未按操作隔离，更新重放返回错误版本号

- **证据**：`IdempotencyService.findActive`（`:126-135`）只按 key 查询，`operation` 未参与查找/校验；`DocumentUpdateService.java:77-82` 重放时返回 `latestVersionNumberOf(documentId)` 而非首次请求创建的版本。
- **影响**：同一 key 跨接口使用会被误判为内容冲突；更新幂等重放期间若已产生新版本，会返回错误版本号。
- **建议**：按 `(operation, key)` 或命名空间化 key 存储；重放时返回幂等记录中保存的原始结果。

#### F-23【中】超长代码块/表格不切分

- **证据**：`ContentChunker.java:45-69` 仅对超长 PARAGRAPH 拆分，CODE_BLOCK/TABLE 整块 append。
- **影响**：单片段长度可远超 `maxChunkChars`，可能超出 Embedding 模型 token 上限并导致索引重建失败。
- **建议**：为代码块/表格增加结构化二次切分或显式超限保护。

#### F-24【中】索引代际历史无清理，失败代际状态未持久化

- **证据**：`IndexGenerationService.activate`（`:76-92`）将旧代际置 RETIRED 后无任何清理任务；全仓库无 RETIRED 向量/HNSW 索引删除逻辑。另 `IndexBuildService.rebuild`（`:84-98`）代际创建与向量写入同事务，失败回滚后 `markFailedQuietly` 因代际记录不存在而静默失败，FAILED 代际与错误信息不会持久化。
- **核实修正**：源码审查报告称“构建失败时已写入向量不回滚”不准确——事务会回滚向量；实际问题是失败代际记录也无法保留。
- **影响**：长期运行 RETIRED 数据与索引持续膨胀（设计 8.9 的清理流程未实现）；构建失败缺少可追溯的代际状态。
- **建议**：新增历史代际清理任务；将代际创建独立事务提交后再写向量，失败时可靠标记 FAILED。

#### F-25【低】P2 次要问题汇总

| 编号 | 位置 | 问题 |
|---|---|---|
| P2-1 | `GlobalExceptionHandler.java:54-70` | 未处理 `HttpMediaTypeNotSupportedException`，向 multipart 接口发 JSON 返回 500 而非 415 |
| P2-2 | `UsageStatsService.java:54` | `Duration.toDays()` 截断，366 天 23 小时仍可通过，超出 366 天上限语义 |
| P2-3 | `RateLimitFilter.java:100-118` | 仅豁免 health，Swagger/OpenAPI/actuator 消耗默认配额；`POST /api/v1/documents/{id}` 未计入上传维度 |
| P2-4 | `RequestIds.java:18-25` | 客户端 `X-Request-Id` 未校验长度/字符，可能导致 `request_id varchar(64)` 插入失败或日志注入 |
| P2-5 | `ModelConfigController.java:83-103` | 仅检查 apiKey，未检查 baseUrl/model，配置不全时返回 502 而非 400 |
| P2-6 | `.env.example` | 缺少 `PLV_RAG_LLM_CALL_TIMEOUT`、`PLV_RAG_EMBEDDING_CALL_TIMEOUT`、`PLV_RAG_RETRIEVAL_*`、`PLV_RAG_RAG_*`、`PLV_RAG_TASK_*`、`PLV_RAG_USAGE_*`、`PLV_RAG_AUTH_PERMIT_PATHS` 等已有键 |
| P2-7 | `MarkdownDocumentParser.java:220-224` | 存在未被调用的旧 `stripFrontMatter` 死代码，易与现行逻辑混淆 |

---

## 6. 未本次复现的验证项与限制

| 项目 | 状态 | 原因 |
|---|---|---|
| 真实 LLM/Embedding 全链路 E2E（37 场景） | 未复现 | 工作区无 `.env` 与真实 API Key；引用 `verification-m4-04-report.md` |
| 质量评估 21 样本重跑 | 未复现 | 需真实模型调用；引用 `evaluation-m4-02-report.md` |
| Docker Compose 三容器完整启动/浏览器走查 | 未复现 | 本次仅启动既有 PostgreSQL 容器进行数据库回归；引用 M4-04 报告 |
| OpenAPI Redocly lint | 未复现 | 本次聚焦代码-契约字段核对，未执行 lint 工具 |

---

## 7. 最终结论

1. **代码可运行性**：后端 356 个自动化用例在干净隔离库全部通过，前端类型检查与生产构建通过，项目具备可编译、可构建、可回归的工程状态。
2. **设计符合性**：架构分层、模块边界、数据模型、检索/RAG/任务/认证/限流/观测等主体实现与设计文档一致；MCP 直连应用服务、无 HTTP 回环、无外部工作流依赖也已由既有验证报告佐证。
3. **不符合/待确认项**：共 25 项（高 4 / 中 19 / 低 2）。高优先级为 F-01（索引闭环缺失）、F-07（质量指标未达标）、F-08（Docker 部署链路不可用）、F-09（dev 数据源环境变量失效）；中优先级覆盖状态机、过滤、SSE、并发、前端、超时、MDC、脱敏、幂等、切分与代际清理等。
4. **与源码审查报告的核对结果**：初版测试报告遗漏 18 组问题（对应源码审查报告 24 个条目，其中 7 个 P2 合并为 F-25），已通过本次补充纳入；其中 F-09 与 F-24 对源码审查报告的表述做了代码级修正，F-01/F-02 扩充了证据范围。
5. **建议处置顺序**：F-08/F-09（交付可用性）→ F-01（索引闭环）→ F-07（质量验收）→ F-10~F-24（功能/契约/可观测性）→ F-02~F-06/F-25。处理完成后按本报告第 3 章命令复测，并补充真实模型 E2E、评估集复跑与 Docker Compose 实测。

**测试报告状态：已完成；未对业务代码做任何修改。**

---

## 8. 修复闭环与最终状态（2026-12-19 补充）

> 本章由测试报告发布后的修复进展补充，第 1~7 章为测试当时的客观快照，保留原貌以便追溯。

本报告第 5 章列出的 25 项问题，以及后续第二轮复查发现的问题，均已完成修复并验证：

| 轮次 | 清单 | 范围 | 数量 | 状态 |
|---|---|---|---:|---|
| 第一轮 | `fix-checklist-2026-12-18.md` | F-01 ~ F-25 | 25 | 全部完成并关闭 |
| 第二轮 | `fix-checklist-2026-12-19.md` | R-01 ~ R-24（含补充 R-24） | 24 | 全部完成并关闭 |

**主要修复内容**：

- **交付可用性**：Docker 部署链路 5 处问题、dev profile 数据源环境变量失效、Compose 凭据注入。
- **索引闭环**：文档导入/更新任务写入当前活动代际向量、空库可建立首个活动代际、提供全量重建入口（F-01）。
- **契约一致性**：`SearchHit.vectorScore` 与 `Citation.content` 进入 REST/MCP 契约并同步前端类型（F-02/F-03）。
- **质量指标**：引用粒度收紧、拒答双层修复、frontmatter 剥离降噪、召回池调参（F-07）。
- **第二轮复查**：并发索引一致性、幂等作用域、更新元数据、检索过滤、事务边界、部署超时与前端细节（R-01~R-23），以及回答标注 `[n]` 与来源引用列表编号不一致（R-24）。

**验证结果**：

- 后端全量回归 **435 用例 0 失败**
- 前端类型检查与生产构建通过
- 两轮修复清单均无遗留待办项

**最终状态**：本报告发布时判定的「有条件通过、交付风险高」已随修复闭环解除。MVP 版本已于 2026-12-19 完成并交付，交付物包含后端服务、独立 Web 前端、REST API 与 MCP 接口及 Docker 部署资料；后续根据具体需求迭代增加功能。
