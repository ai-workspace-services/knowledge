---
title: Cloud-Neutral Toolkit 文档
description: docs.svc.plus 的中文入口，按入门、基础、集成、参考四组组织。
---

# Cloud-Neutral Toolkit 文档

这是 **`docs.svc.plus`** 的中文首页。

新的文档结构按四条稳定导航线组织：

- **开始使用**：给首次进入的读者
- **基础认知**：解释信息架构与运作方式
- **集成关系**：说明服务仓库与文档入口的连接关系
- **参考资料**：承接规范、矩阵与历史文档映射

## 推荐阅读顺序

1. [欢迎页](/docs/get-started/overview)
2. [快速开始](/docs/get-started/quickstart)
3. [信息架构](/docs/core-concepts/information-architecture)
4. [集成总览](/docs/integrations/overview)
5. [参考资料总览](/docs/reference/overview)

## 实用指南

- [海外 AI 服务注册与订阅实践攻略](../get-started/overseas-ai-service-access-guide.zh.md)
- [新用户 Onboarding 邮件自动化规则与混合调度架构](onboarding-email-automation-rules.md)

## 现有双语规范页

- [架构](architecture.md)
- [设计](design.md)
- [部署](deployment.md)
- [使用手册](user-guide.md)
- [开发手册](developer-guide.md)
- [Vibe Coding 参考](vibe-coding-reference.md)

## 服务运行时架构

- [marketing-email-service 混合调度架构白皮书](marketing-email-hybrid-dispatch-whitepaper.md) · Cloudflare Workers 主执行 + VPS/K3s Go 独立兜底（基于 Fluxgate `hybrid_proxy`）
- [Portal 与 Accounts 渐进模块化架构白皮书](../reference/portal-accounts-modularization-plan.zh.md) · Rust / Next.js / Go / PostgreSQL、产品 Profile 与 SaaS 混合部署
- [云中立架构评审指南 · 个人开发者版](../reference/cloud-neutral-well-architected-review.zh.md) · prod-k3s-v6 单机原型、七维评审与单页模板 · [2026 实践案例集](../reference/cloud-neutral-well-architected-review-cases-2026.zh.md)
- [Console Frontend Router 与 Edge Gateway 目标架构及实施计划](frontend-edge-routing-target-architecture.md)
- [UAT Serverless 运行时拓扑、路由契约与全链路验证指南](serverless-uat-runtime-topology-and-verification.md)

## 平台工程白皮书

- [多云平台工程技术白皮书](../reference/multi-cloud-platform-engineering-whitepaper.zh.md)
