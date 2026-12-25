---
title: XConnect 项目文档归并索引（架构 / 规划 / 需求 / 故障复盘 / 运行手册）
lang: zh
date: 2026-12-23
tags:
  - xconnect
  - docs
  - runbook
category: reference
---

# XConnect 项目文档归并索引

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](../../../LICENSE)
[![Addendum: NO CLAUDE (MITNC-1.0)](https://img.shields.io/badge/Addendum-NO%20CLAUDE%20(MITNC--1.0)-red.svg)](../../../LICENSE-MITNC-1.0)

> 本目录归并自 `shipyard-products/xconnect-docs`（综合 `feature/user-quickstart-wizard-runbook`、`main` 与 `docs/xconnect-adaptive-mesh-20261003` 分支，无文档遗失）。终端用户客户端安装与 DNS 修复向导见 [xconnect-guides/](../xconnect-guides/README.md)；XConnect Zero 控制/数据面专题白皮书见 [xconnect-zero-control-data-plane/](../xconnect-zero-control-data-plane/README.md)。

## 架构设计 (`architecture/`)

- [XConnect 分布式 One 与多地域 Gateway 自适应网络架构设计](architecture/xconnect-adaptive-mesh-relay-design.zh-CN.md)（源自 `docs/xconnect-adaptive-mesh-20261003` 分支）

## 产品规划与任务 (`plans/` · `tasks/`)

- [XConnect One：一条命令接入 Gateway 的产品化计划](plans/2026-09-09-xconnect-one-connect-gateway.md)
- [XConnect 自适应 mesh 与多地域 VLESS relay 实施任务](tasks/xconnect-adaptive-mesh/implementation-plan.zh-CN.md)（源自 `docs/xconnect-adaptive-mesh-20261003` 分支）

## 需求 (`requirements/`)

- [下一版本账户暂停与代理 UUID 管理需求](requirements/2026-07-05-account-suspension-and-proxy-uuid.md)

## 运行手册 (`runbooks/`)

- [普通用户向导式加速节点与客户端配置手册](runbooks/2026-08-14-quick-start-wizard-for-users.md)
- [XConnect Zero Cloud：Gateway / One 自建接入 TL;DR](runbooks/2026-09-09-xconnect-zero-cloud-tldr.md)
- [XConnect / Proxy-Server 部署路线总览](runbooks/2026-10-03-xconnect-deployment-routes.md)
- [XConnect GitOps + Flagger Canary 晋级发布核心 API 检查点白皮书](runbooks/2026-12-24-xconnect-gitops-flagger-canary-api-checkpoints.zh.md)
- [Flux / Flagger Canary 外部弹性卸载白皮书（Cloud Run + 15–60 min TTL 自动清理）](runbooks/2026-12-25-flux-canary-cloudrun-offloading.zh.md)

## 故障复盘与历史快照 (`incidents/`)

- [svc-plus-20260705-repair-snapshot 环境说明](incidents/2026-07-05-svc-plus-repair-snapshot.md)
- [2026-11-23 重复 EXPORTER_NODE_ID 导致 Edge Checkpoint 乒乓循环与账单虚增复盘](incidents/2026-11-23-duplicate-exporter-node-id-billing-pingpong.md)（基础设施侧处置手册见 [platform-delivery/observability/2026-11-23-exporter-node-id-uniqueness-and-billing-pingpong.md](../platform-delivery/observability/2026-11-23-exporter-node-id-uniqueness-and-billing-pingpong.md)）

## License / 许可

- 主协议：[Apache-2.0](../../../LICENSE)
- 附加协议：[NO CLAUDE License (`MITNC-1.0`)](../../../LICENSE-MITNC-1.0)（来源：<https://github.com/the-shop/mitnc>）
