---
type: web
featured: false
techStack:
  - Vue
  - TypeScript
  - Pinia
  - ECharts
  - Tailwind CSS
  - Netlify Functions
  - Netlify Database / PostgreSQL
  - Drizzle ORM
  - Vitest
summary: 面向个人使用的网站访问统计与站点管理系统，统计 PV、UV、Sessions、Bounce Rate 等指标，提供 Overview、Trends、Pages、Sources、Devices、Locations 六个统计页面。
owner: 吖飘
startedAt: 2026-11-05
releasedAt: 2026-11-19
cover: /images/projects/site-monitor/cover.png
stages:
  - id: requirements
    status: completed
    startedAt: 2026-11-05
    completedAt: 2026-11-06
    summary: 确定个人站点监控场景、核心指标与六个统计页面范围，锁定 Netlify Serverless 部署方向。
  - id: design
    status: completed
    startedAt: 2026-11-06
    completedAt: 2026-11-10
    summary: 完成 Vue 3 + Pinia 管理后台、Drizzle ORM 数据库 Schema 与 Netlify Functions API 接口设计。
  - id: development
    status: completed
    startedAt: 2026-11-10
    completedAt: 2026-11-15
    summary: 实现 Dashboard 管理后台、Tracker 埋点 SDK 与 Netlify 函数 API，T-04-FINAL 整体验收收尾中。
  - id: testing
    status: completed
    startedAt: 2026-11-15
    completedAt: 2026-11-17
    summary: Tracker 与 Collect 真实数据链路、限流、Settings、生产前功能闭环。
  - id: delivery
    status: completed
    startedAt: 2026-11-18
    completedAt: 2026-11-19
    summary: Netlify 正式部署、生产数据库、环境变量、生产功能验证。
  
links:
  - type: repo
    label: Gitee 仓库
    url: https://gitee.com/plv-coding/plv-site-monitor
  - type: repo
    label: GitHub 仓库
    url: https://github.com/plvLY/PLV-Site-Monitor
  - type: live
    label: 预览地址
    url: https://plv-monitor.netlify.app/
documents:
  - product-requirements
  - system-architecture
  - data-and-privacy
  - tracker-integration
  - development-record
changelog:
  - date: 2026-11-05
    title: 项目启动
    type: project-start
    note: 确定以 Netlify Serverless 为部署方向，面向个人站长的访问统计与站点管理。
  - date: 2026-11-15
    title: 开发阶段进入收尾
    type: stage-completed
    note: Dashboard 管理后台与 Tracker 埋点 SDK 核心功能开发完成，进入整体验收。
  - date: 2026-11-19
    title: 部署上线
    type: delivery
    note: Netlify 正式部署、生产数据库、环境变量、生产功能验证。
  - date: 2026-12-20
    title: 访问明细下钻功能发布
    type: feature-release
    note: 新增 GET /api/analytics/access-records 接口与访问详情页，Pages/Sources/Devices/Locations 四个维度列表支持点击进入该 ID 的访问明细，含分页、排序、服务端权限校验与地区中文映射。
---
# PLV Site Monitor

PLV Site Monitor 是面向个人使用的网站访问统计与站点管理系统。首期以 Netlify Serverless 为主要部署方向，支持一个超级管理员管理多个站点，统计 PV、UV、Sessions、Bounce Rate 等指标，并提供 Overview、Trends、Pages、Sources、Devices、Locations 六个统计页面。

## 技术栈

| 模块 | 技术 |
|------|------|
| Dashboard | Vue 3 + TypeScript + Pinia + ECharts + Tailwind CSS |
| API | Netlify Functions |
| 数据库 | Netlify Database / PostgreSQL |
| ORM | Drizzle ORM |
| Tracker | 独立轻量浏览器埋点 SDK |
| 测试 | Vitest |
| 部署 | Netlify |

## 核心功能

- **多站点管理**：超级管理员可统一管理多个被监控站点，查看各站点访问概览。
- **六维统计页面**：Overview、Trends、Pages、Sources、Devices、Locations，覆盖流量来源、访问页面、终端设备与地理分布。
- **访问明细下钻**：Pages、Sources、Devices、Locations 维度列表可点击进入该 ID 的访问明细，查看访问时间、页面、访客/会话、设备与地域，支持分页与排序。
- **轻量埋点采集**：Tracker SDK 嵌入被监控站点，通过 Netlify Functions 接口采集访问数据。
- **训练与测试覆盖**：使用 Vitest 完成单元与集成测试，保障核心采集与查询链路正确性。

**当前进展**：项目已部署上线并投入使用。2026-12-20 新增访问明细下钻能力，从聚合指标延伸到单条访问记录。

## 安全约束

- 仅支持一个超级管理员，不引入普通用户注册、多租户体系或复杂 RBAC。
- 所有 Dashboard 管理接口必须在服务端校验管理员身份与会话，不得仅依靠前端路由守卫。
- 公开 Tracker 采集接口需单独设计保护机制，不能简单套用 Dashboard 管理接口的登录校验。
- 每个 Analytics 请求必须经过服务端站点有效性与访问范围校验。
- `.env` 等含真实凭据的文件禁止提交到仓库。

