---
title: XConnect 与 Console 认证域名连续性及注册后体验优化规划（UX-Only）
description: 面向用户体验改善（非功能增强、不改 Core API v1）的 /register/complete 注册后流程改造、xconnect.svc.plus 与 console.svc.plus 域名分离规划、未提交基线差距分析与分阶段任务拆解。
slug: xconnect-console-auth-domain-ux-plan
lang: zh
date: 2026-12-23
updated: 2026-12-23
status: review-draft
category: reference
tags: [xconnect, console, portal, auth, ux, domain-separation, register-complete, core-api-v1, review-draft]
---

# XConnect 与 Console 认证域名连续性及注册后体验优化规划（UX-Only）

> **文档性质与命名说明**
> - 本文是 [云中立 SaaS 平台架构与演进白皮书](cloud-neutral-saas-architecture-whitepaper.zh.md) 的配套专项规划，**严格聚焦用户体验改善，非功能增强**（不新增产品功能、不新增后端 API、不修改 Core API v1 Schema 或契约）。
> - **白皮书重命名提示**：在分支 `feat/core-api-v1-whitepaper` 提交 `0097daf` 中，原 `docs/reference/portal-accounts-modularization-plan.zh.md` 已无存根重命名为 `docs/reference/cloud-neutral-saas-architecture-whitepaper.zh.md`（若合入 `origin/main` 前引用旧文件名，请以新文件名为准以避免重命名冲突）。
> - 本文所有现状与代码行号均基于 2026-12-23 对 `portal`（`origin/main` `e6b61a33`）、`xconnect-app`（`main` `b6ae6d1`）、`accounts`、`gitops`（远端 `main` `3cab04fb` / 本地缓存 `78075834`）、`artifacts`、`playbooks` 及生产环境 `root@prod-k3s-v6.svc.plus` 的只读盘点；尚未修改任何应用源码、测试或线上配置。

---

## 一、目标与严格边界（体验改善、非功能增强）

线上截图（`console.svc.plus/register/complete`）直观暴露了两个纯体验断裂问题：
1. **注册后死胡同**：页面仅渲染一张孤立的白色卡片（“返回 XConnect / 请返回 XConnect 应用并登录。”），无导航栏、无按钮、无跳转链接、无自动登录态，用户注册完成即卡住。
2. **域名与产品语境错位**：来自 `xconnect.svc.plus` 与 `xconnect-app` 的用户被强制 307 重定向至 `console.svc.plus`，导致移动端专属简化壳失效，且中性综合大厅域名上泄露了 XConnect 硬编码文案。

### 1.1 In-Scope（本规划范围内）

- **消除死胡同（R1）**：`/register/complete` 改为“注册成功后默认登录并整页进入 `/panel` + 一次性返回 XConnect 弹窗提示”，覆盖直接访问、自动登录失败/MFA、OAuth 与登录页 tab 切换场景。
- **恢复域名连续性（R2）**：XConnect 相关认证与用户中心流程默认保持在 `xconnect.svc.plus`（保留移动端体验与同域 Web Storage 状态）；`console.svc.plus` 保持产品中性的综合大厅定位（修复退出登录跳回 XConnect 与首页链接死循环）。
- **修复既有会话/边界卫生缺陷（R2 必要伴随项）**：避免跨 SSR boundary 软导航静默卡住、修正 `resolveForwardedHost` 与登出/重置时 Cookie 清理作用域、对齐 OpenNext boundary 链接生成逻辑。
- **配置与可观测性最小对齐（R2 运维保底）**：核查 `RUNTIME_DASHBOARD_URL` / Vault `ALLOWED_ORIGINS`，并在 Canary / 黑盒拨测中补齐 `xconnect.svc.plus` 校验。

### 1.2 Out-of-Scope（明确不在范围内）

- **不新增任何产品功能、页面能力或营销流程**（如新套餐、推荐奖励改造、消息中心、团队切换增强等）。
- **不新增或变更后端 API 与 Core API v1 契约**（不改 `accounts` / `billing-service` 接口 Schema、认证协议或租户模型）。
- **不动已归档仓库 `shipyard-kit/frontend-router`**：该仓库已在 `ddcf529b`（PR `#44`）标记归档并由 Fluxgate 接管，严禁向其提 PR。
- **不动 `ai-workspace-xstream/xconnect-app` 代码**：经审计该客户端已全量指向 `xconnect.svc.plus`（零 `console.svc.plus` 引用），本次无需改端上代码或发版。
- **不改变既有安全与 SEO 基线**：保留 `X-Robots-Tag: noindex, nofollow`、CSRF、`HttpOnly` Cookie、`SameSite=Lax` 与服务端权限判定。

---

## 二、与 `497c33a1` Core API v1 模块化架构对齐

本规划在 `497c33a1` 收敛框架（当前处于 pre-P0 Stop-Gate，不触发后端契约变更）下，严格遵守以下三项架构约束：

1. **三层隔离与 BFF 边界不变**
   - `/api/auth/{login,register,register/send,register/verify}` 属于 Layer 1 Browser/BFF（`keep_bff_facade`，`ssrBoundary: auth`，`HttpOnly` Cookie + CSRF，`build_profile: xconnect`，上游 `accounts`）。
   - Core API v1 `Identity & Tenant` 禁止在核心鉴权决策中混入产品专属分支；本次 UX 改造全部落在 Portal 交互层、路由入口策略与同域提示状态，不向 `accounts` 注入产品逻辑。

2. **`auth` 与 `console` SSR Boundary 硬隔离约束**
   - 依据 [Core API v1 全量路由、SSR 与后端 API 动态盘点清单](core-api-v1-surface-inventory.zh.md)：
     - `auth` boundary：`/login`、`/register`、`/register/complete`、`/email-verification*`、`/logout*`（`keep_edge_or_static`）。
     - `console` boundary：`/panel`、`/panel/*`、`/dashboard*`（`cookie_csrf_bff`、`keep_edge_or_static`）。
   - **`portal/scripts/check-boundary-links.mjs` 禁止跨 boundary 的 `next/link` 软导航**。在 Cloudflare OpenNext 分离构建（`frontend-ssr-auth` -> `frontend-ssr-console`）下，从 `/register` 或 `/register/complete` 使用 `router.push("/panel")` / `router.replace("/panel")` 会静默卡住；因此注册完成后跳转 `/panel` **必须使用整页文档导航（`window.location.assign` / `window.location.replace`）或服务端重定向**。

3. **“产品域名选择体验，租户决定资源归属”**
   - 与 [白皮书 § 可复用的多租户 SaaS 建站模板](cloud-neutral-saas-architecture-whitepaper.zh.md#可复用的多租户-saas-建站模板)（“产品域名选择体验，租户决定资源归属”）及 [§ 哪些信号值得改变架构](cloud-neutral-saas-architecture-whitepaper.zh.md#哪些信号值得改变架构)（“核心不再按产品名称分支”）一致：
     - `xconnect.svc.plus` = XConnect 独立产品站与默认交互域（首页、认证、`/panel`、`/panel/subscription`）。
     - `console.svc.plus` = 平台中性综合大厅与管理入口。
   - **文档口径显式对齐**：白皮书 [示范旅程 Step 2](cloud-neutral-saas-architecture-whitepaper.zh.md#从推广到收款的示范旅程) 与 [xconnect-first-subscription.zh.md](xconnect-first-subscription.zh.md) 历史文本曾表述“产品站把注册交给 Console”。在 R2 体验收敛下，该表述应理解为：**由 Host 选择体验表面（XConnect 流程留在 `xconnect.svc.plus`，综合大厅留在 `console.svc.plus`），底层仍共享同一套 Portal 与 `accounts` BFF，不新增独立后端服务**。

---

## 三、线上生产环境与配置仓库现状（实测）

> **实测透明度说明（`prod-inspector`）**：直接从节点内网 `curl` `10.55.5.237`（nginx svc）与 `10.54.0.218:3000`（Next.js Pod）因 SSH 权限提示 60s 超时而跳过（未重试或绕过）。尽管缺少节点内直连样本，但 **307 跳转归因已由公网 HTTPS 响应头特征与完整 Traefik / Fluxgate / Nginx / k3s 配置交叉证实**。

### 3.1 DNS 与 TLS 证书现状

| 域名 | DNS 解析结果 | 代理状态 | TLS 证书 | 有效期 / 风险 |
| --- | --- | --- | --- | --- |
| `xconnect.svc.plus` | `A 152.32.131.48` | **DNS-only**（直连 `prod-k3s-v6`，无 `cf-ray`） | Let's Encrypt `CN=svc.plus` (`YE2`)，`*.svc.plus, svc.plus` | `2026-10-07` → **`2027-01-05 23:55:40 GMT`**（⚠️ 剩约 13 天，需确认自动续期健康） |
| `console.svc.plus` | `CNAME console-selfhost-prod-v6.svc.plus` → `152.32.131.48` | DNS-only | 同上（共享 `console-tls`） | 同上（`2027-01-05` 到期预警） |
| `accounts.svc.plus` | `CNAME accounts-selfhost-prod-v6.svc.plus` → `152.32.131.48` | DNS-only | 同上 | 同上（`2027-01-05` 到期预警） |
| `svc.plus` / `www.svc.plus` | `104.21.79.67` / `172.67.169.59` | Cloudflare 代理 | Cloudflare GTS (`WE1`) | `2026-11-20` → `2027-02-18` |

### 3.2 Traefik + Fluxgate + Nginx 透传链路

- **节点入口**：`prod-k3s-v6`（单节点 k3s `v1.37.1+k3s1`，无宿主机 Nginx/Caddy），流量经 `svclb-traefik-ingress` → `traefik-ingress`（`ingress-prod`）。
- **`xconnect.svc.plus`（`gitops` `services/prod-k3s-v6/ingress-prod/xconnect-product-route.yaml:1-36`）**：
  - `Host(xconnect.svc.plus) && Path(/)` 经 `replacePath: /products/xconnect` 转发至 `web-saas-console`（`passHostHeader: true`，`tls.secretName: console-tls`）。
  - 其余全部路径（含 `/login`、`/register`、`/register/complete`、`/panel*`、`/api/auth/*`）**直接透传至 `web-saas-console`**，保留 `Host: xconnect.svc.plus`，**绕过 Fluxgate**。
- **`console.svc.plus`（`traefik-routes.yaml` / `fluxgate-console-routes.yaml` / `fluxgate-content-routes.yaml`）**：
  - 静态营销页与 `/docs*`、`/blogs*`、`/blog*`、`/ebooks*` 301 重定向至 `https://xworktech.com${1}`。
  - 动态路径 `/panel*`、`/login*`、`/register*`、`/api/*` 绕过 Fluxgate 直达 `web-saas-console`。
- **Fluxgate 现状与归档仓库**：
  - `shipyard-kit/frontend-router` 已在 `ddcf529b`（`#44`）标记归档并由 Fluxgate 接管。
  - 现网 `fluxgate-config`（`gitops` `fluxgate-helmrelease.yaml`）中虽声明了 `xconnect.svc.plus` 的 `/products/xconnect` 块（上游 `xconnect-product-pages.pages.dev` → `web-saas-console` 回退），但**目前没有 Traefik `IngressRoute` 将 `xconnect.svc.plus` 流量送往 Fluxgate**。未来若接入 Fluxgate，必须确保 `/login`、`/register*`、`/panel*`、`/api/*` 继续绕过 Fluxgate。
- **Pod 内 Nginx Sidecar（`web-saas-console-primary` `nginx/1.22.1`，`console-nginx-configmap.yaml`）**：
  - `absolute_redirect off;`（L84），透传 `Host` 与 `X-Forwarded-Host: $host`（L93/102/131/161），**无任何 `proxy_cookie_domain` 指令**。
  - `location = /`、`= /products/xconnect`、`^~ /api/` 恒代理至 Next.js（`127.0.0.1:3000`）。
  - `location /` 使用 `try_files $uri $uri/index.html @frontend_server` —— 须确保无静态导出文件遮蔽 `/register/complete`、`/login` 或 `/panel`。

### 3.3 实测公网 HTTPS 307 跳转表与根因定位

全部响应均为 `server: nginx/1.22.1` 且无 `cf-ray`：

| 入口 URL | Hop 1 | Hop 2 | Hop 3 |
| --- | --- | --- | --- |
| `https://xconnect.svc.plus/` | `200`（`public, s-maxage=3600, stale-while-revalidate=86400`，`x-powered-by: Next.js`） | — | — |
| `https://xconnect.svc.plus/register?returnTo=/register/complete` | **`307`**（`private, no-store`，无 `x-powered-by`，`location: https://console.svc.plus/register?returnTo=%2Fregister%2Fcomplete`） | `200`（`x-powered-by: Next.js`） | — |
| `https://xconnect.svc.plus/register/complete` | **`200`** 直留 `xconnect.svc.plus`（`private, no-cache, no-store...`，`x-powered-by: Next.js`） | — | — |
| `https://xconnect.svc.plus/login` | **`307`**（`private, no-store`，无 `x-powered-by`，`location: https://console.svc.plus/login`） | `200`（`x-powered-by: Next.js`） | — |
| `https://xconnect.svc.plus/panel` | **`307`**（`private, no-store`，无 `x-powered-by`，`location: https://console.svc.plus/panel`） | **`307`**（`private, no-store`，`location: /login?redirect=%2Fpanel`） | `200`（`x-powered-by: Next.js`） |
| `https://console.svc.plus/register/complete` | `200`（`private, no-cache, no-store...`，`x-powered-by: Next.js`） | — | — |
| `https://console.svc.plus/panel` | **`307`**（`private, no-store`，无 `x-powered-by`，`location: /login?redirect=%2Fpanel`） | `200`（`x-powered-by: Next.js`） | — |

**唯一根因结论**：
- Cloudflare/frontend-router（DNS-only，无 `cf-ray`）、Traefik `IngressRoute`/`Middleware` 与 Nginx sidecar **均未做跨域名跳转**。
- 所有 `xconnect.svc.plus` → `console.svc.plus` 的 `307`（特征：`private, no-store`、无 `x-powered-by`）均来自 **Portal Next.js `src/middleware.ts:158` 调用的 `src/lib/publicEntry.ts:42-53`**。
- 此外，`/register/complete` 未被 `publicEntry.ts` 的 `path === "/register"` 规则命中，形成了 `/register` 跳走而 `/register/complete` 原地留下的 host 不对称现象。

### 3.4 非机密运行时环境变量、Cookie/OAuth 与配置仓约束

- **`web-saas-console-primary`**（`ghcr.io/shipyard-kit/console:sha-950382889037bf69f0d9ef2004f45859f1d9812b`）：
  - 已有：`RUNTIME_ENV=prod`、`PORT=3000`、`RUNTIME_DASHBOARD_URL=https://console.svc.plus`（`gitops` `web-saas-prod/helmrelease.yaml:154`、`web-saas-sit/helmrelease.yaml:129` — 需核查是否影响 `xconnect.svc.plus` 登录/OAuth 后回跳）、以及集群内 `RUNTIME_AUTH_URL` / `RUNTIME_AGENT_SERVER_URL` / `RUNTIME_XCONNECT_ZERO_URL` / `RUNTIME_BILLING_SERVICE_URL`。
  - **缺失（未注入）**：无 `NEXT_PUBLIC_CONSOLE_HOST`、无 `NEXT_PUBLIC_SSR_BOUNDARY`、无 `COOKIE_DOMAIN` / `SESSION_COOKIE_*`。
- **`web-saas-accounts-primary`**（`ghcr.io/shipyard-kit/accounts:sha-654be1c42a55a88690496715f1f31302b09bdbf30`）：
  - `OAUTH_{GOOGLE,GITHUB,APPLE}_REDIRECT_URL` 均为 `https://accounts.svc.plus/api/auth/oauth/callback/{provider}`。
  - `ALLOWED_ORIGINS=https://appleid.apple.com`（部署 env 未列 `xconnect.svc.plus` / `console.svc.plus`；需核查 Vault 渲染的 `account.yaml` 是否已合并放行列表）。
  - 源码层 `accounts/api/oauth_enrollment.go:100-112` **已将 `https://xconnect.svc.plus` 加入 `frontend_url` 白名单**，回调会跳回 `intent.Frontend + "/login?exchange_code=...&redirect=..."`（L284-290）。
- **SSO Cookie 与 host-only Cookie 现状**：
  - `xc_session`（`portal/src/lib/authGateway.ts:3,56-157`）通过 `resolveCookieDomain(requestHost)` 在 `svc.plus` / `*.svc.plus` 上设置 `domain=.svc.plus`（`HttpOnly`、`SameSite=Lax`、`path=/`），跨域已共享。
  - `xc_oauth_browser` / `xc_oauth_enrollment`（`portal/src/server/account/browserOAuth.ts:16,30-42`）为 host-only Cookie（`path=/api/auth/token/exchange`），保留同域执行即可天然稳定。
  - **发现 2 处 Cookie 卫生隐患**：
    1. `src/app/api/auth/login/route.ts:74,130,164,174,183`、`src/app/api/auth/mfa/verify/route.ts:41,120,146,155`、`src/app/api/auth/session/route.ts:108,324` 传入原始 `request.headers.get("host")` 而非 `resolveForwardedHost(request)`，经边缘改写 `Host` 时有签发成 host-only Cookie 的风险。
    2. `src/app/api/auth/login/route.ts:211`（`DELETE`）调用 `clearSessionCookie(response)` 未传 `requestHost`；`src/app/api/auth/password/reset/mfa/route.ts:32` 调用 `result.cookies.delete(SESSION_COOKIE_NAME)` 漏清 `.svc.plus` 域 Cookie。
- **配置仓其他约束**：
  - `gitops` `services/prod-k3s-v6/web-saas-prod/canary-console.yaml:18-21`：Flagger Canary `hosts` 列表含 `console-selfhost-prod-v6.svc.plus`、`console.svc.plus`、`xworktech.com`，**漏列 `xconnect.svc.plus`**。
  - `gitops` `topology/prod/{hybrid,serverless,selfhost}/runtime-topology.yaml`：均未声明 `xconnect.svc.plus`（仅节点 FQDN）。
  - `playbooks` `roles/vhosts/accounts_service/defaults/main.yml:36-37`：`accounts_service_allowed_origins` 漏列 `https://xconnect.svc.plus`；`vars/cloudflare_svc_plus_dns.yml:8-23` 未收录 `xconnect.svc.plus`。
  - `artifacts` `oci/charts/web-saas-fullstack/`：无任何硬编码域名或 Cookie 重写，**无需改动**。

---

## 四、R1：`/register/complete` 注册后体验改造方案

### 4.1 目标交互

- **注册成功后默认登录并进入 `/panel`**：取消 `RegisterContent.tsx:563-566` 在 `returnTo === "/register/complete"` 时的提前短路，照常调用 `/api/auth/login`，成功后使用**整页文档导航** `window.location.assign("/panel")` 进入用户中心。
- **原静态死胡同改为一次性弹窗**：废除 `/register/complete` 的无按钮孤立白卡，复用可无障碍关闭的 `XConnectReturnNoticeModal`（中英双语，`role="dialog"`、`aria-modal="true"`，支持 `Escape` / 遮罩 / 按钮关闭），向来自 XConnect App 的用户提示“已注册并登录，可随时返回 XConnect 应用使用”，关闭后不再重复弹出。
- **跨 SSR boundary 强制整页跳转**：所有从 `auth` boundary（`/register`、`/register/complete`、`/login`）前往 `console` boundary（`/panel`）的跳转一律使用 `window.location.assign("/panel")` 或 `window.location.replace("/panel")`，杜绝 Cloudflare OpenNext 分离构建下软导航静默卡住。

### 4.2 全场景交互矩阵

| 场景 | 当前问题 | R1 目标行为 |
| --- | --- | --- |
| **Web / App 邮箱注册成功**（`returnTo=/register/complete`） | 短路跳到静态白卡，未登录且无出口 | 标记 `pending` → 调用 `/api/auth/login` → 整页 `window.location.assign("/panel")` → `/panel` 在 `hasSeen === false` 时弹出一次性弹窗 |
| **直接访问 `/register/complete`**（已登录 / 未登录 / 已看过弹窗） | 始终渲染无按钮死胡同卡片 | 若已看过（`localStorage` = `"1"`）：直接 `window.location.replace("/panel")` 不弹窗；若未看过：展示一次性弹窗并允许关闭/整页进入 `/panel`（未登录由 `/panel` 中间件正常引至同域 `/login?redirect=%2Fpanel`） |
| **自动登录失败或需要 MFA** | 未标记 `pending`，用户手动登录后丢失“返回 XConnect”提示 | 在跳转 `/login?redirect=/panel` **前**先写入 `pending` 标记；手动登录/完成 MFA 落地 `/panel` 后按一次性规则弹出提示 |
| **OAuth 回调 / `/login?redirect=/register/complete`**（含 `AuthLayout` 切换 tab） | 登录后跳去 `/register/complete` 多一次中转并闪现“正在跳转到用户中心...” | `LoginContent.tsx` / `LoginForm.tsx` / `OAuthEmailBinding.tsx` 识别 `redirect === "/register/complete"` 时，写入 `pending` 并直接整页跳转 `/panel` |
| **移动端 vs 桌面端表现** | R2 未修复时手机端被 307 到 `console.svc.plus`，`useXConnectMobile()` 失效 | R2 保留 `xconnect.svc.plus` 后，移动端（`<768px`）正常渲染 XConnect 简化壳、桌面端渲染完整壳；两种外壳的 `panel/layout.tsx` 均消费一次性弹窗逻辑 |
| **存储与已读状态策略** | `panel/layout.tsx:74` 未校验 `hasSeenXConnectReturnNotice()`；跨 origin 丢 `sessionStorage` | 同域依赖 R2 消除 307；使用 `sessionStorage` 存 `xconnect_return_notice_pending`、`localStorage` 存已读标记。消费前必须检查 `!hasSeenXConnectReturnNotice()`，且在弹窗首次展示或关闭时正确写入已读标记（并对无痕/禁用 Web Storage 场景静默降级不报错） |

---

## 五、R2：`xconnect.svc.plus` 与 `console.svc.plus`（综合大厅）域名分离方案

核心目标：**XConnect 相关流程默认保持在 `xconnect.svc.plus`，`console.svc.plus` 作为中性综合大厅**，不混用产品专属跳转或陈旧文案。

### 5.1 `shipyard-kit/portal` 改动点清单

| 文件路径（相对 `portal/`） | 现状问题 | R2 改造动作 |
| --- | --- | --- |
| `src/lib/publicEntry.ts:42-53` | 将 `XCONNECT_HOST` 与 `xworktech.com` 等同处理，307 重定向 `/login`、`/register`、`/panel*` 到 `CONSOLE_ORIGIN`（且漏掉 `/register/complete`） | **主阻塞点**：停止将 `xconnect.svc.plus` 的 `/login`、`/register*`、`/panel*` 重定向到 `console.svc.plus`；保留 `xworktech.com` / `www.xworktech.com` 指向 `console.svc.plus` |
| `src/middleware.test.ts:276-297,572-624` | 明确断言 `XCONNECT_ORIGIN` 的 `/login`、`/register`、`/panel`、`/panel/subscription` 307 到 `CONSOLE_ORIGIN` | 更新断言：上述路径在 `xconnect.svc.plus` 上保持同域服务（不 307 跨域名）；验证未登录 `/panel` 仍同域跳 `/login?redirect=...` 且保留 `X-Robots-Tag: noindex, nofollow` |
| `src/lib/use-public-navigation.ts:11-23` | 通过 `publicEntry(host, "/login")?.origin` 计算 `consoleOrigin`（被 `XConnectProductView.tsx`、`Footer.tsx`、`MarketingNav.tsx` 消费） | 随 `publicEntry` 调整后核验：`xconnect.svc.plus` 上 `consoleOrigin` 为 `undefined`，使产品站 CTA 保持同域；`xworktech.com` 仍指向 `console.svc.plus` |
| `src/lib/consoleNavigation.ts:24-70` & `src/components/common/BoundaryLink.tsx:24-52` | OpenNext boundary 构建注入 `NEXT_PUBLIC_CONSOLE_HOST` 时，`toConsoleHref()` 无条件把 `/login`、`/register`、`/panel*`、`/referrals*`、`/logout`、`/email-verification`、`/dashboard` 改写为 `https://console.svc.plus/...` | **次阻塞点**：增加 host-aware 保护——当前处于 `XCONNECT_HOST` 时不强制改写为 `CONSOLE_ORIGIN` |
| `src/app/panel/layout.tsx:61` | 退出登录硬编码 `window.location.assign(\`${XCONNECT_ORIGIN}/login\`)`，破坏 `console.svc.plus` 综合大厅连续性 | 改为同域跳转 `/login`（保留当前 Host） |
| `src/app/panel/components/Header.tsx:122` | `<BoundaryLink href="/">返回主页</BoundaryLink>` 在 `console.svc.plus` 触发死循环（`publicEntry.ts:40` 将 `console.svc.plus/` 307 回 `/panel`） | 按 Host 区分或改为不自循环的合法首页目标（`xconnect.svc.plus` 上 `/` 正常重写至 `/products/xconnect`；`console.svc.plus` 上需指向对应公开站点或隐藏/调整目标） |
| `src/app/api/auth/{login,mfa/verify,session}/route.ts` | 使用原始 `request.headers.get("host")` 传给 Cookie 域名计算 | 统一改用 `resolveForwardedHost(request)`（`src/server/account/requestHost.ts:6-13`） |
| `src/app/api/auth/login/route.ts:211` & `src/app/api/auth/password/reset/mfa/route.ts:32` | 登出/重置时未按域名清理 `.svc.plus` 共享 `xc_session` Cookie | 补传 `requestHost` 调用 `clearSessionCookie(response, requestHost)` |
| `src/lib/seoHostPolicy.ts:84` | 描述文案为 `"XConnect 产品入口站（仅公开落地页）"` | 更新为准确描述（含认证与用户中心入口），纯文案维护 |

### 5.2 边缘网关与配置仓库（`gitops` / `playbooks` / `artifacts`）

- **`cloud-neutral-infra/gitops`**：
  - **无需改动 Traefik 或 Nginx 即可让 R2 生效**（`xconnect-product-route.yaml` 与 `console-nginx-configmap.yaml` 已原生透传 `Host` / `X-Forwarded-Host`）。
  - 核查项：确认 `web-saas-prod/helmrelease.yaml:154` 与 `web-saas-sit/helmrelease.yaml:129` 的 `RUNTIME_DASHBOARD_URL: https://console.svc.plus` 在 Portal/OAuth 代码中是否会覆盖 `xconnect.svc.plus` 回跳；确认 Vault 渲染的 `account.yaml` 中 `ALLOWED_ORIGINS` 涵盖 `https://xconnect.svc.plus`。
  - 可观测性与发布保底（低风险跟进）：将 `xconnect.svc.plus` 加入 `services/prod-k3s-v6/web-saas-prod/canary-console.yaml:18-21` 与 `observability-prod/{agent-release,datakit-helmrelease}.yaml` 黑盒拨测，确保 `/login`、`/register/complete`、`/panel` 不再跳往 `console.svc.plus`。
  - 声明卫生（文档记录）：在后续适当时机标注或更新 `topology/prod/{hybrid,serverless,selfhost}/runtime-topology.yaml`；明确 `frontend-router` 已归档，后续 Fluxgate 若接入 `xconnect.svc.plus` 必须保持 `/login`、`/register*`、`/panel*`、`/api/*` 绕过。
- **`cloud-neutral-infra/playbooks`**：
  - 遗留角色 `roles/vhosts/accounts_service/defaults/main.yml:37` 的 `accounts_service_allowed_origins` 补齐 `https://xconnect.svc.plus`（与 `accounts` 源码白名单保持一致）；按需记录 `vars/cloudflare_svc_plus_dns.yml`。
- **`cloud-neutral-infra/artifacts`**：
  - `oci/charts/web-saas-fullstack/` 无硬编码域名或 Cookie 重写，**无需变更**。

### 5.3 `xconnect-app` 入口确认

经全仓检索 `ai-workspace-xstream/xconnect-app`（`main` `b6ae6d1`），**零引用 `console.svc.plus`**：
- `lib/screens/login_screen.dart:40-42`：已构造 `https://xconnect.svc.plus/register?returnTo=/register/complete`（外链打开）。
- `lib/screens/login_screen.dart:739-742`：Web OAuth 回调已构造 `https://xconnect.svc.plus/api/auth/token/exchange?provider=...&return_to=/register/complete`。
- `lib/services/subscription_guidance.dart:9-12`：已指向 `https://xconnect.svc.plus/panel/subscription`。
- `lib/services/session/session_manager.dart:147` 与对应单测均已锁定 `xconnect.svc.plus`。

**结论**：用户此前落到 `console.svc.plus/register/complete` 纯粹由 Portal `publicEntry.ts` 的 307 导致，**`xconnect-app` 零改动**。

---

## 六、R3：现有未提交工作区只读基线差距分析

目标工作区：`/Users/shenlan/workspaces/portal-register-complete-ux`（分支 `feat/register-complete-ux`，基于 `e6b61a33`）
- 修改（5 个文件）：`RegisterContent.tsx`、`RegisterContent.test.tsx`、`register/complete/page.tsx`、`register/complete/page.test.tsx`、`panel/layout.tsx`
- 新增未跟踪（2 个文件）：`src/lib/xconnect-return-notice.ts`、`src/components/auth/XConnectReturnNoticeModal.tsx`

### 6.1 已满足项（可保留复用）

- `RegisterContent.tsx` 移除了早期 return 死胡同，改为调用 `/api/auth/login` 并写入 `sessionStorage` pending 标记，目标为 `/panel`。
- `XConnectReturnNoticeModal.tsx` 实现了无障碍中英双语一次性弹窗（`role="dialog"`、`aria-modal`、`Escape`/遮罩/按钮关闭）。
- `register/complete/page.tsx` 移除了静态白卡，并在 `hasSeenXConnectReturnNotice()` 为 true 时跳过弹窗跳转 `/panel`。
- `panel/layout.tsx` 在 `user` 解析后消费 pending 标记，并在移动与桌面两套外壳下渲染弹窗。

### 6.2 尚存 6 项 R1 细节缺口 / 风险

| # | 严重度 | 缺口位置与现象 | 修复要求 |
| --- | --- | --- | --- |
| 1 | **P0 关键** | `RegisterContent.tsx:620`（`router.push("/panel")`）与 `register/complete/page.tsx:21,30`（`router.replace("/panel")`）使用跨 SSR boundary 软导航 | 改为整页文档导航 `window.location.assign("/panel")` / `window.location.replace("/panel")`，否则 Cloudflare 分离构建会静默卡死 |
| 2 | **P1 高** | `panel/layout.tsx:74` 直接调用 `consumeXConnectReturnNoticePending()` 而未检查 `hasSeenXConnectReturnNotice()`；且 `markXConnectReturnNoticeShown()` 仅在关闭时触发 | 消费前先判定 `!hasSeenXConnectReturnNotice()`；明确首次展示或关闭时的已读标记时机，杜绝重复弹窗 |
| 3 | **P1 高** | `RegisterContent.tsx:598-609` 在 `/api/auth/login` 失败或返回 `needMfa` 时直接跳 `/login?redirect=/panel`，**未写入 pending 标记** | 跳往 `/login?redirect=/panel` 前先调用 `markXConnectReturnNoticePending()` |
| 4 | **P1 中** | 若用户通过 OAuth `return_to=/register/complete` 或登录页 tab 切换落到 `/login?redirect=/register/complete`，`LoginContent.tsx:139` / `LoginForm.tsx:279,289` / `OAuthEmailBinding.tsx:73-75` 会先中转到 `/register/complete`（多一跳且闪现“正在跳转到用户中心...”） | 拦截 `redirect === "/register/complete"`，直接写入 pending 并整页跳转 `/panel` |
| 5 | **P1 高** | `sessionStorage` 严格按 origin 隔离；若 R1 单独上线而 R2 未同步消除 307，`xconnect.svc.plus` ↔ `console.svc.plus` 会静默丢失 `xconnect_return_notice_pending` | R1 与 R2 需协同发布，或在验收前明确域名同源保证 |
| 6 | **P2 中** | 缺少关键单元测试覆盖：`PanelLayout` 消费/抑制弹窗（移动端+桌面端）、弹窗键盘 `Escape`/遮罩关闭、`xconnect-return-notice.ts` 存储异常边界 | 补齐对应 Vitest / Testing Library 单测 |

### 6.3 R2 全部缺失项

当前工作区**未包含任何 R2 改动**：
1. `src/lib/publicEntry.ts:42-53` 仍把 `xconnect.svc.plus` 307 到 `console.svc.plus`（同时破坏移动端 `useXConnectMobile()` 判定）。
2. `src/middleware.test.ts` 仍断言旧的跨域名 307。
3. `src/lib/consoleNavigation.ts` / `BoundaryLink.tsx` 缺少 `XCONNECT_HOST` host-aware 保护。
4. `src/app/panel/layout.tsx:61` 退出登录仍硬编码 `${XCONNECT_ORIGIN}/login`；`src/app/panel/components/Header.tsx:122` `/` 链接在 `console.svc.plus` 上死循环。
5. `src/app/api/auth/{login,mfa/verify,session}/route.ts` 与两处登出/重置清 Cookie 仍未修复 `resolveForwardedHost` / `requestHost`。

### 6.4 后续处置建议

**明确禁止直接合入当前半成品分支 `feat/register-complete-ux`。** 建议基于 `portal` 最新 `main` 保留并迁移 `xconnect-return-notice.ts` 与 `XConnectReturnNoticeModal.tsx` 等有效结构，补齐 6 项 R1 缺陷与单测（Phase 1），并在同轮或紧接的独立 PR 中完成 R2 域名分离（Phase 2），确认端到端同域连续性后一并验收放行。

---

## 七、分阶段任务拆解（UX-Only Task Breakdown）

每阶段均遵循小步快跑与可独立回滚原则。所有任务严守红线：**仅改善用户体验与既有路由/状态一致性，不新增产品功能、不改后端 API、不改 Core API v1**。

| 阶段 | 任务目标体验改善点 | 涉及仓库与文件 | 前置依赖 | 非功能增强红线 | 验收标准 |
| --- | --- | --- | --- | --- | --- |
| **Phase 0 · 线上前置核查** | 消除域名切换与发布盲区，保障证书与回跳安全 | 只读核查：`prod-k3s-v6`（`console-tls` 续期、`location /` 静态遮蔽）、`gitops`（`RUNTIME_DASHBOARD_URL`、Vault `account.yaml` `ALLOWED_ORIGINS`）、隔离环境基线记录 | 无 | 不改生产配置、不触碰机密明文输出 | 确认 `*.svc.plus`（`2027-01-05` 到期）自动续期机制正常；确认无静态文件遮蔽 `/login` / `/register/complete` / `/panel`；确认 `RUNTIME_DASHBOARD_URL` 与 `ALLOWED_ORIGINS` 是否需要调整并留档 |
| **Phase 1 · R1 `/register/complete` 体验修复** | 消除注册后静态死胡同与软导航卡住；保证自动登录、失败/MFA、OAuth 与直访场景下一次性弹窗准确不丢不重 | `shipyard-kit/portal`：`RegisterContent.tsx`、`register/complete/page.tsx`、`panel/layout.tsx`、`LoginContent.tsx`、`LoginForm.tsx`、`OAuthEmailBinding.tsx`、`xconnect-return-notice.ts`、`XConnectReturnNoticeModal.tsx` 及对应单测 | Phase 0 确认；建议从 `portal-register-complete-ux` 迁入有效文件并补齐 6 项缺口 | 不改 `/api/auth/register`、`/api/auth/login` 接口契约；不新增弹窗外产品功能 | 全路径均整页跳转 `/panel`（零跨 boundary `next/link` 或 `router.push`）；`check-boundary-links.mjs` 通过；`PanelLayout`（移动+桌面）、弹窗键盘/遮罩及存储异常单测全绿 |
| **Phase 2 · R2 域名分离与大厅中性化** | 让 XConnect 用户全程停留在 `xconnect.svc.plus`（恢复移动端简化壳）；让 `console.svc.plus` 成为产品中性大厅（修复退出跳转与主页死循环）并修正 Cookie 域卫生 | `shipyard-kit/portal`：`publicEntry.ts`、`middleware.test.ts`、`use-public-navigation.ts`（核验）、`consoleNavigation.ts`、`BoundaryLink.tsx`、`panel/layout.tsx:61`、`panel/components/Header.tsx:122`、`api/auth/{login,mfa/verify,session}/route.ts`、`api/auth/password/reset/mfa/route.ts`、`seoHostPolicy.ts:84` | Phase 0；建议与 Phase 1 协同上线（避免 origin 隔离导致 R1 丢 `pending`） | 不改 `xconnect-app`；不改 `accounts` 接口；保留 `X-Robots-Tag: noindex, nofollow` 与 `xworktech.com` → `console.svc.plus` 既有规则 | `xconnect.svc.plus` 上 `/login`、`/register*`、`/panel*` 不再 307 至 `console.svc.plus`；`console.svc.plus` 退出回同域 `/login` 且点击“返回主页”无死循环；OpenNext boundary 构建通过；`middleware.test.ts` 全绿 |
| **Phase 3 · GitOps / Playbooks 配置与拨测对齐** | 让发布门禁、拨测与遗留配置与 `xconnect.svc.plus` 真实入口对齐，防止未来回归 | `cloud-neutral-infra/gitops`：`canary-console.yaml`、`observability-prod/{agent-release,datakit-helmrelease}.yaml`、`topology/prod/*/runtime-topology.yaml`（视需要标注）；`cloud-neutral-infra/playbooks`：`roles/vhosts/accounts_service/defaults/main.yml` | Phase 2 方案定稿（或与 Phase 2 发布同步） | 不动 `frontend-router`；不动 `artifacts` chart；不改 `xconnect-product-route.yaml` 与 Nginx 现有透传行为；若接入 Fluxgate 严禁代理动态 auth/panel/api 路径 | Canary 与黑盒拨测覆盖 `xconnect.svc.plus` `/login`、`/register/complete`、`/panel` 并验证返回域一致无 307 跳走；`playbooks` 默认白名单含 `https://xconnect.svc.plus` |
| **Phase 4 · 端到端 UX 验收与回滚预案** | 验证真实用户在移动端、桌面端、App 与 Web 下的完整连续体验 | 隔离环境/生产灰度验收（无代码改动）：记录 `curl -sI` 跳数表、手机+桌面录屏/截图、回滚演练清单 | Phase 1 + Phase 2 部署至验证环境 | 严禁在验收阶段顺手叠加新功能或改核心契约 | ① 手机端与桌面端从 `xconnect.svc.plus` 与 `xconnect-app` 注册→自动登录→`/panel`→一次性弹窗→关闭刷新不再出现；② OAuth、MFA 与自动登录失败手登后弹窗不丢；③ `console.svc.plus` 大厅退出与首页链接无异常；④ 回滚只需回退 `web-saas-console` 镜像版本即可完整恢复 |

### 关联文档

- [云中立 SaaS 平台架构与演进白皮书](cloud-neutral-saas-architecture-whitepaper.zh.md)（架构总纲与重命名目标文档）
- [Core API v1 全量路由、SSR 与后端 API 动态盘点清单](core-api-v1-surface-inventory.zh.md)（`auth` / `console` SSR boundary 权威盘点）
- [Shipyard 首期 · XConnect 个人首次订阅与开通](xconnect-first-subscription.zh.md)（首购流程验收联动）
