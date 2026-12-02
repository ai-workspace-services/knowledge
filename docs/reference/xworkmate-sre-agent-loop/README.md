---
title: XWorkmate 可组合 SRE / OPS / Alert / CodeAgent 闭环插件规划总览
description: 基于开源通用事实标准、全独立可选插件（builtIn false）与 Vault Server KV v2 凭据托管的 4-Bot 观测驱动研发运维闭环规划总览。
slug: xworkmate-sre-agent-loop-readme
lang: zh
date: 2026-12-02
status: proposed-not-applied
tags:
  - xworkmate
  - deepseek-harness
  - dsh
  - agent-teams
  - sre
  - acp
  - mcp
  - owl
  - vault
  - reference
---

# XWorkmate 可组合 SRE / OPS / Alert / CodeAgent 闭环插件规划总览

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。本目录定义依托 XWorkmate DSH 发行版（`@deepseek-ai/dsh@0.2.2-rc.5`）与已有生态插件的**目标演进架构、协议契约、Vault KV v2 凭据路径及分阶段实施路线**。文中所有新插件仓库、AgentTeams `profiles` 模板与 Vault 路径均为设计规范，**不代表已完成开发或生产验收**；文中示例配置均不含真实凭据、真实 Token 或本机路径。

---

## 一、规划背景与闭环定位

在完成 [XWorkmate DeepSeek Harness 发行版架构](../xworkmate-dsh-distro/README.md) 及独立可选工作台插件 `@ai-workspace-lab/dsh-workbench-analytics`（含 `工作台 -> 任务看板` 与 `连接器 -> GitHub` 同步）之后，下一步演进目标是把**「观测发现 → 分诊定位 → 并行修复 → 评审发布 → 生产运行 → 数据回流」**的 **AI-Native 研发运维闭环**，通过**完全插件化、可自由组合、非内置（`"builtIn": false`）**的方式落地到 XWorkmate：

1. **① SRE 领航员 Bot（`sre-navigator`）**：负责全局 SLO/告警总览、事件定级与任务拆解（DAG）、审批门禁，以及 PR 合并后的自动化回检调度。
2. **② OPS Bot（`ops-analyst`）**：负责只读观测查询与根因分析（RCA），通过**标准 MCP / 观测云 Owl** 关联**标准 ACP 只读 Code Agent** 产出带时间窗和证据链的结构化诊断报告。
3. **③ Alert Bot（`alert-oncall`）**：负责 On-Call 告警接收、指纹去重、抑制消噪、Runbook 预检与高危动作人工确认升级。
4. **④ CodeAgent Bot（`codeagent-fixer`）**：负责在隔离 `git worktree` 中通过**标准 ACP 协议**驱动本机 `codex`、`gemini`、`grok-build`（`grok agent stdio`）或 `antigravity` CLI 完成最小修复、实跑单测并提交 Draft PR（**严格禁止 Claude Code CLI，包括 `custom` 命令透传**）。

---

## 二、四大核心工程原则

### 1. 全部插件化、自由组合、永不内置（`builtIn: false`）
- 任何新增能力均作为独立仓库和独立可选 DSH 插件交付，**绝不写入** `xworkmate-app` 的默认 `distro.manifest.json` 或 `profile/package.json`。
- 零修改上游 `@deepseek-ai/dsh*` 与 `@nanmicoder/dsh-agent-teams` 内核；插件之间禁止 `package.json` 强依赖，全部通过 Cordis `ctx.inject([...])` 进行**可选服务发现与优雅降级**。

### 2. 事实标准优先，零厂商锁定
- **工具接入**：**MCP**（Model Context Protocol，JSON-RPC 2.0），与 `@ai-workspace-lab/dsh-connectors` 现有 `mcp-bridge` 对齐。
- **本地 CLI 协同**：**ACP**（Agent Client Protocol，JSON-RPC 2.0 over stdio），一套协议同时适配 Codex CLI（`codex-acp`）、Gemini CLI（`gemini-acp`）、Grok-build CLI（`grok-build-acp` / `grok agent stdio`）等本地编程代理；**严格禁止 Claude Code CLI（包括通过 `custom` 命令调用）**。
- **可观测性与告警**：**OpenTelemetry（OTLP）** 语义约定、**PromQL / LogQL / TraceQL**、**Prometheus Alertmanager Webhook v4**、**CloudEvents 1.0**；同时通过薄适配器无痛复用观测云 **Owl CLI**（`owl sync/show/exec`）与官方 `owl-diagnostics` Skill。
- **知识与规程**：**Agent Skills 开放规范（`SKILL.md`）**，一份排障与值守规范同时被 DSH Bot 与本地 CLI 消费。
- **代码与调度**：**`git worktree`** + 标准 Git Forge API（GitHub / GitLab / Gitea）+ **5 段 Cron / RFC 5545 RRULE**。

### 3. 凭据统一由 Vault Server KV v2 托管
- 所有观测系统 Token/API Key（含 Owl CLI 换绑后的凭据）、Webhook HMAC 密钥、Git Forge 自动化凭据**全部写入 Vault Server KV v2**（沿用平台统一路径规范 `kv/<scope>/svc.plus/...`）。
- Host 侧仅按 Bot 角色分配最小只读 Policy，运行时经内存或清洗后的短期环境变量注入目标调用，**绝不落盘、绝不回传浏览器、绝不透传给不受信任的下游文档或提交到 Git**。

### 4. 三权分立与高危人审门禁
- **只读诊断（OPS Bot）≠ 值守分诊（Alert Bot）≠ 隔离修复（CodeAgent Bot）≠ 发布合入（人类审阅）**。
- 生产重启、切流、扩缩容、大范围静默告警与 `main` 合入全部强制经过人类确认，CodeAgent 默认仅提交 Draft PR。

---

## 三、端到端闭环拓扑图

```mermaid
flowchart TB
  subgraph Triggers["1. 标准触发入口"]
    AlertIn["Alertmanager v4 / CloudEvents Webhook"]
    OwlPoll["Owl 事件轮询 (owl.event.list)"]
    SchedIn["自动化任务 (dsh-schedule Cron / RRULE)"]
  end

  subgraph VaultPlane["2. Vault Server KV v2 凭据控制面"]
    VaultKV["Vault KV v2\n(kv/<scope>/svc.plus/services/sre-agent-loop/...)"]
    HostCred["DSH Host Credentials & Scrubber"]
  end

  subgraph Caps["3. 可自由组合的能力底座插件 (builtIn: false)"]
    OwlPlug["@ai-workspace-lab/dsh-connector-owl\n(Owl CLI + owl-diagnostics + MCP 桥)"]
    PromPlug["@ai-workspace-lab/dsh-connector-otel-prom\n(Prometheus / VictoriaMetrics / Loki / Tempo)"]
    AcpPlug["@ai-workspace-lab/dsh-subagent-acp\n(ACP stdio: Codex / Gemini / Grok-build CLI)"]
  end

  subgraph TeamLoop["4. AgentTeams 4-Bot 编排插件 (@ai-workspace-lab/dsh-sre-agent-loop)"]
    SRE["① SRE 领航员 Bot (Captain)"]
    Alert["③ Alert Bot (On-Call)"]
    OPS["② OPS Bot (只读 RCA)"]
    Code["④ CodeAgent Bot (worktree 修复)"]
  end

  subgraph WorkSurface["5. 工作台 · Git Forge · 回检闭环"]
    Board["@ai-workspace-lab/dsh-workbench-analytics\n(任务看板 5 列流转 · 证据归档)"]
    GitForge["@ai-workspace-lab/dsh-connectors\n(GitHub / GitLab / Gitea Issue & Draft PR)"]
  end

  VaultKV -->|按角色最小只读| HostCred
  HostCred --> OwlPlug & PromPlug & GitForge

  AlertIn & OwlPoll --> Alert
  SchedIn --> SRE
  Alert -->|收敛升级 Incident| SRE
  SRE -->|派发诊断| OPS
  SRE -->|派发修复| Code

  OPS & Alert <-->|只读 MCP / Owl| OwlPlug & PromPlug
  OPS <-->|ACP 只读分析| AcpPlug
  Code <-->|ACP worktree 写入 + 测试| AcpPlug

  SRE <-->|同步 Incident 卡片| Board
  SRE & Code <-->|Issue ↔ Draft PR| GitForge
  GitForge -.->|合并后注册延时回检| SchedIn
```

---

## 四、文档目录导航

| 文档 | 核心内容 | 状态 |
|---|---|---|
| [01-composable-plugin-architecture.md](01-composable-plugin-architecture.md) | 乐高式可组合插件矩阵（`builtIn: false`）、A/B/C/D 四类典型组合场景、Cordis 4.1 零强依赖服务发现契约与 `tsdown` 交付规范 | 规划草案 |
| [02-bot-roles-agent-teams-and-closed-loop.md](02-bot-roles-agent-teams-and-closed-loop.md) | 4 大 Bot 职责、双通道执行策略、`@nanmicoder/dsh-agent-teams` `profiles`/`toolPolicies`/`quality-gates` 编排模型、与工作台 5 列看板 / GitHub / `dsh-schedule` 闭环状态机及标准数据契约 | 规划草案 |
| [03-owl-cli-acp-bridge-and-open-standards.md](03-owl-cli-acp-bridge-and-open-standards.md) | 开源通用事实标准选型矩阵、观测云 Owl CLI + `owl-diagnostics` Skill 复用规程，以及标准 ACP 协议桥接本机 Codex / Gemini / Grok-build CLI 设计（含严格禁止 Claude Code CLI 边界） | 规划草案 |
| [04-vault-kv-credentials-security-and-roadmap.md](04-vault-kv-credentials-security-and-roadmap.md) | 基于 `cmdb-vault-paths` 规范的 Vault Server KV v2 路径与字段合同、最小权限 Policy、运行时凭据交付规则、安全红线及 Step 0 + Phase 1–4 实施路线图 | 规划草案 |
| [05-step-by-step-owl-xworkmate-sre-closed-loop-guide.md](05-step-by-step-owl-xworkmate-sre-closed-loop-guide.md) | 观测云 Owl CLI（`v1.10.0`）+ XWorkmate 4 个独立可选插件的 Step-by-Step 部署配置手册、排障指南与 Agent Teams（`TC-01`–`TC-10`）验证测试套件 | 已落地实施指南 |

---

## 五、关联基线文档

- [XWorkmate DSH 发行版工程参考总览](../xworkmate-dsh-distro/README.md)
- [CMDB 多云采集与数据库 Vault 路径规划](../cmdb-vault-paths.zh.md)
- [多云资源三档权限、IAM 与 Vault 安全集成及 Shared CMDB 技术规范白皮书](../multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md)
- [Infrastructure-MCP-Server 部署、集中式可观测性、CMDB 与 QMD 记忆系统交付全景技术规范](../infrastructure-mcp-observability-cmdb-qmd-delivery-spec.zh.md)
