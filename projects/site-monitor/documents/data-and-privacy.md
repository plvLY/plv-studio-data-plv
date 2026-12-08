---
stage: design
date: 2026-11-06
order: 3
summary: 数据实体、访客标识、隐私处理、保留规则与认证安全基线。
changes:
  - date: 2026-12-08
    note: 按《文档格式规范》新建规范标准文档，事实取自项目源码仓数据模型与隐私设计文档。
---
# 数据模型与隐私规范

## 1. 文档概述

### 1.1 编写目标

定义 PLV Site Monitor 的数据实体、访客与会话标识规则、隐私处理方式、数据保留期限与管理员认证安全基线，作为实现与验收的统一依据。

本文记录已确认的规则；完整字段、类型、索引、外键和约束以当前 `db/schema.ts`、Analytics Schema 与 Migration 为准，本文不是 Schema 导出。

## 2. 适用范围

适用于 PLV Site Monitor 的采集、存储、查询与管理全流程。不适用于被采集站点自身的隐私政策。

## 3. 术语

| 术语 | 含义 |
| :--- | :--- |
| 原始事件 | Tracker 上报并写入 `page_events` 的访问记录 |
| 统计事实 | 长期保留的 Analytics Event Facts / Session Facts |
| 访客标识 | `visitor_id`，标识同一访客的 UUID v4 |
| 会话标识 | `session_id`，标识一次访问会话的 UUID v4 |

## 4. 规范内容

### 4.1 核心数据实体

| 实体 | 职责 |
| :--- | :--- |
| `sites` | 站点信息、域名、状态及时区 |
| `site_domains` | 站点域名白名单 |
| `page_events` | 原始页面访问事件 |
| `admin_users` | 单一超级管理员账户 |
| `admin_sessions` | 管理员会话 |
| `system_settings` | 系统级单例配置 |
| `site_rate_limit_counters` | 每站点固定窗口限流计数 |
| `analytics_event_facts` | 长期事件事实与防重 |
| `analytics_session_facts` | Session 生命周期与统计快照 |
| `analytics_daily_*` | Overview、Pages、Sources、Devices、Locations 等日聚合及 Membership |

### 4.2 事件身份与去重

- `event_id` 标识单个事件。
- `visitor_id` 标识访客，UUID v4，优先存储于 localStorage。
- `session_id` 标识会话，UUID v4，优先存储于 sessionStorage。
- 浏览器存储不可用时使用内存降级。
- 服务端校验 UUID 格式。
- `UNIQUE(site_id, event_id)` 防止同一站点重复写入相同事件。

### 4.3 统计概念

- PV：符合条件的页面访问事件数。
- UV：distinct `visitor_id`。
- Sessions：distinct `session_id`。
- Trends 支持按小时/天聚合 PV、UV。
- Pages、Sources、Devices、Locations 提供对应维度的 PV、UV 聚合。

### 4.4 隐私处理

- IP 从服务端 Netlify Context 获取，不信任客户端自行提交的 IP。
- 原始 IP 最长保留 30 天，到期将 `ip_address` 置为 `NULL`。
- 不保存 `ip_hash`，不实现 HMAC IP Hash。
- URL 入库前规范化：移除 fragment，并清理敏感查询参数；敏感参数名单以当前代码与测试为准。
- 地域分析使用服务端处理结果；GeoIP 来源和字段映射以代码为准。
- HMAC 环境配置用于 Analytics 身份相关处理，不得描述为 IP Hash 密钥。

### 4.5 数据保留

| 数据类型 | 已确认规则 |
| :--- | :--- |
| 原始事件 | 最长 90 天 |
| 原始 IP | 最长 30 天，到期置空 |
| 原始 User-Agent | 最长 30 天 |
| 原始 Visitor ID / Session ID | 随原始事件最长 90 天 |
| Analytics Event Facts / Session Facts | 长期保留 |
| 历史聚合数据 | 长期保留 |

原始 IP 清理不等于删除全部访问事件。清理原始事件不得破坏长期统计事实与聚合数据。

### 4.6 管理员认证安全

- 单一管理员记录，`admin_users` 使用固定单例 ID。
- 密码哈希使用 Node.js `crypto.scrypt`。
- Session Token 为 32 字节 Base64URL 随机值；数据库仅保存 SHA-256 Token Hash。
- Session 有效期为 7 天。
- Production Cookie：`__Host-plv_admin_session`，Secure、HttpOnly、SameSite=Lax、Path=/。
- 本地开发 Cookie 名称为 `plv_admin_session`。
- 认证失败采用 fail-closed；不得修改 Analytics 既有会话语义。

### 4.7 采集限流

- 每个 Site ID 独立计数。
- 固定 60 秒窗口，不开放窗口长度配置。
- 默认每站点每 60 秒最多 600 次请求。
- 可配置范围 1–10000。
- 超限返回 HTTP 429 / `RATE_LIMITED`。
- 配置复用 `system_settings` 单例，计数存放 `site_rate_limit_counters`。
- 使用 `(site_id, window_start)` 唯一约束及 PostgreSQL 原子 UPSERT 处理并发。

## 5. 实施与适配

### 5.1 生产 Migration 基线

截至 2026-11-19，Production 已应用 8 个迁移，Pending migrations = 0：

1. `20261105111100_create_analytics_tables`
2. `20261108094043_motionless_psylocke`
3. `20261111115419_add_analytics_tables`
4. `20261111115945_add_membership_dimension_check`
5. `20261112180000_add_system_settings`
6. `20261114134732_add_admin_auth`
7. `20261117161557_add_site_rate_limit_counters`
8. `20261118084825_add_site_rate_limit_setting`

该清单是截至上述日期的状态快照，后续状态待重新核验。

### 5.2 安全操作约束

- 文档整理不得触发 Production Migration、数据库重置、管理员重建或数据删除。
- 任何生产 Migration 必须核对现状、影响范围并取得用户明确授权。
- 测试记录中不得输出密码、密码哈希、HMAC Secret、数据库连接串、Cookie 或 Session Token。
- Production 数据库核验优先使用只读查询。

## 6. 例外与兼容

- 浏览器存储不可用时，访客与会话标识采用内存降级，不阻断采集。
- 原始 IP 与原始事件到期清理后，长期统计事实与聚合数据继续保留。
- 本规范记录的 Migration 清单是历史快照，不代表当前生产状态。

## 7. 版本与变更记录

变更记录以 frontmatter 的 `changes` 为准，本文不在正文重复列出。
