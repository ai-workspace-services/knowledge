---
title: 场景白皮书（engineering）：多仓 PR 联合评审 & 安全门禁（multi-repo-pr-review）
description: XWorkmate 第 3 个通用 AgentTeams 内置场景技术白皮书：围绕多仓接口契约一致性、密钥与越权安全审计、静态分析与测试回归，构建 4-Bot 并行只读评审与人工合入放行闭环。
slug: xworkmate-dsh-distro-scenario-engineering-multi-repo-pr-review
lang: zh
tags:
  - xworkmate
  - agent-teams
  - engineering
  - code-review
  - multi-repo
  - security-gate
  - github-mcp
  - whitepaper
---

# 场景白皮书（`engineering`）：多仓 PR 联合评审 & 安全门禁（`multi-repo-pr-review`）

> [!NOTE]
> 本文档为 **XWorkmate 第 3 个通用 AgentTeams 场景（已合入代码实现）** 的参考技术白皮书，所属分类为 **`engineering`（工程协同 / Engineering）**。
> 场景定义单源来自 `agent-teams-catalog.ts` 与 `scenario-config-dimensions.ts`，全部默认与扩展依赖均为 **MIT 开源免费协议**。

---

## 一、背景与场景定位

在微服务、客户端壳层与插件分离的多仓库架构（例如桌面客户端主仓 `xworkmate-app`、托管网桥 `xworkmate-bridge` 与连接器核心 `dsh-connectors`）中，单次特性交付往往跨越多份代码仓库。传统单一仓库的 PR Review 存在三大盲区：

1. **跨仓契约漂移（Contract Drift）**：接口字段、RPC 载荷或类型定义在 A 仓改版后，B/C 仓仍按旧契约消费，单仓 CI 全绿但联合联调直接崩溃。
2. **安全基线与凭据边界漏检**：环境变量透传、Token 落盘、默认配置越权或未经审批的权限放宽分散在不同 PR Diff 中，人工逐行核查极易遗漏。
3. **测试回归与溯源割裂**：缺少统一的分级阻塞单（`P0/P1/P2`）以及从 Issue 到各仓 PR、验证命令输出的可审计闭环。

`multi-repo-pr-review` 通过 **3 路并行只读审计 + 1 道人工审批放行闸门（4-Bot DAG）**，在合并前自动拉齐架构边界、安全基线与测试证据，并强制要求人工确认后方可执行合入。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 契约配置值 |
| :--- | :--- |
| `id` | `multi-repo-pr-review` |
| `category` | `engineering`（中文：`工程协同` / 英文：`Engineering`） |
| `badgeZh` / `badgeEn` | `多仓评审` / `Multi-Repo PR` |
| `titleZh` | `多仓 PR 联合评审 & 安全门禁` |
| `titleEn` | `Multi-Repo PR Review & Security Gate` |
| `summaryZh` | `并行评审关联仓库代码变更、依赖契约与安全红线，输出分级风险单并在合并前触发人工确认。` |
| `summaryEn` | `Review cross-repo diffs, contract alignment, and security baselines in parallel, producing severity-ranked findings before merge approval.` |
| `deliverableZh` | `分级风险清单 (P0/P1/P2) + 安全基线检查单 + 可合并结论` |
| `deliverableEn` | `Severity Findings (P0/P1/P2) + Security Checklist + Merge Verdict` |
| `hasHumanGate` | `true`（强制启用合并前人工审批闸门） |
| `source` | `curated`（内置精选场景 #3） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Trigger["GitHub PR Diff / 本地变更触发"] --> Diff["1. diff-reviewer (架构评审 · 只读)"]
    Trigger --> Sec["2. sec-auditor (安全审计 · 只读)"]
    Trigger --> Test["3. test-verifier (测试回归 · 只读)"]
    Diff --> Gate["4. release-gate (人工放行 · 汇总 P0/P1/P2)"]
    Sec --> Gate
    Test --> Gate
    Gate -. "人工确认通过后执行 Merge" .-> Merge["多仓 PR 安全合入主干"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文标签 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `diff-reviewer` | `Diff-Reviewer (架构评审)` / `Diff-Reviewer (Arch)` | **严格只读** | 核查当前主仓及关联参考仓变更的模块边界、RPC/API 契约兼容性、向后兼容收敛情况以及死代码或重复逻辑。 |
| `sec-auditor` | `Sec-Auditor (安全审计)` / `Sec-Auditor (Security)` | **严格只读** | 审计密钥/Token 注入边界、静态配置默认值、认证鉴权链路、最小权限原则与潜在越权风险。 |
| `test-verifier` | `Test-Verifier (测试回归)` / `Test-Verifier (Tests)` | **只读代码 + 运行测试** | 执行静态分析（`typecheck` / `lint`）、关键单元测试与集成验证套件，记录真实命令输出并标出覆盖率缺口。 |
| `release-gate` | `Release-Gate (人工放行)` / `Release-Gate (Human Gate)` | **人工审批闸门** | 汇总前序三路结果，按 `P0`（阻塞合入）/ `P1`（建议修复）/ `P2`（优化项）输出安全基线检查单与可合并结论；未获人工明确签字前严禁执行 Merge。 |

> [!IMPORTANT]
> **只读评审与闸门纪律**：本场景绑定工作区全部设为 `readOnly: true`，3 个前置审核 Bot 不得私自修改源码或直接向远端推送提交；任何 PR 合并动作必须在 `Release-Gate` 经人工确认后方可执行。

---

## 四、插件与 Skills 依赖清单（开源免费优先）

### 4.1 插件依赖（Plugins）

| 插件 Name | 标记 | 定位 | 许可证 & 版权归属 | 上游 / 镜像仓库 | 费用说明 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | `required: true` | 4-Bot 编排与并行协作面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-connectors` | 推荐 | GitHub PR / CI 状态与远端 MCP 连接器 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connectors | 开源免费，已内置于 XWorkmate |
| `dsh-deja` | 推荐 | 跨会话历史评审决策、已踩坑模式与团队约定检索 | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |

### 4.2 必备技能（Skills）

| Skill Name | 标记 | 核心约束内容 | 许可证 & 版权归属 | 上游归档位置 |
| :--- | :---: | :--- | :--- | :--- |
| `project-development-standard` | `required: true` | 分支命名、PR 目标分支、脏工作树处理、跨仓联动与 Tag 规范 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/project-development-standard`） |
| `ai-agent-collaboration-standard` | `required: true` | 仓库发现、权限边界、PR/部署与破坏性操作人机协作纪律 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/ai-agent-collaboration-standard`） |
| `issue-pr-traceability-standard` | 推荐 | Issue → 分支 → Commit → PR → CI 双向溯源链与跨仓扇出约束 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/issue-pr-traceability-standard`） |

---

## 五、工作区绑定与 7 维场景配置契约

### 5.1 绑定工作区（`workspaces`）

| Workspace ID | 中文 / 英文标签 | 路径提示 (`pathHint`) | 角色 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `xworkmate-app` | XWorkmate 主仓 / XWorkmate App | `xworkmate-app` | `primary` | `true` |
| `xworkmate-bridge` | Bridge 网关仓 / Bridge Repo | `xworkmate-bridge` | `reference` | `true` |
| `dsh-connectors` | 连接器核心仓 / Connectors Repo | `dsh-connectors` | `reference` | `true` |

### 5.2 7 维场景配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['multi-repo-pr-review']`）

| 维度 | 配置项 ID | 契约详情 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `repo-agents-standards` | 多仓 `AGENTS.md` 与安全基线（`sourceHint: xworkmate-app/AGENTS.md`, `scope: local`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `pr-gate-audit` | PR 变更合入前人工触发评审（`schedule: manual`, `owner: xworkmate`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `github-pr-events` | GitHub PR Diff 与 CI 状态接入（`source: dsh-connectors (GitHub)`, `triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | `project-development-standard`（必选）、`ai-agent-collaboration-standard`（必选）、`issue-pr-traceability-standard`（推荐） |
| **5. MCP 服务 (`mcpServices`)** | `github-mcp` | GitHub MCP（`endpoint: https://api.githubcopilot.com/mcp/`, `authRef: GITHUB_TOKEN / OIDC`, `readOnly: true`, `required: true`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-pr-review-thread` | XWorkmate PR 评审会话（`provider: dsh`, `target: xworkmate-session`, `mode: Local / Bridge /acp/rpc`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与闸门策略 | 拓扑：`Diff-Reviewer + Sec-Auditor + Test-Verifier -> Release-Gate (人工放行)`；`threadIsolation: true`，`maxBotRelays: 3`；审批闸门：`P0/P1 安全与回归测试全绿后人工确认合入` |

---

## 六、中英文可复用启动 Prompt 模板

* **中文启动模板（`promptZh`）**：
  > 请启动「多仓 PR 联合评审 & 安全门禁」AgentTeams 团队：
  > 1. Diff-Reviewer：检查当前工作区及关联仓库变更的模块边界、接口契约兼容性与死代码/重复逻辑；
  > 2. Sec-Auditor：核对密钥/Token 边界、权限控制、配置默认值与潜在越权风险；
  > 3. Test-Verifier：运行静态分析与关键测试套件并核实覆盖率缺口；
  > 4. Release-Gate（人工放行）：按 P0/P1/P2 汇总阻塞项与验证命令结果，等待人工确认后才执行合并操作。

* **英文启动模板（`promptEn`）**：
  > Launch the "Multi-Repo PR Review & Security Gate" AgentTeams workflow:
  > 1. Diff-Reviewer: inspect architecture boundaries, contract compatibility, and dead/duplicate code across touched repos;
  > 2. Sec-Auditor: verify credential handling, auth boundaries, permissions, and config safety;
  > 3. Test-Verifier: run static analysis and targeted test suites and identify coverage gaps;
  > 4. Release-Gate (Human Approval): summarize P0/P1/P2 findings and verification output, requiring human sign-off before merge.

---

## 七、落地验收门禁与安全红线

1. **零自动合入红线**：`hasHumanGate: true` 为强制约束。只要存在未关闭的 `P0` 阻塞项、测试失败或未验证变更，`Release-Gate` 必须输出「不予合并（Block Merge）」，严禁绕过确认直接 `gh pr merge`。
2. **工作区只读与隔离保障**：主仓与参考仓在评审阶段保持 `readOnly: true`，`maxBotRelays` 上限为 `3`，防止多 Bot 在会话中无限接力或意外改写未提交改动。
3. **凭据与证据可核验**：GitHub MCP 仅以 `readOnly: true` 拉取 PR Diff 与 CI 状态，鉴权凭据统一由 `GITHUB_TOKEN / OIDC` 注入；所有报告中的文件路径、测试命令输出与覆盖率结论必须来自当次真实工具执行结果，禁止臆测与脱敏遗漏。
