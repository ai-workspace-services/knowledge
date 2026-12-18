---
title: 场景白皮书（growth）目录与 xworkmate-dsh-distro 全量 Markdown 文档汇总
description: 汇总 docs/reference/xworkmate-dsh-distro 目录下全部 26 篇 Markdown 文档（含 XWorkmate DSH 发行版核心架构 6 篇、AgentTeams 场景目录总览 1 篇、9 大场景白皮书及 9 篇小红书配套图文、以及本目录索引）。
slug: xworkmate-dsh-distro-scenario-growth-readme
lang: zh
tags:
  - xworkmate
  - agent-teams
  - growth
  - index
  - documentation
---

# 场景白皮书（growth）目录 & `xworkmate-dsh-distro` 全量 Markdown 文档索引

本索引汇总 `docs/reference/xworkmate-dsh-distro/` 下的全量 Markdown 文档（共 **26 篇**），并与主场景白皮书 [官网增长、SEO/GEO 与投放交付闭环（web-growth-seo-ads-loop）](./web-growth-seo-ads-loop.md) 底部双向关联。

---

## 一、本目录文档（`agent-teams-scenarios/growth/`）

| 文档 | 类型 | 标题 / 说明 |
| :--- | :--- | :--- |
| [README.md](./README.md) | 目录索引 | 场景白皮书（growth）目录与 `xworkmate-dsh-distro` 全量 Markdown 文档汇总（本文件） |
| [web-growth-seo-ads-loop.md](./web-growth-seo-ads-loop.md) | 场景白皮书 | 场景白皮书（growth）：官网增长、SEO/GEO 与投放交付闭环（含 Web Agent Readiness 4 层 21 项 Checklist） |
| [web-growth-seo-ads-loop-xhs.md](./web-growth-seo-ads-loop-xhs.md) | 社媒配套图文 | 小红书配套图文：官网改版+SEO/GEO+广告投放还被爬虫拒之门外？4-Bot 增长工程闭环来了 |

---

## 二、XWorkmate DSH 发行版核心架构文档（6 篇）

| 序号 | 文档 | 标题 |
| :--- | :--- | :--- |
| 0 | [README.md](../../README.md) | XWorkmate（开箱即用的 DeepSeek Harness 发行版）架构总览与文档索引 |
| 1 | [01-architecture-and-thin-shell.md](../../01-architecture-and-thin-shell.md) | XWorkmate DSH 发行版：Flutter 薄壳、嵌入式运行时与启动器架构 |
| 2 | [02-plugin-ecosystem-and-mirror-matrix.md](../../02-plugin-ecosystem-and-mirror-matrix.md) | XWorkmate DSH 发行版：插件分层治理、17 项内置精选扩展与 GitHub 镜像矩阵 |
| 3 | [03-ui-ux-brand-and-slot-architecture.md](../../03-ui-ux-brand-and-slot-architecture.md) | XWorkmate DSH 发行版：品牌视觉、插槽体系与 UI/交互设计规范 |
| 4 | [04-auth-security-and-remote-services.md](../../04-auth-security-and-remote-services.md) | XWorkmate DSH 发行版：统一认证、安全红线与三大独立远端服务契约 |
| 5 | [05-build-verification-and-troubleshooting.md](../../05-build-verification-and-troubleshooting.md) | XWorkmate DSH 发行版：构建打包、自动化验收与排障实战手册 |

---

## 三、AgentTeams 通用场景目录总览（1 篇）

| 文档 | 标题 |
| :--- | :--- |
| [agent-teams-scenarios/README.md](../README.md) | XWorkmate AgentTeams 通用场景目录规划与开源依赖治理总览 |

---

## 四、AgentTeams 9 大场景白皮书与小红书配套图文（18 篇）

| 分类 (`category`) | 场景 ID | 场景白皮书 | 小红书配套图文 |
| :--- | :--- | :--- | :--- |
| `sre` | `sre-closed-loop` | [观测驱动 SRE 自动闭环](../sre/sre-closed-loop.md) | [半夜报警别再手忙脚乱，4 个 AI Bot 跑通 SRE 运维闭环](../sre/sre-closed-loop-xhs.md) |
| `automation` | `daily-briefing-cron` | [每日值守巡检 & 晨报生成](../automation/daily-briefing-cron.md) | [每天早上 9 点自动交卷，3 个只读 AI Bot 承包你的服务健康晨报](../automation/daily-briefing-cron-xhs.md) |
| `engineering` | `multi-repo-pr-review` | [多仓 PR 联合评审 & 安全门禁](../engineering/multi-repo-pr-review.md) | [多仓 PR 联合评审 & 安全门禁（配套图文）](../engineering/multi-repo-pr-review-xhs.md) |
| `content` | `indie-content-factory` | [技术内容多端创作工厂](../content/indie-content-factory.md) | [别让 AI 瞎编技术文章了！我用 4 个 Bot 从真实排障日志一键量产多端内容](../content/indie-content-factory-xhs.md) |
| `data` | `data-reconciliation-clean` | [多格式文件清洗 & 账单/日志对账](../data/data-reconciliation-clean.md) | [几百份 CSV/JSON 账单对账头秃？3 个本地 Bot 零篡改自动清洗核验](../data/data-reconciliation-clean-xhs.md) |
| `research` | `ecosystem-competitor-research` | [竞品与开源生态深度调研](../research/ecosystem-competitor-research.md) | [竞品与开源生态深度调研（配套图文）](../research/ecosystem-competitor-research-xhs.md) |
| `engineering` | `multi-platform-release-loop` | [五端协同构建 & 合规发版闭环](../engineering/multi-platform-release-loop.md) | [五端协同构建 & 合规发版闭环（配套图文）](../engineering/multi-platform-release-loop-xhs.md) |
| `finops` | `finops-cost-governance` | [FinOps 多云成本归因与协作闭环](../finops/finops-cost-governance.md) | [多云账单总对不上？4 个 AI Bot 把 OpenCost、CUR 2.0 和 IaC 串成省钱闭环](../finops/finops-cost-governance-xhs.md) |
| `growth` | `web-growth-seo-ads-loop` | [官网增长、SEO/GEO 与投放交付闭环](./web-growth-seo-ads-loop.md) | [官网改版+SEO/GEO+广告投放还被爬虫拒之门外？4-Bot 增长工程闭环来了](./web-growth-seo-ads-loop-xhs.md) |
