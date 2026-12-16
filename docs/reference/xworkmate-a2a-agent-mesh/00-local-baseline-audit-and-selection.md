---
title: 本地现状核验摘要与技术选型决策依据（只读审计基线）
description: 完整记录 obsyAgentTeams MCP（beak_*）、dsh AgentTeam 与插件生态、qmd MCP 本地接力基线、Fluxgate 与 task-session-orchestrator 的只读核验事实，以及放弃 obsyAgentTeams 底座、采用两层解耦方案的决策依据。
slug: xworkmate-a2a-agent-mesh-00-baseline-audit
lang: zh
date: 2026-12-16
status: proposed-not-applied
tags:
  - baseline-audit
  - obsyAgentTeams
  - dsh
  - qmd
  - a2a
  - fluxgate
  - task-session-orchestrator
  - reference
---

# 00 · 本地现状核验摘要与技术选型决策依据（只读审计基线）

> [!NOTE]
> **文档性质**：本篇完整沉淀 2026-12-16 对现有本地 MCP 契约、`dsh` 生态仓库、`.agent-teams` 历史归档及周边自托管基础设施的**只读调研事实基线**与 **ADR-001 决策推导过程**。所有事实均基于代码与配置契约核验，不含任何真实密钥、Token 或本机绝对路径。

---

## 一、本地现状核验摘要（只读事实基线）

### 1.1 `obsyAgentTeams` MCP（10 个 `beak_*` 工具）

- **工具契约**：`obsyAgentTeams` MCP 暴露 10 个 `beak_*` 工具：
  - 目录与发现：`beak_list_workspaces`、`beak_list_agents`、`beak_get_agent`、`beak_list_sessions`
  - 会话与轮次：`beak_open_conversation`、`beak_send_message`、`beak_get_turn`、`beak_cancel_turn`
  - 工具审批：`beak_list_pending_tool_approvals`、`beak_resolve_tool_approval`
- **控制面与协议特征**（结合 `obs-agent` 交付白皮书与 Obsy 对比大纲）：
  - `obs-agent` 容器虽可自托管于 Docker / Kubernetes（需 3 个独立持久卷 `/app`、`/var/lib/obs-agent/profile-cache`、`/app/.owl`），但其控制面与会话中枢绑定观测云 SaaS（`BEAK_WS_URL` 长连 `wss://agent-api.guance.com/ws`）。
  - `beak_send_message` 采用 `wait_timeout_seconds` 同步等待超时后退化为 `running` 状态，需调用方轮询 `beak_get_turn` 与 `beak_list_pending_tool_approvals`，无原生 SSE 流式回传。
  - 无标准 `/.well-known/agent-card.json` 能力发现，且观测云官方 A2A 能力仍处于 Beta / 受限授权阶段，受工作空间积分与商业版配额约束。

### 1.2 `dsh AgentTeam` 与 `dsh` 插件体系

1. **原生 `AgentTeams` 运行时（`.agent-teams` 历史归档）**：
   - 以 `.agent-teams/<team>/team.json` 与 `inbox/*.jsonl` 持久化状态，支持 Captain + Worker DAG、Tool Allow/Deny 白名单、`attemptId` 租约防重入及 `reviewPolicy`。
   - 实测归档（如 `xconnect-edge-sre-audit`）表明其本质是 **DSH 单宿主内同构 LLM 会话编排**，跨外部执行器依赖 ACP（实测曾因 `subagentAcp=no engines` 触发熔断短路）。
2. **Web 工作台与看板生态（`dsh-agents`、`dsh-task-board`、`dsh-task-board-team`）**：
   - `dsh-agents`：维护 `$DSH_HOME/dsh-agents/ledger.json`，提供 10 个 `squads_*` / `squad_member_*` 工具与 `team:squad` 提示词上下文，但子代理强制继承 Lead 权限。
   - `dsh-task-board`：宿主权威 Schema v7 五列看板，支持 SSE、5 段 Cron / 单次定时、跨平台防休眠、1–3 层子任务树、`<<<FREEZE` 交接、人工 Permission Gate、每日 `spendBudgetTokens` 熔断及 `record-external-outcome` 外部成果登记。
   - `dsh-task-board-team`：对接云端 `team-hub`（REST + WS v1.0.0，15s 心跳 + 60s 租约 / 20s 续约），刻意将 `approval/request` 保留在本机，但不提供通用跨语言 Agent RPC。
3. **异构扩展与连接 Seam**：
   - `dsh-subagent-antigravity`：仅支持 `agy -p ... --output-format stream-json` 一次性无状态子进程（`inheritsParentContext = false`），无多轮 `input-required` 续答。
   - `dsh-connectors`：内置加密凭据存储（`ctx.credentials`）与远程 Streamable HTTP / SSE MCP 桥接（`mcp-bridge.ts`，默认 `callRemoteMcpTool` 超时 `60_000` ms）。
   - `awesome-dsh-plugin` 社区参考：已收录 `zyfgood/dsh-a2a`、`ryubyte/dsh-a2a`、`kouyichi/dsh-plugins#dsh-a2a` 与 `scottzx/1acp#acp-service` 等 A2A/ACP 插件参考。

### 1.3 IDE/CLI 接力基线与自托管底座

- **本地接力基线（`qmd-task-coordination`）**：`qmd` MCP（`task_catalog`、`task_resume`、`task_claim`、`task_who`、`task_note`、`task_handoff`）解决 Codex / Antigravity / OpenCode 等客户端在同一 Git checkout 下的记忆、决策与文件级建议锁，不负责远程服务调度。
- **自托管网关与编排底座**：
  - **Fluxgate**（Rust + Cloudflare Pingora）：Caddyfile 兼容、`5.4 MiB` 空载 RSS、高并发长流 `34–105 MiB` RSS（对比 Caddy 1GB 节点 Go GC OOM 风险）、零缓冲 SSE 透传、ACME DNS-01 + Vault KV v2 CAS。
  - **`task-session-orchestrator`**：Cloudflare Worker（SQLite Durable Objects）+ Go 1.25（PostgreSQL）双形态微服务，已实现 `accounts.svc.plus/.well-known/jwks.json`（EdDSA/RS256/HS256）离线验签与 `TASK_SCHEDULER_TOKEN` 内部 `claim/renew/events` 租约调度。

---

## 二、选型决策依据（Why Not Obsy / Why DSH + A2A）

### 2.1 为什么不以 `obsyAgentTeams MCP` 作为底层协同框架？

1. **定位错配**：`obsyAgentTeams`（`beak_*`）是面向观测云工作空间的远端对话代理接口，控制面强绑定 Guance SaaS（`agent-api.guance.com`），缺乏开放的 Agent Card 发现协议、缺乏 SSE 流式任务回传（只能 `beak_get_turn` 轮询），且与自建的 `observability.svc.plus` / K3s / Fluxgate 体系存在控制面冗余和商业配额约束。
2. **降级定位**：仅将 `obsyAgentTeams` 保留为**可选的只读边缘工具节点**（例如需要查询已接入观测云的 RUM / 特定工作空间时），不在其上构建跨语言 Agent 协同网络。

### 2.2 为什么必须将 `dsh` 与 `标准 A2A + MCP Bridge` 做「两层解耦」？

1. **本地交互层（`dsh` + `qmd`）不可替代**：人类开发者需要可视化看板、Cron 定时巡检、每日 Token 熔断（`spendBudgetTokens`）、本地代码沙箱审批（Permission Gate）以及多 IDE 在同一个 Git 工作树上的上下文交接（`qmd` 的 `task_resume` / `task_claim` / `task_handoff`）。A2A 协议本身不解决本地 Git 锁与桌面端调度 UI。
2. **服务网格层（`A2A + MCP Bridge`）补齐 DSH 短板**：DSH 原生 `dsh-agents` 与 `.agent-teams` 强绑定于 DSH 进程内会话与本地 CLI（`dsh-subagent-antigravity` 甚至只是无状态单轮 subprocess），无法优雅接入部署在 K3s / VPS 上的 Python（LangGraph）、Google ADK 或 Go 常驻 Agent 服务。通过 **A2A Server 统一后台服务协议** + **双语言 A2A MCP Bridge 统一前端接入协议**，同时复用 `dsh-connectors` 或社区 `dsh-a2a` 插件模式，避免重复造轮子。
3. **契合工程规范**：两层解耦严格符合 `agent-team-harness` 中 `TaskSource`（权威任务源）、`Executor`（隔离执行器）与 `KnowledgeIndex`（`qmd`）职责分离原则。
