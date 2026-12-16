---
title: task-session-orchestrator A2A 协议演进与 Go SRE 常驻 Agent 设计
description: 规划将现有双形态 task-session-orchestrator（Cloudflare Worker DO + Go 1.25 PostgreSQL）平滑演进为标准 A2A 协议网关与持久化 TaskStore，并设计 Phase 1 核心常驻节点 Go SRE/观测 Agent（go-sre-observer）。
slug: xworkmate-a2a-agent-mesh-03-orchestrator-a2a
lang: zh
date: 2026-12-16
status: proposed-not-applied
tags:
  - task-session-orchestrator
  - a2a
  - golang
  - postgresql
  - durable-objects
  - sre
  - infrastructure-mcp-server
  - reference
---

# 03 · `task-session-orchestrator` A2A 协议演进与 Go SRE 常驻 Agent 设计

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。文中关于 `task-session-orchestrator` 既有表结构与路由的描述来自代码库只读核验；新增 A2A 表/列 DDL、`fencing_token` 校验及 `go-sre-observer` 实现均属于目标演进方案，尚未修改任何运行中服务代码。

---

## 一、`task-session-orchestrator` 现状基线与增量差距

通过只读核查 `task-session-orchestrator` 仓库，当前已具备高度契合 A2A 任务控制面的基础骨架：

- **双形态运行时**：
  - **Form B（Primary — Edge）**：Cloudflare Worker + Hono + SQLite Durable Objects（`TaskSessionDO`）。
  - **Form A（Cold-Standby Fallback — K3s）**：Go 1.25 HTTP 服务 + `MemoryStore` / `PostgresStore`。
- **现有 4 张核心表**：`task_namespaces`、`task_sessions`、`task_session_events`、`task_runs`（支持 `client_request_id` 幂等去重与 `owner_id` 隔离）。
- **现有鉴权与调度契约**：
  - 用户面通过 `accounts.svc.plus/.well-known/jwks.json` 离线校验 `EdDSA` / `RS256`（及 `HS256` 回退）JWT。
  - 内部 Worker 通过 `TASK_SCHEDULER_TOKEN` 调用 `/api/internal/task-scheduler/claim`、`renew`、`events`，具备基于 `lease_token` 与 `lease_expires_at` 的租约模型。

### 尚待补齐的 5 项 A2A 演进缺口

1. **Agent Card 注册表与目录服务**：缺少 `a2a_agent_cards` 表及 `/.well-known/agents.json`、`/a2a/v1/agents/{id}/.well-known/agent-card.json` 端点。
2. **标准 A2A 协议适配器**：当前仅提供自定义 `/api/v1/*` REST，缺少 JSON-RPC 2.0（`message/send`、`message/stream`、`tasks/get`、`tasks/cancel`、`tasks/resubscribe`）适配层。
3. **SSE 实时事件流与断线重连**：当前事件只支持 `GET /api/v1/sessions/:sessionID/events` 轮询，缺少 `text/event-stream` 长连接推送（且 Form B CF Worker 不宜承接长时间 SSE）。
4. **结构化 Artifact 存储**：缺少独立的 `task_artifacts` 表保存多模态/Markdown RCA 报告及产物修订版本。
5. **写边界单调 `fencing_token`**：当前 `TaskRun` 仅有 `lease_token`，需升级为单调递增 `fencing_token` 以防止旧 Worker 租约过期后的延迟写回造成脑裂（对齐 `agent-team-harness` 规范）。

---

## 二、向后兼容的数据模型映射与增量 Schema 迁移

演进原则：**保留全部现有 `/api/v1/*` 与 `/api/internal/task-scheduler/*` 接口和语义不变**，通过增量建表与追加可空列映射 A2A 模型：

| 现有模型 | A2A 协议映射概念 | 增量改造要点 |
| :--- | :--- | :--- |
| `task_namespaces` | 租户与能力隔离域（Tenant） | 复用 `owner_id` + `id` 作为多租户隔离边界 |
| `task_sessions` | A2A `contextId`（多轮会话上下文） | 增加索引支持按 `context_id` 关联多个 A2A `Task` |
| `task_runs` | A2A `Task`（单个有状态任务单元） | 追加 `agent_id`、`a2a_state`、`fencing_token`、`parent_task_id`、`hop_depth`、`input_required_json` |
| `task_session_events` | A2A `TaskStatusUpdateEvent` / 消息历史 | 增加 `a2a_kind` / `artifact_id` 关联，供 SSE 增量重放 |
| *(新增)* `a2a_agent_cards` | Agent Card 注册与健康状态 | 存储 Agent Card JSON、协议端点、来源（自托管/远端）与健康探测时间戳 |
| *(新增)* `task_artifacts` | A2A `Artifact` | 存储 `artifact_id`、`mime_type`、`parts_json`、版本号与只读摘要 |

### 2.1 PostgreSQL 增量 DDL 草案（Form A，SQLite DO 同步等价结构）

```sql
CREATE TABLE IF NOT EXISTS a2a_agent_cards (
    owner_id TEXT NOT NULL,
    agent_id TEXT NOT NULL,
    display_name TEXT NOT NULL,
    card_json JSONB NOT NULL,
    endpoint_url TEXT NOT NULL,
    health_status TEXT NOT NULL DEFAULT 'unknown',
    last_probed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ NOT NULL,
    updated_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (owner_id, agent_id)
);

ALTER TABLE task_runs
    ADD COLUMN IF NOT EXISTS agent_id TEXT NOT NULL DEFAULT 'default',
    ADD COLUMN IF NOT EXISTS a2a_state TEXT NOT NULL DEFAULT 'submitted',
    ADD COLUMN IF NOT EXISTS fencing_token BIGINT NOT NULL DEFAULT 0,
    ADD COLUMN IF NOT EXISTS parent_task_id TEXT,
    ADD COLUMN IF NOT EXISTS hop_depth INT NOT NULL DEFAULT 0,
    ADD COLUMN IF NOT EXISTS input_required_json JSONB;

CREATE INDEX IF NOT EXISTS idx_task_runs_claim_agent
    ON task_runs (agent_id, status, lease_expires_at, created_at);

CREATE TABLE IF NOT EXISTS task_artifacts (
    id TEXT PRIMARY KEY,
    task_id TEXT NOT NULL REFERENCES task_runs(id) ON DELETE CASCADE,
    session_id TEXT NOT NULL REFERENCES task_sessions(id) ON DELETE CASCADE,
    owner_id TEXT NOT NULL,
    name TEXT NOT NULL,
    mime_type TEXT NOT NULL DEFAULT 'text/markdown',
    parts_json JSONB NOT NULL DEFAULT '[]'::jsonb,
    revision INT NOT NULL DEFAULT 1,
    created_at TIMESTAMPTZ NOT NULL
);

CREATE INDEX IF NOT EXISTS idx_task_artifacts_task
    ON task_artifacts (task_id, revision);
```

---

## 三、新增 A2A 协议路由、防脑裂调度与双形态分流

### 3.1 对外与对内增量路由

| 分组 | 路径 / 方法 | 说明 |
| :--- | :--- | :--- |
| **发现接口** | `GET /.well-known/agents.json` | 列出当前授权可见的常驻 Agent 索引 |
| **单 Agent Card** | `GET /a2a/v1/agents/{agentID}/.well-known/agent-card.json` | 返回指定 Agent 的标准 Agent Card JSON |
| **JSON-RPC 入口** | `POST /a2a/v1/agents/{agentID}` | 处理 `message/send`、`message/stream`（SSE）、`tasks/get`、`tasks/list`、`tasks/cancel`、`tasks/resubscribe` |
| **REST 快捷端点** | `GET /a2a/v1/tasks/{taskID}` / `POST /a2a/v1/tasks/{taskID}:cancel` | 与 JSON-RPC 共用同一服务层 |
| **内部 Worker 调度** | `POST /api/internal/task-scheduler/claim` | 扩展支持 `agent_id` 过滤，每次成功抢占单调递增 `fencing_token = fencing_token + 1` 并返回给 Worker |
| **内部状态/产物写回** | `POST /api/internal/task-scheduler/runs/{runID}/events` | 强制校验 `(worker_id, lease_token, fencing_token)` 三元组；`fencing_token` 不匹配直接返回 `409 Conflict (stale_fencing_token)` |

### 3.2 Form B（CF Worker）与 Form A（K3s Go）流量分工

参考既有 `Fluxgatefile.k3s-hybrid.example` 的混合分流模式，严格区分两类流量：
- **Form B（Cloudflare Worker DO）**：承接 `/.well-known/agents.json`、`agent-card.json` 查询、`tasks/get`、`tasks/list` 与短耗时 `message/send`，享受边缘低延迟与主干零成本。
- **Form A（K3s 常驻 Go Origin）**：**所有 `message/stream` 与 `tasks/resubscribe`（`Accept: text/event-stream`）长连接 SSE 流量**由 Fluxgate 直接路由至 K3s Go Origin（`replicas >= 1` 的 A2A Streamer/Origin 模式），彻底避免 Serverless Worker CPU/连接时长限制；PostgreSQL 作为权威共享 `TaskStore`。

---

## 四、Phase 1 角色一：Go SRE / 观测常驻 Agent（`go-sre-observer`）

### 4.1 服务形态与安全基线

- **实现语言与工程复用**：Go 1.25 单二进制微服务，直接复用 `task-session-orchestrator/internal/tasksession` 的 JWKS `Verifier` 模式与 `Infrastructure-MCP-Server` 的 Streamable HTTP MCP Client 栈。
- **双运行模式**：
  1. **直连 A2A Server 模式**：自身暴露标准 A2A HTTP/SSE 服务（适合 POC 与单节点独立部署）。
  2. **托管 Worker 模式**：作为 `go-sre-observer` 角色向 `task-session-orchestrator` 拉取 `claim` 并通过 `fencing_token` 写回状态与 Artifact（适合 K3s 多副本弹性扩展）。
- **容器安全基线**：遵循平台非特权基线（`runAsUser: 10001`、`cap-drop: ALL`、`allowPrivilegeEscalation: false`、`seccompProfile.type: RuntimeDefault`）。

### 4.2 内部 MCP 工具接入与只读防死循环策略

`go-sre-observer` 内部**只作为 MCP Client** 调用现有集中式网关（`Infrastructure-MCP-Server`）与可选外部只读接口，绝不直接连接生产数据库写入权限或暴露 SSH/Shell 工具：

| 内部接入能力 | 目标端点 / 契约 | 权限与熔断策略 |
| :--- | :--- | :--- |
| **Grafana / 指标 / 日志 / 链路查询** | `mcp.svc.plus` 下 `/v1/grafana/mcp`、`/v1/metrics/mcp`、`/v1/logs/mcp`、`/v1/traces/mcp`（Streamable HTTP + Bearer Token） | **强制只读**；Token 由 Vault KV v2 注入内存，禁止写回任何 Artifact 或日志。 |
| **Obsy / 观测云数据面（可选）** | `obsyAgentTeams` MCP（只读范围）或只读 Owl CLI | 仅当请求显式指定观测云工作空间范围时启用；不作为编排依赖。 |
| **防死循环熔断（Anti-Loop）** | 借鉴 `.agent-teams/archive/xconnect-edge-sre-audit` 历史排障经验 | 同类工具连续报错（401/403/参数缺失/超时）超过 `2` 次立即熔断；禁止编造结论，必须输出 `evidence_status: "actionable" \| "insufficient_evidence" \| "no_defect"`。 |

### 4.3 输出规范（Markdown RCA Artifact）

每次 `sre.incident_rca_readonly` 任务完成时，必须通过 A2A `Artifact` 返回结构化 Markdown 报告，强制包含 5 个固定区块：
1. `Evidence Status`（`actionable` / `insufficient_evidence` / `no_defect`）与可信度评分；
2. `Verified Facts`（带精确时间窗、PromQL/LogQL/TraceID 的观测证据）；
3. `Inferences & Hypotheses`（明确标注推断边界与盲区，如 `otel_traces` 缺失）；
4. `Suspected Components / Files`（只读关联代码或配置位置）；
5. `Recommended Next Action & Rollback Plan`（交由人类或下游 `DSH Headless Worker` 评审）。
