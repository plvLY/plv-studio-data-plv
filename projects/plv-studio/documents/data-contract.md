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
---
# 数据契约与检查

## 背景与问题

本站要同时容纳项目事实、项目文档与工程方法三类内容。早期项目侧用 JSON 存元信息、用 Markdown 存正文，同一个日期或标题要写两遍，实际出现过漂移。现在项目侧改为 Markdown 唯一事实源，JSON 只在站点级配置与工程索引中保留。

> 内容型的通用方法（数据与展示分离、契约先行、标识稳定、单一事实来源）见[数据与内容契约](/engineering/standards/content-contract/)，本文只写本站的具体取值与规则。

## 过程与取舍

先划分哪些数据需要结构化查询、哪些只是正文：站点级配置字段少且稳定，保留 JSON；项目事实与文档需要作者频繁修改，改为 Markdown 模板；工程内容本身是通用方法，沿用已有的索引 + 正文结构。

> **取舍**：项目级 JSON 全部废弃，放弃「在 JSON 里集中改字段」的便利，换取改一处即生效、不再出现静默不一致。校验与派生放在框架构建期，数据仓不跑脚本。

## 结论

项目事实写在 `projects/{slug}/index.md`，项目文档写在 `projects/{slug}/documents/*.md`，模板字段在 frontmatter 中声明；工程内容继续用 `engineering/index.json` 加分类目录下的 Markdown；框架在构建期读取、校验、派生，不写回数据仓。

<!-- more -->

## 详细内容

### 数据仓库结构

```text
plv-studio-data-plv/
├── profile.json                  站点信息与 SEO 配置
├── projects/
│   └── {slug}/
│       ├── index.md              项目事实（按模板写）
│       └── documents/*.md        项目文档正文
└── engineering/
    ├── index.json                工程内容索引（含每篇的变更记录）
    └── {category}/*.md           工程内容正文
```

**文件存在即公开**：列入目录的文档会生成页面，草稿放在 `_drafts/` 下不生成页面。项目清单由框架扫描 `projects/*/index.md` 得到，不再手工维护。

### 项目文档模板

位置：`projects/{slug}/documents/{doc-id}.md`

| 字段 | 必填 | 说明 |
| :--- | :---: | :--- |
| `stage` | 是 | 唯一必填语义字段，取六个阶段 id 之一 |
| `date` | 否 | 省略时取该文件首次提交日期 |
| `order` | 否 | 省略时按文件名自然排序 |
| `summary` | 否 | 省略时取摘要标记之前的正文；无标记则取首段前 60 字 |
| `changes[].date` | 否 | 与 note 一起手写，至少一条 |
| `changes[].note` | 是 | 作者手写的变更说明，写给读者看 |

正文结构：一级标题即文档标题；摘要标记之前的正文作为列表与 SEO 摘要；标记之后是完整正文，站点展示全文。

### 项目事实模板

位置：`projects/{slug}/index.md`

frontmatter 承载结构化字段：`slug`、`code`、`title`、`type`、`status`、`featured`、`techStack`、`tags`、`owner`、`startedAt`、`releasedAt`、`cover`、`stages[]`。

阶段 `stages[]` 必须恰好六段、顺序固定，名称由框架按 id 提供，数据里不写名称。**阶段只在这里写一次**，正文不重复列阶段。

`in_progress` 全项目至多一个；`skipped`（主动跳过）与 `not_applicable`（本身不适用）语义不同，不能混用。

### 变更记录与动态

- 每篇文档自带 `changes`，`note` 由作者手写；日期按升序排列，校验阶段检查。
- 项目动态由文档的 `changes` 派生，不单独维护动态文件。
- 站点自身的开发事件（模块上线、界面改造等）写入对应文档的 `changes`，不另建日志。
- 只改正文而不新增记录，不算一次发布级变更；日常错字修正可以合并进最近一条。

### 工程索引 `engineering/index.json`

| 字段 | 说明 |
| :--- | :--- |
| `schemaVersion` | 契约版本 `2.0` |
| `intro` | 工程模块简介 |
| `categories[]` | 四个内容分类，含 `id` / `name` / `nameEn` / `summary` / `href` / `order` / `featuredLimit` |
| `items[]` | 工程内容条目 |

`items[]` 字段：`id`、`title`、`category`、`summary`、`path`、`status`、`order`、`scope`、`steps[]`、`highlights[]`、`changes[]`。

以下字段由框架推导，不在数据里填写：`updatedAt` 取最后一条变更记录的日期；是否进首页分区由分类的 `featuredLimit` 与内容 `order` 决定。

### 工程校验规则

| 编号 | 规则 |
| :--- | :--- |
| ENG-01 | 缺失字段、错误分类、无效路径在内容校验和构建阶段报错 |
| ENG-02 | 重复 id、重复路径、重复排序值在内容校验和构建阶段报错 |
| ENG-03 | 分类卡片和项目关联只允许指向已发布内容或有效工程页面 |
| ENG-04 | 已发布正文必须存在，一级标题需与索引标题一致 |
| ENG-05 | 模型要点在正文中不存在时在构建阶段报错，避免卡片展示过期要点 |
| ENG-06 | 工程正文中出现站点专名时，所在小节标题必须含「示例」二字 |
| ENG-07 | 工程正文中不得出现本站数据契约的字段名与枚举值 |
| ENG-08 | 每篇工程文档必须至少有一个取舍小节，且写明放弃了什么 |

项目侧校验覆盖：模板必填字段、`stage` 枚举、文档 id 唯一、一级标题一致、摘要标记位置、`changes` 日期升序、阶段顺序与状态组合、图片可达。

### 本地检查

框架仓库提供三个相互补充的命令：

| 命令 | 作用 |
| :--- | :--- |
| `npm run check` | 检查 Astro 模板与 TypeScript 类型 |
| `npm run validate:data` | 按 Markdown 模板校验项目文档、工程契约与站内链接 |
| `npm run build` | 生成完整静态站点，验证所有页面能够预渲染 |

数据校验和构建通过 `DATA_BASE` 读取指定数据源。本地整理内容时使用本机静态数据服务，避免把线上内容误当成本地修改结果。
