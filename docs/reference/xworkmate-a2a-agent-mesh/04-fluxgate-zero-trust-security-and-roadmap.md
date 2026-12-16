---
title: Fluxgate 边缘网关、零信任安全模型与分阶段落地路线图
description: 定义 Fluxgate（Rust + Pingora）承接 A2A SSE 长流与混合分流的配置规范、accounts.svc.plus JWKS 鉴权与 Vault KV v2 凭据契约、全链路 OTel 观测与双层成本熔断，以及 Step 0 至 Phase 2 的跨仓实施路线。
slug: xworkmate-a2a-agent-mesh-04-security-roadmap
lang: zh
date: 2026-12-16
status: proposed-not-applied
tags:
  - fluxgate
  - zero-trust
  - vault
  - jwks
  - observability
  - roadmap
  - reference
---

# 04 · Fluxgate 边缘网关、零信任安全模型与分阶段落地路线图

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。文中 Fluxgate 配置样例、Vault KV v2 逻辑路径及 Phase 0–2 跨仓任务矩阵均为目标实施设计，不包含任何真实密钥或内网地址；未实际执行运行的验证阶段严格保持未验收状态。

---

## 一、Fluxgate 边缘网关与 SSE 零缓冲配置规范

在 1 vCPU / 1 GB RAM 边缘 VPS 或 K3s 混合入口场景下，传统 Go 网关（如 Caddy）在持续长流下易因 Go Runtime 内存滞留触发 OOM（实测高负载 RSS 可达 171–248 MiB），而基于 **Rust + Cloudflare Pingora** 的 **Fluxgate** 空载仅约 `5.4 MiB` RSS、负载下稳定控制在 `34–105 MiB` 区间，且具备以下天然适配 A2A 服务网格的特性：

- **零缓冲流式管道**：`message/stream` 与 `tasks/resubscribe` SSE 帧直通，不因代理缓存阻塞增量事件；
- **客户端断流 499 降噪**：将下游断连引发的 `RST_STREAM` 映射为干净 HTTP 499，避免误报告警风暴；
- **纯 Rust ACME DNS-01 + Vault KV v2 CAS 多节点证书共享**：多节点边缘入口自动同步证书；
- **`--strict-gitops` 与 `ArcSwap` 无缝热重载**：非敏感声明经 GitOps 下发，热重载不中断活跃 SSE 长流。

### 1.1 `Fluxgatefile` A2A 入口声明规范（草案示例）

```caddyfile
{
    http_port 8080
    grace_period 15s
    metrics 127.0.0.1:9102
    log {
        level INFO
    }

    vault {
        addr env(VAULT_ADDR)
        auth approle
        sync dns kv/data/<env>/fluxgate/dns-tokens 5m
    }
}

a2a.svc.plus {
    tls {
        issuer acme {
            email ops@svc.plus
            ca letsencrypt
        }
        dns cloudflare {vault.dns.cf_api_token}
        renew_before 30d
        storage vault kv/data/<env>/fluxgate/certs
    }

    @health path /healthz /readyz
    handle @health {
        reverse_proxy http://a2a-orchestrator.a2a-mesh.svc.cluster.local:8080
    }

    # SSE 长流与断线续订：始终直连 K3s Go Origin，禁止进入短超时 Serverless 边缘
    @a2a_stream {
        path /a2a/v1/agents/* /a2a/v1/tasks/*
        header Accept *text/event-stream*
    }
    handle @a2a_stream {
        reverse_proxy http://a2a-orchestrator.a2a-mesh.svc.cluster.local:8080
    }

    # 短平快 Discovery 与异步提交：边缘 CF Worker 优先 + K3s Go Origin 回退
    @a2a_rpc {
        path /.well-known/agents.json /a2a/v1/*
    }
    handle @a2a_rpc {
        hybrid_proxy {
            mode weighted_failover
            sticky_key header(Authorization)
            retry_safe_methods GET HEAD OPTIONS

            upstream cf_edge https://<task-session-orchestrator-edge-host> {
                weight 80
                rewrite_host <task-session-orchestrator-edge-host>
                header_up X-Forwarded-By fluxgate-a2a
                connect_timeout 800ms
                read_timeout 2000ms
                fallback_on_status 429 501 502 503 504 522 524
            }

            upstream go_origin http://a2a-orchestrator.a2a-mesh.svc.cluster.local:8080 {
                weight 20
                role fallback
                connect_timeout 2000ms
                read_timeout 30000ms
            }
        }
    }
}
```

上线前强制执行离线门禁校验：

```bash
fluxgate validate --strict-gitops --offline --config /etc/fluxgate/Fluxgatefile
```

---

## 二、零信任认证、授权与 Vault KV v2 凭据路径合同

### 2.1 `accounts.svc.plus` JWKS 离线验签与 Scope 模型

复用既有 `accounts.svc.plus/.well-known/jwks.json`（Ed25519 / RS256），所有 A2A 入口统一校验短期 Bearer JWT，并将 `sub`（映射到 `owner_id`）与 `roles` / `scopes` 注入下游请求上下文：

| Scope | 允许操作 | 适用主体 |
| :--- | :--- | :--- |
| `a2a:discover` | 读取 `agents.json` 与 `agent-card.json` | 认证后的 IDE Bridge、DSH Host、Peer Agent |
| `a2a:invoke` | 调用 `message/send`、`message/stream`、`tasks/get`、`tasks/cancel`、`tasks/resubscribe` | 已授权的 Orchestrator / Bridge / Agent |
| `a2a:approve` | 对 `input-required` 提交人工续答决策（仍受本地二次门禁约束） | 人类操作员发起的控制台或受控 CLI 会话 |
| `a2a:admin` | 注册/注销 `a2a_agent_cards` | 仅 CI / GitOps 运维身份 |

### 2.2 Vault KV v2 逻辑路径与字段契约

严格遵循平台零信任红线（[多云 IAM 与 Vault 安全白皮书](../multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md)），所有敏感凭据统一托管于 Vault KV v2（逻辑挂载 `kv`，占位环境 `<env>` 为 `sit` / `uat` / `prod`）：

| Vault 逻辑路径 | 消费方 | 必须字段（示例键名，禁止明文入库） | 最小权限策略 |
| :--- | :--- | :--- | :--- |
| `kv/<env>/svc.plus/services/a2a-agent-mesh/orchestrator` | `task-session-orchestrator` | `TASK_SCHEDULER_TOKEN`, `DATABASE_URL` | 仅 Orchestrator Pod/Worker 可读 |
| `kv/<env>/svc.plus/services/a2a-agent-mesh/bridge` | `a2a-mcp-bridge-go` | `A2A_CLIENT_JWT_SIGNING_OR_EXCHANGE_CRED`, `MCP_BRIDGE_BEARER_TOKEN` | 仅 Bridge ServiceAccount 可读 |
| `kv/<env>/svc.plus/services/a2a-agent-mesh/go-sre-observer` | `go-sre-observer` | `TASK_SCHEDULER_TOKEN`, `INFRA_MCP_READONLY_TOKEN` | 仅授予只读观测 Token，禁止任何写凭据 |
| `kv/<env>/svc.plus/services/a2a-agent-mesh/dsh-headless-worker` | `dsh-headless-worker` | `A2A_WORKER_SERVICE_TOKEN`, `GIT_FORGE_DRAFT_PR_TOKEN` | 仅允许只读与 Draft PR 创建，禁止 `main` 合入与生产部署 Token |

### 2.3 五项核心安全红线

1. **禁止凭据跨边界泄漏**：任何 MCP Tool 返回值、A2A Artifact、DSH 看板摘要与 `qmd` 笔记均须做敏感正则脱敏；禁止在日志打印 Bearer Token、Cookie 或私钥。
2. **禁止多跳无限递归**：A2A Task 携带 `hop_depth`（初始为 `0`），每跨 Agent 委派一跳加 `1`，默认硬上限 `max_hop_depth = 3`，超限立即返回 `rejected`。
3. **写操作双门禁**：任何仓库改动或集群状态调整在 A2A 层必须触发 `input-required`，在 DSH 层必须经过本地 `Permission Gate`，且只产生物理隔离 `git worktree` 的 Draft PR。
4. **`obsyAgentTeams` 隔离使用**：不向 `obsyAgentTeams` 透传生产集群写凭据或未脱敏源码；其控制面故障不得影响自托管 A2A 主网格运行。
5. **公共仓库文档卫生**：`knowledge` 及公共代码仓严禁提交真实域名私有管理端口、真实 Secret、Token 或本机绝对目录路径。

---

## 三、全链路可观测性与双层熔断机制

### 3.1 OpenTelemetry 全链路追踪透传

从桌面 IDE / DSH 到后台服务网格统一透传 W3C `traceparent` 与 Baggage：

- **标准 Span 属性**：`a2a.task_id`、`a2a.context_id`、`a2a.agent_id`、`a2a.skill_id`、`a2a.hop_depth`、`dsh.card_id`、`mcp.tool_name`。
- **遥测汇聚目标**：统一上报至 `observability.svc.plus`（VictoriaMetrics 指标 + VictoriaLogs 结构化日志 + VictoriaTraces 分布式链路 + Grafana 统一告警面板）。

### 3.2 双层成本与循环熔断

- **网格控制面熔断（Orchestrator / Bridge / Agent）**：
  - `max_hop_depth <= 3` 防止 Agent 互调环形死锁；
  - `max_consecutive_tool_errors = 2` 防止因工具参数或鉴权报错反复重试烧光 Token；
  - 默认 `lease_seconds = 60` 与单调 `fencing_token` 防止僵尸 Worker 重复执行。
- **工作台侧预算熔断（`dsh-task-board`）**：
  - 由本地账本强约束 `spendBudgetTokens`（日 Token 消费上限）与 `runLaunchWidth`（并发会话数上限），触发阈值即在调度入队前 Fail-Closed 拒绝。

---

## 四、分阶段实施与跨仓验收路线图

按「先文档契约 → 再本地 POC 联调 → 后自托管生产加固」三阶段推进，各仓库独立开分支提 PR，禁止单仓越界修改或未跑实测宣称验收通过：

| 阶段 | 目标与范围 | 涉及仓库 / 交付物 | 精确验证命令与验收门槛（Gate） |
| :--- | :--- | :--- | :--- |
| **Step 0：架构冻结** *(本专题文档)* | 冻结 ADR-001 选型、Agent Card / MCP Bridge 契约、Orchestrator 增量 DDL 与安全红线 | `ai-workspace-services/knowledge` (`docs/reference/xworkmate-a2a-agent-mesh/*`) | `git diff --check` 零告警；相对路径链接全通；零敏感信息与本机路径泄漏；PR 合入 `main` |
| **Phase 1A：双语言 Bridge + 首个 Go Agent POC** | 实现 `go-sre-observer`（对接 `Infrastructure-MCP-Server` 只读）与 `a2a-mcp-bridge-go` / `a2a-mcp-bridge-ts`；扩展 `task-session-orchestrator` 增量 DDL 与基础 A2A 路由 | `task-session-orchestrator`；新建或选定 Go/TS A2A Bridge 仓库 | `go test -race ./...`；TS `vitest run` / `tsc --noEmit`；实测跨语言发现 `agent-card.json`、SSE `message/stream` 与超 25s 长任务异步 `a2a_get_task` 接续成功 |
| **Phase 1B：DSH 本地集成与 Headless Worker** | 先按 Path A 在 `dsh-connectors` 接入 Bridge；在隔离 Profile 按 Path B 评测 `zyfgood/dsh-a2a` / `ryubyte/dsh-a2a`；验证 `DSH Headless Worker` `input-required` 与 `qmd` 接力 | `dsh-connectors`；独立 DSH Profile 配置；可选 `@ai-workspace-lab/dsh-a2a-server` | `npm run check` / `pnpm test`；独立 Profile 6 项安全与生命周期测试全部通过；验证 `input-required` 与本地 `Permission Gate` 联动且不泄密 |
| **Phase 2：自托管生产加固** | 部署 Fluxgate A2A 入口、配置 `accounts.svc.plus` JWKS 离线验签、落地 Vault KV v2 凭据与 ExternalSecret、打通 OTel Trace 到 `observability.svc.plus`、实施 Form B/A 分流 | `gitops`（K3s HelmRelease / Fluxgatefile）；`playbooks`（Vault/边缘节点）；`fluxgate` | `fluxgate validate --strict-gitops --offline` 通过；K3s `kubectl` 健康与非 root 安全上下文核验；1GB VPS 压测 SSE 长流 RSS 稳定；故障演练验证 `fencing_token` 拒绝旧 Worker 写入 |
