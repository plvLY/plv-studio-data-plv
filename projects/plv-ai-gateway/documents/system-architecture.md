---
stage: design
summary: 定义 PLV AI Gateway 的系统定位、总体架构、技术边界、核心模块、非功能性需求及外部系统集成方式。
changes:
  - date: 2026-12-13
    note: 建立系统总体架构设计，明确模块化单体、统一模型调用入口及 Provider Adapter 架构。
  - date: 2026-12-13
    note: 统一采用 HTML Inline CSS 表达架构图、业务流程及系统调用关系。
  - date: 2026-12-14
    note: 补充 Usage 写入时序、非功能性需求、演进量化阈值；澄清同步链路措辞；标注架构图中的示例占位。
  - date: 2026-12-16
    note: 补充适配器可选扩展能力（目录发现、额度查询）与 apiclient/audit 包边界，与详细设计及开发计划修订对齐。
---
# PLV AI Gateway 系统总体架构设计

## 1. 文档概述

### 1.1 编写目的

本文档定义 PLV AI Gateway 的整体技术架构，明确系统定位、架构模式、技术选型、核心模块边界及外部系统集成方式。

为后续系统详细设计、接口设计、数据库设计、开发实现和部署提供统一依据。

### 1.2 系统定位

PLV AI Gateway 是一套面向个人软件研发场景的云端 AI 模型接入与资源管理服务。

系统通过统一 API 接入不同模型供应商，集中管理 Provider、账户、API Key、模型目录及免费使用政策，并提供模型调用、使用量统计和额度跟踪能力。

系统具有两个主要使用方向：

- **独立管理**：通过 Web 管理界面维护供应商、账户、凭证、模型及免费政策，查看模型调用和使用情况。
- **系统集成**：通过统一 REST API 为 PLV RAG、PLV DevFlow 等项目提供云端模型调用能力。

PLV AI Gateway 是独立运行的模型服务组件，不依赖 PLV RAG 或 PLV DevFlow 才能使用。

### 1.3 设计原则

| 原则 | 说明 |
|---|---|
| 独立运行 | Gateway 具备独立部署、运行和管理能力 |
| 模块化单体 | 初期采用单体部署，通过业务模块划分控制复杂度 |
| 统一接口 | 不同调用方通过统一 API 使用模型能力 |
| 适配器隔离 | 通过 Provider Adapter 屏蔽供应商 API 差异 |
| 资源集中管理 | 统一管理供应商、账户、凭证和模型资源 |
| 数据可追溯 | 模型信息、免费政策和额度数据保留来源及可信状态 |
| 安全优先 | 保护供应商 API Key，控制调用方访问权限 |
| 渐进建设 | 优先完成真实可用的模型调用闭环，再逐步扩展管理能力 |

## 2. 系统总体架构

### 2.1 架构模式

采用：

**模块化单体 + Web 管理入口 + 统一 REST API + Provider Adapter**

系统初期使用一个 Spring Boot 后端应用，内部按照业务领域组织模块，不提前拆分微服务。

系统包含三个主要组成部分：

- **Admin Console**：提供供应商、账户、凭证、模型和使用情况的管理能力。
- **API Gateway**：提供统一模型调用接口，处理认证、模型解析、路由和响应。
- **Gateway Core**：负责模型资源管理、调用编排、供应商适配、使用量统计等核心业务。

所有访问入口统一调用 Application Services，不重复实现业务逻辑。

不同模型供应商通过 Provider Adapter 接入，不允许供应商 SDK 和 API 差异直接渗透到调用方或核心业务模块。

### 2.2 总体架构图

> 说明：图中的 Provider A / B / C 为抽象占位示例，实际接入供应商以开发计划确认的选型为准（首个供应商为 OpenRouter，第二供应商为 Groq）。

系统整体采用分层架构，外部调用方通过统一 API 接入，管理人员通过管理界面维护模型资源。

<div style="width:100%;overflow-x:auto;padding:16px 0;">
  <div style="min-width:620px;max-width:900px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="text-align:center;font-size:12px;font-weight:700;letter-spacing:2px;color:#64748b;margin-bottom:10px;">EXTERNAL CLIENTS</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;">
      <div style="padding:15px 8px;text-align:center;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
        <div style="font-weight:700;">PLV RAG</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">知识服务</div>
      </div>
      <div style="padding:15px 8px;text-align:center;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
        <div style="font-weight:700;">PLV DevFlow</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Agent / Workflow</div>
      </div>
      <div style="padding:15px 8px;text-align:center;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
        <div style="font-weight:700;">Other Projects</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">其他接入项目</div>
      </div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:20px;">↓</div>
    <div style="border:1px solid #94a3b8;border-radius:9px;padding:12px;background:#f8fafc;">
      <div style="font-size:11px;font-weight:700;letter-spacing:1px;color:#64748b;margin-bottom:9px;">ACCESS LAYER · 访问接入层</div>
      <div style="display:grid;grid-template-columns:2fr 1fr;gap:10px;">
        <div style="padding:13px;text-align:center;background:#fff;border:1px solid #cbd5e1;border-radius:6px;">
          <div style="font-weight:700;">Model API</div>
          <div style="font-size:11px;color:#64748b;margin-top:4px;">OpenAI Compatible · Chat · Embedding · SSE</div>
        </div>
        <div style="padding:13px;text-align:center;background:#fff;border:1px solid #cbd5e1;border-radius:6px;">
          <div style="font-weight:700;">Admin API</div>
          <div style="font-size:11px;color:#64748b;margin-top:4px;">管理接口</div>
        </div>
      </div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:20px;">↓</div>
    <div style="border:1px solid #60a5fa;border-radius:9px;padding:12px;background:#eff6ff;">
      <div style="font-size:11px;font-weight:700;letter-spacing:1px;color:#1d4ed8;margin-bottom:9px;">APPLICATION LAYER · 应用服务层</div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;">
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;font-weight:600;">认证与授权</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;font-weight:600;">请求校验</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;font-weight:600;">业务编排</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;font-weight:600;">模型路由</div>
      </div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:20px;">↓</div>
    <div style="border:1px solid #6ee7b7;border-radius:9px;padding:12px;background:#ecfdf5;">
      <div style="font-size:11px;font-weight:700;letter-spacing:1px;color:#047857;margin-bottom:9px;">DOMAIN LAYER · 核心领域层</div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;">
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Provider / Account</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Credential</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Model Catalog</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Free Plan</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Model Router</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Discovery</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Usage Tracker</div>
        <div style="padding:11px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Quota Tracker</div>
      </div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:20px;">↓</div>
    <div style="border:1px solid #c4b5fd;border-radius:9px;padding:12px;background:#f5f3ff;">
      <div style="font-size:11px;font-weight:700;letter-spacing:1px;color:#6d28d9;margin-bottom:9px;">INFRASTRUCTURE LAYER · 基础设施层</div>
      <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:8px;">
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Provider Adapter</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">HTTP Client</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Database</div>
        <div style="padding:12px 5px;text-align:center;background:#fff;border-radius:6px;font-size:12px;">Scheduler</div>
      </div>
    </div>
    <div style="text-align:center;padding:9px;color:#64748b;font-size:20px;">↓</div>
    <div style="font-size:11px;font-weight:700;letter-spacing:2px;color:#64748b;text-align:center;margin-bottom:9px;">EXTERNAL MODEL PROVIDERS</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;">
      <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#fff;font-weight:600;">Provider A</div>
      <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#fff;font-weight:600;">Provider B</div>
      <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#fff;font-weight:600;">Provider C</div>
    </div>
    <div style="font-size:11px;color:#64748b;text-align:center;margin-top:9px;">Cloud Chat API · Embedding API · Other Model APIs</div>
  </div>
</div>

管理界面与管理 API 交互，管理 API 与模型调用 API 共用应用服务层和核心领域能力，但分别执行各自的认证与权限规则。

### 2.3 模型目录与免费政策同步流程

模型发现与模型调用是两条独立业务链路。

模型目录同步负责发现、整理和更新模型信息；模型调用负责处理实时请求。同步任务异常不得影响已经配置完成的模型调用。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:560px;max-width:760px;margin:0 auto;font-family:Arial,sans-serif;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div style="padding:14px;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;text-align:center;">
        <div style="font-weight:700;color:#1d4ed8;">官方模型 API</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">模型列表 / 能力信息</div>
      </div>
      <div style="padding:14px;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;text-align:center;">
        <div style="font-weight:700;color:#1d4ed8;">官方文档 / 人工维护</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">免费政策 / 限制信息</div>
      </div>
    </div>
    <div style="text-align:center;color:#64748b;font-size:20px;padding:7px;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:8px;background:#f5f3ff;">
      <div style="font-weight:700;">Model Discovery</div>
      <div style="font-size:11px;color:#64748b;margin-top:5px;">发现 · 校验 · 来源记录 · 同步状态</div>
    </div>
    <div style="text-align:center;color:#64748b;font-size:20px;padding:7px;">↓</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div style="padding:14px;text-align:center;border:1px solid #6ee7b7;border-radius:8px;background:#ecfdf5;">
        <div style="font-weight:700;color:#047857;">Model Catalog</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">模型标识 / 能力 / 状态</div>
      </div>
      <div style="padding:14px;text-align:center;border:1px solid #6ee7b7;border-radius:8px;background:#ecfdf5;">
        <div style="font-weight:700;color:#047857;">Free Plan Manager</div>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">免费状态 / 额度 / 限制</div>
      </div>
    </div>
    <div style="text-align:center;color:#64748b;font-size:20px;padding:7px;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:8px;background:#f8fafc;">
      <div style="font-weight:700;">PostgreSQL</div>
      <div style="font-size:11px;color:#64748b;margin-top:5px;">模型目录 · 政策信息 · 同步记录</div>
    </div>
    <div style="margin-top:12px;padding:10px;border-left:3px solid #16a34a;background:#f0fdf4;color:#166534;font-size:12px;">
      同步失败时保留上一次成功数据，并记录失败状态；不阻断正常模型调用。
    </div>
  </div>
</div>

## 3. 架构分层说明

| 架构层 | 组成 | 核心职责 |
|---|---|---|
| 访问层 | REST API、Admin Web | 接收外部请求、协议适配和响应处理 |
| 应用层 | Application Services | 组织业务用例、调用流程和模块协作 |
| 核心领域层 | Provider、Model、Account、Usage 等 | 管理模型资源和核心业务规则 |
| 基础设施层 | Adapter、Database、HTTP Client | 提供数据持久化和外部服务访问能力 |
| 外部服务层 | 模型供应商 API | 提供 Chat、Embedding 等模型能力 |

各层遵循以下原则：

1. 访问层不直接操作数据库或调用供应商 API。
2. 应用层统一组织业务流程，不承载供应商特有实现。
3. 核心领域层不依赖具体 Web 框架和供应商 SDK。
4. 基础设施层通过适配接口提供外部服务能力。
5. 模型供应商的认证、请求格式和响应格式由 Provider Adapter 负责转换。
6. 模型目录同步与模型调用相互独立，不能因同步任务异常阻断正常调用。

## 4. 核心业务流程

### 4.1 统一模型调用流程

外部项目使用逻辑模型标识发起请求，Gateway 完成认证、模型解析、账户凭证选择、供应商调用和使用量记录。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:580px;max-width:760px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:13px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;">
      <strong>外部项目请求</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">Model API · Chat / Embedding</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
      <strong>API Gateway</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">认证 · 请求校验 · 参数规范化</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">
      <strong>Model Router</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">逻辑模型解析 · 实际模型映射 · 路由策略</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
      <strong>Account / Credential Manager</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">选择可用账户 · 获取凭证 · 检查状态</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #c4b5fd;border-radius:7px;background:#f5f3ff;">
      <strong>Provider Adapter</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">认证转换 · 请求转换 · 响应转换 · 流式转发</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
      <strong>外部模型供应商</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">真实模型推理</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:13px;text-align:center;border:1px solid #93c5fd;border-radius:7px;background:#eff6ff;">
      <strong>统一响应</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">标准 JSON 响应或 SSE 流式响应</div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:12px;">
      <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong style="font-size:13px;">Usage Tracker</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">调用记录 · Token · 状态 · 耗时</div>
      </div>
      <div style="padding:12px;text-align:center;border:1px solid #6ee7b7;border-radius:7px;background:#ecfdf5;">
        <strong style="font-size:13px;">Quota Tracker</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">额度数据 · 使用情况 · 快照</div>
      </div>
    </div>
  </div>
</div>

流程说明：

1. 调用方携带 Gateway 访问凭证及逻辑模型标识发起请求。
2. API Gateway 验证调用方身份并校验请求参数。
3. Model Router 根据逻辑模型配置解析实际供应商和模型。
4. Account Manager 与 Credential Manager 提供可用账户及凭证。
5. Provider Adapter 转换请求格式并调用供应商 API。
6. 将供应商响应转换为统一响应格式，必要时转发 SSE 数据流。
7. Usage Tracker 记录调用状态、耗时和可获取的 Token 数据。
8. Quota Tracker 根据可获得的数据更新额度信息。

调用记录应覆盖成功、失败、超时和客户端中断等情况。流式请求需要在调用结束或异常终止后收敛为一条最终调用记录，而不是为每个 SSE 事件生成独立调用记录。

**Usage 写入时序与响应返回解耦**：

- **非流式请求**：在向调用方返回响应之后异步写入 Usage Record；写入失败不改变已返回给调用方的响应，但记录错误日志与告警指标。
- **流式请求**：在流结束、客户端断开、超时或上游异常收敛后异步写入一条最终 Usage Record。
- **失败请求**：上游失败、认证失败、路由不可用等未产生供应商调用的场景，同样写入 Usage Record（`status` 标记对应错误码），但不阻塞响应返回路径。
- **不依赖数据库写入完成再返回响应**，避免数据库抖动影响调用方体验；同时也不因 Usage 写入失败而回滚已发生的供应商调用。

### 4.2 模型路由流程

MVP 采用显式配置的模型映射和可控账户选择，不引入复杂智能调度。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:540px;max-width:680px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:12px;text-align:center;background:#eff6ff;border:1px solid #93c5fd;border-radius:7px;">
      <strong>请求中的逻辑模型</strong>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;background:#f5f3ff;border:1px solid #c4b5fd;border-radius:7px;">
      <strong>读取模型路由配置</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">查找实际 Provider 和 Model</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:7px;">
      <strong>选择账户与凭证</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">检查启用状态及适用限制</div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;background:#f8fafc;border:1px solid #cbd5e1;border-radius:7px;">
      <strong>执行供应商调用</strong>
    </div>
    <div style="margin-top:12px;padding:10px;border-left:3px solid #d97706;background:#fffbeb;color:#92400e;font-size:12px;">
      路由不可用时按明确的失败策略处理，不默认跨账户轮换以规避供应商限制。
    </div>
  </div>
</div>

### 4.3 使用量与额度跟踪流程

调用统计与供应商额度查询具有不同的数据来源和可信程度。

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:540px;max-width:720px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="padding:12px;text-align:center;background:#eff6ff;border:1px solid #93c5fd;border-radius:7px;">
      <strong>模型调用结束 / 异常终止</strong>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;">
      <div style="padding:12px;text-align:center;background:#ecfdf5;border:1px solid #6ee7b7;border-radius:7px;">
        <strong>Usage Tracker</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">调用结果 · Token · 耗时</div>
      </div>
      <div style="padding:12px;text-align:center;background:#f5f3ff;border:1px solid #c4b5fd;border-radius:7px;">
        <strong>Quota Tracker</strong>
        <div style="font-size:11px;color:#64748b;margin-top:4px;">供应商额度 · 额度快照</div>
      </div>
    </div>
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:10px;">
      <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
        <strong style="font-size:12px;">调用数据来源</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">官方返回 / Gateway 估算 / 未知</div>
      </div>
      <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
        <strong style="font-size:12px;">额度数据来源</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">官方查询 / 人工维护 / 未知</div>
      </div>
    </div>
    <div style="text-align:center;padding:5px;color:#64748b;">↓</div>
    <div style="padding:12px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;">
      <strong>持久化与管理展示</strong>
      <div style="font-size:11px;color:#64748b;margin-top:4px;">Usage Records · Quota Snapshots</div>
    </div>
  </div>
</div>

设计要求：

- Token 数据优先采用供应商返回值。
- 供应商未返回 Token 时，可以根据实际情况估算，但必须标记数据来源。
- 供应商不支持额度查询时，不伪造剩余额度。
- 额度数据需要记录获取时间和来源。
- Usage 与 Quota 分开管理，不能将调用量直接等同于供应商真实额度消耗。

## 5. 技术选型

### 5.1 后端技术

| 技术 | 选型 | 用途 |
|---|---|---|
| 开发语言 | Java 21 | 后端主要开发语言 |
| 应用框架 | Spring Boot 4.2.0 | 应用运行、依赖管理和 Web 服务 |
| Web 框架 | Spring MVC | REST API 和管理接口 |
| HTTP 客户端 | WebClient | 供应商 API 调用及 SSE 转发 |
| 构建工具 | Maven | 项目构建和依赖管理 |
| API 文档 | OpenAPI | API 契约及接口文档 |
| 数据库迁移 | Flyway | 数据库结构版本管理 |
| 测试框架 | JUnit 5 | 单元测试和集成测试 |

Spring Boot 版本已锁定为 4.2.0；其余依赖版本以工程初始化时确认的版本清单为准。

初期采用单一 Spring Boot 应用，通过业务包结构和明确的模块接口管理内部边界。

### 5.2 前端技术

管理界面采用独立 Web 应用。

| 技术 | 选型 | 用途 |
|---|---|---|
| 前端框架 | Vue 3 | 管理界面开发 |
| 开发语言 | TypeScript | 类型安全 |
| 构建工具 | Vite | 前端构建与开发服务 |
| UI | 轻量组件方案 | 管理界面基础交互 |

前端通过管理 API 与后端交互，不直接访问数据库或模型供应商。

### 5.3 数据与存储

| 技术 | 用途 |
|---|---|
| PostgreSQL | 业务数据、模型目录、账户、凭证元数据、调用记录和额度快照 |
| Flyway | 管理数据库结构变更 |
| Docker 持久化卷 | 数据库及部署所需持久化数据 |

初期不引入独立消息队列和独立缓存集群。

根据实际调用量和任务调度复杂度，再决定是否增加缓存或异步任务基础设施。

### 5.4 模型服务

系统只接入外部云端模型 API。

主要能力：

- Chat：对话生成。
- Embedding：文本向量生成。
- Streaming：流式响应。
- 后续扩展：Rerank、Image 等模型能力。

模型供应商通过 Provider Adapter 接入。

系统不部署本地 LLM 或 Embedding 模型，也不要求调用方安装供应商 SDK。

模型调用统一经过 Gateway，调用方不直接访问供应商 API。

## 6. 核心模块划分

系统按照业务领域组织模块。

| 模块 | 核心职责 |
|---|---|
| Provider Manager | 管理模型供应商及其基本配置 |
| Account Manager | 管理供应商账户及账户状态 |
| Credential Manager | 管理 API Key、凭证加密和凭证状态 |
| Model Catalog | 管理模型目录、模型能力和可用状态 |
| Free Plan Manager | 管理免费政策、额度和使用限制 |
| Model Discovery | 从官方接口、文档及人工维护渠道获取模型信息 |
| Model Router | 解析逻辑模型、选择实际模型及账户凭证 |
| Provider Adapter | 适配不同供应商的 API、认证和响应格式 |
| Usage Tracker | 记录模型调用、Token 使用量和调用状态 |
| Quota Tracker | 管理额度快照及额度使用情况 |
| API Client Manager | 管理调用方（API Client）及访问凭证的签发、哈希存储与吊销 |
| Audit Logger | 记录管理端敏感操作的审计信息 |
| API Gateway | 提供统一模型调用 API、认证及请求处理 |
| Admin Console | 提供模型资源及使用情况的管理界面 |

上述模块属于逻辑边界，不代表需要分别部署。

### 6.1 模块内部结构

模块内部根据实际复杂度组织 Application、Domain 和 Infrastructure：

- **Application**：应用用例、业务流程和模块协作。
- **Domain**：领域对象、业务规则和领域服务。
- **Infrastructure**：数据库访问、HTTP 客户端及外部服务适配。

不强制每个模块都建立空置的三层目录。

后端以 `plv.gateway` 作为 Java 基础包名，按业务领域组织子包，例如：

```text
plv.gateway
├── provider
├── account
├── credential
├── client
├── model
├── freeplan
├── discovery
├── routing
├── adapter
├── usage
├── quota
├── audit
├── api
├── admin
└── shared
```

具体包结构以实际实现为准，不提前创建没有明确职责的空目录。

### 6.2 模块依赖原则

1. REST API 和管理 API 统一调用 Application Services。
2. 模块之间通过明确的应用服务或接口协作。
3. 禁止通过直接访问其他模块数据表实现业务耦合。
4. Model Router 不直接处理供应商 API 的差异。
5. Provider Adapter 屏蔽供应商认证、请求及响应差异。
6. Credential Manager 负责凭证安全，不向调用方暴露原始 API Key。
7. Usage Tracker 负责调用记录，不负责修改模型供应商的真实计费数据。
8. Quota Tracker 负责额度数据，不将估算值伪装为官方剩余额度。
9. Model Discovery 不直接参与每次模型调用的**实时链路**。
10. Admin Console 只负责管理交互，不重复实现核心业务逻辑。

## 7. 外部系统集成

### 7.1 PLV RAG

PLV RAG 通过统一 REST API 使用 Gateway 提供的模型能力。

主要使用场景：

- 调用 Chat API 完成 RAG 问答生成。
- 调用 Embedding API 生成文档和查询向量。
- 根据模型配置切换不同云端供应商。

双方职责：

| 系统 | 核心职责 |
|---|---|
| PLV AI Gateway | 模型资源管理、供应商适配、统一调用、使用量统计 |
| PLV RAG | 文档处理、知识索引、检索、RAG 问答及引用管理 |

PLV RAG 不直接管理供应商 API Key，不直接访问 Gateway 数据库。

### 7.2 PLV DevFlow

PLV DevFlow 通过统一 REST API 使用 Gateway 提供的模型能力。

主要使用场景：

- Agent 调用 Chat API。
- Planning、Coding、Testing、Review 等 Agent 使用不同模型。
- 根据工作流配置选择逻辑模型。
- 统一跟踪研发过程中产生的模型调用量。

双方职责：

| 系统 | 核心职责 |
|---|---|
| PLV AI Gateway | 模型资源、供应商接入、统一调用和使用量统计 |
| PLV DevFlow | Agent 生命周期、Workflow 编排、任务执行、验证和交付 |

PLV AI Gateway 不负责 Agent 角色管理、任务分配、工作流执行和代码操作。

### 7.3 系统集成关系

<div style="width:100%;overflow-x:auto;padding:12px 0;">
  <div style="min-width:540px;max-width:720px;margin:0 auto;font-family:Arial,sans-serif;color:#263445;">
    <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px;">
      <div style="padding:16px 8px;text-align:center;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
        <strong>PLV RAG</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Knowledge Service</div>
      </div>
      <div style="padding:16px 8px;text-align:center;border:1px solid #93c5fd;border-radius:8px;background:#eff6ff;">
        <strong>PLV DevFlow</strong>
        <div style="font-size:11px;color:#64748b;margin-top:5px;">Agent / Workflow</div>
      </div>
    </div>
    <div style="text-align:center;padding:8px;color:#64748b;font-size:12px;">统一 REST API 调用</div>
    <div style="padding:17px;text-align:center;border:1px solid #6ee7b7;border-radius:8px;background:#ecfdf5;">
      <strong style="font-size:16px;color:#047857;">PLV AI Gateway</strong>
      <div style="font-size:11px;color:#64748b;margin-top:6px;">模型资源管理 · 统一调用 · 使用量跟踪</div>
    </div>
    <div style="text-align:center;padding:8px;color:#64748b;font-size:12px;">Provider Adapter</div>
    <div style="display:grid;grid-template-columns:repeat(3,1fr);gap:8px;">
      <div style="padding:12px 4px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-size:12px;">Provider A</div>
      <div style="padding:12px 4px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-size:12px;">Provider B</div>
      <div style="padding:12px 4px;text-align:center;border:1px solid #cbd5e1;border-radius:7px;background:#f8fafc;font-size:12px;">Provider C</div>
    </div>
    <div style="margin-top:12px;padding:10px;border-left:3px solid #2563eb;background:#eff6ff;font-size:12px;color:#1e40af;">
      三个系统独立部署、独立维护、独立管理自身业务数据。模型调用通过接口协作，不共享内部数据库。
    </div>
  </div>
</div>

### 7.4 集成原则

1. Gateway 独立运行，不依赖 PLV RAG 或 PLV DevFlow。
2. 外部项目通过统一 REST API 使用模型服务。
3. 调用方通过 Gateway 分配的访问凭证进行认证。
4. 调用方使用逻辑模型标识，不直接依赖供应商原始模型标识。
5. 供应商 API Key 由 Gateway 管理，调用方不接触原始凭证。
6. 模型供应商切换优先通过 Gateway 配置完成。
7. 调用方的业务逻辑不应依赖 Provider Adapter 的内部实现。
8. Gateway 不接管调用方的 Agent 和 Workflow 业务状态。

## 8. 非功能性需求

MVP 阶段给出以下粗略目标，用于指导实现和验收；具体数值可在项目推进中按实际观测调整。

| 维度 | 目标 |
|---|---|
| 调用延迟开销 | Gateway 自身引入的额外延迟 P95 ≤ 200ms（不含供应商调用耗时） |
| SSE 首字节延迟 | 首字节转发延迟 P95 ≤ 500ms（不含供应商首字节） |
| 单实例容量 | 支持约 50 QPS 的网关侧处理能力（不含供应商限流影响） |
| 可用性 | 单实例部署；供应商不可用时返回明确错误，不伪装成功 |
| Usage 数据保留 | `usage_records` 默认保留 90 天，可配置；到期后由清理任务归档或删除 |
| Quota 快照保留 | `quota_snapshots` 默认保留 180 天 |
| 同步任务记录保留 | `sync_jobs` 默认保留 30 天 |
| 备份 | PostgreSQL 每日全量备份；RPO ≤ 24 小时，RTO ≤ 4 小时（MVP 粗略目标） |
| 安全 | 生产环境强制 HTTPS；主密钥与供应商 API Key 不入 Git 仓库 |
| 可观测性 | 暴露结构化日志与基础指标（请求量、错误率、上游延迟、同步任务状态） |

MVP 不以横向扩展为目标；单实例容量不足时，优先评估异步写入、连接池与超时调优，再评估服务拆分。

## 9. 非目标与范围边界

当前版本不建设以下能力：

- 本地 LLM 或 Embedding 模型运行服务。
- 面向公众的模型 API 商业化平台。
- 多租户和复杂组织权限体系。
- 通用 Agent Runtime 和 Workflow 引擎。
- 独立的模型训练和微调平台。
- 复杂的自动化模型评测与排行榜。
- 复杂的智能模型调度和成本优化系统。
- 通过账户轮换规避供应商免费额度或速率限制。
- 在供应商不提供相关能力时，伪造官方额度及使用量数据。

上述边界用于保持 Gateway 的职责单一，避免与 PLV RAG、PLV DevFlow 产生业务重叠。

## 10. 架构演进原则

初期优先保证模块边界、统一调用闭环和可维护性，不提前进行微服务化。

架构演进遵循以下原则：

1. **先完成调用闭环**：优先接入真实供应商，验证 Chat、Embedding 和 SSE。
2. **再完善资源管理**：逐步实现模型目录、账户、凭证和免费政策管理。
3. **逐步增加可观测性**：完善调用记录、Token 统计和额度快照。
4. **适配器可扩展**：新增供应商时，优先增加或扩展 Provider Adapter。
5. **路由能力渐进演进**：先使用显式模型映射和可控选择，后续再考虑复杂路由策略。
6. **按需引入基础设施**：根据真实负载评估缓存、消息队列及异步处理。
7. **保持独立部署**：Gateway 与 PLV RAG、PLV DevFlow 保持独立仓库、独立部署和独立数据存储。

**服务拆分触发条件**（满足任一条件时再评估拆分，而非提前拆分）：

- 单实例 QPS 持续超过 50，或 Gateway 自身 P95 延迟超过供应商 P95 + 500ms。
- `usage_records` 日增量持续超过 100 万条，且异步写入与批量写入无法缓解。
- 需要独立扩缩容、资源隔离或按模块独立部署。
- 团队规模超过 3 人，且多模块并行开发出现明显冲突。
- 出现明确的独立可用性要求（如 Usage 统计故障不能影响模型调用）。

## 11. 后续设计衔接

本文档定义系统整体架构，不重复描述具体数据表字段、API 请求参数和详细业务流程。

以下内容由配套专项设计文档继续定义：

| 专项设计文档 | 主要内容 |
|---|---|
| `api-design.md` | 统一模型 API、管理 API、认证和响应契约 |
| `provider-adapter-design.md` | 供应商适配器、请求转换、响应转换和错误处理 |
| `model-routing-design.md` | 逻辑模型映射、账户选择及路由策略 |
| `model-discovery-design.md` | 模型发现、目录同步和免费政策维护 |
| `usage-quota-design.md` | 调用记录、Token 统计、额度快照和数据可信度 |
| `security-design.md` | API Key 加密、调用方认证、权限和安全策略 |
| `admin-console-design.md` | 管理界面信息架构和交互设计 |

后续详细设计应以本文档明确的系统职责和模块边界为基础，不应引入与总体架构相冲突的职责划分。