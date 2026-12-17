---
title: 场景白皮书（automation）：每日值守巡检 & 晨报生成（daily-briefing-cron）
description: XWorkmate 第 2 个通用 AgentTeams 场景技术白皮书：基于全只读 3-Bot 流水线（Collector -> Diff-Analyst -> Briefer）按每日 09:00 定时聚合指标、告警变化与昨夜发布记录，输出结构化健康晨报。
slug: xworkmate-dsh-distro-scenario-automation-daily-briefing-cron
lang: zh
tags:
  - xworkmate
  - agent-teams
  - automation
  - cron
  - observability
  - daily-briefing
  - owl
  - slack
  - whitepaper
---

# 场景白皮书（`automation`）：每日值守巡检 & 晨报生成（`daily-briefing-cron`）

> [!NOTE]
> 本文档为 **XWorkmate 第 2 个通用 AgentTeams 场景（已内置接入目录）** 的落地技术白皮书，所属分类为 **`automation`（定时巡检 / Automation）**。
> 全流程采用 **100% 只读巡检（`read-only`）** 架构，零代码仓写入权限，所有默认及推荐插件均坚持**全开源免费（MIT）**原则。

---

## 一、背景与场景定位

研发与运维团队每天早会前最耗时的机械动作，就是人工翻看前一天夜里的告警列表、服务错误率曲线、P99 延迟抖动、CI/CD 发布流水线与遗留待办。信息散落在观测平台、Prometheus 看板、历史对话记录与 Slack 群消息中，极易漏掉「未触发 P1 告警但持续恶化」的慢性退化（如慢查询爬坡、间歇性超时或重复抖动）。

`daily-briefing-cron` 将日常早班巡检抽象为一条 **全链路只读的 3-Bot 定时流水线**：

1. **定时静默拉取（`0 9 * * *`）**：每日早间 09:00 自动聚合过去 24 小时的核心服务健康指标、新增告警与昨夜构建/发布流水线增量。
2. **基线偏差与历史对照**：结合 `observability.svc.plus/slo` 基线档案与 `dsh-deja` 跨会话记忆，识别相较前一日的异常波动、慢查询与反复出现的历史抖动（Flakiness）。
3. **结构化晨报投递**：输出固定结构的《每日服务健康简报》Markdown（红黄绿 RAG 健康摘要、TOP3 关注项与今日建议行动优先级），并支持通过 `dsh-slack` 自动推送至团队频道。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 发行版配置值 |
| :--- | :--- |
| `id` | `daily-briefing-cron` |
| `category` | `automation`（中文：`定时巡检` / 英文：`Automation`） |
| `badgeZh` / `badgeEn` | `定时巡检` / `Daily Cron` |
| `titleZh` | `每日值守巡检 & 晨报生成` |
| `titleEn` | `Daily Ops Inspection & Briefing` |
| `summaryZh` | `按定时任务巡检核心服务错误率、P99 延迟、昨夜发布变更与遗留待办，自动输出结构化晨报。` |
| `summaryEn` | `Inspect error rates, P99 latency, overnight deployments, and open tasks on schedule, then compile a crisp morning briefing.` |
| `deliverableZh` | `每日服务健康 / 告警变化 / 待办优先级简报 (Markdown)` |
| `deliverableEn` | `Daily Health / Alert Delta / Priority Action Briefing (Markdown)` |
| `hasHumanGate` | `false`（全链路严格只读巡检，不涉及代码或基础设施写操作） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Cron["定时触发 (0 9 * * * · Beakro / Poll)"] --> Collector["1. Collector (指标采集 · 严格只读)"]
    Collector --> DiffAnalyst["2. Diff-Analyst (趋势对比 · 严格只读)"]
    DiffAnalyst --> Briefer["3. Briefer (简报汇总 · Markdown 产出)"]
    Briefer -. "可选通过 dsh-slack 投递至团队频道" .-> Channel["每日健康晨报 (RAG 摘要 + TOP3 风险 + 待办)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `collector` | `Collector (指标采集)` / `Collector (Metrics)` | **严格只读** | 通过 `dsh-connector-owl` 与 `dsh-connector-otel-prom` 汇总过去 24 小时核心服务的错误率、P99 延迟、新增告警及昨夜构建/发布流水线状态。 |
| `diff-analyst` | `Diff-Analyst (趋势对比)` / `Diff-Analyst (Trends)` | **严格只读** | 将当日采集数据与前一日 SLI 基线对比，并检索 `/deja` 历史记录，标出异常波动、慢查询爬坡及反复出现的抖动问题。 |
| `briefer` | `Briefer (简报汇总)` / `Briefer (Summary)` | **只读代码 + 报告输出** | 汇总生成《每日服务健康简报》Markdown，包含红黄绿（RAG）健康摘要、TOP3 关注项及今日建议行动优先级，并通过本地会话或 Slack 频道投递。 |

> [!IMPORTANT]
> **零写操作边界**：本场景绑定的工作区全部设为 `readOnly: true`，`automations` 模式为 `read-only`，`hasHumanGate` 为 `false`。即使巡检发现严重异常，也仅在晨报中高亮标记并建议触发 `sre-closed-loop`，绝不擅自修改配置或重启服务。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

### 4.1 核心默认必选（`required: true`，100% 开源免费）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 费用 / 运行说明 |
| :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 3-Bot 流水线编排、线程隔离与角色接力控制 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |

### 4.2 推荐协同插件（开源免费，按数据源与通知渠道启用）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 说明与降级边界 |
| :--- | :--- | :--- | :--- | :--- |
| `@ai-workspace-lab/dsh-connector-owl` | 观测云 Owl 只读采集（事件、指标、日志 DQL） | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-owl | 开源免费；配合 Vault KV v2 读取只读工作空间 |
| `@ai-workspace-lab/dsh-connector-otel-prom` | OTel / Prometheus / VictoriaMetrics 指标与告警增量查询 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-otel-prom | 开源免费；提供 24h 环比与 P99 指标聚合 |
| `dsh-deja` | 跨会话历史上下文与反复抖动记忆检索（`/deja`） | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |
| `dsh-slack` | Slack Socket Mode 晨报自动投递通道 | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，已内置于 XWorkmate；未配置 `DSH_SLACK_TOKEN` 时仅在本地输出 Markdown |

---

## 五、依赖账单：Skills（开源免费优先）

| Skill Name | 必选标记 | 定位与职责 | 许可证 & 版权归属 | 上游地址 |
| :--- | :---: | :--- | :--- | :--- |
| `owl-diagnostics` | `required: true` | 观测云 `owl` CLI 规范、DQL 时间窗与命名空间只读校验 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `observability-slo-and-alerting` | 推荐 | 核心服务 SLI 基线比对、错误预算损耗与告警分级 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/observability-slo-and-alerting`） |
| `automation` | 推荐 | Cron 定时任务幂等调度、增量窗口防重与晨报格式契约 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills |

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `observability` | 可观测指标仓 / Observability Repo | `observability.svc.plus` | `primary` | `true` |
| `xworkmate-app` | XWorkmate 主仓 / XWorkmate App | `xworkmate-app` | `reference` | `true` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['daily-briefing-cron']`）

| 维度 | 配置项 ID | 详细契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `daily-baseline-kpis` | 核心服务 SLI 基线档案（`sourceHint: observability.svc.plus/slo`, `scope: cloud`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `daily-0900-briefing` | 每日早间 09:00 服务健康晨报（`schedule: 0 9 * * *`, `owner: beakro`, `mode: read-only`） |
| **3. 任务接入 (`taskIngestions`)** | `overnight-deploy-poll` | 昨夜发布与告警增量拉取（`source: Beakro + dsh-deja`, `triggerType: poll`） |
| **4. Skills (`requiredSkills`)** | — | `owl-diagnostics`（必选）、`observability-slo-and-alerting`、`automation` |
| **5. MCP 服务 (`mcpServices`)** | `dsh-connector-owl` | 观测云 Owl（`endpoint: https://beakro.guance.com/`, `authRef: Vault KV v2`, `readOnly: true`, `required: true`） |
| | `dsh-connector-otel-prom` | OTel / Prometheus（`endpoint: dsh-connector-otel-prom`, `authRef: Vault KV v2`, `readOnly: true`） |
| **6. 消息通道 (`messageChannels`)** | `slack-ops-briefing` | Slack `#finops` 晨报投递通道（`provider: slack`, `target: #finops`, `botIdentity: @XWorkmate FinOps`, `mode: Socket Mode (dsh-slack)`, `authRef: DSH_SLACK_TOKEN`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与接力策略 | `Collector -> Diff-Analyst -> Briefer（全链路只读巡检）`；开启 `threadIsolation: true`、`mentionOnly: false`、`maxBotRelays: 2`。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板与 `CURATED_AGENT_TEAM_SCENARIOS` 中的 `daily-briefing-cron` 定义保持一致，可直接复制或通过 XWorkmate Bot 团队一键启动：

* **中文启动模板（`promptZh`）**：
  > 请启动「每日值守巡检 & 晨报生成」AgentTeams 团队（全只读巡检）：
  > 1. **Collector**：汇总过去 24 小时核心服务的健康指标、新增告警与构建/发布流水线状态；
  > 2. **Diff-Analyst**：对比前一日基线并结合 `/deja` 历史记录标出异常波动、慢查询及反复出现的抖动；
  > 3. **Briefer**：输出《每日服务健康简报》Markdown（红黄绿健康摘要、TOP3 关注项、今日建议行动优先级）。

* **英文启动模板（`promptEn`）**：
  > Launch the "Daily Ops Inspection & Briefing" AgentTeams workflow (read-only):
  > 1. **Collector**: aggregate 24h service health metrics, new alerts, and overnight deployment status;
  > 2. **Diff-Analyst**: compare against yesterday baseline and `/deja` history to surface anomalies and recurring flakiness;
  > 3. **Briefer**: produce a structured Markdown Morning Briefing with RAG health status, top 3 risks, and prioritized next actions.

---

## 八、落地验收门禁与安全红线

### 8.1 落地验收门禁

1. **指标窗口与对比一致性**：`Collector` 必须显式标注统计起止时间戳（默认近 24 小时），`Diff-Analyst` 必须给出前一日同窗口基线对照值，杜绝无基线数字的空泛结论。
2. **结构化晨报完整性**：`Briefer` 输出的 Markdown 晨报须稳定包含「RAG 红黄绿健康总览」「TOP3 重点风险与趋势依据」「今日建议行动优先级」三部分，并在未发现异常时明确标注 `All Green` 而非虚构告警。
3. **跨端降级校验**：当 `dsh-slack` 未配置或远端 MCP 暂时不可达时，晨报必须在当前会话完整生成并标注缺失数据源，不得静默失败。

### 8.2 安全红线

* **严格只读不变量**：所有工作区（`observability`、`xworkmate-app`）与 MCP 服务均保持 `readOnly: true`，禁止定时任务在无人值守情况下修改代码、回滚发布或变更告警阈值。
* **接力深度约束**：强制 `threadIsolation: true` 与 `maxBotRelays: 2`，确保 3-Bot 线性流转在固定步数内收敛结束。
* **凭据脱敏**：`Vault KV v2` 与 `DSH_SLACK_TOKEN` 由宿主机凭据库统一托管，晨报正文与 Slack 推送消息中禁止夹带原始日志内的敏感 Cookie、Token 或内部凭据片段。
