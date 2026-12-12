---
title: Portal 与 Accounts 渐进模块化架构白皮书
description: 以 XConnect 为首个产品 Profile，说明 Rust 代理、Next.js、Go 与 PostgreSQL 如何组成轻量 SaaS，以及容器化、混合部署和渐进演进方式。
slug: portal-accounts-modularization-plan
lang: zh
date: 2026-12-04
updated: 2026-12-12
status: review-draft
category: reference
tags: [portal, accounts, billing, content-service, distribution, xconnect, fluxgate, opentelemetry]
---

# Portal 与 Accounts 渐进模块化架构白皮书

**2026-12-12 · 目标架构与演进计划。**

用一套共享服务支撑多个独立产品站和多端 App。每个产品可有自己的域名、品牌、页面和下载渠道，共用账户、权限、计费、内容与交付能力。`console.svc.plus` 负责平台聚合和管理，`xconnect.svc.plus` 是首个产品站，聚焦产品首页、用户中心和订阅。手机端优先，桌面端沿用现有布局。第二个产品用来检验主要接入工作能否通过选择模块、编写少量产品代码和声明域名完成。

## 目标架构

```mermaid
flowchart TB
    Console["console.svc.plus · 平台聚合与管理"]
    XConnect["xconnect.svc.plus · 产品站"]
    Future["future-product.svc.plus · 后续产品示例"]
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
    API --> Product["产品服务 · XConnect / AI Workspace / 后续产品"]
    Knowledge["Knowledge · 内容源"] --> Content
    Release["客户端发布 CI · 签名制品与发布矩阵"] --> Dist
```

PostgreSQL、受限范围内的 SQLite、缓存、队列、OAuth/OIDC 和 OpenTelemetry 为相应服务提供基础能力。GitOps 声明目标环境与版本，IaC 执行 DNS 等资源的对账，Vault 和 External Secrets Operator（ESO）按部署边界交付凭据与证书。图中服务关系代表目标契约，具体能力的落地状态以末尾的源码和部署证据为准。

## 现代 SaaS 核心技术栈

![Portal 与 Accounts 目标架构分层图：产品域名、边缘接入与两级回退、共享 API 和服务、内容与交付底座](assets/portal-accounts/target-architecture-layered.png)

以 Rust 代理、Next.js 前端、Go API Server 和 PostgreSQL 组成最小可部署服务。单个产品站可复用这四层，同时按需接入 Billing、Content Service、Distribution 或产品 API。服务边界由业务数据归属、授权和部署需求决定。新功能先落到现有服务内的模块，出现独立扩缩容、故障隔离或交付节奏的需求时再拆成微服务。

| 层 | 核心技术与职责 | 深入阅读 |
| --- | --- | --- |
| **代理与网关** | **Rust + Pingora（Fluxgate）** 负责 VPS 侧的请求路由、受控分流、上游失败回退和遥测。K3s 的 Traefik 继续承担外部入口与 TLS 终止，Caddy 和 HAProxy 可用于其他部署形态。 | [Fluxgate 源码](https://github.com/ai-workspace-xstream/fluxgate) · [XConnect 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md) |
| **前端与 BFF** | **Next.js / Node.js / TypeScript（Portal）** 提供产品 UI、服务端渲染、路由与浏览器同源 BFF。静态页可单独构建发布，浏览器通过 BFF 获取账户数据，原生 App 消费版本化 API。 | [前端拆分部署](../01-console/zh/deployment/frontend-split.md) · [Next.js 自托管](https://nextjs.org/docs/app/guides/self-hosting) |
| **后端 API** | **Go API Server** 承担服务端授权和业务用例。Accounts 的 Gin API 处理账户与会话，计费、内容和产品服务按各自契约交付。同步业务通过版本化 HTTP API 协作，邮件和账单事件按语义走异步任务。 | [Accounts 架构总览](../02-accounts/architecture/overview.md) · [租户订阅与计费](../02-accounts/architecture/tenant-subscription-billing.md) |
| **权威数据** | **PostgreSQL** 持有账户和账务等持久化状态。轻量部署可共享 PostgreSQL 实例，各服务使用独立数据库或 schema 与受限角色，容量、连接与恢复按实例统筹。缓存和队列的职责按业务语义演进。 | [PostgreSQL 架构](../04-postgresql/architecture/overview.md) · [PostgreSQL 官方文档](https://www.postgresql.org/docs/current/) |
| **容器与交付** | 应用以不可变 OCI 镜像交付，K3s 上用 Helm、Flux 和 Flagger 管理声明、同步和渐进发布。OpenTelemetry 把入口与 API 的请求证据关联到发布版本。 | [K3s 特性环境与渐进发布](feature-environments-traffic-lanes-k3s-whitepaper.zh.md) · [平台交付文档](platform-delivery/README.md) · [K3s 核心业务监控](k3s-core-observability-whitepaper.zh.md) |

### 云原生、容器化与混合部署

| 部署形态 | 运行方式 | 验收重点 |
| --- | --- | --- |
| **本地或单机开发** | 用本地进程或容器启动 Portal、Go API 与 PostgreSQL，按需启用已验证的适配器。 | 真实页面、API 契约和数据库迁移可以独立验证。 |
| **VPS / K3s 自托管** | Traefik 接入，VPS 常驻全功能 Portal，Go 服务与 PostgreSQL 走私有连接。镜像按 digest 固定，Helm 声明端口、探针、资源和依赖，状态数据放在持久化存储。 | 检查容器就绪、优雅退出、数据库恢复和灰度回退。单机承载仍有主机故障边界。 |
| **VPS + 云边缘混合** | 公开无状态流量可按路径经 VPS Fluxgate 导向 Pages 或按需 SSR Worker。账户、订阅、支付和业务 API 继续走自托管，公开请求由全功能 Portal 提供本地回退。 | 页面与资源同版、两级回退和写入路径分别验收，云端部分可独立停用。 |

这三种部署形态共用产品 Profile 和应用契约。环境配置选择入口、服务地址、凭据引用和运行组件。日常交付先证明镜像和 API 兼容，再看 Flux、Flagger 和核心流量指标，最后验证登录、订阅或下载等用户路径。数据迁移另有兼容窗口、备份恢复和单写者验证。[Web SaaS K3s 验收参考](kubernetes-uat-gitops-web-saas-k3s-v5-acceptance.zh.md) · [XConnect 版本分发](client-distribution/README.md)

## 组合模型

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

## XConnect Profile 示例

以下配置用于表达产品和环境的契约。具体字段与加载器在首期验证中确定。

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
- 保留通用 Portal build 和已存在的 XConnect 专用 build 选项。现有 `feature_flags.yaml` 内的 allowlist 裁剪路由入口与公开资源，运行时路径开关由 `feature-toggles.json` 负责。共享组件的传递依赖仍可能进入产物。分别验收菜单、直接访问、服务端授权和实际构建产物。[Portal 功能和构建清单](https://github.com/ai-workspace-services/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/config/feature_flags.yaml) · [专用构建说明](https://github.com/ai-workspace-services/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/docs/usage/xconnect-console-build-profile.md)
- 为每条交互记录入口、目标、所属模块与部署形态。用通用和专用镜像分别点通下载、GitHub/Google 登录和支付回跳。未启用的页面按路由策略处理，资源/API 权限由服务端判定。

## 账户、登录方式与产品权益

内部 `account_id` 随账号保持稳定。OIDC 身份使用发行者 `issuer` 与 `sub`，GitHub 使用来源与稳定的用户 ID。邮箱用于联系和验证，已有账户关联走已认证的绑定或显式迁移。Accounts 维护会话和身份生命周期，产品服务根据用户、租户、产品与权限范围执行授权。

先用现有 `OAuthProvider` 作为适配入口。登录事务约束短时且一次性消费的 state、发起会话绑定、PKCE 和回跳地址。OIDC 回调校验 ID Token 签名、issuer、audience、时效，以及发送的 nonce。按目标平台验证浏览器和 App 登录、重复回调、旧账户绑定、MFA、禁用和已有权益。若需要 Accounts 对外提供标准 OIDC，另行验证发现、授权、令牌、客户端注册策略与密钥轮换。[Accounts OAuth 实现](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/auth/oauth.go) · [OAuth 安全实践 RFC 9700](https://www.rfc-editor.org/rfc/rfc9700) · [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html)

## 计费和支付

将支付渠道与业务状态分开。支付渠道适配器处理发起支付、签名事件与查询。Billing 以订单和经确认的支付事件更新订阅及权益，Portal 提供支付入口、回跳和状态查看，产品服务消费可追溯的权益结果。回跳用于恢复页面流程并查询状态，业务确认来自服务端。

Accounts 源码已有套餐、订阅和 Billing 相关路由与存储。先列出现有套餐、价格、订单、续费、退款、订阅、权益和用量的 API、数据存储、写入服务与下游消费者，再逐项确认迁移顺序。每种业务事实在每个阶段只有一个权威写者。切换前核对续费、退款、乱序与重复 webhook、权益补偿和对账，旧账户的套餐、额度、到期日都要可比对。[Accounts 计费 API](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/api/billing_plans.go) · [Billing 服务](https://github.com/ai-workspace-services/billing-service)

## DNS、TLS、代理入口与 Fluxgate

每个域名对应可审查的 GitOps 声明，包含记录与 TTL、入口适配器、证书引用、Host/Path、上游、超时和回退。IaC 对账域名记录。证书签发方管理续期，Vault／ESO 按声明投递，代理加载证书并负责 TLS 终止。采用 TLS 透传时，声明下游终止点和 HTTP 路由归属。按权威解析、客户端解析、SNI/SAN、证书轮换、路由优先级和目标服务逐项验收。K3s 继续用 `traefik-ingress`。独立 VPS 可选 Caddy 承担 HTTPS 与反代，或按需求选 HAProxy 承担 L4、透传与区域接入。

XConnect 的登录、账户、订阅、账单、支付回跳和业务 API 走 **VPS Traefik → 全功能 Portal → 后端**。VPS 常驻一套全功能 `web-saas-console`，同时提供平台服务和本地热备。按 Host 与 Path 明确列出的匿名公开请求可以通过 **VPS Traefik → VPS Fluxgate → Cloudflare Pages** 分担流量。确有公开 SSR 时可选 public Worker。Fluxgate 可直接访问这两个上游，`frontend-router` 继续作为可选部署组件。

公开分流限定可安全重放的 `GET/HEAD`，首页 HTML 与其资源按同一版本校验。XConnect `/` 按现有规则内部改写为 `/products/xconnect`，分流和源站回退都验证 Host 与路径。先让 Fluxgate 加载配置并直测，再启用 Traefik 的公开路径匹配。隔离环境分别验收云上游超时、错误或限额后 Fluxgate 回本地，以及 Fluxgate 不可用时 Traefik 直达 Portal。约定的 `404` 回退仅适用于已确认存在的首页路径，普通不存在的资源保留 `404`。响应开始发送后结束当次失败请求。单 VPS 主机故障需要单独的跨主机恢复方案。[XConnect VPS 与 Cloudflare 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md)

Fluxgate 向轻量 Service Mesh Gateway 演进时，从一条内部服务调用验证服务发现、健康路由和可观测性，再逐项引入工作负载身份、mTLS 和服务访问策略。先确认每项能力在所用实现和版本中可用，再测 CPU、内存、p95/p99 延迟与故障行为。

## 数据库、缓存与队列

| 能力 | 契约与首期验收 |
| --- | --- |
| **PostgreSQL** | 保持现有生产账户与账务写入路径。业务按用例依赖仓储和事务，区分系统管理、应用读写和只读审计身份。涉及 schema 或写者切换时，先验证兼容窗口、迁移、一致性、备份恢复和回退。 |
| **SQLite** | 按模块白名单接入本地或单机持久化。验证并发写入、文件权限、迁移、备份恢复和重启。现有 Accounts 主存储以 PostgreSQL 和内存实现为起点。对生产身份或账务的替代需单独验证。[Accounts 存储实现](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/store/postgres.go) · [SQLite WAL](https://www.sqlite.org/wal.html) |
| **缓存** | 公开内容按产品、语言与版本隔离，缓存采用明确 TTL、失效与降级策略。应用内先试一个可重建的读缓存，命中失败返回权威源。共享缓存按跨副本需求引入。会话等身份状态遵循自己的持久化和撤销策略，账户、订阅与账单响应设置私有缓存策略。 |
| **队列** | 先抽取邮件任务接口并复用数据库租约，验证领取、租约到期重领、幂等、退避、失败可见性和积压。任务会话保持 PostgreSQL 领取路径。Billing 的 PGMQ 等实现独立核对事务与投递，消费者按可重复交付设计，并通过对账恢复遗漏。[任务会话存储](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/tasksession/postgres_store.go) · [Billing 事件存储](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/store/billing_postgres.go) |

## APM、发布与可观测性

入口、网关、Portal 和服务统一传播 W3C Trace Context，以 OpenTelemetry SDK 和 OTLP 为首选。构建产物声明编入的 SDK，可通过编译参数选择其他适配器或关闭 SDK。运行配置独立控制开关、端点和采样。Accounts 已有 OTLP 与 `no_apm` 构建边界，可作为起点。[Accounts OTel 实现](https://github.com/ai-workspace-services/accounts/blob/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1/internal/observability/otel.go) · [W3C Trace Context](https://www.w3.org/TR/trace-context/) · [OTLP](https://opentelemetry.io/docs/specs/otlp/)

SIT 先用一条只读请求串起 Traefik、Portal 和 Accounts，再覆盖 Pages 命中、云上游失败和回退。记录稳定的路由模板、上游、回退原因、服务版本和耗时。遥测使用有界队列与导出超时，剔除 Cookie、凭据和支付载荷，验证采集器中断时服务仍可处理请求。CI 发布可追溯的不可变制品，GitOps 引用其版本，Flux 同步后由 Flagger 渐进放量。分别记录部署状态、健康与核心 API 指标，以及真实业务验收。路由和镜像可用上一版声明恢复，数据变更按各自的恢复方案验收。

## 内容、下载、多端 App 与 AI 能力

| 能力 | 发布和验收 |
| --- | --- |
| **内容** | Knowledge 的提交提供源文档与语言版本。Content Service 以快照和内容摘要提供索引、渲染和读取，Portal 按接口呈现并跟随缓存版本。[Knowledge](https://github.com/ai-workspace-services/knowledge) · [Content Service](https://github.com/ai-workspace-services/content-service) |
| **下载** | XConnect CI 生成签名制品、`release-matrix.json` 与校验值，同步全球 R2 和中国大陆 OSS。Distribution 校验双镜像的版本、平台、包路径与可用性后更新区域目录。Portal 按已发布目录选择矩阵，展示最新构建、已发布的最新 stable 和商店入口。历史版本引导至 GitHub Releases。缺少 stable 条目时页面明确显示不可用。商店状态和渠道链接由 GitOps 下发。[分发工作流](https://github.com/ai-workspace-lab/distribution/blob/main/.github/workflows/xconnect-catalog-refresh.yml) · [下载页](https://xconnect.svc.plus/download?product=xconnect) · [客户端双镜像与分发方案](client-distribution/README.md) |
| **多端 App** | Web、桌面和移动端复用账户、产品与权益 API，运行各自的界面，并按平台提供发布渠道和登录回调。Profile 声明客户端入口及支持的平台。服务端校验调用方、产品与账户权限，旧客户端在版本兼容期内保持可用。 |
| **AI 能力** | AI Workspace、模型和工具入口按 Profile 选装，经产品 API 或相应服务接入。模块声明所需权限、模型或工具能力、限额和审计事件。其服务故障独立降级，账户、支付和下载仍由各自服务承接。 |

## 渐进实施顺序

| 阶段 | 最小交付 | 验收条件 |
| --- | --- | --- |
| **0 · 建立现状清单** | 盘点 Portal、Accounts、Billing、Content Service、Distribution 的入口、数据所有者和部署依赖。 | 固定源码与配置提交，记录实际调用链、运行证据和待核验项。 |
| **1 · XConnect Profile 闭包** | 梳理三页、开始使用、下载、登录、退出和支付回跳，生成 BFF 与资源依赖清单。 | 通用和专用构建通过路由、权限与端到端交互验收。分别检查移动端和桌面端。 |
| **2 · 身份契约收敛** | 统一登录方式发现、回调和绑定，验证 GitHub 与 Google。 | 覆盖旧账户、state/PKCE、重复回调、禁用、MFA 和原有订阅归属。 |
| **3 · 计费、内容与下载** | 明确 Accounts/Billing 数据写者，固定内容与目录契约。 | 套餐、订单、支付回跳、权益和双镜像版本可追溯，验证内容和分发回退。 |
| **4 · 基础设施适配器** | 隔离验证 Traefik + VPS Fluxgate、OTel 链路和邮件队列接口。 | 两层回退、真实 `404`、追踪关联、资源开销和队列幂等均有证据。 |
| **5 · 第二个产品验证** | 组合已有模块，配置独立域名、品牌及客户端入口。 | 主要接入通过 Profile 和 GitOps 完成，根据实际重复使用收敛契约。 |
| **6 · 按需扩展** | 评估 SQLite、第二 DNS Provider、共享缓存、独立插件进程或 Mesh。 | 逐项验证兼容性、性能、故障和回退。涉及数据写者时先完成恢复和一致性验收。 |

死函数和陈旧模块作为各阶段独立的小任务。以当前提交重跑 TypeScript 静态依赖和 Go 可达性扫描，并通过 Next.js 文件路由、动态加载、构建标签、回调、Profile、GitOps 引用和运行证据复核。确认没有消费者后单独清理，能力裁剪继续通过构建配置完成。旧扫描只作为候选索引。

## 实现与历史运行证据

| 证据 | 范围 |
| --- | --- |
| **Portal `9381b831`** | 已有扩展注册表、运行时功能开关与 XConnect 专用构建。三页的完整依赖和第二产品的组合能力仍需验收。[扩展契约](https://github.com/ai-workspace-services/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/src/modules/extensions/types.ts) · [构建 Profile](https://github.com/ai-workspace-services/portal/blob/9381b8312c7bc49a66d3370fe6d01289fe894dee/docs/usage/xconnect-console-build-profile.md) |
| **Accounts `120d9c53`** | 已有 GitHub/Google 适配、Google ID Token 校验、PostgreSQL 实现和 OTLP 追踪。身份回调与绑定契约按实际用户链路继续验收。[源码基线](https://github.com/ai-workspace-services/accounts/tree/120d9c53203b3f45f256758ee3dd9a4f9ddc32c1) |
| **2026-12-04 · 边缘路由核查** | 当时 XConnect 经 Traefik 直达共享 Portal，主站首页命中 Pages。Fluxgate 直测 XConnect 的 `/` 返回 `404`，`/products/xconnect` 命中 Pages。Traefik 指标已启用，应用追踪未启用。该记录说明首页改写与回退需要各自的运行证据。[当期核查](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md#2026-12-04-线上复核) |
| **2026-12-05 · 分发与 Portal 发布** | 当期 XConnect 1.1.3 构建完成并同步双镜像，Distribution 更新区域目录后，经 GitOps 和 Flagger 发布 Portal，公网下载页显示该构建。这是一次链路验收记录。当前版本应以在线目录为准。[客户端流水线](https://github.com/ai-workspace-xstream/xconnect-app/actions/runs/47499204959) · [目录刷新](https://github.com/ai-workspace-lab/distribution/actions/runs/47502209642) · [GitOps #1089](https://github.com/ai-workspace-infra/gitops/pull/1089) |
