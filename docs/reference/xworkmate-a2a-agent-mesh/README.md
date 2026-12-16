---
title: XWorkmate 多 Agent 跨语言协同网络与标准 A2A 服务网格架构规划总览
description: 基于 ADR-001 选型结论，定义「DSH + QMD 交互协同层」与「标准 A2A + 双语言 MCP Bridge 常驻服务网格层」两层解耦架构、6 维技术对比、Fluxgate 零信任网关及分阶段落地路线。
slug: xworkmate-a2a-agent-mesh-readme
lang: zh
date: 2026-12-16
status: proposed-not-applied
tags:
  - xworkmate
  - a2a
  - mcp
  - dsh
  - agent-teams
  - qmd
  - fluxgate
  - task-session-orchestrator
  - reference
---

# XWorkmate 多 Agent 跨语言协同网络与标准 A2A 服务网格架构规划总览

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。本目录汇总已核验的本地 DSH / QMD / `task-session-orchestrator` / Fluxgate 基线事实与面向跨语言常驻服务型 Agent 的目标架构规范。文中所有新增接口、Schema 迁移、Go/TS A2A MCP Bridge 契约、DSH Headless Worker 与 Vault 路径均为目标设计规范，**不代表已完成开发或生产验收**；文中示例不含任何真实密钥、Token 或本机绝对路径。

---

## 一、ADR-001：核心选型结论与架构定位

在构建覆盖本地 IDE/CLI（Antigravity、Codex、OpenCode）、桌面工作台（XWorkmate / DSH）与后台多语言常驻 Agent（Go、Python/LangGraph、Google ADK、Node.js）的多 Agent 协同网络时，锁定采用**两层解耦组合方案**：

1. **Layer 1 — 交互与工作台协同层（`dsh AgentTeam` + `dsh` 插件体系 + `qmd` MCP）**：
   - **`qmd` MCP + `xworkmate-bridge`**：负责同一 Git 仓库工作树内多编码客户端之间的上下文接力（`task_resume` / `task_handoff`）、决策沉淀（`task_note`）与文件级建议锁（`task_claim` / `task_who`）。
   - **`dsh AgentTeam` 与 `dsh` 模块化生态**：依托 `dsh-agents`（小队定义与系统提示词简报）、`dsh-task-board`（宿主权威 Schema v7 五列看板、Cron 调度、防休眠、`<<<FREEZE` 冻结交接、Permission Gate 人工确认门、`spendBudgetTokens` 日消费熔断与 `record-external-outcome`）及 `dsh-connectors`（加密凭据存储与远程 MCP 桥），承担**人类入口、日程编排、权限审批与成本兜底**。
2. **Layer 2 — 跨语言常驻服务网格层（标准 `A2A + 双语言 MCP Bridge`）**：
   - **协议分工**：**MCP** 专管「Agent 调工具」（读写观测数据、查询仓库、调用内部 API）；**A2A（Agent2Agent）** 专管「Agent 调 Agent」（`/.well-known/agent-card.json` 能力发现、`message/send` / `message/stream` SSE 任务委派与流式回传、`tasks/get` / `cancel` / `resubscribe` 及 `input-required` 多轮人工中断恢复）。
   - **双语言 A2A MCP Bridge**：同步规划 **Go 版**（面向 K3s / 1GB 边缘 VPS 集中式 Streamable HTTP/SSE 服务，与 `Infrastructure-MCP-Server`、`task-session-orchestrator` 同构）与 **TypeScript/Node.js 版**（面向本地 IDE `stdio` 模式与 DSH Cordis 插件复用，与 `dsh-connectors`、`dsh-web` 同构）。
   - **状态与边缘基础设施复用**：演进现有 `task-session-orchestrator`（Cloudflare Worker DO + Go 1.25 PostgreSQL 双形态）为持久化 A2A TaskStore 与租赁调度器；复用 **Fluxgate**（Rust + Pingora）承接 TLS ACME DNS-01 与零缓冲 SSE 长流转发；复用 `accounts.svc.plus` JWKS（Ed25519）与 HashiCorp Vault KV v2 完成零信任鉴权。
3. **对 `obsyAgentTeams` MCP（`beak_*`）的处置结论**：
   - **拒绝作为协同底座**：`obsyAgentTeams`（10 个 `beak_*` 工具）虽在观测云工作空间中提供会话与审批接口，但其控制面强绑定观测云 SaaS（`obs-agent` 通过 `BEAK_WS_URL` 长连 `agent-api.guance.com/ws`），依赖 `wait_timeout_seconds` + `beak_get_turn` 轮询，缺乏开放的 Agent Card 能力发现与跨语言服务对等接入能力，且受工作空间积分与商业授权限制。
   - **降级定位**：仅当明确需要消费已接入观测云的数据面（如特定 RUM / 拨测空间）时，将 `obsyAgentTeams` 作为**边缘只读工具/观测数据源**挂入，不承载跨语言 Agent 编排控制面。

---

## 二、6 维横向对比矩阵

| 评估维度 | `obsyAgentTeams MCP` (`beak_*`) | `dsh AgentTeam` (`dsh-agents` / `.agent-teams` / `task-board`) | 标准 `A2A + MCP Bridge`（常驻服务网格） | 锁定方案：**两层解耦组合**（`DSH + QMD` + `A2A/MCP Bridge`） |
| :--- | :--- | :--- | :--- | :--- |
| **协议开放性与跨语言/跨框架互通** | **封闭私有协议**。仅通过 `beak_*` 对接 Beak/Obsy 托管 Agent；Python / Go / LangGraph / ADK 无法作为对等节点直连，需适配 `obs-agent`。 | **宿主插件生态半开放**。原生围绕 DSH 会话与本地 CLI（`agy`/`acp`）编排；跨语言远端服务需经 `dsh-connectors` 或 `dsh-a2a` 插件桥接。 | **完全开放标准**（Linux Foundation `a2aproject/A2A`）。JSON-RPC 2.0 / HTTP+REST / gRPC 绑定，Python / Go / Node.js / LangGraph / ADK 原生互通。 | **全栈互通**。后台常驻服务走标准 A2A；IDE 与 DSH 通过 Go/TS A2A MCP Bridge 透明派单；本地编码接力保留 QMD。 |
| **能力发现与 Schema 治理** | **平台目录查询**。`beak_list_agents` / `beak_get_agent` 按 `agent_uuid` 检索，无标准化技能输入输出模式或安全声明。 | **静态本地账本**。`dsh-agents`（`ledger.json`）与 `.agent-teams`（`team.json`）定义 preset、模型与 `toolFilter`，面向单宿主角色编排。 | **动态契约发现**。通过 `/.well-known/agent-card.json`（兼容 `agent.json`）及 `agents.json` 暴露 `skills`、`capabilities` 与 `securitySchemes`。 | **分层治理**。常驻 Agent 用 Agent Card 动态发现；DSH 小队与看板专注人类预设、预算与本地调度策略。 |
| **长任务异步/流式生命周期与人工审批中断** | **同步超时退化轮询**。`beak_send_message` 超时后返回 `running`，需轮询 `beak_get_turn` 与 `beak_*_tool_approval`；无 SSE 流。 | **宿主权威长程执行**。`dsh-task-board` 提供 SSE、Cron、1-3 层子任务、`<<<FREEZE` 与本地 Permission Gate；`.agent-teams` 依赖 `attemptId` + `inbox/*.jsonl`；`dsh-subagent-antigravity` 仅一次性无状态执行。 | **原生状态机与流式推送**。`message/send`、`message/stream`（SSE）、`tasks/get` / `cancel` / `resubscribe`、Webhook 及 `input-required` / `auth-required` 多轮续答。 | **长短闭环统一**。远端服务用 A2A SSE + `input-required`；本地审批门、Cron、防休眠与外部成果统一归口由 `dsh-task-board` 承接。 |
| **认证鉴权、安全边界与多租户隔离** | **SaaS 账号租户隔离**。依赖 Beak 账户 Token 与 `wksp_*` 工作空间，上下文与会话流须经观测云控制面。 | **单机回环隔离为主**。`dsh-web` 强制 `loopback`/same-origin 与 `ctx.credentials`；`dsh-agents` 子代理强制继承 Lead 权限；`dsh-task-board-team` 用单一 `Host Token` 对接 `team-hub`。 | **标准化零信任边界**。Agent Card 声明 Bearer JWT / OAuth2 / mTLS；可对接 `accounts.svc.plus` JWKS（Ed25519）+ Vault KV v2，按 `sub` / `scope` / `namespace` 隔离。 | **最小权限与防越权**。远端输入视为不可信数据（Content != Authority）；写边界强制 `fencing_token` 与人类确认门。 |
| **SaaS 绑定 vs 自托管（K3s / VPS / Fluxgate）可运维性** | **控制面绑定 SaaS**。即使 `obs-agent` 自托管于 K3s（需 3 个独立 PVC），控制面与会话中枢仍强依赖观测云服务与配额。 | **桌面/单宿主中心**。运行在本地桌面或单台 `dsh web` 主机；跨 K3s / 1GB VPS 扩展需依赖额外 Hub 或 A2A 插件。 | **100% 可自托管、云原生轻量**。A2A Server 与 Go Bridge 可部署于 K3s 或 1GB 边缘 VPS，前置 **Fluxgate**（~5.4 MiB 空载内存）稳定透传 SSE。 | **基础设施主权可控**。自建观测走 `Infrastructure-MCP-Server` + VictoriaStack；服务网格跑在 K3s/VPS + Fluxgate，不依赖单一 SaaS。 |
| **桌面端/IDE 开发者交互体验** | 仅支持通过 MCP 问答遥控远端 Beak Agent；缺乏本地 Git 锁与跨 IDE 接力视图。 | **开发者工作台完整**。五列看板、实时浏览器视图、Web SSH、`dsh-remote-bridge` 移动端与外部成果统一登记。 | 无独立 UI，但接入 **A2A MCP Bridge** 后，任何支持 MCP 的 IDE/CLI 可零改造发现并调用远端异构 Agent。 | **体验与工程兼得**。本地多 IDE 用 `qmd` 防撞接力，长程管控用 `dsh-web`，异构服务能力通过 Bridge 即插即用。 |

---

## 三、总体架构拓扑

```mermaid
flowchart TB
    subgraph Layer1["Layer 1: 交互与工作台协同层 (IDE / DSH Workbench)"]
        IDE["IDE 与 CLI Agents (Antigravity, Codex, OpenCode)"]
        QMD["qmd MCP + xworkmate-bridge (Git 记忆, task_claim, task_handoff)"]
        DSH["dsh Host + dsh-web (dsh-agents, dsh-task-board Cron, Permission Gate)"]
        TSBridge["TypeScript A2A MCP Bridge (stdio / dsh-connectors / Cordis 插件)"]
        GoBridge["Go A2A MCP Bridge (Streamable HTTP / SSE 集中网关)"]

        IDE <-->|"MCP: 本地 Git 接力与建议锁"| QMD
        IDE <-->|"MCP stdio"| TSBridge
        IDE <-->|"MCP Streamable HTTP"| GoBridge
        DSH <-->|"dsh-connectors / dsh-a2a"| TSBridge
        DSH <-->|"Custom Remote MCP"| GoBridge
        DSH <-->|"外部成果登记 record-external-outcome"| IDE
    end

    subgraph Edge["边缘零信任与流量网关 (Self-Hosted Edge & Identity)"]
        Fluxgate["Fluxgate Rust/Pingora Gateway (ACME TLS, 零缓冲 SSE, hybrid_proxy)"]
        Accounts["accounts.svc.plus JWKS (Ed25519) + HashiCorp Vault KV v2"]

        Fluxgate -.->|"离线验签与凭据同步"| Accounts
        TSBridge -->|"HTTPS JSON-RPC + SSE + Bearer JWT"| Fluxgate
        GoBridge -->|"HTTPS JSON-RPC + SSE + Bearer JWT"| Fluxgate
    end

    subgraph Layer2["Layer 2: 跨语言常驻服务网格层 (Persistent A2A Agent Mesh)"]
        Orch["task-session-orchestrator (A2A TaskStore, Fencing Lease, CF DO + Go/PG)"]
        GoSRE["Go SRE / 观测常驻 Agent (go-sre-observer, 只读巡检与 RCA)"]
        DSHWorker["DSH Headless Worker (dsh-a2a-server, 隔离 worktree 与人工门禁)"]
        ExtAgents["未来扩展服务 Agent (Python / LangGraph / Google ADK)"]

        Fluxgate -->|"短平快 RPC / Card 发现"| Orch
        Fluxgate -->|"长连接 SSE message/stream"| GoSRE
        Fluxgate -->|"受控工作台任务路由"| DSHWorker
        Fluxgate -->|"标准 A2A 扩展"| ExtAgents
        Orch <-->|"claim / renew (fencing_token) / events"| GoSRE
        Orch <-->|"claim / renew (fencing_token) / events"| DSHWorker

        InfraMCP["Infrastructure-MCP-Server (VictoriaMetrics, Logs, Traces, Grafana)"]
        ObsyOpt["Obsy / Beak MCP (可选只读观测副通道)"]

        GoSRE -->|"MCP: 只读遥测查询"| InfraMCP
        GoSRE -.->|"按需只读检索"| ObsyOpt
    end
```

---

## 四、五大核心工程原则

1. **协议边界清晰、绝不混用职责**：
   - **MCP 管 Agent → Tool**；**A2A 管 Agent → Agent**；**QMD 管本地 IDE Git 接力**；**DSH Task Board 管人类调度、日程与预算**。
2. **双语言 A2A MCP Bridge 协同、统一 Tool 契约**：
   - 无论调用本地 `stdio` TypeScript Bridge 还是远端 K3s/VPS 部署的 Go Streamable HTTP Bridge，暴露给模型的 6 个 MCP 工具名称、入参 Schema、超时降级语义（长任务立即返回 `task_id` 而非阻塞到客户端超时）完全一致。
3. **DSH 生态零内核补丁、全部独立可选（`builtIn: false`）**：
   - 严格沿用 [XWorkmate DSH 发行版工程规范](../xworkmate-dsh-distro/README.md) 与 [XWorkmate SRE 闭环插件规范](../xworkmate-sre-agent-loop/README.md)：不修改 `@deepseek-ai/dsh*` 源码，插件间通过 Cordis `ctx.inject([...])` 可选发现与优雅降级，`announceToAgent` 默认关闭，本地 ACP 严禁调用 Claude Code CLI。
4. **Content ≠ Authority 与写边界 Fencing**：
   - 远端 A2A `Message`、Issue 文本或外部 Agent 输出仅作为不可信数据输入，绝不能改写本地 `permission`、`workspaceId` 或 `preset`；多 Worker 并发写回依赖 `fencing_token` 单调递增校验与防脑裂拒绝，高危变更一律经 `input-required` + 本地 Permission Gate 人工放行。
5. **渐进演进、证据先行**：
   - 先用现有 `dsh-connectors` + 独立隔离 Profile 联调社区 A2A 插件及双语言 Bridge；再在 `task-session-orchestrator` 上叠加增量 A2A 路由与 `TaskStore` 持久化，确保原 `/api/v1/*` 与 `/api/internal/task-scheduler/*` 零破坏兼容。

---

## 五、文档目录导航

| 章节 | 文件 | 核心内容 | 状态 |
| :--- | :--- | :--- | :--- |
| 00 | [00-local-baseline-audit-and-selection.md](00-local-baseline-audit-and-selection.md) | 本地现状核验摘要（`obsyAgentTeams` / `dsh` / `qmd` / `Fluxgate` / `task-session-orchestrator`）与 ADR-001 选型决策依据 | 已核验基线 & 规划 |
| 01 | [01-protocol-contracts-and-dual-mcp-bridge.md](01-protocol-contracts-and-dual-mcp-bridge.md) | A2A v1.0/v0.3 协议基线、Agent Card 规范、任务状态机与 `input-required` 载荷、Go/TS 双语言 MCP Bridge 架构、6 个标准 MCP Tool 契约及 QMD 协作时序 | 规划草案 |
| 02 | [02-dsh-plugin-integration-and-headless-worker.md](02-dsh-plugin-integration-and-headless-worker.md) | DSH 生态插件红线、`dsh-connectors` / `zyfgood/dsh-a2a` / `ryubyte/dsh-a2a` / `1acp` 评估与本地测试矩阵、Path A/B 接入路径与 **DSH Headless Worker** A2A Server 安全设计 | 规划草案 |
| 03 | [03-task-session-orchestrator-a2a-evolution.md](03-task-session-orchestrator-a2a-evolution.md) | `task-session-orchestrator` 双形态演进为 A2A 网关与持久化 `TaskStore`（增量 DDL + `fencing_token` 防脑裂 + Form B/A 分流）与 **Go SRE/观测常驻 Agent**（`go-sre-observer`）设计 | 规划草案 |
| 04 | [04-fluxgate-zero-trust-security-and-roadmap.md](04-fluxgate-zero-trust-security-and-roadmap.md) | Fluxgate 零缓冲 SSE 与 `hybrid_proxy` 网关配置、`accounts.svc.plus` JWKS 鉴权、Vault KV v2 路径合同、OTel 全链路追踪、成本熔断及 Phase 0–2 跨仓交付路线 | 规划草案 |

---

## 六、关联基线文档

- [XWorkmate DSH 发行版架构总览与文档索引](../xworkmate-dsh-distro/README.md)
- [XWorkmate 可组合 SRE / OPS / Alert / CodeAgent 闭环插件规划总览](../xworkmate-sre-agent-loop/README.md)
- [Infrastructure-MCP-Server 部署、集中式可观测性、CMDB 与 QMD 记忆系统交付全景技术规范](../infrastructure-mcp-observability-cmdb-qmd-delivery-spec.zh.md)
- [CMDB 多云采集与数据库 Vault 路径规划](../cmdb-vault-paths.zh.md)
- [多云资源三档权限、IAM 与 Vault 安全集成及 Shared CMDB 技术规范白皮书](../multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md)
