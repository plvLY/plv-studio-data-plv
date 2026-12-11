# plv-studio-data-plv

PLV Studio（主体 `plv`）的公开数据仓库，由 `plv-studio-framework` 在构建期读取。

**本仓只负责按格式写文档**：不跑脚本、不做校验、不派生数据。校验、派生与渲染全部在框架仓的构建期完成，框架不向本仓写回任何文件。

## 目录

```
profile.json                     站点级：品牌、作者、首页 Hero、SEO
projects/index.md                项目清单（正文表格即上线名单）
projects/{slug}/index.md         项目事实（frontmatter 写字段，正文写概览/功能/架构）
projects/{slug}/documents/*.md   项目文档正文（文件名即文档 id）
skills.json                      能力与证据（可选）
engineering/index.md             工程清单（frontmatter 写领域配置，正文表格即发布名单）
engineering/{domain}/{topic}/*.md 工程内容正文（按领域/二级领域组织，可含三级目录）
images/projects/{slug}/cover.*   项目封面
images/                          头像、OG 图
_headers                         数据站点缓存与安全响应头
```

## 约定

- **内容以 Markdown 为唯一事实源**：`projects/index.md`、项目 `index.md`、`documents/*.md`、`engineering/index.md`、`engineering/{domain}/{topic}/*.md` 都是手写文件；工程索引 JSON（`engineering/index.json`）与项目级 JSON（`index.json` / `project.json` / `changelog.json`）已全部废弃。
- 仍在使用的 JSON（`profile.json`、`skills.json`）必须包含 `schemaVersion`；`engineering/index.md` 清单也用 `"1.0"`。项目事实 md 用 `"2.0"`，其余清单 md 用 `"1.0"`。契约版本只接受 1.x、2.x、3.x。
- `slug` 与文档 id 只能使用小写字母、数字和连字符。
- **清单即发布名单**：列入 `projects/index.md` 表格的项目才会上线；列入项目 `index.md` 的 `documents[]` 的文档才会生成页面；列入 `engineering/index.md` 表格的工程内容才会生成页面。删除表格行或文档 id 即下线，无需改框架。
- **一个事实只写一份**：项目事实只在项目 `index.md` 的 frontmatter，文档元信息只在文档 md 的 frontmatter；日期、作者、摘要、更新时间、项目动态由框架派生，不手工同步。
- **本仓不提供保密能力**：数据站是静态托管，提交的文件对任何知道地址的人可直接下载。因此没有 `private` / `unlisted` 这类标记——敏感内容不要放进本仓。
- 字段、枚举与校验规则以框架仓库的契约代码为准。
- 工程内容的 id（路径末段）发布后保持稳定；URL 由 `领域/id` 派生，二级/三级领域调整不影响链接。旧链接不做兼容。

## 项目数据

### 清单 `projects/index.md`

frontmatter 只声明契约版本，正文是一张三列表格：

```markdown
---
schemaVersion: "1.0"
---
# 项目清单

| 顺序 | 项目 slug | 说明 |
| :---: | :--- | :--- |
| 1 | `plv-studio` | PLV Studio 官网的研发过程，作为第一个展示项目 |
```

新增项目改这一张表即可：追加一行、调整顺序或删行。表格顺序即展示顺序，删行即下线。

> 清单只解析表格行，正文不参与摘要生成，不需要写摘要标记。

### 项目事实 `projects/{slug}/index.md`

文件名固定为 `index.md`；frontmatter 承载全部项目事实，正文写概览、功能、架构决策与交付说明。

frontmatter 只写机器需要的字段，其余全部由框架派生或由正文承载：

| 字段 | 说明 |
| --- | --- |
| `summary` | 列表摘要与 SEO 描述 |
| `type` / `featured` | 类型与是否进首页精选 |
| `archived` | 归档标记，可选，缺省 `false`；与生命周期分离 |
| `paused` | 暂缓标记，可选，缺省 `false`；暂时阻断转做其他项目时置 `true` |
| `pausedAt` / `pauseReason` | 暂缓日期与原因，可选；`paused: true` 时建议填写 |
| `techStack` | 技术栈（至少 1 项） |
| `owner` | 负责人 |
| `startedAt` / `releasedAt` | 开始与交付日期；未交付写 `null` |
| `cover` | 封面图路径 |
| `stages[]` | 增量登记阶段，字段见下；可整体省略（全部待执行） |
| `links[]` | 外链，`type` 取 `live` / `repo` / `doc` / `design` / `download` |
| `engineeringRefs[]` | 关联工程内容，指向 `engineering/index.md` 清单中已登记的内容 |
| `documents[]` | **文档 id 数组**，如 `- product-plan`，对应 `documents/product-plan.md` |
| `changelog[]` | 非文档类项目动态，字段见下 |

**不需要再写**：`schemaVersion`、`slug`（取目录名）、`title`（取正文 h1）、`status`（从阶段派生）、`description`、`subtitle`、`code`、`tags`、`maintainer`、`preview`、`coverAlt`，以及 `overview` / `features` / `architecture` / `delivery` 四个结构化区块——这些内容现在写在正文里，项目详情页直接渲染正文。

> `updatedAt` 不再手写：框架从项目动态与文档 `changes` 中取最新日期。交付入口统一由 `links[]` 承载。

**正文就是详情页内容**：h1 作标题，其下的章节（概览、核心功能、架构决策、交付等）原样渲染到项目详情页，目录由正文标题自动生成。架构图用 Mermaid 代码块画，不必再写 frontmatter 里的 `architecture.diagram`。正文结构完全自由，框架不校验章节。

### 项目状态（派生，不手写）

生命周期是研发进度的唯一来源，项目状态由框架在构建期从六段阶段推导，数据里不写 `status`。

| 状态 | 推导条件 |
| :--- | :--- |
| `planning` | 当前有效阶段为需求分析或方案设计 |
| `developing` | 当前有效阶段为开发实现，或交付验收进行中（交付未完成前整体仍算开发中） |
| `verifying` | 当前有效阶段为测试验证 |
| `delivered` | 交付验收已完成，尚未进入运行与迭代 |
| `operating` | 已进入运行与迭代阶段，无持续迭代活动 |
| `iterating` | 运行与迭代阶段进行中，有持续开发或维护 |
| `archived` | `archived: true`，优先级最高，不改变阶段数据 |

**暂缓项目**：`paused: true` 不改变阶段数据，也不改变派生的生命周期状态。展示层统一覆盖为「暂缓」：卡片从「在研」区移出、筛选单独成档「暂缓」、详情页显示暂缓日期与原因。恢复时删除 `paused` 及配套字段即可，阶段进度与历史日期全部保留。`archived` 与 `paused` 不能同时为 `true`。

当前有效阶段 = 唯一的 `in_progress` 阶段；没有进行中阶段时，取最后一个已完成阶段之后的首个有效待执行阶段（`skipped` / `not_applicable` 跳过）。多个 `in_progress` 阶段视为数据异常，构建期报错。

### 项目阶段（增量登记）

阶段固定为六段，顺序不可变：

| id | 名称 |
| --- | --- |
| `requirements` | 需求分析 |
| `design` | 方案设计 |
| `development` | 开发实现 |
| `testing` | 测试验证 |
| `delivery` | 交付验收 |
| `iteration` | 运行与迭代 |

**只登记有动作的阶段**：阶段开始时在 frontmatter 加一条，完成时补状态与日期；没有动作的阶段不写，未写的段由框架按 `pending` 补齐。新建项目可以整体省略 `stages`（全部待执行，派生状态为 `planning`）。

```yaml
stages:
  - id: requirements
    status: completed
    startedAt: 2026-11-19
    completedAt: 2026-11-22
    summary: 完成品牌定位与 MVP 范围
  - id: design
    status: in_progress
    startedAt: 2026-11-22
```

- 书写顺序随意：框架按六段固定顺序归位合并，`id` 不可重复。
- **阶段名称由框架内置**，frontmatter 里只写 `id`、`status`、`startedAt`、`completedAt`、`summary`，不重复写名称。日期字段必须显式写值，没有就写 `null`。

阶段状态：`completed` / `in_progress` / `pending` / `skipped` / `not_applicable`。
`skipped` 必须写 `skipReason` 说明原因；`not_applicable` 是判断结果，不必写原因。`skipped` 与 `not_applicable` 都不计入适用阶段。

阶段进度 = 已完成的适用阶段数 ÷ 全部适用阶段数；`skipped` 与 `not_applicable` 不计入适用阶段。

### 交付形态

`delivery.form` 取值：`web_deployment` / `local_application` / `agent_api` / `software_package` /
`source_code` / `other`。

### 关联工程

`engineeringRefs[]` 每项为 `{ domain, id }`，指向 `engineering/index.md` 清单中已登记的内容，
对应页面路径为 `/engineering/{domain}/{id}/`。当前未使用，字段可省略。

### 项目动态（frontmatter 的 `changelog[]`）

不再维护独立的 `changelog.json`。**动态只由项目 `index.md` 的 `changelog[]` 生成**：上线、架构决策、问题修复等非文档事件，按日期倒序展示在首页「近期动态」与项目详情页「项目动态」。

各文档 md 的 `changes[]` 不生成动态条目，而是在文档详情页底部渲染「变更记录」区块；其末条日期用于派生文档页「最近更新」、项目最近更新时间与站点地图 `lastmod`。文档级变更写进 `changes[]` 即可，不需要在项目动态里重复记一条。

每条字段：`date`、`title`、`type`、`note`、可选 `version`。`note` 由作者手写，不从 Git 派生。
`type` 取值：`project-start` / `stage-completed` / `feature-release` / `version-update` /
`architecture-change` / `delivery` / `issue-resolved`。

> **边界**：阶段状态由 `stages[]` 记录，动态不再新增 `stage-completed` 与 `delivery` 两类事件，避免同一批事实记两遍。

### 项目文档 `projects/{slug}/documents/*.md`

- 文件名即文档 id，同时须列入项目 `index.md` 的 `documents[]`；未列入的不生成页面、不进站点地图。
- 展示顺序即 `documents[]` 数组顺序，不再单独维护文档编号。
- 站点展示完整文档；列表摘要从正文派生。
- **正文不设模板，也没有「建议结构」**：每篇文档按自身类型和项目需要组织，需求文档写验收标准、架构文档写决策记录、数据契约写字段表都可以；同一类型在不同项目里不必一致。框架不校验正文章节。

frontmatter 字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `stage` | 是 | `requirements` / `design` / `development` / `testing` / `delivery` / `iteration` |
| `date` | 否 | 缺省取首条 `changes[].date` |
| `summary` | 否 | 缺省取正文首段前 60 字 |
| `order` | 否 | 缺省按 `documents[]` 顺序 |
| `changes` | 否 | 至少一条，`note` 手写 |
| `progressSource` | 否 | `true` 表示这篇文档是项目开发进度的数据源；缺省 `false` |
| `progressPhases` | 否 | 计入进度的阶段与权重，如 `- id: S0` / `weight: 10`；缺省按出现的阶段等权 |

摘要取 `summary` 字段；没有时由框架从正文首段派生（截 60 字）。正文里不需要写任何摘要标记。

#### 开发进度数据源

标记 `progressSource: true` 且 `stage: development` 的文档会被框架解析为开发进度源；项目没有这类文档时页面不显示进度条，旧项目不受影响。

任务表需包含 `任务ID` 与 `状态` 两列，任务 ID 格式为 `S0-01` / `M1-02` 等。状态值推荐 `pending` / `in_progress` / `completed`，也兼容「未开始 / 进行中 / 已完成」。`in_progress` 不计入完成数。

```yaml
progressSource: true
progressPhases:
  - id: S0
    weight: 10
  - id: M1
    weight: 55
```

```markdown
| 任务ID | 任务内容 | 依赖 | 优先级 | 状态 | 验收标准 |
|---|---|---|---|---|---|
| S0-01 | 初始化项目结构 | 无 | P0 | completed | 项目可编译 |
```

阶段完成率 = 该阶段 `completed` 任务数 / 该阶段任务总数；总进度 = 各阶段完成率按权重求和 / 权重之和。

### 添加项目

用脚手架生成骨架，再补齐内容：

```bash
cd ../plv-studio-framework
npm run new:project -- <slug> --title "项目名称" [--type web]
```

脚本只写 Markdown：生成 `projects/{slug}/index.md`（项目事实字段契约）与 `documents/` 空目录，
并在 `projects/index.md` 表格追加一行；不生成任何 JSON，也不生成文档正文骨架。阶段名称与顺序由框架内置，无需手写。

补齐封面、`index.md` 里所有「（待填写）」和至少一篇文档后，再运行 `npm run validate:data`（脚本会自动启动临时数据服务，无需手动起服务）。项目文档的正文结构完全由你决定。

## 工程内容

工程内容放在 `engineering/` 目录，由框架在构建期读取并按领域渲染。

```
engineering/
├─ index.md                                 工程清单：frontmatter 写领域配置，正文表格即发布名单
├─ {domain}/{topic}/*.md                    工程内容正文（二级领域按需建立）
└─ {domain}/{topic}/{subtopic}/*.md         三级目录按需建立，不为分类完整而创建空目录
```

四个一级领域固定（`id` / `order` / `nameZh` / `nameEn` / `summary` / `href` / `featuredLimit`）：

| id | order | nameZh | nameEn |
| :--- | :--- | :--- | :--- |
| `product-project` | `"01"` | 需求与项目推进 | Product & Project Execution |
| `software-design` | `"02"` | 软件设计与开发 | Software Design & Development |
| `ai-agent` | `"03"` | AI 与 Agent 工程 | AI & Agent Engineering |
| `quality-delivery` | `"04"` | 质量与交付 | Quality & Delivery |

### 清单 `engineering/index.md`

frontmatter 包含 `schemaVersion`、可选 `intro` 与 `domains[]`。`domains[]` 必须恰好登记上述四个领域；
`order` 是两位零填充字符串，写 YAML 时必须加引号（`order: "01"`）。
`featuredLimit` 决定该领域在首页展示多少篇（默认 2）。

正文表格是发布名单，路径为 2~4 段英文 slug：`领域/二级领域/[三级目录]/内容id`。

```markdown
| 顺序 | 内容 | 说明 |
| :---: | :--- | :--- |
| 1 | `software-design/architecture/content-contract` | 数据与内容契约 |
```

- **登记即发布**：写好 md 但不登记，即为草稿；删行即下线。
- 同一领域内的行序即展示顺序（`order`），调整顺序 = 调整表格行。
- **表格允许 0 行**：此时工程模块只有领域骨架，页面显示友好空状态，不会报错。
- 二级、三级领域由路径中间段派生，只用于分组展示，不进入 URL。

### 内容 md `engineering/{domain}/{topic}/[subtopic]/{id}.md`

路径末段即内容 id，`domain` 取首段，`topics` 取中间段，`title` 取正文第一个 `#`，
`order` 取清单行序，都不用在 frontmatter 重复。

**正文完全自由**：框架只校验清单与 frontmatter（字段、领域、路径、变更记录、唯一性），
不校验正文格式——标题层级、取舍标记、站点专名、站内链接写法都不做检查。正文写什么、怎么写由作者决定。

frontmatter 字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `changes` | 是 | 变更记录，按日期升序，至少一条；`note` 手写 |
| `summary` | 否 | 摘要，用于列表与首页；省略时取正文首段前 60 字 |
| `scope` | 否 | 适用范围标签 |

`steps` 与 `highlights` 已废弃，所有内容统一用普通列表渲染。

frontmatter 示例：

```markdown
---
summary: 推进工作的两层结构：日常推进的四个环节，以及项目推进的六个阶段。
scope: 日常推进 + 项目推进
changes:
  - date: 2026-12-07
    note: 首次发布，明确工作流程的四个推进环节。
---
# 内容标题
```

### 变更记录

`changes` 是内容的变更历史，也是工程动态的唯一来源：

- 最近更新时间由 `changes` 末条推导，不在数据里手填，避免正文改了而日期没改。
- 只改正文而不新增记录，不算一次发布级变更：动态流不出现该次修订，最近更新时间也不变。
- 站点自身的开发事件（模块上线、界面改造等）不属于工程内容，记录在项目模块的动态里，不写入 `changes`。
- 0 篇内容时动态流为空，变更记录页显示友好空状态。

### 添加内容

用脚手架生成骨架并登记清单：

```bash
cd ../plv-studio-framework
npm run new:content -- <domain> <topic[/subtopic]> <slug> [--title "标题"] [--summary "一句话摘要"]
```

`domain` 取值为上表四个 id；`topic` 是二级领域英文 slug，可再追加一段三级 slug。
脚本会从 `engineering/index.md` 读取领域列表校验输入，生成内容 md（frontmatter 含 `summary`
与首条 `changes`），并把 `领域/二级/[三级]/id` 插入清单表格。

补齐正文后运行 `npm run validate:data`。

## 本地 HTTP 服务

> 数据校验不需要手动起服务：框架仓的 `npm run validate:data` 会自动启动并回收临时数据服务。本节的服务用于人工浏览数据文件。

本仓库是静态数据仓库，没有后端程序或构建步骤，可直接通过静态 HTTP 服务访问 JSON、Markdown 和图片资源。此服务不提供 PLV Studio 网站界面；正式网站由 `plv-studio-framework` 在构建期读取这些数据。

在仓库根目录启动服务：

使用 Python：

```powershell
python -m http.server 4321 --bind 127.0.0.1
```

或使用 Node.js：

```powershell
npx --yes serve . -l 4321
```

服务启动后可访问：

- 数据目录：<http://127.0.0.1:4321/>
- 站点信息：<http://127.0.0.1:4321/profile.json>
- 项目清单：<http://127.0.0.1:4321/projects/index.md>
- 项目事实：<http://127.0.0.1:4321/projects/plv-studio/index.md>
- 工程清单：<http://127.0.0.1:4321/engineering/index.md>

根目录没有 `index.html`，访问 `/` 显示文件目录是正常的。修改数据后，刷新页面即可读取最新文件。

如需允许局域网内其他设备访问，可将 Python 启动命令改为：

```powershell
python -m http.server 4321 --bind 0.0.0.0
```

其他设备通过 `http://<本机局域网IP>:4321/` 访问，并按需允许 Windows 防火墙放行。

## 更新流程

1. 修改 Markdown：项目清单与项目事实按字段契约维护，项目文档只满足通用契约（`stage` / h1 / `changes` / 摘要标记），正文自由组织；工程内容按清单行 + 内容 frontmatter 契约维护，正文自由组织。
2. push 到 `master`。
3. Cloudflare Pages 数据项目自动部署。
4. Deploy Hook 触发框架项目重建，约 1 ~ 2 分钟生效。
