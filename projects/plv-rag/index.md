---
summary: 基于 RAG 的个人研发知识服务系统，提供语义检索、智能问答、REST API 与 MCP 接入，可作为 PLV DevFlow 的知识服务组件。
type: software
featured: false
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
cover: /images/project-preview.svg
links: []
documents:
  - product-requirements
stages:
  - id: requirements
    status: in_progress
    startedAt: 2026-12-09
    completedAt: null
    summary: 定义知识服务定位、功能范围、技术约束与 PLV DevFlow 集成边界。
changelog:
  - date: 2026-12-09
    title: 项目启动
    type: project-start
    note: 完成需求文档首版，明确 RAG 知识服务定位与独立运行、接口标准化原则。
  - date: 2026-12-09
    title: 定位调整
    type: architecture-change
    note: 增加 REST API、MCP 与 PLV DevFlow 集成要求，厘清知识服务与研发工作流的职责边界。
---
# PLV 智能知识库问答系统

面向个人软件研发的智能知识服务系统。以 RAG 为核心，统一管理研发知识，提供自然语言检索与带来源引用的智能问答，并通过 REST API 与 MCP 向外部工具和 AI Agent 输出知识能力。

## 概览

个人研发过程中的技术规范、架构设计、项目文档与问题解决方案分散在不同项目中。传统文件管理缺少统一检索入口，关键词搜索难以理解自然语言问题，AI 对话也缺少稳定可复用的知识上下文。

本项目建设一套 RAG 知识服务：集中管理研发文档，完成解析、切分与向量化，提供混合检索与智能问答，回答保留来源引用。系统可独立运行，也可作为知识服务组件接入 PLV DevFlow。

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
