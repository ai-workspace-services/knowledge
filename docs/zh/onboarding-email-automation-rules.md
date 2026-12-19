---
title: 新用户 Onboarding 邮件自动化规则与混合调度架构
description: XConnect / XWorkmate 新用户分步引导规则（时间窗口、跳过已付费用户、批量预览与发送、中英双语渲染、Slack 支持链接与 CF Worker + VPS Go 混合调度架构）。
---

# 新用户 Onboarding 邮件自动化规则与混合调度架构

本文档定义 `console.svc.plus/panel/management` → **邮件与通知 → 欢迎引导** 的自动化规则、数据与接口契约、控制台工作流，以及 `marketing-email-service` 的混合调度拆分架构。

---

## 一、自动化 Onboarding 三阶段规则

系统保留 3 个规范步骤 ID（`hello` / `first_steps` / `discover_more`），通过注册时间窗口（`[delayHours, maxAgeHours]`）、付费用户跳过开关（`skipPaidSubscribers`）与邮件类别边界精确控制触达节奏：

| 步骤 ID | 名称 | 触发时间窗口（按 `created_at`） | 受众与跳过规则 | 邮件类别 | 承接内容 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`hello`** | 第 1 步 · Hello 欢迎 | **0 – 24 小时**（注册 / OAuth 新建后立即入队；超 24h 不补发） | 可选跳过已付费（批量发送默认跳过已付费/团队） | `""`（一次性账户服务引导，严禁促销） | 账号就绪 + 《XConnect 向导手册》三步开始（注册/下载/登录）+ 全平台下载与公测入口 + Fluxgate-443 自建预览 + Slack 支持社区（`{{slack_url}}`）+ `support@xworktech.com` |
| **`first_steps`** | 第 2 步 · 上手与排查 | **24 – 72 小时**（可按需启用/停用） | 默认按配置跳过已付费/团队 | `tutorials`（使用技巧与教程） | XConnect 客户端核心上手（连接器登录/本地 `+` 导入、设置→路由智能路由/全局代理、设置→DNS DoH）与 App 内 3 步自检（设置→诊断网络自诊断与 VPN 冲突识别、设置→修复一键清 DNS/重置隧道、顶部铃铛与连接器立即同步）+ 全链接模式（下载、控制台、Windows DNS 清理修复、CN 全平台向导总览、Fluxgate-443、支持频道） |
| **`discover_more`** | 第 3 步 · Plus 年付优惠与好友推荐 | **72 – 168 小时**（注册满 3 天至 7 天/一周内；超 168h 过期取消） | **强制开启**跳过已付费个人订阅与有效团队用户（入队 + 发送前双重复核） | `offers`（优惠、套餐推荐与推广；自动加 `AD:` 前缀与一键退订页脚） | Plus 年付 8 折直达引导（落地页 `https://xconnect.svc.plus/panel/subscription`，无优惠码，价格以订阅页结算显示为准）+ 《向导手册》好友推荐活动（首单 10% 返现 + 好友首次年付 +30 天延期 + 三步参与）+ 连接小贴士 + 支持频道 |

### 关键防呆与合规保障

1. **严格 Opt-in 合规（方案 A）**：`first_steps` 归属 `tutorials`、`discover_more` 归属 `offers`，均严格要求用户本人主动勾选对应偏好类别，Root 无法代开；`discover_more` 自动附带 `AD:` 标题前缀、邮件偏好与一键退订页脚，当前默认启用（仍受 `offers` 偏好与订阅页实际价格约束）。
2. **步骤独立性与频控豁免**：`OnboardingPredecessorSent` 仅保留 `first_steps -> hello` 的顺序依赖，`discover_more` 不依赖 `first_steps`；同时引导步骤在派发前豁免 `EmailFrequencyAvailable` 7 天/30 天全局营销频控（发送后仍计入后续公告活动频控统计），避免 24h 教程将 72h–168h 优惠顺延到窗口外。
3. **注册后中途付费拦截**：用户即使在未付费时已入队第 3 步，若在真正投递前完成个人订阅或加入有效团队，发送前实时校验会将其判定为已付费并标记 `suppressed`（`paid_subscriber_skipped`）。
4. **超窗自动过期**：若因重试或等待导致超过 `maxAgeHours`（如 `hello` > 24h、`discover_more` > 168h），发送前自动标记 `cancelled`（`window_expired`），绝不发出过时邮件。
5. **幂等去重**：`email_deliveries` 表保持 `dedupe_key` 与 `(campaign_id, step_id, user_id)` 复合唯一索引，同一步骤对同一用户永不重复入队。

---

## 二、数据模型、双语渲染与后台接口契约

### 1. 数据库增量字段（迁移 `2026121501_email_onboarding_automation`）

- **`email_onboarding_steps` 新增列**：
  - `subject_en TEXT NOT NULL DEFAULT ''`
  - `body_en TEXT NOT NULL DEFAULT ''`
  - `action_label_en TEXT NOT NULL DEFAULT ''`
  - `max_age_hours BIGINT NOT NULL DEFAULT 0`（`0` 表示不限制，默认 `hello=24`、`first_steps=72`、`discover_more=168`）
  - `skip_paid_subscribers BOOLEAN NOT NULL DEFAULT FALSE`（`discover_more` 强制为 `TRUE` 且默认 `enabled=TRUE`）
- **`email_management_settings` 新增列**：
  - `slack_invite_url TEXT NOT NULL DEFAULT ''`（可选 HTTPS 邀请链接，仅允许 `join.slack.com` 或 `*.slack.com`）
  - `slack_invite_expires_at TIMESTAMPTZ NULL`（可选 RFC3339 过期时间）

### 2. 中英双语合并格式与模板变量

前后端共用同一套纯函数规则 `mergeBilingual(step)`：

- **邮件标题**：若 `subjectEn` 为空则取 `subject`；否则拼接为 `subject + " | " + subjectEn`，若合并后超过 **200 UTF-8 字节**则自动回退为 `subject`。
- **正文内容**：若 `bodyEn` 为空则取 `body`；否则拼接为：
  ```text
  <中文正文>

  ----------------------------------------
  English

  <英文正文>
  ```
- **按钮文字**：若 `actionLabelEn` 为空则取 `actionLabel`；否则拼接为 `actionLabel + " / " + actionLabelEn`。
- **发送时变量替换**：
  - `{{name}}`：用户名为空时自动回退为注册邮箱 `@` 前缀。
  - `{{slack_url}}`：从发件设置读取 `slackInviteUrl`；若为空或已超过 `slackInviteExpiresAt`，**自动整行移除包含 `{{slack_url}}` 的行**，避免发出失效链接。

### 3. 管理端 HTTP 接口

- `GET /api/auth/admin/email-onboarding` & `PUT /api/auth/admin/email-onboarding/:stepId`：
  - 支持读写中英双语字段、`maxAgeHours`（`0` 或 `delayHours < maxAgeHours <= 720`）与 `skipPaidSubscribers`（`discover_more` 必须为 `true`）；`subjectEn` 与 `bodyEn` 需成对非空或同为空。
- `POST /api/auth/admin/email-onboarding-batch/preview`：
  - 请求体 `{ stepIds?: string[], skipPaidSubscribers?: boolean }`（默认 `skipPaidSubscribers=true`）。
  - 只读扫描符合各步骤 `[delayHours, maxAgeHours]` 注册窗口的活跃已验证普通用户（未配置 `maxAgeHours > 0` 的步骤不回填，标记 `windowConfigured: false`），统计 `windowMatched`、`skippedPaid`、`skippedAlreadyQueued`、`skippedIneligible`、`eligible`。
- `POST /api/auth/admin/email-onboarding-batch/send`：
  - 需显式传入 `confirm: true`，校验 SMTP 就绪与单批入队上限（`<= 10000`）；幂等写入 `email_deliveries`，若 `dispatchNow !== false` 立即执行一轮有界派发，其余由后台 Worker 自动续发。
- `GET/PUT /api/auth/admin/email-management`：
  - 新增可选字段 `slackInviteUrl` 与 `slackInviteExpiresAt`，不改变既有公司名称、邮寄地址、联系邮箱与控制台 HTTPS Origin 必填校验。

---

## 三、控制台操作流程与 Slack 扩展预留

1. **中英双语 Tab 编辑器（默认中文）**：
   - 在 **邮件与通知 → 欢迎引导** 中，每个步骤卡片通过 `role="tablist"` 提供 **中文（默认选中）** / **English** 两个 Tab，分别维护中英文标题、正文与按钮文字，共享同一个 HTTPS 按钮链接，并提供「双语合并预览」实时查看拼接结果。
2. **自动化批量发送卡片**：
   - 勾选 **跳过已付费订阅与团队用户**（默认开启），点击 **预览可发送名单** 核对分步骤统计后，再二次确认执行 **确认批量入队并发送**。
3. **Slack 集成扩展边界**：
   - **第一阶段（当前）**：在 **发件与页脚** 中配置动态邀请链接与到期时间，全量引导模板通过 `{{slack_url}}` 统一引用，链接过期时仅需在控制台更新一处（无需修改 6 份模板或重新发布代码），切勿将有效邀请链接硬编码进公开代码仓库。
   - **第二阶段（后续扩展）**：Slack Webhook 属于敏感凭据，应通过 Vault 注入运行时，不写入 `email_management_settings` 数据库列；可在派发汇总与失败/退信事件处挂载异步通知钩子，并支持定时任务刷新 `slack_invite_url`。

---

## 四、`marketing-email-service` 混合调度拆分架构

为降低 `accounts` 核心服务压力（避免全表扫描与同步 SMTP 阻塞 `/readyz`），营销与引导能力已拆分至独立仓库 `marketing-email-service`，采用 **Cloudflare Workers 边缘 HTTP 主执行 + VPS 侧 Go 独立服务兜底（经 Fluxgate `hybrid_proxy` 调度）**：

1. **CF Worker 主执行面（`worker/`，`marketing-email-edge`）**：
   - 兼容 Workers Free，承载 `/healthz`、`/readyz`（探活 Hyperdrive）、用户偏好读写与 RFC 8058 一键退订（附严格隐私头）、离线 Ed25519 JWKS 鉴权的轻量管理面 CRUD 以及单用户注册入队。
   - **Worker 主路径严禁承载直连 SMTP 发送或外部邮件 API 凭据**。
2. **VPS 侧 Go 独立服务（重计算与全部邮件发送通道）**：
   - 承载原生 `SMTP :587` STARTTLS（及后续若扩展 Resend / Gmail REST API 的 HTTP 邮件代理适配器）、大受众扫描（`campaigns/*/preview`、`launch`）、批量引导回扫（`email-onboarding-batch/*`）与后台轮询派发（`email-dispatch`、`StartWorker`）。
   - Worker 若收到重路径或派发路径请求，统一返回 HTTP `503` 并附带 `X-Marketing-Fallback: origin-go`，由 Fluxgate 透明/熔断切换至 Go 独立服务；双执行面并发写安全继续由共享 PostgreSQL 的 `email_recipient_leases` 租约与状态机 CAS 保障。
