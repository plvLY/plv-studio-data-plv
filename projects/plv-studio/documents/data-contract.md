| 文档编号 | 文档类型 | 文档状态 | 最后更新 | 作者 |
| :---: | :---: | :---: | :---: | :---: |
| `PLV-V2-DATA-001` | DATA / 数据契约与检查 | 🟢 已发布 | 2026-12-04 | 吖飘 |

# 数据契约与检查

本文记录 PLV Studio 官网自身的数据契约：字段定义、校验规则与本地检查命令。

内容型的通用方法（数据与展示分离、契约先行、标识稳定、单一事实来源）见[数据与内容契约](/engineering/standards/content-contract/)，本文只写本站的具体取值与规则。

## 数据仓库结构

```
plv-studio-data-plv/
├── profile.json                  站点信息与 SEO 配置
├── skills.json                   能力标签页
├── projects/
│   ├── index.json                项目清单（仅 slug 与 order）
│   └── {slug}/
│       ├── project.json          项目详情
│       ├── changelog.json        项目变更日志
│       └── documents/*.md        项目文档正文
└── engineering/
    ├── index.json                工程内容索引
    └── {category}/*.md           工程内容正文
```

## 项目索引 `projects/index.json`

清单只有两个字段。**列入清单即代表该项目已上线**：没有列入的项目不生成页面、不进 sitemap。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `slug` | string | URL 标识，同时是目录名，小写字母、数字与连字符 |
| `order` | number | 显式排序声明，从 1 开始且不重复 |

项目的其余属性只在 `projects/{slug}/project.json` 里维护。索引曾经复制过标题、摘要、状态等十个字段，两处不一致只产生警告、不阻断构建，这类静默不一致已取消。

## 项目详情 `projects/{slug}/project.json`

顶层字段：

| 字段 | 说明 |
| --- | --- |
| `schemaVersion` | 契约版本，项目详情与动态为 `2.0`，项目清单为 `3.0` |
| `slug` | 必须与目录名一致 |
| `title` / `subtitle` | 项目名称与副标题 |
| `code` | 项目编号，用于卡片与档案展示 |
| `summary` / `description` | 列表摘要与详情正文；概览首块直接渲染 `description` |
| `type` / `status` | 项目类型与整体状态 |
| `featured` | 是否进首页精选，最多 3 个 |
| `techStack` / `tags` | 技术栈与标签 |
| `owner` | 负责人 |
| `startedAt` / `releasedAt` | 开始与交付日期 |
| `updatedAt` | 最近更新时间 |
| `cover` / `coverAlt` / `preview` | 封面图与卡片预览方式 |
| `overview` | 背景、问题、方案、价值、目标用户、范围、目标与验收标准 |
| `features` | 核心功能列表 |
| `architecture` | 系统结构说明 |
| `stages` | 六个阶段记录，标识与顺序由框架内置 |
| `delivery` | 交付形态、说明与版本号 |
| `links` | 项目外链（线上地址、源码仓库等） |
| `engineeringRefs` | 关联的工程内容 |
| `documents` | 项目文档清单 |

### 阶段 `stages[]`

数组必须恰好六段，顺序固定。**阶段名称由框架内置常量提供，数据里不写**——曾经两边各写一份，已经出现过漂移。

| 字段 | 说明 |
| --- | --- |
| `id` | 阶段标识：`requirements` / `design` / `development` / `testing` / `delivery` / `iteration` |
| `status` | `pending` / `in_progress` / `completed` / `skipped` / `not_applicable` |
| `applicable` | 该阶段是否适用 |
| `startedAt` / `completedAt` | 起止日期，`completed` 必须有 `completedAt` |
| `summary` | 阶段结论，已开始的阶段不能为空 |

`in_progress` 全项目至多一个。`skipped`（主动跳过）与 `not_applicable`（本身不适用）语义不同，不能混用。

### 项目文档 `documents[]`

| 字段 | 说明 |
| --- | --- |
| `id` | 与正文文件名同源 |
| `title` | 文档标题 |
| `stage` | 所属阶段 |
| `date` | 最后更新日期 |
| `summary` | 文档摘要 |
| `file` | 正文路径，格式 `/projects/{slug}/documents/{doc-id}.md` |

**展示顺序即数组顺序**，不单独维护 `order`。文档正文用元数据表格开头，不写 YAML frontmatter——frontmatter 与索引条目已经在 order 和 stage 上对不上了。

## 工程索引 `engineering/index.json`

| 字段 | 说明 |
| --- | --- |
| `schemaVersion` | 契约版本 `2.0` |
| `intro` | 工程模块简介 |
| `categories[]` | 四个内容分类 |
| `items[]` | 工程内容条目 |

### 分类 `categories[]`

| 字段 | 说明 |
| --- | --- |
| `id` | `workflows` / `models` / `practices` / `standards` |
| `name` / `nameEn` | 中文名与英文名 |
| `summary` | 分类定位说明 |
| `href` | 分类页路径 |
| `order` | 展示顺序 |
| `featuredLimit` | 首页该分区展示几篇，默认 2 |

### 内容条目 `items[]`

| 字段 | 说明 |
| --- | --- |
| `id` | 内容唯一标识 |
| `title` | 内容标题，必须与正文一级标题一致 |
| `category` | 所属分类 |
| `summary` | 摘要 |
| `path` | 正文路径 `{category}/{file}.md` |
| `status` | `draft` / `published` / `archived` |
| `order` | 分类内排序，同时决定首页精选 |
| `scope` | 适用范围标签 |
| `steps[]` | 流程步骤，只写标题，说明写在正文 |
| `highlights[]` | 模型要点，必须能在正文里找到 |
| `changes[]` | 变更记录，动态流由它派生 |

以下字段不在数据里填写，由框架推导：

| 字段 | 来源 |
| --- | --- |
| `updatedAt` | 最后一条变更记录的日期 |
| 是否进首页分区 | 分类的 `featuredLimit` 与内容 `order` |

## 变更记录 `changes[]`

```json
"changes": [
  { "date": "2026-11-28", "note": "首次发布，明确数据仓库与框架仓库的职责边界。" },
  { "date": "2026-12-04", "note": "变更记录改由内容条目的 changes 承载。" }
]
```

规则：

- 至少保留一条记录，日期按升序排列，校验阶段会检查
- `note` 写清「这次改了什么」，它会原样出现在变更记录页与详情页
- **只改正文而不新增记录，不算一次发布级变更**：动态流不出现该次修订，最近更新时间也不变。日常错字修正可以合并进最近一条

站点自身的开发事件（模块上线、界面改造等）不属于工程内容，记录在项目变更日志里，不写入 `changes`。

## 校验规则

| 编号 | 规则 |
| --- | --- |
| ENG-01 | 缺失字段、错误分类、无效路径在内容校验和构建阶段报错 |
| ENG-02 | 重复 id、重复路径、重复排序值在内容校验和构建阶段报错 |
| ENG-03 | 分类卡片和项目关联只允许指向已发布内容或有效工程页面 |
| ENG-04 | 已发布正文必须存在，一级标题需与索引标题一致 |
| ENG-05 | 模型要点在正文中不存在时在构建阶段报错，避免卡片展示过期要点 |
| ENG-06 | 工程正文中出现站点专名时，所在小节标题必须含「示例」二字 |
| ENG-07 | 工程正文中不得出现本站数据契约的字段名与枚举值 |
| ENG-08 | 每篇工程文档必须至少有一个取舍小节，且写明放弃了什么 |

项目侧另有 V-01 至 V-19 系列规则，覆盖项目索引与详情的一致性、阶段记录、交付日期等。

## 本地检查

框架仓库提供三个相互补充的命令：

| 命令 | 作用 |
| --- | --- |
| `npm run check` | 检查 Astro 模板与 TypeScript 类型 |
| `npm run validate:data` | 校验 JSON 契约、跨文件引用、工程正文及工程链接 |
| `npm run build` | 生成完整静态站点，验证所有页面能够预渲染 |

数据校验和构建通过 `DATA_BASE` 读取指定数据源。本地整理内容时使用本机静态数据服务，避免把线上内容误当成本地修改结果。

新增内容可用脚手架：

```bash
npm run new:project -- <slug> --title "项目名称"
npm run new:content -- <category> <slug> --title "标题"
```

这些检查对应[测试与质量验证](/engineering/practices/testing-quality/)中的静态检查、契约校验和构建验证。
