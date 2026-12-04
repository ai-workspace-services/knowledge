---
title: Portal 与 Accounts 渐进模块化规划
description: 以 XConnect 为首个产品 Profile，规划入口、网关、APM、内容与下载、身份和数据模块的渐进演进。
slug: portal-accounts-modularization-plan
lang: zh
date: 2026-12-04
status: review-draft
category: reference
tags: [portal, accounts, content-service, xconnect, fluxgate, opentelemetry]
---

# Portal 与 Accounts 渐进模块化规划

**状态（2026-12-04）** · 设计草案。以 XConnect 为首个产品 Profile，按现有实现抽取契约，在 SIT 逐项验证。

`console.svc.plus` 是平台主站，继续提供产品聚合和管理入口。`xconnect.svc.plus` 聚焦产品首页、用户中心、订阅三页，移动端优先，桌面端沿用现有布局。未来的产品可复用同一结构，独立域名与部署 Profile，共用 Accounts、Billing 等后台能力。

参考 DeepSeek Harness 的 Profile、稳定标识和可替换组件：先由配置组合仓库内已有实现，接口以真实调用为准。Portal 负责 UI、路由、内容呈现及必要的 BFF 代理，Accounts 持有身份和会话，Billing 持有计费业务。GitOps 声明环境拓扑和非敏感配置，IaC 执行资源对账，凭据由 Vault／ESO 交付。各能力可独立验证和回退。[DeepSeek Harness 架构](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md)

## 模块怎么拆

| 能力 | 扩展边界 | 第一阶段 |
| --- | --- | --- |
| **前端** | 模块声明页面、导航、访问规则、BFF 依赖和静态资源。部署 Profile 选择需要打包的入口。 | 复用 `DashboardExtension`、现有构建路由清单和 `feature_flags.yaml`，输出 `Profile → 模块 → 页面 / BFF / 资源` 清单。分别验收菜单隐藏、路由不可达和构建产物裁剪。 |
| **DNS** | GitOps 声明域名、记录类型、目标和 TTL，IaC Provider 执行并对账。 | 盘点现有记录的声明、执行方和回退目标。核对解析和旧目标可用性，第二家 Provider 按实际需求接入。 |
| **TLS** | 签发、凭据投递、证书消费独立管理。Vault／ESO 交付证书材料，Traefik 消费 TLS Secret。 | 对齐 Host、SAN、Secret 归属、续期与轮换验收。Portal、Accounts 通过各自服务入口调用。 |
| **代理入口** | 公网入口持有 Host、路径、TLS 终止点和源站回退关系。代理按部署形态实现该契约。 | K3s 用现有 Traefik。独立 VPS 的 HTTPS/L7 可选 Caddy，TCP/L4、TLS 透传或区域接入可选 HAProxy。 |
| **混合网关 / 轻量 Service Mesh Gateway** | **Fluxgate 留在 VPS 承载**。对外提供上游匹配、健康检查、超时、请求预算与回退。将来在独立的东西向部署配置里逐步加入服务身份和策略。 | 使用隔离 Host 验证公开请求的 Pages、按需 SSR Worker 和 VPS 回退。线上 XConnect 当前走 Traefik → Portal。 |
| **APM SDK** | 统一 W3C Trace Context 和 OpenTelemetry SDK／OTLP。其他 SDK 通过构建参数选装，运行期开关控制已编入的采集器和采样。 | 先在 SIT 串通 Traefik → Portal → Accounts 的只读追踪，再覆盖 Fluxgate 分流和回退。 |
| **内容系统** | Knowledge 管理内容源、语言和版本。Content Service 同步、索引、渲染和提供读取接口，Portal 负责呈现与服务端接入。 | 复用 Git 快照、内容 hash、ETag 和上一版快照回退。先用一份 XConnect 攻略或安装说明验证发布、读取、缓存失效和回退。 |
| **下载分发** | 客户端 CI 产出安装包与 Release 版本矩阵。GitOps 声明镜像和商店渠道，Portal 汇总并渲染。 | 以 `/download?product=xconnect` 验证矩阵、双镜像和 TestFlight 链接，沿用现有页面布局。 |
| **缓存** | 公开 CDN 缓存、应用读取缓存、身份状态分别管理。 | Pages 承载匿名公开内容和同版资源，账户、订阅及账单走私有路径。应用层先试点一个可重建读缓存，验证键、TTL、失效、重建和降级。需要跨副本一致性时再接 Redis。 |
| **队列** | 按任务定义入队、领取、租约、重试、确认、幂等和积压指标。 | 先封装邮件数据库租约并复用当前实现。任务会话沿用 PostgreSQL 领取，Billing 的 PGMQ 路径单独明确事务与交付语义。 |
| **AUTH** | Accounts 管理账户绑定、会话、MFA、封禁和审计。Portal 获取可用登录方式与会话结果。 | 收敛登录与注册发现入口，保留已有账户 ID、订阅和权限。新增外部登录仍使用 Accounts 的绑定和会话规则。 |
| **OAuth / OIDC** | Accounts 作为登录客户端，通过适配器接入 GitHub OAuth、Google OIDC 和其他 issuer。对外提供标准 OIDC 签发是独立能力。 | 收敛现有 `OAuthProvider`，向 Portal 提供登录方式。现有 JWKS 继续用于令牌验证，对外 OIDC 签发等真实调用方出现后再评估。 |
| **DB** | 应用用例依赖小型仓储接口和显式事务边界，每个服务声明支持的存储能力。 | PostgreSQL 继续承载生产账户和账务。SQLite 先面向本地及单机轻量模块。Accounts 主存储工厂目前提供内存与 PostgreSQL，SQLite 当前用于内存模式下的管理库及测试。 |

### 前端 Profile 与服务端组合

- Portal 保留通用构建；XConnect 构建以 `feature_flags.yaml` 的 allowlist 生成专用产物，源码保持完整。三页以外保留其依赖的登录、验证、订阅与支付回跳能力及静态资源。用户入口、BFF handler 和资源按产物验证，菜单下架、服务端拒绝访问、产物裁剪各有自己的验收。
- 账户和账务写入继续走原有 API 与应用用例。先以邮件任务验证队列接口，账单事件按现有事务语义核对生产者、消费幂等与对账。数据库试点定义 schema、迁移、恢复、并发与单写者边界，SQLite 仅开放已通过验收的模块。系统管理、业务读写和审计使用独立身份，业务渐进 rootless，审计由权限强制只读。
- 身份适配器输出统一的 provider 身份，再交 Accounts 处理绑定与会话。OIDC 身份键以 `issuer + sub` 为准，GitHub 使用稳定的上游用户 ID。应用测试覆盖老账号、多个登录方式、MFA、禁用账户和回跳，保留服务端的权限判定。

## DNS、TLS 与代理入口

每个域名用一个版本化配置描述 DNS 记录及目标、入口实现、TLS 终止和证书引用、Host/Path 规则、应用服务与回退目的地。支持 TLS 透传的 Profile 明确由哪个下游终止 TLS，以及该下游是否能执行 HTTP 路由。Traefik、Caddy、HAProxy 可复用这些共有字段，专有功能通过各自适配器表达。每条路由有一个明确的负责人，配置检查覆盖重复 Host/Path、优先级、TLS 终止归属和源站回退可达性。

DNS 验收看权威解析、TTL 和客户端解析；证书验收看 SNI、SAN、证书链和轮换期间的可用性；路由验收看公网与直连代理返回的 Host、路径改写及目标服务。独立 VPS Profile 可按实际流量选择 Caddy 或 HAProxy，回退点写在各 Profile 中。

## VPS Fluxgate 混合网关与轻量 Mesh 演进

```text
浏览器 → xconnect.svc.plus → VPS Traefik
  ├─ 当前生产全部路径 → 全功能 web-saas-console → Accounts / Billing
  └─ 可选的公开路径分流（先在 SIT 验证）
       VPS Fluxgate → Pages（静态）或 public SSR Worker（按需）
                    → 云端上游失败时回到 web-saas-console
       Traefik → Fluxgate 不可用或约定错误时直达 web-saas-console
```

- 公开分流要求明确的 Host/Path allowlist，且限于可安全重放的 `GET/HEAD`。静态 HTML 和配套资源同版交付。认证、用户中心、订阅、账单、支付回跳及业务 API 直达 VPS Portal。Pages 可直接作为 Fluxgate 上游，`frontend-router` 保留为其他部署形态的可选组件。
- XConnect 首页先把 `/` 改写为 `/products/xconnect`，Fluxgate 与本地回退沿用相同 Host 和目标路径。SIT 覆盖 Pages 或 Worker 超时、限额和错误响应，另测 Fluxgate 自身不可用与首页规则返回 `404`。`404` 回退限于已知存在的首页，保留普通路径的真实 `404`。预算耗尽时转本地，响应已经开始发送时结束当次请求，避免重复输出。
- Mesh 从一个东西向服务试点开始。Fluxgate 继续运行在 VPS，先验证内部服务发现、健康路由和流量观测，再引入工作负载身份、mTLS 与最小访问策略。分别测峰均 CPU、内存、p95/p99 延迟和上游不可用时的行为，按单机容量与延迟预算决定是否增加接入面。

## APM SDK 与构建选择

| 层 | 约定 |
| --- | --- |
| **应用** | Portal 的 Node 服务端、Accounts、Content Service 和 Fluxgate 各用其运行时适配器，以 OpenTelemetry 为首选。Content Service 已有 `no_apm` 构建标签，可复用其构建隔离方式。Cloudflare 运行形态独立验证 SDK 兼容性、包体和导出方式。 |
| **构建** | 每个产物选择 `otel`、显式可选的其他适配器（如 `ddtrace`），或 `none`。构建清单记录编入的适配器和依赖，其他 SDK 仅在选择对应参数时进入产物。以上为契约取值，实际参数名随各仓实现落定。 |
| **运行** | 运行时配置控制采集开关、OTLP 端点和采样。入口规范化 `traceparent`，下游保留 trace ID。记录稳定的路由模板、上游、回退原因和版本，过滤 Cookie、令牌、支付载荷及用户标识。 |
| **导出** | 使用异步、有界队列和导出超时。SIT 验证采集器中断、拥塞及停用时的业务可用性。可先复用具备 OTLP 接收能力的采集器，按环境选择实际后端。 |

首个验收样本用同一个 trace ID 在工具中看到入口、Portal 和 Accounts 三段，可对照请求日志。第二个样本记录 Pages 命中和强制回退两个场景。每一段记录采样率、可见 spans 和 CPU／内存变化，按单 VPS 的容量余量调整后再考虑生产启用。[W3C Trace Context](https://www.w3.org/TR/trace-context/) · [OpenTelemetry Trace SDK](https://opentelemetry.io/docs/specs/otel/trace/sdk/) · [OTLP](https://opentelemetry.io/docs/specs/otlp/)

## 内容系统与 XConnect 下载分发

| 维护内容 | 负责仓库与入口 |
| --- | --- |
| 产品文案、攻略、版本说明文档 | **Knowledge** 保存源文件与导航。内容变更走知识库发布流程。[Knowledge](https://github.com/ai-workspace-services/knowledge) |
| 文档与博客的索引、渲染、搜索和内容 API | **Content Service** 从 Git 加载快照，提供 `/docs`、`/blogs` 和服务端 API。Portal 的 `docsServiceClient.ts` 消费这些接口。[Content Service 路由](https://github.com/ai-workspace-services/content-service/blob/4e6b60060f07632aa269023eb4871d0df90171ef/internal/http/routes.go) · [Portal 内容客户端](https://github.com/ai-workspace-services/portal/blob/eec9b4558978e15fb612405ba62c257a27d06bdc/src/lib/docsServiceClient.ts) |
| 下载页 UI、平台展示与安装链接 | **Portal** 的 `src/app/download/page.tsx` 识别 `product=xconnect`，映射为 `xconnect-app`，由 `XConnectDownloads.tsx` 渲染商店入口和下载表格。页面汇总 Release 矩阵、GitHub Releases 和通用制品目录。这条下载路径由 Portal 处理。[入口页面](https://github.com/ai-workspace-services/portal/blob/eec9b4558978e15fb612405ba62c257a27d06bdc/src/app/download/page.tsx) · [XConnect 下载组件](https://github.com/ai-workspace-services/portal/blob/eec9b4558978e15fb612405ba62c257a27d06bdc/src/components/download/XConnectDownloads.tsx) |
| 安装包、版本、架构和 SHA-256 | **xconnect-app** 的 `build-and-release.yml` 发布安装包，生成 `release-matrix.json`，同步到全球 R2 镜像 `dl.svc.plus` 和中国大陆 OSS 镜像 `cn-dl.svc.plus`。GitHub Releases 是另一个下载来源。[客户端发布工作流](https://github.com/ai-workspace-xstream/xconnect-app/blob/465a25efb1fa0a592d5ec9110ac5b978691baf66/.github/workflows/build-and-release.yml) |
| 镜像地址、矩阵路径、商店状态与 TestFlight URL | **GitOps** 的 `download-channels-configmap.yaml` 下发渠道配置，生产 HelmRelease 将 ConfigMap 注入 Portal 的 `DOWNLOAD_CHANNELS_CONFIG_JSON`。修改 TestFlight URL 或发布状态从这里入手。[生产下载渠道声明](https://github.com/ai-workspace-infra/gitops/blob/d854b2c8e3dfdf9135f015810a2e043b971cae7e/services/prod-k3s-v6/web-saas-prod/download-channels-configmap.yaml) |

2026-12-04 实测下载页返回 `200`，HTML 包含全球镜像安装包、XConnect App 的 GitHub Release 和 Apple TestFlight 链接。两区镜像的矩阵均以 GET 返回 `200`，`latest` 同为 `latest-45952421230-ccf91a1`。全球镜像对页面所列 APK 的单字节 Range 请求返回 `206`。生产渠道将 Apple 标为 `testflight`，配置文案为「iPhone · iPad · Mac · 公测版本」。完整下载、校验及安装仍是独立验收项。[XConnect 下载页](https://xconnect.svc.plus/download?product=xconnect) · [Apple TestFlight](https://testflight.apple.com/join/5gPuRsBr)

首期把内容和下载作为两个可独立接入的能力。文档用内容提交与 hash 确认版本，下载用发布 tag、架构、受众和校验值确认版本。通用 Portal 继续承接下载页，专用三页 Profile 可链接到该入口。双镜像验收覆盖矩阵与包同版本、区域切换、镜像故障回退、校验值匹配及商店状态展示。APT、RPM 等包仓库的聚合与索引归到独立的 Distribution 能力。[客户端双镜像与分发方案](client-distribution/README.md)

## 推进顺序与退出条件

| 阶段 | 最小交付 | 推进条件 |
| --- | --- | --- |
| **一、基线与首个切片** | 生成 Portal Profile 清单，核对实际入口、证书、路由和存储归属。以 XConnect 三页、下载目录和邮件队列作为首个切片。 | 两种 Portal 产物通过路由与依赖校验，三页完成移动和桌面验收，下载目录可追溯到矩阵和渠道配置，邮件领取与重试在租约超时后保持幂等。 |
| **二、SIT 网关与 APM** | 用独立 Host 接入 VPS Fluxgate，采集两条代表性请求，验证两层回退和本地直达。 | Pages/Worker 故障和 Fluxgate 故障均能回 VPS Portal；真实 `404` 保留；登录、账户、账单始终由自托管链路处理；trace 可关联且资源开销符合预算。 |
| **三、按需求增加适配器** | 单独评估第二个 DNS Provider、Caddy/HAProxy 部署、共享缓存、新身份 Provider、SQLite 单机模块及东西向网关。 | 每个适配器有独立的契约测试、回退路径、版本和性能证据。涉及生产写者变更时，先完成数据一致性与恢复验收。 |

陈旧函数和模块单独收敛。综合 TypeScript 静态依赖、Go 编译与死代码分析、Next.js 文件路由、构建脚本、GitOps 引用和可获得的运行证据，记录文件、入口、适用 Profile 和置信度。动态路由、反射、构建标签、回调及历史数据迁移需要核对真实消费者。已确认无消费者的项独立提交删除，产品构建裁剪继续通过配置完成。

## 基线与参考

- **2026-12-04 生产核查** · GitOps `d854b2c8`。XConnect 直达共享 Portal，Fluxgate 直测 `/` 返回 `404`、`/products/xconnect` 返回 `200` 并命中 Pages，主站首页实测命中 `cf_pages`。Traefik 的 Prometheus 指标已启用，Fluxgate、Portal、Accounts、Billing 的追踪关闭，DataKit 无就绪采集端点。云端及网关故障回退留待隔离环境实测。[XConnect 混合调度白皮书](xconnect-vps-cloudflare-hybrid-whitepaper.zh.md)
- **Portal 源码基线** · [构建与运行配置](https://github.com/ai-workspace-services/portal/blob/eec9b4558978e15fb612405ba62c257a27d06bdc/config/feature_flags.yaml) · [DashboardExtension 契约](https://github.com/ai-workspace-services/portal/blob/eec9b4558978e15fb612405ba62c257a27d06bdc/src/modules/extensions/types.ts)
- **Accounts 源码基线** · [OAuthProvider](https://github.com/ai-workspace-services/accounts/blob/aa802974184480fe4a3c57fac9d7fe15608547b0/internal/auth/oauth.go) · [主存储工厂](https://github.com/ai-workspace-services/accounts/blob/aa802974184480fe4a3c57fac9d7fe15608547b0/internal/store/postgres.go) · [任务会话 PostgreSQL 实现](https://github.com/ai-workspace-services/accounts/blob/aa802974184480fe4a3c57fac9d7fe15608547b0/internal/tasksession/postgres_store.go) · [Billing 事件 PGMQ 实现](https://github.com/ai-workspace-services/accounts/blob/aa802974184480fe4a3c57fac9d7fe15608547b0/internal/store/billing_postgres.go)
