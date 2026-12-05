---
type: web
featured: true
techStack:
  - Astro 7
  - TypeScript
  - Tailwind CSS 4
  - Cloudflare Pages
summary: PLV Studio 官网的研发过程，作为第一个展示项目。
owner: 吖飘
startedAt: 2026-11-19
releasedAt: 2026-11-23
cover: /images/projects/plv-studio/cover.png
links:
  - type: repo
    label: 框架仓库
    url: https://gitee.com/plv-coding/plv-studio-framework
engineeringRefs:
  - category: models
    id: project-state-model
  - category: workflows
    id: work-process
  - category: practices
    id: requirements-planning
  - category: standards
    id: content-contract
stages:
  - id: requirements
    status: completed
    startedAt: 2026-11-19
    completedAt: 2026-11-22
    summary: 完成品牌定位、目标用户、架构原则与 MVP 范围，并补齐页面、生命周期、维护与非功能需求。
  - id: design
    status: completed
    startedAt: 2026-11-22
    completedAt: 2026-11-22
    summary: 完成设计 Token、全局组件与页面 UI 规格，以及双仓库架构、数据加载与校验方案。
  - id: development
    status: completed
    startedAt: 2026-11-22
    completedAt: 2026-11-23
    summary: 框架工程基线与数据契约完成，数据加载层、页面渲染与组件实现到位。
  - id: testing
    status: completed
    startedAt: 2026-11-23
    completedAt: 2026-11-23
    summary: 完成类型检查、数据校验与响应式、可访问性检查。
  - id: delivery
    status: completed
    startedAt: 2026-11-23
    completedAt: 2026-11-23
    summary: 部署配置与上线验收完成，站点已发布。
  - id: iteration
    status: in_progress
    startedAt: 2026-11-24
    completedAt: null
    summary: 上线后持续维护：内容结构收敛、文档维护简化与生命周期模型改造。
documents:
  - product-plan
  - requirements
  - product-design
  - system-architecture
  - data-contract
changelog:
  - date: 2026-11-19
    title: 项目启动
    type: project-start
    note: 确定双仓架构与纯静态路线，平台选用 Cloudflare Pages。
  - date: 2026-11-22
    title: 产品规划定稿
    type: feature-release
    note: 完成品牌、定位、用户、架构原则与 MVP 范围。
  - date: 2026-11-22
    title: 系统架构设计确认
    type: architecture-change
    note: 确定构建期 fetch、Zod 契约与六段阶段模型。
  - date: 2026-12-04
    title: 工程动态改由内容派生
    type: feature-release
    note: 删除独立动态文件，动态改由内容条目的 changes 派生。
  - date: 2026-12-05
    title: 文档维护收敛为 Markdown 单一事实源
    type: architecture-change
    note: 项目级 JSON 废弃，项目事实与文档改由 Markdown 模板承载。
  - date: 2026-12-05
    title: 项目状态改由生命周期派生
    type: architecture-change
    note: 删除手写 status，状态从六段阶段推导；交付阶段收尾并进入持续迭代。
---
# PLV Studio

把研发过程本身做成可验证的产品：作品、过程与进度同时公开，读者可顺着文档核对每个结论的来源。

## 概览

PLV Studio 是独立开发者吖飘的个人研发工作室站点，本项目即站点自身的建设过程。内容仓库与框架仓库分离，构建期从数据站点拉取内容并完成契约校验，任何一次内容更新都能被追溯到对应的阶段与变更记录。

- **问题**：常见作品集只展示最终成品，读者无法判断研发过程是否真实、项目做到哪一步。
- **方案**：框架与数据分离，用阶段进度、设计文档和构建期校验记录从 0 到 1 的过程。
- **价值**：让作品、过程与进度同时可见，把每天的研发动作沉淀为可验证的公开资产。
- **受众**：需要了解独立开发者实际工作方式的技术同行与潜在合作方。
- **范围**：包含双仓数据架构、契约驱动的构建期校验、六段项目生命周期展示与工程内容沉淀；不含多用户体系与后台管理系统。

**项目目标**

- 用一套框架服务多个主体，数据仓库独立维护
- 统一六段阶段进度模型，首页展示正在开发的项目
- 设计文档与构建期校验可公开追溯

**验收标准**

- check 与 build 全部通过
- 新增项目只改数据即可上线
- 页面可访问、可分享、可被搜索引擎抓取

## 核心功能

- **双仓内容与框架分离**：数据仓库独立维护内容，框架仓库只负责渲染，内容更新不触碰框架代码。
- **构建期契约校验**：内容先过契约校验再进入页面渲染，校验失败直接中止构建。
- **六段阶段进度可视化**：按需求分析、方案设计、开发实现、测试验证、交付验收、运行与迭代记录真实推进情况。
- **设计文档公开可追溯**：需求、架构与实施文档随项目一起公开，读者可核对每个结论的来源。

## 架构决策

框架仓库负责 Astro 构建与渲染，数据仓库提供内容；构建期从数据站点拉取并校验，数据更新经 Deploy Hook 触发重建。

```mermaid
flowchart LR
  D[数据仓库] -->|push| DP[数据 Pages]
  DP -->|Deploy Hook| F[框架 Pages]
  F -->|构建期 fetch| DP
  F --> S[静态站点]
```

- **框架与数据分离**：选择双仓库 + 双 Pages 项目，理由是内容更新不触碰框架代码，多主体可复用同一套实现。
- **数据获取方式**：选择构建期 fetch，理由是 SEO 完整、无首屏闪烁，额度可承受。

## 交付

以源代码与可复现的构建流程交付，内容与框架分仓维护，当前版本 v2.1。源码入口：https://gitee.com/plv-coding/plv-studio-framework
