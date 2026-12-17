---
title: 场景白皮书（sre）：观测驱动 SRE 自动闭环（sre-closed-loop）
description: XWorkmate 第 1 个通用 AgentTeams 场景技术白皮书：联动观测云 Owl、OTel/Prometheus 与工作台分析，构建 Inspector -> Triage -> Fixer -> Gatekeeper 4-Bot 闭环、7 维配置与全开源免费优先依赖清单。
slug: xworkmate-dsh-distro-scenario-sre-sre-closed-loop
lang: zh
tags:
  - xworkmate
  - agent-teams
  - sre
  - observability
  - owl
  - opentelemetry
  - prometheus
  - incident-response
  - whitepaper
---

# 场景白皮书（`sre`）：观测驱动 SRE 自动闭环（`sre-closed-loop`）

> [!NOTE]
> 本文档为 **XWorkmate 第 1 个通用 AgentTeams 场景（已内置接入目录）** 的落地技术白皮书，所属分类为 **`sre`（SRE 闭环 / SRE Ops）**。
> 全场景遵循 **只读采集先行、隔离 `worktree` 修复、高危操作强制人工审批闸门** 原则，且默认必选插件与核心能力坚持**全开源免费（MIT）**。

---

## 一、背景与场景定位

线上故障响应（Incident Triage & Remediation）往往在「查监控 -> 翻日志 -> 找变更 -> 改代码 -> 验证回滚」五个环节间高频切换，人工在多个控制台之间复制上下文不仅拉长 MTTR（平均恢复时间），还容易在高压环境下误改生产配置或跳过回归验证。

`sre-closed-loop` 将可观测性告警处理、根因推理与补丁交付沉淀为标准的 **4-Bot 协同 DAG**：

1. **只读采集隔离风险**：通过观测云 Owl（`dsh-connector-owl`）与 VictoriaMetrics / Prometheus（`dsh-connector-otel-prom`）拉取最近 30 分钟错误率、P99 延迟与异常日志，结合 `/deja` 历史变更与 SLO 运行手册对齐基线偏差。
2. **证据链驱动根因归因**：基于可观测证据精确定位疑似故障文件、最近发布变更与影响半径，避免无根据猜测。
3. **隔离 `worktree` 最小修复**：在独立 Git `worktree` 中实施最小作用域补丁并跑通单元测试与回归校验，不污染主分支工作区。
4. **人工闸门与发布后巡检**：所有主干合入、Playbook 下发与生产放行均停在 `Gatekeeper` 人工确认前；放行后衔接 15 分钟自动回归巡检确认恢复。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 发行版配置值 |
| :--- | :--- |
| `id` | `sre-closed-loop` |
| `category` | `sre`（中文：`SRE 闭环` / 英文：`SRE Ops`） |
| `badgeZh` / `badgeEn` | `4-Bot 闭环` / `4-Bot Loop` |
| `titleZh` | `观测驱动 SRE 自动闭环` |
| `titleEn` | `Observability-Driven SRE Closed-Loop` |
| `summaryZh` | `联动观测云 Owl、OTel/Prometheus 与工作台分析，自动完成异常采集、根因归因、最小补丁修复与人工放行回归。` |
| `summaryEn` | `Coordinate Owl, OTel/Prometheus, and analytics to triage anomalies, isolate root cause, craft minimal PRs, and gate production rollout.` |
| `deliverableZh` | `根因定位报告 + 最小修复 PR + 回归验证证据` |
| `deliverableEn` | `Root Cause Report + Minimal Fix PR + Regression Evidence` |
| `hasHumanGate` | `true`（强制启用人工审批闸门） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Inspector["1. Inspector (观测采集 · 严格只读)"] --> Triage["2. Triage (根因归因 · 严格只读)"]
    Triage --> Fixer["3. Fixer (最小修复 · 隔离 worktree)"]
    Fixer --> Gatekeeper["4. Gatekeeper (人工闸门 · 审批放行)"]
    Gatekeeper -. "获批后合入 PR / 触发发布并执行 15m 回归巡检" .-> Verify["生产恢复验收 (SLO / Error Budget)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `inspector` | `Inspector (观测采集)` / `Inspector (Telemetry)` | **严格只读** | 通过 `dsh-connector-owl` 与 `dsh-connector-otel-prom` 采集最近 30 分钟错误率、P99 延迟与异常日志，结合 `dsh-workbench-analytics` 与基线指标输出偏差报告。 |
| `triage` | `Triage (根因归因)` / `Triage (RCA)` | **严格只读** | 交叉关联 `Inspector` 证据、`observability.svc.plus` 运行手册、`gitops` 配置基线与 `/deja` 历史变更，定位根因文件、依赖回归与影响面，给出可验证假设清单。 |
| `fixer` | `Fixer (最小修复)` / `Fixer (Patch PR)` | **隔离 `worktree` 读写** | 仅在独立 `playbooks` worktree 中应用最小补丁修复，补齐单元测试与本地回归校验，输出完整 diff 与测试命令证据。 |
| `gatekeeper` | `Gatekeeper (人工闸门)` / `Gatekeeper (Human Gate)` | **人工审批闸门前置** | 汇总根因报告、测试输出、回滚步骤与风险等级，在任何主干合入或生产发布前暂停等待人工确认；获批后完成线上回归验证。 |

> [!IMPORTANT]
> **高风险写操作红线**：`Inspector` 与 `Triage` 全程禁止写操作；`Fixer` 仅允许在隔离 `worktree` 提交变更草案；PR 合并、生产 Playbook 执行或集群变更必须由人类在 `Gatekeeper` 明确放行后执行。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

### 4.1 核心默认必选（`required: true`，100% 开源免费）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 费用 / 运行说明 |
| :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 4-Bot DAG 编排、角色上下文隔离与协作面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |

### 4.2 推荐协同插件（开源免费，按观测栈与面板按需启用）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 说明与降级边界 |
| :--- | :--- | :--- | :--- | :--- |
| `@ai-workspace-lab/dsh-sre-agent-loop` | SRE 闭环事件接入、告警风暴去重与 RCA 归档 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-sre-agent-loop | 开源免费独立插件，内置 `alert-oncall` / `ops-rca` / `sre-incident-loop` 能力 |
| `@ai-workspace-lab/dsh-workbench-analytics` | 工作台会话负荷与历史异常上下文分析 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-workbench-analytics | 开源免费独立插件，纯 Host 侧只读汇总 |
| `@ai-workspace-lab/dsh-connector-owl` | 观测云 Owl 只读连接器（DQL 校验 + Vault KV v2 凭据解析） | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-owl | 开源免费；连接观测云工作空间时需配置只读凭据，未接入时可仅保留 PromQL 链路 |
| `@ai-workspace-lab/dsh-connector-otel-prom` | OTel / Prometheus / VictoriaMetrics / Loki / Alertmanager 连接器 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-otel-prom | 开源免费；配合 Vault KV v2 读取只读查询端点 |
| `dsh-deja` | 跨会话历史根因与排障记忆检索（`/deja`） | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |
| `dsh-slack` | Slack Socket Mode 审批通知与 Thread 镜像通道（可选） | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，已内置于 XWorkmate，未配置时回落至本地会话面板 |

---

## 五、依赖账单：Skills（开源免费优先）

| Skill Name | 必选标记 | 定位与职责 | 许可证 & 版权归属 | 上游地址 |
| :--- | :---: | :--- | :--- | :--- |
| `owl-diagnostics` | `required: true` | 观测云 `owl` CLI 规范、DQL 命名空间校验与只读取证报告 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `observability-slo-and-alerting` | 推荐 | SLI/SLO 错误预算评估、告警收敛与发布后观测验证 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/observability-slo-and-alerting`） |
| `incident-response-and-change-management` | 推荐 | 生产故障分级、变更冻结、止损恢复与无指责复盘规范 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/incident-response-and-change-management`） |
| `harness-workflow` | 推荐 | 工程闭环、小步快跑与验证门禁核心工作流 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/harness-workflow`） |

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `observability` | 可观测规则仓 / Observability Repo | `observability.svc.plus` | `primary` | `true` |
| `gitops` | GitOps 配置仓 / GitOps Config Repo | `gitops` | `reference` | `true` |
| `playbooks` | 修复 Playbooks / Repair Playbooks | `playbooks` | `worktree` | `false` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['sre-closed-loop']`）

| 维度 | 配置项 ID | 详细契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `sre-slo-runbooks` | SLO 与故障排障手册（`sourceHint: observability.svc.plus/runbooks`, `scope: shared`, `readOnly: true`） |
| | `deja-sre-history` | `/deja` 历史根因与变更记录（`sourceHint: dsh-deja`, `scope: local`, `readOnly: false`） |
| **2. 自动化 (`automations`)** | `sre-post-deploy-verify` | 发布后 15 分钟回归巡检（`schedule: */15 * * * *`, `owner: xworkmate`, `mode: read-only`） |
| **3. 任务接入 (`taskIngestions`)** | `owl-incident-alert` | 观测云 P1/P2 告警聚合（`source: Beakro / Owl`, `triggerType: alert`, `targetHint: Inspector`） |
| | `alertmanager-webhook` | Alertmanager 异常事件接入（`source: VictoriaMetrics / Alertmanager`, `triggerType: webhook`） |
| **4. Skills (`requiredSkills`)** | — | `owl-diagnostics`（必选）、`observability-slo-and-alerting`、`incident-response-and-change-management`、`harness-workflow` |
| **5. MCP 服务 (`mcpServices`)** | `dsh-connector-owl` | 观测云 Owl（`endpoint: https://beakro.guance.com/`, `authRef: Vault KV v2`, `readOnly: true`, `required: true`） |
| | `dsh-connector-otel-prom` | VictoriaMetrics / PromQL（`endpoint: dsh-connector-otel-prom`, `authRef: Vault KV v2`, `readOnly: true`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-sre-thread` | XWorkmate 会话 + Slack `#finops`（`provider: slack`, `target: #finops`, `botIdentity: @XWorkmate FinOps`, `mode: Socket Mode (dsh-slack)`, `authRef: DSH_SLACK_TOKEN`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与闸门 | `Inspector (只读采集) -> Triage (根因定位) -> Fixer (worktree 补丁) -> Gatekeeper (人工放行)`；开启 `threadIsolation: true`、`mentionOnly: true`、`maxBotRelays: 4`；合入主干或发布生产前必须人工确认回滚与回归证据。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板与 `CURATED_AGENT_TEAM_SCENARIOS` 中的 `sre-closed-loop` 定义保持一致，可直接复制或通过 XWorkmate Bot 团队一键启动：

* **中文启动模板（`promptZh`）**：
  > 请作为 AgentTeams Captain 启动「SRE 4-Bot 运维闭环」协同树，按严格 4-Bot DAG 执行：
  > 1. **Inspector（只读）**：通过 `dsh-connector-owl` 与 `dsh-connector-otel-prom` 拉取最近 30 分钟错误率、P99 延迟与异常日志，结合 `dsh-workbench-analytics` 输出基线偏差；
  > 2. **Triage（只读）**：基于 Inspector 证据定位根因文件、依赖变更与影响面，给出可验证的假设清单；
  > 3. **Fixer（worktree 隔离）**：在独立 worktree 中完成最小补丁修复并补齐单元测试与回归验证；
  > 4. **Gatekeeper（人工审批闸门）**：汇总测试结果、回滚步骤与风险等级，在任何合入主干或生产发布前停在人工确认闸门，等待确认后再做线上回归验收。

* **英文启动模板（`promptEn`）**：
  > Act as AgentTeams Captain and launch the "SRE 4-Bot Closed-Loop" DAG:
  > 1. **Inspector (read-only)**: gather recent 30m error rates, P99 latency, and logs via `dsh-connector-owl` and `dsh-connector-otel-prom`, plus baseline variance from `dsh-workbench-analytics`;
  > 2. **Triage (read-only)**: pinpoint root cause files, commit regressions, and blast radius from Inspector evidence;
  > 3. **Fixer (isolated worktree)**: apply the minimal fix and run unit + regression tests;
  > 4. **Gatekeeper (Human Approval Gate)**: summarize verification results and rollback steps, pause for explicit human approval before any merge or production rollout, then verify recovery.

---

## 八、落地验收门禁与安全红线

### 8.1 落地验收门禁

1. **只读采集校验**：`Inspector` 与 `Triage` 查询 `owl` DQL 前必须先执行 `owl.data.show_dql_namespace` 与 `owl.data.check_dql`，校验查询时间窗与 `success` 字段，禁止以 shell 退出码 `0` 直接推断查询成功。
2. **隔离补丁门禁**：`Fixer` 产物必须限定在 `playbooks` 隔离 `worktree` 内，附带真实测试命令输出与最小变更 diff，严禁跨仓直改 `observability.svc.plus` 或 `gitops` 只读参考仓。
3. **发布后回归门禁**：人工放行后须触发 `sre-post-deploy-verify`（`*/15 * * * *` 只读巡检），确认错误率与 P99 延迟回落至基线后方可关闭故障单。

### 8.2 安全红线

* **凭据零明文**：`Vault KV v2` 与 `DSH_SLACK_TOKEN` 仅通过 Host 托管凭据注入，严禁在会话输出、RCA 报告或提交记录中回显密钥或 Bearer Token。
* **Fail-Closed 审批边界**：未获人类明确确认前，严禁自动合入 PR、推送生产 Tag 或下发集群变更命令；Slack 通知通道仅作状态镜像，不可绕过 XWorkmate 本地审批闸门。
* **接力深度防失控**：强制 `threadIsolation: true`、`mentionOnly: true` 与 `maxBotRelays: 4`，阻断多 Bot 无限互 `@` 触发告警风暴。
