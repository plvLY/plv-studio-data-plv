---
stage: development
summary: 基于需求分析和方案设计文档整理 PLV RAG 项目的开发任务计划。S0～M4 共 50 项任务已全部完成，REST API 与 MCP 已实现；PLV DevFlow 尚未开发，本计划不包含与 DevFlow 的实质集成任务。
progressSource: true
progressPhases:
  - id: S0
    weight: 10
  - id: M1
    weight: 50
  - id: M2
    weight: 15
  - id: M3
    weight: 15
  - id: M4
    weight: 10
changes:
  - date: 2026-12-11
    note: |-
      初始版本，根据《项目概览》《系统总体架构设计》《系统详细设计》《系统部署与接口设计》整理开发任务。
      调整计划，PLV DevFlow 尚处于需求阶段未开发，移除 DevFlow 集成相关任务，M4 阶段改为质量完善与独立运行验证，REST API 与 MCP 仅保留预留集成接口能力。
      接入 PLV Studio 开发进度：增加状态列与阶段权重配置；源文件保持不变。
  - date: 2026-12-15
    note: |-
      完成 M2-01 前端项目初始化：前端技术栈确定为 Vue 3 + Naive UI + TypeScript + Vite 7，统一 HTTP 封装与主布局/路由骨架就绪，独立构建验证通过。
      完成 M2-02 知识管理页面：文档上传/分页列表/详情版本/删除与处理状态轮询；后端按《系统部署与接口设计》9.5 补齐 GET /api/v1/tasks/{id} 任务查询接口（M3-05 的最小子集）。
      完成 M2-03 智能问答页面：SSE 流式问答（Fetch Streaming）、来源引用展示、检索调试面板、多轮对话与拒答/错误提示；后端按《系统部署与接口设计》9.5-9.8 补齐知识服务最小子集（POST /api/v1/knowledge/query、/query/stream、/search），9.7 契约的 topK/includeCitations/usage 与 /knowledge/context、认证、限流留待 M3 完整实现。另发现 SSE 异步处理使用默认 SimpleAsyncTaskExecutor（Spring WARN），M3-04 须在 WebMvc 配置中设置专用 AsyncTaskExecutor。
      完成 M2-05 基础运行状态查看：后端按《系统部署与接口设计》9.5/7.1 补齐系统接口最小子集（GET /api/v1/health 区分基础应用健康（数据库 SELECT 1 探测）与模型配置可用状态（CONFIGURED/NOT_CONFIGURED，不做真实模型探测），GET /api/v1/system/info 返回应用/版本/Java/Profile/启动时间/运行时长/JVM 概况，不含密钥与敏感部署信息）；部署探针语义由已暴露的 /actuator/health 承担（数据库异常返回 503），状态页面每 30 秒自动刷新；pom 启用 spring-boot-maven-plugin build-info 以提供应用版本。
      完成 M2-04 模型配置页面：模型配置遵循设计经环境变量（PLV_RAG_*）提供，页面提供 LLM/Embedding 当前配置只读视图（供应商标识、API 地址、模型名称、密钥掩码、超时与重试）、真实调用连接测试及切换指引；后端新增 GET /api/v1/model-configs 与 POST /api/v1/model-configs/{llm|embedding}/connection-test（REST 不提供配置写入端点，切换 = 修改环境变量后重启，Embedding 切换后需重建索引代际），密钥不出接口（仅掩码），连接测试复用 Model 适配层并照常写入用量记录。
  - date: 2026-12-16
    note: |-
      完成 M3-03 文档管理 REST 接口：实现重建索引接口 POST /api/v1/documents/{id}/reindex（M3-01 契约先行项落地）——单文档活动版本在当前活动索引代际内分批重新生成并覆盖写入向量（按 (chunk_id, generation_id) 先删后写、批次事务原子、覆盖期间当前代际继续提供检索、不创建新代际），新增 DOCUMENT_REINDEX 任务类型与受理服务（删除中/已删除 404、仅 COMPLETED 可重建 409、向量维度与代际锁定维度不一致时确定性失败并指引全量重建）；Idempotency-Key 幂等（重放命中 200 返回原任务、内容不匹配 409），幂等哈希能力抽为通用 canonicalRequestHash；契约同步修正 reindex 描述（单文档语义、补 200 幂等命中响应、去除里程碑标注）；新增 API 集成测试 6 个与处理器单元测试 6 个，回归 84 用例全部通过。
      完成 M3-01 OpenAPI 契约：新增 doc/api/openapi.yaml（OpenAPI 3.0.3，15 路径 / 60 Schema / 12 公共错误响应），覆盖文档管理、知识服务（检索/问答/上下文/SSE 流式事件 Schema）、任务管理、系统接口与模型配置只读视图，统一响应包装、错误码全表、Bearer Token 安全声明、幂等头与分页参数组件化；契约为目标完整态——重建索引（M3-03）、问答 topK/includeCitations/usage 与 citationId、知识上下文（M3-04）、任务重试/取消与 CANCELED 状态（M3-05）为契约先行并在接口描述中标注实现里程碑，现有实现字段已逐项与 Java DTO 对照一致；引入 springdoc-openapi 3.3.0（Spring Boot 4 兼容线），Swagger UI 经 8081 验证实例实测可用（/v3/api-docs、/swagger-ui.html），Redocly lint 0 错误（唯一警告为 /health 恒 200 的设计语义）。
      完成 M3-02 REST API 控制层：新增 BearerTokenAuthFilter 对 /api/v1/* 强制 Bearer Token（紧随请求可观测性过滤器注册，X-Request-Id 贯穿认证拒绝响应），未提供认证信息（缺失头/非 Bearer 方式）返回 401 UNAUTHORIZED、Bearer 凭证不匹配或为空返回 401 INVALID_TOKEN（常量时间比较），错误响应复用统一 ApiResponse 结构；放行路径经 plv.rag.auth.permit-paths 可配置（默认 /api/v1/health、/v3/api-docs/**、/swagger-ui/**、/swagger-ui.html、/actuator/**、/mcp 匿名），PLV_RAG_API_TOKEN 未配置时认证禁用（本地开发/测试无需凭证）；Web 前端 Token 由代理层注入（vite dev 代理读取 frontend/.env.local 或环境变量 PLV_RAG_API_TOKEN 注入 Authorization，Nginx 配置迁移为 envsubst 模板并对未携带 Authorization 的请求注入系统 Token、外部集成与 MCP 客户端自带 Token 原样透传），浏览器不接触 Token；新增认证单元测试（9）与集成测试（5，webAppContextSetup 显式注册过滤器链），回归 api 包+配置+可观测性 70 用例通过；8081 双实例实测无 Token/错误 Token/正确 Token/健康检查/OpenAPI 文档/Swagger UI/actuator 七场景全部符合预期；另修复 start-dev.ps1 在 Windows PowerShell 5.1 下按 GBK 误读 UTF-8 无 BOM 的 .env 导致 PLV_RAG_API_TOKEN 解析失败的问题（Get-Content 显式 -Encoding UTF8）；springdoc 补充声明与契约一致的 bearerAuth 安全方案（Swagger UI 出现 Authorize 入口，健康检查以空 @SecurityRequirements 声明匿名对齐契约 security: []）。
      完成 M3-04 知识服务 REST 接口：问答契约字段补齐（topK 1-20 缺省 5、includeCitations 缺省 true 仅影响响应引用、RagUsage 模型用量透出 9.7 usage 字段、Citation 增加 citationId 取 chunkId 字符串形式可追溯）、新增知识上下文接口 POST /api/v1/knowledge/context（检索 + Token 预算组装：topK/maxTokens 参数约束与 MCP 一致、CJK 与 ASCII 混合估算、按得分顺序整条纳入至少保留 1 条、truncated 标记与片段明细溯源，M3-08 MCP 复用同一 KnowledgeContextService）、LlmService 增加 chatWithUsage 同步返回 Token 用量（chat 委托、观测记录不变）、WebMvc 配置受控异步执行器替代 SimpleAsyncTaskExecutor（Spring 7 configureAsyncSupport + 有界线程池 mvc-async-，M2-03 遗留启动 WARN 消除）；新增 KnowledgeContextServiceTest 单元测试 4 个、KnowledgeControllerTest 补充契约字段与 context 端点用例 6 个，回归全量（排除 3 个存量环境失败类）通过。
      完成 M3-05 任务管理 REST 接口：新增 POST /api/v1/tasks/{id}/retry（仅 FAILED 任务可重试，数据库原子 UPDATE 状态守卫防并发、重置自动重试计数、错误信息保留供追溯，支持 Idempotency-Key 幂等——幂等命中返回 200 与任务当前状态、新受理 202）、POST /api/v1/tasks/{id}/cancel（仅 PENDING 任务可取消 → CANCELED，执行中与终态 409）；TaskStatus 增加 CANCELED 状态（文档删除流程对未完成任务的取消同步迁移至该状态）；TaskActionService 统一重试/取消用例；契约同步（TaskType 补 DOCUMENT_REINDEX、去除 M3-05 里程碑标注、retry 补幂等命中 200 响应）；新增 TaskActionApiTest 7 用例（重试 202/幂等 200/非 FAILED 409/404、取消 202/CANCELED 透出/执行中 409/404），回归全量（排除 3 个存量环境失败类）通过。
      完成 M3-06 系统接口：GET /api/v1/health 与 GET /api/v1/system/info 已随 M2-05 实现并经逐字段与契约核对完全对齐（HealthStatus 四字段 UP/DOWN + CONFIGURED/NOT_CONFIGURED、SystemInfo 七字段 + JvmInfo 三字段），M3-02 补齐认证语义后验收达标——健康检查匿名访问（认证过滤器放行 + @SecurityRequirements 与契约 security:[] 一致）、系统信息需认证且不含密钥、连接串、存储路径与 Token 等敏感信息；SystemControllerTest 覆盖健康 UP/DOWN 分支与脱敏断言；8081 实测四场景（health 匿名 200 四字段正确、system/info 无 Token 401、带 Token 200 字段完整、响应体敏感信息扫描 clean）。
  - date: 2026-12-17
    note: |-
      完成 M3-07 MCP 服务：引入 spring-ai-starter-mcp-server-webmvc（Spring AI 2.1.0，MCP Java SDK 2.2.0，与 Boot 4.2/Framework 7.1 同线，mcp-json-jackson3 序列化与项目 Jackson 3 一致），`spring.ai.mcp.server.protocol=stateless` 无状态 Streamable HTTP 传输暴露 /mcp 端点（request-timeout 120s 覆盖 LLM 调用链路）；认证收敛——/mcp 从放行清单移除，与 REST 共用 BearerTokenAuthFilter 同一集成 Token 与 401 双码语义（10.2）；工具经 McpServerCustomizer 在服务器构建时注册（规避 SDK 中 SyncToolSpecification Bean 收集路径在 STATELESS 模式下因 immediateExecution 时序导致工具不生效的问题）；实现 10.3 初始工具集三个知识服务工具（knowledge_search/knowledge_query/knowledge_get_context，直接调用 RetrievalService/RagService/KnowledgeContextService，不经 HTTP 回环），输入 Schema 与 10.4 逐项对齐（query/question minLength=1、topK 1-20 缺省 5、maxTokens 100-12000 缺省 4000、includeCitations 缺省 true、documentIds UUID 数组仅 search 提供），结果同时输出 structuredContent 与可读 content 并保留引用来源（10.5），错误按 10.6 分层——SDK 参数 Schema 校验（-32602 语义）→ 工具入参 INVALID_REQUEST → 业务 ApiException 透传错误码 → 未知异常 INTERNAL_ERROR 脱敏，统一以 isError=true 的 MCP Tool Error 返回且不暴露堆栈；新增 McpToolSupport/McpKnowledgeTools/McpToolSchemas/McpToolsConfiguration 与测试 25 用例（工具适配 5、端点协议 10：initialize 协商/tools/list Schema 约束/tools/call structuredContent 与 Tool Error/notifications 202/GET 405/ping/未知工具协议错误、支撑 8、认证集成 3）；全量回归（排除 3 个存量环境失败类）通过。
      完成 M3-08 MCP 工具契约与错误码文档：新增 doc/api/mcp-tools.md（/mcp 端点 Streamable HTTP + STATELESS 协议行为（initialize 协商/notifications 202/GET 405/ping/未知工具协议错误）、Bearer Token 认证 401 双码、三个工具输入 Schema 逐字段对齐 McpToolSchemas（query/question minLength=1、topK 1-20 缺省 5、maxTokens 100-12000 缺省 4000、includeCitations 缺省 true、documentIds UUID 数组、additionalProperties=false）、输出 structuredContent Schema 对齐 McpKnowledgeTools payload（SearchHit/SourceLocator/Citation/Usage 逐字段；标注 MCP Citation 直接使用领域 RagCitation 不含 REST content 字段的差异、refused/grounded=!refused 语义、拒答 usage=null）、content 可读文本格式、10.6 四层错误分层与 [错误码] 安全说明 文本格式及层 2/3 参数校验错误消息清单、配置项与契约管理约束）与 doc/api/error-codes.md（16 错误码全表与 HTTP 状态（ACCESS_DENIED 预留、RATE_LIMITED M3-09 预留、SERVICE_UNAVAILABLE 罕用）、REST 统一错误响应结构（ApiResponse/ErrorResponse + 401 双码语义与常量时间比较）、MCP 错误返回形式（JSON-RPC 协议错误/Tool Error/HTTP 认证错误分层）、错误码触发场景对照（REST 接口维度基于 GlobalExceptionHandler 与 ApiException 实际抛点、MCP 工具维度透传清单）、安全脱敏要求与错误码管理约束）；两份文档与 ErrorCode 枚举、openapi.yaml ErrorCode 枚举及 M3-07 实现逐项核对一致。
      完成 M3-09 请求限流：RateLimitFilter（注册于请求可观测性过滤器之后、认证过滤器之前——限流先于认证生效，未认证请求同样计数，429 响应携带 X-Request-Id）+ SlidingWindowRateLimiter 内存滑动窗口计数（环形分桶、被拒请求不计数、Clock 可注入；不引入独立限流中间件，9.10）；三维度独立阈值——upload（POST /api/v1/documents，30）、model（/api/v1/knowledge/** 与 /mcp，120，知识服务均为模型调用链路）、default（其余 300），默认 60s 窗口经 PLV_RAG_RATE_LIMIT_* 可配与整体停用；健康检查 /api/v1/health 不限流（部署探针），Swagger/OpenAPI/actuator 不在作用路径；超限返回 429 + RATE_LIMITED 统一错误结构 + Retry-After 近似等待秒数；顺带修复全局异常处理未覆盖 MissingServletRequestPartException（无 file 字段的 multipart 请求误返 500）→ 400 INVALID_REQUEST；新增 SlidingWindowRateLimiterTest 单元测试 6 用例与集成测试 3 类 4 用例（RateLimitIntegrationTest 维度隔离、RateLimitDefaultDimensionTest 429+Retry-After、RateLimitAuthOrderIntegrationTest 限流先于认证）；契约同步——openapi.yaml 去除限流里程碑标注、error-codes.md v1.1.0（RATE_LIMITED 使用中 + 3.3 限流章节 + MCP HTTP 层 429）、mcp-tools.md 补 /mcp 限流语义与配置项、.env.example 补 PLV_RAG_RATE_LIMIT_*。
      完成 M4-01 评估集与质量验收基线：补齐评估指标实现——检索 P95（EvaluationSampleDetail.retrievalDurationMs 逐样本计时 + nearest-rank 95 百分位聚合）、解析成功率（预期来源文档 COMPLETED 占比，DocumentRepository.findByTitleInAndStatusNotIn）、逐样本引用摘要（citationSummaries，诊断依据）；新建可复现评估入口 EvaluationQualityIT + scripts/run-evaluation.ps1（语料导入 → bge-m3 索引重建 → 21 样本 FULL 评估 → metrics/details/config-snapshot 导出至 backend/target/evaluation/，PLV_RAG_REAL_INTEGRATION 门控）；修复 RealIntegrationIT 残留清理外键缺陷（先 UPDATE documents SET current_version_id = NULL 再删 document_versions，10/10 重跑通过）；产出 doc/evaluation-m4-01-report.md 基线报告（zhparser 分词、deepseek-v4.1-flash + bge-m3）：解析成功率 100% ✅、检索 P95 901ms ✅（贴线）、Recall@5 77.8%（14/18）❌、引用准确率 16.7%（15/90）❌、拒答正确率 0%（阈值 0.008 与 RRF 分数量级不匹配 + LLM 层未拒答）❌、一致性率 100%；根因分析：引用粒度=全部 Top-5 上下文（每回答 5 条引用仅 1-2 条来自预期章节）、4 个 Recall 未命中样本章节粒度错位；M4-02 优化方向已记录（引用粒度收紧 / 阈值相对化 / 切分与检索调参）。
  - date: 2026-12-18
    note: |-
      完成 M4-02 质量指标优化（四项机制，五轮评估迭代）：①引用粒度收紧——引用 = 回答 [n] 实际标注片段（CitationBuilder.filterByAnswerMarks 同步+流式，无标注降级 Top-5）+ 标注精简 Prompt，引用数 90→31、逐条准确率 16.7%→38.7%（样本级 70.6%）；②拒答机制修复——SearchHit 新增 vectorScore（向量路余弦相似度透传，阈值语义 0.008/RRF→0.35/余弦），LLM 层拒答 Prompt 强化 + 评估口径扩展（refused = 系统级 或 LLM 层 isLlmRefusalText，与 5.3 双层拒答对齐），拒答正确率 0%→100%（实测余弦相似度对"主题相关但事实不存在"无区分力：无依据样本 0.518~0.730 与正常样本 Top-1 0.569~0.733 完全重叠，LLM 层是主要拒答路径）；③frontmatter 剥离——MarkdownDocumentParser 剥离文档开头 YAML（无标题路径根切片与任何问题高度相似实测 0.8443，为检索噪音源），行号补偿保持可追溯，Recall@5 77.8%→83.3%；④召回池 vectorTopK/keywordTopK 20→30（Recall 不变，验证瓶颈在融合排序不在召回深度）；评估产线增强：EvaluationSampleDetail.retrievalScores（Top-5 逐条 rrfScore/vectorScore/path 诊断明细）；测试：RagServiceTest 4 新用例（标注过滤/降级/越界/纯关键词放行）、HybridSearchServiceTest vectorScore 断言、MarkdownDocumentParserTest 2 新用例（frontmatter 剥离+行号补偿、正文分隔线不受影响）、EvaluationRunServiceTest LLM 层拒答识别用例，全量回归通过；产出 doc/evaluation-m4-02-report.md：达标项 拒答 100% ✅、P95 183ms ✅、解析 100% ✅、一致性 100% ✅，未达标项 Recall@5 83.3%（差 1 样本）❌、引用准确率逐条 38.7%/样本级 70.6% ❌——剩余 gap 全部归因检索融合排序（3 个未命中样本预期章节均在语料但排不进 Top-5，语义相近章节竞争），M4-03 前置建议：rerank 重排序 / 标题加权 / 引用口径逐条 vs 样本级决策。
      完成 M4-03 调用观测与成本统计：新增统计端点 GET /api/v1/usage/stats（Bearer 认证），参数 start/end（ISO-8601，缺省 end=now、start=end-7 天，语义 [start,end)，范围上限 366 天，反转/越界 400 INVALID_REQUEST）与 groupBy（TOTAL 缺省/CALL_TYPE/MODEL/DAY，非法值 400）；ModelUsageRecordRepository 新增 4 个 native 聚合查询（接口投影 ModelUsageStatsRow，count(*) filter (where success) 区分成败、SUM(coalesce(cost_estimate,0)) 归零——0=单价未配置不可估算语义、round(avg(duration_ms)) 平均耗时，按日 to_char('YYYY-MM-DD') 升序）；响应 = summary 汇总 + groups 分组行（TOTAL 时 groups 为空数组）；契约同步 openapi.yaml（usage tag、/usage/stats 路径、UsageGroupBy/UsageStatsSummary/UsageStatsGroup/UsageStatsResponse 4 Schema，Redocly 通过）；前端新增「用量统计」页（快捷 1/7/30 天 + 分组下拉 + 汇总卡片 + 分组明细表，调用类型中文显示名、成本 0 显示「未配置单价」、进入自动加载、切换范围/分组自动重查）+ 路由 + 菜单 + api/types 分层；测试 12 用例（Service 单测 7：默认范围用闭区间断言规避 Instant.now() 时钟刻度 flake、范围反转拒绝、超 366 天拒绝、TOTAL 空分组、null 缺省 TOTAL、CALL_TYPE 映射、DAY 升序；API 集成 5：聚合/按日/默认范围/400×2——ModelUsageRecord @CreationTimestamp 会覆盖手动 created_at，造数改用 JdbcTemplate 原生 INSERT），全量回归（排除 3 个存量环境失败类）356 用例通过；8081 实例 + 5174 前端代理实测：7 场景（默认/三分组 200、反转与非法 groupBy 400、无 Token 401）全部符合预期，连接测试造数后四种分组聚合数字一致（分组求和=汇总），进程级注入单价（LLM 2/8、Embedding 0.5 每百万）后成本估算非零（0.000118+0.0000025=0.0001205，单价未配置时按设计记 NULL 不写 0 冒充），浏览器实测页面自动加载与切换分组自动刷新。
      完成 M4-04 独立运行验证：独立性四层核查——pom 依赖仅 Spring Boot/Spring AI/PostgreSQL/Flyway/PDFBox/CommonMark/springdoc 无任何工作流或 Agent Runtime 依赖，backend+frontend 源码 DevFlow/AgentRuntime 零引用（唯一命中为评估语料 JSON 测试问题文本），application.yml 外部依赖仅 PostgreSQL+LLM+Embedding 三类，MCP 工具直连 Application Services 不经 HTTP loopback；E2E 验证 37 场景（25+12 两阶段，8081 验证实例 + Docker PostgreSQL 17.12 + dashscope deepseek-v4.1-flash-1017 + siliconflow bge-m3）与 5 个前端页面浏览器走查全部符合预期——文档管理（上传→DOCUMENT_IMPORT COMPLETED→详情版本→重建索引→删除 404）、检索（vector vectorScore 0.7508、hybrid 命中标识、上下文 hitCount=4）、问答（同步引用 citationId + SSE 事件序列 message_start→retrieval_complete→content_delta×14→citation→message_complete）、模型配置（视图密钥脱敏 + 真实连接测试 3009ms）、认证 401 双码、MCP initialize/tools/list/三工具 isError=false、限流 429+Retry-After（model 维度 120/60s 实测第 112 请求触发）、用量统计 CALL_TYPE 分组；全新空库自举证据（Flyway 10 迁移自举、启动 22.7s 无外部工作流连接、任务启动恢复自动执行 INDEX_REBUILD 建立活动代际）；两个首轮失败均非产品缺陷（验证脚本 PowerShell $args 保留变量致 MCP arguments 序列化为数组，修正后通过；空库重建索引触发 M3-03 无活动代际确定性守卫并给出运维指引，全量重建后正路径通过）；AC-15/AC-16 达成，M4 阶段全部完成，产出 doc/verification-m4-04-report.md。
  - date: 2026-12-19
    note: |-
      完成全项目代码审查与两轮缺陷修复：第一轮 F-01~F-25 覆盖交付可用性、索引闭环、检索与引用质量、REST/MCP 契约、健壮性、前端补全及工程文档；第二轮 R-01~R-24 进一步修复数据一致性、索引并发、接口边界、部署与引用编号问题。最终 Recall@5 100%、引用准确率 100%、检索 P95 246ms、拒答准确率 100%、解析成功率 100%、回答一致性 100%，后端全量回归 435 用例 0 失败，前端生产构建通过，MVP 版本交付。
  - date: 2026-12-25
    note: |-
      完成交付后 Web 控制台体验升级：新增检索实验室、质量评估与任务中心，知识库接入全量索引重建；智能问答支持多会话持久化、Markdown 渲染与引用溯源，全局任务抽屉支持跨页面跟踪、失败重试和等待取消，并补充深色模式、服务健康常驻与用量趋势展示。本次为交付后的功能增强，不改变 S0～M4 已完成状态与 100% 开发进度；前端类型检查与生产构建通过。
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

- **PLV RAG**：S0、M1、M2、M3、M4 全部开发任务已完成并通过验收；2026-12-19 完成两轮全项目缺陷修复并交付 MVP，2026-12-25 完成交付后的 Web 控制台体验升级。
- **PLV DevFlow**：尚处于需求阶段，未开发，不作为本计划的集成目标。
- 本计划聚焦 PLV RAG 自身的独立运行能力，REST API 与 MCP 接口已实现，待 DevFlow 后续明确集成协议时再对接。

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
| M3-01 | 编写 OpenAPI 3.x 契约文件 `openapi.yaml`：文档管理、知识检索、RAG 问答、SSE 流式、任务管理、系统接口 | M1-02, M1-18, M1-20, M1-23 | P0 | completed | REST API 契约与 Java DTO 保持一致，Swagger UI 可用 |
| M3-02 | 实现 REST API 控制层：统一 `/api/v1` 前缀，Bearer Token 认证，统一请求/响应结构，错误码规范 | M3-01 | P0 | completed | 外部程序可通过标准接口调用知识能力，未认证返回 401 |
| M3-03 | 实现文档管理 REST 接口：上传、分页查询、详情、版本、重建索引、删除 | M3-02 | P0 | completed | 文档上传返回任务 ID，任务状态可查询 |
| M3-04 | 实现知识服务 REST 接口：检索、普通问答、知识上下文获取、SSE 流式问答 | M3-02 | P0 | completed | 检索返回真实来源，RAG 回答提供有效引用，SSE 支持正常结束和异常 |
| M3-05 | 实现任务管理 REST 接口：查询任务、重试失败任务、取消任务 | M3-02 | P0 | completed | 异步任务可查询进度、重试、取消 |
| M3-06 | 实现系统接口：健康检查、系统基本信息（不返回敏感信息） | M3-02 | P0 | completed | 健康检查可匿名访问，系统信息不暴露密钥 |
| M3-07 | 实现 MCP 服务：Streamable HTTP 传输，`/mcp` 端点，Bearer Token 认证，三个工具（knowledge_search/knowledge_query/knowledge_get_context） | M1-18, M1-20 | P1 | completed | MCP 工具直接调用 Application Services，不通过 HTTP loopback 调用 REST API，结果保留引用来源 |
| M3-08 | 编写 MCP 工具契约文档 `mcp-tools.md` 和错误码文档 `error-codes.md` | M3-07 | P1 | completed | MCP 工具输入输出 Schema 与实现一致 |
| M3-09 | 实现请求限流：内存滑动窗口计数（不引入独立限流中间件），文件上传独立阈值，超限返回 429 + RATE_LIMITED | M3-02 | P2 | completed | 超限请求返回 HTTP 429，上传接口独立限流生效 |

## 7. 阶段 M4：质量完善与独立运行验证

| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| M4-01 | 建立检索及问答评估集，完成质量验收：Recall@5 ≥85%、引用准确率 ≥90%、解析成功率 100%、检索 P95 ≤1s | M1-26, M1-27 | P1 | completed | 质量指标基于固定评估集、明确计算方法和可复现测试记录 |
| M4-02 | 优化检索和问答质量：调整检索参数、切分策略、模型参数 | M4-01 | P1 | completed | 质量指标达到验收标准 |
| M4-03 | 完善调用观测及成本统计：Token 用量统计、按时间范围查看统计数据 | M1-24, M1-25 | P2 | completed | 可查看模型调用成本统计 |
| M4-04 | 验证独立运行：不依赖任何外部工作流系统，知识服务完整独立运行，文档管理、检索、问答、模型配置等核心功能正常 | M3-02, M3-07 | P1 | completed | 知识服务独立运行正常，不依赖 DevFlow Workflow 或 Agent Runtime |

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
