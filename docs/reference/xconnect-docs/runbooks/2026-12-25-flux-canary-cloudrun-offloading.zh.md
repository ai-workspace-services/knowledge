---
title: "Flux / Flagger Canary 外部弹性卸载白皮书（Cloud Run + 15–60 min TTL 自动清理）"
lang: zh
date: "2026-12-25"
tags:
  - xconnect
  - gitops
  - flux
  - flagger
  - canary
  - cloud-run
  - offloading
  - distribution
category: reference
---

# Flux / Flagger Canary 外部弹性卸载白皮书（Cloud Run + 15–60 min TTL 自动清理）

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](../../../../LICENSE)
[![Addendum: NO CLAUDE (MITNC-1.0)](https://img.shields.io/badge/Addendum-NO%20CLAUDE%20(MITNC--1.0)-red.svg)](../../../../LICENSE-MITNC-1.0)

日期：2026-12-25（Asia/Shanghai）  
状态：架构决策定稿与分阶段实施规范  
目标集群：`prod-k3s-v6`（单节点 `2 vCPU / 3.8Gi RAM`，2026-12-25 实测 `701Mi` available / `126.6%` Limit 超卖）  
外部弹性目标：Google Cloud Run（`asia-northeast1`，GCP project `xworktech`）  
配套白皮书：[XConnect GitOps + Flagger Canary 晋级发布核心 API 检查点白皮书](2026-12-24-xconnect-gitops-flagger-canary-api-checkpoints.zh.md)  
统一镜像分发：`shipyard-kit/distribution`（`catalog/canary-images.yaml` / `mirror-canary-image.yml`）  
配套仓库：`shipyard-platform/gitops`、`shipyard-kit/distribution`、`shipyard-kit/billing-service`、`shipyard-kit/.github`（落地 PR：[`distribution#10`](https://github.com/shipyard-kit/distribution/pull/10)、[`billing-service#83`](https://github.com/shipyard-kit/billing-service/pull/83)、[`.github#80`](https://github.com/shipyard-kit/.github/pull/80)）

> **安全边界**：本文仅记录架构决策、资源预算、标签规范、无副作用探测契约与分阶段验收标准，不包含任何凭据、Token、密钥值或生产数据库敏感连接信息。

---

## 最终架构决策记录（Final Decisions — 2026-12-25）

| 决策项 | 定稿选择 | 关键依据 |
| :--- | :--- | :--- |
| **执行模式** | **Mode A（Phase 1，最低风险）**：预晋级冒烟与压测卸载 | 针对临时 `canary-<svc>-<sha>` Cloud Run 实例跑完六大链路只读/fail-closed 探针，**零生产 DB 双写风险**；Mode B（线上加权灰度）保留为 Phase 2 演进选项。 |
| **镜像分发与 AR 兼容性** | **统一收口至 `shipyard-kit/distribution`** | 通过单一规范镜像工作流将 `ghcr.io/shipyard-kit/<svc>` 同步至 `asia-northeast1-docker.pkg.dev/xworktech/serverless/<svc>`，`portal`（`console`）、`accounts`、`billing-service` 及后续服务共用同一目录与脚本，避免各业务仓各自维护定制 AR 推送任务。 |
| **集群与 DB 基线默认值** | `prod-k3s-v6`、`max_connections=60`、`asia-northeast1` | 2026-12-25 只读审计核实：可用内存 **`701Mi`**、Limit 超卖 **`126.6%`**；临时实例强制 **`maxScale=1`**、**`minScale=0`**、**`DB_MAX_OPEN_CONNS=2`**、**`DB_MAX_IDLE_CONNS=1`**。 |
| **TTL 与孤儿清理默认值** | **`ttl-minutes=30`**（允许范围 **`15–60`**）+ **`*/15`** 收割 cron + **`90m`** 硬上限 | 兼顾人工排障窗口与费用/孤儿风险控制；GCP label 强制使用 Unix Epoch 秒时间戳 `ttl-expires-at`。 |

---

## 1. 背景与动因（Why Now）

根据 2026-12-25 对 `prod-k3s-v6.svc.plus` 的实时只读审计（`04:22–04:24 UTC`）：

- **主机内存与 Swap**：总内存 `3.8Gi`，已用 `3.1Gi`，`free 123Mi`，`buff/cache 1.1Gi`，**`available 701Mi`**；`/dev/zram0` swap `1.5Gi`（已用 `218Mi`），存在活跃 swap-in 抖动。
- **节点 Allocatable 与超卖率**：`allocatable=3925.7Mi`；运行中容器 `requests=2492.0Mi (63.5%)`、**`limits=4970.0Mi (126.6%)`**；`kubectl top node` 显示 CPU `278m (13%)`、MEM `2890Mi (73%)`。
- **历史 OOM 记录**：`2026-12-22` 曾出现 `docs-svc`（`~254MiB` x2）与 `next-server`（`~511MiB`）cgroup OOMKill。

根据 `shipyard-platform/gitops`（`services/prod-k3s-v6/`）的现网声明，核心常驻与灰度组件预算如下：

| 组件 / Component | 命名空间 | Memory Request | Memory Limit | 关键运行参数（来源） |
| :--- | :--- | :---: | :---: | :--- |
| `web-saas-console` | `web-saas-prod` | `256Mi` | `512Mi` | `NODE_OPTIONS=--max-old-space-size=384`（`helmrelease.yaml`） |
| `web-saas-accounts` | `web-saas-prod` | `192Mi` | `512Mi` | `GOMEMLIMIT=400MiB`（`helmrelease.yaml`） |
| `web-saas-xconnect-controller` | `web-saas-prod` | `128Mi` | `256Mi` | `GOMEMLIMIT=160MiB`（`helmrelease.yaml`） |
| `web-saas-billing` | `web-saas-prod` | `96Mi` | `128Mi` | `BILLING_INGEST_MODE=push`（`helmrelease.yaml`） |
| `web-saas-flagger` | `web-saas-prod` | `32Mi` | `128Mi` | `meshProvider: traefik`（`helmrelease.yaml`） |
| `flagger-loadtester` | `web-saas-prod` | `32Mi` | `128Mi` | `flagger-loadtester:0.39.0`（`flagger-loadtester.yaml`） |
| `cloudflared-pg-tunnel` | `web-saas-prod` | `32Mi` | `96Mi` | 暴露 PG 给 Hyperdrive（`cloudflared-pg-tunnel.yaml`） |
| `postgresql-pg18-0` | `postgresql-prod` | `512Mi` | `768Mi` | PG 18.7，`max_connections=60`（`postgresql-prod/helmrelease.yaml`） |
| `postgres_exporter` | `postgresql-prod` | `32Mi` | `96Mi` | `postgresql-prod/helmrelease.yaml` |
| `traefik-ingress` | `ingress-prod` | `96Mi` | `256Mi` | `replicas: 1`（`traefik-helmrelease.yaml`） |
| `fluxgate` | `ingress-prod` | `24Mi` | `64Mi` | `5s` ArcSwap 热重载（`fluxgate-helmrelease.yaml`） |

> 注：`web-saas-prod/helmrelease.yaml` 中 4 个业务服务均声明 `replicas: 0`，由 Flagger 接管 `primary` 与 `canary` 副本伸缩。

**核心痛点**：

1. 任意服务触发 Flagger Canary（`interval: 15s`, `threshold: 5`, `stepWeight: 10`, `maxWeight: 50`, `progressDeadlineSeconds: 300`）时，集群内会额外拉起一份 `canary` Pod（`console` 峰值 `+256Mi req / +512Mi limit`，`accounts` 峰值 `+192Mi req / +512Mi limit`，`billing` 峰值 `+96Mi req / +128Mi limit`）。
2. 在仅剩 **`701Mi`** 可用内存与 **`126.6%`** Limit 超卖状态下，单次 `console`/`accounts` 灰度扩容或双服务并发发布极易触发 OOMKill、swap 抖动及探针超时（`postgresql-prod/helmrelease.yaml` 已因单节点 I/O 压力将 `pg_isready` 探针 `timeoutSeconds` 放宽至 `5s`）。
3. `flagger-loadtester` 虽常驻轻量（`32Mi/128Mi`），但在集群内并发执行六大链路探针与压测会进一步竞争 CPU/内存。

**目标**：先以 **Mode A（Phase 1）** 将 Canary 预晋级验证实例与压测流量卸载至按需伸缩、用完即毁的 **Google Cloud Run** 临时服务（`canary-<svc>-<sha>`），配合 `shipyard-kit/distribution` 统一镜像同步，并在验证结束（或失败/超时）后 **`15–60 min`**（默认 **`30m`**）内自动回收。

---

## 2. 总体架构图（Architecture & Lifecycle）

### 2.1 数据与控制流（`flowchart LR`）

```mermaid
flowchart LR
    Git["GitOps Repo (shipyard-platform/gitops)"] -->|"Reconcile / Promote PR"| Flux["FluxCD Controller (prod-k3s-v6)"]
    CI["GitHub Actions (WIF OIDC)"] -->|"Immutable Digest"| GHCR["GHCR (ghcr.io/shipyard-kit/*)"]
    GHCR -->|"Unified Mirror (linux/amd64)"| Dist["shipyard-kit/distribution"]
    Dist -->|"Canonical Push"| GAR["Artifact Registry (asia-northeast1/serverless)"]
    GAR -->|"Deploy canary-svc-sha"| CR["Ephemeral Cloud Run (maxScale=1, TTL labels)"]
    Flux -->|"Mode A (Phase 1): pre-promotion gate"| LT["CI Runner / Loadtester (6-chain checks)"]
    LT -->|"HTTPS read-only / 401 probes"| CR
    Flux -.->|"Mode B (Phase 2): weighted split 10% to 50%"| Edge["Traefik / Fluxgate (ingress-prod)"]
    Edge -.->|"Primary weight"| K3S["prod-k3s-v6 Primary Pods"]
    Edge -.->|"Canary weight + failover"| CR
    CR -->|"Capped pool (max 2 conns)"| Tunnel["cloudflared / Hyperdrive / PG 18.7"]
    CR -.->|"Succeeded + 15-60m TTL or Orphan"| Reaper["Delayed Cleanup + Periodic Reaper (15m cron)"]
```

### 2.2 生命周期时序（`sequenceDiagram`）

```mermaid
sequenceDiagram
    participant CI as "GitHub Actions / Flux"
    participant Dist as "shipyard-kit/distribution"
    participant AR as "GCP Artifact Registry"
    participant CR as "Cloud Run (canary-svc-sha)"
    participant Gate as "Six-Chain Probes / Edge"
    participant Reaper as "Cleanup + Reaper Cron"

    CI->>Dist: Trigger canonical mirror (immutable sha/digest)
    Dist->>AR: Copy linux/amd64 image to serverless/<svc>
    CI->>CR: Deploy ephemeral service (maxScale=1, ttl-expires-at)
    alt Mode A - Pre-promotion Offload (Phase 1 Selected)
        Gate->>CR: Run 6-chain secret-free probes against run.app URL
        CR-->>Gate: 200 / 400 / 401 pass
        Gate->>CI: Approve promotion PR on prod-k3s-v6
    else Mode B - Live Weighted Split (Phase 2 Future)
        Gate->>CR: Shift weight 10% -> 20% -> ... -> 50%
        Gate->>CR: Continuous rollout probes + latency guard
        Gate->>CI: Promote primary on prod-k3s-v6, reset weight to 0%
    end
    CI->>Reaper: Schedule TTL delete (default 30m, range 15m-60m)
    Reaper->>CR: Verify weight=0% (Mode B) then delete service
    Note over Reaper,CR: Fallback - every 15m cron deletes expired or >90m orphans
```

---

## 3. 两种执行模式对比（Mode A 定稿 vs Mode B 后续演进）

| 维度 | **Mode A（已定稿 Phase 1，最低风险）**：预晋级冒烟与压测卸载 | Mode B（Phase 2 未来演进）：线上真实流量加权灰度 |
| :--- | :--- | :--- |
| **核心机制** | 在推进 `prod-k3s-v6` 镜像变更前，先拉起 `canary-<svc>-<sha>` Cloud Run 实例，由外部 CI Runner / `flagger-loadtester` 针对 `*.run.app` 跑完六大链路检查与轻量压测。 | 通过 Traefik `ExternalName` + `TraefikService` 权重，或 Fluxgate `hybrid_proxy` 动态权重，将真实线上流量按 `10% → 50% → 0%` 引流至 Cloud Run。 |
| **生产 DB 双写风险** | **零风险**：仅跑只读/未认证 fail-closed 探针（`200/400/401`），可连只读账号或隔离预览库；严禁开启后台写 worker（如 `BILLING_INGEST_MODE=disabled`）。 | **中等风险**：需确保新旧版本 Schema 向后兼容（Expand-and-Contract），且 DB 连接池受 `max_connections=60` 严格约束。 |
| **集群内存节省** | 完全消除集群内“试错性/压测性”Canary 内存峰值，失败版本不会进入 `prod-k3s-v6`。 | 真正消除 `prod-k3s-v6` 灰度期间的 `canary` Surge Pod 内存翻倍（最多省下 `256Mi–512Mi` 瞬时峰值）。 |
| **网络延迟与可用性** | 不在用户关键请求路径上，零公网回源抖动影响。 | 增加 `prod-k3s-v6 ↔ asia-northeast1` 跨机房 RTT，依赖 `connect_timeout 1500ms` 与 `failover` 兜底。 |
| **与六大链路模板兼容性** | 直接复用 `shipyard-kit/.github` 的 `templates/flagger/six-chain-canary-checks.yaml`，仅替换 `*_CANARY_URL` 为 Cloud Run URL（参见[六大链路 API 检查点白皮书](2026-12-24-xconnect-gitops-flagger-canary-api-checkpoints.zh.md)）。 | 需扩展 Flagger 或独立控制器对 Fluxgate ConfigMap / `TraefikService` 权重与 `0%` 归零的协同控制。 |
| **回滚复杂度** | 极低：探针失败即阻断晋级，销毁 Cloud Run 临时服务即可。 | 中：需触发权重瞬间归 `0%`（Fluxgate `5s` ArcSwap 热重载）并切回 `prod-k3s-v6` primary。 |

**实施策略**：Phase 1 先落地 **Mode A**，零侵入、零双写风险、立刻将 `console` / `accounts` / `billing-service` 的预晋级验证与压测剥离至集群外；待 `max_connections` 与连接池（Hyperdrive/PgBouncer）验证稳定后，再按需为无状态/读多写少路径（如 `console` SSR 页面、`billing` 只读 API）试点 **Mode B**。

---

## 4. 网络、数据库、凭据与镜像边界（Network, DB, Secret & Registry）

### 4.1 数据库连接池红线（`max_connections = 60`）

`services/prod-k3s-v6/postgresql-prod/helmrelease.yaml` 已将 PG 18.7 连接上限锁定为 **`max_connections: '60'`**。`web-saas-prod/cloudflared-pg-tunnel.yaml` 通过 Cloudflare Tunnel（`pg-xconnect-prod.svc.plus` + Cloudflare Access Service Token）将集群内 PG 私有暴露给 Cloudflare Hyperdrive（`xconnect-controller-pg`）。

**硬性连接预算约束**：

- 代码现状：`billing-service` 默认 `DB_MAX_OPEN_CONNS=5` / `DB_MAX_IDLE_CONNS=2`（`internal/config/config.go`）；`accounts` 通过环境变量读取 `DB_MAX_OPEN_CONNS` / `DB_MAX_IDLE_CONNS`。
- 临时 Cloud Run Canary 强制约束：
  - `autoscaling.knative.dev/maxScale: '1'`（杜绝突发扩容打爆 `60` 连接）。
  - `DB_MAX_OPEN_CONNS=2`、`DB_MAX_IDLE_CONNS=1`。
  - **Mode A** 优先使用隔离预览库或只读 DB 账号（无写权限、无迁移权限）；**Mode B** 在进入线上流量前优先经由 Hyperdrive 或 PgBouncer 池化代理，避免与集群内 `accounts` / `billing` / `xconnect-controller` / `postgres_exporter` / `backup-cronjob` 抢占直连槽位。
- **副作用隔离**：临时实例必须显式禁用异步写副作用：
  - `accounts`: `ACCOUNTS_ENABLE_MARKETING_EMAIL_WORKER="false"`，不挂载生产 Stripe Webhook 正式写回调。
  - `billing-service`: `BILLING_INGEST_MODE=disabled`（已原生支持于 `internal/config/config.go` 与 `cmd/billing-service/main.go`，自动关闭 exporter pull、snapshot push 与后台 FinOps/欠费暂停 syncer）。
- **`console`（Portal）说明**：`console` 不直连 PG，而是通过 `RUNTIME_AUTH_URL`、`RUNTIME_AGENT_SERVER_URL`、`RUNTIME_XCONNECT_ZERO_URL`、`RUNTIME_BILLING_SERVICE_URL` 访问后端。在 Cloud Run 上运行 `console` Canary 时，Mode A 优先覆盖首页/登录页/注册页与 `/api/ping`、`/api/auth/session`（未登录态返 `200` + `{"user":null}`）探针；如需联调后端，必须经受控网关与最小权限只读令牌，严禁将未受保护的 `INTERNAL_SERVICE_TOKEN` 直接暴露到公网入口。

### 4.2 凭据与 Secret 管理（Vault ↔ GCP Secret Manager）

- **K3s 侧现状**：由 Vault（`https://vault.svc.plus`）+ ESO 同步（如 `database-vault-secrets.yaml` 中 `accounts-db-runtime` / `billing-db-runtime` 引用 `prod/accounts/runtime`）。
- **Cloud Run 侧现状**：`billing-service` 的 `deploy/gcp/cloud-run/preview-service.yaml` 与 `prod-service.yaml` 采用 GCP Secret Manager 注入运行时凭据。
- **边界原则**：
  - 为 Canary 卸载单独建立只读/最小权限 Secret（例如 `canary-ro-database-url`），**不复用生产高权限 admin/operator 凭据**。
  - Flagger / CI `pre-rollout` 与 `rollout` Webhook 严格保持 **secret-free & side-effect-free**（遵守 `six-chain-canary-checks.yaml` 安全边界）。
  - 任何需要认证的冒烟测试（`postPromotionSmoke`）只在外部受控 Runner 使用运行时注入凭据执行，绝不写入 Git 或 Webhook YAML。

### 4.3 统一镜像分发与 AR 兼容性（`shipyard-kit/distribution` 定稿）

**关键约束**：Cloud Run 不能直接拉取私有 `ghcr.io` 镜像，必须镜像至 GCP Artifact Registry（`asia-northeast1-docker.pkg.dev/xworktech/serverless/<svc>`）。

**定稿决策**：不向 `portal`、`accounts`、`billing-service` 各自复制维护独立的 AR 推送任务，而是**全部统一收口至 `shipyard-kit/distribution`**：

- 声明式目录：`shipyard-kit/distribution` 的 `catalog/canary-images.yaml`，统一维护 `ghcr.io/shipyard-kit/<svc>` → `asia-northeast1-docker.pkg.dev/xworktech/serverless/<svc>` 映射（`platform: linux/amd64`、`canary_mode: mode-a`、`ttl_cleanup_keep_canary_tags: 5`、`ttl_cleanup_older_than_days: 7`）。
- 校验与执行工具：`scripts/mirror_canary_image.py` 与 `.github/workflows/mirror-canary-image.yml`（默认 `dry_run: true`），强制拒绝可变 `:latest` 标签，仅接受不可变 `sha-*` 或 digest，并输出合规的 Cloud Run TTL labels。

| 服务 | 源 GHCR 镜像（`prod-k3s-v6`） | 目标 Artifact Registry（`shipyard-kit/distribution` 统一镜像） | 当前对齐动作 |
| :--- | :--- | :--- | :--- |
| `billing-service` | `ghcr.io/shipyard-kit/billing-service:sha-...` | `asia-northeast1-docker.pkg.dev/xworktech/serverless/billing-service` | 修复 `deploy/gcp/cloud-run/*.yaml` 旧路径 `cloud-run-source-deploy/` → `serverless/` 且使用不可变 tag/digest（禁用 `:latest`）。 |
| `accounts` | `ghcr.io/shipyard-kit/accounts:sha-...` | `asia-northeast1-docker.pkg.dev/xworktech/serverless/accounts` | 纳入 `catalog/canary-images.yaml`，通过统一 mirror workflow 按需同步不可变 digest。 |
| `portal`（`console`） | `ghcr.io/shipyard-kit/console:sha-...` | `asia-northeast1-docker.pkg.dev/xworktech/serverless/console` | 复用已有 `EXPOSE 8080` 且无构建期 `RUNTIME_ENV` 的容器镜像，直接由 `shipyard-kit/distribution` 镜像至 AR，无需改动 `portal` 业务仓推送逻辑。 |

---

## 5. 15–60 分钟自动清理生命周期（Fail-Safe TTL Cleanup）

### 5.1 强制资源标签规范（GCP Label 合规）

GCP Cloud Run label 仅允许小写字母、数字、`_` 和 `-`（最长 63 字符，不支持冒号 `:`），因此 `ttl-expires-at` **必须使用 Unix Epoch 秒时间戳**（而非 ISO-8601）：

```yaml
metadata:
  name: canary-billing-7d00cdfb
  labels:
    cloud.googleapis.com/location: asia-northeast1
    managed-by: canary-offloader
    service-name: billing
    release-sha: 7d00cdfb
    canary-mode: mode-a
    ttl-minutes: "30"              # 允许范围 15-60，默认 30
    ttl-expires-at: "1766641800"   # Unix epoch seconds (now + ttl-minutes*60)
```

### 5.2 双通道回收机制（正常路径 + 孤儿兜底）

1. **Happy Path（验证通过 / 正常结束）**：
   - **Mode A**：六大链路探针通过后，保留观察窗（默认 **`30m`**，可配置 **`15m–60m`** 便于人工排障与对比指标），随后由延迟清理任务执行删除；探针失败且开启 `cleanup_on_failure: true` 时立即清理。
   - **Mode B（未来演进）**：`prod-k3s-v6` 完成 primary 晋级且边缘权重归 **`0%`** 后，启动 `15–60 min` 观察窗口；删除前 **必须先校验** Fluxgate/Traefik 对该 Cloud Run URL 的线上权重为 **`0%`**。
2. **Orphan / Failure Reaper Path（失败、超时、中断兜底）**：
   - 部署独立定时收割任务（`schedule: '*/15 * * * *'`；过渡期使用 GitHub Actions Reaper 模板 `dry_run: true` 默认安全，后续可迁至 Cloud Scheduler 触发 Cloud Run Job）。
   - 扫描条件：`asia-northeast1` 下所有携带 **`managed-by=canary-offloader`** 标签且名称以 **`canary-`** 开头的服务（拒绝删除任何未带标签或非 `canary-` 前缀的服务）。
   - 回收条件（满足其一即删除）：
     - `now_epoch >= int(labels["ttl-expires-at"])`；
     - 缺失或非法 `ttl-expires-at` 且 **`createTime + 90m < now`**（`90m` 硬上限防泄漏）；
     - 且（仅 Mode B）边缘路由权重确认等于 `0%`（若仍 `> 0%` 则告警跳过）。
3. **Artifact Registry 镜像生命周期**：
   - 为 `xworktech/serverless/*` 配置 AR Cleanup Policy：仅保留最近 `5` 个 `canary-*` tag，清理超过 `7d` 的临时 canary tag。

---

## 6. 成本、延迟与回滚护栏（Guardrails）

- **成本护栏（Cost）**：
  - `minScale: 0`、`maxScale: 1`、`cpu: 1000m`、`memory: 512Mi`、`startup-cpu-boost: true`（复用 `preview-service.yaml` 基线）。
  - 每次发版存活 **`15–60 min`**（默认 `30m`）且仅承受探针或轻量压测流量，强制禁止任何 `canary-*` 服务设置 `minScale >= 1`。
- **延迟与路由护栏（Latency & Routing）**：
  - **Mode B（Phase 2）严格复用 `fluxgate-helmrelease.yaml` 超时与兜底参数**：`connect_timeout 1500ms`、`read_timeout 5000ms`、`fallback_on_status 429 500 501 502 503 504 522 524`。
  - **排除名单**：沿用 `@agent_origin_only` 规则——**SSE 长连接、节点心跳与设备注册状态接口**（如 `/api/agent-server/v1/users/events`、`/api/agent-server/v1/status`、`/api/agent-server/v1/nodes/heartbeat`、`/api/overlay/v1/enrollment/*`、`/api/overlay/v1/devices/*`）永远钉在 `prod-k3s-v6` 集群内 Go 服务，不卸载至 Cloud Run。
  - 显式配置 `startupProbe` / `readinessProbe` 匹配业务健康端点（如 `/readyz`、`/healthz`、`/livez`），防止冷启动请求计入错误率。
- **回滚护栏（Rollback）**：
  - **Mode A**：探针任一项失败即直接终止 GitOps promote PR，零线上影响。
  - **Mode B**：依赖 Fluxgate `5s` ArcSwap 热重载 + `TraefikService` `failover`，异常时 `10s` 内权重归 `0%` 回切 `prod-k3s-v6`。
  - **Flagger 纪律**（复用 `six-chain-canary-checks.yaml`）：当任意 Canary 处于 `Progressing`（`weight > 0`）期间，**严禁执行 `flux reconcile helmrelease`**。

---

## 7. 发布成功彻底清理灰度副本闭环（Dual-Plane Post-Success Cleanup）

为彻底降低 `prod-k3s-v6` 发布期间与发布后的内存压力，Mode A / FluxGate / Flagger 必须同时满足**双平面清理闭环**：

1. **Cloud Run 平面（立即销毁 + 二次确认）**：
   - `shipyard-kit/.github/.github/workflows/reusable-canary-offload.yml` 默认 **`cleanup_after_probe: true`**：探针通过后立即执行 `gcloud run services delete canary-<svc>-<shortid>`，并追加 `gcloud run services describe` 二次确认服务已不存在（可选 `purge_stale_same_service: true` 顺带清理同服务已过期实例）。
   - 若因人工排障窗口显式传了 `cleanup_after_probe: false`，晋级后可通过 `canary-offload-reaper.yml`（`service_filter=canary-<svc>-<shortid>`, `force_immediate=true`, `dry_run=false`）立即回收，或交由 `*/15` 定时收割 + `90m` 硬上限兜底。
   - `billing-service` 已原生支持 `BILLING_INGEST_MODE=disabled`（`internal/config/config.go`、`internal/service/service.go`、`cmd/billing-service/main.go`），同时 `Makefile` 已移除旧 `cloud-run-source-deploy` 与 `:latest` 默认值。
2. **K3s / Flagger 平面（副本归零 + FluxGate 权重归零校验）**：
   - 使用 `shipyard-kit/.github/scripts/verify_canary_cleanup.py` 校验 `kubectl get canary -o json`、`kubectl get deploy -o json` 与 `gcloud run services list --format=json`：
     - `Canary.status.phase == "Succeeded"` 且 `status.canaryWeight == 0`；
     - 目标 `Deployment` 的 `spec.replicas == 0` 且 `status.readyReplicas == 0`（零残留 Surge Pod 占用 `prod-k3s-v6` RAM）；
     - 目标服务/SHA 对应的 `canary-*`（`managed-by=canary-offloader`）已彻底消失且无超期/孤儿服务。
   - Phase 2（Mode B）若启用 FluxGate `hybrid_proxy` 上游，删除临时实例前必须确认边缘权重已归 `0%`，并保持 `@agent_origin_only` 永远钉在集群内 Go 服务。

---

## 8. 观测云旁路验证（Guance RUM + `@cloudcare/gfeature-web` 零硬编码旁路接入）

为在不增加业务包体积、不产生厂商硬绑定、不占用 `prod-k3s-v6` 内存（`observability-prod/datakit` 当前 `0/0`）的前提下支持灰度旁路验证，`shipyard-kit/portal` 引入可插拔旁路层（`src/lib/guanceBypass.ts` + `src/components/analytics/GuanceBypass.tsx`）：

- **零硬编码与零强制依赖**：不向 `package.json` 添加 `@cloudcare/browser-rum` 或 `@cloudcare/gfeature-web`；源码中不写死任何 `applicationId`、`clientToken`、`site`、`endpoint` 或 `environment`。
- **默认关闭零请求**：未设置 `GUANCE_BYPASS_ENABLED=true`（或命中总开关 `NEXT_PUBLIC_ANALYTICS_DISABLED=1`）时渲染 `null`，**零 `<script>` 标签、零网络请求**；外层包裹 `<EmailPrivacyBoundary>`，确保 `/email*` 严格无追踪。
- **单镜像多环境运行时注入**：服务端 `RootLayout` 通过动态 bracket 读取 `process.env[key]`（兼容 `NEXT_PUBLIC_GUANCE_*` 回退），同一不可变 Docker digest 可在 Cloud Run / K3s 按运行时环境变量按需开关，无需重新构建。
- **双通道与 fail-open 特性评估**：
  - RUM 优先支持 **Public OpenWay**（`GUANCE_RUM_SITE` + `GUANCE_RUM_CLIENT_TOKEN` + `GUANCE_RUM_APPLICATION_ID`），亦兼容本地 **DataKit**（`GUANCE_RUM_DATAKIT_ORIGIN`）；自动附带 `version` 与 `canary_lane` 上下文。
  - Feature Flag 通过 `evaluateGuanceFeatureFlag` 兼容可选的 `@cloudcare/gfeature-web` / OpenFeature 运行时桥接（`window.__GUANCE_GFEATURE_CLIENT__`）或超时受控的 **OFREP** (`Mode.RemoteOfrep`) 接口；任意异常/超时/类型不匹配均 fail-open 回退默认值，并在 RUM 可用时上报 `gfeature_flag_evaluation`。
- **旁路核验入口**：浏览器 DevTools 执行 `window.__SHIPYARD_GUANCE_BYPASS__.status`（仅暴露脱敏元数据，绝不含 `clientToken` 或 `applicationId`）与 `evaluateFlag('<flag_key>', false, { targetingKey: 'smoke' })`；参考配置模板见 `shipyard-platform/gitops` 的 `services/prod-k3s-v6/web-saas-prod/guance-bypass-configmap.example.yaml`（默认关闭）。

---

## 9. 分阶段实施路线图（Phased Roadmap）

| 阶段 | 目标与范围 | 涉及仓库与核心交付物 | 验收标准（Exit Criteria） |
| :--- | :--- | :--- | :--- |
| **Phase 0：统一镜像与清理基线** | 统一 AR 镜像分发、修复路径漂移、打通 `ttl-expires-at` 标签规范与 `*/15` 孤儿收割。 | - `shipyard-kit/distribution`：`catalog/canary-images.yaml`、`scripts/mirror_canary_image.py`、`.github/workflows/mirror-canary-image.yml`（默认 `dry_run: true`）。<br/>- `shipyard-kit/billing-service`：修正 `deploy/gcp/cloud-run/*.yaml` 至 `serverless/`，新增 `scripts/cloudrun-canary-ttl-reaper.py` 与 `scripts/cloudrun-canary-deploy.sh`。<br/>- `shipyard-kit/.github`：新增 `reusable-canary-offload.yml` 与 `canary-offload-reaper.yml`（`*/15`，`90m` 硬上限，默认 `dry_run: true`）。 | 单元测试全绿；手动创建带 `ttl-minutes=15` 的 `canary-billing-smoke` 测试服务后，Reaper 在 `<= 30m` 内自动回收且零残留。 |
| **Phase 1：Mode A 预晋级卸载（已实机验证 ✅）** | 在 `prod-k3s-v6` 晋级前对 Cloud Run 临时实例跑完无副作用探针，通过后立即删除并切回 VPS 承接 100% 流量。 | - 统一由 `shipyard-kit/distribution` 镜像至 `asia-northeast1-docker.pkg.dev/xworktech-canary/serverless/<svc>`（[`distribution#11`](https://github.com/shipyard-kit/distribution/pull/11)）。<br/>- `billing-service#84` 原生支持 `BILLING_INGEST_MODE=disabled`。<br/>- `reusable-canary-offload.yml` 默认 `cleanup_after_probe: true` + `describe` 二次确认。 | 2026-12-25 实机闭环通过：`canary-billing-a3870b1b`（`xworktech-canary` / `799190557803`）→ `/api/ping` 200 → 立即删除并 `VERIFIED_ABSENT` → `verify_canary_cleanup.py` 全绿；VPS `prod-k3s-v6` 4/4 Canary `Succeeded`、`weight=0`、灰度副本全 `0`。 |
| **Phase 2：Mode B 线上加权灰度（未来演进）** | 仅在 PG 池化层（Hyperdrive/PgBouncer）验证就绪且确实需要消除线上灰度 Surge 峰值后启用。 | - `shipyard-platform/gitops`：在 `services/prod-k3s-v6/ingress-prod/` 增加可选 `ExternalName` + `TraefikService` 加权或 Fluxgate `hybrid_proxy` Canary 配置模板（默认 `weight 0` 关闭），并接入删除前 `weight==0` 校验。 | `10% → 50% → 0%` 演练与故障注入回切 `< 10s` 通过；`max_connections=60` 峰值占用 `< 70%`。 |

---

## 10. 实机验收记录与两条关键工程经验（2026-12-25）

- **托管组织与项目**：`astral3100-org`（`556846462145`）→ 项目 **`xworktech-canary`**（`799190557803`），已关联 `haitaopan@xworktech.com`（仅 `roles/viewer`，不运行计算资源）、`manbuzhe2010@gmail.com`、`manbuzhe2026@gmail.com`；GitHub WIF 池 `github-actions-pool` / Provider `github-oidc`（限定 `assertion.repository_owner == 'shipyard-kit'`）。
- **端到端验证事实**：
  - `shipyard-kit/distribution` 通过 WIF 将 `billing-service` 推送至 `asia-northeast1-docker.pkg.dev/xworktech-canary/serverless/billing-service@sha256:046f47da6fbad454c79796032f8128628711b25e50bfe484d9255a014a4e8a6f`（`31.4 MB`）。
  - 部署 `canary-billing-a3870b1b`（`min=0, max=1`, `512Mi`, `BILLING_INGEST_MODE=disabled`, `DATABASE_RUNTIME_ROLE=standby`, `ttl-minutes=15`）并就绪（Revision `canary-billing-a3870b1b-00001-x9l`）。
  - 使用 ID Token 探测：`/api/ping` → **HTTP 200**；`/healthz` → HTTP 404（Cloud Run 外层保留）；`/readyz` → HTTP 503（standby 预期 fail-closed）。
  - 立即删除并通过 `gcloud run services describe` 确认 **`VERIFIED_ABSENT`**；`verify_canary_cleanup.py` 输出 `OK: dual-plane canary cleanup verified (canaries=0, target_deployments=0, managed_cloudrun=0)`。
  - VPS `prod-k3s-v6` 保持 4 个 `*-primary` 承接 100% 流量，4 个 Flagger Canary 全为 `Succeeded`、`weight=0`、灰度副本 `replicas=0`，可用内存 `702Mi`。
- **两条必记工程经验**：
  1. **Cloud Run 探针路径**：Google Cloud Run 外层网关保留 `/healthz`（直接返回 Google 404 页面）。Mode A 探测 `billing-service` 必须优先探测 **`/api/ping`**（以及连接真实只读库时的 `/readyz`），避免误用 `/healthz`。
  2. **Managed Standby DSN**：`dbruntime.ConnectionIdentity` 调用 `pgx.ParseConfig` 校验连接指纹时，standby 测试 DSN 必须显式携带 **`?sslmode=disable`**，否则 `pgx` 会生成隐式 TLS fallback host 导致指纹拒绝启动。

---

## 11. 调研依据与仓库引用清单（Grounded Repo References）

| 引用路径 | 关键已核实事实 |
| :--- | :--- |
| `prod-k3s-v6.svc.plus` 只读审计（`2026-12-25 04:22–04:24 UTC`） | `3.8Gi` RAM / `701Mi` available / `zram0` `218Mi` used；`allocatable=3925.7Mi`，`req=2492.0Mi (63.5%)`，`lim=4970.0Mi (126.6%)`；`postgresql-pg18-0`（PG 18.7）；2026-12-22 历史 OOMKills。 |
| `shipyard-platform/gitops` — `services/prod-k3s-v6/web-saas-prod/helmrelease.yaml` | 4 个核心服务 `replicas: 0`（Flagger 接管）、资源配额、`flagger` `32Mi/128Mi`、`console` 依赖后端服务 URL 列表。 |
| `shipyard-platform/gitops` — `services/prod-k3s-v6/web-saas-prod/canary-{console,accounts,billing,controller}.yaml` | 4 个 Flagger Canary（`provider: traefik`, `interval: 15s`, `threshold: 5`, `maxWeight: 50`, `stepWeight: 10`, `progressDeadlineSeconds: 300`）。 |
| `shipyard-platform/gitops` — `services/prod-k3s-v6/web-saas-prod/{flagger-loadtester,cloudflared-pg-tunnel,database-vault-secrets}.yaml` | `flagger-loadtester:0.39.0`（`32Mi/128Mi`）、私有 PG 隧道（`32Mi/96Mi`）、Vault + ESO 同步。 |
| `shipyard-platform/gitops` — `services/prod-k3s-v6/postgresql-prod/helmrelease.yaml` | `max_connections: '60'`、`shared_buffers: '256MB'`、`resources: 512Mi/768Mi`、`probe timeoutSeconds: 5`。 |
| `shipyard-platform/gitops` — `services/prod-k3s-v6/ingress-prod/{traefik-helmrelease,fluxgate-helmrelease,fluxgate-noncore-routes}.yaml` | `traefik-ingress` `replicas: 1`（`96Mi/256Mi`）、`fluxgate` `24Mi/64Mi`、`5s` ArcSwap 热重载、`1500ms/5000ms` 超时兜底、`@agent_origin_only` 钉死本地 Go。 |
| `shipyard-kit/.github` — `templates/flagger/six-chain-canary-checks.yaml` | 6 大链路（Homepage/Register/Login/Nodes/Sync/Subscription）4 个 Canary 共 12 个 secret-free Webhook 模板及 `postPromotionSmoke` 护栏。 |
| `shipyard-kit/knowledge` — `docs/reference/xconnect-docs/runbooks/2026-12-24-xconnect-gitops-flagger-canary-api-checkpoints.zh.md` | 六大链路 API 检查点规范与实测基线。 |
| `shipyard-kit/distribution` — `catalog/canary-images.yaml`, `scripts/mirror_canary_image.py`, `.github/workflows/mirror-canary-image.yml` | 统一 `GHCR → Artifact Registry (serverless)` 镜像目录与干跑优先校验流程。 |
| `shipyard-kit/billing-service` — `deploy/gcp/cloud-run/*.yaml`, `scripts/cloudrun-canary-deploy.sh`, `scripts/cloudrun-canary-ttl-reaper.py` | 修正 `serverless/` 路径漂移、Mode A 临时部署约束与 `*/15` TTL 收割器。 |

## License / 许可

- 主协议：[Apache-2.0](../../../../LICENSE)
- 附加协议：[NO CLAUDE License (`MITNC-1.0`)](../../../../LICENSE-MITNC-1.0)（来源：<https://github.com/the-shop/mitnc>）
