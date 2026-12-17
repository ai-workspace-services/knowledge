---
title: 场景白皮书（finops）：FinOps 多云成本归因与协作闭环（finops-cost-governance）
description: XWorkmate 第 8 个通用 AgentTeams 场景技术白皮书：围绕 MCP 服务（OpenCost / Beakro obsyAgentTeams）、本地 CLI 工具（vault / aws / kubectl / owl）与 ACP 多 Agent 协同的 4-Bot FinOps 闭环、7 维配置与全开源免费优先依赖清单。
slug: xworkmate-dsh-distro-scenario-finops-finops-cost-governance
lang: zh
tags:
  - xworkmate
  - agent-teams
  - finops
  - opencost
  - aws-cur2
  - athena
  - vault
  - acp
  - whitepaper
---

# 场景白皮书（`finops`）：FinOps 多云成本归因与协作闭环（`finops-cost-governance`）

> [!NOTE]
> 本文档为 **XWorkmate 第 8 个通用 AgentTeams 场景（已内置接入目录）** 的落地技术白皮书，所属分类为 **`finops`（FinOps 成本 / FinOps）**。
> 全场景围绕 **MCP 数据面 + 本地安全 CLI 执行面 + ACP 多智能体协同** 三大核心构建，默认遵循**只读采数先行、IaC 草案隔离 `worktree`、生命周期与 PR 合并强制人工放行**的安全契约。

---

## 一、背景与场景定位

多云与混合集群（Kubernetes Homelab + AWS + 观测云）环境下的成本治理，难点从来不是「拉一张总账单」，而是把孤立的账单金额精确拆解到具体 Namespace、工作负载、存储快照与废弃资源，并形成可执行的 IaC / Lifecycle 回收 PR：

1. **多源口径割裂**：Kubernetes Pod 成本在 OpenCost，云账单明细在 AWS CUR 2.0 / Athena，预算告警与资源实时状态在观测云与 `kubectl`。
2. **凭据与权限敏感**：成本核对涉及 Vault、AWS Billing、K8s 集群与资源清理，必须保证 CLI 调用零明文泄露，且不能让 Agent 未经审批直接删除磁盘或修改 S3/EBS Lifecycle。
3. **跨环境离线韧性**：当本地工作站（如 Mac Home-Lab）离线时，云端观测面仍需保留只读账单分析能力并显式标出本地执行缺口。

`finops-cost-governance` 将上述链路沉淀为三大技术支柱驱动的 **4-Bot 协同闭环**：

* **支柱 1 · MCP 数据面**：直连 OpenCost MCP（`https://opencost.svc.plus/mcp`）、Beakro / Guance `obsyAgentTeams` MCP（`https://agent-api.guance.com/mcp`）与观测云 Owl / VictoriaMetrics。
* **支柱 2 · 本地 CLI 工具面**：在本地 Shell 中安全调用 `vault`、`aws`（Athena `opencost.cur2`）、`kubectl`、`owl` 核对实机资源与快照状态。
* **支柱 3 · ACP 多智能体协同**：通过 ACP 协同 Antigravity、Claude Code 等异构智能体完成多云成本归因、ROI 排序与 `iac_modules` 草案生成（可选接入 Slack `#finops` 同频道 `@mention` + 单 Thread 留痕）。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 发行版配置值 |
| :--- | :--- |
| `id` | `finops-cost-governance` |
| `category` | `finops`（中文：`FinOps 成本` / 英文：`FinOps`） |
| `badgeZh` / `badgeEn` | `FinOps 闭环` / `FinOps Loop` |
| `titleZh` | `FinOps 多云成本归因与协作闭环` |
| `titleEn` | `FinOps Multi-Cloud Cost Attribution & Agent Loop` |
| `summaryZh` | `核心围绕 1) MCP 服务（OpenCost / Beakro obsyAgentTeams）、2) 本地 CLI 工具调用（vault / aws / kubectl / owl）、3) ACP 多 Agent 协同（可选接入 Slack #finops Thread 审批）。` |
| `summaryEn` | `Built on three core pillars: 1) MCP services (OpenCost / Beakro obsyAgentTeams), 2) local CLI tools (vault / aws / kubectl / owl), and 3) ACP multi-agent calls, with Slack #finops channels optional.` |
| `deliverableZh` | `多云成本归因报告 + CUR 2.0 对账单 + IaC/Lifecycle 草案 + 人工审批留痕` |
| `deliverableEn` | `Multi-Cloud Cost Report + CUR 2.0 Reconciliation + IaC/Lifecycle Draft + Approval Log` |
| `hasHumanGate` | `true`（强制启用人工审批闸门） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Guance["1. @finops-guance (观测云账单/告警 · 云端 7x24 只读)"] --> Agy["2. @finops-agy (OpenCost / Athena / CLI 核对)"]
    Agy --> Gpt["3. @finops-gpt (多云成本归因与 ROI 决策)"]
    Gpt --> GrokBuild["4. @finops-grok-build (IaC / Lifecycle 草案 · worktree)"]
    GrokBuild --> Gate["人工审批闸门 (XWorkmate 放行 / Slack #finops 可选留痕)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `finops-guance` | `@finops-guance (观测云账单/告警)` / `@finops-guance (Owl Telemetry)` | **云端严格只读** | 负责 7×24 监听观测云预算/账单超限告警，通过 `obsyAgentTeams` MCP 与 Owl 开展云端只读排查；在本地工作站离线时兜底提供云侧分析并标注本地执行缺口。 |
| `finops-agy` | `@finops-agy (OpenCost / Athena / PR)` / `@finops-agy (OpenCost / CUR2)` | **只读采数 + 账单对账** | 调用 OpenCost MCP 与本地 `vault` / `aws`（Athena `opencost.cur2`） / `kubectl` / `owl` CLI，完成 K8s 成本、CUR 2.0 账单与实机快照状态核对。 |
| `finops-gpt` | `@finops-gpt (多云成本归因与决策)` / `@finops-gpt (Cost Attribution)` | **只读分析 + 决策建议** | 结合 `docs/finops/cost-attribution-spec.md` 与 `/deja` 历史优化记录，完成多云成本分摊归因、闲置资源识别与节省 ROI 排序。 |
| `finops-grok-build` | `@finops-grok-build (IaC / Lifecycle 草案)` / `@finops-grok-build (IaC Drafts)` | **隔离 `worktree` 草案 + 人工闸门** | 在 `iac_modules` 隔离 `worktree` 与 `gitops` 中生成 Terraform / Lifecycle 回收与缩容草案，并停在 XWorkmate 人工审批闸门等待确认后再改配置或合入 PR。 |

> [!IMPORTANT]
> **高风险写操作红线**：所有 CLI 采集命令必须保持只读与零凭据回显；任何删除快照、缩容实例、修改 S3/EBS Lifecycle 或合入 IaC PR 的写操作，必须由人类在 XWorkmate 确认放行（可选在 Slack `#finops` 单 Thread 留痕），严禁 Bot 跨线程或自审批执行。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

### 4.1 核心默认必选（`required: true`，100% 开源免费）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 费用 / 运行说明 |
| :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 4-Bot 协同编排、Thread 隔离与接力上限控制 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-connectors` | MCP 连接器核心（OpenCost / Beakro / Vault / Cloud） | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connectors | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-subagent-antigravity` | ACP 子智能体调度器（对接 `agy` CLI） | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-subagent-antigravity | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-connector-owl` | 观测云 Owl 只读连接器与 Vault KV v2 集成 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-owl | 开源免费，负责观测云账单与监控取证 |

### 4.2 推荐协同插件（开源免费，按需启用）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游仓库 | 说明与降级边界 |
| :--- | :--- | :--- | :--- | :--- |
| `@deepseek-ai/dsh-subagent-claude-code` | ACP / Claude Code 子智能体扩展 | **MIT** · `Copyright (c) 2026 DeepSeek` | https://github.com/deepseek-ai/deepseek-harness | 开源免费，已内置于 XWorkmate，用于多模型成本归因与代码草案协同 |
| `@ai-workspace-lab/dsh-connector-otel-prom` | VictoriaMetrics / PromQL 指标利用率核验 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connector-otel-prom | 开源免费，用于校验 CPU/内存实际水位与闲置判据 |
| `dsh-slack` | Slack `#finops` 同频道 `@mention` 通知与审批镜像（可选） | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，已内置于 XWorkmate；未配置时仅在 XWorkmate 本地工作台完成闭环 |

---

## 五、依赖账单：Skills（开源免费优先）

| Skill Name | 必选标记 | 定位与职责 | 许可证 & 版权归属 | 上游地址 |
| :--- | :---: | :--- | :--- | :--- |
| `aws-billing-and-cost-management` | `required: true` | AWS 账单分析、CUR/Athena 查询、Savings Plans / Compute Optimizer 建议 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `capacity-cost-and-resource-lifecycle` | `required: true` | 容量评估、成本归属、快照/保留 IP 管理与资源安全退场规范 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/capacity-cost-and-resource-lifecycle`） |
| `owl-diagnostics` | 推荐 | 观测云 `owl` CLI 规范与 DQL 只读查询护栏 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `secrets-identity-and-access-governance` | 推荐 | Vault 策略、OIDC 最小权限、凭据零明文与隔离边界治理 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/secrets-identity-and-access-governance`） |

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `gitops` | GitOps 声明仓 / GitOps Declarations | `gitops` | `primary` | `false` |
| `iac-modules` | IaC / Lifecycle 模块 / IaC / Lifecycle Modules | `iac_modules` | `worktree` | `false` |
| `observability` | 观测与成本规则仓 / Observability & Cost Rules | `observability.svc.plus` | `reference` | `true` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['finops-cost-governance']`）

| 维度 | 配置项 ID | 详细契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `finops-cost-spec` | FinOps 成本口径与分摊规范（`sourceHint: docs/finops/cost-attribution-spec.md`, `scope: shared`, `readOnly: true`） |
| | `aws-cur2-schema` | AWS CUR 2.0 / Athena 口径手册（`sourceHint: opencost.cur2`, `scope: cloud`, `readOnly: true`） |
| | `deja-finops-memory` | `/deja` 历史成本优化与审批决策库（`sourceHint: dsh-deja`, `scope: local`, `readOnly: false`） |
| **2. 自动化 (`automations`)** | `finops-daily-patrol` | 每日多云成本与账单异常巡检（`schedule: 0 9 * * *`, `owner: beakro`, `mode: read-only`） |
| | `finops-weekly-idle-audit` | 每周闲置资源 & 快照清理草案（`schedule: 0 10 * * 1`, `owner: xworkmate`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `guance-billing-alert` | 观测云账单/预算超限告警（`source: Beakro / Guance`, `triggerType: alert`, `targetHint: @finops-guance`） |
| | `slack-finops-mention` | Slack `#finops` `@mention` 线程触发（`source: dsh-slack Socket Mode`, `triggerType: mention`, `targetHint: #finops`） |
| | `opencost-anomaly-delta` | OpenCost 日环比成本激增事件（`source: opencost.svc.plus`, `triggerType: poll`） |
| **4. Skills (`requiredSkills`)** | — | `aws-billing-and-cost-management`（必选）、`capacity-cost-and-resource-lifecycle`（必选）、`owl-diagnostics`、`secrets-identity-and-access-governance` |
| **5. MCP 服务 (`mcpServices`)** | `opencost-homelab` | OpenCost Homelab MCP（`endpoint: https://opencost.svc.plus/mcp`, `authRef: Vault BasicAuth`, `readOnly: true`, `required: true`） |
| | `obsy-agent-teams` | Beakro / Guance obsyAgentTeams MCP（`endpoint: https://agent-api.guance.com/mcp`, `authRef: Vault Bearer (Guance Workspace ID)`, `readOnly: true`, `required: true`） |
| | `dsh-connector-owl` | 观测云 Owl MCP（`endpoint: https://beakro.guance.com/`, `authRef: Vault KV v2`, `readOnly: true`, `required: true`） |
| | `dsh-connector-otel-prom` | VictoriaMetrics / PromQL MCP（`endpoint: dsh-connector-otel-prom`, `authRef: Vault KV v2`, `readOnly: true`） |
| | `aws-athena-cur2` | AWS Athena（`endpoint: athena://opencost.cur2`, `authRef: AWS OIDC ReadOnly`, `readOnly: true`） |
| | `vault-server` | HashiCorp Vault 凭据面（`endpoint: https://vault.svc.plus`, `authRef: VAULT_TOKEN`, `readOnly: true`, `required: true`） |
| **6. 消息通道 (`messageChannels`)** | `slack-finops-guance` / `slack-finops-agy` / `slack-finops-gpt` / `slack-finops-grok-build` | 4 个 Bot 可选共用 `#finops`（`Beakro` / `Socket Mode (dsh-slack)` / 独立 Bot App 注入，未配置 Slack 时由 XWorkmate 本地会话承载） |
| **7. 协作拓扑 (`collaboration`)** | 编排、防环与离线降级 | `threadIsolation: true`、`mentionOnly: true`、`maxBotRelays: 3`；所有写操作经由 Slack `#finops` Thread 或 XWorkmate 本地发起确认后人工放行；本地工作站离线时由 Beakro 维持云端只读分析并显式标注本地 CLI 执行缺口。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板与 `CURATED_AGENT_TEAM_SCENARIOS` 中的 `finops-cost-governance` 定义保持一致，可直接复制或通过 XWorkmate Bot 团队一键启动：

* **中文启动模板（`promptZh`）**：
  > 请作为 AgentTeams Captain 启动「FinOps 多云成本归因与协作闭环」（三大核心：MCP + 本地 CLI + ACP 多智能体；Slack 频道为可选项，默认严格只读采集、写操作人工闸门）：
  > 1. **MCP 数据面（`@finops-guance` / `@finops-agy`）**：优先调用 OpenCost MCP（`https://opencost.svc.plus/mcp`）与 Beakro obsyAgentTeams MCP（`https://agent-api.guance.com/mcp`）拉取 K8s 成本、观测云告警与账单口径；
  > 2. **本地 CLI 工具调用**：通过本地 bash/zsh 调用 `vault`、`aws`（Athena `opencost.cur2`）、`kubectl`、`owl` 等 CLI 核对实机资源与快照状态，严禁打印明文凭据；
  > 3. **ACP 调用其他 Agent（`@finops-gpt` / `@finops-grok-build`）**：通过 ACP 协同 Antigravity / Codex / Claude Code 完成多云成本归因、ROI 排序与 IaC/Lifecycle 草案生成；
  > 4. **人工审批闸门（Slack 可选）**：所有修改 Lifecycle / 合 PR 的写操作先在 XWorkmate 发起人工确认（若已配置 `dsh-slack` 可选同步至 `#finops` 单 Thread 留痕）。

* **英文启动模板（`promptEn`）**：
  > Act as AgentTeams Captain and launch the "FinOps Multi-Cloud Cost Attribution & Agent Loop" (3 core pillars: MCP + Local CLI + ACP Multi-Agent; Slack channels optional, read-only first, human-gated writes):
  > 1. **MCP Data Plane (`@finops-guance` / `@finops-agy`)**: query OpenCost MCP (`https://opencost.svc.plus/mcp`) and Beakro obsyAgentTeams MCP (`https://agent-api.guance.com/mcp`) for K8s cost, alerts, and billing telemetry;
  > 2. **Local CLI Execution**: invoke local `vault`, `aws` (Athena `opencost.cur2`), `kubectl`, and `owl` CLIs cleanly in shell without echoing plaintext secrets;
  > 3. **ACP Multi-Agent Calls (`@finops-gpt` / `@finops-grok-build`)**: orchestrate Antigravity / Codex / Claude Code over ACP for multi-cloud attribution, savings ranking, and IaC/Lifecycle drafts;
  > 4. **Human Gate (Slack optional)**: wait for explicit XWorkmate human confirmation before any PR/lifecycle write (optionally mirror to Slack `#finops` when `dsh-slack` is configured).

---

## 八、落地验收门禁与安全红线

### 8.1 落地验收门禁

1. **三支柱数据一致性**：多云成本归因报告须同时标注 OpenCost MCP 口径、AWS CUR 2.0 / Athena 对账单结果与本地 `kubectl`/`owl` 实机核验时间点，存在差异时明确拆出未分摊项或同步延迟。
2. **草案隔离与可回滚**：`finops-grok-build` 产出的 IaC / Lifecycle 变更草案必须落在 `iac_modules` 隔离 `worktree` 或未合并 PR 中，附带预期月度节省估算与回滚命令。
3. **离线降级显式标识**：当本地 Shell 环境或 `opencost-homelab` 暂不可达时，由 `@finops-guance` 保持云端只读账单分析并在报告顶部标明「本地 CLI 核验未执行」。

### 8.2 安全红线

* **Vault / OIDC 零明文凭据**：调用 `vault`、`aws`、`kubectl`、`owl` 时严禁将 `VAULT_TOKEN`、BasicAuth 密码或云凭证打印到终端标准输出、Markdown 报告或 Slack Thread 中。
* **所有 MCP 默认只读**：`opencost-homelab`、`obsy-agent-teams`、`dsh-connector-owl`、`dsh-connector-otel-prom`、`aws-athena-cur2` 与 `vault-server` 全部以 `readOnly: true` 接入，禁止通过 MCP 直接触发资源销毁。
* **Slack 防环与单 Thread 审批边界**：多 Bot 共用 `#finops` 时强制 `mentionOnly: true`、`threadIsolation: true` 与 `maxBotRelays: 3`；任何 Lifecycle 修改或 PR 合并必须回流 XWorkmate 人工审批闸门放行后执行。
