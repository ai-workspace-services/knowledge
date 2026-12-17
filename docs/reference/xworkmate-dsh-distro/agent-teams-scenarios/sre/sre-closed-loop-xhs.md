---
title: 小红书图文（sre）：半夜报警别再手忙脚乱，4 个 AI Bot 跑通 SRE 运维闭环
description: XWorkmate sre-closed-loop 场景小红书配套图文：拆解 Inspector -> Triage -> Fixer -> Gatekeeper 4-Bot 只读取证、隔离 worktree 修复与人工放行闸门。
slug: xworkmate-dsh-distro-scenario-sre-sre-closed-loop-xhs
lang: zh
tags:
  - xworkmate
  - agent-teams
  - sre
  - 可观测性
  - ai工作流
  - 开源工具
  - devops
  - 自动化运维
---

![封面](https://github.com/ai-workspace-services/knowledge/releases/download/xworkmate-scenarios-v1.2.5/sre-closed-loop-xhs-cover.png)

## 爆款标题候选

1. **【推荐主标题】** 凌晨 3 点 P99 飙高？我把 4 个 AI Bot 接进运维群：只读查数 + 隔离修 Bug + 人工放行，MTTR 直接腰斩！
2. 别再让 AI 乱改生产代码！这套开源 4-Bot SRE 闭环：查监控只读、修代码进 worktree、合并卡人工闸门
3. 把 Prometheus 和观测云变成 AI 战队：一个指令自动定位根因、出最小修复 PR、写好回滚步骤

---

## 痛点钩子

半夜收到 P1 告警，最崩溃的不是改代码，而是在监控面板、日志平台、Git 提交记录和 Playbook 之间来回切屏半小时还没找到谁刚上线了变更。

更怕的是直接让单一 AI 动手修线上问题——万一它顺手改坏了生产配置怎么办？

---

## 干货正文

**1. 为什么用 4-Bot 分工而不是一个大 Agent？**
在 XWorkmate 的 `sre-closed-loop` 场景里，我们把应急流程拆成一条严格权限隔离的流水线：`Inspector（观测采集） -> Triage（根因归因） -> Fixer（最小修复） -> Gatekeeper（人工闸门）`。每个 Bot 各管一段，绝不越权。

**2. 前两棒全程严格只读，先拿证据再猜原因**
第一棒 `Inspector` 只读接入观测云 Owl 和 Prometheus/VictoriaMetrics，拉出最近 30 分钟错误率、P99 延迟和异常日志；第二棒 `Triage` 对照 SLO 手册、GitOps 配置基线和 `/deja` 历史变更，直接把根因文件、疑似 Commit 和影响半径列出来，拒绝“盲猜式排障”。

**3. 修补丁进隔离 `worktree`，核心仓零污染**
定位清楚后，第三棒 `Fixer` 只能在独立隔离的 `playbooks` worktree 里动刀，补上最小修复补丁和单元测试，同时保留完整的测试输出。`observability` 和 `gitops` 参考仓全程保持 `readOnly: true`，彻底断绝误改配置的风险。

**4. 全开源免费栈 + 人工审批硬闸门**
整套编排基于 `@nanmicoder/dsh-agent-teams`、`dsh-connector-owl`、`dsh-connector-otel-prom`、`dsh-deja` 等 MIT 开源插件跑通，零商业捆绑。到第四棒 `Gatekeeper` 时，Bot 会带着测试结果、回滚步骤和风险等级原地暂停，必须等你人工点下放行，才会合并并触发发布后 15 分钟只读回归巡检！

---

## 行动号召 CTA

不想每次救火都靠人肉切窗口？打开 **XWorkmate → Bot 团队（AgentTeams）**，搜索场景 **`观测驱动 SRE 自动闭环（sre-closed-loop）`**，绑定你的观测云与 Git 工作区即可一键启动 4-Bot 协同排障流。

---

## 话题标签

#AI工作流 #AgentTeams #XWorkmate #SRE运维 #可观测性 #Prometheus #故障排查 #DevOps #开源工具 #自动化运维
