---
stage: design
summary: 定义 PLV RAG 的产品技术定位、总体架构、技术选型、核心模块边界及外部系统集成关系。
changes:
  - date: 2026-12-09
    note: 建立系统总体架构设计，明确模块化单体、多入口和统一 Knowledge Core 的架构方向。
---

# PLV RAG 系统总体架构设计

## 1. 文档概述

### 1.1 编写目的

本文档定义 PLV RAG 的整体技术架构，明确系统定位、架构模式、技术选型、核心模块边界及外部系统集成方式，为后续详细设计、开发实现和部署提供统一依据。

### 1.2 产品定位

PLV RAG 是一套面向个人软件研发场景的智能知识服务系统。

系统以知识文档为基础，通过文档处理、知识索引、混合检索和 RAG 问答，为用户及外部应用提供可追溯的知识查询能力。

系统具有两个使用方向：

1. **独立使用**：通过 Web 界面管理知识文档、检索知识和进行智能问答。
2. **系统集成**：通过 REST API 和 MCP 向 PLV DevFlow 等外部系统提供统一知识服务。

PLV RAG 是独立运行的知识服务组件，不依赖 PLV DevFlow 才能使用。

### 1.3 设计原则

| 原则 | 说明 |
|---|---|
| 独立运行 | 系统具备完整的知识管理、检索和问答能力 |
| 模块化单体 | 初期采用单体部署，通过业务模块划分控制复杂度 |
| 统一核心 | Web、REST API、MCP 共用 Knowledge Core |
| 职责清晰 | 知识处理与研发工作流执行相互独立 |
| 可追溯 | 检索结果和问答内容能够关联原始文档及知识片段 |
| 可扩展 | 模型供应商、外部调用入口和业务模块具备扩展空间 |
| 证据驱动 | 检索和回答以实际知识内容为依据，不伪造引用 |

## 2. 系统总体架构

### 2.1 架构模式

采用：

**模块化单体 + Web / REST API / MCP 多入口 + 统一 Knowledge Core**

系统初期使用一个 Spring Boot 后端应用，内部按业务领域组织模块，不拆分独立微服务。

后端采用单一 Maven 项目，通过业务包划分控制模块边界。Java 基础包名统一使用 `plv.rag`。

Web、REST API 和 MCP 作为不同的访问入口，统一调用后端 Application Services，不重复实现业务逻辑。

Application Services 负责业务用例编排、事务管理和模块协作；Knowledge Core 提供文档管理、处理、索引、检索和问答等核心知识能力。

不同访问入口只承担协议适配和请求响应处理，不直接承载核心知识业务逻辑。

### 2.2 总体架构图

<div style="width:100%;overflow-x:auto;padding:16px 0;">   <div style="min-width:620px;max-width:900px;margin:auto;font-family:inherit;color:var(--sl-color-text,#334155);">     <div style="padding:14px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:10px;text-align:center;background:var(--sl-color-gray-6,#f8fafc);">       <strong>访问方</strong>       <div style="font-size:13px;opacity:.75;margin-top:5px;">个人用户 · PLV DevFlow · 外部应用</div>     </div>     <div style="text-align:center;padding:8px;opacity:.6;">↓</div>     <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;">       <div style="padding:14px;border:1px solid #3b82f6;border-radius:8px;text-align:center;">         <strong>Web</strong>         <div style="font-size:12px;margin-top:5px;">知识管理与问答</div>       </div>       <div style="padding:14px;border:1px solid #3b82f6;border-radius:8px;text-align:center;">         <strong>REST API</strong>         <div style="font-size:12px;margin-top:5px;">标准 HTTP 接口</div>       </div>       <div style="padding:14px;border:1px solid #3b82f6;border-radius:8px;text-align:center;">         <strong>MCP</strong>         <div style="font-size:12px;margin-top:5px;">工具调用协议</div>       </div>     </div>     <div style="text-align:center;padding:8px;opacity:.6;">↓ 统一调用</div>     <div style="padding:14px;border:1px solid #2563eb;border-radius:10px;text-align:center;background:var(--sl-color-gray-6,#f8fafc);">       <strong>Application Services</strong>       <div style="font-size:12px;opacity:.75;margin-top:5px;">统一用例入口 · 业务编排 · 事务管理 · 模块协作</div>     </div>     <div style="text-align:center;padding:8px;opacity:.6;">↓</div>     <div style="padding:16px;border:2px solid #2563eb;border-radius:10px;text-align:center;">       <strong style="font-size:17px;">Knowledge Core</strong>       <div style="display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin-top:12px;">         <div style="padding:9px 4px;background:var(--sl-color-gray-6,#f1f5f9);border-radius:5px;font-size:12px;">Document</div>         <div style="padding:9px 4px;background:var(--sl-color-gray-6,#f1f5f9);border-radius:5px;font-size:12px;">Processing</div>         <div style="padding:9px 4px;background:var(--sl-color-gray-6,#f1f5f9);border-radius:5px;font-size:12px;">Indexing</div>         <div style="padding:9px 4px;background:var(--sl-color-gray-6,#f1f5f9);border-radius:5px;font-size:12px;">Retrieval</div>         <div style="padding:9px 4px;background:var(--sl-color-gray-6,#f1f5f9);border-radius:5px;font-size:12px;">RAG</div>       </div>       <div style="font-size:12px;opacity:.7;margin-top:10px;">领域能力 · 引用构建 · 模型适配 · 质量与可观测性支撑</div>     </div>     <div style="text-align:center;padding:8px;opacity:.6;">↓</div>     <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">       <div style="padding:14px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:8px;text-align:center;">         <strong>PostgreSQL + pgvector</strong>         <div style="font-size:12px;margin-top:5px;">业务数据 · 文档片段 · 向量索引 · 任务</div>       </div>       <div style="padding:14px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:8px;text-align:center;">         <strong>文件存储</strong>         <div style="font-size:12px;margin-top:5px;">原始文档 · 文件资源</div>       </div>     </div>     <div style="text-align:center;padding:8px;opacity:.6;">↕ 模型调用</div>     <div style="padding:14px;border:1px dashed #d97706;border-radius:8px;text-align:center;">       <strong>外部云端模型服务</strong>       <div style="font-size:12px;margin-top:5px;">LLM API · Embedding API</div>     </div>   </div> </div>


### 2.3 架构说明

| 架构层 | 组成 | 职责 |
|---|---|---|
| 访问层 | Web、REST API、MCP | 接收不同调用方的请求，完成协议适配 |
| 应用层 | Application Services | 编排业务用例、事务和模块协作 |
| 核心领域层 | Knowledge Core | 提供文档、处理、索引、检索和问答能力 |
| 基础设施层 | PostgreSQL、文件存储、模型适配器 | 数据持久化及外部服务访问 |
| 外部服务层 | LLM、Embedding API | 提供模型推理和向量生成能力 |

架构层之间遵循明确的职责边界：

1. 访问层不直接操作数据库或调用领域内部实现。
2. 应用层统一组织业务流程，协调各领域模块。
3. 核心领域层不依赖具体的 Web、REST API 或 MCP 协议。
4. 基础设施层通过适配接口为核心业务提供数据和外部服务能力。
5. 外部模型服务通过 Model 模块接入，不直接暴露供应商 SDK。

## 3. 技术选型

### 3.1 后端技术

| 技术 | 选型 | 用途 |
|---|---|---|
| 开发语言 | Java | 后端主要开发语言 |
| 应用框架 | Spring Boot | 应用运行与依赖管理 |
| RAG 框架 | Spring AI | 模型调用、Embedding、向量检索集成 |
| 数据访问 | Spring Data JDBC / JDBC 等 | 数据访问实现，最终以详细设计确定 |
| 构建工具 | Maven | 项目构建和依赖管理 |

LangChain4j 可作为技术比较对象，但不作为当前生产主框架。

后端初期采用单一 Spring Boot 应用和单一 Maven 项目，不提前拆分为多个 Maven 子模块或微服务。模块边界通过包结构、应用服务和领域接口进行管理。

### 3.2 前端技术

前端采用独立 Web 应用，通过 REST API 与后端交互。

具体前端框架和 UI 技术栈在前端实施设计中确定，不影响 Knowledge Core 的业务架构。

### 3.3 数据与存储

| 技术 | 用途 |
|---|---|
| PostgreSQL | 关系型业务数据存储 |
| pgvector | 文档片段向量存储与相似度检索 |
| 文件系统 / Docker 持久化卷 | 原始文档和文件资源存储 |

初期不引入独立向量数据库。

### 3.4 模型服务

系统仅调用外部云端模型 API：

- LLM：用于知识问答和回答生成。
- Embedding：用于文档片段和查询向量生成。

模型供应商、具体模型和接口参数通过配置适配，不将供应商 SDK 直接暴露给业务领域模块。

不部署本地 LLM 或 Embedding 模型。

PLV RAG 自身负责知识处理过程中的 Embedding 调用，以及 RAG 问答过程中的 LLM 调用。模型供应商的接入与切换由 Model 模块负责。

PLV RAG 不承担 PLV DevFlow 的 Agent 模型编排职责，避免两个系统形成职责重叠的中央模型路由体系。

## 4. 核心模块划分

系统按照业务领域组织模块。

| 模块 | 核心职责 |
|---|---|
| document | 文档导入、更新、删除、版本管理 |
| processing | 文档解析、内容清洗、切片、元数据提取 |
| indexing | Embedding 生成、索引创建与更新 |
| retrieval | 向量检索、关键词检索、混合检索与排序 |
| rag | 上下文构建、Prompt 组装、模型生成 |
| citation | 引用来源管理、引用结果构建 |
| model | LLM 与 Embedding 供应商适配 |
| api | REST API 协议适配 |
| integration | MCP 及外部系统集成 |
| evaluation | 检索与问答质量评估 |
| observability | 调用日志、耗时、错误和使用量统计 |

上述模块属于逻辑边界，不代表需要分别部署。

### 4.1 模块内部结构

模块内部根据实际复杂度组织 Application、Domain 和 Infrastructure：

- Application：应用用例及业务流程编排。
- Domain：领域对象、规则和领域服务。
- Infrastructure：数据库、文件系统和外部服务适配。

不强制每个小模块都建立空置的三层目录。

后端统一使用 `plv.rag` 作为 Java 基础包名，按照业务领域划分子包，例如：

```
plv.rag
├── document
├── processing
├── indexing
├── retrieval
├── rag
├── model
├── api
├── integration
└── shared
```

上述结构用于明确业务归属和模块边界。具体类、接口和子包可根据实际实现复杂度进一步细化，不要求提前创建没有实际职责的空目录。

### 4.2 模块依赖原则

1. 访问入口调用 Application Services。
2. 模块之间通过明确的应用服务或接口协作。
3. 禁止通过直接访问其他模块的数据表实现业务耦合。
4. Model 模块屏蔽供应商差异。
5. Citation 负责引用数据构建，RAG 负责问答流程编排。
6. Evaluation 和 Observability 作为支撑能力，不独立部署。
7. REST API 与 MCP 只负责协议适配，不重复实现知识业务逻辑。
8. MCP 直接调用 Application Services，不通过 HTTP 回环调用系统自身的 REST API。
9. 核心领域模块不依赖外部访问协议，避免协议变化影响知识业务能力。

## 5. 外部系统集成

### 5.1 PLV DevFlow

PLV DevFlow 通过 REST API 或 MCP 使用 PLV RAG。

双方职责边界：

| 系统 | 职责 |
|---|---|
| PLV RAG | 文档处理、知识管理、索引、检索、RAG、引用 |
| PLV DevFlow | 工作流编排、Agent 生命周期、研发任务执行、测试与交付 |

PLV RAG 不承担研发工作流执行、代码修改、构建部署和交付证据管理。

两个系统保持独立运行。PLV DevFlow 可以调用 PLV RAG 的知识检索和问答能力，但 PLV RAG 不依赖 DevFlow 的工作流引擎、Agent Runtime 或 Evidence Store。

### 5.2 集成原则

- PLV RAG 独立运行，不依赖 DevFlow。
- 外部调用统一进入 Knowledge Core。
- REST API 和 MCP 复用同一应用服务。
- 不通过 MCP 再调用自身 REST API 形成内部 HTTP 回环。
- 接口协议和数据契约独立于内部领域模型。
- PLV RAG 管理自身的 Embedding 和 RAG LLM 调用，PLV DevFlow 管理 Agent 模型编排。
- 双方可以约定统一的模型接入规范，但不建立职责重叠的中央模型路由。
- PLV DevFlow 的执行日志不会自动全部导入 PLV RAG；只有经过筛选、审查并适合长期复用的工程经验，才考虑沉淀为知识。
- 外部系统只能通过公开接口访问知识服务，不直接访问 PLV RAG 的内部数据库、文件存储或领域模块。

## 6. 非目标与范围边界

当前版本不建设以下能力：

- 多用户注册和多租户系统。
- 通用 RBAC 权限平台。
- 通用 Agent 平台。
- 研发工作流引擎。
- 代码自动修改、提交、构建和部署。
- 独立消息队列体系。
- 本地 LLM 或 Embedding 推理服务。
- 面向外部客户的商业化 SaaS 平台。

上述范围边界用于控制 PLV RAG 的产品复杂度。后续新增能力应首先判断是否属于知识服务职责，避免与 PLV DevFlow 的研发执行能力产生重叠。

## 7. 架构演进原则

初期优先保证模块边界、业务闭环和可维护性，不提前进行微服务化。

只有在出现明确的性能、资源隔离、独立扩缩容或团队协作需求时，才评估拆分服务。

新增模型供应商、调用协议或存储实现时，优先通过适配层扩展，避免修改核心业务流程。

新增业务模块时，应明确其职责、所属领域、依赖关系和对外接口，避免模块之间形成循环依赖。

系统扩展应优先保持 Knowledge Core 的统一性。无论后续增加 Web 功能、REST 接口或 MCP 工具，都应复用已有应用服务和领域能力。

## 8. 后续设计衔接

本文件定义整体架构，不重复描述具体表结构、接口字段和业务流程细节。

以下内容由配套文档继续定义：

- 模块内部设计、业务流程和数据模型：见《系统详细设计》。
- Docker 部署、环境配置、REST API 和 MCP：见《系统部署与接口设计》。
