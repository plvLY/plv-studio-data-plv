---
summary: 基于 RAG 的个人研发知识服务系统，提供语义检索、智能问答、REST API 与 MCP 接入，可作为 PLV DevFlow 的知识服务组件。
type: software
featured: true
techStack:
  - Java
  - Spring Boot
  - Spring AI
  - PostgreSQL
  - pgvector
  - Langfuse
owner: 吖飘
startedAt: 2026-12-09
releasedAt: null
cover: /images/projects/plv-rag/cover.png
links: []
documents:
  - project-overview
  - system-architecture
  - system-design
  - deployment-and-api-design
  - development-plan
  - test-report-2026-12-18
stages:
  - id: requirements
    status: completed
    startedAt: 2026-12-09
    completedAt: 2026-12-09
    summary: 完成项目定位、功能范围、技术约束与 PLV DevFlow 集成边界定义。
  - id: design
    status: completed
    startedAt: 2026-12-09
    completedAt: 2026-12-09
    summary: 完成总体架构、详细设计与部署/接口设计，确定模块化单体、统一 Knowledge Core 及 REST API/MCP 契约。
  - id: development
    status: completed
    startedAt: 2026-12-11
    completedAt: 2026-12-18
    summary: S0、M1 核心知识服务、M2 独立 Web 应用、M3 标准化接口与 M4 质量完善及独立运行验证全部完成，开发计划 50 项任务收尾。
  - id: testing
    status: in_progress
    startedAt: 2026-12-18
    completedAt: null
    summary: 开展全项目符合性测试与问题整改；隔离库自动化回归与前端生产构建均通过，正按审查清单推进交付链路、契约一致性与质量指标的问题收尾。
  - id: iteration
    status: not_applicable
    startedAt: null
    completedAt: null
    summary: 软件交付项目，交付后不单设运行与迭代阶段。

changelog:
  - date: 2026-12-09
    title: 项目启动
    type: project-start
    note: 完成需求文档首版，明确 RAG 知识服务定位与独立运行、接口标准化原则。
  - date: 2026-12-09
    title: 需求分析阶段完成
    type: stage-completed
    note: 需求文档定稿，明确功能清单、技术约束、验收标准与六段建设阶段。
  - date: 2026-12-09
    title: 系统方案设计阶段完成
    type: stage-completed
    note: 完成总体架构、详细设计及部署与接口设计；确定模块化单体、统一 Knowledge Core、REST API/MCP 接口契约与 Docker 部署方案，S1 设计任务收尾。
  - date: 2026-12-11
    title: 开发任务计划定稿
    type: stage-completed
    note: 按 S0～M4 拆分开发任务与验收标准；DevFlow 尚未开发，M4 调整为质量完善与独立运行验证，REST API 与 MCP 仅保留预留接口。项目同步进入开发实现阶段。
  - date: 2026-12-14
    title: M1 核心知识服务里程碑完成
    type: stage-completed
    note: M1 阶段 27 项任务全部完成，核心知识服务闭环打通：文档管理、文档处理、知识索引、混合检索、RAG 问答、来源引用、SSE 流式问答、异步任务、可观测性与效果评估均已落地。下一步进入 M2 独立 Web 应用与 M3 标准化接口。
  - date: 2026-12-15
    title: M2 独立 Web 应用里程碑完成
    type: stage-completed
    note: M2 5 项任务全部完成，Vue 3 + Naive UI 前端已覆盖知识管理、智能问答、模型配置与运行状态查看；M1 真实联调与 zhparser 中文分词切换同步完成，质量复测 Recall@5 达 77.8%。下一步进入 M3 REST API 与 MCP 标准化接口。
  - date: 2026-12-17
    title: M3 标准化接口里程碑完成
    type: stage-completed
    note: M3 9 项任务全部完成，OpenAPI 契约、Bearer Token 认证、知识服务与任务管理 REST 接口、系统接口、MCP 服务与工具契约、请求限流均已落地。下一步进入 M4 质量完善与独立运行验证。
  - date: 2026-12-18
    title: M4 质量完善与独立运行验证里程碑完成
    type: stage-completed
    note: M4 4 项任务全部完成，开发计划 50 项任务全部收尾。完成评估集与基线验收、四轮质量优化（引用准确率、拒答率、Recall 与检索耗时显著改善）、调用观测与成本统计端点及用量统计页面，并通过 37 场景 E2E 与全新空库自举验证独立运行；系统不依赖任何外部工作流或 Agent Runtime。
  - date: 2026-12-18
    title: 开发实现阶段完成，进入测试验证
    type: stage-completed
    note: 生命周期由开发实现推进至测试验证阶段。开发计划 50 项任务 100% 收尾；当前开展全项目符合性测试，隔离库 356/356 用例与前端生产构建均通过，正按审查发现的问题清单推进交付链路、契约一致性与质量指标整改。
---
# PLV 智能知识库问答系统

面向个人软件研发的智能知识服务系统。以 RAG 为核心，统一管理研发知识，提供自然语言检索与带来源引用的智能问答，并通过 REST API 与 MCP 向外部工具和 AI Agent 输出知识能力。

## 概览

个人研发过程中的技术规范、架构设计、项目文档与问题解决方案分散在不同项目中。传统文件管理缺少统一检索入口，关键词搜索难以理解自然语言问题，AI 对话也缺少稳定可复用的知识上下文。

本项目建设一套 RAG 知识服务：集中管理研发文档，完成解析、切分与向量化，提供混合检索与智能问答，回答保留来源引用。系统可独立运行，也可作为知识服务组件接入 PLV DevFlow。

**当前进度**：开发实现阶段已完成——S0 基础设施、**M1 核心知识服务**、**M2 独立 Web 应用**、**M3 标准化接口**与 **M4 质量完善及独立运行验证**五个里程碑全部达成，开发计划 50 项任务 100% 收尾；系统通过 37 场景 E2E 与全新空库自举验证，确认可独立运行、不依赖任何外部工作流或 Agent Runtime。现已进入**测试验证阶段**：全项目符合性测试中隔离库 356/356 用例与前端生产构建均通过，正按审查发现的问题清单推进交付链路、契约一致性与质量指标的整改收尾。

## 核心功能

- **知识管理**：文档导入、更新、删除与处理状态管理，导入具备幂等性。
- **知识索引**：云端 Embedding + PostgreSQL/pgvector，支持索引重建与版本管理。
- **混合检索**：向量检索与关键词检索结合，RRF 融合排序，支持过滤与 Top K 配置。
- **智能问答**：基于检索上下文的 RAG 生成，支持多轮问答，知识依据不足时明确拒答。
- **来源引用**：回答关联具体文档、片段标识与原始定位，不只在末尾罗列文档。
- **服务接口**：REST API 与 MCP 适配层，复用统一知识服务核心，不重复实现 RAG 逻辑。

## 架构决策

- **知识服务优先**：核心能力不依赖特定 Web 页面或调用方，Web、REST API 与 MCP 共用统一内核。
- **独立运行**：不依赖 PLV DevFlow 即可完整提供知识服务，避免与工作流编排耦合。
- **职责边界**：知识库保存长期可复用知识，DevFlow 的执行证据库保存过程记录，两者不混用。
- **云端模型**：不部署本地 LLM 与 Embedding 模型，通过统一适配接口接入云端 API，避免与单一服务商绑定。
