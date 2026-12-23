---
title: XConnect VPS 与 Cloudflare 混合流量调度白皮书
description: 以 XConnect 为例，说明 VPS 入口、公开流量分流、全功能 Portal 兜底和 GitOps 交付。
slug: xconnect-vps-cloudflare-hybrid-whitepaper
lang: zh
date: 2026-12-03
version: "0.1"
status: review-draft
category: reference
tags: [xconnect, fluxgate, cloudflare, gitops, failover]
---

# XConnect VPS 与 Cloudflare 混合流量调度白皮书

## 目的与范围

以 `xconnect.svc.plus` 为例，将公开无状态请求分流到 Cloudflare Pages 或 Worker，同时保留 VPS 上的全功能 Portal。账户、订阅、支付和数据库交互由原有服务承接。`console.svc.plus` 是平台主站，XConnect 是独立产品域名。

## 目标拓扑

```text
浏览器 → xconnect.svc.plus → VPS Traefik
  ├─ 账户、登录、订阅、支付及 API → web-saas-console → Accounts / Billing
  └─ 经明确匹配的公开 GET / HEAD → VPS Fluxgate
       ├─ 静态首页与匹配的静态资源 → Cloudflare Pages
       ├─ 需要动态渲染的公开路径 → public SSR Worker
       └─ 云端上游失败 → VPS web-saas-console
           Traefik 在 Fluxgate 失败时回退到 VPS Portal
```

域名入口位于 VPS。frontend-router 保留作为其他部署形态的路径分发组件，XConnect 的目标链路由 Fluxgate 直接访问云端上游。VPS 的全功能 Portal 常驻，供主站和 XConnect 使用。`/panel`、`/panel/subscription`、登录、支付回跳及状态变更 API 不纳入公开流量分流。

## 路由与资源契约

首页 `/` 的 VPS 路径内部改写到 `/products/xconnect`。Pages 产物提供同一无尾斜杠路径，以避免重定向改变用户看到的地址。静态页面的 HTML、CSS、JS、字体与图片应作为同一版本验证；只将确认归属的资源导向 Pages，避免主站和用户中心引用的文件被误路由。只读请求的重试与回退限于可安全重放的方法，已经开始向客户端输出的响应不得重放。

## 两层回退

1. Fluxgate 检测 Pages 或 Worker 的连接错误、超时、限额和约定错误状态，并在可重放条件成立时回到 VPS Portal。
2. Traefik 在 Fluxgate 不可用或返回配置的网关错误时回退到 Portal 服务。

回退能力应使用隔离候选路由分别注入错误验证，包含首页内容、静态资源、查询参数及 Host 保留。单 VPS 主机不可用时，两层回退都无法提供可用性；跨主机容灾是独立工作。

## 交付与身份

Portal 构建公开首页，网站文案来自 Knowledge 固定提交。Pages 构建产物与来源提交应记录；账户凭据仅通过 Vault 运行时注入，不写入 Git。GitOps 保存环境路由、非敏感引用和版本，Flux 调谐目标状态。Fluxgate 的镜像由其服务仓库 CI 产出并固定 digest。Vault role 和 policy 由受控执行入口应用。

## 现状与证据（2026-12-03）

- 自托管 Portal 已承接产品域名，首页与未登录的用户中心跳转曾通过公网验证。
- 独立 Pages 已发布，`/products/xconnect` 曾返回 200，并包含指定的 Knowledge 攻略链接。
- Fluxgate 状态码和上游错误回退代码已合并，但生产镜像、超时和错误响应回退尚需逐项实测。
- GitOps #1069 合并后，首页在 Flux 调谐时出现 404。已通过 #1074 回退该变更，回退收敛与故障根因需继续验证。不得将 PR 合并、Pod Ready 或配置存在作为流量验收。
- 独立三页镜像和 Helm Chart 保留为可选方案，当前目标是共享全功能 Portal，不部署独立常驻产品 Pod。

### 2026-12-04 线上复核

- `xconnect.svc.plus` 的首页、用户中心和订阅页由 Traefik 直达 VPS Portal。Traefik 将首页改写为 `/products/xconnect`。主站 `console.svc.plus` 首页实测经 Fluxgate 命中 Pages。
- 在 VPS 直测 Fluxgate，带 `Host: xconnect.svc.plus` 请求 `/` 返回 `404`，请求 `/products/xconnect` 返回 `200` 并命中 `xconnect_pages`。这定位了根路径直交 Fluxgate 时的规则缺口。若启用公开路径分流，需沿用首页改写，并隔离验收 Fluxgate 返回 `404` 时的 Traefik 回退。
- Traefik 已启用 Prometheus 指标。Fluxgate 与 Portal／Accounts／Billing 的追踪配置关闭，DataKit 无就绪采集端点。APM 首期在 SIT 走 OpenTelemetry SDK／OTLP。

## 验收顺序

先验证三页的移动端和桌面端、真实登录态及订阅支付回跳。再验证独立 Pages 首页和其所有资源。随后在隔离路由验证 Fluxgate 正常分流、云端失败回退及 Traefik 到 Portal 的二级回退。生产公开路径有实际分流需求时再安排逐步启用，并回归主站。分别记录请求时间、入口、版本、上游、状态码、资源完整性和回退结果。故障注入使用隔离验证路由。

## 参考

- [云中立 SaaS 平台架构与演进白皮书](cloud-neutral-saas-architecture-whitepaper.zh.md)
## 验收顺序

先验证三页的移动端和桌面端、真实登录态及订阅支付回跳。再验证独立 Pages 首页和其所有资源。随后在隔离路由验证 Fluxgate 正常分流、云端失败回退及 Traefik 到 Portal 的二级回退，最后逐步开放生产公开路径并回归主站。分别记录请求时间、入口、版本、上游、状态码、资源完整性和回退结果；生产业务写操作不作为故障注入手段。

## 参考

- [生产混合拓扑](https://github.com/ai-workspace-infra/gitops/blob/main/topology/prod/hybrid/runtime-topology.yaml)
- [XConnect 路由 PR #1069](https://github.com/ai-workspace-infra/gitops/pull/1069)
- [首页恢复 PR #1074](https://github.com/ai-workspace-infra/gitops/pull/1074)
- [Fluxgate 回退修复 #14](https://github.com/ai-workspace-xstream/fluxgate/pull/14)
- [独立 Pages 产物 #577](https://github.com/ai-workspace-services/portal/pull/577)
