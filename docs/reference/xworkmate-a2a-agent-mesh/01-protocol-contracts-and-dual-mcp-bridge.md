---
title: A2A 协议契约、双语言 MCP Bridge 与 QMD 协作时序规范
description: 定义标准 A2A（v1.0 / 兼容 v0.3）Agent Card 规范、任务状态机与 input-required 审批载荷，规范 Go 服务端与 TypeScript 桌面端双语言 A2A MCP Bridge 的 6 个标准 Tool 契约，以及与 qmd MCP 的协同边界。
slug: xworkmate-a2a-agent-mesh-01-protocol-bridge
lang: zh
date: 2026-12-16
status: proposed-not-applied
tags:
  - a2a
  - mcp-bridge
  - agent-card
  - golang
  - typescript
  - qmd
  - reference
---

# 01 · A2A 协议契约、双语言 MCP Bridge 与 QMD 协作时序规范

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。本规范定义的 Agent Card 字段扩展、`a2a_*` MCP Tool 契约及 Go/TS Bridge 实现架构尚未落地为生产代码；对本地 `qmd` 与 `dsh-connectors` 既有行为的引用均基于只读源码核验。

---

## 一、标准 A2A 协议基线规范（v1.0 / 兼容 v0.3）

### 1.1 能力发现端点与兼容性策略

常驻服务型 Agent 必须通过标准 HTTP Well-Known 端点暴露自描述元数据（Agent Card）：

- **主规范端点**：`GET /.well-known/agent-card.json`（对齐 `a2aproject/A2A` 标准化路径；若挂载在网关子路径下，则位于 `<base_url>/.well-known/agent-card.json`）。
- **兼容回退端点**：A2A MCP Bridge 执行发现时，优先请求 `/.well-known/agent-card.json`，遇到 `404` 时自动回退探测早期样本常用的 `/.well-known/agent.json`。
- **多 Agent 聚合目录**：集中式网关或 `task-session-orchestrator` 提供 `GET /.well-known/agents.json`，返回当前租户/命名空间下已注册且健康可用的 Agent Card 摘要列表，避免客户端盲扫。

### 1.2 核心操作映射（JSON-RPC 2.0 & HTTP+REST）

| 抽象操作 | JSON-RPC 2.0 `method` | HTTP+REST 映射 | 语义与约束 |
| :--- | :--- | :--- | :--- |
| **同步/异步发任务** | `message/send` | `POST /a2a/v1/message:send` | 提交 `Message`（`contextId` + `parts`），返回 `Task` 或直接终态消息 |
| **流式订阅发任务** | `message/stream` | `POST /a2a/v1/message:stream` | 返回 `text/event-stream`（SSE），增量推送 `TaskStatusUpdateEvent` 与 `TaskArtifactUpdateEvent` |
| **查询任务状态** | `tasks/get` | `GET /a2a/v1/tasks/{id}` | 查询 `Task` 最新状态、`history`（按 `historyLength` 截断）与 `artifacts` |
| **列出任务** | `tasks/list` | `GET /a2a/v1/tasks` | 按 `contextId`、`status`、分页游标检索（受调用方 `owner_id` 隔离） |
| **取消任务** | `tasks/cancel` | `POST /a2a/v1/tasks/{id}:cancel` | 幂等请求取消运行中或挂起中的任务 |
| **断线续订流** | `tasks/resubscribe` | `POST /a2a/v1/tasks/{id}:resubscribe` | SSE 断线后凭 `task_id` 重新挂载事件流（需服务端支持持久化事件序号） |

### 1.3 任务生命周期状态机与 `input-required` 审批载荷

```mermaid
stateDiagram-v2
    [*] --> submitted : message/send or message/stream
    submitted --> working : Worker claim with fencing_token
    working --> completed : Artifacts emitted
    working --> failed : Unrecoverable error or circuit break
    working --> canceled : tasks/cancel
    working --> input_required : Need clarification or human approval
    working --> auth_required : External credential or OAuth needed
    input_required --> working : Client sends follow-up Message (contextId + taskId)
    input_required --> canceled : Timeout or operator reject
    auth_required --> working : Auth completed and resumed
    completed --> [*]
    failed --> [*]
    canceled --> [*]
    submitted --> rejected : Policy or validation gate refused
    rejected --> [*]
```

当常驻 Agent 需要人类补充参数或审批高危变更时，严禁私自放行，必须将状态置为 `input-required` 并附带统一结构化 `DataPart`（JSON）：

```json
{
  "kind": "xworkmate.approval_request.v1",
  "approval_id": "apr_01j...xyz",
  "action_summary": "Update K3s deployment timeout and emit Draft PR",
  "risk_level": "medium",
  "requires_human_gate": true,
  "target_scope": {
    "repo": "ai-workspace-infra/gitops",
    "branch": "fix/edge-timeout",
    "environment": "uat"
  },
  "rollback_plan": "Revert Draft PR commit or restore previous Flux HelmRelease revision",
  "expires_at": "2026-12-16T12:00:00Z"
}
```

---

## 二、Phase 1 首批常驻 Agent 的标准 Agent Card 示例

### 2.1 角色一：`go-sre-observer`（Go SRE / 观测常驻 Agent）

```json
{
  "name": "Go SRE Observer",
  "description": "Read-only observability triage and root-cause analysis agent backed by Infrastructure-MCP-Server.",
  "version": "0.1.0",
  "supportedInterfaces": [
    {
      "url": "https://a2a.svc.plus/a2a/v1/agents/go-sre-observer",
      "protocolBinding": "JSONRPC",
      "protocolVersion": "1.0"
    }
  ],
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "stateTransitionHistory": true
  },
  "securitySchemes": {
    "svcplusBearer": {
      "type": "http",
      "scheme": "bearer",
      "bearerFormat": "JWT"
    }
  },
  "security": [
    { "svcplusBearer": ["a2a:discover", "a2a:invoke"] }
  ],
  "defaultInputModes": ["text/plain", "application/json"],
  "defaultOutputModes": ["text/markdown", "application/json"],
  "skills": [
    {
      "id": "sre.cluster_health_check",
      "name": "Cluster & Edge Node Health Audit",
      "description": "Inspect VictoriaMetrics/VictoriaLogs/Grafana readiness and edge service saturation in read-only mode.",
      "tags": ["sre", "observability", "readonly"],
      "examples": ["Inspect edge node CPU/RSS saturation over the last 30 minutes"]
    },
    {
      "id": "sre.incident_rca_readonly",
      "name": "Evidence-Backed Incident RCA",
      "description": "Correlate metrics, logs, and traces across services and output structured RCA Markdown with facts vs inferences.",
      "tags": ["rca", "observability", "readonly"]
    }
  ]
}
```

### 2.2 角色三：`dsh-headless-worker`（DSH Headless Worker A2A 服务）

```json
{
  "name": "DSH Headless Worker",
  "description": "Sandboxed DeepSeek Harness worker exposing bounded repository audit and Draft PR planning skills via A2A.",
  "version": "0.1.0",
  "supportedInterfaces": [
    {
      "url": "https://a2a.svc.plus/a2a/v1/agents/dsh-headless-worker",
      "protocolBinding": "JSONRPC",
      "protocolVersion": "1.0"
    }
  ],
  "capabilities": {
    "streaming": true,
    "pushNotifications": false,
    "stateTransitionHistory": true
  },
  "securitySchemes": {
    "svcplusBearer": {
      "type": "http",
      "scheme": "bearer",
      "bearerFormat": "JWT"
    }
  },
  "security": [
    { "svcplusBearer": ["a2a:discover", "a2a:invoke", "a2a:approve"] }
  ],
  "defaultInputModes": ["text/plain", "application/json"],
  "defaultOutputModes": ["text/markdown", "application/json"],
  "skills": [
    {
      "id": "repo.readonly_audit",
      "name": "Read-Only Repository Audit",
      "description": "Run bounded read-only codebase inspection in a pinned DSH workspace without mutating files.",
      "tags": ["dsh", "audit", "readonly"]
    },
    {
      "id": "worktree.draft_pr_plan",
      "name": "Isolated Worktree Fix & Draft PR Plan",
      "description": "Prepare minimal patch in an isolated git worktree; halts at input-required before any external PR or write gate.",
      "tags": ["dsh", "worktree", "approval-gated"]
    }
  ]
}
```

---

## 三、双语言 A2A MCP Bridge 架构（Go + TypeScript）

为兼顾**服务端低资源集中网关**与**桌面端 IDE / DSH 插件原生集成**，A2A MCP Bridge 采用「同契约、双语言实现」策略：

| 维度 | Go Bridge (`a2a-mcp-bridge-go`) | TypeScript Bridge (`a2a-mcp-bridge-ts` / `@ai-workspace-lab/dsh-a2a-bridge`) |
| :--- | :--- | :--- |
| **目标运行环境** | K3s 集群或 1 vCPU / 1 GB 边缘 VPS（单静态二进制，前置 Fluxgate） | 开发者本地桌面 IDE（`stdio` 模式）与 DSH Host（Cordis 插件直挂或回环服务） |
| **MCP 传输协议** | Streamable HTTP + SSE（`/mcp`），同构复用 `Infrastructure-MCP-Server` 运维模式 | `stdio`（供 Codex / Antigravity / OpenCode 本地进程拉起）+ 可选回环 Streamable HTTP |
| **凭据与鉴权来源** | HashiCorp Vault KV v2 / OIDC / `accounts.svc.plus` JWT 交换 | DSH `ctx.credentials`（同 `dsh-connectors`）或本地受控环境变量 |
| **Agent 目录缓存** | 内存 + 可选 PostgreSQL / Redis TTL 缓存，聚合多租户 `agents.json` | 内存 TTL 缓存 + 本地配置清单（支持动态 URL 发现） |
| **长流处理策略** | 后台协程消费远端 A2A `message/stream` SSE，将增量写入有界环形缓冲并支持 `after_seq` 拉取 | 本地 async 迭代器消费 SSE，短等待超时后立即释放 MCP 工具调用防止客户端卡死 |
| **适用场景** | 团队共享远端 Agent 路由、统一审计、OTel 汇聚、集中鉴权 | 个人开发者本地零部署直连远端 A2A 服务、DSH Web 工作台扩展 |

### 3.1 统一 MCP Tool 契约（6 个核心工具）

无论调用 Go 版还是 TS 版 Bridge，向大模型暴露的工具名与契约完全一致。

> [!WARNING]
> **超时规避硬约束**：已核验 `@ai-workspace-lab/dsh-connectors` 的 `callRemoteMcpTool` 默认 `timeoutMs` 为 `60_000`（60 秒）。因此 `a2a_send_task` **绝不可无限期阻塞等待远端长任务完成**，必须强制将 `wait_timeout_seconds` 上限约束在 `25` 秒以内（`execution_mode: "sync_wait"` 时）；超时后立即返回 `status: "working"` 与 `task_id`，由调用方通过 `a2a_get_task` 游标拉取状态。

| 工具名 | 必填参数 | 可选参数 | 返回结构（关键字段） |
| :--- | :--- | :--- | :--- |
| `a2a_discover` | — | `agent_urls[]`, `registry_url`, `skill_tag`, `refresh` | `{ agents: [{ agent_id, name, url, version, streaming, skills[], security_schemes[] }], warnings[] }` |
| `a2a_send_task` | `agent_url` (或 `agent_id`), `message` | `skill_id`, `context_id`, `data`, `execution_mode` (`"async"` \| `"sync_wait"`), `wait_timeout_seconds` (1..25, 默认 15), `idempotency_key` | `{ task_id, context_id, status, history_tail[], artifacts[], pending_input?, next_cursor }` |
| `a2a_get_task` | `agent_url` (或 `agent_id`), `task_id` | `after_seq`, `history_length` | `{ task_id, status, events[], artifacts[], pending_input?, next_cursor, terminal }` |
| `a2a_reply_input` | `agent_url` (或 `agent_id`), `task_id` | `decision` (`"approve"` \| `"reject"` \| `"provide_input"`), `message`, `data`, `wait_timeout_seconds` | `{ task_id, status, artifacts[], pending_input? }` |
| `a2a_cancel_task` | `agent_url` (或 `agent_id`), `task_id` | `reason` | `{ task_id, status, canceled_at }` |
| `a2a_list_tasks` | — | `agent_url`, `context_id`, `status`, `limit` | `{ tasks: [{ task_id, agent_id, context_id, status, updated_at }] }` |

#### `a2a_send_task` 输入 Schema 规范示例

```json
{
  "type": "object",
  "additionalProperties": false,
  "required": ["agent_ref", "message"],
  "properties": {
    "agent_ref": {
      "type": "string",
      "description": "Discovered agent_id or base URL hosting /.well-known/agent-card.json"
    },
    "skill_id": { "type": "string" },
    "context_id": {
      "type": "string",
      "description": "Shared correlation id (e.g., QMD thread_id or DSH card_id)"
    },
    "message": { "type": "string" },
    "data": { "type": "object" },
    "execution_mode": {
      "type": "string",
      "enum": ["async", "sync_wait"],
      "default": "sync_wait"
    },
    "wait_timeout_seconds": {
      "type": "integer",
      "minimum": 1,
      "maximum": 25,
      "default": 15
    },
    "idempotency_key": { "type": "string" }
  }
}
```

---

## 四、与 `qmd` MCP 本地接力的协作时序

`qmd` MCP 与 A2A MCP Bridge 职责正交、通过 `context_id`（关联 QMD `thread_id`）与 `task_id` 双向关联：

```mermaid
sequenceDiagram
    participant Dev as 开发者 / IDE Agent (Antigravity / Codex)
    participant QMD as qmd MCP (:8787 / :8181)
    participant Bridge as A2A MCP Bridge (TS stdio / Go HTTP)
    participant SRE as Go SRE Agent (K3s A2A Server)
    participant DSH as DSH Task Board / Permission Gate

    Dev->>QMD: task_resume(cwd) 获取分支进度与历史决策
    QMD-->>Dev: 返回 thread_id, goal, pitfalls, next_action
    Dev->>QMD: task_claim(resource="deploy/*", intent="排查超时")
    Dev->>Bridge: a2a_discover(skill_tag="rca")
    Bridge-->>Dev: 返回 go-sre-observer Agent Card
    Dev->>Bridge: a2a_send_task(agent_ref="go-sre-observer", context_id=thread_id, message="诊断 edge 节点 P95 抖动")
    Bridge->>SRE: POST /a2a/v1/agents/go-sre-observer (message/stream SSE + Bearer JWT)
    SRE-->>Bridge: SSE: working -> completed (Markdown RCA Artifact)
    Bridge-->>Dev: 返回 task_id 与 RCA 证据摘要
    Dev->>QMD: task_note(kind="verification", text="a2a task_id=... 确认非代码缺陷")
    Dev->>DSH: task_board_manage(action="record-external-outcome", result="succeeded")
    Dev->>QMD: task_handoff(thread_id, next_action="由下一客户端按 RCA 优化网关超时")
```

### 职责防重叠规则

1. **禁止将 `qmd` 当作远程任务队列**：`qmd` 不负责进程生命周期、远程鉴权与流式执行；长任务只由 A2A Server + `task-session-orchestrator` 承接。
2. **禁止将远程 A2A 任务原文直接写入 `qmd` 知识库**：`qmd` 仅记录提炼后的 `decision` / `pitfall` / `verification` 摘要与 `task_id` 引用指针，遵循 `agent-team-harness` 规范中 `KnowledgeIndex` 最小元数据原则。
