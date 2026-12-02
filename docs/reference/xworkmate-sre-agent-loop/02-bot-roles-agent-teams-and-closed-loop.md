---
title: 4-Bot 角色契约、AgentTeams 编排与全链路闭环
description: 基于 @nanmicoder/dsh-agent-teams@0.1.31 的 4-Bot（SRE 领航员 / OPS / Alert / CodeAgent）权限隔离、工作台任务看板与 Git / 自动化任务闭环联动设计。
slug: xworkmate-sre-bot-roles-and-closed-loop
lang: zh
date: 2026-12-02
status: proposed-not-applied
tags:
  - agent-teams
  - sre-bot
  - ops-bot
  - alert-bot
  - codeagent
  - task-board
  - reference
---

# 02 · 4-Bot 角色契约、AgentTeams 编排与全链路闭环

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。文中针对 `@nanmicoder/dsh-agent-teams@0.1.31` 的 `profiles` / `toolPolicies` / `quality-gates` 复用机制以该版本实测源码（`profiles.js`、`tool-policies.js`、`quality-gates.js`、`members.js`）为依据，但 `sre-owl-loop` 配置模板与跨系统自动流转为规划中待实现契约。

---

## 一、结合 AgentTeams 的编排底座机制

实测 `@nanmicoder/dsh-agent-teams@0.1.31` 已内置了构建多 Bot 团队所需的全部原语，无需再造调度框架：

1. **Captain / Member 双层持久化模型（`members.js`）**：
   - 成员通过 `provider: 'spawn'` 作为可跨轮次、跨重启延续的 Subagent 运行，状态持久化于工作区 `.agent-teams/`，并通过 `agent_teams_claim_task`、`agent_teams_update_task`、`agent_teams_send_message` 与 Captain 邮箱（`mailbox`）协同。
2. **`memberMaxDepth: 0` 与 `toolPolicies` 权限边界（`tool-policies.js`）**：
   - AgentTeams 默认对 Member 禁用 `subagent` 与 `send_message`（`DEPTH_DENY_TOOLS`），并始终剥离 Captain 管理工具（`agent_teams_create`、`agent_teams_approve` 等 `CAPTAIN_TOOL_NAMES`）。
   - 部署所有者可通过 `toolPolicies` 为每个成员声明可复用的工具白名单/黑名单（Captain 运行时无法自创策略，仅能选择已有 `tool_policy` ID）。
   - **关键推理结论**：因为 Member 默认无法直接调用通用 `subagent` 工具，所以让 OPS Bot / CodeAgent Bot 安全驱动本机 Codex / Gemini / Grok-build CLI 的标准方式，是将 ACP 调用封装为**受 `toolPolicies` 独立授权的 Host 工具**（`acp_readonly_run` 与 `acp_worktree_repair`），分别按只读/隔离写策略精确放行给对应 Bot（并拒绝 Claude Code CLI）。
3. **声明式模板与质量门禁（`profiles.js` & `quality-gates.js`）**：
   - 支持最多 16 套命名 `profiles`（每套最多 32 个带依赖关系的种子任务 DAG），以及内置 `reviewPolicy`（默认/可配 `requirementsMinRounds`、`codeMaxRounds`、`maxRepairAttempts`），自动拦截“口头完成但未实跑验证”的伪修复并触发打回重修（`repair`）或升级人工。

---

## 二、四大 Bot 角色与双通道分工矩阵

| Bot 角色 | AgentTeams 角色 | 双通道执行优先级（标准 API/MCP vs ACP 本地 CLI） | 专属 `tool_policy` | 严禁操作（硬边界） |
|---|---|---|---|---|
| **1. SRE 领航员 Bot**（`sre-navigator`） | **Captain**（主控与总览） | **默认走观测 MCP / Owl 只读 API** 获取服务总览、SLO 燃烧率与近期变更；跨仓统筹判断时可调 `acp_readonly_run` 辅助研判 | Captain 工具 + `obs_overview` + `board_*` + `git_issue_*` + `schedule_verify` | 禁止未经人类审批直接 merge `main` 或执行生产发布/重启 |
| **2. OPS Bot**（`ops-analyst`） | **Member**（根因分析专家） | **观测查询优先（Owl CLI / PromQL MCP），源码关联走 ACP 只读 CLI**：先查指标、日志、错误、链路与 Profiling 定位异常服务与时间窗，再通过 `acp_readonly_run`（Codex / Gemini / Grok-build 只读）对照源码验证假设，产出结构化 `RcaReport` | `sre-ops-readonly`（全部观测只读工具 + 仓库只读检索 + `acp_readonly_run`） | **严禁写入任何代码文件**、禁止更改监控/告警配置、禁止执行状态变更 shell |
| **3. Alert Bot**（`alert-oncall`） | **Member + On-Call 值守入口** | **事件驱动 + 快速分诊**：接收标准 Alertmanager v4 / CloudEvents Webhook 或 `dsh-schedule` 轮询触发的 `owl.event.list`；按指纹去重与抑制消噪，对照 `SKILL.md` Runbook 做只读预检，高风险时通知人工并唤醒 SRE 领航员 | `sre-alert-oncall`（告警查询/去重/注释认领 + 只读诊断 + 通知渠道） | 禁止无审批静默全局告警、禁止直接重启/扩缩容/回滚生产流量、禁止改代码 |
| **4. CodeAgent Bot**（`codeagent-fixer`） | **Member**（隔离代码修复者） | **ACP 协议主导 + 只读观测辅助**：Host 先基于 `main` 创建隔离 `git worktree`，再通过 ACP 协议驱动本机 `codex` / `gemini` / `grok-build`（或兼容 `antigravity`；**严格禁止 Claude Code CLI**）写入最小修复并运行单测/Lint；需要验证报错上下文时允许读取 `./owl-reports/` 与只读观测工具 | `sre-acp-worktree`（`acp_worktree_repair` + worktree test/lint + 创建 Draft PR + `board_update`） | **严禁直接 push `main`**、禁止触碰生产 Vault 密钥、禁止修改 CI 发布流权限 |

---

## 三、声明式 AgentTeams Profile 草案模板

> 以下配置示意如何通过 `@ai-workspace-lab/dsh-sre-agent-loop` 的 `cordis.patch.yml` / 插件配置向 `@nanmicoder/dsh-agent-teams` 注入闭环团队，**为规划草案结构示意，具体键名以实现期 `@nanmicoder/dsh-agent-teams` `profiles.js` schema 校验为准**：

```yaml
# 目标架构规划示意（非可直接运行的已验收配置）
toolPolicies:
  sre-alert-oncall:
    allow:
      - obs_events_list
      - obs_errors_list
      - acp_readonly_run
      - sre_alert_triage
  sre-ops-readonly:
    allow:
      - obs_dql_query
      - obs_promql_query
      - obs_logs_query
      - obs_traces_query
      - obs_profile_parse
      - acp_readonly_run
      - sre_write_rca_report
  sre-acp-worktree:
    allow:
      - acp_worktree_repair
      - sre_run_worktree_checks
      - git_forge_create_draft_pr
      - board_task_update

profiles:
  sre-closed-loop:
    description: 观测发现 → On-Call 分诊 → OPS 根因定位 → CodeAgent 隔离修复 → 评审与发布后回检
    taskPlanning: seed
    reviewPolicy:
      requirementsMinRounds: 1
      codeMaxRounds: 3
      maxRepairAttempts: 2
    members:
      - name: alert-oncall
        role: On-Call 告警分诊与抑制（Alert Bot）
        tool_policy: sre-alert-oncall
      - name: ops-analyst
        role: 只读可观测性与代码关联根因分析（OPS Bot）
        tool_policy: sre-ops-readonly
      - name: codeagent-fixer
        role: 隔离 worktree 驱动本地 Codex/Gemini/Grok-build CLI 修复与单测（CodeAgent Bot）
        tool_policy: sre-acp-worktree
    tasks:
      - id: t1-triage
        subject: 告警收敛、指纹去重与影响面判定
        assignee: alert-oncall
      - id: t2-rca
        subject: 拉取指标/日志/链路/Profiling 并结合只读源码分析输出 RCA 报告
        assignee: ops-analyst
        dependencies: [t1-triage]
      - id: t3-repair
        subject: 基于 RCA 报告在隔离 worktree 调用 ACP Code Agent 完成修复与测试验证
        assignee: codeagent-fixer
        dependencies: [t2-rca]
      - id: t4-review
        subject: 核验 diff、测试退出码、回滚方案并创建 Draft PR / 同步工作台看板
        assignee: ops-analyst
        dependencies: [t3-repair]
```

---

## 四、与 AgentTeams / 工作台看板 / Git / 自动化任务的联动闭环

### 1. 端到端时序图（事件触发 → 修复 → 发布后自动回检）

```mermaid
sequenceDiagram
  autonumber
  participant Obs as 观测源 (Owl / Alertmanager)
  participant Sched as 自动化任务 (dsh-schedule)
  participant Alert as ③ Alert Bot
  participant SRE as ① SRE 领航员 (Captain)
  participant OPS as ② OPS Bot
  participant Code as ④ CodeAgent Bot (ACP)
  participant Board as 工作台 · 任务看板 & GitHub
  participant Human as 工程师 (人审门禁)

  Obs->>Alert: Webhook 推送或周期巡检拉取告警
  Alert->>Alert: 指纹去重 / 抑制检查 / 严重度定级 (P0-P3)
  Alert->>Board: 写入低优 backlog 卡片，或高优直接升级
  Alert->>SRE: 升级 P0/P1 IncidentBrief
  SRE->>Board: 创建「待办」看板卡片 + GitHub Incident Issue
  SRE->>OPS: 分派 RCA 任务 (t2-rca)
  OPS->>Obs: 查询绝对时间窗内 Metrics / Logs / Traces / Errors
  OPS->>Code: 通过 acp_readonly_run 调用 Codex/Gemini/Grok-build 只读关联源码
  OPS-->>SRE: 提交结构化 RcaReport (含 ./owl-reports/ 证据)
  SRE->>Board: 更新看板为「进行中」并派发 t3-repair
  Code->>Code: Host 创建隔离 git worktree 并注入 RcaReport + Skill
  Code->>Code: ACP 驱动 Codex/Gemini/Grok-build 修复 + 独立采集单测/lint 退出码
  Code->>Board: 推送修复分支并创建 GitHub Draft PR
  OPS-->>SRE: quality-gates 复核证据与回滚计划
  SRE->>Human: 请求人类评审 Draft PR 并执行发布上线
  Human-->>Board: 审阅合入 PR 并触发发布
  SRE->>Sched: 创建一次性延时回检任务 (after 600s / 1800s)
  Sched->>Obs: 自动回查错误率/延迟/SLO 指标
  alt 指标恢复正常
    Sched->>Board: 看板移至「已完成」+ 关闭/评论 GitHub Issue
  else 指标未恢复或退化
    Sched->>Board: 看板移至「已失败」+ 触发回滚告警
  end
```

### 2. 工作台 5 列看板（`dsh-workbench-analytics`）状态映射

复用已上线的 5 列看板模型（`backlog` / `todo` / `in_progress` / `done` / `failed`），无需新建第二套看板界面：

```mermaid
stateDiagram-v2
  [*] --> backlog: Alert Bot 发现 P2/P3 潜在隐患
  [*] --> todo: P0/P1 Incident 建单或同步 GitHub Issue
  backlog --> todo: 人工或规则升级 / 关联 Issue
  todo --> in_progress: SRE 领航员拉起 AgentTeams 闭环
  in_progress --> done: Draft PR 人类合入 + 自动化任务延时观测回检通过
  in_progress --> failed: 超出 maxRepairAttempts / CI 失败 / 延时回检异常
  failed --> todo: 人工补充线索后重新触发下一轮闭环
```

### 3. 便携式标准化数据契约（与具体厂商解耦）

| 契约模型 | 核心字段（JSON / Frontmatter） | 生产者 → 消费者 |
|---|---|---|
| **`AlertEvent`** | `id`、`fingerprint`、`source('alertmanager' \| 'owl' \| 'manual')`、`severity('P0'..'P3')`、`service`、`startsAt`、`labels`、`annotations`、`generatorUrl` | 观测连接器 / Webhook → Alert Bot → SRE 领航员 |
| **`RcaReport`** | `incidentId`、`timeRange{startMs, endMs}`、`toolsUsed[]`、`rootCause`、`confidence`、`evidenceSummary[]`、`inferences[]`、`suspectedFiles[]`、`rollbackPlan`、`reportPath` | OPS Bot → SRE 领航员 / CodeAgent Bot / GitHub Issue 评论 |
| **`RepairArtifact`** | `incidentId`、`engine('codex-acp' \| 'gemini-acp' \| 'grok-build-acp' \| 'antigravity')`、`worktreePath`、`branch`、`diffStat`、`checks[{command, exitCode, summary}]`、`prUrl` | CodeAgent Bot → quality-gates / 人类审阅 / 工作台看板卡片 |
