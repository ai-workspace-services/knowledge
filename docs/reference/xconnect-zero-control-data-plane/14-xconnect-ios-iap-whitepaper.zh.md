---
title: XConnect iOS 应用内购买与跨渠道订阅权益白皮书
description: 从网站套餐映射到 StoreKit 2、Accounts 事务、双实例并发、Sandbox 和渐进发布。
slug: xconnect-ios-iap-whitepaper
lang: zh
tags: [xconnect, ios, storekit, accounts, postgresql, gitops]
---

# XConnect iOS 应用内购买与跨渠道订阅权益白皮书

**实施与验收计划 · 第 14 篇**　适用于 iOS 主应用 `plus.svc.xconnect`。本文以 1.1.5（27）的审核反馈为起点，记录下一版的代码、配置和验收边界。文中的商品 ID 为拟配置值，实际生效情况以 App Store Connect 和交易回执为准。

## 1. 用户买到了什么

用户可以直接导入自建节点，免注册、免订阅使用。选择托管服务的用户登录 XConnect 后，通过网站 Stripe 或 iOS StoreKit 购买套餐。两条路径都以同一 XConnect 账号的有效权益决定节点和剩余额度。Apple 管理 Apple 续费与退款，网站管理 Stripe 订单。恢复购买只找回既有交易，不能重复发放流量。

Apple 对 1.1.5（27）明确提出 §3.1.1 问题。网站购买的订阅可在 App 内使用，iOS 需要提供对应购买选项。核查范围包括登录后同步的节点、额度、套餐升级以及历史订阅。美国 storefront 外链规则需按发行地区单独处理。[审核指南 §3.1.1 与 §3.1.3(b)](https://developer.apple.com/app-store/review/guidelines/#business)

## 2. 商品与配额基线

[网站商品接口](https://xconnect.svc.plus/api/billing/plans)返回的有效月付目录如下。网站金额以分存储。下表按产品页面标示 GB，服务端以字节计量。客户端价格、币种和周期取 StoreKit 的本地化商品信息。

| 商品 | 网站 planId | 网站月价 | VPS 字节 | 高速字节 | Apple Product ID |
|---|---|---:|---:|---:|---|
| Plus Go | PLUS | ¥20 | 32212254720 | 0 | `plus.svc.xconnect.plusgo.monthly` |
| Plus | PLUS-MONTHLY-2026 | ¥39 | 64424509440 | 0 | `plus.svc.xconnect.plus.monthly` |
| Pro | PRO-MONTHLY-V2 | ¥59 | 64424509440 | 32212254720 | `plus.svc.xconnect.pro.monthly` |

**映射以 planId 为准。** PLUS 对应 Plus Go。Pro 的 60 GB VPS 和 30 GB 高速分别扣减。验收要核查两类流量和可用节点，单看总数无法确认高速权益正确。

- 商务负责人核对 Plus 年付折扣的实际结账周期、历史年付订单和 iOS 可用权益。若存在独立年付权益，补齐映射后再提交。
- CUSTOM-AI-CONSULT-2026 是目录中的单次定制项目。拆分人工咨询与数字节点交付，逐项确认在 iOS 消费的权益及购买方式。
- 同一组建议设 Pro 为最高等级，其次 Plus、Plus Go。升级、降级生效日期以 Apple 交易为准。商品 ID、周期、价格和可售地区由 App Store Connect 负责人复核。

## 3. 购买、恢复与网站同步

~~~mermaid
sequenceDiagram
    participant U as iOS 用户
    participant F as Flutter / StoreKit 2
    participant S as App Store
    participant A as Accounts
    participant P as PostgreSQL
    U->>F: 登录并查看套餐
    F->>A: GET /api/account/apple/catalog
    A-->>F: appAccountToken 与商品映射
    F->>S: 请求本地化商品并购买
    S-->>F: 已验证交易 JWS
    F->>A: POST /api/account/apple/sync
    A->>P: 锁定账号并写入订阅、账务、配额、分组
    P-->>A: 提交成功
    A-->>F: HTTP 200
    F->>S: finish
    F->>A: 刷新用量、访问状态和节点
    S->>A: Notifications V2 续费或退款通知
~~~

| 接口 | 调用方与契约 | 验收重点 |
|---|---|---|
| GET /api/billing/plans | Portal 读取动态目录 | 有效商品与内部主键一致 |
| POST /api/auth/stripe/checkout、GET /api/auth/subscriptions | 网站发起订单、读取订阅 | 已购用户登录即可同步，避免再次付费 |
| GET /api/account/apple/catalog | 登录态返回 appAccountToken 和 products 列表 | 账号切换后刷新，缺少商品时可重试 |
| POST /api/account/apple/sync | 登录态提交 signedTransactionInfo | 核对用户归属、签名、环境、商品及周期，成功提交后返回 200 |
| POST /api/billing/apple/notifications | Apple 发送 signedPayload | 验证外层和交易签名，校验应用与环境，重复投递幂等 |
| GET /api/auth/network-access、/api/account/usage/summary、/api/agent-server/v1/nodes | 客户端刷新 | 对照套餐、节点、实际用量及网络访问结果 |

购买取消时保留原权益。待批准时显示等待状态。支付后断网、应用退出或服务端返回失败，保留未完成交易供重试。换机后使用原 Apple 账号与 XConnect 账号执行恢复，读取当前权益及未完成交易。跨账号认领应被拒绝。用户切换账号时检查旧回调不会刷新新账号的权益。

## 4. 服务端不变量与冲突处理

1. 验证 Apple 根证书链（`AppleRootCA-G3` SHA-256 指纹固定）、签名用途、交易签名、Bundle ID、环境、商品与 appAccountToken。`accounts.svc.plus` 生产实例通过 fail-closed 的 `APPLE_IAP_ENVIRONMENT="Production,Sandbox"` 白名单验签（未配置时默认仅 `Production`），配合 `validAppleAppID`（`Production` 强制校验 `6794950499`，`Sandbox` 允许 `0` 或 `6794950499`）以及 `apple:<Environment>:<OriginalTransactionID>` 主键隔离，确保 TestFlight / Apple 审核 Sandbox 交易不会与生产主键冲突，也不会误返回 HTTP 400。
2. 按环境与 originalTransactionId 识别订阅链，transactionId 识别交易。按购买时间区分周期，结合 signedDate 和撤销状态处理重复与乱序。旧周期退款不能覆盖后续有效续订。
3. 使用 Apple 的 purchaseDate 和 expiresDate。月底、闰年和 Sandbox 加速周期均以真实毫秒时间为准。取消自动续订后保留已付有效期，退款和撤销按已验证状态重新计算。
4. **双渠道选档。** 两边有效时按套餐等级择高，同档优先 Stripe。重叠周期分别保留 VPS 和高速桶已用量。高档过期或退款后恢复另一渠道仍有效的档位。网站的财务入账继续沿用原流程，权益阶段在事务锁内重读订阅。
5. 订阅状态与财务收入分开核对。记录 Apple 交易标识、币种、价格单位和退款对账差异。仅凭权益生效不能确认 Apple 结算到账。

## 5. PostgreSQL 跨表事务与多实例验证

目标是在一次数据库事务中获取用户级事务锁、读取最新订阅、计算有效套餐、更新 subscriptions、account_billing_profiles、account_quota_states 和 users，再提交。所有下游读写必须使用同一个事务连接。任何必要步骤失败都向上传递错误并回滚。提交成功后再通知客户端刷新。不同实例共享 PostgreSQL 锁，锁冲突可重试。

| 用例 | 操作 | 通过标准 |
|---|---|---|
| 原子回滚 | 在订阅与账务写入后，让测试库配额触发器抛错 | 四张表前后快照相同，移除故障后可重试 |
| 两实例争用 | A 持锁暂停，B 通过独立连接处理同账号 | B 看不到部分写入，冲突返回可重试错误，A 提交后 B 重放成功 |
| 幂等 | 首购后消耗部分流量，再恢复和重放通知 | 订阅唯一，剩余额度维持消费后数值 |
| 账号隔离 | A 阻塞期间处理另一用户 | 另一用户可独立提交，无跨账号归属 |
| 渠道交错 | 网站续费、Apple 通知、定时过期清理并发 | 以最终有效订阅为准，检查账务、额度和分组一致 |

在 Accounts 仓库使用隔离的临时 PostgreSQL 实例执行。集成测试需要本机 PostgreSQL 工具链。记录测试次数、版本、失败点和重试结果。多连接测试与真实多 Pod 联调分别留证。

~~~sh
go test ./...
go test -tags integration ./api -run '^TestAppleIAPPostgres$' -count=3
go test -tags integration ./api -run 'TestPaidChannel|TestApple' -count=1
go test -race ./api ./internal/store -run Apple
go vet ./...
~~~

## 6. 分工、依赖和交付顺序

| 编号 | 负责人 | 依赖 | 交付与完成条件 |
|---|---|---|---|
| A1 | 产品、账务 | 网站目录 | 冻结三档商品映射，核查年付、定制和双渠道冲突 |
| A2 | App Store Connect 负责人 | A1 | 检查付费协议，创建订阅组及三个自动续订商品，补齐价格、地区、名称、描述、审核截图 |
| B1 | Accounts | A1 | 商品目录、交易验证、通知、恢复、过期回收及数据库事务通过测试 |
| B2 | 账务、QA | B1 | 完成并发、回滚、重放和 Stripe 冲突矩阵，核对实际权益 |
| C1 | Flutter、iOS | A1 | 商品加载、购买、恢复、管理订阅、待批准、失败重试和中英文文案 |
| C2 | 客户端 QA | C1 | 自建免登录、服务地址校验、切换账号和无签名构建通过 |
| D1 | 发布负责人 | B2、C2 | 记录两个 PR、CI、main SHA、镜像摘要与旧版回退引用 |
| D2 | 运维 | D1 | 候选实例健康、鉴权和通知拒绝测试通过，逐步切流并复查生产版本 |
| E1 | iOS QA、Accounts | A2、B2、C2 | 隔离 Sandbox 真机首购、恢复、退款、续订与节点连接验收 |
| E2 | 提审负责人 | D2、E1 | 核对隐私披露、审核账号、商品关联与版本，提交首批订阅及新构建 |

## 7. Sandbox 与审核验收

使用普通测试用户和 Sandbox Apple Account。先核对客户端实际访问的后端及其验证环境。默认账号服务限制与 Sandbox 路由必须同时满足。测试人员记录构建号、环境、商品、交易标识末位、用量前后值、节点类别及断开结果。凭据、交易原文和私钥留在受控系统。

- [ ] 空白安装免登录导入自建配置，连接、访问、断开、重连。
- [ ] 三档分别首购，验证本地化价格、周期、收据归属、节点及流量分桶。
- [ ] 取消、待批准、付款后强退、断网重试、同账号换机恢复及跨账号拒绝。
- [ ] 加速续订、降级、退款、到期和通知乱序。测试漏通知后的恢复及对账。
- [ ] 网站已购用户登录后直接同步。核对跨渠道冲突，避免重复收费。
- [ ] 实测系统 VPN 授权、Safari 访问、DNS、断开后网络恢复。审核专用账号的独立授权无法代替普通付费用户测试。
- [ ] 购买或首次使用前展示 VPN 数据披露。核实日志字段、三天保留策略、托管方处理范围及隐私政策。审核备注说明自建、网站已购和 Apple 购买路径。

## 8. 渐进发布与回退

生产现有链路为 GitOps → Flux → Flagger → Traefik。蓝侧为当前稳定实例，绿侧为候选实例。现有配置采用加权金丝雀，分析间隔 15 秒，每次增加 10%，最高 50%，失败阈值 5。独立蓝绿一次切换需要另一套配置。发布前重新读取集群实际策略。

1. 核对 GitOps 中的 image、IMAGE 和 /api/ping 返回值。保留完整旧镜像引用。候选镜像从 main 构建证据提取，核对提交和不可变摘要。
2. 在候选侧验证 /api/ping、匿名访问目录和同步返回 401、无效通知返回 400。确认现有网站登录和同步正常，再逐步放量。
3. 观察 Flagger 事件、错误率、锁等待、同步失败、重复授予以及 Stripe 用户权益。发现越权、重复发放或错误降级，立即停止晋级并回退。
4. 回退通过 GitOps 恢复旧镜像两处引用，核对 Flux、稳定实例和公网版本。保留已入账交易，按交易链逐项对账，避免回退时清空用户流量。若旧版缺少通知接收能力，恢复后补拉遗漏事件。
5. 生产验收记录应含 GitOps PR、实际镜像、时间、候选与稳定版本、接口返回码及普通用户验证。真实交易验收独立于 HTTP 健康探测。

## 9. 实施与验证记录

| 项目 | 已取得证据 | 尚需验证 |
|---|---|---|
| 客户端 | [PR #392](https://github.com/shipyard-products/xconnect-app/pull/392) 已合并至 `main`（`6241691b0d68199f8b312139153c7bee8f963584`，`2026-12-21T11:49:15Z`）；版本升级 `1.2.0+30`，清理 iOS 额度耗尽提示中的外部网页 URL（§3.1.1），补充注销账号弹窗的 Apple 订阅取消提醒（§5.1.1(v)）；Flutter analyze 零问题、全量 430 通过 / 1 跳过，全平台构建（含重跑后的 `build (ios, arm64)`）与 `verify-release-provenance` 全绿，合并后 `main` 发布工作流 `50794064372` 已触发 | 正式签名包与真机购买 |
| Accounts | [PR #394](https://github.com/shipyard-kit/accounts/pull/394) 已合并至 `main`（`b2abfe81159f00832f9ea1c1e6b6cc2e662ff948`），补齐 fail-closed `APPLE_IAP_ENVIRONMENT="Production,Sandbox"` 白名单验签与主键隔离；`go test ./...`、竞态测试及存储层 vet 通过（既有 `overlay_admin.go:628` 不可达代码未改动） | 修复 `.github/scripts/write-main-image-build.py` 中旧组织名硬编码 |
| 数据库 | PostgreSQL 17.11 临时库，管理、业务和只读审计身份隔离，双业务连接、回滚和重放连续 3 次通过 | 多 Pod 及真实回调并发 |
| 双渠道 | 内存复现网站 Plus 测试额度 100、Apple Pro 测试额度 500，购买后仍为 100；修复后通过 20 个跨渠道集成用例 | 真实交易对账 |
| 容量回收（PR #A） | [gitops#1240](https://github.com/cloud-neutral-infra/gitops/pull/1240)（`cb257c40094764bae0763341c4d79deb2dcca576`）：停用 DataKit、关闭 `DD_TRACE_ENABLED`（保留 `OTEL_SDK_DISABLED: "false"` 指向 `otel-collector:4318`）、`otel-collector` 降为 60s 分钟级采集与 `fsync: false`；`MemAvailable` 由 `542 MiB` 升至 `1,078 MiB` | 后续评估 `zram` 与 OCB 裁剪 `otelcol` |
| 生产发布（PR #B） | [gitops#1241](https://github.com/cloud-neutral-infra/gitops/pull/1241)（`ff52ad767b07a05cc3f921adea3f8aee2ebb4047`，`2026-12-21T11:33:49Z`）晋级不可变镜像 `ghcr.io/shipyard-kit/accounts:sha-b2abfe81159f00832f9ea1c1e6b6cc2e662ff948@sha256:5f8f6e259b6882e27d71626a20e7f0e311762293a0a2010d7e1858b7f94e703f`（回退引用 `sha-aa35757cd768918bf50fad882325375c576b14e1@sha256:ec76a6840267e673c2a82590560c12f96879d94403bc83418ae11d5aa155db71`），Flagger 渐进切流完成 | 真实 Sandbox / Production 首购与通知联调 |

### `prod-k3s-v6` 生产核验记录（2026-12-21 UTC）

- **源站闭环（`127.0.0.1:443` / `accounts-selfhost-prod-v6.svc.plus`，`11:58:27Z`）**：连续 5 次 `GET /api/ping` 均返回 HTTP `200`（`35–49ms`），commit 全部为 `b2abfe81159f00832f9ea1c1e6b6cc2e662ff948`，image 摘要全部匹配 `sha256:5f8f6e259b6882e27d71626a20e7f0e311762293a0a2010d7e1858b7f94e703f`；匿名 `GET /api/account/apple/catalog` 返回 `401`，匿名 `POST /api/account/apple/sync` 返回 `401`，空载荷 `POST /api/billing/apple/notifications` 返回 `400`，`GET /api/billing/plans` 返回 `200`。
- **公网端点（`accounts.svc.plus` 与 `accounts-selfhost-prod-v6.svc.plus`）**：`/api/ping` 返回 HTTP `200` 且 commit 与镜像摘要一致（`188–491ms`；期间本地网络出现偶发 SSL 握手超时），`catalog` `401`、`sync` `401`、`notifications` `400`、`billing/plans` `200`。
- **主机只读观测（`auditor@152.32.131.48`）**：`11:47:14Z` `MemAvailable=737 MiB`、PSI `memory full avg10=0.00%`、`io full avg10=0.39%`、`oom_kill=338`、`k3s active`、`datakit` 0 进程、`otelcol-contrib` 1 进程（`89 MiB` RSS / `0.4%` CPU）；`11:58:52Z` `MemAvailable=867 MiB`、`memory full avg10=0.79%`、`io full avg10=1.16%`、`oom_kill=338`（未新增 OOM）。

以上 100 和 500 为测试夹具的单位值。测试身份使用临时用户，真实商品额度以第二节为准。上线前另核查生产容量、PostgreSQL 健康与候选探测。

## 10. 核验来源

- [XConnect 客户端 PR #392](https://github.com/shipyard-products/xconnect-app/pull/392)
- [Accounts 事务及双渠道权益 PR #394](https://github.com/shipyard-kit/accounts/pull/394)
- [prod-k3s-v6 P0 容量回收 gitops#1240](https://github.com/cloud-neutral-infra/gitops/pull/1240)
- [prod-k3s-v6 Accounts Apple IAP 晋级 gitops#1241](https://github.com/cloud-neutral-infra/gitops/pull/1241)
- [Apple Sandbox 测试](https://developer.apple.com/documentation/storekit/testing-in-app-purchases-with-sandbox)
- [Apple 首次提交内购与订阅](https://developer.apple.com/help/app-store-connect/manage-submissions-to-app-review/submit-an-in-app-purchase)
- [Apple VPN 应用要求](https://developer.apple.com/app-store/review/guidelines/#vpn-apps)
