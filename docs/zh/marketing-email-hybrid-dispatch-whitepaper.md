# `marketing-email-service` 混合调度架构设计：Cloudflare Workers 主执行 + VPS/K3s Go 独立兜底（基于 Fluxgate `hybrid_proxy`）

> **文档状态**：架构设计提案（Read-Only Architecture Design）  
> **目标范围**：`ai-workspace-services/marketing-email-service`、`fluxgate-hybrid-fallback`、`gitops/services/prod-k3s-v6`、`ai-workspace-services/accounts`  
> **前置约束**：不修改任何仓库文件；遵循 `xworkmate-email-delivery` 双平面约束（DNS 先于凭据、单条 SPF、Vault 仅存敏感凭据）。

---

## 1. 当前状态与约束（已验证事实 vs 未验证假设）

### 1.1 已验证事实（基于仓库源码与 GitOps 配置）

1. **`accounts` 仍在生产环境承担全部营销邮件与引导序列工作负载**：
   - 在 `gitops/services/prod-k3s-v6/web-saas-prod/helmrelease.yaml`（第 215–218 行）中，`accounts` 容器配置了：
     - `ACCOUNTS_ENABLE_LEGACY_MARKETING_EMAIL_ROUTES: "true"`
     - `ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER: "true"`
     - `ACCOUNTS_MARKETING_EMAIL_POLL_INTERVAL: "60s"`
   - 在 `ai-workspace-services/accounts/cmd/accountsvc/main.go`（第 1429–1430 行）中，这两个环境变量的默认值均为 `true`。
   - 在 `accounts/api/email_campaigns.go` 中，`startEmailWorker()`（第 474–514 行）每隔 `pollInterval`（默认 `60s`）启动一次 `45s` 超时上下文，分页扫描 `users`（每页 100 条）执行 `enrollEmailOnboarding()`，再调用 `dispatchEmailBatch(ctx, 10)` -> `processEmailDelivery()` 通过同步 `SMTP` 发送；`knowledge/docs/.../PROD-K3S-V6-Accounts纯净回归与非核心服务双形态拆分规划.md` 记录了该循环曾导致 `33.2s` 扫表阻塞并拖累 `/readyz` 探针返回 `503`。
2. **`marketing-email-service` 已完成独立 Go 服务代码脚手架，但尚未部署至 `prod-k3s-v6`**：
   - `ai-workspace-services/marketing-email-service` 已包含完整入口（`cmd/marketing-email-service/main.go`）、离线 Ed25519 JWKS + `INTERNAL_SERVICE_TOKEN` 鉴权（`internal/auth/verifier.go`）、GORM PostgreSQL 存储与租约状态机（`internal/marketing/store.go`、`models.go`）、后台轮询投递器（`internal/marketing/worker.go`）、HTTP 路由（`internal/marketing/handlers.go`）及 STARTTLS/Implicit TLS SMTP 发送器（`internal/marketing/mailer.go`）。
   - 在 `gitops/services/prod-k3s-v6/` 下检索 `marketing-email` 结果为空：**生产 K3s 集群与 Traefik / Fluxgate 路由目前均尚未部署 `marketing-email-service`**。
   - **关键历史决策冲突**：`marketing-email-service/README.md`（第 7–8 行）与 `knowledge` 规划文档（2026-11-27）此前明确约定该服务为“纯 Go 自部署（不开 Cloudflare Worker）”，理由是“CF Worker Free 缺乏原生 TCP SMTP（587/465）且无免费 Queues”。本文档即针对“**是否以及如何在保留 Go 独立兜底的前提下引入 Cloudflare Workers 主执行模式**”给出完整的混合调度架构设计。
3. **事务邮件与营销邮件的边界已清晰隔离**：
   - 注册验证码、邮箱验证、密码找回、MFA 恢复等强实时事务邮件永久保留在 `accounts` 内直连 SMTP（`xworkmate-email-delivery/SKILL.md`、`marketing-email-service/README.md`）。
   - `marketing-email-service` 仅负责营销活动（`email_campaigns`）、注册后引导序列（`email_onboarding_steps`）、用户偏好与 RFC 8058 一键退订（`email_preferences`、`email_preference_tokens`、`email_preference_events`）、退信/投诉抑制表（`email_suppressions`）及发件人合规页脚配置（`email_management_settings`）。
4. **共享 PostgreSQL 与 Vault / Cloudflare 基础设施已就绪但存在最小权限债务**：
   - `prod-k3s-v6` 共享数据库为 `postgresql-postgresql.postgresql-prod.svc.cluster.local:5432`（库名 `account`）。
   - `web-saas-prod/cloudflared-pg-tunnel.yaml` 已部署 `cloudflared`（`cloudflared-pg-tunnel`）对接 Cloudflare Hyperdrive（注释标明用于 `xconnect-controller-pg` / `pg-xconnect-prod.svc.plus`）；同时 `knowledge` 文档亦提及通过 `jp-xconnect-gateway-01`（`10.67.0.1`）-> `prod-k3s-v6 xconnect-one`（`10.67.0.2:5432`）的 Tunnel/VPC 方案。
   - 现有 `web-saas-prod/helmrelease.yaml` 中 `accounts`、`billing`、`xconnectController` 仍使用 `POSTGRES_USER: postgres` 超级用户（尽管 `postgresql-prod/vault-secrets.yaml` 已建立 `admin` / `operator` / `auditor` 三权分立凭据）。
5. **Fluxgate 双形态混合调度已在 `ingress-prod` 生产运行**：
   - `gitops/services/prod-k3s-v6/ingress-prod/fluxgate-helmrelease.yaml` 已采用 `hybrid_proxy`（`mode weighted_failover`、`daily_budget`、`fallback_on_status`、`fallback_on_header`、`retry_safe_methods GET HEAD OPTIONS`）调度 `xconnect-controller`、`portal-public-config`、`task-session-orchestrator`、`xworkmate-profile-bridge` 和 `content-service`。
   - `fluxgate-noncore-routes.yaml` 等明确指出：**Traefik v3 中 ClusterIP Service 禁止配置 `spec.healthCheck` / `spec.failover.service.healthCheck`**，故障转移依赖 K8s `readinessProbe` 与 `errors.status: ["502-504"]`。
6. **Cloudflare DNS 邮箱记录现状（`gitops/resources/*/prod/cloudflare/email-dns.yaml`）**：
   - `xworktech.com`：已配置 Google Workspace MX、单条 `include:_spf.google.com`、已填充 `google._domainkey.xworktech.com` DKIM 公钥、DMARC 为 `v=DMARC1; p=none; rua=mailto:security@xworktech.com; adkim=s; aspf=s`。
   - `svc.plus`：作为 `xworktech.com` 的 Google Workspace 域名别名，已配置 MX 与 `include:_spf.google.com`，但 **`google._domainkey.svc.plus` 的 `content: ""` 仍为空**，且无 `resend` 块（因为历史上 Resend 从未完成域验证）。

### 1.2 未验证假设（需在实施前由人工或环境核实）

| 编号 | 未验证假设 | 对架构的影响 | 验证方式 |
| :--- | :--- | :--- | :--- |
| **A1** | Cloudflare 账号当前处于 **Workers Free** 还是 **Workers Paid（$5/月）** | Free 方案 `10ms` CPU 与 `10k ops/day` Queues 会限制 Worker 端批量派发与长耗时 SQL | 检查 Cloudflare Dashboard 计费计划与 `prod/serverless/cloudflare` 配额 |
| **A2** | 是否批准引入第三方 HTTP 邮件 API（如 **Resend**）或启用 **Gmail REST API** | 若仅允许 `smtp.gmail.com:587`，Worker 主路径不应承载直连 SMTP 发送 | 产品与安全评审决策（见第 5、10 节） |
| **A3** | Go 独立兜底服务部署在 **K3s `web-saas-prod`** 还是 **独立海外 VPS** | 影响 Fluxgate 上游地址（ClusterIP `svc.cluster.local:80` vs VPS HTTPS/WireGuard 内网地址）及 `cloudflared` 链路 | 确认集群内存余量（`prod-k3s-v6` 单节点剩余 RAM vs 外部 VPS） |
| **A4** | `cloudflared-pg-tunnel`（`web-saas-prod`）与 `xconnect-one` 转发何者为当前现网生效的 Hyperdrive 隧道 | 决定 Hyperdrive 配置所绑定的 Tunnel ID / VPC Service 目标 | 检查 Cloudflare Zero Trust Tunnels 与 Hyperdrive Config |
| **A5** | 线上 `account` 库是否已完成全部 9 张营销表的迁移与索引创建（尤其 `email_recipient_leases`） | 若未建表或缺少联合索引，Hyperdrive 查询易触及 60s 超时 | 由 `operator`/`auditor` 只读核查 PG `\dt email_*` 与执行计划 |

---

## 2. 职责拆分（CF Worker 主执行 vs VPS/K3s Go 独立兜底）

基于 Cloudflare Workers 运行时能力边界与 `marketing-email-service` 的工作负载特征，**不能将全部逻辑照搬至 Worker**，而应按“**I/O 边缘化、重状态/SMTP 下沉**”原则划分执行面：

### 2.1 Cloudflare Worker（主执行面：`marketing-email-edge`）

适用于**低 CPU、短事务、面向公网用户/后台轻量管理、以及通过 HTTP Email API 异步发信**的场景：

1. **公网自服务与合规端点（高并发/低延迟/面向终端用户）**：
   - `GET /api/auth/email-preferences`（支持 `?key=<opaque_token>` 或 `Bearer`/`xc_session` JWT）
   - `PUT /api/auth/email-preferences`（带乐观锁 `version` CAS + 写入 `email_preference_events` 审计事件）
   - `POST /api/auth/email-unsubscribe`（RFC 8058 One-Click Unsubscribe，幂等置空所有营销订阅并记录审计事件）
   - 必须保留隐私响应头：`Cache-Control: no-store`、`Referrer-Policy: no-referrer`、`X-Robots-Tag: noindex, nofollow`。
2. **Root 管理面轻量 CRUD（离线 JWKS 验签 + Hyperdrive 短查询）**：
   - `GET/POST/PUT /api/auth/admin/email-campaigns`、`POST .../cancel`
   - `GET /api/auth/admin/email-campaigns/:campaignId/deliveries`
   - `POST /api/auth/admin/email-deliveries/:deliveryId/retry`、`.../confirm-accepted`
   - `GET/PUT /api/auth/admin/email-onboarding`、`.../email-onboarding/:stepId`
   - `GET/PUT /api/auth/admin/email-suppressions`
   - `GET/PUT /api/auth/admin/email-management`、`POST .../preview`
   - `POST /api/internal/marketing-email/onboarding/enroll`（单用户注册后实时写入最多 3 条 `email_deliveries`）
   - 注：Worker 端使用 WebCrypto (`crypto.subtle.importKey('jwk', ...)`) 拉取并缓存 `ACCOUNTS_JWKS_URL`（Ed25519），并通过 Hyperdrive 查询 `users` 与 `account_quota_states` 校验 `active`、`suspended`、`role=root` 与 `ReadOnly`。
3. **轻量级派发编排（仅限启用 HTTP Email API 时）**：
   - **Cron Triggers**（`scheduled()`，最高精度 `* * * * *` 即每分钟 1 次，对齐 `MARKETING_EMAIL_POLL_INTERVAL=60s`）：每次认领有界小批量（如 `limit=5`~`10` 条到期 `email_deliveries`），通过 `fetch()` 调用 HTTP Email API（如 Resend / Gmail REST API）投递并回写状态。
   - **Cloudflare Queues（可选增强，推荐 Paid 计划）**：Worker 将已认领或新入队的 `delivery_id` 推送至 Queue，由 Consumer 异步逐批发送并利用 Queue 内置指数退避与死信队列（DLQ）。

### 2.2 VPS / K3s Go 独立服务（兜底与重状态执行面：`marketing-email-service`）

以下工作负载**必须**保留在 VPS 或 K3s Go 独立服务上（即使主路线启用 CF Worker）：

1. **原生 TCP SMTP（`:587` STARTTLS / `:465` Implicit TLS）投递**：
   - 尽管 Cloudflare Workers `connect()`（`cloudflare:sockets`）技术上允许连接端口 `587`（`secureTransport: "starttls"` + `socket.startTls()`）和 `465`（`secureTransport: "on"`），仅屏蔽端口 `25`（[Cloudflare TCP Sockets Docs](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/)），但在 Worker 中直接跑 `smtp.gmail.com:587` 存在四重致命缺陷：
     1. 每次 Worker 调用无持久 SMTP 连接池，必须完整执行 TCP + `EHLO` + `STARTTLS` + TLS 握手 + `AUTH PLAIN` + `DATA` + `QUIT`，在 Free 计划 `10ms` CPU 上极易超时；
     2. 共享 Cloudflare 边缘出口 IP 易触发 Gmail 反垃圾风控或 `proxy request failed` 拒绝连接；
     3. 无法复用 Go 标准库 `net/smtp` + `textproto.Error` 对 `4xx`/`5xx` 状态码的精确分级；
     4. 与 `xworkmate-email-delivery` 要求固定 `tls.mode = starttls` + 固定可信源站出口 IP 的最佳实践冲突。
   - **结论**：只要投递通道仍使用 `smtp.gmail.com:587`，真实 SMTP 发送**必须**由 Go `marketing-email-service` 执行。
2. **大规模受众扫描与活动物化（Audience Scan & Materialization）**：
   - `POST /api/auth/admin/email-campaigns/:campaignId/preview` 与 `.../launch` 中的 `CollectEmailRecipients()` 需全表分页遍历 `users`（每页 200 人，上限 10,000 收件人），逐人校验 `network_team_members`、`network_teams`、`subscriptions`、`finance_invoices` 联合延迟查询（`ReferralExtensionEnd`）、`email_suppressions`、`email_blacklist`、`email_preferences` 与 `EmailFrequencyAvailable`，并在 `launch` 时批量插入最多 10,000 条 `email_deliveries`。
   - 该路径子请求数与查询次数远超 Free 计划 `50 subrequests` 与 `10ms CPU`，且单次请求极易突破 Hyperdrive **60 秒单查询/语句时长上限**（[Hyperdrive Limits](https://developers.cloudflare.com/hyperdrive/platform/limits/)），因此默认必须直落 Go 源站。
3. **写密集型全表引导对账与租约清扫循环（Onboarding Reconciliation & Lease Sweep）**：
   - `RunTick()` 中的 `ListUsersPage(ctx, after, 100)` + `EnrollEmailOnboarding`（每次 100 用户批量检查与插入）属于后台周期性高 DB 写负载，不应消耗 Cloudflare Hyperdrive 每日 `100k` 查询配额（Free）或 Workers 请求配额。
4. **全端点确定性兜底（Full-Surface Fallback）**：
   - 当 CF Worker 触发 `daily_budget` 软熔断、Hyperdrive/Tunnel 抖动、或返回 `429`/`5xx`/`522`/`524` 时，Go `marketing-email-service` 无缝接管所有 HTTP 与后台调度流量。

### 2.3 路由职责归属总表

| 能力 / 路由 | 主执行面 | 兜底 / 固定源站 | 原因与约束 |
| :--- | :--- | :--- | :--- |
| `GET/PUT /api/auth/email-preferences` | **CF Worker** | Go 独立服务 | 用户自服务读多写少、短事务 + `version` CAS |
| `POST /api/auth/email-unsubscribe` | **CF Worker** | Go 独立服务 | RFC 8058 幂等退订，边缘高可用（即使 K3s 短暂维护也可退订） |
| `GET/POST/PUT /api/auth/admin/email-campaigns*`（除 preview/launch） | **CF Worker** | Go 独立服务 | 轻量 CRUD + JWKS 离线验签 |
| `POST .../email-campaigns/:id/preview` & `.../launch` | **Go 独立服务（直落）** | — | 全表受众扫描（最高 10k 用户）+ 大事务批量插入 |
| `GET/PUT /api/auth/admin/email-onboarding*`, `suppressions`, `management*` | **CF Worker** | Go 独立服务 | 轻量管理面读取与配置更新 |
| `POST /api/auth/admin/email-dispatch`, `POST /api/internal/marketing-email/dispatch` | **Go 独立服务**（SMTP 模式） / **CF Worker**（HTTP API 模式） | Go 独立服务 | 取决于选定投递通道；SMTP 必须留在 Go |
| `POST /api/internal/marketing-email/onboarding/enroll` | **CF Worker** | Go 独立服务 | 单用户注册触发，最多写入 3 行 |
| 后台定时扫表（`EnrollEmailOnboarding` 全量对账） | **Go 独立服务** | — | 避免占用 Hyperdrive 查询配额 |
| 后台投递（`DispatchBatch`） | **双活 / 模式切换**（Worker Cron/Queue 走 HTTP API；或纯 Go `StartWorker` 走 SMTP） | Go 独立服务 | 通过 `email_recipient_leases` 互斥防重发 |

---

## 3. Fluxgate 混合路由、健康检查与故障转移

### 3.1 K3s 入口与 Fluxgate 双层协同拓扑

遵循 `fluxgate-hybrid-fallback/docs/roadmap-v0.3.0.md` 特性 6 规范：**Fluxgate 是 `traefik-ingress` 的非侵入式增强插件，绝不替代 `traefik-ingress`**。

```mermaid
flowchart LR
    Client["公网客户端 / Admin Console / Mail Client"] -->|"HTTPS 443 (accounts.svc.plus)"| Traefik["traefik-ingress (ingress-prod)<br/>IngressRoute priority=250"]
    
    Traefik -->|"TraefikService failover<br/>(errors: 502-504)"| Fluxgate["Fluxgate (ingress-prod)<br/>Pingora HTTP :8080 (<25MiB RSS)"]
    Traefik -.->|"Fluxgate 异常/Pod未就绪/502-504<br/>自动直落 Fallback"| GoSvc["Go marketing-email-service<br/>(K3s ClusterIP 或 VPS 上游)"]

    Fluxgate -->|"重路径直连 (preview/launch/dispatch)"| GoSvc
    Fluxgate -->|"hybrid_proxy (weight 100, daily_budget 85000)<br/>HTTPS + SNI + Host 重写"| CFW["CF Worker Primary<br/>(marketing-email-edge.*.workers.dev)"]
    Fluxgate -->|"weight 0 fallback / 429,5xx,522,524 /<br/>X-Marketing-Fallback=origin-go"| GoSvc
```

> [!IMPORTANT]
> **Traefik v3 ClusterIP 探针约束（已验证）**：  
> `fluxgate-noncore-routes.yaml` 与 `fluxgate-console-routes.yaml` 明确标注：**Traefik v3 禁止在 `TraefikService` 的 ClusterIP Service 上配置 `spec.failover.service.healthCheck`**。因此，`traefik-ingress` -> `fluxgate` 的高可用依赖：
> 1. Kubernetes 原生 `readinessProbe`（`GET /healthz`）将异常 Fluxgate Pod 从 EndpointSlice 中摘除；
> 2. `TraefikService` 配置 `errors.status: ["502-504"]`，当 Fluxgate 不可达或返回 502–504 时由 Traefik 透明回落至 Go `marketing-email-service`（在波段切换过渡期内 fallback 甚至可临时指向 `web-saas-accounts:80`）。

### 3.2 健康检查端点契约（`/healthz` 与 `/readyz`）

| 组件 | `/healthz`（Liveness / Traefik 探活） | `/readyz`（Readiness / 依赖校验） | 失败表现 |
| :--- | :--- | :--- | :--- |
| **Fluxgate (`ingress-prod`)** | `respond "ok" 200`（Pingora 进程存活） | K8s `readinessProbe` -> `:8080/healthz` | Pod 摘除，Traefik `TraefikService` 直落 `fallback` |
| **CF Worker (`marketing-email-edge`)** | 返回 `200 {"status":"ok","executor":"cf-worker","mode":"http-api\|api-only"}` | 检查 `env.HYPERDRIVE`（`SELECT 1`，超时 1.5s）+ JWKS 可用性 + Email API Key 存在性；不可用返回 `503` 并附带 `X-Marketing-Fallback: origin-go` | Fluxgate 命中 `503` 或 `X-Marketing-Fallback=origin-go` 自动回落 Go（幂等请求）或触发被动熔断 |
| **Go `marketing-email-service`** | `handlers.go:78` 返回 `200 {"status":"ok","senderReady":bool,"workerEnabled":bool}` | `handlers.go:89` 执行 `Store().Ping(2s)`，DB 不可达返回 `503 {"status":"not_ready","database":"unavailable"}` | K8s 将 Pod 标记 `NotReady`，不接入流量 |

### 3.3 Fluxgate 声明式配置设计（`Fluxgatefile` + `TraefikService`）

#### A. `gitops/services/prod-k3s-v6/ingress-prod/fluxgate-marketing-email-routes.yaml`（概念设计）
- `IngressRoute` 匹配 `Host(\`accounts.svc.plus\`)` 且路径为：
  - `Path(\`/api/auth/email-preferences\`)`
  - `Path(\`/api/auth/email-unsubscribe\`)`
  - `PathPrefix(\`/api/auth/admin/email-\`)`
- `priority: 250`（高于 `prod-platform-routes` 中 `accounts` 默认兜底路由的默认优先级，也高于旧路由）。
- 指向 `TraefikService` `fluxgate-marketing-email-failover`：
  - 主服务：`fluxgate:8080`
  - 兜底服务：`web-saas-marketing-email.web-saas-prod.svc.cluster.local:80`（若 Go 服务在外部 VPS，则通过 `ExternalName` 或 Traefik `ServersTransport` HTTPS 指向 VPS 内网/公网端点）
  - `errors.status: ["502-504"]`

#### B. `fluxgate-helmrelease.yaml` 内 `accounts.svc.plus` 站点块扩展（概念设计）
```caddyfile
# 1) 重计算/大事务/SMTP直发路径：直接锁定 Go 独立源站（防止 Hyperdrive 60s 超时与 Worker 10ms CPU 截断）
@marketing_origin_only path /api/auth/admin/email-campaigns/*/preview /api/auth/admin/email-campaigns/*/launch /api/auth/admin/email-dispatch /api/internal/marketing-email/dispatch
handle @marketing_origin_only {
    reverse_proxy http://web-saas-marketing-email.web-saas-prod.svc.cluster.local:80
}

# 2) 边缘优先双形态混合路径：偏好/退订 + 轻量管理 CRUD + 单用户入队
@marketing_dual path /api/auth/email-preferences /api/auth/email-unsubscribe /api/auth/admin/email-campaigns* /api/auth/admin/email-deliveries* /api/auth/admin/email-onboarding* /api/auth/admin/email-suppressions /api/auth/admin/email-management* /api/internal/marketing-email/onboarding/enroll
handle @marketing_dual {
    hybrid_proxy {
        mode weighted_failover
        sticky_key header(Authorization)
        retry_safe_methods GET HEAD OPTIONS

        upstream cf_worker https://marketing-email-edge.manbuzhe2008.workers.dev {
            weight 100
            rewrite_host marketing-email-edge.manbuzhe2008.workers.dev
            header_up X-Forwarded-By fluxgate-hybrid
            connect_timeout 1500ms
            read_timeout 5000ms
            daily_budget 85000
            fallback_on_status 429 500 501 502 503 504 522 524
            fallback_on_header X-Marketing-Fallback=origin-go
        }

        upstream go_origin http://web-saas-marketing-email.web-saas-prod.svc.cluster.local:80 {
            weight 0
            role fallback
            connect_timeout 2000ms
            read_timeout 15000ms
        }
    }
}
```

### 3.4 熔断与非幂等写方法安全边界（关键细节）

核查 `fluxgate-hybrid-fallback/src/hybrid/mod.rs` 第 68–95 行及 `roadmap-v0.3.0.md` 第 574–576 行可知：
1. **单次透明回切仅限幂等方法**：`hybrid_proxy` 默认 `retry_safe_methods` 为 `GET HEAD OPTIONS`。当 `cf_worker` 返回 `429`/`5xx`/`522`/`524` 或 `X-Marketing-Fallback: origin-go` 且尚未写出响应头时，Fluxgate 对幂等方法自动回切 `go_origin`，同时触发被动熔断器（`Open -> Half-Open`）并将后续新请求直接导入 `go_origin`。
2. **`POST` / `PUT` 写请求严禁盲目二次重放**：`POST /api/auth/admin/email-campaigns`（创建草稿）若在 CF Worker 已写入 PG 后响应超时，盲目重放会导致重复创建草稿。因此：
   - 写请求若遭遇网络断开，**不在请求内跨源重放**，而是依靠被动熔断器在故障发生后将**下一个请求**切至 `go_origin`；
   - **唯一例外**：`POST /api/auth/email-unsubscribe` 底层 SQL 是幂等 `ON CONFLICT (user_id) DO UPDATE`，但为了保持规范一致，仍建议保留 `retry_safe_methods GET HEAD OPTIONS`，仅依靠被动熔断与客户端重试，或在确认幂等性后显式评估是否纳入 `POST /api/auth/email-unsubscribe`（当前 Fluxgate `retry_safe_methods` 按 HTTP Method 粒度配置，不按路径区分，故**保持 `GET HEAD OPTIONS` 最安全**）。
3. **日配额软熔断（`daily_budget 85000`）**：为 Workers Free `100,000 req/day` 留出 `15,000/day` 余量给 Cron Triggers、`/readyz` 探针与其他 Workers；达到 `85,000` 时 Fluxgate 自动将 `cf_worker` 有效权重归零，UTC `00:00` 自动恢复。

---

## 4. 双执行器并发安全（`email_recipient_leases` 与 CAS 状态机）

若同时存在两个潜在投递执行器（例如：Cloudflare Worker Cron/Queue 与 VPS/K3s Go Worker，或灰度期间并行运行），**防止同一用户收到重复营销邮件**完全依赖于共享 PostgreSQL 中的原子锁与 CAS 状态机（已在 `marketing-email-service/internal/marketing/store.go` 第 476–620 行及 `accounts/internal/service/email_campaigns.go` 第 346–449 行实现）。

### 4.1 共享状态机与两阶段租约流转

```mermaid
stateDiagram-v2
    [*] --> queued: NewEmailDelivery()<br/>dedupe_key 唯一约束
    queued --> processing: ClaimEmailDelivery()<br/>Txn: 抢占 email_recipient_leases(user_id) + CAS status IN ('queued','retry')
    retry --> processing: ClaimEmailDelivery()
    processing --> retry: 租约过期清扫 (lease_until < now)<br/>或 DeferEmailDelivery() / 临时错误(4xx)
    processing --> suppressed: 资格/同意/黑名单/频率校验不通过
    processing --> cancelled: 活动已取消 / 引导步骤已停用
    processing --> sending: MarkEmailSending()<br/>CAS: status='processing' AND lease_token=$tok AND lease_until>now<br/>+ 复核 suppression & consent version
    sending --> sent: FinishEmailDelivery('sent')<br/>写入 sent_at + 释放 lease
    sending --> retry: 确认未发出(SMTP 4xx / HTTP 429,503)<br/>attempts < 3 + 释放 lease
    sending --> failed: 确认永久拒收(SMTP 5xx / HTTP 400,422)<br/>或 attempts >= 3 + 释放 lease
    sending --> uncertain: 未知超时/崩溃 (lease_until < now)<br/>阻塞该用户后续营销发送 (uncertain > 0)
    uncertain --> sent: ConfirmEmailAcceptance()<br/>管理员或 Provider API 查询确认已投递
    uncertain --> retry: RetryEmailDelivery(ackUnknown=true)<br/>管理员人工确认未投递后重置
```

### 4.2 为什么双执行器并发运行不会导致重复发送？

1. **投递入队级去重（`email_deliveries`）**：
   - `dedupe_key` 唯一索引（`campaign:<campaign_id>:<user_id>` 或 `onboarding:<step_id>:<user_id>`）与复合唯一索引 `idx_email_delivery_identity (campaign_id, step_id, user_id)` 配合 `ON CONFLICT DO NOTHING`，保证同一个活动/引导步骤对同一用户永远只会生成一条投递记录。
2. **每用户并发互斥锁（`email_recipient_leases`）**：
   - `ClaimEmailDelivery` 在单个 PostgreSQL 事务中执行：
     ```sql
     INSERT INTO email_recipient_leases (user_id, token, expires_at)
     VALUES ($1, $2, $3)
     ON CONFLICT (user_id) DO UPDATE
       SET token = EXCLUDED.token, expires_at = EXCLUDED.expires_at
       WHERE email_recipient_leases.expires_at < $4;
     ```
   - 只有 `RowsAffected == 1` 的执行器才能继续更新 `email_deliveries`（`WHERE id = $1 AND status IN ('queued', 'retry') AND due_at <= $2`）。如果 Worker 与 Go 进程在同一毫秒扫描到同一批 `candidates`，PostgreSQL 行锁确保**只有一个事务能抢到租约并把状态改为 `processing`**，另一方收到 `ErrEmailQueueConflict` 并跳过该候选。
3. **发送前最后的栅栏（`MarkEmailSending` Fencing Token）**：
   - 即使执行器 A 在 `processing` 阶段卡顿超过 `2 分钟`（`lease_until` 过期），清扫逻辑会将其重置为 `retry` 并允许执行器 B 接管；当执行器 A 醒来尝试发送前，必须执行 `MarkEmailSending`，其 `WHERE id = $1 AND status = 'processing' AND lease_token = $2 AND lease_until > now()` 必定命中 `RowsAffected == 0` 而被原子拦截，**绝对不会在失去租约后发出邮件**。
4. **Hyperdrive 事务池兼容关键约束**：
   - 经由 Cloudflare Hyperdrive 连接 PostgreSQL 时，Hyperdrive 运行在 **Transaction Pooling（事务池）模式**（[How Hyperdrive Works](https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/)）。
   - `ClaimEmailDelivery`、`MarkEmailSending` 与 `FinishEmailDelivery` 全部依赖标准短事务与行级 CAS，**不使用**跨事务 `SET` 状态，也**不使用**会话级 `pg_advisory_lock`（Hyperdrive 明确不支持会话级咨询锁，且应保留驱动默认启用的 prepared statements）。
   - **安全前提**：CF Worker 单次请求/Cron 发送超时必须严格设置为 **`<= 25s`**（远小于 `lease_until` 的 `2 分钟`租期和 Hyperdrive `60s` 查询上限），保证发送逻辑不会跨过租约过期边界。

### 4.3 跨执行器 `uncertain` 状态处理

当前 Go 实现（`worker.go:645`）在遇到非 `textproto.Error` 的未知网络/超时错误时将状态标为 `uncertain`；任何用户只要有任意一条 `status = 'uncertain'` 记录，`EmailFrequencyAvailable()`（`store.go:448-453`）会立即冻结该用户所有后续营销邮件，直至通过 `confirm-accepted` 或 `retry (acknowledgeUnknown=true)` 人工解决。

在混合双执行器架构下，建议对 `email_deliveries` 增加两项非破坏性可观测字段（需先通过迁移脚本由 `operator` 添加，Worker/Go 向后兼容）：
1. **`executor_id` / `channel`**：记录由 `cf-worker:resend` 还是 `go-origin:smtp` 发起发送，避免运维在 Go 日志里找不到 Worker 发出的 `uncertain` 记录。
2. **`provider_message_id`**：
   - **HTTP Email API（如 Resend）的决定性优势**：调用 `POST /emails` 时携带确定性请求头 `Idempotency-Key: <delivery.id>:<attempts>`。若 Worker 在发送请求后超时进入 `uncertain`，后续**无需人工猜测**，Go 后台或 Worker 对账任务可用同一 `Idempotency-Key` 安全重试（Provider 保证幂等不重发），或通过 Provider API 查询投递回执后自动从 `uncertain` 收敛为 `sent`。
   - **SMTP 通道**：Gmail SMTP 无按 `Message-ID` 查询投递状态的 API，发生 `uncertain` 仍必须保留人工确认（`confirm-accepted`）门禁，禁止自动重试。

---

## 5. 投递通道对比及对 SPF / DKIM / DMARC 的影响

### 5.1 通道能力与 Cloudflare Workers 兼容性对比

| 维度 | Gmail SMTP (`smtp.gmail.com:587` STARTTLS) | Cloudflare Workers TCP `connect()` 直连 SMTP | Resend HTTP API (`fetch`) | Gmail REST API (`fetch` OAuth2) | MailChannels | Cloudflare Email Service (Email Sending) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **执行器适配** | **Go 独立服务专属** | 技术可行但**强烈不推荐** | **CF Worker 首选**（Go 亦可调用） | CF Worker / Go 均可 | 已淘汰免费方案 | 需 Paid 计划 |
| **协议与端口限制** | `net/smtp` + `STARTTLS :587`（已生产验证） | 端口 `25` 封禁；`:587` (`starttls`) 与 `:465` (`on`) 允许 | HTTPS `443` `fetch()` | HTTPS `443` `fetch()` | HTTPS `443` `fetch()` | Workers Binding `env.SEND_EMAIL.send()` / REST / SMTP |
| **Workers 计划限制** | 无 CF 限制（走 VPS/K3s 出口） | Free `10ms` CPU 易在 TLS+AUTH 握手超时；无连接池 | Free 可跑单封；批量建议 Paid | OAuth2 Token 缓存至 KV；批量建议 Paid | **2024-06-30 已终止 CF Workers 免费集成**，现需付费 | **Free 仅允许发往已验证自有邮箱**，无法发给外部用户 |
| **幂等性与 `uncertain` 对账** | 无 `Idempotency-Key`，超时必入 `uncertain` | 同左，且断流概率更高 | 支持 `Idempotency-Key` + Webhook 退信回写 `email_suppressions` | 返回 Gmail Message ID，但无标准发送幂等键 | 需付费套餐 | 提供投递事件，但受 Paid 门槛限制 |
| **日配额与成本** | Google Workspace 约 2,000 封/天（既有账号零增量成本） | 同左 + 易被 Gmail 反滥用拦截 | Free: 3,000 封/月（100/天）；Pro: $20/月 50k 封 | 受 Google Workspace 同一账号 2,000/天限额 | 付费起 | 需 Workers Paid ($5/月) + 额度计费 |
| **与 `xworkmate-email-delivery` 对齐度** | **100% 复用现有体系** | 违反固定可信出口与简洁 TLS 约束 | 需新增 ESP 凭据与 DNS 变更 | 复用 Google Workspace，无新 ESP，但需新增 OAuth2 凭据管理 | 不适用 | 需更换发信链路与 DNS 托管配置 |

### 5.2 对 DNS 平面（SPF / DKIM / DMARC）的影响分析

严格依据 `xworkmate-email-delivery/SKILL.md` 及现网 GitOps 声明（`gitops/resources/xworktech.com/prod/cloudflare/email-dns.yaml`、`gitops/resources/svc.plus/prod/cloudflare/email-dns.yaml`）：

1. **绝对规则：DNS 必须先于凭据生效**
   - 严禁在未完成 `gitops -> platform-ops-toolkit (configure-email-dns.yaml) -> playbooks (configure_email_dns.yml)` 对账之前，在 Worker 或 Go 服务中开启新通道发信。
2. **绝不发布第二条 `v=spf1` 记录（RFC 铁律）**：
   - `xworktech.com` 与 `svc.plus` 当前均只有单条 Google Workspace SPF（`include:_spf.google.com`）。
   - 若未来 Worker 采用 **Resend HTTP API**，**不得**新增第二条 `v=spf1` TXT 记录。推荐使用 **子域 Return-Path 隔离**（如 `bounce.xworktech.com` / `send.svc.plus` 作为 Resend 自定义发信域，其独立域配置 Resend 的 MX/SPF + DKIM），这样：
     - 根域名（`xworktech.com` / `svc.plus`）的 `v=spf1` 保持纯洁不动；
     - 若需根域发信对齐（`aspf=s`），则必须在 `email-dns.yaml` 中由对账器将所需 `include` 合并进唯一一条 `v=spf1` 记录。
3. **默认发件域已锁定为 `xworktech.com`（无需补齐 `svc.plus` DKIM）**：
   - `xworktech.com` 的 Google Workspace MX、单条 SPF（`include:_spf.google.com`）、`google._domainkey.xworktech.com` DKIM 公钥及 DMARC 均已完整配置。
   - 默认发件身份统一使用 `no-reply@xworktech.com`，**不将 `svc.plus` Google Workspace DKIM（`google._domainkey.svc.plus`）补齐作为上线前置阻塞项**；仅当未来额外引入非 Google ESP（如 Resend）时，才按子域 Return-Path 对账新增对应 ESP DKIM。
4. **采用 Gmail REST API 的 DNS 零改造优势**：
   - 如果未来在 VPS Go 代理侧启用 **Gmail REST API**（而非 Resend），发信出口仍是 Google Workspace 基础设施，**完全复用现网 `xworktech.com` Google MX + `include:_spf.google.com` + `google._domainkey`**，DNS 平面无需引入任何新 ESP。

---

## 6. 凭据流与最小权限数据库隔离

### 6.1 凭据注入双平面（严禁任何明文入 Git）

```mermaid
flowchart TB
    Vault["HashiCorp Vault KV v2 (vault.svc.plus)"]
    
    subgraph K8s["K3s / VPS Go 独立服务凭据流"]
        ESO["External Secrets Operator<br/>JWT Auth (jwt-prod-k3s-prod-k3s-v6)"]
        K8sSec["K8s Secret: marketing-email-secrets<br/>+ marketing-email-db-runtime"]
        GoApp["Go marketing-email-service"]
        ESO --> K8sSec --> GoApp
    end

    subgraph CF["Cloudflare Worker 凭据流"]
        CI["GitHub Actions OIDC<br/>(platform-ops-toolkit)"]
        CFSec["CF Worker Secrets (wrangler secret put)<br/>+ Hyperdrive Connection String"]
        Worker["CF Worker: marketing-email-edge"]
        CI --> CFSec --> Worker
    end

    Vault -->|"kv/data/prod/platform/smtp/google<br/>(platform 作用域)"| ESO
    Vault -->|"kv/data/prod/accounts/runtime<br/>(INTERNAL_SERVICE_TOKEN)"| ESO
    Vault -->|"kv/data/prod/database/postgresql/marketing-email-go"| ESO
    Vault -->|"kv/data/prod/serverless/marketing-email<br/>(RESEND_API_KEY / GMAIL_OAUTH / INTERNAL_SERVICE_TOKEN)"| CI
    Vault -->|"kv/data/prod/database/postgresql/marketing-email-edge"| CI
```

- **Vault 路径与作用域约束**：
  - SMTP 凭据继续严格复用 `kv/data/prod/platform/smtp/google`（`platform` 作用域，16 位无空格应用专用密码，遵循 `xworkmate-email-delivery`）；**CF Worker 绝不持有 Google SMTP 应用专用密码**。
  - 若 Worker 启用 Resend，API Key 存于 `kv/data/prod/serverless/marketing-email`（`RESEND_API_KEY`），通过 CI OIDC 写入 Cloudflare Worker Secrets，不经手本地明文文件。
  - `INTERNAL_SERVICE_TOKEN` 与 `ACCOUNTS_JWKS_URL`（`https://accounts.svc.plus/.well-known/jwks.json`）在 Worker 与 Go 两端保持一致，保证内部接口平滑回切。

### 6.2 最小权限 Hyperdrive / PostgreSQL 角色分离（硬安全要求）

> [!CAUTION]
> **严禁在 Cloudflare Hyperdrive 中使用 `postgres` 超级用户！**  
> 现网 `web-saas-prod/helmrelease.yaml` 中 `accounts`/`xconnectController` 使用 `POSTGRES_USER: postgres` 属于待整改的技术债。为 `marketing-email-service`（尤其是暴露给 Cloudflare Edge 的 Hyperdrive 通道）引入新连接时，**必须实施角色分离与最小权限授权**：

1. **新建受限数据库角色**：
   - `marketing_email_edge`（供 CF Hyperdrive 使用，密码存于 Vault `kv/data/prod/database/postgresql/marketing-email-edge`）
   - `marketing_email_go`（供 K3s/VPS Go 服务使用，密码存于 Vault `kv/data/prod/database/postgresql/marketing-email-go`）
2. **禁止 DDL 与越权表访问**：
   - 两个角色均 `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT NOREPLICATION NOBYPASSRLS`。
   - **生产环境强制开启 `MARKETING_EMAIL_SCHEMA_MANAGED=true`**，禁用应用启动时 GORM `AutoMigrate`，所有 DDL 变更统一由数据库 `operator`/`postgres` 迁移作业执行。
3. **跨服务表只读收敛（最小列权限 / 视图隔离）**：
   - `marketing_email_edge` 对 `accounts` 域表**严禁**拥有 `INSERT`/`UPDATE`/`DELETE`，且**严禁**读取 `users.password_hash`、`mfa_secret`、`oauth_tokens` 等认证敏感列：
     - 对 `users` 仅授予必要列 `SELECT`（`uuid, username, email, email_verified_at, role, groups, active, created_at, subscription_valid_from, subscription_valid_until`）或创建专用只读视图 `v_marketing_account_users`；
     - 对 `account_quota_states` 仅授予 `SELECT (user_id, suspend_state)`；
     - 对 `email_blacklist`、`network_teams`、`network_team_members`、`subscriptions` 仅授予 `SELECT`（`marketing_email_edge` 甚至无需对 `finance_*` / `referral_*` 授权，因为重型受众计算锁定在 Go 源站！）。
4. **营销域 9 张表受限 DML 权限**：
   - 仅对 `email_campaigns`、`email_onboarding_steps`、`email_deliveries`、`email_recipient_leases`、`email_suppressions`、`email_management_settings`、`email_preferences`、`email_preference_tokens`、`email_preference_events` 授予 `SELECT, INSERT, UPDATE, DELETE`（注：`email_preference_events` 建议仅授 `SELECT, INSERT` 以确保审计日志不可篡改）。
5. **连接池隔离与限制**：
   - 为 `marketing_email_edge` 设置角色级参数：`ALTER ROLE marketing_email_edge CONNECTION LIMIT 20; ALTER ROLE marketing_email_edge SET statement_timeout = '15s';`，防止边缘突发流量耗尽 `postgresql-prod`（当前 Pod 内存限制仅 `512Mi`）的连接数。

---

## 7. 从 `accounts` 内置 Worker 迁移与割接方案

### 7.1 单写者与渐进接管原则（Single-Writer Rule）

1. 在整个迁移周期中，**`accounts` 内的 `startEmailWorker` 与 `marketing-email-service` 后台 Worker 不得同时处于“盲目全表扫描/初始化冲突”状态**；尤其应遵循先停 `accounts` Worker、再启新 Worker 的单写者切换顺序（即便有 `email_recipient_leases` 兜底，单写者切换也能确保可观测性与零 `accounts` 33s 锁竞争）。
2. **`accounts` 事务邮件零受影响**：关闭 `ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER` 与 `ACCOUNTS_ENABLE_LEGACY_MARKETING_EMAIL_ROUTES` **不会**影响 `accounts` 内部的注册验证码、邮箱验证、找回密码、MFA 恢复发送逻辑。

### 7.2 精确割接顺序（Cutover Sequence）

1. **准备就绪（Pre-Flight）**：
   - PostgreSQL 确认 9 张营销表及索引存在，创建最小权限角色 `marketing_email_go` 与 `marketing_email_edge`；
   - 确认发件身份固定使用已完成 DKIM/SPF/DMARC 配置的 `no-reply@xworktech.com`（若未来启用非 Google ESP 如 Resend，需先完成对应子域 Return-Path 与 DKIM DNS 对账）。
2. **上线 Go 独立 `marketing-email-service`（静默待命）**：
   - 在 K3s `web-saas-prod`（或独立 VPS）部署 `marketing-email-service`，配置：`MARKETING_EMAIL_SCHEMA_MANAGED="true"`、`MARKETING_EMAIL_WORKER_ENABLED="false"`、`SMTP_TLS_MODE="starttls"`。
   - 验证 `/healthz`（`senderReady: true, workerEnabled: false`）和 `/readyz`（`200 database: ok`）。
3. **部署 CF Worker（Cron 关闭）并接入 Fluxgate（权重 0% 起步）**：
   - 部署 `marketing-email-edge`（`crons = []` 暂不开启定时派发），验证 `/healthz` 与 `/readyz`（Hyperdrive 连通性）。
   - 在 `ingress-prod` 部署 `fluxgate-marketing-email-routes.yaml`（priority 250），Fluxgate 内配置 `@marketing_origin_only` 直落 Go，`@marketing_dual` 先置 `cf_worker weight 0`、`go_origin weight 100`。
   - **验证 HTTP 路由切换**：此时所有 `/api/auth/email-preferences`、`/api/auth/email-unsubscribe`、`/api/auth/admin/email-*` 已脱离 `accounts` 并由 Go `marketing-email-service` 响应。
4. **后台 Worker 单写者切换（摘除 `accounts` 阻塞源）**：
   - 修改 `gitops/services/prod-k3s-v6/web-saas-prod/helmrelease.yaml`：`ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER: "false"`，等待 `accounts` 滚动重启完成。
   - 等待超过一个租期窗口（`>= 2 分钟`）并只读确认 `email_deliveries` 中无残留过期的 `processing`/`sending` 记录（或待新 Worker 自动清扫）。
   - 将 Go `marketing-email-service` 的 `MARKETING_EMAIL_WORKER_ENABLED` 设为 `"true"`，观察 `15–30 分钟` 确认引导序列对账与 SMTP 投递正常，且 `accounts` 日志中 `33s` 阻塞彻底消失。
5. **开启 Fluxgate 混合灰度（CF Worker 切为主执行面）**：
   - 通过 GitOps 修改 Fluxgate ConfigMap（5s `ArcSwap` 零中断热加载），将 `@marketing_dual` 权重按 `10/90 -> 50/50 -> 100/0`（`cf_worker: 100, go_origin: 0`）渐进切至 CF Worker。
   - 若决策启用 CF Worker 投递（HTTP Email API），此时再开启 Cron Trigger / Queue Consumer，同时视情况决定保留 Go 仅作为兜底（`MARKETING_EMAIL_WORKER_ENABLED=false` 或仅执行引导对账 `onboarding-only` 模式）或双活通过 `email_recipient_leases` 协同。
6. **下线 `accounts` 遗留路由**：
   - 稳定运行 `48–72 小时` 后，将 `ACCOUNTS_ENABLE_LEGACY_MARKETING_EMAIL_ROUTES` 设为 `"false"`（Wave 4 再清理源码）。

### 7.3 紧急回滚顺序（Rollback Sequence）

1. **边缘 CF Worker 故障（秒级止血）**：
   - Fluxgate ConfigMap 将 `cf_worker` 权重设为 `0`（5s 热生效），或直接删停/缩容 `fluxgate` 让 `TraefikService` 在 `502-504` 时直落 Go `marketing-email-service`。
   - 若开启了 CF Worker Cron，立即清空 `wrangler.toml` `crons` 并重新发布以停用边缘定时触发。
2. **Go `marketing-email-service` 故障（分钟级回切 `accounts`）**：
   - 若仅 `marketing-email-service` 异常且 `ACCOUNTS_ENABLE_LEGACY_MARKETING_EMAIL_ROUTES` 仍为 `"true"`，暂停/删除 `fluxgate-marketing-email-routes.yaml` 中的 `IngressRoute`，流量立即回退至 `prod-platform-routes` 的 `web-saas-accounts`。
   - 恢复 `web-saas-prod/helmrelease.yaml` 中 `ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER: "true"`（注意：**回切前务必将 `marketing-email-service` 的 `MARKETING_EMAIL_WORKER_ENABLED` 设为 `false` 保持单写者**）。

---

## 8. 成本与 Cloudflare 套餐需求（Free vs Workers Paid `$5/月`）

以下配额均核实自 Cloudflare 官方文档（2026 现行基线）：

### 8.1 Cloudflare 能力与配额对比表

| 能力模块 | Workers Free ($0/月) | Workers Paid ($5/月起) | 官方来源 |
| :--- | :--- | :--- | :--- |
| **Workers 请求与 CPU** | `100,000 req/day`；**`10 ms` CPU 时间/次**；**`50` 子请求/次**；`128 MB` 内存 | 包含 `10M req/月`；**最高 `5 分钟` CPU 时间/次**（1h+ Cron 最高 15 分钟）；**`10,000` 子请求/次** | [Workers Limits](https://developers.cloudflare.com/workers/platform/limits/) |
| **Cron Triggers** | 每 Worker 最多 `3` 个（每账号 `5` 个）；计入 `100k req/day`；**`10 ms` CPU 上限**；最高精度 1 分钟（`* * * * *`） | 每 Worker 最多 `5` 个（每账号 `1,000` 个）；最高 `5–15 分钟` CPU；最高精度 1 分钟 | [Cron Triggers](https://developers.cloudflare.com/workers/configuration/cron-triggers/) & [Limits](https://developers.cloudflare.com/workers/platform/limits/) |
| **Cloudflare Queues** | 包含 **`10,000` ops/天**（按 64KB 计，1 条消息约 3 ops ≈ `3,333` 条消息/天）；**固定 `24 小时`保留期**（不可调） | 包含 **`1,000,000` ops/月**，超出 **`$0.40`/百万 ops**；默认保留 `4 天`（可调至 `14 天`）；无出站流量费 | [Queues Pricing](https://developers.cloudflare.com/queues/platform/pricing/) & [Limits](https://developers.cloudflare.com/queues/platform/limits/) |
| **Cloudflare Hyperdrive** | 可用；每日 **`100,000` queries/天**（UTC 00:00 重置）；最低 `5` 源站连接；单查询超时 `60s`；缓存响应上限 `50 MB` | 无额外特性费；扩展配额（最多 `100` 个 Config、单 Config 最高 **`1,500` 源站连接**）；单查询超时 `60s` | [Hyperdrive Limits](https://developers.cloudflare.com/hyperdrive/platform/limits/) & [Pricing](https://developers.cloudflare.com/hyperdrive/platform/pricing/) |
| **CF Email Service** | 仅允许发送至**账户内已验证的目标邮箱**（不可发给任意终端用户） | 支持发送至任意外部收件人 | [Cloudflare Email Service](https://developers.cloudflare.com/email-service/) |
| **K3s / VPS Go 兜底成本** | K3s Pod `50m CPU / 64–128Mi RAM`（复用现有集群）或低配 1C/1G VPS | 同左 | 现网 `prod-k3s-v6` 资源规划 |

### 8.2 选型与套餐结论

1. **场景 A（仅 CF Worker 承担 HTTP API：偏好/退订/轻量管理 CRUD + Go 负责全部发送与 Cron）—— 可运行于 Workers Free（$0/月）**：
   - 单次 HTTP API（偏好读写/退订/CRUD）仅需 1–3 次 Hyperdrive SQL + 1 次缓存 JWKS 验签，CPU 消耗通常 `< 3–5 ms`，子请求 `< 10` 个，完全落在 Free 方案 `10ms CPU / 50 subrequests / 100k req/day` 范围内，且 Fluxgate `daily_budget 85000` 可防止撞线。
   - **唯一风险**：如果 Worker 同时并发处理多服务共享同账号的 `100,000 req/day` 与 Hyperdrive `100,000 queries/day`，高流量时段仍需依赖 Fluxgate 自动回切 Go 兜底。
2. **场景 B（CF Worker 承担定时/队列派发：Cron Triggers + HTTP Email API + Queues）—— 强烈建议升级 Workers Paid（$5/月）**：
   - 在 Free `10ms` CPU 与 `50` subrequests 下，一次 Cron 若处理 10 封邮件（每封需 `ClaimEmailDelivery` + 查 `users` + 查 `preferences` + 写 `token` + `MarkEmailSending` + 外部 `fetch()` Email API + `FinishEmailDelivery`），总子请求/SQL 往返轻松突破 `10ms` CPU 或 `50` 限制；一旦超过 3,333 封活动邮件/天，Free Queues 的 `10k ops/day` 也会立刻拒收。
   - 升级 **Workers Paid（$5/月）** 后，CPU 放宽至 5 分钟、子请求放宽至 10,000、Queues 含 100 万次操作/月且保留 4–14 天、Hyperdrive 无 100k/天查询硬顶，可稳定支撑混合主派发模式。

---

## 9. 分阶段上线与回滚计划（Phased Rollout & Rollback Plan）

| 阶段 | 实施内容 | 准入 / 验收门禁（Exit Gate） | 回滚动作 |
| :--- | :--- | :--- | :--- |
| **Phase 0：安全、DNS 与数据库准备** | 1. PG 创建最小权限角色 `marketing_email_go` 与 `marketing_email_edge`，验证 9 张表与索引；<br>2. 确认使用 `no-reply@xworktech.com`（若未来引入 Resend 才需子域 DNS 对账）；<br>3. 密钥入 Vault 并验证 Hyperdrive/Tunnel 私网可达。 | - `auditor` 只读确认表结构完整；<br>- `marketing_email_edge` 无法查询 `users.password_hash` 且无法执行 DDL；<br>- `xworktech.com` SPF/DKIM/DMARC 校验全绿。 | 无业务影响，直接撤销新 PG Role 与 DNS 测试记录。 |
| **Phase 1：Go 独立服务上线（Worker 静默）** | 1. 在 K3s `web-saas-prod`（或 VPS）部署 `marketing-email-service`，`MARKETING_EMAIL_WORKER_ENABLED=false`、`MARKETING_EMAIL_SCHEMA_MANAGED=true`；<br>2. 挂载 `web-saas-secrets` (`SMTP_*`) 与 `marketing-email-db-runtime`。 | - `/healthz` 返回 `senderReady: true`；<br>- `/readyz` 返回 `200 database: ok`；<br>- `accounts` 业务无变化。 | 缩容 `marketing-email-service` 至 `0` 或回滚 HelmRelease。 |
| **Phase 2：HTTP 与 Worker 从 `accounts` 割接至 Go 独立服务** | 1. 部署 `fluxgate-marketing-email-routes.yaml`（`cf_worker: 0, go_origin: 100`）；<br>2. 设 `accounts` `ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER="false"`，等待 `>=2m` 租约窗口；<br>3. 开启 Go `MARKETING_EMAIL_WORKER_ENABLED="true"`。 | - 偏好页、一键退订、管理后台接口 100% 正常；<br>- 测试引导邮件与营销活动 SMTP 发送成功；<br>- `accounts` 无 `33s` SQL 阻塞告警；`accounts` 注册验证码/找回密码邮件实测通过。 | 关闭 Go `WORKER=false`，删除 `fluxgate-marketing-email-routes.yaml`，恢复 `accounts` `WORKER=true`。 |
| **Phase 3：CF Worker HTTP 边缘接入（Fluxgate 灰度 10% → 100%）** | 1. 部署 `marketing-email-edge`（Cron 关闭，仅接管 HTTP 路由）；<br>2. `@marketing_origin_only`（`preview/launch/dispatch`）直落 Go；<br>3. `@marketing_dual` 按 `10% -> 50% -> 100%` 灰度切至 `cf_worker`。 | - 验证 `GET/PUT /email-preferences`、`POST /email-unsubscribe` 边缘响应延迟与隐私头；<br>- 模拟 Worker 异常（返回 503 / `X-Marketing-Fallback: origin-go`）与停掉 Fluxgate 时，Traefik/Fluxgate 自动无损回落 Go。 | Fluxgate ConfigMap 将 `cf_worker` 权重改为 `0`（5s `ArcSwap` 热回切 Go）。 |
| **Phase 4：混合投递激活（可选：Workers Paid + HTTP Email API）** | 1. 若审批通过 **Workers Paid + Resend/Gmail REST API**：开启 Worker Cron（`* * * * *`）与/或 Queues，执行 HTTP API 主派发；<br>2. Go 保持 `email_recipient_leases` 兼容兜底（SMTP 通道热备或仅运行全量 `EnrollEmailOnboarding` 对账）。 | - 并发压测 Worker 与 Go 同时执行 `ClaimEmailDelivery`，验证同一用户绝对只收 1 封邮件；<br>- 模拟 Resend 超时进入 `uncertain`，验证幂等键收敛机制；<br>- 核查 `ACCOUNTS_ENABLE_LEGACY_MARKETING_EMAIL_ROUTES="false"` 后无报错。 | 停用 Worker Cron/Queue（`crons = []`），确保 Go `MARKETING_EMAIL_WORKER_ENABLED=true` 接管全部 SMTP 投递。 |
| **Phase 5：Wave 4 收尾清理** | 观察期（>=7 天）稳定后，再从 `accounts` 仓库移除遗留营销邮件代码并精简二进制。 | - 全链路零回归、零 `accounts` 营销表写入。 | 从 Git 历史恢复（仅影响代码整洁度，不影响线上）。 |

---

## 10. 风险清单与待用户审批决策项

### 10.1 核心工程风险

| 风险项 | 严重度 | 缓解策略 |
| :--- | :---: | :--- |
| **R1：Worker Free `10ms` CPU / `50` 子请求限制导致批量派发半途中断并触发大量 `uncertain`** | 高 | 未升级 Workers Paid 前，**严禁**在 CF Worker 端开启定时批量发送；Free 模式下 Worker 仅承担 HTTP API（偏好/退订/轻量 CRUD），所有后台轮询与发信留在 Go 独立服务。 |
| **R2：Hyperdrive 连接共享 `postgres` 超级用户带来越权与连接池打爆风险** | 高 | 强制新建 `marketing_email_edge` 角色（`CONNECTION LIMIT 20`、`statement_timeout = 15s`、零 DDL、禁读 `password_hash`/`mfa_secret` 等敏感列）。 |
| **R3：引入新第三方 ESP 时缺少对应 SPF/DKIM 对账导致拒信或进垃圾箱** | 高 | 默认统一使用已完成 DKIM/SPF/DMARC 配置的 `no-reply@xworktech.com` 经 Google SMTP 发送（零 DNS 改造）；仅在未来引入 Resend 时才需先完成 Resend 域验证与单条 SPF/子域 Return-Path 对账。 |
| **R4：Fluxgate `POST`/`PUT` 非幂等请求回切约束** | 中 | 保持 `retry_safe_methods GET HEAD OPTIONS`，避免请求内重放写操作导致重复创建草稿；依赖被动熔断器将后续请求切回 Go 源站。 |
| **R5：跨执行器 `uncertain` 排障盲区** | 中 | 在 `email_deliveries` 增加 `executor_id` 与 `provider_message_id` 字段，HTTP Email API 强制传入 `Idempotency-Key`。 |
| **R6：`prod-k3s-v6` 单节点内存紧张与 `accounts` 遗留状态冲突** | 中 | `marketing-email-service` 仅需 `50m / 64-128Mi`（与 `noncore-standby-workloads.yaml` 同级）；若 K3s 内存吃紧，可直接将 Go 兜底二进制部署至海外低配 VPS（`~15–25 MiB` 常驻）并通过内网/HTTPS 接入 Fluxgate。 |

### 10.2 需要用户审批的关键决策（Open Decisions）

在进入代码修改与 GitOps PR 实施前，请确认以下 **5 项架构决策**：

1. **【决策 1】混合边界范围（Phase 3 vs Phase 4）**：
   - **选项 1A（推荐稳健路径：HTTP 边缘化 + Go 纯净异步投递）**：CF Worker 负责全部对外/管理面 HTTP API（`/email-preferences`、`/email-unsubscribe`、`/admin/email-*` CRUD），保留在 **Workers Free**；所有后台批扫与 `smtp.gmail.com:587` 发送统一交由独立 Go `marketing-email-service`（完全复刻现网已验证的 SMTP 通道，零 DNS 新增工作）。
   - **选项 1B（全双活混合派发路径）**：除 HTTP API 外，Worker 还通过 Cron/Queues + HTTP Email API 承担主投递，Go 仅作大受众预览/投放（`preview/launch`）及 SMTP 兜底。
2. **【决策 2】若选 1B，Worker 端选用的 HTTP 邮件通道**：
   - **选项 2A（Resend HTTP API）**：支持 `Idempotency-Key` 与 Webhook 退信回调，但需新开 Resend 账号、管理新 API Key，并在 Cloudflare DNS 对账新增 Resend DKIM/SPF（建议子域 Return-Path）。
   - **选项 2B（Gmail REST API）**：复用 Google Workspace 域名信誉与现有 SPF/DKIM，无需新 ESP，但需在 Worker 侧实现 OAuth2 Refresh Token 轮换与 RFC 2822 编码，且仍受 Google 2,000 封/天限额。
3. **【决策 3】Cloudflare 套餐选择**：
   - 选 **1A** 可先用 **Workers Free（$0/月）** 落地；若选 **1B**（启用 Worker Cron 派发 + Queues），是否批准升级 **Workers Paid（$5/月）**？
4. **【决策 4】Go 独立兜底服务部署落点**：
   - **选项 4A**：部署在 `prod-k3s-v6` `web-saas-prod` 命名空间（`web-saas-marketing-email`，`ClusterIP` 内网直连 PG 与 Fluxgate，配置 `replicas: 1`）。
   - **选项 4B**：部署在独立 VPS（通过 WireGuard/XConnect Mesh 或 mTLS HTTPS 接入 `prod-k3s-v6` Fluxgate，完全不占用 K3s 节点内存）。
5. **【决策 5】默认发件域策略（已确认）**：
   - **已确认为 `xworktech.com`**：默认统一使用已完成 DKIM 配置的 `no-reply@xworktech.com`，无需在 `gitops` 中补齐 `google._domainkey.svc.plus`。

---

## 参考外部权威来源（Cloudflare 官方文档）

1. Cloudflare Workers TCP Sockets (`connect()`, Port 25 block, `:587` STARTTLS & `:465` TLS): https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/
2. Cloudflare Workers Cron Triggers (`scheduled()`, UTC, 1-minute max frequency): https://developers.cloudflare.com/workers/configuration/cron-triggers/
3. Cloudflare Workers Platform Limits (Free vs Paid CPU time, subrequests, daily caps): https://developers.cloudflare.com/workers/platform/limits/
4. Cloudflare Queues Pricing (Free 10k ops/day & 24h retention vs Paid 1M ops/month & 4–14d retention): https://developers.cloudflare.com/queues/platform/pricing/
5. Cloudflare Queues Limits (128 KB message, 100 batch size, 250 concurrent consumers): https://developers.cloudflare.com/queues/platform/limits/
6. Cloudflare Hyperdrive Concepts (Transaction pooling, prepared statements, edge query caching): https://developers.cloudflare.com/hyperdrive/concepts/how-hyperdrive-works/
7. Cloudflare Hyperdrive Connect to PostgreSQL: https://developers.cloudflare.com/hyperdrive/configuration/connect-to-postgres/
8. Cloudflare Hyperdrive Platform Limits (60s query timeout, 50 MB cache limit, Paid 1,500 origin conns): https://developers.cloudflare.com/hyperdrive/platform/limits/
9. Cloudflare Hyperdrive Pricing (Free 100k queries/day vs Paid scaled limits): https://developers.cloudflare.com/hyperdrive/platform/pricing/
10. Send Emails With Resend on Cloudflare Workers: https://developers.cloudflare.com/workers/tutorials/send-emails-with-resend/
11. Cloudflare Email Service (Email Sending Free verified-address restriction vs Paid): https://developers.cloudflare.com/email-service/