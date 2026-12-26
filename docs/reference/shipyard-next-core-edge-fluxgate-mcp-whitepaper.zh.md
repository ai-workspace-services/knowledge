---
title: Shipyard 下一版规划目标白皮书：云中立 Core + Edge 弹性分层、Fluxgate API 网关与 REST/MCP 双暴露
description: 面向 Shipyard 下一阶段演进的目标架构与跨仓 TODO 清单：借鉴 Cloudflare Bindings 模式但彻底去厂商绑定，将 Fluxgate 演进为轻量可扩展 API Gateway，统一支撑 All-in-One Vhost、All-in-K8s、自建分布式边缘与混合云弹性调度，并基于 Core API v1 唯一真源同步暴露 REST/RPC 与 MCP Tool Schema。
slug: shipyard-next-core-edge-fluxgate-mcp-whitepaper
lang: zh
date: 2026-12-25
updated: 2026-12-25
status: target-roadmap
category: reference
tags:
  - shipyard
  - architecture-roadmap
  - core-api-v1
  - edge-services
  - fluxgate
  - mcp
  - multi-topology
  - cloud-neutral
---

# Shipyard 下一版规划目标白皮书：云中立 Core + Edge 弹性分层、Fluxgate API 网关与 REST/MCP 双暴露

**基线衔接：[云中立 SaaS 平台架构与演进白皮书（`v2026.12.25`）](cloud-neutral-saas-architecture-whitepaper.zh.md) · 状态：下一版目标规划与实施 TODO 清单（`target-roadmap`）。**

> **核心架构原则**：借鉴 Cloudflare Workers / Pages 的 **「Web 标准 Fetch Handler + 声明式能力绑定（Bindings）」** 编程模式，但**绝不绑死 Cloudflare 厂商运行时**。同一份 `edge-services/` 代码通过薄启动入口（Entry Adapter）与 `Rigging` 绑定端口，在 **本地开发（`Workshop`）、All-in-One Vhost（`Dock`）、All-in-K8s（`Fleet`）、All-in-分布式自建边缘节点（`Fleet + Self-Edge`）、以及 Core + Edge 混合弹性调度（`Horizon`）** 五种形态下零修改运行；同时将 **`Fluxgate`（Rust / Pingora）** 演进为跨拓扑统一的轻量级可扩展 API Gateway，严守 Core API v1 的 **单写者边界（`single_writer: true`）** 与 **三层调用面隔离**。

---

## 一、总体架构：薄控制面 + `core-services` / `edge-services` 云中立分层

在微服务与服务网格“去重（Sidecarless / 薄网关）”与“务实（模块化核心 + 轻量边缘单元）”的演进趋势下，Shipyard 将运行面清晰收敛为两层：**核心权威层（`core-services/`）** 与 **轻量边缘层（`edge-services/`）**。

```mermaid
flowchart TB
    subgraph Clients["多端与智能体入口"]
        Web["Browser / Web / Mobile App"]
        Agent["XWorkMate / IDE / 外部 AI Agent"]
    end

    subgraph Traffic["统一南北向 API Gateway 与流量调度层（Fluxgate 核心化）"]
        Fluxgate["Fluxgate (Rust / Pingora · ~5.4MiB 冷启动)<br/>TLS/ACME + Vault · 5s ArcSwap 热重载 · Layer3 阻断 · JWKS 验签 · 多级回退与配额"]
        CF_GW["edge-services/gateways/ (仅托管 CF 入口按需启用)<br/>frontend-router · edge-gateway"]
    end

    subgraph EdgeLayer["edge-services/ · 云中立轻量边缘层（借鉴 CF Bindings · WinterCG 标准）"]
        EApps["apps/<br/>Portal 静态/SSR · Content 静态站"]
        EWorkers["workers/<br/>mcp-facade · public-config · distribution"]
        EState["stateful/<br/>task-session · profile-bridge"]
        EShared["shared/<br/>core-v1.gen.ts · core-v1-tools.gen.json · runtime-rigging"]
    end

    subgraph RuntimeAdapters["可插拔边缘运行时底座（借鉴 Bindings，去厂商绑定）"]
        RT_Local["Node 24 / 本地 workerd<br/>(All-in-One Vhost / 本地)"]
        RT_K8s["轻量 OCI 容器 / workerd Pod<br/>(All-in-K8s)"]
        RT_SelfEdge["区域 VPS + workerd + Fluxgate<br/>(All-in-分布式自建边缘)"]
        RT_Cloud["Cloudflare Workers & Pages / Cloud Run<br/>(托管弹性边缘)"]
    end

    subgraph CoreLayer["core-services/ · 核心权威层（Go + PostgreSQL 单写者）"]
        Accounts["accounts (Core API v1 真源)"]
        Billing["billing-service (目标权益单写者)"]
        Products["xconnect-controller · 产品核心服务"]
        PG[("PostgreSQL 18 (RLS Mode 1 · 单主库)")]
    end

    Web --> Fluxgate
    Web -.->|"可选托管 CF 边缘"| CF_GW
    Agent -->|"REST /v1/* 或 MCP Streamable HTTP"| Fluxgate
    Agent -.->|"可选托管 CF 边缘"| CF_GW
    CF_GW --> EApps
    CF_GW --> EWorkers
    CF_GW -->|"回源 / 故障回退"| Fluxgate
    Fluxgate -->|"h2c over UDS / 本地容器 / 远程上游"| EApps
    Fluxgate -->|"h2c over UDS / 原生契约转译"| EWorkers
    Fluxgate --> EState
    EWorkers --> EShared
    EdgeLayer -.->|"构建/启动时注入 Rigging Adapter"| RuntimeAdapters
    Fluxgate -->|"Layer 2 BearerOIDC + W3C TraceContext"| CoreLayer
    EWorkers -->|"仅调 Layer 2 /v1/* 白名单（禁碰 /v1/internal/*）"| CoreLayer
    Accounts --> PG
    Billing --> PG
    Products --> PG
```

### 1.1 标准目录与分类契约

| 层级 | 目录 / GitHub Topic | 职责定位 | 对应 Shipyard 组件 |
| :--- | :--- | :--- | :--- |
| **核心权威层** | `core-services/` | 权威状态、单写者、事务与重计算、Core API v1 真源 | `accounts`、`billing-service`、`xconnect-controller`、`postgresql` |
| **边缘应用** | `edge-services/apps/`（`edge-apps`） | 前端、SSR、静态站点与内容交付 | `portal`（公开页/静态构建）、`content-service`（静态 HTML） |
| **边缘无状态** | `edge-services/workers/`（`edge-workers`） | 无状态轻量 API、BFF、Webhook、分发重定向、**MCP 工具层** | `mcp-facade`（规划）、`portal-public-config`、`distribution`、`marketing-email-service`（轻量入口） |
| **边缘网关** | `edge-services/gateways/`（`edge-gateways`） | 南北向薄网关、路由分发、鉴权、SEO/Header、阻断 `/v1/internal/*` | 自建与混合主底座：`Fluxgate`（Rust/Pingora）；托管 CF 首跳：`frontend-router`、`edge-gateway` |
| **边缘有状态/异步** | `edge-services/stateful/`（`edge-distributed`） | 有状态会话协调、异步队列消费、Workflows、定时任务 | `task-session-orchestrator`、`xworkmate-profile-bridge`、`xconnect-edge-agent` |
| **边缘共享契约** | `edge-services/shared/`（`edge-shared`） | 跨运行时类型、统一错误信封、MCP Tool Schema、绑定抽象层 | `core-v1.gen.ts`、`core-v1-tools.gen.json`、`runtime-rigging` |

### 1.2 去厂商绑定机制：`edge-services/shared/runtime-rigging`

传统边缘代码之所以锁死在 Cloudflare，是因为业务层直接调用了 `env.KV`、`env.HYPERDRIVE`、`DurableObjectState` 等平台私有对象。Shipyard 借鉴其声明式绑定思想，在 `edge-services/shared/` 定义基于 **WinterCG Web 标准** 的六大抽象能力端口（Port），构建或启动时按环境注入适配器：

| 抽象能力端口（Port） | 业务代码调用方式 | 本地 / All-in-One Vhost 适配 | All-in-K8s / 自建边缘节点适配 | Cloudflare 托管边缘适配 |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP 入口** | 标准 `(req: Request, env: EdgeEnv) => Promise<Response>` | Node 24 Fetch Adapter / 本地开源 `workerd` | `workerd` 容器或 Node 24 Distroless Pod | Workers Module Syntax 原生导出 |
| **加密与验签** | WebCrypto `crypto.subtle`（JWKS 离线验签） | Node 24 / `workerd` 原生 WebCrypto | 原生 WebCrypto（零 CGo/OpenSSL 额外绑定） | Workers 原生 WebCrypto |
| **`KVPort`（缓存/配置）** | `env.cache.get/put(key, ttl)` | 进程内 LRU Memory / 本地 SQLite | Valkey / Redis 或节点本地 SQLite | Cloudflare KV / Cache API |
| **`DBPort`（只读/受控库连接）** | `env.db.connectionString` | 直连本机 PostgreSQL Unix Socket / TCP | 集群内 PgBouncer / Service DNS | Cloudflare Hyperdrive |
| **`BlobPort`（静态与分发包）** | `env.blob.get/head(key)` | 本地文件系统目录 | MinIO / S3 兼容对象存储 / 静态卷 | Cloudflare R2 / Pages Assets |
| **`ActorPort`（有状态单元）** | 单键串行状态机 + SQLite 语义 | 本地 SQLite 单实例进程 | K8s StatefulSet / PG `pgmq` + Advisory Lock | Cloudflare Durable Objects (SQLite) |

---

## 二、`Fluxgate`（Rust / Pingora）演进路线：云中立轻量级可扩展 API Gateway

不再让自建节点依赖高内存占用的 Go GC 反向代理或笨重的传统 API 网关集群，而是将 [`shipyard-platform/fluxgate`](https://github.com/shipyard-platform/fluxgate)（冷启动约 `5.4 MiB`，原生兼容 Caddyfile 声明式 DSL、支持 `ArcSwap` 无锁热重载、Vault KV v2 内存零化同步、纯 Rust ACME DNS-01 证书签发、有序多级回退链与 UTC `daily_budget` 配额控制）演进为贯穿全部五种部署拓扑的**统一轻量级可扩展 API Gateway**。

### 2.1 网关职责收敛：托管边缘与自建边缘“同契约、双引擎”

* **自建与混合底座（All-in-One Vhost / K8s / `1C1G` 自建边缘节点唯一网关）**：直接由 `Fluxgate` 一体化接管 **TLS 终止 + API Gateway 策略治理 + 本地 `h2c over UDS`（Unix Domain Socket）边缘服务挂载**，省去多层代理嵌套开销。
* **托管 CF 入口（可选外部加速）**：启用 Cloudflare 时，由 `edge-services/gateways/`（`frontend-router` / `edge-gateway`）执行同构边界契约，并在超额或上游异常时回源/回退至 `Fluxgate`。

### 2.2 `Fluxgate` 可扩展插件流水线规划（基于 Pingora `ProxyHttp` 阶段钩子）

在保持核心常驻内存 `<15 MiB`、零 GC 停顿的前提下，按编译期 Rust Trait 模块（后续可选配受限 Wasm Filter）分四步扩展 API Gateway 治理能力：

| 演进阶段 | 插件 / Filter 模块 | `Fluxgatefile` 声明式能力 | 解决的架构问题 |
| :--- | :--- | :--- | :--- |
| **已就绪 (`v0.2.x`)** | `tls_acme` + `vault` + `hybrid_tier` + `canary` | ACME DNS-01 + Vault CAS 多节点证书共享、多级有序回退链、UTC `daily_budget`、Header/Cookie 灰度路由、`h2c` over UDS | `1C1G` 边缘节点零 OOM 承载 TLS 入口与 CF / Cloud Run / 自建多级弹性分流 |
| **G1 · 边界与鉴权** | `surface_guard` + `oidc_jwks` | 声明式阻断外部访问 `/v1/internal/*` 与 `/v1/introspect`；Rust 原生离线缓存 `/.well-known/jwks.json` 验签 Layer 2 `BearerOIDC` | 将三层调用面隔离与鉴权下沉到网关层，未授权请求在微秒级直接拦截，不消耗后端/边缘运行时算力 |
| **G2 · 租户限流与信封** | `rate_limit` + `error_envelope` | 按 IP / `tenant_id` / 路由前缀的无锁令牌桶限流；网关层 `401/403/429/502/503/504` 自动包装为 Core API v1 **统一错误信封 JSON** | 隔离多租户“吵闹邻居（Noisy Neighbor）”，消除网关默认 HTML/纯文本报错破坏客户端与 Agent 解析 |
| **G3 · 全链路遥测** | `otel_trace`（受控采样） | 生成/透传 `X-Request-Id` 与 W3C `traceparent` / `baggage`，有界异步队列导出 OTLP（支持 `OTEL_SDK_DISABLED` 一键旁路） | 补齐南北向入口网关到 `accounts`、`billing-service` 与产品控制面的第一跳分布式追踪 |
| **G4 · 原生契约网关** | `openapi_mcp_bridge` | 直接加载 `cmd/corev1gen` 产出的 `core-v1-tools.gen.json`：在极小规格节点上可免起 Node/`workerd`，由 `Fluxgate` 原生将 `POST /mcp`（`tools/list`、`tools/call`）转译为 `/v1/*` 请求 | 让 `core-v1-tools.gen.json` 成为真正的跨引擎契约：托管边缘由 TS `mcp-facade` 执行，极限自建节点支持 UDS 挂载或 `Fluxgate` 原生转译 |

---

## 三、全场景五种弹性部署拓扑矩阵

同一套 `core-services/` + `edge-services/` 制品，通过 GitOps `RuntimeSelection`、`EdgeRoutingConfig` 与 Shipyard `Voyage` Profile 声明式切换，无需改动业务代码：

| 目标拓扑模式 | 对应 `Voyage` | `core-services/` 运行位置 | `edge-services/` 运行位置 | 网关与流量调度 | 适用场景与核心弹性收益 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0. 本地开发** | `Workshop` | 本机 Go 进程 / Compose + 本地 PG | 本机 `node` / `workerd` 热重载进程 | 直连或本地 `Fluxgate` | **零云账号离线开发**；单条命令跑通 Web、Core API v1 与 `mcp-facade` 联调。 |
| **1. All-in-One Vhost** | `Dock` | 单台 VPS（Docker Compose / systemd）运行 Go 服务 + PG | **同机轻量运行** `edge-services`（通过 **`h2c` over UDS** 挂载于 `Fluxgate` 后，或轻量单进程） | **单进程 `Fluxgate`**（一体化包揽 ACME TLS + API Gateway + 本地 UDS 路由，无需外层 Caddy/Nginx） | **极致低成本单机闭环**（`1C1G`/`2C4G` VPS 零 OOM 承载完整 SaaS + 静态文档站 + MCP），彻底解除外部 CDN 强绑定。 |
| **2. All-in-K8s** | `Fleet` | K3s/K8s Deployment + PG 主库（或托管 PG） | **同集群 K8s Deployment**（`workerd` / Node 24 Distroless Pod，支持 HPA 弹性扩缩） | K8s Gateway API / Traefik + **`Fluxgate` API Gateway 层** + Flagger Canary | **纯云中立容器标准交付**；适用于私有化交付、内网隔离环境或任意公有云托管 K8s 标准迁移。 |
| **3. All-in-分布式（自建边缘）** | `Fleet + Self-Edge` | 中心主可用区 K3s/VPS（严守 PG 单写者） | **多区域自建轻量边缘 VPS**（如亚太/欧美区域节点运行 `Fluxgate` + 本地 UDS `edge-services`） | GeoDNS / Anycast → 区域节点 **`Fluxgate`**（Vault CAS 共享证书、本地静态缓存、JWKS 验签、MCP 聚合，写请求经加密通道回中心） | **自建全球边缘网络**；在不使用第三方 Serverless CDN 或需自主掌控跨境线路时，保持同等边缘卸载能力且单节点网关内存 `<50 MiB`。 |
| **4. `core` + `edge` 混合弹性调度** | `Horizon` | 自托管 VPS/K3s（唯一主写者）+ Cloud Run 按需灰度/突发只读卸载 | **Cloudflare Workers/Pages + 自建 `Fluxgate` 边缘节点双活**（VPS 保留冷/热备兜底） | `EdgeRoutingConfig` + **`Fluxgate` 有序多级回退链**（`5s` ArcSwap 热更新、UTC `daily_budget` 配额执行、仅安全方法自动故障回退） | **高弹性生产推荐态**：日常充分利用低成本全球边缘算力，配额耗尽或外部边缘抖动时毫秒级无感退回自建节点，且**永不产生双写**。 |

> **跨拓扑不变铁律（Single-Writer & Safe Failover）**：无论采用哪种分布式或混合调度拓扑，凡涉及权益授予/撤销、租户切换、订单入账与成员变更等写路径，一律钉选至当前唯一写入方（`single_writer: true`）；`Fluxgate` 与 `edge-gateway` 的自动故障转移（Failover）仅对安全只读方法（`GET`、`HEAD`、`OPTIONS`，以及显式标记无状态无副作用判定的 `:check`）生效。

---

## 四、Core API v1 `REST/RPC + MCP/Tool Schema` 双暴露契约

为避免在多个 Go 服务和边缘节点重复手写并维护两套接口定义，Shipyard 以 `shipyard-kit/accounts/api/openapi/core-v1.yaml`（OpenAPI 3.1.0，4 组 16 端点）为**唯一契约真源**，自动投影出面向智能体的 MCP Tool Schema。

### 4.1 OpenAPI `x-mcp` 扩展规范

在 `core-v1.yaml` 每个 HTTP Operation 下显式声明 `x-mcp` 元数据（未声明或越权声明将由生成器编译期拦截）：

```yaml
x-mcp:
  expose: true                        # 是否导出至 sdk/mcp/core-v1-tools.gen.json
  tool: core_check_tenant_entitlement # 稳定全局工具名（snake_case，带 core_ 前缀防冲突）
  layer: client                       # 仅允许 layer: client (Layer 2 /v1/*) 暴露
  mode: readonly                      # readonly | write_confirm
  annotations:                        # 对齐 MCP 规范 ToolAnnotations
    readOnlyHint: true
    destructiveHint: false
    idempotentHint: true
    openWorldHint: false
```

### 4.2 Core API v1 全部 16 端点暴露与阻断矩阵

首期严格遵循“只暴露 Layer 2 无副作用只读查询与准入判定，彻底封堵 Layer 1 Cookie BFF、重签凭据与 Layer 3 单写者接口”的边界，共暴露 **9 个标准 MCP Tools**，显式阻断 **7 个敏感/内部端点**：

| 分组 | `operationId` | HTTP 路径 | `x-mcp.expose` | MCP Tool 名称 / 架构阻断原因 |
| :--- | :--- | :--- | :---: | :--- |
| **Identity & Tenant** | `getJWKS` | `GET /.well-known/jwks.json` | `false` | 底层公钥发现端点，供网关与 `mcp-facade` 离线验签使用，非业务工具 |
| | `getPrincipal` | `GET /v1/principal` | **`true`** | `core_get_principal`（只读：解析当前令牌绑定的主体、活跃租户、角色与作用域） |
| | `listTenants` | `GET /v1/tenants` | **`true`** | `core_list_tenants`（只读：游标分页列出当前主体可访问的租户列表） |
| | `switchTenant` | `POST /v1/tenants/{id}/switch` | `false` | **阻断**：涉及会话/令牌重签发，禁止智能体自行切换凭据作用域 |
| | `listTenantMembers` | `GET /v1/tenants/{id}/members` | **`true`** | `core_list_tenant_members`（只读：游标分页查询指定租户成员与角色） |
| | `introspectToken` | `POST /v1/introspect` | `false` | **阻断**：Layer 3 Internal S2S 令牌内省接口 |
| **Catalog** | `listCatalogProducts` | `GET /v1/catalog/products` | **`true`** | `core_list_catalog_products`（只读：纯产品能力目录，严禁含价格或渠道 SKU） |
| | `getCatalogProduct` | `GET /v1/catalog/products/{product_id}` | **`true`** | `core_get_catalog_product`（只读：查询单个产品能力集、依赖图与兼容范围） |
| | `listCatalogCapabilities` | `GET /v1/catalog/capabilities` | **`true`** | `core_list_catalog_capabilities`（只读：查询平台注册原子能力字典） |
| **Provisioning & Entitlements** | `getTenantEntitlements` | `GET /v1/tenants/{tid}/entitlements` | **`true`** | `core_get_tenant_entitlements`（只读：查询租户产品开通状态、允许动作与配额） |
| | `checkTenantEntitlement` | `POST /v1/tenants/{tid}/entitlements:check` | **`true`** | `core_check_tenant_entitlement`（**无副作用准入判定**：虽为 `POST`，但规范明确不改状态、不产生计费副作用） |
| | `grantEntitlement` | `POST /v1/internal/entitlements/grants` | `false` | **阻断**：Layer 3 单写者权益授予接口 |
| | `revokeEntitlement` | `POST /v1/internal/entitlements/revocations` | `false` | **阻断**：Layer 3 单写者权益撤销接口 |
| **Usage & Audit** | `ingestUsageEvents` | `POST /v1/internal/usage/events` | `false` | **阻断**：Layer 3 内部计量事件批量入账 |
| | `recordAuditEvent` | `POST /v1/internal/audit/events` | `false` | **阻断**：Layer 3 内部审计事件写入 |
| | `listTenantAuditEvents` | `GET /v1/tenants/{tid}/audit-events` | **`true`** | `core_list_tenant_audit_events`（只读：租户作用域脱敏审计记录游标检索） |

> **产品与生态层扩展工具集（非 Core API v1 内核，按插件清单组合挂载）**：
> - **静态知识与内容（`content-service` / `knowledge`）**：`docs_search`、`docs_read`（直接读取静态索引或对象存储）；
> - **多端软件包分发（`distribution`）**：`distribution_get_latest`、`distribution_get_install_cmd`；
> - **只读可观测与 DBA 诊断（`postgresql` / `opencost` / `observability`）**：复用 `dba_ro` 只读诊断与成本查询工具；
> - **应用面任务与连接（`task-session-orchestrator` / `xconnect-controller`）**：优先暴露状态查询与连通性诊断；任何修改类动作必须要求 `write_confirm` 人工确认与 `Idempotency-Key`。

### 4.3 `cmd/corev1gen` 零依赖生成器扩展与红线门禁

在 `shipyard-kit/accounts/cmd/corev1gen` 现有 Go（`pkg/corev1types/types.gen.go`）与 TypeScript（`sdk/typescript/core-v1.gen.ts`）输出之外，新增 `-mcp-out sdk/mcp/core-v1-tools.gen.json`（纳入 `--check` CI 门禁）：

1. **双视图确定性清单**：
   * `tools[]`：标准 MCP `tools/list` 响应结构（`name`、`description`、`inputSchema`、`annotations`），自动展开 `#/components/parameters/*` 与 `#/components/schemas/*` 为自包含 JSON Schema；
   * `httpBindings`：每个工具对应的 `{ operationId, method, pathTemplate, pathParams[], queryParams[], hasBody }` 声明，使下游 `mcp-facade` 与 `Fluxgate` 均能**纯配置驱动转发，零硬编码路由**。
2. **编译期 Fail-Closed 红线校验**：
   * 凡路径命中 `/v1/internal/*`、`/.well-known/*`、`/v1/introspect` 或 `/switch` 且 `x-mcp.expose: true` 的，直接拒绝生成并报错；
   * 凡 `x-mcp.expose: true` 但缺少 `BearerOIDC` 安全要求，或 Schema 出现 `stripe_price_id`、`apple_product_id` 等核心禁用字段的，直接报错；
   * 强制 `core-v1.yaml` 全部 Operation 显式包含 `x-mcp` 块，杜绝新增接口静默漏审。

### 4.4 `edge-services/workers/mcp-facade` 便携式三载体骨架

采用 100% Web 标准实现的无状态 MCP Streamable HTTP（`POST /mcp`）薄适配层：

```text
edge-services/
├── shared/
│   └── core-v1-mcp/                  # 引用 sdk/mcp/core-v1-tools.gen.json 与统一错误信封类型
└── workers/
    └── mcp-facade/
        ├── package.json              # 零厂商运行时强依赖
        ├── tsconfig.json
        ├── wrangler.jsonc            # [载体 1] Cloudflare Workers 部署配置
        ├── workerd.capnp             # [载体 2] 自建边缘节点 / 本地开源 workerd 运行配置
        ├── Dockerfile                # [载体 3] All-in-One Vhost / K8s / Cloud Run (Node 24 Distroless)
        ├── src/
        │   ├── app.ts                # Web 标准核心: createMcpFacadeHandler(manifests[]) -> fetch(req, env)
        │   ├── mcp-protocol.ts       # JSON-RPC 2.0: initialize / ping / tools/list / tools/call
        │   ├── auth-jwks.ts          # 基于 WebCrypto crypto.subtle 的离线 JWKS 验签 + ETag/TTL 缓存
        │   ├── proxy-executor.ts     # 按 httpBindings 拼装上游 /v1/* 请求，透传 Bearer + W3C TraceContext
        │   ├── guardrails.ts         # 硬阻断 /v1/internal/*、参数校验、超时控制、统一错误信封映射
        │   ├── rigging.ts            # EdgeEnv 端口定义 (CORE_API_ORIGIN, JWKS_URL, KVPort 可选缓存)
        │   └── entries/
        │       ├── cloudflare.ts     # CF Worker 薄入口
        │       └── node.ts           # Node 24 薄入口（同时支持 TCP 端口与 Unix Domain Socket 挂载至 Fluxgate）
        └── test/
            └── mcp-facade.test.ts    # 覆盖 401 拒绝、tools/list、tools/call 透传、Layer 3 阻断、Trace 透传
```

* **零特权凭据驻留（Zero S2S Secret at Edge）**：`mcp-facade` 不保存任何 `ServiceToken` 或数据库凭据；强制校验调用方 `Authorization: Bearer <OIDC_JWT>` 并原样透传给 `CORE_API_ORIGIN`，确保后端租户鉴权与 PostgreSQL RLS 100% 按真实主体生效。
* **全链路追踪串联**：自动提取或生成 `X-Request-Id` 与 W3C `traceparent` / `baggage` 透传至后端服务，无缝接入平台 OpenTelemetry 调用链拓扑。

---

## 五、下一版分阶段实施路线图与跨仓 TODO List

> **默认工程决策基线**：
> - **D1（`mcp-facade` 首期落仓位置）**：默认优先落在 `shipyard-kit/accounts/edge-services/workers/mcp-facade/`，同仓直连 `sdk/mcp/core-v1-tools.gen.json`，保证 SaaS 内核模板开箱即用且 CI `corev1gen --check` 零跨仓版本漂移；待多仓库共享成熟后再抽取独立 `edge-shared` 包。
> - **D2（首期 MCP 工具范围）**：锁定上表 **9 个 Core API v1 Layer 2 只读/无副作用工具**（含 `POST /v1/tenants/{tid}/entitlements:check`）。

### Phase 1 · Core API v1 `x-mcp` 契约真源与生成器门禁（归属：`shipyard-kit/accounts`）

- [x] **P1.1 补齐 `core-v1.yaml` 16 端点 `x-mcp` 标注**（已合入 [`accounts#432`](https://github.com/shipyard-kit/accounts/pull/432)，`1ac0ec8`）：为 9 个 Layer 2 只读/判定操作标记 `expose: true` 及 `ToolAnnotations`，为 7 个公钥发现/重签令牌/Layer 3 操作显式标记 `expose: false` 并附 `reason`。
- [x] **P1.2 扩展 `cmd/corev1gen` 输出 `sdk/mcp/core-v1-tools.gen.json`**（已合入 [`accounts#432`](https://github.com/shipyard-kit/accounts/pull/432)，`1ac0ec8`）：新增 `cmd/corev1gen/mcp.go` 与 `-mcp-out` 默认路径 `sdk/mcp/core-v1-tools.gen.json`（482 行，`schemaVersion: "1.0.0"`），支持 `$ref` 展开与确定性排序的 `tools[]` / `httpBindings`，并接入 `corev1gen --check`。
- [x] **P1.3 编译期安全门禁单测**（已合入 [`accounts#432`](https://github.com/shipyard-kit/accounts/pull/432)，`1ac0ec8`）：`cmd/corev1gen/main_test.go` 新增 11 项负向门禁断言（覆盖越权暴露 `/v1/internal/*`、`*/switch`、漏标 `x-mcp`、缺少 `BearerOIDC`、禁用商业字段与字段冲突）；CI 9/9 全绿。

### Phase 2 · 云中立 `edge-services` 运行时端口与 `mcp-facade` 三载体落地（归属：`shipyard-kit/accounts` & `shipyard-kit/portal`）

- [x] **P2.1 落地 `edge-services/workers/mcp-facade` 核心与三套薄入口**（已合入 [`accounts#433`](https://github.com/shipyard-kit/accounts/pull/433)，`99fe828`）：实现无厂商锁定的 Web Standards `src/` 核心（16 文件、零 `cloudflare:*` 导入、零运行时 npm 依赖、零 S2S 凭据驻留，直接导入 `sdk/mcp/core-v1-tools.gen.json`），配齐 Cloudflare Workers（`cloudflare.ts` + `wrangler.jsonc`）、Node 24 TCP / Fluxgate Unix Domain Socket + `Dockerfile`（环境变量 `CORE_API_BASE_URL` / `UNIX_SOCKET`）及 `workerd.capnp`。
- [x] **P2.2 补齐跨运行时自动化测试**（已合入 [`accounts#433`](https://github.com/shipyard-kit/accounts/pull/433)，`99fe828`）：采用 Node `v24.20.0` 原生 `node:test` + `node:assert/strict`（`7/7` 通过），覆盖 `/healthz`、未授权/过期/错签 `401` 信封、`initialize`/`ping`/`tools/list`（精确 9 工具）、ES256 密钥轮换与 `KVPort` ETag 缓存、`tools/call` GET/POST 与 Bearer + TraceContext 透传、`/v1/internal/*` 与 `/switch` 硬阻断（`403`）及 `node.ts` TCP/UDS 实测启动；CI 全绿。
- [x] **P2.3 接入周度表面盘点与漂移巡检（`shipyard-kit/portal` & `shipyard-kit/.github`）**（扫描器与单测已合入 [`portal#689`](https://github.com/shipyard-kit/portal/pull/689)，`1415b1a4`）：扩展 `scripts/discover-surface-inventory.mjs` 扫描 `core-v1-tools.gen.json` 与 `mcp-facade` 入口，新增 `mcp_layer_violation`、`mcp_openapi_drift` 与 `mcp_forbidden_field` 三类漂移校验（`16/16` 单测全绿，实测 `accounts` `99fe828` 0 漂移，CI `31/31` 通过）。
- [ ] **P2.4 扩展静态内容与分发只读清单（`content-service` & `distribution`）**：按同一 `*-tools.gen.json` 规范提供 `docs_search`/`docs_read` 与 `distribution_get_latest` 工具包，支持在 `mcp-facade` 按 Profile 组合挂载。

### Phase 3 · `Fluxgate` 轻量级可扩展 API Gateway 演进（归属：`shipyard-platform/fluxgate`）

- [x] **P3.1 落地 `G1` 边界守卫与离线 JWKS 鉴权模块（`surface_guard` + `oidc_jwks`）**（已合入 [`fluxgate#28`](https://github.com/shipyard-platform/fluxgate/pull/28)，`c963687`）：支持 `Fluxgatefile` 声明式拦截 `/v1/internal/*` 与 `/v1/introspect`（403 统一信封）及 `ArcSwap` 缓存 JWKS 离线验签 RS256/ES256（401 统一信封、`Zeroizing` 零日志），`cargo test` `70/70` + 双架构 CI 全绿。
- [x] **P3.2 落地 `G2` 无锁租户限流与统一错误信封（`rate_limit` + `error_envelope`）**（已合入 [`fluxgate#29`](https://github.com/shipyard-platform/fluxgate/pull/29)，`676f8d7`）：分片定点令牌桶（`max_entries` 有界基数、基于已验签 `VerifiedClaims`、429 + `Retry-After`）与统一 Core API v1 JSON 错误信封重写（透传合法 JSON），零新增 Cargo 依赖。
- [x] **P3.3 落地 `G3` 受控 OTLP 追踪（`otel_trace`）**（已合入 [`fluxgate#29`](https://github.com/shipyard-platform/fluxgate/pull/29)，`676f8d7`）：声明式 `otel_trace` 支持 `sample_ratio`/`exclude_prefix`/`OTEL_SDK_DISABLED=true`，在 `apm` Cargo feature 下启用有界 `BatchSpanProcessor`（`2048`/`512`/`5s`），并始终保障首跳 W3C `traceparent`/`baggage`/`X-Request-Id` 透传（`82/82` 默认 + `83/83` `--features apm` + 双架构 CI 全绿）。
- [ ] **P3.4 探索 `G4` 原生 OpenAPI-MCP 契约转译模块（`openapi_mcp_bridge`）**：支持在 `Fluxgate` 直接加载 `core-v1-tools.gen.json` 完成 `POST /mcp` → `/v1/*` 零外部运行时转译，服务 `1C1G` 极致资源受限节点。

### Phase 4 · 五种弹性拓扑一键装配与切换演练（归属：`shipyard-platform/gitops` & `playbooks` & `shipyard-kit/.github`）

- [x] **P4.1 `Dock`（All-in-One Vhost）单机模板验收**（已合入 [`shipyard-kit/.github#88`](https://github.com/shipyard-kit/.github/pull/88)，`3060e71`）：`templates/dock-all-in-one-vhost/` 交付 PG18 + `accounts` + UDS 挂载 `mcp-facade`（HTTP/1.1 `unix//run/shipyard-edge/mcp-facade.sock`）+ `Fluxgate` 单入口 Compose 与 `systemd/` 单元，离线校验与 `fluxgate validate --strict-gitops --offline` 全部通过。
- [ ] **P4.2 `Fleet`（All-in-K8s）容器化边缘编排**：已在 `shipyard-kit/.github` `templates/flagger/six-chain-canary-checks.yaml` 补齐可选 `mcpFacade` 免密钥 `/mcp` 探针模板；待完成 `mcp-facade` Helm / GitOps 清单接入与线上演练。
- [ ] **P4.3 `Fleet + Self-Edge`（自建分布式边缘节点）演练**：在区域边缘 VPS 基于 `Fluxgate` + Vault CAS 共享证书 + 本地 UDS `edge-services` 验证就近静态缓存、离线 JWKS 验签与 MCP 读聚合，确认写请求严格回源中心单写者。
- [ ] **P4.4 `Horizon`（Core + Edge 混合弹性调度）双活演练**：基于 `RuntimeSelection`、`EdgeRoutingConfig` 与 `Fluxgate` 多级有序回退链（含 UTC `daily_budget` 配额阈值模拟与上游注入故障），验收 Cloudflare / 自建边缘 / 核心集群之间的零双写无感切流。

---

## 相关文档

- [云中立 SaaS 平台架构与演进白皮书（`v2026.12.25` 基线）](cloud-neutral-saas-architecture-whitepaper.zh.md)
- [全量路由、SSR 与后端 API 动态盘点清单](core-api-v1-surface-inventory.zh.md)
- [XConnect 自托管与 Cloudflare 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md)
- [轻量全栈系统的特性环境、全链路泳道与渐进发布](feature-environments-traffic-lanes-k3s-whitepaper.zh.md)
