---
stage: design
summary: 定义 PLV RAG 核心业务模块、模块依赖、文档处理与知识问答流程、任务执行机制以及数据模型设计。
changes:
  - date: 2026-12-09
    note: 整理核心模块、业务流程和任务机制，建立数据模型设计章节。
---

# PLV RAG 系统详细设计

## 1. 文档概述

### 1.1 编写目的

本文档定义 PLV RAG 核心模块的职责、内部组织方式、模块调用关系、业务流程、任务机制和数据模型，为后续编码实现提供详细设计依据。

### 1.2 设计范围

本文档覆盖：

- 核心业务模块及内部结构。
- 模块依赖与调用约束。
- 文档导入、更新和删除流程。
- 知识检索与 RAG 问答流程。
- 异步任务状态及异常处理。
- 文档版本与索引一致性。
- 数据模型与存储关系。
- 检索索引与 Embedding 模型管理。
- 质量评估与模型调用记录。

具体 REST API、MCP 工具 Schema、Docker 部署和环境配置由《系统部署与接口设计》定义。

## 2. 核心模块设计

### 2.1 模块职责

| 模块          | 主要输入           | 主要输出            | 主要职责           |
| ------------- | ------------------ | ------------------- | ------------------ |
| document      | 文件、文档元数据   | 文档及版本信息      | 文档生命周期管理   |
| processing    | 原始文件           | 标准化内容、Chunk   | 解析、清洗、切片   |
| indexing      | Chunk              | Embedding、索引记录 | 知识索引创建与维护 |
| retrieval     | 查询条件           | 候选知识片段        | 多路检索与融合     |
| rag           | 用户问题、检索结果 | 回答及引用          | RAG 问答流程       |
| citation      | 文档和 Chunk 来源  | 引用对象            | 引用定位与格式化   |
| model         | 模型请求           | 模型响应            | 模型供应商适配     |
| api           | REST 请求          | REST 响应           | REST API 协议适配  |
| integration   | MCP 请求           | MCP 工具结果        | MCP 及外部系统集成 |
| evaluation    | 评估样本、结果     | 评估指标            | 检索与问答质量评估 |
| observability | 调用事件           | 日志和统计          | 系统运行可观测性   |

模块职责说明：

1. Document 负责文档、文档版本及其生命周期，不直接承担文档内容解析。
2. Processing 负责文件解析、内容标准化、Chunk 切分及相关元数据生成。
3. Indexing 负责 Embedding 生成、索引写入、索引版本构建和切换。
4. Retrieval 负责向量检索、关键词检索、混合检索、结果融合及过滤。
5. RAG 负责问答流程编排、上下文构建、Prompt 组装和 LLM 调用。
6. Citation 负责根据真实检索结果构建可追溯的引用信息。
7. Model 统一封装 LLM 和 Embedding 服务供应商差异。
8. API 和 Integration 分别承担 REST 与 MCP 协议适配，不重复实现知识业务逻辑。
9. Evaluation 负责检索与问答质量评估。
10. Observability 负责运行状态、调用耗时、异常和模型使用情况的记录。

Evaluation 和 Observability 是系统内部支撑能力，不独立部署。

### 2.2 模块内部组织

采用单体应用中的业务包结构：

```text
plv.rag
├── document
│   ├── application
│   ├── domain
│   └── infrastructure
├── processing
│   ├── application
│   ├── domain
│   └── infrastructure
├── indexing
│   ├── application
│   ├── domain
│   └── infrastructure
├── retrieval
├── rag
├── citation
├── model
├── api
├── integration
├── evaluation
├── observability
└── shared
```

根据模块复杂度决定是否细分内部层次，不为了形式完整而创建没有实际职责的类和目录。

内部层次职责：

| 层次           | 职责                             |
| -------------- | -------------------------------- |
| Application    | 应用用例、业务流程编排、事务协调 |
| Domain         | 领域对象、业务规则、领域服务     |
| Infrastructure | 数据访问、文件存储、外部服务适配 |

模块内部可以根据实际复杂度采用不同的细分程度，不要求每个模块都建立完整的三层目录。

`shared` 只放置确实需要跨模块共享的基础类型和通用能力，不作为存放业务逻辑的公共区域。

### 2.3 模块依赖关系

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:580px;max-width:850px;margin:auto;font-family:inherit;text-align:center;">
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;">
      <div style="padding:12px;border:1px solid #3b82f6;border-radius:7px;">Web</div>
      <div style="padding:12px;border:1px solid #3b82f6;border-radius:7px;">REST API</div>
      <div style="padding:12px;border:1px solid #3b82f6;border-radius:7px;">MCP</div>
    </div>
    <div style="padding:9px;opacity:.65;">↓</div>
    <div style="padding:14px;border:2px solid #2563eb;border-radius:8px;"><strong>Application Services</strong><div style="font-size:12px;margin-top:4px;">统一业务用例入口</div></div>
    <div style="padding:9px;opacity:.65;">↓</div>
    <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;">
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Document</div>
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Processing</div>
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Indexing</div>
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Retrieval</div>
    </div>
    <div style="padding:9px;opacity:.65;">↕</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;">
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">RAG</div>
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Citation</div>
      <div style="padding:12px 4px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;font-size:13px;">Model</div>
    </div>
    <div style="padding:9px;opacity:.65;">↓</div>
    <div style="padding:13px;border:1px dashed var(--sl-color-gray-5,#94a3b8);border-radius:7px;">Infrastructure：数据库 · 文件存储 · 云端模型 API</div>
  </div>
</div>

依赖约束：

1. 外部入口不得直接操作数据库。
2. 业务模块不得依赖 Web 或 MCP 协议实现。
3. 模块间通过应用服务、接口或领域对象协作。
4. 数据访问由所属模块负责。
5. 模型 SDK 调用集中在 Model 适配层。
6. 不允许通过跨模块直接写表绕过业务规则。
7. Web、REST API、MCP 统一调用 Application Services。
8. MCP 直接调用应用服务，不通过 HTTP loopback 调用自身 REST API。
9. Application Services 负责业务用例编排，不代替领域模块执行其内部业务规则。

## 3. 文档生命周期设计

### 3.1 文档导入流程

流程采用异步处理方式，避免文件上传请求长时间等待解析和 Embedding。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:520px;max-width:700px;margin:auto;font-family:inherit;">
    <div style="padding:11px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">用户提交文档</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">文档校验、重复检测、保存原始文件</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">创建导入任务并返回任务 ID</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓ 异步执行</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:7px;">
      <div style="padding:11px 5px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;text-align:center;font-size:13px;">解析与清洗</div>
      <div style="padding:11px 5px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;text-align:center;font-size:13px;">Chunk 切分</div>
      <div style="padding:11px 5px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:6px;text-align:center;font-size:13px;">生成 Embedding</div>
    </div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid #16a34a;border-radius:7px;text-align:center;">保存 Chunk 和向量索引</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;background:rgba(22,163,74,.08);border:1px solid #16a34a;border-radius:7px;text-align:center;"><strong>更新文档状态：已完成</strong></div>
  </div>
</div>

处理步骤：

1. 接收文档及必要元数据。
2. 校验文件类型、大小和重复状态。
3. 保存原始文件。
4. 创建文档记录和导入任务。
5. 解析文档内容并清洗。
6. 按切片策略生成 Chunk。
7. 调用 Embedding API。
8. 保存 Chunk 和向量数据。
9. 确认当前索引代际的索引构建结果。
10. 更新文档及任务状态。

文档上传成功与知识索引完成是两个不同状态，不应混为一谈。

导入任务只有在文档处理和索引写入均成功后，才可以标记为完成。

### 3.2 文档更新流程

更新采用版本化策略：

1. 计算文件 Hash，判断内容是否变化。
2. 内容未变化时，不重复执行完整索引。
3. 内容变化时创建新的文档版本。
4. 新版本独立执行解析、切片和 Embedding。
5. 新版本索引全部成功后，切换当前活动版本。
6. 清理旧版本不再需要的索引数据。

<div style="width:100%;overflow-x:auto;padding:10px 0;">
  <div style="min-width:500px;max-width:680px;margin:auto;font-family:inherit;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div style="padding:13px;border:1px solid #16a34a;border-radius:8px;text-align:center;"><strong>旧版本 V1</strong><div style="font-size:12px;margin-top:5px;">持续提供检索</div></div>
      <div style="padding:13px;border:1px solid #3b82f6;border-radius:8px;text-align:center;"><strong>新版本 V2</strong><div style="font-size:12px;margin-top:5px;">解析、切片、索引</div></div>
    </div>
    <div style="text-align:center;padding:10px;opacity:.7;">V2 全部索引成功后切换</div>
    <div style="padding:13px;border:1px solid #16a34a;border-radius:8px;text-align:center;"><strong>V2 成为活动版本</strong><div style="font-size:12px;margin-top:5px;">V1 进入清理流程</div></div>
  </div>
</div>
若新版本处理失败，旧版本继续保持可检索状态。

文档版本切换必须满足：

- 新版本的 Chunk 和 Embedding 全部构建成功。
- 新版本属于当前有效的索引代际。
- 切换操作保证文档当前版本指针的一致性。
- 切换完成前，旧版本继续提供检索。
- 失败的新版本不能覆盖旧版本的可用状态。

文档版本与索引代际属于两个不同维度：

- 文档版本用于管理同一文档内容的历史变化。
- 索引代际用于管理整个知识索引使用的 Embedding 模型及索引配置。

二者不能混为同一个版本字段。

### 3.3 文档删除流程

1. 将文档标记为删除中。
2. 立即从正常检索范围排除。
3. 停止或取消相关未完成任务。
4. 异步清理文档版本、Chunk、向量和原始文件。
5. 清理失败时记录错误并允许重试。
6. 所有清理操作成功后，标记删除完成。

删除完成状态必须反映实际清理结果，不能仅凭软删除标志认定全部资源已清除。

删除过程中必须保证：

- 已进入删除状态的文档不再出现在正常知识检索结果中。
- 正在执行的索引任务不能重新激活已删除文档。
- 清理操作具备失败记录和重试能力。
- 数据库记录和原始文件的清理结果保持一致。

## 4. 知识检索设计

### 4.1 检索流程

采用混合检索：

- 向量检索：根据语义相似度获取候选 Chunk。
- 关键词检索：根据关键词匹配获取候选 Chunk。
- 融合排序：使用 Reciprocal Rank Fusion（RRF）融合多路结果。
- 结果处理：去重、过滤、排序并返回 Top K。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:520px;max-width:700px;margin:auto;font-family:inherit;">
    <div style="padding:12px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">用户查询</div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:13px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;"><strong>向量检索</strong><div style="font-size:12px;margin-top:5px;">Embedding 相似度</div></div>
      <div style="padding:13px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;"><strong>关键词检索</strong><div style="font-size:12px;margin-top:5px;">全文关键词匹配</div></div>
    </div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓</div>
    <div style="padding:12px;border:1px solid #2563eb;border-radius:7px;text-align:center;">RRF 融合排序</div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓</div>
    <div style="padding:12px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">去重 · 元数据过滤 · Top K</div>
    <div style="text-align:center;padding:7px;opacity:.65;">↓</div>
    <div style="padding:12px;border:1px solid #16a34a;border-radius:7px;text-align:center;">统一 Retrieval Result</div>
  </div>
</div>

### 4.2 初始检索参数

以下作为初始评估配置，最终通过测试数据集调整，不作为不可变业务规则。

| 参数 | 初始值 | 说明 |
|---|---:|---|
| Vector Top K | 20 | 向量检索候选数 |
| Keyword Top K | 20 | 关键词检索候选数 |
| RRF K | 60 | RRF 融合参数 |
| Final Top K | 5 | 最终返回片段数 |
| Score Threshold | 待评估 | 相关性阈值 |

检索参数应通过评估数据集验证，不应仅凭主观判断固定最终数值。

### 4.3 统一检索结果

检索结果应包含：

- documentId
- documentVersionId
- chunkId
- content
- titlePath
- score
- sourceLocator

调用方不应依赖底层向量数据库的原始返回结构。

检索结果必须关联实际活动文档版本和活动索引代际，避免返回已失效的文档版本或旧索引数据。

### 4.4 中文关键词检索

关键词检索优先使用 PostgreSQL 全文检索能力，不引入 Elasticsearch。

当前设计选择：

- 使用 PostgreSQL `tsvector` 存储文档片段的全文检索数据。
- 为全文检索字段建立 GIN 索引。
- 中文分词优先采用 zhparser。
- PostgreSQL 使用集成 pgvector 与 zhparser 的自建镜像。

中文分词方案需要在开发阶段验证：

1. PostgreSQL 与 zhparser 的版本兼容性。
2. Docker 镜像构建及扩展安装。
3. 数据库扩展创建。
4. 中文分词和关键词检索效果。
5. GIN 索引的实际检索效果。
6. 容器重建后扩展和数据持久性。

zhparser 是当前优先选择的技术方案，最终版本和兼容参数以开发阶段验证结果为准。

## 5. RAG 问答设计

### 5.1 问答流程

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:510px;max-width:680px;margin:auto;font-family:inherit;">
    <div style="padding:11px;border:1px solid #3b82f6;border-radius:7px;text-align:center;">用户问题</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">问题预处理与知识检索</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">相关性判断与上下文构建</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:11px;border:1px solid var(--sl-color-gray-5,#cbd5e1);border-radius:7px;text-align:center;">Prompt 构建 → 云端 LLM</div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:12px;border:1px solid #16a34a;border-radius:7px;text-align:center;">生成回答</div>
      <div style="padding:12px;border:1px solid #16a34a;border-radius:7px;text-align:center;">构建引用</div>
    </div>
    <div style="text-align:center;padding:6px;opacity:.65;">↓</div>
    <div style="padding:12px;border:1px solid #16a34a;border-radius:7px;text-align:center;">返回回答与来源引用</div>
  </div>
</div>

### 5.2 处理规则

1. 问题进入统一 RagApplicationService。
2. 调用 Retrieval 获取知识片段。
3. 判断是否存在足够相关的知识。
4. 按上下文预算组织 Chunk。
5. 构建 Prompt 并调用 LLM。
6. 根据实际检索结果构建引用。
7. 返回回答、引用及必要的调用信息。

RAG 问答流程统一由应用服务编排。Web、REST API 和 MCP 不分别实现问答流程。

### 5.3 无知识回答策略

当检索结果不足以支持回答时：

- 明确告知当前知识库缺少足够依据。
- 不允许将模型自身猜测包装成知识库结论。
- 不允许生成不存在的文档引用。
- 可以提示用户补充知识材料。

### 5.4 引用规则

引用必须来自真实检索结果，并能够定位到对应文档和 Chunk。

引用至少需要包含：

- documentId
- chunkId
- documentTitle
- sourceLocator

模型生成的引用标识不能直接作为可信引用，必须由系统根据实际检索结果校验和构建。

引用对象还应关联对应的 documentVersionId，确保引用内容与实际检索到的文档版本一致。

### 5.5 流式响应

Web 和 REST API 支持 SSE 流式问答。

- 回答内容逐步输出。
- 完成后返回引用信息。
- 流式过程中发生错误时，返回明确的错误事件。
- 流式响应与非流式响应复用相同问答业务流程。

具体 SSE 事件名称、事件数据结构和接口路径由《系统部署与接口设计》定义。

MCP 使用自身协议返回工具执行结果，不复用 REST SSE 事件协议。

## 6. 异步任务机制

### 6.1 任务执行方式

初期采用：

**PostgreSQL 任务表 + Spring 内部受控线程池**

不引入 RabbitMQ、Kafka 等独立消息队列。

任务记录持久化到数据库，应用启动时可以恢复符合条件的待处理任务。

任务领取需要通过数据库原子状态更新或锁机制避免重复执行。

任务执行由 Spring 内部线程池承载，线程池应进行容量和并发控制，避免大量文档处理任务占用过多系统资源。

任务执行机制需要支持：

- 任务状态持久化。
- 任务执行结果记录。
- 失败原因记录。
- 有限次数重试。
- 任务执行异常恢复。
- 重复任务提交控制。

### 6.2 任务状态

```
PENDING
   ↓
PROCESSING
   ├── COMPLETED
   └── FAILED
          ↓ 可重试
        PENDING
```

| 状态       | 含义     |
| ---------- | -------- |
| PENDING    | 等待执行 |
| PROCESSING | 正在执行 |
| COMPLETED  | 执行完成 |
| FAILED     | 执行失败 |

任务状态转换原则：

1. 新建任务进入 PENDING。
2. 被工作线程成功领取后进入 PROCESSING。
3. 任务成功执行后进入 COMPLETED。
4. 执行失败后进入 FAILED。
5. 满足重试条件时，FAILED 可以重新进入 PENDING。
6. 已完成的任务不能通过普通重试流程重新执行。

### 6.3 任务字段

初步需要记录：

- taskId
- taskType
- documentId
- status
- retryCount
- errorCode
- errorMessage
- createdAt
- startedAt
- completedAt

具体字段类型、约束、索引和表结构由本文件第 8 章数据模型设计确定。

### 6.4 异常处理

| 异常             | 处理原则                       |
| ---------------- | ------------------------------ |
| 文件格式不支持   | 直接失败，返回明确原因         |
| 文档解析失败     | 根据错误类型决定是否重试       |
| Embedding 超时   | 有限次数重试                   |
| 模型限流         | 退避重试                       |
| 数据库不可用     | 停止当前处理，等待恢复         |
| 向量写入部分失败 | 不切换活动版本，清理不完整数据 |
| LLM 调用失败     | 返回明确错误，不生成虚假回答   |
| 引用缺失         | 记录异常，不构造虚假引用       |

重试必须限制次数，并区分可重试错误和不可重试错误。

任务重试需要具备幂等控制，避免重复写入 Chunk、Embedding 或重复创建索引记录。

## 7. 数据一致性设计

### 7.1 核心数据关系

```
Document
  └── DocumentVersion
        └── Chunk
              └── Embedding
                    └── Index Generation
```

设计约束：

1. 一个 Document 可以存在多个版本。
2. 一个版本可以包含多个 Chunk。
3. 每个 Chunk 必须能够追溯所属文档和版本。
4. Embedding 必须能够追溯对应 Chunk 和索引代际。
5. 只有完整索引成功的版本才能成为活动版本。
6. 检索仅返回活动文档版本和活动索引代际中的有效 Chunk。
7. 删除文档需要清理其全部版本和关联索引。
8. 同一 Chunk 在一个索引代际中只能对应一个 Embedding。
9. 当前活动索引代际中，一个 Chunk 只使用一个活动 Embedding。

### 7.2 版本切换原则

文档更新采用新旧版本并存机制：

- 新版本索引完成前，旧版本继续提供检索。
- 新版本全部成功后，原子切换活动版本。
- 切换后旧版本进入清理流程。
- 新版本失败时，不影响旧版本检索。

文档版本切换和索引代际切换分别管理：

| 维度     | 管理对象                              | 切换条件                 |
| -------- | ------------------------------------- | ------------------------ |
| 文档版本 | 单个文档的内容版本                    | 新版本完整处理及索引成功 |
| 索引代际 | 整个知识库的 Embedding 模型及索引配置 | 新代际索引完整构建成功   |

两种切换均不能破坏当前可用检索能力。

### 7.3 索引代际一致性

为支持 Embedding 模型切换和完整索引重建，系统采用索引代际机制。

每个索引代际代表一套确定的 Embedding 模型及索引配置。

索引代际状态：

| 状态     | 含义                       |
| -------- | -------------------------- |
| BUILDING | 正在构建新索引             |
| READY    | 新索引已完整构建，可以切换 |
| ACTIVE   | 当前活动索引代际           |
| FAILED   | 索引构建失败               |
| RETIRED  | 已被替代的历史索引代际     |

索引切换流程：

1. 创建新的索引代际，状态为 BUILDING。
2. 使用目标 Embedding 模型完整生成新代际索引。
3. 完成所有应纳入索引的 Chunk 构建。
4. 确认新代际完整可用，将其标记为 READY。
5. 通过数据库事务切换活动索引配置指针。
6. 新代际成为 ACTIVE，旧代际进入 RETIRED。
7. 按清理策略处理旧代际数据。

在新索引代际构建期间，旧代际继续提供检索服务。

新代际构建失败时，不切换活动指针，旧代际继续工作。

索引代际切换必须避免新旧模型生成的向量混合检索。

### 7.4 删除与清理一致性

文档删除采用逻辑删除与物理清理分离的方式。

- 删除操作首先更新文档状态，使其立即退出正常检索范围。
- 后台任务负责清理文档版本、Chunk、Embedding 及原始文件。
- 清理失败时保留必要状态和错误信息，以支持重试。
- 只有全部清理操作成功后，才标记删除完成。

索引代际清理不能误删当前 ACTIVE 代际数据。

## 8. 数据模型设计

### 8.1 核心实体

系统确定需要以下核心数据表：

| 数据表                      | 职责                       | 设计状态 |
| --------------------------- | -------------------------- | -------- |
| documents                   | 文档主记录及当前版本关联   | 已确定   |
| document_versions           | 文档版本记录               | 已确定   |
| document_chunks             | 文档知识片段及全文检索数据 | 已确定   |
| knowledge_embeddings        | Chunk 向量及索引代际关联   | 已确定   |
| knowledge_tasks             | 异步任务及执行状态         | 已确定   |
| evaluation_datasets         | 质量评估数据集             | 已确定   |
| evaluation_results          | 检索与问答评估结果         | 已确定   |
| model_usage_records         | 模型调用量及成本记录       | 已确定   |
| knowledge_index_generations | 知识索引代际管理           | 已确定   |
| knowledge_index_config      | 当前活动索引配置及代际指针 | 已确定   |

其中前八张表承担主要业务数据存储，后两张表用于管理索引代际及活动索引配置。

### 8.2 核心数据关系

```
documents
   │
   ├── document_versions
   │       │
   │       └── document_chunks
   │                 │
   │                 └── knowledge_embeddings
   │                           │
   │                           └── knowledge_index_generations
   │
   └── current_version_id

knowledge_index_config
   └── active_generation_id

knowledge_tasks
evaluation_datasets
   └── evaluation_results

model_usage_records
```

核心实体关系说明：

| 关系                                 | 说明                                          |
| ------------------------------------ | --------------------------------------------- |
| Document → DocumentVersion           | 一个文档可以拥有多个历史版本                  |
| Document → CurrentVersion            | 文档主记录指向当前活动版本                    |
| DocumentVersion → Chunk              | 一个文档版本包含多个知识片段                  |
| Chunk → Embedding                    | 一个 Chunk 在一个索引代际中对应一个 Embedding |
| IndexGeneration → Embedding          | 一个索引代际管理一批 Embedding                |
| IndexConfig → IndexGeneration        | 活动配置指向当前使用的索引代际                |
| EvaluationDataset → EvaluationResult | 一个评估数据集可以产生多条评估结果            |

### 8.3 文档与版本模型

#### documents

文档主表，负责文档基本信息和当前活动版本关联。

主要职责：

- 管理文档基本元数据。
- 记录文档处理状态。
- 关联当前活动文档版本。
- 支持文档软删除及清理状态管理。

`current_version_id` 指向当前活动版本。

不额外维护 `is_active` 字段，避免使用两个字段重复表达同一活动状态。

#### document_versions

文档版本表，负责保存每次文档内容变化产生的版本记录。

主要职责：

- 记录文档版本。
- 保存文件 Hash 和版本相关元数据。
- 关联原始文件。
- 管理版本处理和索引状态。
- 支持版本切换及历史版本清理。

新版本构建成功之前，不能修改 `documents.current_version_id`。

### 8.4 Chunk 与 Embedding 模型

#### document_chunks

文档知识片段表，保存文档解析和切片后的知识内容。

主要职责：

- 保存 Chunk 文本内容。
- 关联文档及文档版本。
- 保存标题路径和来源定位信息。
- 保存关键词全文检索字段。
- 支持后续引用定位。

增加 `search_vector` 字段，使用 PostgreSQL `TSVECTOR` 类型保存全文检索数据，并建立 GIN 索引。

#### knowledge_embeddings

Embedding 向量表，负责保存 Chunk 对应的向量数据。

主要约束：

1. 使用 `generation_id` 关联索引代际。
2. 建立 `(chunk_id, generation_id)` 唯一约束。
3. 同一 Chunk 在同一个索引代际中不能存在重复 Embedding。
4. 向量必须能够追溯所使用的模型。
5. 只有当前活动索引代际中的向量参与正常检索。

向量维度取决于实际使用的 Embedding 模型，不提前固定为某个维度。

### 8.5 索引代际模型

#### knowledge_index_generations

负责记录每次索引构建的代际信息。

主要职责：

- 标识索引代际。
- 记录 Embedding 模型及相关配置。
- 记录索引构建状态。
- 管理新旧索引代际之间的切换。
- 支持失败记录和历史代际清理。

状态包括：

- BUILDING
- READY
- ACTIVE
- FAILED
- RETIRED

#### knowledge_index_config

负责保存当前活动索引配置及活动代际指针。

主要职责：

- 记录当前活动索引代际。
- 为检索服务提供统一的活动索引配置。
- 支持索引代际切换。
- 避免模型切换期间新旧向量混合检索。

模型切换采用完整重建方式：

1. 创建新索引代际。
2. 使用新模型完整生成索引。
3. 完成后通过事务切换活动配置指针。
4. 新代际开始提供检索。
5. 旧代际进入历史清理流程。

当前采用单一默认 Embedding 模型，不支持多个模型同时作为活动检索模型。

### 8.6 任务、评估及用量模型

#### knowledge_tasks

异步任务表，保存文档导入、更新、删除、索引重建等任务的执行状态。

主要记录：

- 任务 ID 和类型。
- 关联文档。
- 执行状态。
- 重试次数。
- 错误信息。
- 创建、开始和完成时间。

任务执行使用 PostgreSQL 持久化任务记录和 Spring 内部受控线程池，不引入独立消息队列。

#### evaluation_datasets

质量评估数据集，保存用于检索和问答质量评估的测试样本。

#### evaluation_results

评估结果表，保存评估任务执行结果和相关指标。

Evaluation 与 Observability 分开管理：

- Evaluation 关注知识检索及回答质量。
- Observability 关注系统运行状态、调用耗时和异常。

#### model_usage_records

模型调用记录表，保存模型使用情况。

主要用于统计：

- 模型供应商和模型标识。
- 调用类型。
- Token 使用量。
- 调用耗时。
- 调用结果。
- 成本统计所需数据。

不得在模型调用记录中保存 API Key 等敏感凭证。

### 8.7 Embedding 与索引策略

当前采用以下策略：

| 设计项             | 决策          | 说明                                          |
| ------------------ | ------------- | --------------------------------------------- |
| Embedding 模型     | Single        | 单一默认模型                                  |
| 模型切换           | 完整重建      | 不混合不同模型生成的向量                      |
| Chunk 与 Embedding | Single        | 一个 Chunk 在一个索引代际中对应一个 Embedding |
| 索引切换           | Generation    | 通过索引代际管理新旧索引                      |
| 活动索引           | Single Active | 同一时间只有一个活动索引代际                  |

模型切换时允许新旧索引代际在构建期间短暂共存，但正常检索只使用当前活动代际。

向量字段维度必须在实际确定 Embedding 模型后再明确，不提前写死 `VECTOR(n)`。

向量索引优先评估 HNSW，最终索引参数及性能表现通过实际测试确定。

### 8.8 数据库索引与迁移

数据库采用 PostgreSQL + pgvector。

索引规划：

| 数据类型   | 索引方案       | 目的                       |
| ---------- | -------------- | -------------------------- |
| 关系数据   | B-tree         | 主键、外键、状态和常用过滤 |
| 向量数据   | HNSW（待验证） | 向量相似度检索             |
| 中文关键词 | GIN            | 全文检索                   |
| 业务唯一性 | UNIQUE         | 防止重复记录和重复索引     |

数据库结构变更使用 Flyway 管理迁移版本。

涉及 PostgreSQL 扩展的初始化和迁移，需要与 Docker 数据库镜像保持一致。

开发阶段重点验证：

1. pgvector 与 PostgreSQL 版本兼容性。
2. zhparser 安装及中文分词效果。
3. HNSW 索引创建与检索性能。
4. GIN 全文检索效果。
5. 索引代际切换期间的检索一致性。
6. 数据库容器重建后的扩展和数据持久性。

### 8.9 数据保留与清理

数据保留策略遵循产品需求中的生命周期约束：

- 原始文档及必要业务数据由系统持久化管理。
- 已删除文档的关联索引和文件需要完成清理。
- 历史索引代际在确认不再使用后进入清理流程。
- 评估结果及模型使用记录按各自用途管理。

具体数据保留期限、备份和恢复方式由部署设计及产品需求共同约束。

## 9. 性能与质量设计目标

| 指标               | 目标 |
| ------------------ | ---- |
| Recall@5           | ≥85% |
| 引用准确率         | ≥90% |
| 支持格式解析成功率 | 100% |
| 检索 P95           | ≤1s  |

完整问答响应时间应单独统计，区分检索耗时、Embedding 耗时和 LLM 生成耗时。

上述指标属于验收目标，不代表当前已完成测试。

质量评估应使用固定评估数据集，避免仅依赖少量人工问题判断检索效果。

## 10. 业务调用方式

### 10.1 同步与异步边界

| 业务     | 执行方式                 |
| -------- | ------------------------ |
| 文档导入 | 异步                     |
| 文档更新 | 异步                     |
| 文档删除 | 异步                     |
| 知识检索 | 同步                     |
| RAG 问答 | 同步 / 流式              |
| 模型调用 | 在业务请求链路中等待结果 |
| 质量评估 | 异步                     |
| 索引重建 | 异步                     |

文档处理、索引重建等耗时操作采用任务机制，调用方通过任务 ID 查询执行状态。

检索和问答采用同步请求；流式问答通过 SSE 返回增量内容。

### 10.2 统一应用服务

所有入口共用相同的应用服务：

- 文档管理服务。
- 知识检索服务。
- RAG 问答服务。
- 任务查询服务。

REST API 和 MCP 只负责协议适配，不复制业务流程。

Web 通过 REST API 访问后端应用服务；REST API 与 MCP 分别通过各自适配层直接调用统一 Application Services。

MCP 不通过 HTTP loopback 调用系统自身 REST API。

## 11. 待完成设计

S1 阶段设计任务已经完成。本节保留后续实现过程中需要验证的技术事项，不再将已完成的设计任务标记为待开展。

| 事项                  | 验证内容                                 | 状态       |
| --------------------- | ---------------------------------------- | ---------- |
| PostgreSQL + pgvector | 数据库镜像、扩展及向量检索兼容性         | 待开发验证 |
| zhparser              | 安装、中文分词及关键词检索效果           | 待开发验证 |
| HNSW                  | 索引创建、参数和检索性能                 | 待开发验证 |
| 索引代际切换          | 新旧索引并存、活动指针切换及检索一致性   | 待开发验证 |
| 文档版本切换          | 新版本构建失败时旧版本继续可检索         | 待开发验证 |
| 异步任务              | 任务持久化、重复领取控制、失败重试和恢复 | 待开发验证 |
| RAG 质量              | Recall@5、引用准确率及无知识拒答         | 待测试验证 |

具体接口契约和部署实现由配套文档定义：

- REST API、MCP、SSE 和错误码：见《系统部署与接口设计》。
- Docker Compose、环境配置、持久化和备份恢复：见《系统部署与接口设计》。