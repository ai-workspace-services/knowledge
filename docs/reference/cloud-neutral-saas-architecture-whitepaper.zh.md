---
title: 云中立 SaaS 平台架构与演进白皮书
description: 借鉴 AWS SaaS Lens，用共享控制面、可组合的产品模块和分级租户隔离支撑 XConnect、XConnect-Zero 与 XWorkMate，说明开通、计量、迁移和扩展的决策依据。
slug: cloud-neutral-saas-architecture-whitepaper
lang: zh
date: 2026-12-04
updated: 2026-12-25
status: published-baseline
category: reference
tags: [portal, accounts, billing, content-service, distribution, xconnect, xconnect-zero, xworkmate, ai-workspace, fluxgate, opentelemetry, core-api-v1, postgresql-18, cloud-run, surface-manifest, rls, static-analysis, architecture-governance]
---

# 云中立 SaaS 平台架构与演进白皮书

**2026-12-25（基线 `v2026.12.25`）· 完整技术栈、目标架构、多形态部署与 Core API v1 落地白皮书。**

目标是让个人或小团队用一套控制服务运营多个产品站和多端 App。架构围绕 **共享 SaaS 内核 + 产品模块 + 基础设施适配器 + 产品 Profile** 演进。先用 XConnect 验证订阅和交付，再用 XConnect-Zero 验证网络授权，最后用 XWorkMate / AI Workspace 验证不同产品如何协作完成任务。

[Shipyard 社区版](#shipyard-社区版) 将这套架构整理为可复用的多租户建站模板。

**核心决策**是让多个产品复用一套租户与权益规则，各自掌握业务数据和执行过程。新增产品先接入[四类共享契约](#内核只固定四类契约)，按需选择[隔离模式](#共享优先按能力选择隔离强度)。首期沿用现有进程和仓库，由产品接入的实际成本决定下一次拆分。

## 开放的 AI 工作空间

用户可以从任一端提出任务，选择获准使用的模型、Agent、工具和数据，随后在另一端查看进度、接手或取回结果。**AI Workspace 组织用户的工作，XWorkMate 提供交互和执行入口，XConnect 提供按需连接，Open Platform 汇集可复用的开放解决方案。** 个人可以只用连接服务，也可以只用工作区处理公开资料。涉及私有资源时，才按资源策略引入 XConnect-Zero。

以「用团队资料生成一份周报」为例，用户在桌面端选择资料范围，Agent 通过只读工具取回允许使用的内容，模型根据获准发送的片段起草报告，用户在手机上检查引用并保存。发布到外部系统是另一个动作，需要单独的写入授权。用户应能查到委托人、读取范围、执行记录，以及结果和费用的归属。

| 工作空间中的角色 | 在周报任务中的责任 | 可以独立替换或撤销的部分 |
| --- | --- | --- |
| **XWorkMate** | 展示任务、来源、进度和交付物，支持跨端接手。 | 切换客户端时沿用工作区、会话和运行标识。 |
| **XConnect / XConnect-Zero** | 按需提供连接和私有资源访问路径。 | 网络可达后，资料服务仍须核对文档权限。撤销网络访问后，任务不得绕过策略重试。 |
| **Open Platform 开放解决方案** | 提供周报方案的参考架构、连接器契约、部署说明和验收方法。 | 团队可以替换模型、资料源或部署环境，保留来源和审计记录。 |
| **Models** | 根据任务所允许的数据范围和预算生成草稿。 | 备选模型也必须满足数据处理约束，无法满足时由用户决定是否缩小范围。 |
| **Agents** | 规划步骤、保存执行进度、处理取消与恢复。 | 受委托范围约束，恢复时重新核对授权，跳过已经完成的外部写入。 |
| **Tools 与数据源** | 检索、引用、保存或发布。数据源掌握原文访问权，工作区记录引用版本和结果归属。 | 读取、修改和对外发布分别授权。移除连接器后停止新调用，按保留策略处理已有副本。 |

**开放程度分三步推进。** 先让网页和原生客户端使用同一组版本化接口，再让自有产品通过公开契约组合能力，最后用一个外部只读连接器验证接入、限额、撤权和卸载。只有在外部开发者确实需要独立发布时，才将已验证的接口整理为 SDK。共享内核始终可以在未启用 AI 模块的环境里完成登录、订阅和产品管理。

## 产品、技术、生态、扩展与开源

这五个维度用于判断一项新能力是否值得长期维护。以团队周报为例，用户购买或启用工作区，开发者接入资料源，运维者选择自托管方案。三方可以各自升级或退出，前提是数据、授权和版本边界明确。

### 产品 · 让每个产品独立完成一件事

个人用户通过 XConnect 获取客户端并建立连接。团队管理员通过 XConnect-Zero 管理私有网络。知识工作者在 XWorkMate / AI Workspace 中完成并交付任务。每个产品应有独立的首次使用流程、支持入口和退出方式。仅当任务确实依赖另一项能力时，才解释依赖、费用和授权范围。

分别观察首次连接成功率、首个受控网络接入成功率、首个跨端任务交付率。组合体验另看从授权资料源到生成可核查报告所需的时间。先记录失败环节，再决定应改进单个产品还是产品间的协作。

### 技术 · 让同一套业务能力可以迁移

以 Rust 代理、Next.js / TypeScript、Go API 和 PostgreSQL 为自托管基线。产品 Profile 选择模块，环境配置绑定基础设施。每套方案都要说明最少需要哪些进程、哪些状态必须持久化、哪些外部服务可以替换。优先保证一台主机能承载基本流程，再按访问量和隔离需求选用 K3s、边缘分流或独立服务。

用搬迁演练衡量可迁移性。由另一位维护者在新环境恢复同一产品的配置和数据，核对账户、权益、资源权限及交付物，记录恢复耗时、人工步骤和仍依赖原环境的服务。涉及密钥时重新绑定目标环境的凭据引用。

### 生态 · Open Platform 是一套开放解决方案

**Open Platform 是面向自托管用户、开发者和集成团队的开放解决方案集合（Solutions）。** 它把产品模块、基础设施适配器、模型、Agent、工具、数据与第三方扩展契约组合成可复现的实践。规划中不为方案集合单设产品 Profile、账户体系或订阅。方案可以只用一个产品，也可以连接多个产品和团队已有的系统。

| 候选方案 | 谁来使用，如何组合 | 如何验收和退出 |
| --- | --- | --- |
| [自托管与混合交付](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md) | 小团队以 Portal、Accounts 和 PostgreSQL 部署产品站，按需接入 Fluxgate 与公开边缘缓存。 | 关闭边缘分流后仍能登录、订阅并访问首页，能将数据恢复到另一环境。 |
| [团队私有网络接入](xconnect-zero-control-data-plane/README.md) | 管理员把现有身份源、XConnect-Zero 和内部资料服务组合起来，分别控制网络成员资格和文档访问权。 | 新成员仅可访问获准资源。离组后验证网络和资料权限均已撤销。 |
| [跨端 AI 知识协作](ai-workspace-agent-memory-variants.zh.md) | 集成团队为 XWorkMate 接入自选模型、只读资料连接器和周报 Agent。私有资料按需使用受控网络。 | 用户能追溯引用、接手任务、导出报告。替换模型或移除连接器后，已保存成果仍按权限可读。 |

每套方案以一份版本化说明交付，列出适用场景、维护者、依赖版本、示例配置、部署成本、数据流向、验收步骤和退出方法。Knowledge 维护方案目录并链接实现仓库。产品团队负责接口兼容，集成方负责具体组合的复现和支持。先由另一团队独立复现，再标注为已验证。长期无人维护的版本标明停止支持日期和替代路径。

### 扩展 · 先稳定契约，再开放第三方接入

产品 Profile 回答用户能进入哪些功能，扩展契约定义一种能力如何接入，解决方案说明如何把多种能力组合起来。例如，同一个只读资料连接器可以同时用于周报和知识检索，两套方案分别声明数据范围，授权不能跨工作区继承。

1. **仓库内复用**。用现有注册表接入一种资料源，定义稳定 ID、输入输出、权限、错误语义和兼容版本。用第二种实现验证消费者能否在不改业务流程的情况下切换。
2. **独立集成**。提供最小示例、模拟数据和契约用例。外部维护者应能独立完成安装、授权、升级、回退和卸载。新增写入权限时重新征得授权。
3. **按需开放发布**。有多个持续维护的实现后，再评估 SDK 和扩展目录。目录披露来源、权限、兼容范围与维护状态。对需要独立运行的扩展限制资源和凭据范围，停用时撤销令牌、停止任务并说明数据去向。

### 开源 · 明确可复用范围和维护责任

开放方案需要分别说明源码、示例配置、文档、模型和第三方资源的使用条件。以 **2026-12-25** 核对的 **`shipyard-kit` 15 个活跃仓库（0 个已归档）** 为基线，各活跃仓库均已统一主协议与附加协议声明（具体发布包仍须按所含依赖单独核对）。

| 核对结果（2026-12-25 复核） | 涉及仓库与说明 |
| --- | --- |
| **14 个活跃仓库根目录使用 Apache-2.0 主协议** | `portal`、`accounts`、`knowledge`、`content-service`、`postgresql`、`.github`、`edge-gateway`、`frontend-router`、`billing-service`、`distribution`、`marketing-email-service`、`portal-public-config`、`scoop-bucket`、`homebrew-tap`。其中 `postgresql` 的 `README.md` 与根 `LICENSE` 已对齐为 Apache-2.0；`shipyard-platform/postgresql.svc.plus` 已归档。 |
| **1 个活跃仓库分别说明内容与代码** | `ebooks` 保留内容 [CC BY-SA 4.0](https://github.com/shipyard-kit/ebooks/blob/main/LICENSE) 与代码 [MIT](https://github.com/shipyard-kit/ebooks/blob/main/LICENSE-code)。方案引用时分别标注。 |
| **活跃仓库统一补充 `LICENSE-MITNC-1.0` 附加协议** | 2026-12-23 批次的 14 个活跃仓库已全部新增根目录 `LICENSE-MITNC-1.0`（NO CLAUDE License / `MITNC-1.0`，引用 [the-shop/mitnc](https://github.com/the-shop/mitnc)，SPDX 标识：`Apache-2.0 AND LicenseRef-MITNC-1.0`；`ebooks` 在原双协议基础上追加）。附加协议**仅适用于 Shipyard 原创与修改部分**，完整保留上游及第三方版权声明。 |
| **`frontend-router` 当前为活跃仓库** | [`frontend-router`](https://github.com/shipyard-kit/frontend-router) 当前状态为 `isArchived: false`（`pushedAt: 2026-12-25`），作为 **Cloudflare Worker 边缘路由器**承担 `www.svc.plus` 与 Console SSR 边界分发（[`#1`](https://github.com/shipyard-kit/frontend-router/pull/1)）；VPS 侧 Rust/Pingora 网关则由 [`shipyard-platform/fluxgate`](https://github.com/shipyard-platform/fluxgate) 承担。 |
| **周度只读静态审计覆盖** | 由 [`shipyard-kit/.github`](https://github.com/shipyard-kit/.github) 集中维护 `reusable-static-audit.yml`，2026-12-23 核对的 14 个活跃仓库均已落地错峰周度只读 `.github/workflows/weekly-static-audit.yml`（analyze-only，`contents: read`，不自动改代码）。 |

优先提供可独立运行的示例、接口说明、兼容矩阵和贡献指南。外部贡献者可以从复现方案、修正文档或提交适配器开始。维护者负责评审、漏洞报告渠道、版本发布和弃用通知。以外部团队能否独立部署、升级和迁出衡量开放程度。托管服务可围绕代运维、备份恢复和技术支持收费，具体商业条款另行确定。

## 共享 SaaS 内核的边界

采用 AWS [SaaS 控制面与应用面](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/control-plane-vs.-application-plane.html)的划分。控制面管理租户能使用哪些能力、由谁付费、如何开通和撤销。应用面完成连接、网络管理和 AI 任务。两者通过稳定的身份、权益和事件契约协作。以下是面向现有技术栈的目标设计，具体实现随产品验证逐步收敛。

### 一个控制面，多种产品运行方式

```mermaid
flowchart TB
    Admin["平台运营 / 租户管理员"] --> Lifecycle
    Profile["产品 Profile 与部署绑定"] --> Registry
    subgraph Control["共享控制面"]
        Registry["产品与能力目录"]
        Identity["身份、租户与成员关系"]
        Lifecycle["开通、变更、暂停与退出"]
        Rights["权益版本与用量规则"]
        Registry --> Lifecycle
        Identity --> Lifecycle
        Lifecycle --> Rights
    end
    Commerce["计费模块 · 订单与支付事实"] -->|确认或撤销| Rights
    Rights -->|带版本和期限的授权范围| Guard
    Client["Portal / 多端 App"] -->|业务请求| Guard
    subgraph Apps["产品应用面"]
        Guard["各服务校验主体、租户与资源权限"]
        Guard --> Connect["XConnect · 连接"]
        Guard --> Zero["Zero · 网络与策略"]
        Guard --> Work["工作区 · 任务与工具"]
    end
    Connect --> Events["按租户归属的用量与执行记录"]
    Zero --> Events
    Work --> Events
    Events -->|计量与对账| Commerce
    Events -->|开通结果| Lifecycle
```

图中的边界是职责划分。首期用 Portal 的注册表和同源 BFF、Accounts 的 Go 模块、已有业务服务与 PostgreSQL 落地。授权校验在各服务执行，事件可先由事务内记录和后台任务交付。连接转发、模型推理和大文件下载不必逐次请求中央控制面。

### 内核只固定四类契约

| 契约 | 内核要保证的行为 | 由外部模块决定的部分 |
| --- | --- | --- |
| **身份与租户** | 确定调用主体、当前租户、成员身份、委托范围和有效期。租户切换后重新授权。 | 登录适配器验证外部身份，产品定义网络管理员、工作区编辑者等资源角色。 |
| **产品与能力目录** | 用稳定 ID 注册产品、能力、依赖和接口版本。启用前检查依赖与冲突，按版本回退。 | Profile 选择页面和能力，环境选择域名与提供方。Open Platform 维护多种组合的方案说明。 |
| **开通与权益** | 记录租户对某个产品的开通状态，返回允许的动作、额度、期限、来源和决策版本。 | 计费模块确认支付事实，产品负责资源准备和资源级授权。免费、自托管或管理员分配也能提供权益。 |
| **用量与审计** | 保留租户、产品、来源、事件 ID、时间、单位和关联请求，支持去重、追溯与更正。 | 产品定义流量、设备或模型用量，计费模块定价，遥测适配器输出指标与追踪。 |

新能力进入内核前，先用两个产品验证其语义。若必须识别 Stripe 价格 ID、网络协议或模型名称才能作出决定，就把具体规则留在对应模块。新增产品的最小交付物为一份 Profile、一组业务接口与权限、开通和退出处理、用量定义及一组兼容性用例。无需改动共享登录和其他产品的业务流程。

### Core API v1 严格四组端点与数据契约

为消除多服务演进中的契约漂移，Keel 共享内核收口为严格四组 **Core API v1** 资源边界。凡不属于这四组契约的能力，一律留在产品应用面（`xconnect-controller`、`task-session-orchestrator`、`ai-aggregator-gateway`、`content-service`、`distribution`）或商业结算适配器中。

#### 1. Identity & Tenant（写入归属：`shipyard-kit/accounts`）

| 端点 | 调用层 | 核心请求 / 响应契约 | 关键不变量 |
| --- | --- | --- | --- |
| `GET /.well-known/jwks.json` | 公开 / Client | 标准 JWK Set 公钥集合 | 支持多密钥轮换（`kid`），供业务服务与网关离线验签 |
| `GET /v1/principal` | Client / Product | `{ subject_id, tenant_id, roles, scopes, delegation, expires_at }` | 仅返回当前令牌绑定的主体与租户视图，禁止从查询参数覆盖主体 |
| `GET /v1/tenants` | Client / Product | 游标分页返回 `{ items[], next_cursor, has_more }` | 仅列出当前主体具有有效成员关系的租户 |
| `POST /v1/tenants/{id}/switch` | Client / Product | `Idempotency-Key` 必填；返回重签发后的上下文与凭据 | **租户切换必须重签令牌或重授权**：服务端核验成员身份后签发新 `tenant_id` 作用域凭据，禁止客户端仅凭请求头切换有效租户 |
| `GET /v1/tenants/{id}/members` | Client / Product | 游标分页返回租户成员与核心角色 | 需校验调用方在 `{id}` 内的可读权限；跨租户查询直接拒绝 |
| `POST /v1/introspect` | Internal S2S | 校验令牌活性与撤销状态，返回 `{ active, subject_id, tenant_id, roles, scopes, delegation, expires_at }` | 用于撤权实时性要求高于 JWKS 缓存窗口的敏感路径 |

#### 2. Catalog（控制面产品与能力目录）

| 端点 | 调用层 | 核心响应字段 | 边界约束 |
| --- | --- | --- | --- |
| `GET /v1/catalog/products` | Client / Product | 游标分页返回 `{ items[{ product_id, api_version, compatibility_range, capability_ids[], status }] }` | **纯能力目录**：严禁包含价格金额、计费周期、`stripe_price_id` 或渠道 SKU |
| `GET /v1/catalog/products/{product_id}` | Client / Product | 返回单个产品的稳定 `product_id`、能力集、依赖关系图（`dependencies[]`、`conflicts[]`）与兼容范围 | 支撑 Profile 装配校验与版本兼容性检查 |
| `GET /v1/catalog/capabilities` | Client / Product | 游标分页返回注册的稳定 `capability_id`、依赖图、`api_version` 与 `compatibility_range` | 为插件清单与扩展准入提供单一能力字典 |

#### 3. Provisioning & Entitlements（过渡写入：`accounts` → 目标单写者：`billing-service`）

| 端点 | 调用层 | 核心契约与行为 | 写入与一致性规则 |
| --- | --- | --- | --- |
| `GET /v1/tenants/{tid}/entitlements?product_id=` | Client / Product | 返回 `{ status, allowed_actions[], quotas{}, valid_until, source, decision_version }` | 若未指定 `product_id` 需明确租户作用域；未知额度禁止默认填 `0` |
| `POST /v1/tenants/{tid}/entitlements:check` | Client / Product | 按租户、产品、动作与资源上下文执行准入判定，返回统一权益决策对象 | 仅做判定，不产生计费副作用；离线/容灾期内遵循 `valid_until` |
| `POST /v1/internal/entitlements/grants` | Internal S2S | `Idempotency-Key` 必填；显式传入 `tenant_id`、`product_id`、`source` 与授权定义，返回最新 `decision_version` | 严格单调递增 `decision_version`；对账割接完成前由 `accounts` 唯一写入，割接后单写者移交 `billing-service` |
| `POST /v1/internal/entitlements/revocations` | Internal S2S | `Idempotency-Key` 必填；按 `tenant_id`、`product_id` 与撤销原因推进状态，返回更高 `decision_version` | **迟到事件不得覆盖更新的撤销决定**；撤权后同步阻断新授权与敏感写入 |

> **单写者演进现状核实（基于最新 `origin/main` 代码基线）**：[`shipyard-kit/accounts/docs/architecture/single-writer-boundary.md`](https://github.com/shipyard-kit/accounts/blob/main/docs/architecture/single-writer-boundary.md) 已作为权威边界文档合入（并由 [`accounts#429`](https://github.com/shipyard-kit/accounts/pull/429) 补齐全部 10 条 legacy agent-server 门控路由与依赖图）。当前生产单写者守卫与渐进退役机制分布在：
> 1. `accounts/api/api.go`：`WithDBHealth`（强制单主库探针，禁止进程内双写/自动切换）及 4 个现存门控选项 `WithDisableLegacyAgentServerRoutes`、`WithDisableLegacyMarketingEmailRoutes`、`WithDisableLegacyTaskSessionRoutes`、`WithDisableLegacyBillingRoutes`（遗留 Overlay HTTP 路由及对应开关已移除，改由 `xconnect-controller` 独立承担）；
> 2. `accounts/api/entitlements.go` 与 `accounts/docs/architecture/tenant-subscription-billing.md`（阐明 `accounts` 到 `billing-service` 的分阶段单写者移交策略）；
> 3. `gitops/topology/{sit,uat,prod}/hybrid/runtime-topology.yaml`（声明 `runtime.data.migration.single_writer: true` 与 `edge_gateway.defaults.failover_methods: [GET, HEAD, OPTIONS]`，确保边缘容灾永不产生第二个写入者）。

#### 4. Usage & Audit（计量入账与审计追溯）

| 端点 | 调用层 | 强制字段与契约 | 行为要求 |
| --- | --- | --- | --- |
| `POST /v1/internal/usage/events` | Internal S2S | 批量接收用量事件，每条强制包含 `event_id`、`tenant_id`、`product_id`、`actor_id`、`source`、`unit`、`quantity`、`occurred_at`、`request_id`；请求头必填 `Idempotency-Key` | 按 `(tenant_id, product_id, event_id)` 幂等去重；部分失败必须返回可区分逐条状态的明确响应，避免整批静默吞错 |
| `POST /v1/internal/audit/events` | Internal S2S | 单条或受控写入审计记录，强制包含 `event_id`、`tenant_id`、`product_id`、`actor_id`、`source`、`occurred_at`、`request_id`；请求头必填 `Idempotency-Key` | 涉及金钱、权益与成员变更的写操作必须在关键路径或事务 outbox 中确保审计留痕（参考 `accounts/api/audit.go`） |
| `GET /v1/tenants/{tid}/audit-events` | Client / Product | 支持按时间/产品/主体过滤，采用 `cursor` + `limit` 游标分页 | 严格校验租户访问边界；禁止在审计检索接口暴露未脱敏凭据或内部密钥引用 |

### 硬边界排除与跨契约横切规范

1. **禁止进入核心决策的业务字段**：Core API v1 的任意端点、Schema 与决策逻辑均**严禁**依赖 `stripe_price_id`、`apple_product_id`、WireGuard 协议字段或 LLM 模型名称（如 `gpt-*`、`claude-*`）作出控制面判定。支付渠道映射留在 `billing-service` / Remit，隧道参数留在 `xconnect-controller`，模型选型留在 `ai-aggregator-gateway` / AI Workspace。
2. **三层调用面隔离（3-Layer Call-Surface Isolation）**：
   - **Layer 1 · Browser / BFF (`/api/*`)**：仅面向浏览器同源请求，采用 `HttpOnly` 会话 Cookie + CSRF 校验；Portal 同源 BFF（如 `portal/scripts/ssr-bff-boundaries.mjs` 与 Cloudflare Worker 侧 `frontend-router/src/routes.ts` 定义的 `PORTAL_BFF_*` 路径，VPS 侧对应 `fluxgate`）负责将 Cookie 转换为服务端上下文，禁止把 S2S 凭据下发至浏览器。
   - **Layer 2 · Client / Product (`/v1/*`)**：面向桌面/移动端与第一方产品后端，统一使用 OIDC Bearer JWT，经 `GET /.well-known/jwks.json` 验签（按需调用 `POST /v1/introspect`）。
   - **Layer 3 · Internal S2S (`/v1/internal/*`)**：仅限集群内或受控服务间调用，强制 Service Token / mTLS 认证、显式 `tenant_id` 上下文及 `Idempotency-Key`，在边缘网关（`frontend-router` / `fluxgate`）明确阻断外部浏览器直连。
3. **统一错误信封（Unified Error Envelope）**：所有 Core API v1 4xx/5xx 响应收敛为统一 JSON 结构（替换现行各仓库分散的 `{ error, message }` 或纯文本 `http.Error`）：

```json
{
  "error": {
    "code": "entitlement_insufficient",
    "message": "tenant lacks active entitlement for requested action",
    "retryable": false,
    "request_id": "req_01J...",
    "details": {}
  }
}
```

4. **强制幂等与游标分页**：
   - 所有写端点（含 `POST /v1/tenants/{id}/switch` 及全部 `/v1/internal/*` 写接口）强制校验请求头 `Idempotency-Key`，按 `(tenant_id, operation, idempotency_key)` 持久化去重；若同一 Key 携带不同请求体摘要，必须返回 `409 Conflict`（`retryable: false`），禁止静默覆盖。
   - 所有列表端点统一使用不透明游标分页参数 `cursor` + `limit`（设置平台级上限，如默认 50、最大 200），返回 `{ items, next_cursor, has_more }`，禁止依赖易漂移的 `offset` 分页。

### P0–P2 分阶段收敛实施蓝图与落地状态（2026-12-25 基线）

> **当前落地进展（2026-12-25）**：P0 契约冻结、Go/TS 类型生成、P1 双端递归校验与影子测试，以及 P2 持久化表结构、`CoreV1Store` 实现与特性门控均已合入主干；`prod-k3s-v6`（PG 18.7 `account` 库）已完成 `billing-service` `core_v1_*` 建表与 `accounts` 12/12 线上蓝图表 RLS Mode 1 策略对齐，正待只读影子对账与单写者切流：

| 阶段 | 核心目标与交付物 | 2026-12-25 状态与准出/回退门禁 |
| --- | --- | --- |
| **P0 · 契约冻结与类型生成** | 在 `shipyard-kit/accounts/api/openapi/core-v1.yaml` 冻结 **OpenAPI 3.1.0** 权威规范（4 组 16 端点），作为 `accounts`、`billing-service`、`portal` 与产品客户端的唯一契约真源；新增纯 Go 零依赖生成器 `cmd/corev1gen`（输出 `pkg/corev1types/types.gen.go` 与 `sdk/typescript/core-v1.gen.ts`）。 | **已完成**：[`accounts#417`](https://github.com/shipyard-kit/accounts/pull/417)、[`accounts#419`](https://github.com/shipyard-kit/accounts/pull/419)。校验无 `stripe_price_id` 等排除字段，生成器支持 `--check` 零漂移校验。 |
| **P1 · 契约测试与影子校验** | 在 `accounts` 与 `billing-service` 嵌入只读 `core-v1.yaml`，实现递归 OpenAPI 3.1 校验、幂等 `409 Conflict`、`207` 部分批量失败与 `decision_version` 单调递增（含 `expected_min_decision_version == 0` 防覆盖）测试。 | **已完成**：[`accounts#418`](https://github.com/shipyard-kit/accounts/pull/418)、[`accounts#420`](https://github.com/shipyard-kit/accounts/pull/420)、[`billing-service#76`](https://github.com/shipyard-kit/billing-service/pull/76)、[`billing-service#77`](https://github.com/shipyard-kit/billing-service/pull/77)。保持现有单一写入方不变。 |
| **P2 · 持久化、门控与旧路由割接** | 1) `accounts`：落地 `2026122302` 持久表、`CoreV1Store`（`*memoryStore` + `*postgresStore`）、7 个真实 Core API v1 handler 及 `ACCOUNTS_ENABLE_LEGACY_BILLING_ROUTES`（默认 `true`）；<br/>2) `billing-service`：落地 `2026122301_core_v1_tables.up.sql`（已在 `prod-k3s-v6` PG 18.7 建表）、`PostgresCoreV1Store`（代码默认 `CORE_V1_POSTGRES_ENABLED=false`）及只读 preflight 校验器（`scripts/verify-core-v1-schema.py`）；<br/>3) 强制新接入能力仅调用 Core API v1，旧路由按开关与 `EdgeRoutingConfig` 逐个切流退役。 | **已在线上开启 `CORE_V1_POSTGRES_ENABLED: "true"`，待影子对账与切流**：[`accounts#420`](https://github.com/shipyard-kit/accounts/pull/420)、[`billing-service#77`](https://github.com/shipyard-kit/billing-service/pull/77)、[`#81`](https://github.com/shipyard-kit/billing-service/pull/81)、[`#82`](https://github.com/shipyard-kit/billing-service/pull/82)、[`gitops#1310`](https://github.com/shipyard-platform/gitops/pull/1310)。`prod-k3s-v6` `web-saas-billing` 已启用 `CORE_V1_POSTGRES_ENABLED: "true"` 且 `/readyz` 返回 `200`，正待只读影子对账与 Stripe/IAP 重放核验后再关闭旧路由开关。 |

### 薄控制面 + Core/Edge 云中立分层 + REST/MCP 双暴露边界（PR 待合并验收）

围绕下一版规划目标（详见 [Shipyard 下一版规划目标白皮书](shipyard-next-core-edge-fluxgate-mcp-whitepaper.zh.md)），Core API v1 的 **REST/MCP 单真源双暴露** 与 **零厂商绑定 `edge-services` 便携适配层** 已提交两个关联 PR（当前状态均为 **PR 待合并验收（`PR opened / awaiting merge`）**，尚未合入 `main` 且未部署至生产环境）：

| 实施切片 | 关联 PR 与分支（状态） | 关键实现与边界收敛 | 本地验证证据（非生产实测） |
| --- | --- | --- | --- |
| **Core API v1 `x-mcp` 真源与生成器门禁** | [`accounts#432`](https://github.com/shipyard-kit/accounts/pull/432)（`feature/core-v1-x-mcp-codegen` → `main`，**PR 待合并验收**） | 在 `api/openapi/core-v1.yaml` 为全部 16 个端点补齐显式 `x-mcp` 元数据（**9 个暴露的 Layer 2 只读/无副作用工具**，含 `core_check_tenant_entitlement`；**7 个显式阻断端点** `getJWKS`、`switchTenant`、`introspectToken`、`grantEntitlement`、`revokeEntitlement`、`ingestUsageEvents`、`recordAuditEvent` 均标 `expose: false` 并附 `reason`）；扩展零依赖 `cmd/corev1gen`（`-mcp-out sdk/mcp/core-v1-tools.gen.json`，纳入 `--check` 漂移检测），内置 Fail-Closed 编译期门禁（漏标 `x-mcp`、越权暴露 `/v1/internal/*`、`/.well-known/*`、`/v1/introspect`、`*/switch`、缺少 `BearerOIDC`、禁用商业字段与字段冲突均直接失败）。 | `go run ./cmd/corev1gen`、`go run ./cmd/corev1gen --check` 与 `go vet ./cmd/corev1gen/... ./pkg/corev1types/...` 均为 `exit 0`；`go test -v ./cmd/corev1gen/... ./pkg/corev1types/...` 与 `go test ./api/... -run 'TestCoreOpenAPI\|TestCoreV1'` 全绿（注：`go test -short ./...` 仅存无关历史失败 `account/cmd/overlayctl`）。 |
| **云中立三载体 `mcp-facade` 边缘适配器** | [`accounts#433`](https://github.com/shipyard-kit/accounts/pull/433)（`feature/edge-mcp-facade` 叠栈于 `#432`，**PR 待合并验收**，依赖 `#432` 先合入） | 新增 `edge-services/workers/mcp-facade/`（16 文件，纯 Web Standards 核心、零 `cloudflare:*` 导入、零运行时 npm 依赖、零 S2S `ServiceToken` 驻留），直接引用 `sdk/mcp/core-v1-tools.gen.json`（无夹具拷贝），通过薄入口适配 **3 类部署载体**：Cloudflare Workers（`src/entries/cloudflare.ts` + `wrangler.jsonc`）、自托管 `workerd`（`workerd.capnp`）与 Node 24 TCP / **Fluxgate Unix Domain Socket** / Distroless 容器（`src/entries/node.ts` + `Dockerfile`）；强制离线 WebCrypto JWKS 验签、Bearer 与 W3C `traceparent`/`baggage`/`X-Request-Id` 透传、统一错误信封及 Layer 3 硬阻断。 | Node `v24.20.0` 运行 `npm test`（`node --test ./test/*.test.ts`）通过 `7/7`（`163.09ms`）；`wrangler deploy --dry-run` 打包成功（`52.11 KiB / gzip: 11.79 KiB`）；独立 Node 24 `UNIX_SOCKET` 冒烟验证 `/healthz` 返回 `200`（`tools: 9`）且 `SIGTERM` 优雅清理 socket；核心模块零 `cloudflare:*` 导入检查通过。 |

### 全量路由、SSR 与后端 API 动态盘点方案

此前 `portal/src/modules/extensions/builtin/platform-operations/data/routesCatalog.ts` 中维护了一份静态硬编码的 181 条路由目录（`RAW_ROUTES_CATALOG`），无法实时反映多仓库新增接口、`.well-known/*` 协议入口、Feature Flag 裁剪状态或 Cloudflare Worker 与 GitOps 拓扑之间的配置漂移。

为此，本阶段在 `shipyard-kit/portal` 新增了零外部依赖的可运行动态盘点工具 **`scripts/discover-surface-inventory.mjs`**（配套单元测试 `scripts/discover-surface-inventory.test.mjs` 与包脚本 `yarn discover:surfaces`）：

1. **只读真实基线扫描（`--git-ref origin/main`）**：直接读取本地多仓库的 `origin/main` Git 树，记录每个被扫描仓库的精确 `ref`、`commit` 与 `sourceType`（防止未提交草稿或滞后分支混入结论）。
2. **复用并交叉验证 Portal 边界真源**：复用 `scripts/ssr-boundary-routes.mjs`、`scripts/ssr-bff-boundaries.mjs`、`config/cloudflare-boundaries.json`、`config/feature_flags.yaml`、`src/config/feature-toggles.json`、`src/config/capabilities.generated.ts`、`src/modules/extensions/builtin/**/index.ts` 与 `src/middleware.ts`，全量扫描 `src/app/**/page.tsx` 与 `src/app/**/route.ts`（含全部 `.well-known/*`、`/agent-markdown`、`/auth.md`、`/robots.txt` 与 BFF `/api/*`）。
3. **跨后端、边缘与观测面解析**：
   - `accounts`（`api/*.go`）：解析 Gin 路由组嵌套、跨函数前缀传播（区分 `/api/admin/*` 与 `/api/auth/admin/*`）、鉴权中间件与 `!h.disableLegacy*` 开关守卫；
   - `billing-service`（`internal/httpapi/*.go`）与 `content-service`（`internal/http/routes.go`）：解析 `http.ServeMux` 公开页与 Token 保护接口；
   - `frontend-router`（`src/routes.ts`）：解析静态资源、边缘分发前缀与 `PORTAL_BFF_*` 优先级规则；
   - `observability`（`grafana/plugins/xconnect-user-diagnostics-app`）与 `gitops`（`services/platform-observability/prod/imported-grafana/source-grafana-general-0.yaml` 及 `topology/{sit,uat,prod}/{hybrid,selfhost,serverless}/runtime-topology.yaml`）：提取 Grafana 诊断插件页面/资源路由（`/a/aiworkspace-xconnectuserdiagnostics-app`、`/api/plugins/aiworkspace-xconnectuserdiagnostics-app/resources/connections/search`、下游 `/api/observability/internal/xconnect/identity`）、渐进发布仪表盘与 `EdgeRoutingConfig` 边界声明。
4. **Core API v1 映射与边界漂移检测（`boundaryDrifts[]`）**：每条记录均映射至调用层（`surfaceLayer`）、SSR 边界（`ssrBoundary`）、鉴权模式（`authMode`）、Core API v1 归类（`coreV1Group`）与处置策略（`disposition`：`converge_to_core_v1` / `keep_bff_facade` / `keep_product_owned` / `legacy_cutover_retire` / `keep_edge_or_static` / `observability_probe`），并自动对比 `portal/config/cloudflare-boundaries.json`、`frontend-router/src/routes.ts` 与 `gitops` `EdgeRoutingConfig` 之间的前缀漂移。

完整扫描明细与每条路由的 Core API v1 处置映射见独立清单文档：**[全量路由、SSR 与后端 API 动态盘点清单](core-api-v1-surface-inventory.zh.md)**。

#### 历史基线 v1.0 盘点汇总（7 仓 `origin/main`，757 条，2026-12-23；现行 Schema `1.1.0` 为 925 条 / 20 项漂移）

以下数据由 `shipyard-kit/portal`（分支提交 `010308c5a599b1ddbdfb8ccd3f8f50601f4a1c3b`）中的 `scripts/discover-surface-inventory.mjs --git-ref origin/main` 实时扫描全部 7 个上游仓库生成（`missingSources = 0`、`nonMainSources = 0`），明细见 [全量路由、SSR 与后端 API 动态盘点清单](core-api-v1-surface-inventory.zh.md)：

| 统计维度 | 分类项 | 数量 | 说明 |
| --- | --- | ---: | --- |
| **按仓库 (`byRepo`)** | `portal` / `accounts` / `gitops` / `frontend-router` / `content-service` / `billing-service` / `observability` | **757** | `portal` 326 · `accounts` 266 · `gitops` 88 · `frontend-router` 44 · `content-service` 21 · `billing-service` 8 · `observability` 4 |
| **按调用面 (`bySurfaceLayer`)** | `Client/Product /v1/*` | 251 | 后端业务与产品 API 接口 |
| | `Browser/BFF /api/*` | 210 | Portal 同源 BFF 路由与操作接口 |
| | `Edge/Router` | 141 | `frontend-router`、`.well-known/*` 与 GitOps 边缘边界 |
| | `Frontend SSR` | 104 | Portal App Router 页面与协议文档路由（`/agent-markdown` 等） |
| | `Internal S2S /v1/internal/*` | 31 | 仅限内部 Service Token / mTLS 调用端点 |
| | `Observability/Plugin` | 20 | Grafana 诊断插件与导入仪表盘探针 |
| **按 Core v1 分组 (`byCoreV1Group`)** | `Identity & Tenant` / `Catalog` / `Provisioning & Entitlements` / `Usage & Audit` | 236 | `Identity & Tenant` 120 · `Provisioning & Entitlements` 91 · `Usage & Audit` 19 · `Catalog` 6 |
| | `Out-of-Scope/Static` / `Product-Owned` / `Legacy Cutover` | 521 | `Out-of-Scope/Static` 255 · `Product-Owned` 163 · `Legacy Cutover` 103 |
| **按收敛处置 (`byDisposition`)** | `converge_to_core_v1` | 69 | 纳入 P0 `core-v1.yaml` 与 P1 契约/影子校验目标 |
| | `legacy_cutover_retire` | 163 | P2 通过 `accounts` Feature Flags 与 `EdgeRoutingConfig` 逐步割接退役 |
| | `keep_bff_facade` / `keep_product_owned` / `keep_edge_or_static` / `observability_probe` | 525 | `keep_edge_or_static` 232 · `keep_bff_facade` 188 · `keep_product_owned` 71 · `observability_probe` 34 |

**已检出跨仓库边界漂移与演进状态（v1.0 → Schema `1.1.0`）**：
1. `portal_bff_missing_in_frontend_router`（3 项，`auth` 边界）：`/api/auth/password/forgot`、`/api/auth/password/forgot/confirm-code`、`/api/auth/password/forgot/send-code` 已由 `/api/auth/*` 通配规则路由至 `edge-gateway-auth-{sit,uat,prod}`（后续在 `frontend-router` 显式清单中按需补齐）。
2. `ssr_prefix_missing_in_gitops_topology`（9 项，`console` 边界）：`/referrals*` 漂移已通过 [`shipyard-platform/gitops#1277`](https://github.com/shipyard-platform/gitops/pull/1277) 在全部 9 份 `runtime-topology.yaml` 中补齐修复。
3. **Schema `1.1.0` 扩展与周度自动化（2026-12-23）**：扫描器已升级至 Schema `1.1.0`（[`portal#670`](https://github.com/shipyard-kit/portal/pull/670)、[`#672`](https://github.com/shipyard-kit/portal/pull/672)，覆盖 **`925` 条表面入口 / `20` 项漂移**，新增 Webhook/异步回调、5 个独立后端与边缘服务含 `fluxgate`、以及 MCP/客户端协议/DB 内部契约），并接入每周只读巡检流水线 `weekly-surface-audit.yml`（[`.github#73`](https://github.com/shipyard-kit/.github/pull/73)、[`#75`](https://github.com/shipyard-kit/.github/pull/75)）。

### Keel 与插件的依赖方向

Keel 只依赖上述契约。所有可替换实现都通过插件接入。Deck 提供界面，Crew 提供账户与会话实现，Ledger 提供商业规则，Passbook 保存权益记录，产品插件执行资源开通。Rigging 接入外部系统。Blueprint 与 Voyage 分别提供产品和环境的组合配置。应用启动时按清单装配实现，Core 禁止直接导入产品包或渠道 SDK。

插件可以是某个 Profile 的必需依赖。缺失必需提供方时拒绝启用该组合，保留上一有效版本。运行中身份或权益不可核实时拒绝新增授权。可选的 Beacon 故障只延迟转化统计。插件声明所需权限，宿主按部署策略授予最小范围，服务端逐次检查租户和资源。进程内注册仅适用于经审核的可信代码，外部代码需要独立隔离和受限凭据。

### 面向 AI 辅助开发的插件接入

目标是让开发者向 Codex、AGY 或其他助手描述一项能力后，助手能从仓库发现接口、生成最小变更、在本地验证并解释如何停用。**Vibe Coding 不是「意念编程」**——所有 AI 辅助生成与多仓库演进均须接受下文的[代码分析、代码质量与架构约束工作流](#代码分析代码质量与架构约束工作流)检验，以下为拟议的开发契约。

| 插件目录里的材料 | 助手据此完成的工作 | 自动验收 |
| --- | --- | --- |
| AGENTS.md 与一个最小示例 | 读取允许修改的目录、禁用操作、本地运行与检查命令，沿用同语言样例。 | 默认变更限定于插件目录、测试和显式选用的 Profile。 |
| plugin.yaml 与 JSON Schema | 声明稳定 ID、版本、兼容范围、所需及提供的能力、权限和配置引用。 | 重复 ID、缺失依赖、循环、越权或不兼容时给出字段位置和修复提示。 |
| OpenAPI 或事件 Schema 与脱敏样例 | 生成类型和测试替身，覆盖正常、失败、重放和旧版本输入。 | CI 验证契约兼容，错误返回稳定错误码和可重试标记。 |
| 本地测试与停用说明 | 使用模拟提供方跑通 Workshop，提交修改范围、权限差异、测试结果和回退步骤。 | 禁用后路由、消费者和定时任务退出，其他产品的用例通过。 |

首个练习以“为 XConnect 添加本地首次激活统计插件”为例。助手读取脱敏事件样例，在本地按租户、产品、主体和事件类型记录首次激活。重复事件、同一用户再次连接、不同租户同名用户、缺少权限和停用各有一个验收用例。只使用本地模拟数据。若缺少必需接口，先提交契约差异供评审，禁止自动扩大权限或直接读取业务表。

每次提取一个插件，先为旧行为补契约测试，再包装现有实现，影子验证只比较读取或模拟输出。小范围启用后检查错误率、延迟、跨租户拒绝及重复副作用。异常时切回旧实现，已提交事件按原幂等键补处理。涉及存储迁移时单独评审恢复与单写者切换。第二个产品接入时记录需要修改的共享文件数和新增权限，作为简化接入的依据。

### 同一用户在三个租户中如何使用产品

假设一位用户自费订阅 XConnect，同时是甲团队的 Zero 管理员和乙团队的工作区成员。登录确定用户身份，域名只帮助选择产品入口。服务端依据已验证的成员关系确定当前租户，再核对产品权益、目标资源归属和具体动作。客户端传入的租户 ID 只表达选择意图。

| 当前范围 | 可以做什么 | 应拒绝或隔离什么 |
| --- | --- | --- |
| 个人 | 查看个人连接额度、续费和下载配置。 | 个人购买不会授予团队网络管理权，团队用量不计入个人账单。 |
| 甲团队 | 按网络角色发布 Zero 策略。 | 即使知道乙团队的任务 ID，也不能读取其资料或调用其工具。 |
| 乙团队 | 用乙团队授权的模型和资料生成周报。 | 退出团队后，排队任务在执行前重新核验委托。已发生的费用仍归原计费主体。 |

[Accounts 租户模型](https://github.com/shipyard-kit/accounts/blob/a051fdd353229a8d3cb0f86218704dc67b1bfa19/internal/model/xworkmate_tenant.go)已有租户、域名和成员关系。[现有权益同步逻辑](https://github.com/shipyard-kit/accounts/blob/a051fdd353229a8d3cb0f86218704dc67b1bfa19/api/entitlements.go)仍有按用户 ID 写入计费配置的路径。建议给既有个人订阅建立明确的个人租户映射，保留原账户和订单 ID。租户代表资源边界，计费账户代表付款责任。两者通过订阅项关联，不能根据用户最近一次登录的团队推断历史订单归属。

先用相同输入并行计算新旧权益，只记录差异，继续由原路径写入。归属不明确的订单单列复核。待续费、退款、欠费和团队退出均对账一致后，按租户与产品切换唯一写入方。回退前检查旧端能否识别新增权益和已撤销记录。[租户与订阅设计](../02-accounts/architecture/tenant-subscription-billing.md)

### 开通、变更和撤销如何收敛

一次开通可能涉及支付渠道、控制面和产品服务。将付款状态、期望权益和资源就绪状态分别记录。用户付款成功但网络尚未就绪时，Portal 显示「已付款，正在开通」，并提供查询入口。

1. **确认来源**。支付通知、试用或管理员分配带有唯一来源标识。重复通知返回已有处理结果，迟到事件不能覆盖更新的撤销决定。
2. **分配资源**。在同一事务中保存期望状态和待投递事件。产品按租户、产品、资源和操作 ID 幂等执行，回报已应用的版本。失败后从未完成步骤重试。
3. **核对差异**。对比期望版本和已应用版本。持续失败时保留原订单，转人工处理或按政策补偿，避免提示用户再次付款。取消单项产品只回收对应资源。
4. **处理离线**。既有会话仅在已验证授权的有效期内继续运行。新增授权及敏感写入无法确认时拒绝或暂缓。各产品明确最长离线期限与撤销生效目标，恢复后先同步撤销，再恢复任务。

### 共享优先，按能力选择隔离强度

参考 AWS SaaS Lens 的 [Pool、Bridge 与 Silo 模型](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html)。隔离决策按租户和能力分别做。独立域名、独立前端镜像、独立数据存储是三个可分别选择的部署条件。

| 模式 | 在本架构中的用法 | 选择依据 |
| --- | --- | --- |
| **共享 Pool** | 共用 Portal、Go 服务和 PostgreSQL。查询、唯一约束、对象路径、缓存和队列消费均校验租户范围。 | 小团队的默认方案。先证明跨租户拒绝、单租户导出和按租户限流有效。 |
| **混合 Bridge** | 保留统一身份与运营入口，为特定工作区分配专用执行队列，或将某个租户的数据迁入独立数据库。 | 共享池经限流后仍影响其他用户，或某类数据需要独立恢复和保留策略。 |
| **独享 Silo** | 为特定租户独立部署应用与存储，复用同一制品、控制契约和升级流程。 | 明确的隔离需求足以覆盖额外成本，且团队能演练升级、恢复和迁出。 |

[租户隔离](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/tenant-isolation.html)应覆盖请求离开 API 后的每一步。共享表以租户和资源联合定位，必要时叠加数据库行级策略。后台任务从可信任务记录恢复租户范围，重试和回放时再次核对权限。对外分享、索引检索和缓存命中也执行同一归属检查。跨租户运维使用单独授权并记录操作范围和原因。

针对[共享资源争用](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/noisy-neighbor.html)，先给登录、付款确认与撤销处理保留连接和并发预算，再限制每个租户的 AI 并行任务、网络轮询与重试次数。验证时让甲团队持续提交长任务，观察乙团队的登录延迟、付款确认时间和排队时长。若仍超出既定服务目标，优先隔离造成争用的执行器或存储。

## 目标架构

### Shipyard 架构逻辑图

```mermaid
flowchart TB
    Products["产品入口 · XConnect / XConnect Zero / XWorkmate / 自定义"]
    Blueprint["Blueprint · 产品 Profile 与组合"]
    Deck["Deck · Portal / 页面 / 导航 / BFF"]
    Keel["Keel · 共享 SaaS Core<br/>身份与租户 · 能力目录 · 开通与权益 · 用量与审计"]
    App["业务插件<br/>Crew · Ledger · Passbook · Logbook · Cargo · Beacon"]
    Product["产品服务<br/>XConnect / Zero / AI Workspace"]
    Rigging["Rigging · 基础设施适配器<br/>Fluxgate · Breakwater · Hold · Signal · Remit · Lookout"]
    Voyage["Voyage · 部署配置<br/>Workshop · Dock · Fleet · Horizon"]
    Products --> Deck
    Blueprint -.选择.-> Deck
    Blueprint -.选择.-> App
    Deck --> Keel
    App -->|遵循契约| Keel
    Product -->|遵循契约| Keel
    App --> Rigging
    Product --> Rigging
    Voyage -.绑定环境.-> Rigging
```

### Shipyard 技术选型层次图

```mermaid
flowchart TB
    Experience["产品体验 · Next.js / TypeScript / Node.js<br/>产品页 · 用户中心 · 同源 BFF"]
    Core["共享契约与业务 · Go API<br/>身份与租户 · 权益 · 审计 · 计费"]
    Product["产品插件 · XConnect / Zero / XWorkmate<br/>业务 API · AI 工具与任务"]
    Entry["入口与边缘 · Traefik / Caddy / HAProxy<br/>VPS Fluxgate · Rust / Pingora"]
    Edge["可选公开能力 · Cloudflare Pages / Worker<br/>公开匿名请求"]
    Data["数据与交付 · PostgreSQL / 缓存 / 队列<br/>Vault / ESO · 备份与恢复"]
    Deploy["运行与发布 · Docker Compose / K3s / Kubernetes<br/>GitOps / FluxCD / Flagger"]
    Observe["可观测性 · OpenTelemetry / OTLP<br/>Grafana / VictoriaMetrics"]
    Entry --> Experience
    Entry -.公开分流.-> Edge
    Edge -.故障回源.-> Experience
    Experience --> Core
    Experience --> Product
    Product --> Core
    Core --> Data
    Product --> Data
    Deploy -.交付.-> Experience
    Deploy -.交付.-> Core
    Observe -.观测.-> Core
```

[设计源文件与 Logo](../../design/shipyard/README.md)

### Shipyard 组件与技术栈对照

左侧为社区组件树，右侧为同一层级的技术能力。Blueprint 选择产品，Deck 组合页面，Keel 提供共享业务能力，Rigging 连接外部服务，Voyage 选择部署方式。

```text
Shipyard                   云中立 SaaS 目标技术架构
├── Blueprint              Product Profiles
│   ├── XConnect           XConnect
│   ├── XConnect Zero      XConnect Zero
│   ├── XWorkmate          XWorkmate / AI Workspace
│   └── Your Product       自定义产品
│
├── Deck                   Portal · Next.js / TypeScript
│   ├── 产品站             官网、落地页、SEO
│   ├── 用户中心           注册、登录、账户与订阅
│   ├── 协作空间           团队与工作空间
│   └── 站点管理           管理后台、主题与导航
│
├── Keel                   Shared SaaS Core · Go
│   ├── 身份与租户         主体、成员与委托范围
│   ├── 产品与能力目录     注册、依赖与版本兼容
│   ├── 开通与权益         状态、授权与额度边界
│   └── 用量与审计         事件、去重与追溯
│
├── 第一方业务插件         按产品 Profile 选装
│   ├── Crew               Accounts · 身份、租户、权限
│   ├── Ledger             Billing · 订单、支付、订阅
│   ├── Passbook           Entitlements · 权益与用量
│   ├── Logbook            Content · 内容与文档
│   ├── Cargo              Distribution · 下载与版本分发
│   └── Beacon             Growth · 推广、归因、转化
│
├── Rigging                Infrastructure Adapters
│   ├── Fluxgate           Fluxgate · Rust 混合网关
│   ├── Breakwater         DNS / TLS / CDN / WAF
│   ├── Hold               PostgreSQL / Cache / Queue
│   ├── Signal             OAuth / OIDC
│   ├── Remit              Payment · 支付渠道
│   └── Lookout            OpenTelemetry / Grafana
│
└── Voyage                 Deployment Profiles
    ├── Workshop           Local Development
    ├── Dock               Single VPS / Docker Compose
    ├── Fleet              K3s / Kubernetes
    └── Horizon            Hybrid Cloud / Edge
```

以订阅为例，Deck 展示套餐，Ledger 创建订单，Remit 对接支付渠道。Ledger 确认收款后，Passbook 更新权益，Beacon 记录付费转化。各组件的职责与部署验收见 [Shipyard 社区版](#shipyard-社区版)。

### 产品入口与服务调用关系

从用户视角看，AI Workspace 把分散的能力组织成一次可完成的任务。从部署视角看，各产品通过共享契约协作。Open Platform 的方案说明如何组合图中的组件，实际请求直接到达选定的服务。XConnect 的登录、订阅与连接无需经过工作区或模型网关。

```mermaid
flowchart TB
    Console["console.svc.plus · 平台聚合与管理"]
    XConnect["xconnect.svc.plus · 产品站"]
    Future["后续产品入口 · XConnect-Zero / XWorkMate"]
    Console --> DNS["DNS · 记录、目标、TTL"]
    XConnect --> DNS
    Future --> DNS
    DNS --> Entry["TLS 与代理入口 · K3s Traefik / 独立部署可选 Caddy 或 HAProxy"]
    Entry -->|应用路径，含账户与支付| Portal["VPS 全功能 Portal · 页面、导航、同源 BFF"]
    Entry -->|可选的匿名公开路径| Fluxgate["VPS Fluxgate · 路由、上游与观测"]
    Fluxgate --> Pages["Cloudflare Pages · 预渲染与静态资源"]
    Fluxgate --> Worker["公开 SSR Worker · 按需"]
    Fluxgate -->|云上游故障回退| Portal
    Entry -.->|Fluxgate 故障时直达| Portal
    Native["移动端与桌面端 App"] --> API["产品和共享服务 API"]
    Portal --> API
    API --> Accounts["Accounts · 账户、身份绑定、会话、权限"]
    API --> Billing["Billing · 计费支付与权益目标边界"]
    API --> Content["Content Service · 内容读取、索引与渲染"]
    API --> Dist["Distribution · 版本目录与下载渠道"]
    API --> Product["XConnect / XConnect-Zero · 连接与私有网络"]
    API --> Workspace["AI Workspace · 会话与任务"]
    Workspace --> Integrations["按方案接入的模型、Agent、工具与数据源"]
    Workspace -.->|按需访问私有资源| Product
    Knowledge["Knowledge · 内容源"] --> Content
    Release["客户端发布 CI · 签名制品与发布矩阵"] --> Dist
```

PostgreSQL、受限范围内的 SQLite、缓存、队列、OAuth/OIDC 和 OpenTelemetry 为相应服务提供基础能力。GitOps 声明目标环境与版本，IaC 执行 DNS 等资源的对账，Vault 和 External Secrets Operator（ESO）按部署边界交付凭据与证书。图中服务关系代表目标契约，具体能力的落地状态以末尾的源码和部署证据为准。

## 现代 SaaS 核心技术栈

![Portal 与 Accounts 目标架构分层图：产品域名、边缘接入与两级回退、共享 API 和服务、内容与交付底座](assets/portal-accounts/target-architecture-layered.png)

以 Rust 代理、Next.js 前端、Go API Server 和 PostgreSQL 组成最小可部署服务。单个产品站可复用这四层，同时按需接入 Billing、Content Service、Distribution 或产品 API。服务边界由业务数据归属、授权和部署需求决定。新功能先落到现有服务内的模块，出现独立扩缩容、故障隔离或交付节奏的需求时再拆成微服务。

| 层 | 核心技术与职责（2026-12-25 基线） | 深入阅读 |
| --- | --- | --- |
| **代理与网关** | **Rust + Pingora（Fluxgate）** 负责 VPS 侧的请求路由、受控分流、`5s` ArcSwap 热重载、上游失败回退和遥测；[`shipyard-kit/frontend-router`](https://github.com/shipyard-kit/frontend-router)（活跃 CF Worker）负责 `www.svc.plus` 与 Console SSR 边界边缘分发。K3s 的 Traefik 继续承担外部入口与 TLS 终止，Caddy 和 HAProxy 可用于其他部署形态。 | [Fluxgate 源码](https://github.com/shipyard-platform/fluxgate) · [XConnect 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md) |
| **前端与 BFF** | **Next.js / Node 24 / TypeScript（Portal）** 提供产品 UI、服务端渲染、路由与浏览器同源 BFF。多入口差异已收敛为声明式 **`src/config/surface-manifests.ts`**（[`portal#679`](https://github.com/shipyard-kit/portal/pull/679)，统一声明品牌、侧边栏白名单、商店审核中性 `storeReviewSafe`、试用横幅与维护降级）；`xconnect.svc.plus/panel` 仅保留 `总览` / `订阅计划` / `身份平面` / `个性化` 四项入口（[`portal#676`](https://github.com/shipyard-kit/portal/pull/676)）。 | [前端拆分部署](../01-console/zh/deployment/frontend-split.md) · [Next.js 自托管](https://nextjs.org/docs/app/guides/self-hosting) |
| **后端 API** | **Go 1.24+ API Server**：`accounts` 基于 Gin 处理身份、租户、会话与 MFA；`billing-service`、`content-service`、`distribution` 采用 Go stdlib HTTP 按各自契约交付。核心控制面收敛为 **Core API v1** 4 组 16 端点（OpenAPI 3.1.0 + 零依赖 `cmd/corev1gen` 生成 Go/TS 类型）。 | [Accounts 架构总览](../02-accounts/architecture/overview.md) · [租户订阅与计费](../02-accounts/architecture/tenant-subscription-billing.md) |
| **权威数据** | **PostgreSQL 18.7**（滚动支持 PG 17/18/19 三代主版本，`knowledge#509`、`postgresql#17/#18/#19`），内置 `pg_stat_statements`、`pgcrypto`、`pgmq`、`vector` 与中文分词；配套只读 DBA MCP、S3+Vault 加密备份、三角色分离（`migrator` / `app_rw` / `dba_ro`）、15 表 RLS Mode 1 显式策略蓝图与迁移（`accounts#427/#428`）以及 `ControlledMigrate` 单事务安全门禁（禁止 `CONCURRENTLY`）。 | [PostgreSQL 架构](../04-postgresql/architecture/overview.md) · [PostgreSQL 官方文档](https://www.postgresql.org/docs/current/) |
| **容器、交付与质量治理** | 应用以不可变 GHCR OCI Digest 交付，并由 **`shipyard-kit/distribution`** 统一镜像分发至 GCP Artifact Registry（`asia-northeast1-docker.pkg.dev/xworktech-canary/serverless/<svc>`，[`distribution#10`](https://github.com/shipyard-kit/distribution/pull/10)、[`#11`](https://github.com/shipyard-kit/distribution/pull/11)）。`prod-k3s-v6` 运行 **K3s `v1.37.1+k3s1`** + Helm + FluxCD + Flagger Canary（六大核心链路 12 个无密钥探针，[`gitops#1284`](https://github.com/shipyard-platform/gitops/pull/1284) / [`.github#79`](https://github.com/shipyard-kit/.github/pull/79)）；配合 **Cloud Run Mode A 预晋级冒烟与压测卸载**（默认探针后立即删除 + `*/15` 孤儿收割，[`.github#80`](https://github.com/shipyard-kit/.github/pull/80)、[`#84`](https://github.com/shipyard-kit/.github/pull/84)、[`#85`](https://github.com/shipyard-kit/.github/pull/85)、[`billing-service#83`](https://github.com/shipyard-kit/billing-service/pull/83)、[`#84`](https://github.com/shipyard-kit/billing-service/pull/84)）以及周度静态分析、表面盘点与 Edge/SEO/AI-Bot 治理流水线（[`.github#73`](https://github.com/shipyard-kit/.github/pull/73)、[`#75`](https://github.com/shipyard-kit/.github/pull/75)、[`#78`](https://github.com/shipyard-kit/.github/pull/78)）。 | [K3s 特性环境与渐进发布](feature-environments-traffic-lanes-k3s-whitepaper.zh.md) · [静态分析与架构治理白皮书](xworkmate-dsh-distro/agent-teams-scenarios/engineering/static-analysis-arch-governance.md) · [PG DBA 审计矩阵](xworkmate-dsh-distro/agent-teams-scenarios/data/pg-dba-audit-optimization.md) · [六大核心链路检查点](xconnect-docs/runbooks/2026-12-24-xconnect-gitops-flagger-canary-api-checkpoints.zh.md) · [Cloud Run 卸载白皮书](xconnect-docs/runbooks/2026-12-25-flux-canary-cloudrun-offloading.zh.md) |

### 云原生、容器化与混合部署

| 部署形态 | 运行方式 | 验收重点 |
| --- | --- | --- |
| **本地或单机开发** | 用本地进程或容器启动 Portal、Go API 与 PostgreSQL，按需启用已验证的适配器。 | 真实页面、API 契约和数据库迁移可以独立验证。 |
| **VPS / K3s 自托管** | Traefik 接入，VPS 常驻全功能 Portal，Go 服务与 PostgreSQL 走私有连接。镜像按 digest 固定，Helm 声明端口、探针、资源和依赖，状态数据放在持久化存储。 | 检查容器就绪、优雅退出、数据库恢复和灰度回退。单机承载仍有主机故障边界。 |
| **VPS + 云边缘混合** | 公开无状态流量可按路径经 VPS Fluxgate 导向 Pages 或按需 SSR Worker。账户、订阅、支付和业务 API 继续走自托管，公开请求由全功能 Portal 提供本地回退。 | 页面与资源同版、两级回退和写入路径分别验收，云端部分可独立停用。 |
| **弹性灰度卸载（Cloud Run Mode A）** | 在 `prod-k3s-v6`（`2 vCPU / 3.8Gi RAM`）晋级前，由 `shipyard-kit/distribution` 将不可变镜像同步至 GCP Artifact Registry，拉起临时 `canary-<svc>-<sha>` Cloud Run 实例（`minScale=0`、`maxScale=1`、`DB_MAX_OPEN_CONNS=2`）跑完六大链路无副作用探针，默认 `30m`（`15–60m`）自动回收并配 `*/15` 孤儿收割（`90m` 硬上限）。 | 零生产 DB 双写风险、消除集群内试错 Surge Pod 内存峰值、无 `:latest` 引用与零孤儿实例残留。[卸载方案白皮书](xconnect-docs/runbooks/2026-12-25-flux-canary-cloudrun-offloading.zh.md) |

这四种部署形态共用产品 Profile 和应用契约。环境配置选择入口、服务地址、凭据引用和运行组件。日常交付先证明镜像和 API 兼容，再看 Flux、Flagger 和核心流量指标，最后验证登录、订阅或下载等用户路径。数据迁移另有兼容窗口、备份恢复和单写者验证。[Web SaaS K3s 验收参考](kubernetes-uat-gitops-web-saas-k3s-v5-acceptance.zh.md) · [XConnect 版本分发](client-distribution/README.md)

> **下一版目标演进规划（去厂商绑定五拓扑 + `Fluxgate` 可扩展 API Gateway + Core API v1 REST/MCP 双暴露）**：围绕“借鉴 Cloudflare Bindings 编程模式但不绑死厂商运行时”的目标，将 `core-services/` 与 `edge-services/` 拓展至 **本地开发（`Workshop`）、All-in-One Vhost（`Dock`）、All-in-K8s（`Fleet`）、All-in-分布式自建边缘（`Fleet + Self-Edge`）与混合弹性调度（`Horizon`）** 五种无缝切换形态，推进 `Fluxgate`（Rust / Pingora）向轻量可扩展 API Gateway 演进，并由 `core-v1.yaml` + `cmd/corev1gen` 统一生成 MCP Tool Schema 的完整蓝图与跨仓实施清单，详见 **[Shipyard 下一版规划目标白皮书与 TODO 清单](shipyard-next-core-edge-fluxgate-mcp-whitepaper.zh.md)**。

## Shipyard 社区版

项目与开源组织统一使用 **Shipyard**。社区版 **Shipyard Community Edition**（简称 **Shipyard CE**，中文名 **船坞社区版**）是面向独立开发者的云中立、多租户 SaaS 建站模板。开发者用同一套账户、团队和计费服务，为每款产品配置独立站点、客户端入口与交付流程。

### 社区组件代号

代号用于社区文档、架构图与讨论。首次提及时采用“代号（能力名）”。代码、API、审计日志、部署和告警引用稳定的技术标识。下表描述逻辑边界，多个模块可由同一进程提供。

| 社区代号 | 能力名 | 职责 |
| --- | --- | --- |
| **Blueprint** | Product Profiles | 声明每款产品的页面、主题、客户端与能力依赖。 |
| **Deck** | Portal · Next.js / TypeScript | 组合产品站、注册入口、用户中心、团队后台与同源 BFF。 |
| **Keel** | Shared SaaS Core · Go | 执行身份与租户、产品与能力目录、开通与权益、用量与审计四类契约。 |
| **Crew** | Accounts | 管理账户、身份绑定、租户、团队成员与权限。 |
| **Ledger** | Billing | 管理套餐价格、订单、订阅、收款、退款与对账。 |
| **Passbook** | Entitlements | 按主体和产品记录可用权益、额度、用量和生效版本。 |
| **Logbook** | Content | 从 Knowledge 读取、索引和呈现产品文档与教程。 |
| **Cargo** | Distribution | 管理客户端版本、渠道、安装包与校验信息。 |
| **Beacon** | Growth | 关联推广来源、注册、首次激活、付费转化和推荐。 |
| **Rigging** | Infrastructure Adapters | 将应用所需的接口绑定到特定环境的提供方。 |
| **Voyage** | Deployment Profiles | 指定组件的运行位置、依赖和恢复方式。 |

以一次团队购买为例，Deck 让用户选定团队，Crew 验证购买权限，Ledger 确认收款，Passbook 更新该团队的产品额度。产品服务据此开通资源。Beacon 异步统计转化。用户随后通过 Logbook 查阅指南，通过 Cargo 获取客户端。

### Rigging 适配器与 Voyage 部署预设

| Rigging 代号 | 适配范围 |
| --- | --- |
| **Fluxgate** | Rust 网关，在 VPS 选择公开上游并处理失败回退。 |
| **Breakwater** | DNS、TLS、CDN 与 WAF 的声明、交付和对账。 |
| **Hold** | PostgreSQL、缓存和队列的适配器集合，各自保留事务、失效与投递语义。 |
| **Signal** | OAuth 与 OIDC 外部身份提供方接入，由 Crew 决定内部账户绑定。 |
| **Remit** | 支付渠道接入，向 Ledger 提交核验后的渠道事件。 |
| **Lookout** | OpenTelemetry 遥测、指标、追踪与 Grafana 仪表盘。 |

| Voyage 代号 | 部署预设 | 首要验收 |
| --- | --- | --- |
| **Workshop** | 本地开发 | 测试身份与模拟支付跑通注册到开通。 |
| **Dock** | 单 VPS / Docker Compose | 在一台空白主机上部署并还原业务数据。 |
| **Fleet** | K3s / Kubernetes | 通过 GitOps 完成渐进发布与回退。 |
| **Horizon** | 混合云 / Edge | 在 Dock 或 Fleet 上加公开分流，分别验证上游与网关故障。 |

例如，XConnect 在本地采用 Workshop，迁到 K3s 时选择 Fleet，启用边缘分流时叠加 Horizon。三种环境共用同一份 XConnect Blueprint。[XConnect 配置示例](#xconnect-profile-示例)仍用 `ProductProfile`、`ProductDeployment` 和 `accounts` 等技术标识。

## 可复用的多租户 SaaS 建站模板

模板的第一位使用者是准备上线第二款产品的独立开发者。以 XConnect 为样板，把一个产品从推广、注册、激活、订阅、收款到续费所需的配置、页面和验收用例一起交付。下面是设计提案；域名入口现状与演进以现行 GitOps 拓扑及 [XConnect 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md)为准。

### 四种设计分别解决什么问题

| 参考 | 机制及取舍 | 在本平台如何采用 |
| --- | --- | --- |
| [Nextacular](https://github.com/nextacular/nextacular) | 将登录、工作区、团队、计费和自定义域名放进同一套起步工程。复制工程能快速启动，长期维护多个副本会放大升级成本。 | 复用完整用户旅程。新产品提交 Profile、业务实现及测试样例，引用同一版本的共享模块。将模板升级变成一次兼容性检查。 |
| [Payload 插件](https://payloadcms.com/docs/plugins/overview) | 插件接收配置并返回扩展后的配置。组合成本低，但多个插件修改同一字段时结果受顺序影响。 | Portal 在构建阶段合并页面、导航、BFF 和资源。按依赖排序，发现循环依赖、同域路径冲突或缺少接口即阻止构建，输出可比较的清单。 |
| [Medusa 模块](https://docs.medusajs.com/learn/fundamentals/modules)与[工作流](https://docs.medusajs.com/learn/fundamentals/workflows) | 模块拥有业务数据，工作流协调跨模块步骤和补偿。外部扣款完成后，数据库回滚无法撤回交易。 | 将收款确认、生成权益、产品开通分别持久化。补偿以失败步骤为单位，支付退款走独立且可审计的业务流程。 |
| [WordPress Hooks](https://developer.wordpress.org/plugins/hooks/) | Filter 返回加工后的值，Action 响应事件。开放扩展点越多，兼容和排查调用顺序的成本越高。 | 允许纯函数调整导航和展示字段。邮件、推广统计订阅提交后的版本化事件。授权、定价、入账只通过所属服务的显式接口变更。 |

首期只开放仓库内注册。每个扩展声明稳定 ID、接口版本、依赖、读写范围、负责人和禁用方式。构建时锁定版本，升级时用旧 Profile 重跑合同测试。只有第三方代码需要隔离或确有独立升级需求时才增加进程边界。

### 新产品交付包

| 输入 | 维护方 | 交付与检查 |
| --- | --- | --- |
| 产品 Profile | Portal 与产品团队 | 声明页面、导航、语言、客户端、激活动作、能力 ID 和套餐目录引用。生成访客、个人、团队三套可达页面及 API 清单。 |
| 租户与角色样例 | Accounts | 同一用户属于个人空间和两个组织。分别验证邀请、切换、账单管理员、普通成员、撤销及最后一名所有者转移。 |
| 商业目录 | 当前计费写入方，目标 Billing | 一个试用方案、一款付费套餐和测试渠道。绑定价格版本、币种、周期、权益单位、续费及退款规则。订单保存成交快照。 |
| 域名与部署绑定 | GitOps 与入口运维 | 指定公开站、控制台、证书引用、回跳白名单、上游和回退。隔离环境使用测试商户和独立域名。 |
| 推广与验收素材 | 运营与产品团队 | 每个渠道一条带活动标识的链接、一份落地页文案、一次测试订单、一次退款和预期事件序列。 |

产品域名选择体验，租户决定资源归属。客户自定义域名须验证控制权并保证唯一绑定，证书就绪后才启用。解除绑定时先撤路由、清缓存和回跳许可，再允许重新验证。未知 Host 拒绝服务。登录后 Accounts 重新核验成员关系。旧的网络团队 ID 需先核对归属再映射到租户。

### 从推广到收款的示范旅程

1. **发现**。公众号、小红书和 X 使用不同活动标识指向同一产品页。按[增长场景](xworkmate-dsh-distro/agent-teams-scenarios/growth/web-growth-seo-ads-loop.md)记录来源和素材。Fluxgate 只处理允许分流的匿名读取，公开缓存只放通用页面，个性化归因动作走私有接口。
2. **注册**。按四域目标，产品站把注册交给 Console。通过短期、一次性的随机引用恢复产品、活动与允许的返回路径。服务端兑换并绑定注册结果。过期或缺失时继续注册，来源记为未知。邀请加入团队与广告归因分别保存。（体验侧对齐说明：XConnect 认证与用户中心保留在 `xconnect.svc.plus`、`console.svc.plus` 保持中性大厅、底层共享同一 Portal 与 `accounts` BFF 的落地方案见 [XConnect 与 Console 认证域名连续性及注册后体验优化规划](xconnect-console-auth-domain-ux-plan.zh.md)，不新增后端服务或修改 Core API v1。）
3. **选择范围**。Accounts 返回可用个人与团队空间。Portal 显示付款主体和受益空间。切换空间时重新取价和授权，旧订单继续属于创建时的主体。个人购买可直接进入结算。
4. **激活与订阅**。试用用户可先使用再升级，付费前置产品在开通后记录激活。XConnect 取首次成功连接，Zero 取首台设备按策略接入，XWorkmate 取首次任务成功完成。下载点击只计下载意图。
5. **收款与开通**。服务端按租户、产品和价格版本建立订单，重试沿用结算请求 ID。渠道通知验签并核对商户、金额、币种及订单。按渠道、商户和事件 ID 去重，同时对交易号和订单生效动作设唯一约束。落账与待投递事件同事务提交。产品按权益版本幂等开通，回跳页分别展示待确认、已付款待开通、已生效。
6. **续费与再推广**。渠道结算报表逐笔核对收款、手续费、退款和净到账。续费单独统计。用户自愿分享时生成新推荐标识，保留原获客来源。推广服务故障时允许完成购买，恢复后按事件 ID 补算。

建议首版采用注册前七天内最后一次可识别的非直接访问作为个人获客来源，注册后冻结。团队购买按组织获客来源单列，成员邀请带来的个人点击不覆盖组织来源。按相同注册批次观察 30 天首次付费率，分母为新增注册主体，分子为完成首笔有效收款的去重主体。渠道获客成本以对应花费除以新增付费主体数，零转化标为暂无结果。另列退款、未知来源比例和付款至开通耗时。窗口为试点参数。

### 与现有路线图对应的放行条件

| 阶段 | 最小实验 | 失败后的处理 |
| --- | --- | --- |
| 0–1 | 固定 XConnect 构建清单，逐渠道验证公开站到 Console 的状态交接，模拟云端超时与网关失效。 | 回退入口配置，保留直接注册及 VPS 服务路径。 |
| 2 | 用同一账号同时操作个人订单和团队试用，重放邀请并撤销成员。 | 出现跨租户读取或旧权限残留时暂停团队试点，恢复原主体映射。 |
| 3 | 测试商户完成首付、续费和退款，模拟通知先于回跳、重复、乱序与开通超时。 | 根据渠道交易查询和本地台账核对差异。已收款只重试开通，旧版本权益拒绝覆盖新状态。切换写入方前排空在途事件并对账。 |
| 4 | 断开推广统计，验证购买可完成、事件可补投。按订单关联追踪并检查公开缓存隔离。 | 关闭异常订阅者，保留待处理记录。 |
| 5–6 | Zero 验证团队与设备策略，XWorkmate 验证工作区和按量计费。记录每次接入所需共享代码改动、耗时和升级成本。 | 将只服务一个产品的规则留在产品模块，两个产品共同验证后再提为稳定接口。 |

模板完成的判据是从空白环境使用一份新 Profile、测试商户及域名绑定，完成首个组织注册、邀请、购买、开通、撤销和渠道对账，并能升级共享模块后重跑同一套用例。

## 组合模型

### 共享 SaaS 内核、产品模块、基础设施适配器与产品 Profile

以「创建私有网络」为例。Portal 根据 Profile 加载 Zero 页面。Accounts 确认用户身份，权益接口判定该租户能否使用 Zero，控制器再检查该用户在目标网络中的角色。存储适配器把策略写入部署环境指定的数据库。在目标设计中，网络策略由控制器解释。

| 组成 | 对外承诺 | 如何决定一项改动放在哪里 |
| --- | --- | --- |
| **共享 SaaS 内核** | Portal 提供页面注册、导航、会话接入与同源代理。Accounts 提供稳定的账户、租户、身份和权限语义。两端约定产品标识、权益判定结果与审计上下文。 | 去掉任一产品后仍须成立的规则才进入内核。内核定义接口，按需接入计费、内容、下载和邮件服务。 |
| **产品模块** | 声明页面、BFF、业务 API、资源权限和数据所有者。产品自行解释流量包、网络成员、任务运行等业务概念。 | 新增网络策略只改 Zero 模块和控制器。新增模型只改工作区模块及其模型提供方。共享登录流程无需识别这两种业务。 |
| **基础设施适配器** | 按调用方定义的契约接入 DNS、TLS、网关、OAuth、数据库、队列与遥测，明确事务、重试和故障行为。 | 换提供方时重跑同一组契约用例。存储或消息语义不满足要求时，部署校验应拒绝该组合。 |
| **产品 Profile** | 声明产品 ID、启用模块、必需和可选能力、主题与客户端入口。构建时据此列出页面、API 和静态资源。 | 域名、上游地址、凭据引用和运行形态由部署配置绑定。用户是否有权访问资源由服务端逐次判定。 |

依赖方向是产品模块调用共享契约，适配器实现契约，应用启动或构建时选择实现。先在 Portal 和 Accounts 各自仓库内注册。两个产品重复使用且语义一致的能力，再提取为共享接口。只有需要独立扩缩容、隔离故障或独立发布时才拆进程。

### 组织仓库与职责归属

当前由 [`shipyard-kit`](https://github.com/shipyard-kit) 承载 Shipyard 的核心技术实现与开源基线（**15 个活跃仓库 / 0 个已归档**）。边缘网关 `fluxgate`、集群 GitOps 声明与运维编排由 `shipyard-platform` 组织维护；`xconnect-controller`、`xconnect-app`、`xworkmate-app`、`task-session-orchestrator` 等运行服务与客户端由 `shipyard-products` 维护。下表更新至 **2026-12-25（基线 `v2026.12.25`）** 核对状态；详细 PR 流水账见文末「实现与历史运行证据」。

| Shipyard | 仓库 | 当前职责与 2026-12-25 收敛状态 |
| --- | --- | --- |
| Deck | [`portal`](https://github.com/shipyard-kit/portal) | 产品站、控制台、同源 BFF 代理；已落地动态表面盘点器 Schema `1.1.0`（[#670](https://github.com/shipyard-kit/portal/pull/670)、[#672](https://github.com/shipyard-kit/portal/pull/672)）、声明式 `surface-manifests.ts`（[#679](https://github.com/shipyard-kit/portal/pull/679)）及零硬编码 Guance RUM + `@cloudcare/gfeature-web` / OFREP 旁路层（[#684](https://github.com/shipyard-kit/portal/pull/684)，默认关闭零请求）。 |
| Deck | [`portal-public-config`](https://github.com/shipyard-kit/portal-public-config) | 公开配置与概览回退；已补齐 Apache-2.0 + `MITNC-1.0` 与周度静态审计。 |
| Crew | [`accounts`](https://github.com/shipyard-kit/accounts) | 登录、租户、会话、MFA、RBAC；**当前仍为 Stripe/Apple IAP 与权益的生产唯一写入方**；已落地 Core API v1 OpenAPI 3.1.0 与 Go/TS 类型生成、SQL 基线冻结、`internal/overlay` 瘦身、`CONCURRENTLY` 门禁、`2026122501` Mode 1 RLS 迁移，以及 10 条 legacy agent-server 门控测试与 `single-writer-boundary.md` 依赖图（[#429](https://github.com/shipyard-kit/accounts/pull/429)）。 |
| Ledger | [`billing-service`](https://github.com/shipyard-kit/billing-service) | 用量快照、分钟增量与幂等记账；已落地 Core API v1 P1/P2、`PostgresCoreV1Store`（`prod-k3s-v6` 已通过 [`gitops#1310`](https://github.com/shipyard-platform/gitops/pull/1310) 开启 `CORE_V1_POSTGRES_ENABLED: "true"`）、`2026122301` 校验器、AR `serverless/` 对齐以及原生 `BILLING_INGEST_MODE=disabled`（[#84](https://github.com/shipyard-kit/billing-service/pull/84)）。 |
| Beacon | [`marketing-email-service`](https://github.com/shipyard-kit/marketing-email-service) | 营销邮件、引导与偏好管理；已补齐 Apache-2.0 + `MITNC-1.0` 与周度静态审计。 |
| Logbook | [`knowledge`](https://github.com/shipyard-kit/knowledge) | 内容源、架构白皮书与实践指南；已归档 Core API v1 盘点、PG DBA 矩阵、六大链路 Canary 检查点及 Cloud Run Mode A 实机验收与清理白皮书（[#516](https://github.com/shipyard-kit/knowledge/pull/516)、[#517](https://github.com/shipyard-kit/knowledge/pull/517)）。 |
| Logbook | [`content-service`](https://github.com/shipyard-kit/content-service) | 已精简为 GitOps 事件触发的纯静态页（HTML）构建与 Cloudflare Worker/Pages 交付层，保留 `/docs/`、`/blogs/`、`/ebooks/`（移除 `/docs/ebooks*`）；`web-saas-content` 常驻服务已下线。 |
| Logbook | [`ebooks`](https://github.com/shipyard-kit/ebooks) | 电子书源文件与构建（CC BY-SA 4.0 内容 / MIT 代码 + `MITNC-1.0`）；已接入周度静态审计。 |
| Cargo | [`distribution`](https://github.com/shipyard-kit/distribution) | 多平台软件包目录与**统一容器镜像分发**；已配置 `catalog/canary-images.yaml` 与 GHCR → GCP Artifact Registry `xworktech-canary/serverless` 统一镜像工作流（[#10](https://github.com/shipyard-kit/distribution/pull/10)、[#11](https://github.com/shipyard-kit/distribution/pull/11)）。 |
| Cargo | [`scoop-bucket`](https://github.com/shipyard-kit/scoop-bucket) / [`homebrew-tap`](https://github.com/shipyard-kit/homebrew-tap) | Windows Scoop 与 macOS Homebrew 分发清单；均已补齐 Apache-2.0 + `MITNC-1.0` 与周度静态审计。 |
| Rigging | [`frontend-router`](https://github.com/shipyard-kit/frontend-router) | **活跃（`isArchived: false`）**：Cloudflare Worker 边缘路由器，承担 `www.svc.plus`（`/robots.txt`、`/llms.txt`、`/.well-known/*` 转发与旧路径 307）及 Console SSR 边界分发（[#1](https://github.com/shipyard-kit/frontend-router/pull/1)）；VPS 侧 Rust/Pingora 网关由 [`shipyard-platform/fluxgate`](https://github.com/shipyard-platform/fluxgate) 承担。 |
| Rigging | [`edge-gateway`](https://github.com/shipyard-kit/edge-gateway) | 边缘 API 网关；已补齐 `MITNC-1.0` 与周度静态审计。 |
| Hold | [`postgresql`](https://github.com/shipyard-kit/postgresql) | PostgreSQL 滚动三代（17/18/19）运行环境与扩展唯一真源；已新增只读 DBA MCP、加密 S3+Vault 备份与 PG 17.12 → PG 18.7 蓝绿切换手册（[#17](https://github.com/shipyard-kit/postgresql/pull/17)–[#19](https://github.com/shipyard-kit/postgresql/pull/19)）。 |
| Community | [`.github`](https://github.com/shipyard-kit/.github) | 组织首页、版本快照（最新 [`v2026.12.25`](https://github.com/shipyard-kit/.github/releases/tag/v2026.12.25)）、周度静态审计/表面盘点/SEO 巡检、六大链路 Canary 模板与 Cloud Run Mode A 卸载及双平面清理校验（[#80](https://github.com/shipyard-kit/.github/pull/80)、[#84](https://github.com/shipyard-kit/.github/pull/84)、[#85](https://github.com/shipyard-kit/.github/pull/85)）。 |

**Keel 的提取顺序**。先用 [XConnect 首购验收](xconnect-first-subscription.zh.md) 固定 Accounts 的支付与开通行为，以及 billing-service 的用量写入。Ledger 的付款确认和 Passbook 的权益写入仍在 Accounts（`billing_*.go` / `entitlements.go` 为当前生产唯一写入方，待影子对账、webhook 重放及回退演练完成后再迁出）。等 Zero 验证第二种权益单位后再提取共同契约。Beacon 先以本地模拟事件验证，营销邮件服务只承担消息触达。

**AI 助手的改动入口**。改页面先查 Deck（`portal`），改结算与权益先查 `accounts`（详见 [`shipyard-kit/accounts/docs/architecture/single-writer-boundary.md`](https://github.com/shipyard-kit/accounts/blob/main/docs/architecture/single-writer-boundary.md)），查流量差异先查 `billing-service`，改内容渲染与边缘分流查 `content-service`、`frontend-router`（CF Worker）与 `fluxgate`（VPS）。涉及 XConnect 控制面或任务会话时，`accounts` 已移除遗留 Overlay HTTP 路由（由 `xconnect-controller` 承担），Task-Session 路由通过 `ACCOUNTS_ENABLE_LEGACY_TASK_SESSION_ROUTES` 解耦门控。Blueprint 与 Voyage 通过产品配置和环境声明交付。

Accounts 纯净回归与非核心服务双形态拆分规划（Worker 与 Go 方案，规划文档归属 `shipyard-platform/gitops` / 平台交付目录）按服务分别评估。零副本的 Go 服务需要启动时间。Durable Objects 中的状态也不会自动出现在 PostgreSQL 中。有状态服务启用回退前，必须证明数据可恢复且同一时刻只有一个写入方。公开页面的两级回退仅适用于可安全重放的请求。

### WordPress Core 与 DeepSeek Harness 的借鉴

WordPress 的 Core、主题和插件形成了长期可维护的扩展方式。Core 提供公共 API 与生命周期，主题定义展示，插件通过预先声明的扩展点接入能力。Actions 用于在特定时点执行行为，Filters 用于变换数据。同样的分工可用于 SaaS 产品站。Accounts 提供稳定的账户与会话契约，Portal 提供应用外壳和页面注册能力，产品主题负责布局和品牌，计费、内容、下载与 AI 能力各有明确的接入接口。[WordPress 插件基础](https://developer.wordpress.org/plugins/plugin-basics/) · [WordPress Hooks](https://developer.wordpress.org/plugins/hooks/) · [WordPress 主题](https://developer.wordpress.org/themes/getting-started/what-is-a-theme/)

DeepSeek Harness 基于 Cordis 用具名 Profile 组合有序的 bundles。配置按稳定 ID 定位组件，组件可注册服务、类型化事件和随卸载撤销的运行时效果。其可替换能力明确区分接口定义、提供者和消费者。对应到本架构，Profile 选择模块和适配器，消费者只依赖明确的契约，CI 输出最终启用的模块、依赖与入口，便于独立验证和追溯。[DeepSeek Harness 架构](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)

| 借鉴点 | 在 Portal 与 Accounts 中的落点 |
| --- | --- |
| **Core 与主题分工** | 核心保持账户 ID、会话与权限语义稳定。切换产品主题只影响前端呈现，产品归属和数据访问仍由服务端判定。 |
| **显式扩展点** | 用类型化注册声明页面、导航或适配器。支付、权益和账户写入由拥有业务状态的服务执行，通过版本化 API 或事件与其他模块协作。 |
| **提供者与消费者分离** | 例如 Accounts 定义登录契约，GitHub 和 Google 提供各自的实现，Portal 与多端 App 消费 Accounts 返回的可用方式和登录结果。 |
| **可验证的配置组合** | 每个产品 Profile 解析为一份有效清单。启用前检查依赖与版本，停用后检查入口及任务是否退出，持久化数据按模块自己的策略保留或迁移。 |

首期复用 Portal 的 TypeScript 注册表和 Accounts 的 Go 接口，模块随应用构建和发布。优先验证注册、替换、停用与回退。出现第三方扩展、独立升级或故障隔离的实际需求时，再评估独立进程和插件 SDK，并定义版本兼容、能力授权与资源隔离。

### 产品 Profile、部署配置与用户权益

| 配置或判定 | 负责内容 | 归属 |
| --- | --- | --- |
| **产品 Profile** | 页面、导航、主题、客户端入口、需要的共享能力和允许展示的登录方式。 | 产品维护者选择模块。相同 Profile 可用于本地、SIT 和生产。 |
| **部署环境配置** | 域名、DNS/TLS、代理入口、服务地址、存储、运行开关、凭据引用与制品版本。 | GitOps 管理。一个环境可承载多个产品，可按需使用通用或专用 Portal 镜像。 |
| **用户权限与权益** | 账户或租户能否访问资源，套餐、配额、到期时间和功能授权。 | Accounts、Billing 和产品服务按各自边界在服务端执行。页面和导航按结果展示。 |

模块清单最少定义稳定 ID、契约版本、维护者、依赖、入口和所需权限。涉及数据的模块再声明迁移、停用后的数据保留和回退条件。入口包括页面、BFF 路由、资源、事件消费者和定时任务。首期由 CI 生成可审阅清单，检查缺失的必需依赖、路由冲突和不兼容的运行配置。构建产物附上 Profile、源码提交和依赖版本，部署引用对应的镜像 digest。

## 模块职责与扩展边界

| 能力 | 目标归属与边界 | 首期做法 |
| --- | --- | --- |
| **前端** | Portal 提供布局、页面、导航、访问条件和浏览器同源 BFF，产品模块声明页面、资源和接口依赖。 | 复用 `DashboardExtension`、构建清单和现有路由，输出可检查的 XConnect 依赖清单。 |
| **账户与 AUTH** | Accounts 管理用户、外部身份绑定、会话、MFA、禁用与审计，向 Web 和 App 发布一致的身份契约。 | 保留账户 ID、权限和订阅归属，盘点登录、注册、会话和退出入口。 |
| **OAuth / OIDC** | Accounts 接入 GitHub OAuth、Google OIDC 和其他 issuer，将外部身份映射为内部账户。对外签发标准 OIDC 有独立的契约。 | 收敛现有 `OAuthProvider`、登录方式发现、发起、回调和绑定，先验证现有两个身份源。 |
| **计费支付** | Billing 是目标计费边界，负责套餐、价格、订单、支付事件、订阅与权益。Stripe 等支付方式通过适配器接入。 | 盘点 Accounts 与 Billing 当前的 API、表和事件写者，逐项确定权威来源。 |
| **内容系统** | Knowledge 管理内容源和语言版本，Content Service 同步、索引、渲染与读取，Portal 负责呈现。 | 以一份 XConnect 攻略或安装说明验证版本、ETag、缓存失效和上一版快照回退。 |
| **下载分发** | 客户端 CI 发布制品及矩阵，Distribution 管理已发布目录，GitOps 声明商店渠道，Portal 展示。 | 以 XConnect 验证区域一致、版本、架构、渠道、制品校验值和历史入口。 |
| **DNS / TLS** | GitOps 声明域名、目标和证书引用，IaC 对账 DNS，签发、投递和消费分别管理。 | 核对域名归属、权威解析、TTL、证书续期与旧目标可用性。 |
| **代理入口** | 声明 Host、Path、优先级、TLS 终止点、上游和回退。 | K3s 使用现有 Traefik，独立部署按需求选择 Caddy 或 HAProxy。 |
| **Fluxgate** | VPS 网关按明确的规则转发公开请求，并记录上游与失败原因。 | 验证当前配置和实现，用隔离 Host 验收 Pages、按需 Worker 与 VPS 回退。 |
| **APM** | 统一传播 Trace Context，以 OpenTelemetry 和 OTLP 为首选。 | 在 SIT 串通一条只读请求，其他 SDK 通过构建参数选装。 |
| **缓存** | 匿名公开内容、可重建业务读取缓存、身份状态采用各自的策略。 | 先选一个公开读取缓存验证键、TTL、失效和降级。账户与账单响应走私有路径。 |
| **队列** | 按业务任务定义入队、领取、租约、确认、重试、幂等和积压观测。 | 先封装现有邮件任务。任务会话与账单事件分别保留其交付语义。 |
| **数据库** | 用例依赖小型仓储接口与显式事务，各模块声明支持的存储能力。 | PostgreSQL 继续承载生产账户与账务。SQLite 先用于开发或经过验证的单机模块。 |

## 三个产品如何验证共享边界

保留 `console.svc.plus` 作为平台聚合与管理入口。XConnect 先验证独立产品站，XConnect-Zero 验证同一产品家族内的权限和故障隔离，XWorkMate / AI Workspace 再验证跨业务复用。后两者先复用已有入口，独立域名和部署时机按用户入口、发布节奏和容量决定。下表中的产品 ID 为规划用名。

| 产品 Profile | 用户要完成的工作 | 产品拥有的状态 | 可选能力失效时的体验 |
| --- | --- | --- | --- |
| XConnect · `xconnect` | 获取客户端、订阅、查看剩余流量、完成连接设置 | 套餐与连接资格的映射、连接配置和使用量展示规则 | 公开分流故障回到 VPS。目录不可用时保留账户与订阅，标明下载信息暂不可用。 |
| XConnect-Zero · `xconnect-zero` | 创建私有网络、邀请成员、接入设备、发布访问策略 | 网络、成员关系、设备、策略版本及撤销记录 | 控制面中断时，已授权连接按上次有效策略及其期限运行。暂停新增授权，过期后按策略拒绝，恢复后先同步撤销。 |
| XWorkMate / AI Workspace · `xworkmate` | 网页或客户端进入工作区、选择模型、发起任务并查看结果 | 工作区成员、配置、凭据引用、会话、运行记录与用量归属 | 模型提供方不可用时保留可访问的历史记录。运行结果未知时先查状态，避免重复执行工具或重复计费。 |

### XConnect 的最小产品站

独立站 `xconnect.svc.plus` 优先优化手机端，桌面端沿用现有布局。首页引导下载，用户中心展示套餐、剩余流量和到期日，订阅页承接选购、续费和待支付订单。

以产品首页、用户中心和订阅页为主路径，用一次完整的下载、登录、购买和连接流程验证共享服务。[当前构建清单](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/config/feature_flags.yaml)列出了 `api/xconnect-zero/[...segments]`，但页面列表没有 Zero 管理页，也没有单独列出下载页。先追踪开始使用模块是否依赖这条代理，并核实下载由哪个入口承接。只有确认消费者和替代路径后，才调整构建清单。页面可见性、构建是否包含代码、服务端是否授权分别验收。注册后 `/register/complete` 体验修复与 `xconnect.svc.plus` / `console.svc.plus` 域名分离细则见 [XConnect 与 Console 认证域名连续性及注册后体验优化规划（UX-Only）](xconnect-console-auth-domain-ux-plan.zh.md)。

### XConnect-Zero 的网络边界

[Portal 扩展](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/modules/extensions/builtin/xconnect-zero/index.ts)已注册 `/panel/xconnect-zero`，声明 `xconnect.zero.read`。[同源代理](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/app/api/xconnect-zero/%5B...segments%5D/route.ts)按配置转向 `/api/overlay/v1`。Accounts 已移除 `/api/overlay/v1` HTTP 路由（历史提交 [`53680807`](https://github.com/shipyard-kit/accounts/blob/5368080794728c8ab14a9d26685c76cdbe04bd54/api/overlay_v1.go) 留档，`accounts#414` 清理），现由 [xconnect-controller](https://github.com/shipyard-kit/xconnect-controller/blob/512bd4e4d65ec733552026616360e3cd865a743a/internal/httpapi/router.go) 独家承担。迁移单位应细到每个方法、资源和后台任务，逐项记录生效上游、数据库写入方和旧客户端版本。

先让控制器对已有策略做只读比对，核对网络归属、版本、签名与设备确认记录。再选一个试点网络，停用旧写入和后台对账后切换策略发布。切换后若需回滚，先核对最新版本及撤销记录，旧端无法识别新版本时暂停写入并恢复数据。验证同一用户拥有普通连接套餐时仍无法管理未加入的网络，移除成员后旧授权在约定时限内失效。[控制器拆分与持久化规划](xconnect-zero-control-data-plane/11-xconnect-controller-accounts-split-and-persistence-plan.md)

### XWorkMate 与 AI Workspace 的工作区边界

首期按同一产品的多个入口规划，保留 [`/xworkmate`](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/app/xworkmate/page.tsx)、[`/ai-workspace`](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/app/ai-workspace/page.tsx) 与原生 App。只有当购买主体、数据隔离或发布周期出现实质差异时，再评估拆成两个 Profile。工作区个人设置属于用户数据，与构建用的产品 Profile 分开。

- **身份与凭据**。[个人配置代理](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/app/api/xworkmate/profile/route.ts)目前调用 Accounts API。接入独立配置服务前，先核对租户归属、凭据引用、轮换和撤销。产品清单只声明能力，客户端和模型请求不携带管理凭据。
- **会话与执行**。[会话代理](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/src/app/api/ai-workspace/sessions/%5B...segments%5D/route.ts)先解析已登录用户的 Bridge，再访问其命名空间或会话接口。[Accounts 任务实现](https://github.com/shipyard-kit/accounts/blob/5368080794728c8ab14a9d26685c76cdbe04bd54/api/task_sessions_v1.go)和独立编排仓库均有相关代码。先追踪一次创建、领取、取消和结果回放，确定每一步由谁持久化，保证同一次运行只有一个有效执行者。
- **模型与成本**。工作区校验成员和工具权限，模型适配器选择上游。按租户、工作区、运行和调用 ID 关联额度预留、实际消耗与结算。分别验证跨租户拒绝、断线重连、重复回调和取消后迟到的结果。[AI Workspace 多执行器与记忆规划](ai-workspace-agent-memory-variants.zh.md)

### 统一权益语义，保留不同的计量方式

同一账户可以购买多个产品。服务端根据账户、租户、产品、动作和目标资源判断访问资格，返回允许或拒绝、原因、有效期和策略版本。购买成功只改变相应产品的权益。网络成员资格、工作区角色与工具权限还需由产品服务核实。权益暂不可查时，新增授权和付费操作保持待确认，已有访问按明确的有效期处理。

| 业务事实 | 建议权威来源 | 跨产品共用的约束 |
| --- | --- | --- |
| 账户与租户 | Accounts 管理主体、会话与租户关系。各产品管理资源级角色。 | 保留原账户 ID，外部身份绑定和迁移不能改变原订单归属。 |
| 订单、支付与权益 | 按现有写入方维持交易，逐项明确计费边界。产品消费确认后的权益版本。 | 订单关联产品与价格版本。支付通知可重放，退款和撤销要能追溯到原交易。 |
| 用量与成本 | XConnect 上报流量。Zero 可评估席位或设备数。工作区区分模型用量、工具费用和任务执行成本。 | 原始事实包含来源、事件 ID、计量单位、时间窗口和更正依据。统一幂等与对账流程，按产品制定价格和结算规则。 |

席位、设备和模型用量仅作为计量候选。允许产品独立定价或组合销售，组合套餐拆成多项可单独撤销的权益。计费时分别核对供应商成本、客户消费和赠送额度。

## XConnect Profile 示例

以下示例表达目标契约。产品 Profile 描述用户需要的能力，部署配置绑定具体服务。示例中的下载能力可以由独立内容入口提供。当前专用构建仍以 Portal 的 `build_profiles.xconnect` 为准。

```yaml
# 产品 Profile
apiVersion: saas.svc.plus/v1alpha1
kind: ProductProfile
metadata:
  id: xconnect
spec:
  frontend:
    theme: xconnect
    modules: [product-home, user-center, subscription, onboarding, download]
  capabilities:
    accounts: required
    billing: required
    content: optional
    distribution: required
  identity:
    providers: [password, github, google]
```

```yaml
# 部署环境绑定，逻辑引用由 GitOps 在目标环境解析
apiVersion: saas.svc.plus/v1alpha1
kind: ProductDeployment
metadata:
  id: xconnect-prod
spec:
  profileRef: xconnect
  host: xconnect.svc.plus
  entry:
    provider: traefik
    certificateRef: xconnect-site
  services:
    portalRef: portal-vps
    accountsRef: accounts
    billingRef: billing
  publicRouting:
    gateway: fluxgate
    enabled: false
    fallbackRef: portal-vps
```

- 产品体验以 `/`、`/panel`、`/panel/subscription` 为核心。`/panel` 包含订阅摘要和按进度展开的开始使用模块。登录、验证、退出、下载、支付回跳以及必要的 BFF 路由和资源属于同一个交互依赖清单。能力可由当前产物提供，也可显式指向负责的入口。
- 保留通用 Portal build 和已存在的 XConnect 专用 build 选项。现有 `feature_flags.yaml` 内的 allowlist 裁剪路由入口与公开资源，运行时路径开关由 `feature-toggles.json` 负责。共享组件的传递依赖仍可能进入产物。分别验收菜单、直接访问、服务端授权和实际构建产物。[Portal 功能和构建清单](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/config/feature_flags.yaml) · [专用构建说明](https://github.com/shipyard-kit/portal/blob/fe60f1bb1f437b110300fe60b8f550a432a353e5/docs/usage/xconnect-console-build-profile.md)
- 为每条交互记录入口、目标、所属模块与部署形态。用通用和专用镜像分别点通下载、GitHub/Google 登录和支付回跳。未启用的页面按路由策略处理，资源/API 权限由服务端判定。

## 账户、登录方式与产品权益

内部 `account_id` 随账号保持稳定。OIDC 身份使用发行者 `issuer` 与 `sub`，GitHub 使用来源与稳定的用户 ID。邮箱用于联系和验证，已有账户关联走已认证的绑定或显式迁移。Accounts 维护会话和身份生命周期，产品服务根据用户、租户、产品与权限范围执行授权。

先用现有 `OAuthProvider` 作为适配入口。登录事务约束短时且一次性消费的 state、发起会话绑定、PKCE 和回跳地址。OIDC 回调校验 ID Token 签名、issuer、audience、时效，以及发送的 nonce。按目标平台验证浏览器和 App 登录、重复回调、旧账户绑定、MFA、禁用和已有权益。若需要 Accounts 对外提供标准 OIDC，另行验证发现、授权、令牌、客户端注册策略与密钥轮换。[Accounts OAuth 实现](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/auth/oauth.go) · [OAuth 安全实践 RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) · [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## 计费和支付

将支付渠道与业务状态分开。支付渠道适配器处理发起支付、签名事件与查询。Billing 以订单和经确认的支付事件更新订阅及权益，Portal 提供支付入口、回跳和状态查看，产品服务消费可追溯的权益结果。回跳用于恢复页面流程并查询状态，业务确认来自服务端。

Accounts 源码已有套餐、订阅和 Billing 相关路由与存储。先列出现有套餐、价格、订单、续费、退款、订阅、权益和用量的 API、数据存储、写入服务与下游消费者，再逐项确认迁移顺序。每种业务事实在每个阶段只有一个权威写者。切换前核对续费、退款、乱序与重复 webhook、权益补偿和对账，旧账户的套餐、额度、到期日都要可比对。[Accounts 计费 API](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/api/billing_plans.go) · [Billing 服务](https://github.com/shipyard-kit/billing-service)

**统一试用与跨平台收据绑定基线（2026-12-25）**：所有非订阅试用与 Apple IAP Sandbox 试用统一收口为 **`3 天 OR 5.00 GB`** 原子截断规则（任一条件先达到即清零流量并暂停配置，开通订阅后恢复；[`billing-service#79`](https://github.com/shipyard-kit/billing-service/pull/79)、[`#80`](https://github.com/shipyard-kit/billing-service/pull/80)、[`accounts#425`](https://github.com/shipyard-kit/accounts/pull/425)、[`#426`](https://github.com/shipyard-kit/accounts/pull/426)、[`portal#675`](https://github.com/shipyard-kit/portal/pull/675)、[`#678`](https://github.com/shipyard-kit/portal/pull/678)）。三端商店（Apple StoreKit 2 `appAccountToken` / Google Play / Microsoft Store）与网页 Stripe 均不作为业务主键，统一绑定至 `accounts.svc.plus` 的稳定 `user.ID`，实现跨端登录权益同步；客户端 App 保持极简邮箱登录 + 自建导入入口（[`xconnect-app#412`](https://github.com/shipyard-products/xconnect-app/pull/412)、[`#413`](https://github.com/shipyard-products/xconnect-app/pull/413)，标签 `v1.2.1-45`）。

## DNS、TLS、代理入口与 Fluxgate

每个域名对应可审查的 GitOps 声明，包含记录与 TTL、入口适配器、证书引用、Host/Path、上游、超时和回退。IaC 对账域名记录。证书签发方管理续期，Vault／ESO 按声明投递，代理加载证书并负责 TLS 终止。采用 TLS 透传时，声明下游终止点和 HTTP 路由归属。按权威解析、客户端解析、SNI/SAN、证书轮换、路由优先级和目标服务逐项验收。K3s 继续用 `traefik-ingress`。独立 VPS 可选 Caddy 承担 HTTPS 与反代，或按需求选 HAProxy 承担 L4、透传与区域接入。

XConnect 的登录、账户、订阅、账单、支付回跳和业务 API 走 **VPS Traefik → 全功能 Portal → 后端**。VPS 常驻一套全功能 `web-saas-console`，同时提供平台服务和本地热备。按 Host 与 Path 明确列出的匿名公开请求可以通过 **VPS Traefik → VPS Fluxgate → Cloudflare Pages / Worker** 分担流量。APISIX DB/API/UI/Env 硬契约已彻底移除，VPS 侧网关由 `shipyard-platform/fluxgate` 承担，而 `shipyard-kit/frontend-router` 仍作为活跃 Cloudflare Worker 承担 `www.svc.plus` 与 Console SSR 边界边缘分发。

公开分流限定可安全重放的 `GET/HEAD`，首页 HTML 与其资源按同一版本校验。XConnect `/` 按现有规则内部改写为 `/products/xconnect`，分流和源站回退都验证 Host 与路径。先让 Fluxgate 加载配置并直测，再启用 Traefik 的公开路径匹配。隔离环境分别验收云上游超时、错误或限额后 Fluxgate 回本地，以及 Fluxgate 不可用时 Traefik 直达 Portal。约定的 `404` 回退仅适用于已确认存在的首页路径，普通不存在的资源保留 `404`。响应开始发送后结束当次失败请求。单 VPS 主机故障需要单独的跨主机恢复方案。[XConnect VPS 与 Cloudflare 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md)

Fluxgate 向轻量 Service Mesh Gateway 演进时，从一条内部服务调用验证服务发现、健康路由和可观测性，再逐项引入工作负载身份、mTLS 和服务访问策略。先确认每项能力在所用实现和版本中可用，再测 CPU、内存、p95/p99 延迟与故障行为。

**全域名 SEO/GEO 与 AI Bot 治理基线（2026-12-25）**：全域名统一声明 `robots.txt` 与 `Content-Signal` 策略，显式封禁 Anthropic 4 个爬虫（`ClaudeBot`、`Claude-SearchBot`、`Claude-User`、`Claude-Agent`），禁止将重定向 `308`/`404`/`500` 的 URL 列入 `sitemap.xml`，并在 `accounts.svc.plus` 强制 `X-Robots-Tag: noindex, nofollow`（[`portal#677`](https://github.com/shipyard-kit/portal/pull/677)、[`gitops#1292`](https://github.com/shipyard-platform/gitops/pull/1292)、[`#1293`](https://github.com/shipyard-platform/gitops/pull/1293)）。策略清单 `edge-seo-policy.yaml`、纯标准库只读巡检脚本 `audit_edge_seo.py` 与周度模板已收口至 [`shipyard-kit/.github#78`](https://github.com/shipyard-kit/.github/pull/78)。

## 数据库、缓存与队列

| 能力 | 契约与首期验收 |
| --- | --- |
| **PostgreSQL** | 线上 `prod-k3s-v6` 已完成 **PG 17.12 → 18.7 蓝绿切换**（[`gitops#1291`](https://github.com/shipyard-platform/gitops/pull/1291)、[`#1294`](https://github.com/shipyard-platform/gitops/pull/1294)、[`postgresql#19`](https://github.com/shipyard-kit/postgresql/pull/19)），CI 对齐 PG 17/18/19 滚动三代矩阵（[`postgresql#18`](https://github.com/shipyard-kit/postgresql/pull/18)）。`accounts` 冻结 `<=2026122301` 历史迁移，通过 `scripts/check_sql_migration_safety.py` 拦截单事务 `ControlledMigrate` 内的 `CONCURRENTLY`（[`accounts#427`](https://github.com/shipyard-kit/accounts/pull/427)）；`2026122501` 已为线上 12/12 蓝图表补齐 Mode 1 RLS 显式策略（`accounts_migration` / `operator`，[`accounts#428`](https://github.com/shipyard-kit/accounts/pull/428)）；`billing-service` `2026122301` 的 4 张 `core_v1_*` 表（8 个索引）已在线上创建，且 `prod-k3s-v6` 已通过 [`gitops#1310`](https://github.com/shipyard-platform/gitops/pull/1310) 开启 `CORE_V1_POSTGRES_ENABLED: "true"`（待完成影子对账与重放核验后再关闭旧路由开关）。 |
| **SQLite** | 按模块白名单接入本地或单机持久化。验证并发写入、文件权限、迁移、备份恢复和重启。现有 Accounts 主存储以 PostgreSQL 和内存实现为起点。对生产身份或账务的替代需单独验证。[Accounts 存储实现](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/store/postgres.go) · [SQLite WAL](https://www.sqlite.org/wal.html) |
| **缓存** | 公开内容按产品、语言与版本隔离，缓存采用明确 TTL、失效与降级策略。应用内先试一个可重建的读缓存，命中失败返回权威源。共享缓存按跨副本需求引入。会话等身份状态遵循自己的持久化和撤销策略，账户、订阅与账单响应设置私有缓存策略。 |
| **队列** | 先抽取邮件任务接口并复用数据库租约，验证领取、租约到期重领、幂等、退避、失败可见性和积压。任务会话保持 PostgreSQL 领取路径。Billing 的 PGMQ 等实现独立核对事务与投递，消费者按可重复交付设计，并通过对账恢复遗漏。[任务会话存储](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/tasksession/postgres_store.go) · [Billing 事件存储](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/store/billing_postgres.go) |

## APM、发布与可观测性

入口、网关、Portal 和服务统一传播 W3C Trace Context，以 OpenTelemetry SDK 和 OTLP 为首选。构建产物声明编入的 SDK，可通过编译参数选择其他适配器或关闭 SDK。运行配置独立控制开关、端点和采样。Accounts 已有 OTLP 与 `no_apm` 构建边界，可作为起点。[Accounts OTel 实现](https://github.com/shipyard-kit/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/observability/otel.go) · [W3C Trace Context](https://www.w3.org/TR/trace-context/) · [OTLP](https://opentelemetry.io/docs/specs/otlp/)

SIT 先用一条只读请求串起 Traefik、Portal 和 Accounts，再覆盖 Pages 命中、云上游失败和回退。记录稳定的路由模板、上游、回退原因、服务版本和耗时。遥测使用有界队列与导出超时，剔除 Cookie、凭据和支付载荷，验证采集器中断时服务仍可处理请求。CI 发布可追溯的不可变制品，GitOps 引用其版本，Flux 同步后由 Flagger 渐进放量。分别记录部署状态、健康与核心 API 指标，以及真实业务验收。路由和镜像可用上一版声明恢复，数据变更按各自的恢复方案验收。

- **弹性发布彻底清理与观测云旁路验证**：Mode A Cloud Run 卸载默认开启 `cleanup_after_probe: true` + `verify_canary_cleanup.py` 双平面（Cloud Run 删服务/确认无残留 + K3s Flagger `Succeeded` / `canaryWeight=0` / target `replicas=0`）收口；前端观测云验证采用零硬编码旁路层（默认关闭零请求、支持 Public OpenWay + OFREP / `@cloudcare/gfeature-web` fail-open 桥接、包裹 `<EmailPrivacyBoundary>`）。详见 [Flux / Flagger Canary 外部弹性卸载与清理白皮书](xconnect-docs/runbooks/2026-12-25-flux-canary-cloudrun-offloading.zh.md)。
- **核心 API 方案 A 接入观测云与链路串联根因（2026-12-25）**：[`gitops#1315`](https://github.com/shipyard-platform/gitops/pull/1315) 与 [`gitops#1317`](https://github.com/shipyard-platform/gitops/pull/1317) 已在 `prod-k3s-v6` 通过 `observability-otel-collector`（`otel/opentelemetry-collector-contrib:0.114.0`、`74Mi/192Mi`）双写自建 `obs-ingest.svc.plus` 与观测云（`cn6-openway.guance.com/v1/write/tracing?token=...`），统一可配置采样率 `0.1` 并过滤 `/healthz` `/readyz` `/api/ping` `/livez`。线上拓扑复核发现两个待收口根因：`xconnect-controller` 默认 `GO_BUILD_TAGS="no_apm"` 导致未编入 OTel SDK；`accounts` 与 `billing-service` 缺少 `otel.SetTextMapPropagator(TraceContext, Baggage)` 且 `accounts` 出站 Client 未包裹 `otelhttp.NewTransport`。

## 部署拓扑全量盘点（2026-12-25）

> 基于 `shipyard-platform/gitops`（`services/prod-k3s-v6/`、`services/prod-k3s-v6-ulhost/`、`topology/prod/selfhost/`、`vpn-overlay/prod/`）、`portal` 与各 Worker 仓库声明的只读快照，不含任何凭据、Token、UUID 或私钥。

### VPS 核心服务（`prod-k3s-v6` + `prod-k3s-v6-ulhost` 叠加层）

| 分类 | 命名空间 | 服务 / 工作负载 | 副本 / 模式 | 资源 Req → Lim | 关键域名 / 作用 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **核心业务** | `web-saas-prod` | `web-saas-console` | Flagger 托管（声明 `replicas: 0`） | `100m/256Mi` → `500m/512Mi` | `console.svc.plus`、`xconnect.svc.plus`、`www.svc.plus`、`xworktech.com`、`xworkmate.svc.plus`、`xconnect-zero.svc.plus`、`openplatform.svc.plus` |
| **核心业务** | `web-saas-prod` | `web-saas-accounts` | Flagger 托管（声明 `replicas: 0`） | `100m/192Mi` → `500m/512Mi` | `accounts.svc.plus`、`accounts-selfhost-prod-v6.svc.plus` |
| **核心业务** | `web-saas-prod` | `web-saas-billing` | Flagger 托管（`CORE_V1_POSTGRES_ENABLED=true`） | `25m/96Mi` → `100m/128Mi` | `billing.svc.plus`、`billing-selfhost-prod-v6.svc.plus` |
| **代理控制面** | `web-saas-prod` | `web-saas-xconnect-controller` | Flagger 托管（声明 `replicas: 0`） | `50m/128Mi` → `500m/256Mi` | 挂载于 `accounts.svc.plus` 的 `/api/overlay/v1*`、`/api/agent-server/v1*`、`/api/auth/sync/*`、`/api/internal/nodes*` |
| **发布 / 隧道** | `web-saas-prod` | `web-saas-flagger`、`flagger-loadtester`、`cloudflared-pg-tunnel` | Active | 各 `32Mi` → `96–128Mi` | Canary 编排、六大链路探针、Hyperdrive 私有 PG 隧道（`pg-xconnect-prod.svc.plus`） |
| **冷备兜底** | `web-saas-prod` | `content-static`、`web-saas-portal-public-config`、`web-saas-task-session-orchestrator`、`web-saas-xworkmate-profile-bridge` | 冷备 `replicas: 0` | `16–48Mi` → `32–128Mi` | 对应 CF Worker 的回退兜底（Fluxgate 路由） |
| **数据库** | `postgresql-prod` | `postgresql-pg18`（主库）+ `postgresql-daily-backup` CronJob | `replicas: 1`（20Gi `local-path`） | `200m/320Mi` → `300m/512Mi` | 旧 PG17（`postgresql-postgresql`）已缩容至 `replicas: 0`；保留 `postgres_exporter` |
| **网关 / 密钥** | `ingress-prod` / `vault-prod` / `external-secrets` | `traefik-ingress`、`fluxgate`（`sha-220de1e`）、`vault`（`1.21.4`）、`external-secrets`（`v2.14.0`） | Active（`replicas: 1`） | `fluxgate 24→64Mi`、`traefik 96→256Mi`、`vault 256→384Mi` | 全站 TLS 入口、5s ArcSwap 热重载混合分流（`fluxgate` 当前 `OTEL_SDK_DISABLED=true`）、Vault/ESO 密钥同步 |
| **可观测性（`ulhost` 叠加层）** | `observability-prod` | `observability-agent` v1.3.0（`otelcol-contrib:0.114.0` + `node`/`process`/`ksm`） | Active（`datakit` `replicas: 0`；自建全量栈 `suspend: true`） | `otelcol 64→192Mi`（实占 `74Mi`） | 双写 `obs-ingest.svc.plus/ingest/otlp` + 观测云 `cn6-openway.guance.com` |
| **成本** | `opencost` | `opencost`（Chart `2.5.36`, MCP `:8081`） | Active | `64Mi` → `256Mi` | 集群成本估算（`ui: false`） |

### 轻量级边缘服务（Cloudflare Workers 与 Pages）

> 将原称「边缘微服务」统一归类为**轻量级边缘服务**，并按职责收敛为五类标准 `edge-services/` 目录与 GitHub Topics 标签体系（所有归属仓库统一追加总览标签 `edge-services`，混合形态仓库在保留原后端职责的同时叠加对应 `edge-*` 标签）：

```text
edge-services/
├── apps/          # edge-apps: 边缘前端 / 全栈应用（Pages、Next.js/OpenNext、静态站点）
├── workers/       # edge-workers: 无状态纯 Worker（轻量 API、BFF、Webhook、数据转换）
├── gateways/      # edge-gateways: 流量网关 / 边缘中间件（路由、鉴权、重写、WAF/限流、SEO/Header）
├── distributed/   # edge-distributed: 有状态 / 异步分布式单元（Durable Objects、Queues、Workflows、Cron）
└── shared/        # edge-shared: 跨边缘服务共享包（types、utils、auth SDK、响应信封；当前暂无独立仓库）
```

#### 边缘无状态 / 有状态 Worker（运行态与模板清单）

| Worker 名称 | 归属分类（Topic） | 域名 / 承接路由 | Bindings | 状态 |
| :--- | :--- | :--- | :--- | :--- |
| `xconnect-controller-edge` | `workers/`（`edge-workers`） | `accounts.svc.plus` 的 `/api/agent-server/v1/*`、`/api/overlay/v1/*`、`/api/auth/sync/*`（`weight 100`, `daily_budget 25000`） | Hyperdrive + KV（`XCONNECT_CACHE_KV`） | **Active**（SSE/心跳钉选 VPS Go） |
| `portal-public-config-edge` | `workers/`（`edge-workers`） | `/api/internal/public-overview`、`/api/internal/sandbox/guest`（`weight 100`, `daily_budget 85000`） | 无（仅 vars） | **Active**（VPS 冷备） |
| `content-service-edge` | `workers/`（`edge-workers`） | `xworktech.com` & `console.svc.plus` 的 `/docs*`、`/blogs*`、`/blog*`、`/ebooks*` | vars → `xworktech-content-pages` | **Active**（Tier 1） |
| `marketing-email-edge` | `workers/`（`edge-workers`） | 邮件偏好/退订、轻量后台 CRUD、单用户 onboarding 入队（重批任务回源 VPS Go） | Hyperdrive（模板 `worker/wrangler.toml.example`） | **Dual-form / Standby**（VPS/K3s 主跑） |
| `svc-plus-distribution-worker` | `workers/`（`edge-workers`） | `repo.svc.plus` / `dl.svc.plus` 安装包重定向与 npm 代理 | R2（`REPO_BUCKET`, `workers-go` Wasm） | **Active / GitOps 管理** |
| `xconnect-edge-agent-edge` | `workers/`（`edge-workers`） | `/api/agent-server/v1/*` 边缘转发 | vars → `CONTROLLER_BASE_URL` | **Template / Standby** |
| `frontend-router` | `gateways/`（`edge-gateways`） | `www.svc.plus`（动态 `/robots.txt`、`/llms.txt`、`/.well-known/*`、旧路由重定向）& Console SSR 边界分发 | GitOps 运行时注入 | **Active** |
| `edge-gateway`（含 `auth`/`core`/`admin`） | `gateways/`（`edge-gateways`） | 边缘 API 网关（JWT 验签、CORS、故障回退） | GitOps 运行时注入 | **Active / GitOps 管理** |
| `task-session-orchestrator-edge` | `distributed/`（`edge-distributed`） | `/api/task-sessions*`、`/api/v1/{namespaces,sessions}*`、`/api/internal/task-scheduler/*` | Durable Object（`TaskSessionDO`, SQLite） | **Active**（VPS 冷备） |
| `xworkmate-profile-bridge-edge` | `distributed/`（`edge-distributed`） | `/api/auth/xworkmate/*`、`/api/internal/bridge/credentials/introspect` | Durable Object（`XWorkmateProfileDO`, SQLite） | **Active**（VPS 冷备） |
| `hk-xhttp-svc-plus` | `distributed/`（`edge-distributed`） | CF Containers 边缘代理节点/实验 | DO（`AgentRuntimeContainer`）+ Container（`max_instances: 3`） | **Template / Standby** |

#### 边缘静态前端 / 内容 Pages（3 个）

| Pages 项目 | 归属分类（Topic） | 域名 | 用途与状态 |
| :--- | :--- | :--- | :--- |
| `ai-workspace-portal-prod` | `apps/`（`edge-apps`） | `ai-workspace-portal-prod.pages.dev` | `xworktech.com` 25 条纯静态路由 + `/_next/static/*` + `console.svc.plus/favicon.ico`（**Active**） |
| `xconnect-product-pages` | `apps/`（`edge-apps`） | `xconnect-product-pages.pages.dev` | `xconnect.svc.plus` `/products/xconnect` & `/_next/static/*`（**Active**） |
| `xworktech-content-pages` | `apps/`（`edge-apps`） | `xworktech-content-pages.pages.dev` | 内容站 Tier 2 静态直连回退（**Fallback**） |

#### 边缘层仓库 GitHub Topics 分类台账（2026-12-25 已应用）

| 仓库 | 形态 | 已应用 Topics（`edge-*`） | 配置依据（源码实证） |
| :--- | :--- | :--- | :--- |
| `shipyard-kit/portal` | 混合（Node/VPS 默认 + OpenNext/Pages） | `edge-services`, `edge-apps` | `open-next.config.ts`、`wrangler.worker.jsonc`、`config/cloudflare-boundaries.json`、`static-dashboard/` |
| `shipyard-kit/frontend-router` | 纯 CF Worker | `edge-services`, `edge-gateways` | `wrangler.toml`、`src/index.ts`（边界分发、`/robots.txt`、`/llms.txt`、`/.well-known/*`、`Link` 发现头） |
| `shipyard-kit/edge-gateway` | 纯 CF Worker | `edge-services`, `edge-gateways` | `wrangler.toml`、`wrangler.{auth,core,admin}.toml`、`src/gateway.ts`（API 路由、JWT 验签、CORS、failover） |
| `shipyard-kit/content-service` | 混合（静态构建/Pages + CF Worker 代理） | `edge-services`, `edge-workers`, `edge-apps` | `workers/content-edge/wrangler.toml`（`CONTENT_PAGES_ORIGIN` → `xworktech-content-pages.pages.dev`） |
| `shipyard-kit/portal-public-config` | 混合（CF Worker 主 + Go 冷备） | `edge-services`, `edge-workers` | `workers/portal-public-config-edge/wrangler.toml`（无状态 Worker，仅 vars） |
| `shipyard-kit/marketing-email-service` | 混合（Go VPS/K3s + CF Worker 双形态） | `edge-services`, `edge-workers` | `worker/wrangler.toml.example`（Hyperdrive + 离线 JWKS；批量与 SMTP 留 VPS Go） |
| `shipyard-kit/distribution` | 混合（多平台包仓引擎 + Go Wasm Worker） | `edge-services`, `edge-workers` | `deploy/cloudflare/wrangler.toml`（`workers-go` Wasm + R2 `REPO_BUCKET`） |
| `shipyard-products/xconnect-controller` | 混合（Go VPS + CF Worker） | `edge-services`, `edge-workers` | `workers/xconnect-controller-edge/wrangler.toml`（Hyperdrive + KV `XCONNECT_CACHE_KV` + 离线 JWKS） |
| `shipyard-products/task-session-orchestrator` | 混合（Go 冷备 + CF Worker DO） | `edge-services`, `edge-distributed` | `workers/task-session-orchestrator-edge/wrangler.toml`（`TaskSessionDO` SQLite DO） |
| `shipyard-products/xworkmate-profile-bridge` | 混合（Go 冷备 + CF Worker DO） | `edge-services`, `edge-distributed` | `workers/xworkmate-profile-bridge-edge/wrangler.toml`（`XWorkmateProfileDO` SQLite DO） |
| `shipyard-products/xconnect-edge-agent` | 混合（Agent + CF Worker + CF Container DO） | `edge-services`, `edge-workers`, `edge-distributed` | `deploy/cloudflare/workers/wrangler.toml`、`deploy/cloudflare/containers/wrangler.toml`（`AgentRuntimeContainer` DO） |

> 注：`edge-shared` 分类目前暂无独立仓库；后续抽取跨 Worker 共享的 JWKS 验签、统一响应信封与类型包时启用。

### 代理节点（XConnect Edge / Gateway / Overlay）

| 层级 / 来源文件 | 节点 / 域名 | 角色与引擎 | 观测 / 管理现状 |
| :--- | :--- | :--- | :--- |
| **区域代理池与边缘节点**（`xconnect-regional-pools.yaml`） | `jp-01`（`jp-xconnect-01.svc.plus`，池入口 `jp-xconnect.svc.plus`）、`jp-02`（`jp-xconnect-02.svc.plus`） | `haproxy` + `xray_xhttp` | `terraform_cmdb` 管理；声明 `vector`（`72M/128M`）+ `journald` 上报 |
| **虚拟入口物理归属**（`xconnect-regional-pools.yaml`） | `jp-03` / `jp-04` / `jp-05`（`jp-xconnect-0{3,4,5}.svc.plus`） | Fluxgate 映射（`jp05` 钉选 `0.2.2` + 高级 VLESS Profile） | 由 ESO `jp05-profiles-reader` 下发 |
| **独立边缘节点**（`xconnect-regional-pools.yaml`） | `ph-surfercloud-01`（`ph-xconnect.svc.plus`）、`tw-01`（`tw-xconnect.svc.plus`） | `xray_xhttp` 独立节点 | Vault 管理 |
| **固定出口节点**（`ulighthost-xconnect.yaml`, 1C1G/30Mbps） | `JP-XConnect.svc.plus`、`US-XConnect.svc.plus`、`HK-XConnect.svc.plus`、`PH-XConnect.svc.plus` | `standalone`（`weight: 100`） | 文件未单独声明 APM；Vault 凭据维护 |
| **XConnect-One / Overlay**（`xconnect-one-nodes.yaml`） | 固定 `jp-xconnect-prod`、`ph-xconnect-prod`；动态 `xconnect-zero-cloud-spot`（60m 租约） | `vless-xhttp`（`10.78.0.0/24`），状态 `pending-prod-gateway` | 固定节点均标 `observability: required` |
| **Global Mesh 骨干规划**（`global-mesh-pools.yaml`） | 5 家云商 38 个区域 POP（`linode` / `hetzner` / `ucloud` / `contabo` / `vultr`） | WireGuard-mTLS overlay（`10.240.0.0/16`） | 规划态 |

## 代码分析、代码质量与架构约束工作流

> **核心理念：Vibe Coding 不是「意念编程」，一切 AI 辅助开发与多仓库演进都必须建立在可机器验证的工程质量约束之上。**

Shipyard 坚持**纯开源 CLI + GitHub Actions 驱动、零常驻分析服务端**（不部署重型商业分析平台，不占用生产/Homelab 集群内存），并严格落实**默认只读、40 位 SHA 固定、防假绿校验与人工审批闸门**。

### 三层职责矩阵（清晰解耦、互不拖慢）

| 层级 | 触发与阻断策略 | 目标耗时 / 权限 | 核心开源 CLI 工具栈（覆盖全栈） |
| :--- | :--- | :--- | :--- |
| **1. PR 代码质量硬门禁** | `pull_request`（**Blocking 硬红灯**） | ≤ 3–5 分钟；`contents: read` | `tsc --noEmit`、`eslint`、`vitest run` / `node --test`；`go vet ./...`、`go test -race ./...`；`gitleaks`、`actionlint`；`kubeconform`（含 Flux CRD）；`yamllint`、`ansible-lint`、`tofu fmt/validate`、`ls-lint` |
| **2. PR 架构约束棘轮** | `pull_request`（**Blocking 增量/新违规**，存量只降不升） | ≤ 2 分钟；`contents: read` | `dependency-cruiser` 增量检查（禁循环依赖与反向跨层）；`golangci-lint`（`depguard`、`errorlint`、`bodyclose` + `--new-from-rev=origin/main`）；`Opengrep` diff 模式（禁遗留组织名与无 digest `:latest`）；`Squawk` + `SQLFluff`（冻结 `<= 2026122301` 历史迁移，仅拦增量迁移及单事务 `CONCURRENTLY`）；`Checkov` / `Trivy`、`Conftest`（OPA/Rego 目录红线）、`flux-local test` |
| **3. 周度清理巡检与热点排序** | `schedule` + `workflow_dispatch`（**Non-blocking，永不阻断研发 PR**） | ≤ 15 分钟；`contents: read` + `issues: write`（DB 只读巡检用独立最小只读凭据） | `Knip`（未使用文件/导出/依赖）、`deadcode`（并列覆盖生产入口与 `-test`）、`golangci-lint`（`unused`/`unparam`/`ineffassign`/`gocognit`/`nestif`）、`jscpd`（`>= 10` 行重复块）、`KubeLinter`、`git log` 近 90 天变更热点（Churn × 复杂度/重复度交集）与只读 PostgreSQL DBA 健康快照（`idx_scan = 0` 僵尸索引、膨胀、锁等待，零业务行数据输出），汇总为每仓单一滚动周报 Issue |

- **人工审批闸门**：规则从建议升级为阻断、大面积删除代码 PR、以及高危 DB 清理（`DROP INDEX CONCURRENTLY` / `VACUUM` / 参数调优）均必须经人工审批放行。

### 三阶段小步快跑演进路线

1. **Phase 1 · 立刻能删代码**：接入 `Knip` + `deadcode` + `Opengrep`（首批 5–10 条通用/遗留规则），补齐缺失的 `gitleaks` / `go vet` / `actionlint`。
2. **Phase 2 · 指导重构拆解**：补入 `jscpd` + `dependency-cruiser` + `golangci-lint`（`gocognit` / `nestif` / `depguard`），结合近 90 天变更热点（Churn）聚焦高价值模块。
3. **Phase 3 · 基础设施与 DB 债收敛**：在 GitOps 与基础设施仓库接入 `Squawk` / `SQLFluff`、`KubeLinter` / `flux-local`、`ansible-lint` / `tflint` / `Checkov` / `Trivy` 及 `ls-lint` / `Conftest`，配套滚动三代（PG 17/18/19）只读 DBA 巡检。

### 权威文档与复用工作流索引

- **静态分析与架构治理主白皮书**：[static-analysis-arch-governance.md](xworkmate-dsh-distro/agent-teams-scenarios/engineering/static-analysis-arch-governance.md)（4-Bot 闭环、三层矩阵与纯开源工具栈详述）
- **精简图文版（XHS 版）**：[static-analysis-arch-governance-xhs.md](xworkmate-dsh-distro/agent-teams-scenarios/engineering/static-analysis-arch-governance-xhs.md)
- **Agent Teams 场景总目录**：[agent-teams-scenarios/README.md](xworkmate-dsh-distro/agent-teams-scenarios/README.md)
- **PostgreSQL DBA 审计与优化场景**：[pg-dba-audit-optimization.md](xworkmate-dsh-distro/agent-teams-scenarios/data/pg-dba-audit-optimization.md)（PG 17/18/19 滚动三代、只读 `postgres-mcp` / `PgHero` / `pgBadger` / `PEV2` / `Squawk`）
- **组织级复用工作流权威源（`shipyard-kit/.github`）**：[`reusable-static-audit.yml`](https://github.com/shipyard-kit/.github/blob/main/.github/workflows/reusable-static-audit.yml) · [`weekly-static-audit.yml`](https://github.com/shipyard-kit/.github/blob/main/.github/workflows/weekly-static-audit.yml)

## 内容、下载、多端 App 与 AI 能力

| 能力 | 发布和验收 |
| --- | --- |
| **内容** | Knowledge 的提交经 GitOps 事件（`content-updated`）触发 Content Service 将 Markdown 渲染为静态 HTML 页面并部署至 Cloudflare Worker/Pages，`/docs/`、`/blogs/`、`/ebooks/` 统一由静态页交付（已移除 `/docs/ebooks*`）；`web-saas-content` 已下线，`xworktech.com` 为内容与营销主入口。[Knowledge](https://github.com/shipyard-kit/knowledge) · [Content Service](https://github.com/shipyard-kit/content-service) |
| **下载** | XConnect CI 生成签名制品、`release-matrix.json` 与校验值，同步全球 R2 和中国大陆 OSS。Distribution 校验双镜像的版本、平台、包路径与可用性后更新区域目录。Portal 按已发布目录选择矩阵，展示最新构建、已发布的最新 stable 和商店入口。历史版本引导至 GitHub Releases。缺少 stable 条目时页面明确显示不可用。商店状态和渠道链接由 GitOps 下发。[分发工作流](https://github.com/shipyard-kit/distribution/blob/b7197381aac24c1428f1786902d04a9c0eed0083/.github/workflows/xconnect-catalog-refresh.yml) · [下载页](https://xconnect.svc.plus/download?product=xconnect) · [客户端双镜像与分发方案](client-distribution/README.md) |
| **多端 App** | Web、桌面和移动端复用账户、产品与权益 API，运行各自的界面，并按平台提供发布渠道和登录回调。Profile 声明客户端入口及支持的平台。服务端校验调用方、产品与账户权限，旧客户端在版本兼容期内保持可用。 |
| **AI 能力** | AI Workspace、模型和工具入口按 Profile 选装，经产品 API 或相应服务接入。模块声明所需权限、模型或工具能力、限额和审计事件。其服务故障独立降级，账户、支付和下载仍由各自服务承接。 |

## 渐进实施顺序

先完成 [XConnect 个人首次订阅与开通](xconnect-first-subscription.zh.md)，验证现有账户、支付、权益与实际连接。随后验证跨租户路径。一个已有个人订阅的用户加入团队后，继续用个人账户续费，同时在团队范围内开通 Zero。模拟一次重复支付通知、一次资源开通超时和一次成员撤销。保留旧订单关联，证明两个范围互不影响，再扩大到工作区和第三方扩展。

首期沿用 Portal 与 Accounts 的发布单元。先记录现有请求如何确定主体、订单和资源归属，再让一项产品能力消费版本化权益。若发现订单归属不明、重复入账或撤销延迟超过约定期限，暂停扩大试点，保留差异清单和原写入路径。

| 阶段 | 最小交付 | 验收条件 |
| --- | --- | --- |
| **0 · 建立现状清单** | 盘点 Portal、Accounts、Billing、Content Service、Distribution 的入口、数据所有者和部署依赖。 | 固定源码与配置提交，记录实际调用链、运行证据和待核验项。 |
| **1 · XConnect 依赖清单** | 梳理三页、开始使用、下载、登录、退出和支付回跳，生成 BFF 与资源依赖清单（含 [XConnect 与 Console UX 规划](xconnect-console-auth-domain-ux-plan.zh.md) 的 R1/R2 域名连续性与 `/register/complete` 体验收敛）。 | 通用和专用构建通过路由、权限与端到端交互验收。分别检查移动端和桌面端。 |
| **2 · 身份契约收敛** | 统一 GitHub 与 Google 的发现、回调和绑定，建立个人与团队租户映射。 | 验证旧账户、state/PKCE、重复回调、禁用和 MFA。切换团队后个人订单与权限归属正确。 |
| **3 · 计费、内容与下载** | 明确 Accounts/Billing 各自写入的业务事实，按租户比对新旧权益，固定内容与目录契约。 | 付款与开通分别可查，重放不重复扣费。双镜像版本可追溯，内容和分发可回退。 |
| **4 · 基础设施适配器** | 隔离验证 Traefik + VPS Fluxgate、OTel 链路和邮件队列接口。 | 两层回退、真实 `404`、追踪关联、资源开销和队列幂等均有证据。 |
| **5a · XConnect-Zero** | 复用身份和权益，试点一个网络的控制面切换。 | 普通套餐无法越权管理网络。策略版本、撤销时限和恢复路径均可验证。 |
| **5b · XWorkMate / AI Workspace** | 按 Open Platform 的知识协作方案接入一个只读资料源，跨端完成周报任务。 | 同一任务可追溯、可取消、可接手，撤权后无法继续读取，重试不会重复扣费。 |
| **6 · 按需扩展** | 评估 SQLite、第二 DNS Provider、共享缓存、独立插件进程或 Mesh。 | 逐项验证兼容性、性能、故障和回退。涉及数据写者时先完成恢复和一致性验收。 |

死函数和陈旧模块作为各阶段独立的小任务。以当前提交重跑 TypeScript 静态依赖和 Go 可达性扫描，并通过 Next.js 文件路由、动态加载、构建标签、回调、Profile、GitOps 引用和运行证据复核。确认没有消费者后单独清理，能力裁剪继续通过构建配置完成。旧扫描只作为候选索引。

## 长期演进与拆分决策

以未来三年为规划窗口，按验证结果调整节奏。一个产品可以先拥有独立入口和发布清单，继续共用运行实例。服务一旦独立部署，就要承担版本兼容、数据库恢复、告警和持续维护成本。个人或小团队优先控制常驻组件数量。

| 规划窗口 | 核心决策与交付 | 进入下一阶段的依据 |
| --- | --- | --- |
| **近期 · 0–6 个月** | 用 XConnect 建立基线。按用户路径列出模块、路由、数据写入方、依赖和回退。平台站与产品站先共用全功能 Portal。 | 记录登录、订阅、下载成功率，关键 API 延迟、常驻资源和每次接入所需改动。能独立关闭公开分流并恢复自托管服务。 |
| **中期 · 6–18 个月** | 用 Zero 验证同一账户下的产品授权和控制面隔离。用工作区验证长任务、凭据与模型费用。在两个产品中分别试用共享契约。 | 能单独停用 Zero 管理或 AI 任务，账户与其他产品继续可用。一次策略撤销和一次任务重试均可完整追溯，迁移前后账务一致。 |
| **远期 · 18–36 个月** | 固化经多产品验证的身份、权益、目录、观测与交付契约。把主题、产品模块、环境绑定和验收用例整理成可复用的 SaaS 模板。 | 用一个空白产品演练接入与退役。无需改共享登录、支付主流程或已有产品，能够撤销路由、停止任务、导出数据并保留账务。 |
| **持续评估** | 根据实际需求选择第三方 SDK、独立进程、多区域数据或 Mesh。 | 每项扩展都有明确消费者、负责人、成本预算及退出方案。已有模块能满足需求时继续复用。 |

### 开放解决方案的演进顺序

近期先把自托管方案整理成可复现的参考版本，核实示例与依赖的授权范围。中期请独立集成方用不同身份源和资料源复现私有网络与 AI 协作方案，记录必须修改核心的步骤、升级失败原因和支持成本。远期依据复用情况维护版本目录，让已验证的方案可以被独立采用、修改和退出。每次发布都区分参考设计、已复现组合与仍受维护的版本。

### 每次扩展前的架构决策

个人开发者可直接使用[云中立架构评审指南](cloud-neutral-well-architected-review.zh.md)的单页模板。先选一条用户路径，记录现金与维护工时上限，再用代码、数据和部署迁移演练核对选择权。

把 [AWS Well-Architected 六大支柱](https://docs.aws.amazon.com/wellarchitected/latest/framework/definitions.html)转成小团队能持续核对的问题。以同一业务量和时间窗口比较变更前后的结果，记录基线、预期收益、负责人和回退条件。

| 维度 | 需要做出的判断 | 可复查的证据 |
| --- | --- | --- |
| 卓越运营 | 一个租户开通失败后，能否定位并单独恢复？ | 从订单追踪到权益版本和资源状态，重放后无重复开通或扣费。 |
| 安全性 | 换租户、撤销成员或重放任务后，原授权是否仍能访问数据？ | 覆盖 API、缓存、异步任务、导出和工具调用的跨租户拒绝记录。 |
| 可靠性 | 服务中断时，允许中断多久、丢失多少数据？ | 分别记录账务、网络策略与工作区的恢复时间和恢复点目标，演练整机恢复与单租户数据恢复。 |
| 性能效率 | 单一租户突发负载会影响哪些业务？ | 比较其他租户关键请求的 p95、错误率、连接池等待与任务积压。 |
| 成本优化 | 使用量增长时，哪个产品或租户推动了成本上升？ | 汇总直接费用，按可解释的流量、执行时间或存储占用分摊共享成本，单列未归属费用，并与供应商账单核对。 |
| 可持续性 | 交付同样结果能否消耗更少资源？ | 跟踪每份成功报告的模型调用量、每次策略同步传输量和空闲实例时长，同时核对结果质量与可用性。 |

参照 SaaS Lens 的[租户成本归属](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/expenditure-awareness.html)，运营成本、客户价格和可用额度各自核算。首期用业务事件记录租户级用量，监控指标按产品、服务等级和资源池汇总，避免将所有租户 ID 放进高频指标标签。

### 哪些信号值得改变架构

| 观察到的信号 | 优先动作 | 何时停止扩大范围 |
| --- | --- | --- |
| 每增加一个产品都要修改共享登录或导航分支 | 比较三个产品的差异，把重复且稳定的部分提取成注册接口，其余留在产品模块。 | 新产品能通过声明入口和权限接入，核心不再按产品名称分支。 |
| 网络轮询或 AI 长任务持续影响登录与支付 | 先隔离并发、队列、连接池和资源预算，再评估独立部署与扩缩容。 | 在相同负载下核心请求已满足服务目标，额外拆分的收益低于维护成本。 |
| 同一数据存在多个候选服务 | 建立读写清单，先比较读取结果，再按租户或资源切换唯一写入方。 | 无法证明版本兼容、对账一致或故障恢复时，保留原写入方。 |
| 云边缘费用、错误率或运维负担上升 | 对比同一流量窗口的上游成本、命中率、回退成功率和 VPS 余量。 | 公开分流未带来可测收益时，允许产品仅使用 VPS。 |

### 契约升级与产品退役

共享接口先增加兼容字段，再迁移消费者。版本清单包含移动端、桌面端、网页、后台任务和支付回调。根据实际活跃版本确定兼容窗口，确认旧请求和积压事件处理完毕后再撤旧接口。定期复盘产品接入周期、改动共享内核的次数、跨产品事故、每活跃租户成本和恢复演练结果，并与 XConnect 基线比较。

产品退役时先停新增购买和授权，处理续费、退款与未完成任务，再撤销产品凭据和路由。按约定导出、保留或清理产品数据，保留其他产品依赖的身份和应留存的账务记录。用一个同时订阅两个产品的账户演练，确认退出一个产品后仍能登录并使用另一个产品。

## 实现与历史运行证据

| 证据 | 范围 |
| --- | --- |
| **Portal `9381b831`** | 已有扩展注册表、运行时功能开关与 XConnect 专用构建。三页的完整依赖和跨产品的组合能力仍需验收。[扩展契约](https://github.com/shipyard-kit/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/src/modules/extensions/types.ts) · [构建 Profile](https://github.com/shipyard-kit/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/docs/usage/xconnect-console-build-profile.md) |
| **Accounts `120d9c53`** | 已有 GitHub/Google 适配、Google ID Token 校验、PostgreSQL 实现和 OTLP 追踪。身份回调与绑定契约按实际用户链路继续验收。[源码基线](https://github.com/shipyard-kit/accounts/tree/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1) |
| **2026-12-04 · 边缘路由核查** | 当时 XConnect 经 Traefik 直达共享 Portal，主站首页命中 Pages。Fluxgate 直测 XConnect 的 `/` 返回 `404`，`/products/xconnect` 命中 Pages。Traefik 指标已启用，应用追踪未启用。该记录说明首页改写与回退需要各自的运行证据。[当期核查](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md#2026-12-04-线上复核) |
| **2026-12-05 · 分发与 Portal 发布** | 当期 XConnect 1.1.3 构建完成并同步双镜像，Distribution 更新区域目录后，经 GitOps 和 Flagger 发布 Portal，公网下载页显示该构建。这是一次链路验收记录。当前版本应以在线目录为准。[客户端流水线](https://github.com/ai-workspace-xstream/xconnect-app/actions/runs/47499204959) · [目录刷新](https://github.com/ai-workspace-lab/distribution/actions/runs/47502209642) · [GitOps #1089](https://github.com/ai-workspace-infra/gitops/pull/1089) |
| **2026-12-22 ~ 2026-12-23 · 内容静态化、许可证基线、APISIX 移除与单写者收敛** | `content-service` 精简为纯静态页 + CF Worker/Pages 交付并下线 `web-saas-content`（[knowledge#500](https://github.com/shipyard-kit/knowledge/pull/500)、[content-service#59](https://github.com/shipyard-kit/content-service/pull/59)、[#60](https://github.com/shipyard-kit/content-service/pull/60)、[#61](https://github.com/shipyard-kit/content-service/pull/61)、[gitops#1264](https://github.com/shipyard-platform/gitops/pull/1264)、[#1265](https://github.com/shipyard-platform/gitops/pull/1265)、[#1266](https://github.com/shipyard-platform/gitops/pull/1266)）；原计划归档 `frontend-router`（后恢复为活跃 CF Worker 边缘路由器，2026-12-25 复核 `isArchived: false`，[#1](https://github.com/shipyard-kit/frontend-router/pull/1)）；14/14 活跃仓库补齐根 `LICENSE`（Apache-2.0；`ebooks` 保留双协议）+ `LICENSE-MITNC-1.0` + `weekly-static-audit.yml`（[postgresql#16](https://github.com/shipyard-kit/postgresql/pull/16)、[distribution#7](https://github.com/shipyard-kit/distribution/pull/7)、[billing-service#72](https://github.com/shipyard-kit/billing-service/pull/72)、[marketing-email-service#7](https://github.com/shipyard-kit/marketing-email-service/pull/7)、[portal-public-config#3](https://github.com/shipyard-kit/portal-public-config/pull/3)、[edge-gateway#31](https://github.com/shipyard-kit/edge-gateway/pull/31)、[ebooks#18](https://github.com/shipyard-kit/ebooks/pull/18)、[scoop-bucket#1](https://github.com/shipyard-kit/scoop-bucket/pull/1)、[homebrew-tap#1](https://github.com/shipyard-kit/homebrew-tap/pull/1)、[.github#69](https://github.com/shipyard-kit/.github/pull/69)、[content-service#62](https://github.com/shipyard-kit/content-service/pull/62)、[accounts#411](https://github.com/shipyard-kit/accounts/pull/411)、[portal#661](https://github.com/shipyard-kit/portal/pull/661)）；彻底移除 APISIX 契约字段（[accounts#413](https://github.com/shipyard-kit/accounts/pull/413)、[portal#663](https://github.com/shipyard-kit/portal/pull/663)）；移除遗留 Overlay HTTP 路由并落地 Task-Session 门控与单写者边界文档（[accounts#414](https://github.com/shipyard-kit/accounts/pull/414)）。 |
| **2026-12-23 · Core API v1 收敛规划与全量盘点基线** | 以 8 仓真实 `origin/main`（`knowledge` `27f83d60`、`portal` `e6b61a33`、`accounts` `247736c8`、`billing-service` `33c98e54`、`content-service` `ce0b490d`、`frontend-router` `0501491a`、`observability` `a69c1024`、`gitops` `78075834`）为依据，固化 Core API v1 四组契约、三层隔离、P0–P2 演进与动态盘点方案。[全量动态盘点清单](core-api-v1-surface-inventory.zh.md) |
| **2026-12-23 ~ 2026-12-24 · Core API v1 P0–P2、PG 18.7 蓝绿切换与统一 3 天/5GB 试用上线** | 依次发布组织快照 `v2026.12.23-core-v1-p0`、`v2026.12.23-core-r1` 与双语 `v2026.12.24-core-r2`；合入 `accounts#417–#426`（OpenAPI 3.1.0、Go/TS 类型生成、SQL 基线冻结、`internal/overlay` 净删 `8,042` 行并使 `deadcode_funcs` 从 `202` 降至 `66`、30s 读缓存、3 天/5GB 试用）、`billing-service#76–#80`、`portal#670–#678`、`content-service#66`、`postgresql#17–#19`、`gitops#1277–#1295`、`xconnect-app#412/#413`（`v1.2.1-45`）；完成 `prod-k3s-v6` PG 17.12 → PG 18.7 蓝绿切换（134s 无错恢复、14/14 表行数一致）。 |
| **2026-12-25 · `v2026.12.25` 组织快照、Surface Manifest、PG CoreV1/RLS 落地与 Cloud Run Mode A 卸载体系** | 发布 [`v2026.12.25`](https://github.com/shipyard-kit/.github/releases/tag/v2026.12.25) 并合入 [`.github#78`](https://github.com/shipyard-kit/.github/pull/78)、[`#79`](https://github.com/shipyard-kit/.github/pull/79)、[`#80`](https://github.com/shipyard-kit/.github/pull/80)、[`portal#679`](https://github.com/shipyard-kit/portal/pull/679)（声明式 `surface-manifests.ts`）、[`billing-service#81`](https://github.com/shipyard-kit/billing-service/pull/81)、[`#82`](https://github.com/shipyard-kit/billing-service/pull/82)、[`#83`](https://github.com/shipyard-kit/billing-service/pull/83)、[`accounts#427`](https://github.com/shipyard-kit/accounts/pull/427)、[`#428`](https://github.com/shipyard-kit/accounts/pull/428)、[`distribution#10`](https://github.com/shipyard-kit/distribution/pull/10)、[`knowledge#512`](https://github.com/shipyard-kit/knowledge/pull/512)、[`gitops#1300`](https://github.com/shipyard-platform/gitops/pull/1300) 与 [`playbooks#1116`](https://github.com/shipyard-platform/playbooks/pull/1116)。`prod-k3s-v6` 实测：`core_v1_*` 4 表/8 索引已建、`schema_migrations = 2026122501`（`dirty=f`）、12/12 线上蓝图表达成 `rls=t, force_rls=f, policy_count=2`、两张大表 `ANALYZE` 完成且 `blocked_locks=0`、4/4 Flagger Canary 均为 `Succeeded`。 |
| **2026-12-25（晚间闭环）· 弹性灰度实机验收、观测云零硬编码旁路与 CoreV1 / 遗留路由收敛** | 合入 [`billing-service#84`](https://github.com/shipyard-kit/billing-service/pull/84)（原生 `BILLING_INGEST_MODE=disabled` 与移除 `:latest`）、[`.github#84`](https://github.com/shipyard-kit/.github/pull/84)、[`#85`](https://github.com/shipyard-kit/.github/pull/85)（默认 `cleanup_after_probe: true`、`verify_canary_cleanup.py`、对齐 `xworktech-canary` 与 `/healthz` + `?sslmode=disable` 避坑）、[`portal#684`](https://github.com/shipyard-kit/portal/pull/684)（零硬编码 Guance RUM + `@cloudcare/gfeature-web` / OFREP 旁路层，默认关闭零请求）、[`distribution#11`](https://github.com/shipyard-kit/distribution/pull/11)、[`gitops#1305`](https://github.com/shipyard-platform/gitops/pull/1305)、[`#1306`](https://github.com/shipyard-platform/gitops/pull/1306)、[`#1307`](https://github.com/shipyard-platform/gitops/pull/1307)、[`knowledge#516`](https://github.com/shipyard-kit/knowledge/pull/516)、[`#517`](https://github.com/shipyard-kit/knowledge/pull/517) 及 [`xworkspace-core-skills#90`](https://github.com/shipyard-products/xworkspace-core-skills/pull/90)。完成 GCP `astral3100-org`（`556846462145`）/ `xworktech-canary`（`799190557803`）WIF 与 AR `serverless` 实机配置（`haitaopan@xworktech.com` 仅 `roles/viewer`），跑通 `canary-billing-a3870b1b` 部署 → `/api/ping` 200 → 立即销毁 `VERIFIED_ABSENT` 全链路；随后通过 Swarm A+B 收口 [`gitops#1310`](https://github.com/shipyard-platform/gitops/pull/1310)（`prod-k3s-v6` 线上 `web-saas-billing` 开启 `CORE_V1_POSTGRES_ENABLED: "true"`，Canary `Succeeded` / `weight=0` / `replicas=0`，`/readyz` 与 `/api/ping` 全 `200`）与 [`accounts#429`](https://github.com/shipyard-kit/accounts/pull/429)（补齐 10 条 legacy agent-server 门控路由 404 测试、`ACCOUNTS_ENABLE_LEGACY_AGENT_SERVER_ROUTES=false` 启动兼容测试及依赖图文档，CI 9/9 全绿）。 |
