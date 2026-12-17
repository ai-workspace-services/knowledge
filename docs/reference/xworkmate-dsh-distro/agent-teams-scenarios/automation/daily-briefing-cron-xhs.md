---
title: 小红书图文（automation）：每天早上 9 点自动交卷，3 个只读 AI Bot 承包你的服务健康晨报
description: XWorkmate daily-briefing-cron 场景小红书配套图文：拆解 Collector -> Diff-Analyst -> Briefer 全只读定时巡检流水线、/deja 历史趋势对比与 Slack 晨报投递。
slug: xworkmate-dsh-distro-scenario-automation-daily-briefing-cron-xhs
lang: zh
tags:
  - xworkmate
  - agent-teams
  - 定时巡检
  - automation
  - ai工作流
  - 运维晨报
  - 开源工具
  - 效率提升
---

![封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/daily-briefing-cron-xhs-cover.png)

## 爆款标题候选

1. **【推荐主标题】** 每天早会前再也不用人肉刷监控了！3 个 AI Bot 早上 9 点准时把《服务健康晨报》拍进群里
2. 打工人早班续命神器：全只读 3-Bot 定时巡检，昨夜发布、P99 波动、慢性抖动一篇看全！
3. 零写权限更放心！把 Cron + Prometheus + /deja 记忆串成开源 AI 值守巡检员

---

## 痛点钩子

每天早上打开电脑第一件事，是不是又要挨个点开监控看板、告警群、CI 发布列表和昨天遗留的待办，生怕漏掉昨晚半夜悄悄爬坡的慢查询？

明明每天都在重复查同一套指标，却总要花掉一整个早会前的时间。

---

## 干货正文

**1. `0 9 * * *` 准时跑完的 3-Bot 只读流水线**
在 XWorkmate 的 `daily-briefing-cron` 场景里，我们给定时巡检配了 3 个各司其职的 Bot：`Collector（指标采集） -> Diff-Analyst（趋势对比） -> Briefer（简报汇总）`，接力上限卡死 `maxBotRelays: 2`，干净利落不啰嗦。

**2. 不止报“现在多少”，还对比“昨天怎么变的”**
第一棒 `Collector` 拉取过去 24 小时核心服务的错误率、P99 延迟、新增告警和昨夜发布流水线状态；第二棒 `Diff-Analyst` 直接拿它去对比前一日 SLI 基线，再联动开源插件 `dsh-deja` 查历史记忆，专门把那些“没到 P1 阈值但连续三天抖动”的隐患揪出来。

**3. 红黄绿晨报直出 + Slack 自动投递**
第三棒 `Briefer` 会把结果整理成标准 Markdown《每日服务健康简报》：上面是 RAG 红黄绿总览，中间是 TOP3 关注项，下面是今日行动优先级。配合开源的 `dsh-slack` Socket Mode，早上 9 点准时发进团队频道，没装 Slack 也能直接在本地会话查看。

**4. 全开源免费 + 100% 只读安全边界**
从 `@nanmicoder/dsh-agent-teams`、`dsh-connector-owl`、`dsh-connector-otel-prom` 到 `dsh-deja` 全部是 MIT 开源免费插件。而且整个场景绑定仓和 MCP 全程 `readOnly: true`，只查数、只出晨报、绝不半夜偷偷改线上配置！

---

## 行动号召 CTA

把每天早上的重复查数交给自动化！打开 **XWorkmate → Bot 团队（AgentTeams）**，选择 **`每日值守巡检 & 晨报生成（daily-briefing-cron）`**，接上你的观测数据源和基线文档，一键开启每天 09:00 定时健康晨报。

---

## 话题标签

#AI工作流 #AgentTeams #XWorkmate #自动化运维 #定时巡检 #开源工具 #SRE #可观测性 #效率神器 #DevOps
