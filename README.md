# plv-studio-data-plv

PLV Studio（主体 `plv`）的公开数据仓库，由 `plv-studio-framework` 在构建期读取。

## 目录

```
profile.json                     品牌、作者、首页 Hero、SEO
projects/index.json              项目清单（有哪些项目、哪些公开、按什么顺序）
projects/{slug}/project.json     项目详情（状态、阶段、功能、交付、关联工程）
projects/{slug}/changelog.json   项目开发日志
projects/{slug}/documents/*.md   项目设计文档正文（文件名即文档 id）
skills.json                      能力与证据（可选）
engineering/index.json           工程分类与内容索引（含每篇的变更记录）
engineering/{category}/*.md      工程内容正文（workflows / models / practices / standards）
images/projects/{slug}/cover.*   项目封面
images/                          头像、OG 图
_headers                         数据站点缓存与安全响应头
```

## 约定

- 所有 JSON 必须包含 `"schemaVersion"`；项目详情与动态使用 `"2.0"`，项目清单使用 `"3.0"`，其余模块保持 `"1.0"`。契约版本只接受 1.x、2.x、3.x。
- `slug` 只能使用小写字母、数字和连字符。
- **清单即发布名单**：列入 `projects/index.json` 的项目才会在站点上线；项目文档列入 `project.json` 的 `documents[]` 才会生成页面。
- **本仓不提供保密能力**：数据站是静态托管，提交的 JSON 对任何知道地址的人可直接下载。因此没有 `private` / `unlisted` 这类标记——敏感内容不要放进本仓。
- **一个事实只写一份**。索引只保留清单职责，项目属性、变更记录等一律写在详情文件里；框架从详情推导其余字段。
- 字段、枚举与校验规则以框架仓库的契约代码为准。
- 工程内容的 `id` 与 `path` 发布后保持稳定，重命名会导致已发布链接失效。

## 项目数据

### 清单 `projects/index.json`

`projects` 数组每项只有两个字段：

| 字段 | 说明 |
| --- | --- |
| `slug` | URL 标识，同时也是目录名 |
| `order` | 展示顺序 |

**清单本身就是上线名单**：没有列入的项目不会生成页面。项目的其余属性只在 `projects/{slug}/project.json` 里维护。历史上索引曾复制过标题、摘要、状态等十个字段，两处不一致只产生警告、不阻断构建，这类静默不一致已经取消。

### 详情 `projects/{slug}/project.json`

| 字段 | 说明 |
| --- | --- |
| `slug` | 必须与目录名一致 |
| `title` / `subtitle` / `code` | 名称、副标题与项目编号 |
| `summary` / `description` | 列表摘要与完整说明（详情页「项目说明」与 SEO 描述都用它） |
| `type` / `status` / `featured` | 类型、状态与是否进首页精选 |
| `techStack` / `tags` | 技术栈与标签 |
| `owner` / `maintainer` | 创建者与维护者；维护者缺省时与创建者相同，页面不重复渲染 |
| `startedAt` / `releasedAt` / `updatedAt` | 开始、交付与最近更新时间 |
| `cover` / `coverAlt` | 封面图与替代文本 |
| `preview` | `auto` 用封面，`generic` 用通用图示 |
| `overview` | `problem` / `solution` / `value` / `audience` / `scope` / `goals[]` / `acceptance[]` |
| `features[]` | 核心功能 |
| `architecture` | `summary` / `diagram` / `decisions[]` |
| `stages[]` | 六段阶段，字段见下 |
| `delivery` | `form` / `summary` / `version?` |
| `links[]` | 外链，`type` 取 `live` / `repo` / `doc` / `design` / `download` |
| `engineeringRefs[]` | 关联工程内容，指向 `engineering/index.json` 中的已发布内容 |
| `documents[]` | 项目文档元信息 |

> 交付入口统一由 `links[]` 承载（线上地址与源码仓库），`delivery` 不再重复一份链接。

### 项目状态

| 值 | 含义 |
| --- | --- |
| `planning` | 规划中 |
| `developing` | 开发中 |
| `validating` | 验证中 |
| `delivered` | 已交付 |
| `running` | 运行中 |
| `iterating` | 持续迭代 |
| `archived` | 已归档 |

### 项目阶段

阶段固定为六段，顺序不可变：

| id | 名称 |
| --- | --- |
| `requirements` | 需求分析 |
| `design` | 方案设计 |
| `development` | 开发实现 |
| `testing` | 测试验证 |
| `delivery` | 交付验收 |
| `iteration` | 运行与迭代 |

**阶段名称由框架内置**，数据里只写 `id`、`status`、`applicable`、`startedAt`、`completedAt`、`summary`，不重复写名称。

阶段状态：`completed` / `in_progress` / `pending` / `skipped` / `not_applicable`。
`applicable` 为 `false` 时状态只能是 `skipped` 或 `not_applicable`。

阶段进度 = 已完成的适用阶段数 ÷ 全部适用阶段数；`skipped` 与 `not_applicable` 不计入适用阶段。

### 交付形态

`delivery.form` 取值：`web_deployment` / `local_application` / `agent_api` / `software_package` /
`source_code` / `other`。

### 关联工程

`engineeringRefs[]` 每项为 `{ category, id }`，指向 `engineering/index.json` 中已发布的内容，
对应页面路径为 `/engineering/{category}/{id}/`。

### 项目动态 `projects/{slug}/changelog.json`

`entries[]` 字段：`id`、`date`、`title`、`type`、`note`、`version`。
`type` 取值：`project-start` / `stage-completed` / `feature-release` / `version-update` /
`architecture-change` / `delivery` / `issue-resolved`。

> **边界**：阶段状态由 `project.json` 的 `stages[]` 记录，动态不再新增 `stage-completed` 与
> `delivery` 两类事件，避免同一批事实记两遍。历史条目保留原样。

### 项目文档 `projects/{slug}/documents/*.md`

- 文件名即文档 id：`product-plan.md` 对应 `documents[].id = "product-plan"`。
- 展示顺序即 `documents[]` 数组顺序，不再单独维护 `order`。
- **数组即公开文档名单**：未列入的文档不会生成页面，也不会出现在站点地图里。
- 每篇文档开头使用元数据表格（不写 YAML frontmatter，元信息只在 `documents[]` 里维护）：

  ```markdown
  | 文档编号 | 文档类型 | 文档状态 | 最后更新 | 作者 |
  | :---: | :---: | :---: | :---: | :---: |
  | `PLV-V2-PRD-001` | PRD / 产品规划 | 🟢 已发布 | 2026-11-19 | 吖飘 |
  ```

### 添加项目

用脚手架生成骨架，再补齐内容：

```bash
cd ../plv-studio-framework
npm run new:project -- <slug> --title "项目名称" [--type web]
```

脚本会生成 `projects/{slug}/project.json`、`changelog.json`、`documents/` 目录，并在
`projects/index.json` 登记清单条目（`slug` / `order`）——列入清单即上线。阶段名称与顺序由框架内置，
无需手写。

完成后补齐封面图与所有「（待填写）」，再运行 `npm run validate:data`。

## 工程内容

工程内容放在 `engineering/` 目录，由框架在构建期读取并按分类渲染。

```
engineering/
├─ index.json              分类与内容索引（含每篇的变更记录）
├─ workflows/              工作流程与开发流程
├─ models/                 工程模型
├─ practices/              实践方法
└─ standards/              技术架构与规范
```

### 索引结构

`engineering/index.json` 包含两部分：

- `categories`：四个内容分类。字段为 `id`、`name`、`nameEn`、`summary`、`href`、`order`、`featuredLimit`。
  `featuredLimit` 决定该分类在首页展示多少篇（默认 2）。
- `items`：全部工程内容元数据，`category` 只能是 `workflows` / `models` / `practices` / `standards`。

内容条目字段：

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `id` | 是 | 唯一标识，详情页路径为 `/engineering/{category}/{id}/` |
| `title` | 是 | 内容标题，必须与正文一级标题一致 |
| `category` | 是 | 所属分类 |
| `summary` | 是 | 摘要，用于列表与首页 |
| `path` | 是 | 正文路径，如 `models/project-lifecycle.md`，必须位于同名分类目录 |
| `status` | 是 | `draft` / `published` / `archived`，页面只读取 `published` |
| `order` | 是 | 分类内展示顺序，同一分类不可重复；同时决定是否进首页分区 |
| `changes` | 是 | 变更记录，按日期升序，至少一条 |
| `scope` | 否 | 适用范围标签，如「作用于单个项目」 |
| `steps` | 否 | 流程步骤 `{ title }[]`，只写标题，说明写在正文里 |
| `highlights` | 否 | 模型结构要点，必须能在正文里找到（构建期校验） |

**最近更新时间由 `changes` 推导**，不在数据里手填，避免正文改了而日期没改。

### 变更记录

`changes` 是内容的变更历史，也是工程动态的唯一来源：

```json
"changes": [
  { "date": "2026-11-28", "note": "首次发布，明确数据仓库与框架仓库的职责边界。" },
  { "date": "2026-12-04", "note": "变更记录改由内容条目的 changes 承载。" }
]
```

- 只改正文而不新增记录，不算一次发布级变更：动态流不出现该次修订，最近更新时间也不变。
- 站点自身的开发事件（模块上线、界面改造等）不属于工程内容，记录在项目模块的动态里，不写入 `changes`。

### 添加内容

用脚手架生成骨架：

```bash
cd ../plv-studio-framework
npm run new:content -- <category> <slug> [--title "标题"]
```

`category` 取值 `workflows` / `models` / `practices` / `standards`。脚本会生成正文骨架，并在
`engineering/index.json` 追加条目（含 `order` 与首条 `changes`）。

补齐正文与摘要后运行 `npm run validate:data`。

## 本地 HTTP 服务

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
- 项目清单：<http://127.0.0.1:4321/projects/index.json>
- 项目详情：<http://127.0.0.1:4321/projects/plv-studio/project.json>
- 工程索引：<http://127.0.0.1:4321/engineering/index.json>

根目录没有 `index.html`，访问 `/` 显示文件目录是正常的。修改数据后，刷新页面即可读取最新文件。

如需允许局域网内其他设备访问，可将 Python 启动命令改为：

```powershell
python -m http.server 4321 --bind 0.0.0.0
```

其他设备通过 `http://<本机局域网IP>:4321/` 访问，并按需允许 Windows 防火墙放行。

## 更新流程

1. 修改 JSON 或 Markdown。
2. push 到 `master`。
3. Cloudflare Pages 数据项目自动部署。
4. Deploy Hook 触发框架项目重建，约 1 ~ 2 分钟生效。
