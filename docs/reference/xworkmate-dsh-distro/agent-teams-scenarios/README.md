---
title: XWorkmate AgentTeams 通用场景目录规划与开源依赖治理总览
description: 定义 XWorkmate Bot 团队 11 大通用场景分类矩阵（含 growth 官网增长分类与 engineering 静态分析架构治理）、7 维场景配置模型，以及开源免费优先的插件与 Skills 依赖治理红线。
slug: xworkmate-dsh-distro-agent-teams-scenarios-readme
lang: zh
tags:
  - xworkmate
  - deepseek-harness
  - agent-teams
  - scenario-catalog
  - growth
  - open-source
---

# XWorkmate AgentTeams 通用场景目录规划与开源依赖治理总览

> [!NOTE]
> 本文档定义 **XWorkmate（`xworkmate-dsh-distro`）** 中 **Bot 团队（AgentTeams）** 的通用场景目录架构、分类扩展规划、7 维场景配置契约，以及**开源免费优先**的插件与 Skills 依赖治理红线。
> 文档覆盖**已合入代码实现的 11 个通用场景（新增 `data` 分类第 11 场景：`pg-dba-audit-optimization`）**（含 `growth` 分类：`web-growth-seo-ads-loop` 与 `engineering` 分类第 10 场景：`static-analysis-arch-governance`）。

---

## 一、目录定位与分类架构

XWorkmate 的 Bot 团队目录由 `CURATED_AGENT_TEAM_SCENARIOS` 与 `AGENT_TEAM_SCENARIO_CATEGORIES` 驱动，面向多智能体协作提供开箱即用的工程闭环模板。

在既有 7 个业务分类（与视图过滤器 `all`、`pinned` 并列）基础上，本期规划新增第 8 个独立分类 **`growth`（官网增长 / Growth & Web）**，将「多域 SEO/AEO/GEO 治理、向导式官网改版、多平台广告合规与归因追踪、GitOps 灰度发版」从纯技术内容创作（`content`）与普通代码评审（`engineering`）中解耦出来：

| 分类 ID (`AgentTeamScenarioCategory`) | 中文标签 | 英文标签 | 核心职责边界 |
| :--- | :--- | :--- | :--- |
| `sre` | SRE 闭环 | `SRE Ops` | 可观测性告警驱动的根因定位、修复 PR 与发布后回归闭环 |
| `finops` | FinOps 成本 | `FinOps` | 多云与本地资源盘点、OpenCost 归因与安全生命周期治理 |
| `automation` | 定时巡检 | `Automation` | 每日值守巡检、巡检晨报与定时只读聚合推送 |
| `engineering` | 工程协同 | `Engineering` | 多仓 PR 联合评审、安全门禁、多端构建合规发版与静态分析架构治理 |
| `content` | 技术创作 | `Content` | 选题、大纲、配图与多平台技术内容创作工厂 |
| `data` | 数据对账 | `Data` | 多格式异构文件清洗、账单/日志自动对账与核验 |
| `research` | 生态调研 | `Research` | 竞品架构、开源协议与生态情报深度对比调研 |
| **`growth`**（已合入） | **官网增长** | **`Growth & Web`** | **多域 SEO/AEO/GEO 与 AI Bot 策略、官网产品设计、付费广告合规归因与灰度上线闭环** |

---

## 二、11 大通用场景目录总表

| # | Scenario ID | 分类 (`category`) | 徽章 (`badge`) | 中文标题 / 英文标题 | 状态 / 交付物（白皮书 · XHS · 封面 · PDF） |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `sre-closed-loop` | `sre` | `4-Bot 闭环` / `4-Bot Loop` | 观测驱动 SRE 自动闭环 / Observability-Driven SRE Closed-Loop | 已归档 · [白皮书](sre/sre-closed-loop.md) · [XHS](sre/sre-closed-loop-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/sre-closed-loop-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/sre-closed-loop-solution.pdf) |
| 2 | `daily-briefing-cron` | `automation` | `定时巡检` / `Daily Cron` | 每日值守巡检 & 晨报生成 / Daily Ops Inspection & Briefing | 已归档 · [白皮书](automation/daily-briefing-cron.md) · [XHS](automation/daily-briefing-cron-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/daily-briefing-cron-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/daily-briefing-cron-solution.pdf) |
| 3 | `multi-repo-pr-review` | `engineering` | `多仓评审` / `Multi-Repo PR` | 多仓 PR 联合评审 & 安全门禁 / Multi-Repo PR Review & Security Gate | 已归档 · [白皮书](engineering/multi-repo-pr-review.md) · [XHS](engineering/multi-repo-pr-review-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/multi-repo-pr-review-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/multi-repo-pr-review-solution.pdf) |
| 4 | `indie-content-factory` | `content` | `内容工厂` / `Content Factory` | 技术内容多端创作工厂 / Multi-Channel Tech Content Factory | 已归档 · [白皮书](content/indie-content-factory.md) · [XHS](content/indie-content-factory-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/indie-content-factory-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/indie-content-factory-solution.pdf) |
| 5 | `data-reconciliation-clean` | `data` | `数据对账` / `Data Clean` | 多格式文件清洗 & 账单/日志对账 / Multi-Format File Cleaning & Reconciliation | 已归档 · [白皮书](data/data-reconciliation-clean.md) · [XHS](data/data-reconciliation-clean-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/data-reconciliation-clean-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/data-reconciliation-clean-solution.pdf) |
| 6 | `ecosystem-competitor-research` | `research` | `生态调研` / `Research` | 竞品与开源生态深度调研 / Competitor & Ecosystem Deep Research | 已归档 · [白皮书](research/ecosystem-competitor-research.md) · [XHS](research/ecosystem-competitor-research-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/ecosystem-competitor-research-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/ecosystem-competitor-research-solution.pdf) |
| 7 | `multi-platform-release-loop` | `engineering` | `五端发版` / `5-Platform Release` | 五端协同构建 & 合规发版闭环 / 5-Platform Build, Test & Release Loop | 已归档 · [白皮书](engineering/multi-platform-release-loop.md) · [XHS](engineering/multi-platform-release-loop-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/multi-platform-release-loop-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/multi-platform-release-loop-solution.pdf) |
| 8 | `finops-cost-governance` | `finops` | `FinOps 闭环` / `FinOps Loop` | FinOps 多云成本归因与协作闭环 / FinOps Multi-Cloud Cost Attribution & Agent Loop | 已归档 · [白皮书](finops/finops-cost-governance.md) · [XHS](finops/finops-cost-governance-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/finops-cost-governance-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/finops-cost-governance-solution.pdf) |
| 9 | `web-growth-seo-ads-loop` | `growth` | `增长闭环` / `Growth Loop` | **官网增长、SEO/GEO 与投放交付闭环 / Web Growth, SEO/GEO & Ad-Ready Delivery Loop** | 已归档 · [白皮书](growth/web-growth-seo-ads-loop.md) · [XHS](growth/web-growth-seo-ads-loop-xhs.md) · [封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/web-growth-seo-ads-loop-xhs-cover.png) · [PDF](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/web-growth-seo-ads-loop-solution.pdf) |
| 10 | `static-analysis-arch-governance` | `engineering` | `静态治理` / `Static Arch` | **静态分析、代码质量与架构约束治理闭环 / Static Analysis, Code Quality & Architecture Governance Loop** | 已归档 · [白皮书](engineering/static-analysis-arch-governance.md) · [XHS](engineering/static-analysis-arch-governance-xhs.md) |
| 11 | `pg-dba-audit-optimization` | `data` | `PG DBA` / `PG DBA` | 开源 PG DBA 工具矩阵审计与优化 / Open-Source PG DBA Audit & Optimization | 已归档 · [白皮书](data/pg-dba-audit-optimization.md) · [XHS](data/pg-dba-audit-optimization-xhs.md) |

---

## 三、7 维场景配置模型与安全闸门

每个场景除基础元信息、`roles`（多 Bot 角色拓扑）、`recommendedPlugins`（推荐插件）、`requiredSkills`（必备技能）与 `workspaces`（工作区绑定与隔离模式）外，均在 `CURATED_SCENARIO_CONFIG_DIMENSIONS` 中定义完整的 **7 维配置模型**：

1. **知识库（`knowledgeBases`）**：关联 `shared` 规范手册与 `local` `/deja` 历史记忆库。
2. **自动化任务（`automations`）**：区分 `read-only` 定时只读巡检与 `human-gated` 人工触发执行。
3. **任务接入（`taskIngestions`）**：统一描述 `alert`、`mention`、`webhook`、`poll` 与 `manual` 触发源。
4. **Skills（`requiredSkills`）**：按角色流程加载可验证、有明确上游与开源许可证的工程与运营技能包。
5. **MCP 服务（`mcpServices`）**：声明本地免密与远端可降级 MCP 端点及只读边界。
6. **消息通道（`messageChannels`）**：默认以 XWorkmate `dsh` 会话为主线程，可选挂载 `dsh-slack` 作为审批通知与审计轨迹镜像。
7. **协作拓扑（`collaboration`）**：强制线程隔离（`threadIsolation`）、`@mention` 定向唤醒（`mentionOnly`）、有限接力深度（`maxBotRelays`），以及对高风险写操作启用 **`hasHumanGate: true` 人工审批闸门**（PR 合并、WAF 策略下发、DNS 切换、生产灰度晋级等未获明确人工批准前严禁自动越权执行）。

---

## 四、开源免费优先的依赖治理分级（Tier 1–3 + 排除红线）

为确保任意社区与企业用户无需强制购买第三方商业订阅即可在本地完整跑通场景，所有通用场景目录必须遵循以下四级依赖治理规则：

| 分级 | 标记策略 | 准入与许可证要求 | 运行与降级规则 |
| :--- | :--- | :--- | :--- |
| **Tier 1 · 核心默认必选** | `required: true` | **100% 开源（MIT / Apache-2.0）** 且支持本地免费运行，无第三方 SaaS 付费门槛。 | 随 XWorkmate 发行版内置或支持 `npx` 本地拉起，离线/无商业账号环境下必须完整支撑主闭环跑通。 |
| **Tier 2 · 开源外壳 + Freemium MCP** | `required: false` | 插件外壳本身为 **MIT / Apache-2.0** 开源实现；远端 MCP 服务端提供免费层级或 Freemium 配额。 | 允许匿名/免费层快速扫描；遇到配额超限或未登录（`Unauthorized`）时自动降级为本地只读探测，绝不阻塞主流程。 |
| **Tier 3 · 开源外壳 + 商业订阅后端** | `required: false` | 插件外壳本身开源（MIT / Apache-2.0），但其远端 MCP 数据源强依赖商业付费订阅（如 Semrush、Mobbin）。 | 仅作为可选扩展暴露给已有商业订阅的用户，严禁设为默认必填项。 |
| **合规剔除红线** | **禁止写入开源场景依赖** | 许可证为 `Proprietary` 的闭源插件（如 OpenAI `product-design`）或与单一专有宿主强绑定的内置能力（如 Antigravity `generative_ui`）。 | 在开源通用场景白皮书与代码配置中必须剔除，统一替换为同等开源免费能力（如 `modern-web-guidance` + 本地静态预览 + `dsh-browser-use-bundle` / `chrome-devtools-mcp`）。 |

---

## 五、子目录组织规范

本目录按 `AgentTeamScenarioCategory` 划分场景白皮书子目录（`agent-teams-scenarios/<category>/<scenario-id>.md`），便于与代码库 `CURATED_AGENT_TEAM_SCENARIOS` 保持单源结构映射：

Git 仓库仅存放纯 Markdown 文档（白皮书 `.md` 与小红书文案 `-xhs.md`）；配套 9 张 3:4 封面图（`-xhs-cover.png`）与 9 份 A4 解决方案 PDF（`-solution.pdf`）统一发布于 GitHub Release [`xworkmate-scenarios-v1.2.5`](https://github.com/ai-workspace-services/knowledge/releases/tag/xworkmate-scenarios-v1.2.5)：

```text
agent-teams-scenarios/
├── README.md                                  # 本文件：分类矩阵、10 大场景总表、7 维模型与开源依赖治理
├── sre/
│   ├── sre-closed-loop.md                     # #1 白皮书：观测驱动 SRE 自动闭环
│   └── sre-closed-loop-xhs.md                 # #1 小红书图文文案（封面/PDF 见 GitHub Release）
├── automation/
│   ├── daily-briefing-cron.md                 # #2 白皮书：每日值守巡检 & 晨报生成
│   └── daily-briefing-cron-xhs.md
├── engineering/
│   ├── multi-repo-pr-review.md                # #3 白皮书：多仓 PR 联合评审 & 安全门禁
│   ├── multi-repo-pr-review-xhs.md
│   ├── multi-platform-release-loop.md         # #7 白皮书：五端协同构建 & 合规发版闭环
│   ├── multi-platform-release-loop-xhs.md
│   ├── static-analysis-arch-governance.md     # #10 白皮书：静态分析、代码质量与架构约束治理闭环
│   └── static-analysis-arch-governance-xhs.md
├── content/
│   ├── indie-content-factory.md               # #4 白皮书：技术内容多端创作工厂
│   └── indie-content-factory-xhs.md
├── data/
│   ├── data-reconciliation-clean.md           # #5 白皮书：多格式文件清洗 & 账单/日志对账
│   ├── data-reconciliation-clean-xhs.md
│   ├── pg-dba-audit-optimization.md             # #11 白皮书：开源 PG DBA 工具矩阵审计与优化闭环
│   └── pg-dba-audit-optimization-xhs.md
├── research/
│   ├── ecosystem-competitor-research.md       # #6 白皮书：竞品与开源生态深度调研
│   └── ecosystem-competitor-research-xhs.md
├── finops/
│   ├── finops-cost-governance.md              # #8 白皮书：FinOps 多云成本归因与协作闭环
│   └── finops-cost-governance-xhs.md
└── growth/
    ├── web-growth-seo-ads-loop.md             # #9 白皮书：官网增长、SEO/GEO 与投放交付闭环
    └── web-growth-seo-ads-loop-xhs.md
```
