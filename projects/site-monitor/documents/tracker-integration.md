---
stage: delivery
date: 2026-11-16
order: 4
summary: Tracker 接入步骤、采集链路、访客标识、限流协议与 PLV Studio 接入验收结果。
changes:
  - date: 2026-12-08
    note: 按《文档格式规范》新建使用说明文档，事实取自项目源码仓 Tracker 设计文档与生产验收记录。
---
# Tracker 接入与使用说明

## 1. 使用概述

### 1.1 功能说明

PLV Site Monitor 提供浏览器端 Tracker SDK，用于采集被监控站点的页面访问事件。当前 MVP 核心事件为 `page_view`，数据经公开 Collect API 写入 PostgreSQL，并在 Dashboard 呈现统计结果。

### 1.2 适用场景

- 个人网站、作品集、独立站点需要访问统计。
- 希望用一个 Dashboard 统一管理多个站点。
- 使用 Netlify Serverless 部署，不维护常驻统计服务器。

## 2. 前置条件

- 已在 Dashboard 创建站点，并取得 API 返回的**真实 Site ID**。
- 站点域名已加入白名单。
- 了解 Collect API 地址：`https://plv-monitor.netlify.app/api/collect`。
- 接入代码必须从 Dashboard 复制，不得手工猜测 Site ID 或替换实际 API 配置。

## 3. 快速开始

### 3.1 操作入口

在 Dashboard 的 Sites 页面创建站点，成功后使用「查看 / 复制接入代码」取得完整脚本。

### 3.2 基本操作

在实际接入时复制 Dashboard 生成的完整代码。以下仅为结构示意：

```html
<script src="https://plv-monitor.netlify.app/tracker/plv-tracker.iife.js"></script>
<script>
  const tracker = PLVSiteMonitor.init({
    siteId: "YOUR_SITE_ID",
    endpoint: "https://plv-monitor.netlify.app/api/collect"
  });
  tracker.startPageTracking();
</script>
```

将 `YOUR_SITE_ID` 替换为 Dashboard 中对应站点的真实 Site ID。

### 3.3 预期结果

- Tracker 脚本加载成功。
- 页面访问事件写入 Collect API。
- Dashboard 对应站点的统计数据出现变化。

## 4. 详细操作

### 4.1 采集链路

```mermaid
sequenceDiagram
  participant Site as 被采集网站
  participant SDK as PLV Tracker
  participant API as Netlify Collect Function
  participant DB as PostgreSQL
  participant UI as Dashboard
  Site->>SDK: 加载 Tracker IIFE
  Site->>SDK: 页面访问
  SDK->>SDK: 读取/生成 visitor_id、session_id
  SDK->>API: POST /api/collect
  API->>API: 站点、事件、限流及安全校验
  API->>DB: 幂等写入 page_events / Analytics Facts
  UI->>API: 请求 Analytics
  API->>DB: 聚合查询
  DB-->>API: 聚合结果
  API-->>UI: JSON
```

### 4.2 访客与会话标识

- `visitor_id`：UUID v4，优先存储于 localStorage。
- `session_id`：UUID v4，优先存储于 sessionStorage。
- 浏览器存储不可用时采用内存降级。
- 服务端校验标识格式，并负责 Session 生命周期与归属逻辑。

### 4.3 公开采集接口的安全边界

- Collect 是公开接入接口，不要求管理员登录。
- 服务端校验站点有效性、启用状态、域名/访问范围及事件数据。
- 当前仅接受约定的 `page_view` 事件。
- 事件唯一约束实现幂等去重，重复事件不会重复统计。
- 公开 Collect API 与 Dashboard 管理 API 使用不同的访问控制策略。

### 4.4 限流协议

- 每个 Site ID 独立计数。
- 固定 60 秒窗口。
- 默认 600 次请求，可配置范围 1–10000。
- 超限响应 HTTP 429，错误码 `RATE_LIMITED`。
- 通过 PostgreSQL 原子 UPSERT 处理并发计数。

### 4.5 在 Astro 站点中接入

- 使用 `import.meta.env.PROD` 限制 Tracker 仅在生产环境加载，避免本地开发流量进入线上统计。
- 使用 `is:inline` 加载 IIFE，避免模块脚本方式导致跨域加载问题。
- 显式调用 `tracker.startPageTracking()`。

## 5. 结果验证

### 5.1 验证方法

- 打开被采集站点任意页面，确认 Tracker 脚本加载。
- 在 Dashboard 对应站点的 Overview 查看访问指标是否更新。
- 检查生产环境是否只接收正式域名白名单内的请求。

### 5.2 预期结果

真实访问事件写入 Production 数据库，Dashboard 能查询并展示对应数据。

## 6. 常见问题

### 6.1 统计数据没有更新

确认使用的是 Dashboard 生成的真实 Site ID 与完整接入代码，站点处于启用状态，域名已加入白名单。

### 6.2 本地开发流量是否计入统计

按 4.5 节的方式限制仅生产环境加载即可避免。PLV Studio 已确认本地开发不向 Production 推送采集数据。

### 6.3 是否支持自定义事件

当前 MVP 只支持 `page_view`。自定义事件、点击轨迹、热力图、会话录制不属于当前范围。

## 7. 故障排查

### 7.1 脚本跨域加载失败

Astro 等构建工具中应使用 `is:inline` 加载 IIFE，避免模块脚本方式导致的跨域问题。PLV Studio 接入时已确认该问题得到解决。

### 7.2 请求被拒绝

检查站点是否有效且启用、域名是否在白名单、事件类型是否为 `page_view`、是否触发限流（HTTP 429 / `RATE_LIMITED`）。

## 8. 补充说明

### 8.1 PLV Studio 接入验收

被采集站点：https://plvstudio.netlify.app

2026-11-19 生产验证已确认：CORS 问题解决、Tracker 显示正常、真实采集成功、数据写入 Production 并在 Dashboard 验证通过、本地开发不向 Production 推送数据。

### 8.2 接口文档边界

本文记录链路与已确认协议，不替代逐路由 API 参考。所有 API 路径、DTO、参数、错误码和响应字段必须从当前 Functions Handler、Validator、Service 与测试中提取；未完成源码审计前不补写推测字段。
