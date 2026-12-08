---
stage: design
date: 2026-11-06
order: 2
summary: Serverless 拓扑、技术组成、数据模型、安全边界与生产部署约束。
changes:
  - date: 2026-12-08
    note: 按《文档格式规范》新建系统架构文档，事实取自项目源码仓设计文档与验收记录。
---
# PLV Site Monitor 系统架构

## 1. 架构目标

### 1.1 设计目标

为个人站点提供轻量、可控的访问统计：通过一段 Tracker 代码接入，在一个 Dashboard 管理多个站点，自主控制数据存储与保留策略，同时避免维护常驻统计服务器。

### 1.2 架构约束

- 采用 Netlify Serverless 架构，不引入常驻后端服务。
- 单一超级管理员模式，不提供普通用户注册、多租户或复杂 RBAC。
- Tracker 与 Dashboard 都不直接连接数据库，数据访问统一经 Netlify Functions API。
- 管理 API 必须服务端认证，公开 Collect API 走独立校验路径。

## 2. 总体架构

### 2.1 架构概览

```mermaid
flowchart TD
  A[被采集网站] --> B[PLV Tracker IIFE]
  B -->|POST /api/collect| C[Netlify Functions]
  C --> D[站点 / 事件 / 限流校验]
  D --> E[Drizzle ORM]
  E --> F[(Netlify Database / PostgreSQL)]
  G[管理员浏览器] --> H[Vue 3 Dashboard]
  H -->|Auth / Sites / Analytics / Settings API| C
```

### 2.2 技术选型

| 层 | 技术 | 职责 |
| :--- | :--- | :--- |
| Tracker | 浏览器端 IIFE SDK | 被采集站点页面访问采集 |
| API | Netlify Functions | Collect、Auth、Sites、Analytics、Settings |
| Database | PostgreSQL / Netlify Database | 业务数据及统计数据持久化 |
| ORM | Drizzle ORM | Schema、查询及迁移 |
| Dashboard | Vue 3、TypeScript、Pinia、ECharts、Tailwind CSS、Vue Router | 管理与统计界面 |
| Quality | Vitest、TypeScript 检查、构建、浏览器验收 | 质量验证 |
| Hosting | Netlify | 静态托管与 Functions 运行 |

## 3. 模块划分

| 模块 | 职责 | 依赖 |
| :--- | :--- | :--- |
| `tracker/` | 独立轻量浏览器埋点 SDK，生成访客/会话标识并上报事件 | Collect API |
| `netlify/functions/` | API 入口与 `_shared` 共享代码：认证、站点、分析、设置、采集 | Drizzle ORM |
| `db/` | 数据库 Schema、连接与迁移 | PostgreSQL |
| `dashboard/` | Vue 3 管理后台与统计界面 | 后端 API |
| `tests/` | 根项目单元与集成测试 | 全部模块 |
| `scripts/` | 管理脚本，如 init-admin | 数据库 |

## 4. 关键架构决策

### 4.1 决策一：Serverless + 单一管理员

- **背景**：个人自用场景，不需要多用户体系，希望减少服务器维护成本。
- **备选方案**：常驻后端 + 多用户系统、第三方统计服务。
- **最终选择**：Netlify Functions + PostgreSQL，单一超级管理员。
- **决策理由**：轻量、可控、成本低，数据与统计链路自主掌握。
- **影响与代价**：放弃多用户与租户扩展能力，管理接口需自行完成服务端认证。

### 4.2 决策二：数据访问统一经 Functions

- **背景**：Tracker 与 Dashboard 都需要访问数据。
- **备选方案**：客户端直连数据库。
- **最终选择**：Tracker 不直接连接数据库，Dashboard 不直接连接数据库，数据访问经 Netlify Functions API。
- **决策理由**：集中安全边界，便于认证、限流与校验。
- **影响与代价**：所有数据操作都要经过 API 层，不能绕过。

### 4.3 决策三：原始事件与聚合事实并存

- **背景**：既要保留可核对的原始数据，又要长期维持统计结果。
- **最终选择**：原始事件最长保留 90 天；Analytics Event Facts / Session Facts 与历史聚合数据长期保留。
- **决策理由**：在隐私与可核对性之间取得平衡。
- **影响与代价**：清理原始事件时不得破坏长期统计事实与聚合数据。

## 5. 数据流与接口

### 5.1 采集链路

```mermaid
sequenceDiagram
  participant Site as 被采集网站
  participant SDK as Tracker IIFE
  participant API as Collect Function
  participant DB as PostgreSQL
  participant UI as Dashboard
  Site->>SDK: 页面访问
  SDK->>SDK: 读取/生成 visitor_id、session_id
  SDK->>API: POST /api/collect
  API->>API: 站点、事件、域名及限流校验
  API->>DB: 幂等写入事件与统计事实
  UI->>API: Analytics 请求
  API->>DB: 聚合查询
  DB-->>API: 聚合结果
  API-->>UI: JSON
```

### 5.2 数据模型

核心实体：`sites`、`site_domains`、`page_events`、`admin_users`、`admin_sessions`、`system_settings`、`site_rate_limit_counters`、`analytics_event_facts`、`analytics_session_facts` 及 `analytics_daily_*` 聚合/Membership 数据。

- `event_id` 标识事件；`UNIQUE(site_id, event_id)` 防止重复事件重复写入。
- `visitor_id`、`session_id` 为 UUID v4，优先使用浏览器存储，不可用时内存降级。
- 完整字段、类型、索引、外键和约束以当前 `db/schema.ts`、Analytics Schema 与 Migration 为准。

### 5.3 安全边界

- 管理 API 使用管理员认证与会话校验，认证失败 fail-closed。
- Collect 为公开入口，执行站点、域名/访问范围、事件及限流校验。
- 前端路由守卫只负责体验层控制，不能替代服务端认证。
- IP 从服务端 Netlify Context 获取，不信任客户端自报 IP。

## 6. 失败处理与边界

- 限流超限返回 HTTP 429 / `RATE_LIMITED`。
- 管理 API 认证失败以服务端响应为准，未认证请求拒绝访问。
- 数据库迁移禁止在文档整理过程中触发；任何 Production Migration 必须核对现状、影响范围并取得明确授权。
- 当前 MVP 核心事件为 `page_view`；自定义事件、点击轨迹、热力图、会话录制不属于当前范围。

## 7. 架构验证

### 7.1 验证目标

确认采集链路、管理端安全与生产环境行为符合设计。

### 7.2 验证方式

- 单元与集成测试：Vitest 覆盖认证、站点、采集、限流等模块。
- 浏览器验收：Dashboard 页面与交互行为。
- Production 验证：真实站点接入、真实数据写入与 Dashboard 查询。

### 7.3 验证结果

- 2026-11-19 用户正式验收 T-06-06 Production 功能验证。
- PLV Studio 正式站点 Tracker 外部接入成功，真实访问事件写入 Production 并在 Dashboard 验证。
- 生产子路径刷新正常，Netlify SPA fallback 生效。
