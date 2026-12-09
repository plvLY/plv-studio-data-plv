---
stage: development
date: 2026-12-04
order: 5
summary: 本站 Markdown 模板、工程内容索引与构建期校验规则。
changes:
  - date: 2026-12-04
    note: 首次发布，明确本站字段定义、校验规则与本地检查命令。
  - date: 2026-12-05
    note: 按新模板重写；项目级 JSON 废弃，项目事实与文档改由 Markdown 模板承载，校验与派生归框架。
  - date: 2026-12-07
    note: 校正项目事实字段口径与动态派生规则；工程领域改为四个固定 id，废弃 steps/highlights。
  - date: 2026-12-08
    note: 工程模块取消正文格式校验，只校验清单与 frontmatter；同步校正校验规则说明。
  - date: 2026-12-08
    note: 按《文档格式规范》迁移为规范标准文档骨架，事实内容保持不变。
  - date: 2026-12-09
    note: 补充暂缓管理属性 paused 的字段与语义说明。
---
# 数据契约与检查

## 1. 文档概述

### 1.1 编写目标

本站同时容纳项目事实、项目文档与工程方法三类内容。早期项目侧用 JSON 存元信息、用 Markdown 存正文，同一个日期或标题要写两遍，实际出现过漂移。现在三类内容统一以 Markdown 为唯一事实源，JSON 只保留站点级配置。

本文定义本站的具体取值与规则。内容型的通用方法沉淀在工程模块，本文不收录通用方法正文。

## 2. 适用范围

适用于 `plv-studio-data-plv` 数据仓库中的项目事实、项目文档与工程内容清单，以及框架仓在构建期对这些内容的读取与校验。

## 3. 术语

| 术语 | 含义 |
| :--- | :--- |
| 事实源 | 某条信息的唯一权威记录位置，本站为 Markdown |
| 清单 | 决定哪些内容上线、以什么顺序展示的登记表 |
| 派生 | 框架在构建期从事实源计算展示值，不写回数据仓 |
| 校验 | 构建期按契约检查数据结构与关联关系，失败即中止构建 |

## 4. 规范内容

### 4.1 数据仓库结构

```text
plv-studio-data-plv/
├── profile.json                  站点信息与 SEO 配置
├── projects/
│   └── {slug}/
│       ├── index.md              项目事实（按模板写）
│       └── documents/*.md        项目文档正文
└── engineering/
    ├── index.md                  工程清单：frontmatter 写领域配置，正文表格即发布名单
    └── {domain}/{topic}/*.md     工程内容正文（按需建立，初始可为空）
```

**清单即发布名单**：列入 `engineering/index.md` 表格的内容才会生成页面；草稿写好正文但不登记。项目清单由框架扫描 `projects/*/index.md` 得到，不再手工维护。

### 4.2 项目文档模板

位置：`projects/{slug}/documents/{doc-id}.md`

| 字段 | 必填 | 说明 |
| :--- | :---: | :--- |
| `stage` | 是 | 唯一必填语义字段，取六个阶段 id 之一 |
| `date` | 否 | 省略时取该文件首次提交日期 |
| `order` | 否 | 省略时按文件名自然排序 |
| `summary` | 否 | 省略时取正文首段前 60 字 |
| `changes[].date` | 否 | 与 note 一起手写，至少一条 |
| `changes[].note` | 是 | 作者手写的变更说明，写给读者看 |

正文结构：一级标题即文档标题，站点展示完整正文。列表摘要取 `summary` 字段，省略时由框架从正文首段派生。

### 4.3 项目事实模板

位置：`projects/{slug}/index.md`

frontmatter 只写作者必须手写的字段：`type`、`featured`、`owner`、`startedAt`、`releasedAt`、`cover`、`stages[]`、`links[]`、`documents[]`、`changelog[]`，以及可选的管理属性 `archived`、`paused`、`pausedAt`、`pauseReason`。以下字段由框架派生，不写：`slug`（取目录名）、`title`（取正文 h1）、`status`（从 stages 推导）、`updatedAt`（取最近动态日期）；`code` / `techStack` / `tags` 已废弃。

`paused` 是暂时阻断的管理属性，与生命周期分离：置 `true` 时展示层覆盖为「暂缓」，阶段与日期全部保留，恢复时删掉即可。`archived` 与 `paused` 不能同时为 `true`。

阶段 `stages[]` 采用增量写法：只登记有动作的段，未写的段由框架按固定六段补齐；名称由框架按 id 提供，数据里不写名称。**阶段只在这里写一次**，正文不重复列阶段。

`in_progress` 全项目至多一个；`skipped`（主动跳过）与 `not_applicable`（本身不适用）语义不同，不能混用。

### 4.4 变更记录与动态

- 每篇文档自带 `changes`，`note` 由作者手写；日期按升序排列，校验阶段检查。
- **项目动态只由项目事实的 `changelog[]` 生成**，按日期倒序展示在项目详情页。文档的 `changes` 不生成动态条目，而是在文档详情页底部渲染「变更记录」区块。
- 文档的 `changes` 末条日期参与派生文档页「最近更新」、项目最近更新时间与 sitemap `lastmod`；`date` 字段只作为「首次发布」展示，不参与最近时间计算。
- 重大改动或架构重构才写入 `changelog[]`；小修小改记在对应文档的 `changes` 即可，不单独记动态。
- 只改正文而不新增记录，不算一次发布级变更；日常错字修正可以合并进最近一条。

### 4.5 工程清单 `engineering/index.md`

frontmatter 的 `domains[]` 登记四个固定一级领域：`id` / `order`（字符串 `"01"`~`"04"`）/ `nameZh` / `nameEn` / `summary` / `href` / `featuredLimit`。正文表格是发布名单，路径格式 `领域/二级领域/[三级目录]/内容id`（2~4 段英文 slug）；表格允许 0 行，此时页面显示友好空状态。

内容条目字段：`id`、`title`、`domain`、`summary`、`path`、`status`、`order`、`scope`、`topics[]`、`changes[]`。`steps` 与 `highlights` 已废弃，统一用普通列表。

以下字段由框架推导：`updatedAt` 取最后一条变更记录日期；`topics` 取路径中间段，只用于展示不进入 URL；是否进首页分区由领域的 `featuredLimit` 与内容 `order` 决定。

### 4.6 工程校验规则

工程模块**只校验清单与 frontmatter，不校验正文格式**。正文结构完全自由，框架不检查标题层级、取舍标记、站点专名或契约字段名。

| 编号 | 规则 |
| :--- | :--- |
| ENG-01 | 缺失字段、错误领域、无效路径在内容校验和构建阶段报错 |
| ENG-02 | 清单登记的内容文件必须存在（404 报错） |
| ENG-03 | 领域卡片 `href` 只允许指向有效的工程页面 |

> 原 ENG-04（正文标题）、ENG-06（站点专名）、ENG-07（契约字段）、ENG-08（取舍块）已随正文格式校验一并废弃；ENG-05 随 `highlights` 废弃。

项目侧校验覆盖：模板必填字段、`stage` 枚举、文档 id 唯一、`changes` 日期升序、阶段顺序与状态组合、图片可达。

## 5. 实施与适配

先划分哪些数据需要结构化查询、哪些只是正文：站点级配置字段少且稳定，保留 JSON；项目事实与文档需要作者频繁修改，改为 Markdown 模板；工程内容本身是通用方法，采用清单登记 + 正文按领域组织的结构。

> **取舍**：项目级 JSON 全部废弃，放弃「在 JSON 里集中改字段」的便利，换取改一处即生效、不再出现静默不一致。校验与派生放在框架构建期，数据仓不跑脚本。

项目事实写在 `projects/{slug}/index.md`，项目文档写在 `projects/{slug}/documents/*.md`，模板字段在 frontmatter 中声明；工程内容用 `engineering/index.md` 清单登记发布名单，正文按领域目录组织；框架在构建期读取、校验、派生，不写回数据仓。

框架仓库提供三个相互补充的命令：

| 命令 | 作用 |
| :--- | :--- |
| `npm run check` | 检查 Astro 模板与 TypeScript 类型 |
| `npm run validate:data` | 按 Markdown 模板校验项目文档、工程契约与站内链接 |
| `npm run build` | 生成完整静态站点，验证所有页面能够预渲染 |

数据校验和构建通过 `DATA_BASE` 读取指定数据源。本地整理内容时使用本机静态数据服务，避免把线上内容误当成本地修改结果。

## 6. 例外与兼容

- 站点级配置（`profile.json`、`skills.json`）仍使用 JSON，因为字段少且稳定。
- `doc V2/`、`doc V2.1/` 下的历史方案文档沿用原有格式，不强制迁移。
- 工程内容的正文不受格式校验约束，作者可按内容需要自由组织。

## 7. 版本与变更记录

变更记录以 frontmatter 的 `changes` 为准，本文档不在正文重复列出。
