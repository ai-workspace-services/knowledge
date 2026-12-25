---
title: 性能优化归档
description: 主机、服务与观测链路的性能优化分析、实测结果和后续验收记录。
slug: performance-optimization
lang: zh
category: performance-optimization
tags:
  - performance
  - optimization
  - operations
---

# 性能优化归档

英文目录 `docs/performance-optimization/` 用于归档性能优化分析与复盘。每篇记录保留指标口径、证据来源、实施状态、风险与后续验收项。

| 日期 | 报告 | 主题 |
| --- | --- | --- |
| 2026-10-10 | [jp-xconnect 内存与日志优化分析报告](jp-xconnect-memory-log-optimization-20261010.zh.md) | Caddy 日志、journald、Vector 内存与凭据治理 |
| 2026-10-14 | [JP XConnect 稳定性增量配置验证报告](../reference/performance-optimization-jp-xconnect-stability-20261014.zh.md) | XHTTP buffer、Caddy 刷新策略与短窗口验证 |
| 2026-10-18 | [XConnect Free 节点大文件上传实测与优化验收](xconnect-free-proxy-upload-acceptance-20261018.zh.md) | JP/SG/US 三节点真实文件阶梯；60 项中 58 项通过，附 CSV/JSON 原始数据 |
| 2026-11-16 | [边缘反向代理演进与低延迟流式传输性能优化全景报告](edge-reverse-proxy-performance-and-architecture-evolution-20261116.zh.md) | 四大优化维度（H2 流控、UDS 缓冲、Flush 策略、HPACK）、Caddy -> HAProxy 3.0 / 自研 Rust Pingora Fluxgate 双轨演进 |
| 2026-12-26 | [xworktech.com 与 svc.plus 全链路只读压测报告（k6 · 100–500 VUs）](2026-12-26-xworktech-svcplus-k6-loadtest-report.zh.md) | 5/100/250/500 VUs 分阶段全链路只读压测、`prod-k3s-v6` 与 PG 18.7 遥测对照、SSR ~95 req/s 平台定位与容量建议 |
