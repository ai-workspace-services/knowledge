---
title: 观测云 Owl + XWorkmate 虚拟 AI 运维团队（4-Bot SRE 闭环）Step-by-Step 实施、部署配置与 Agent Teams 测试验证指南
description: 面向已落地的观测云 Owl CLI（v1.10.0）与 XWorkmate DeepSeek Harness 发行版 4 个独立可选插件，提供完整架构拓扑、Step 1–Step 8 端到端部署配置手册、故障排障清单及验证 Agent Teams 工作模式的 TC-01～TC-10 测试套件。
slug: xworkmate-sre-closed-loop-step-by-step
lang: zh
date: 2026-12-02
status: active
tags:
  - xworkmate
  - deepseek-harness
  - dsh
  - owl
  - guance
  - vault
  - agent-teams
  - sre
  - acp
  - mcp
  - deployment
  - test-cases
---

# 观测云 Owl + XWorkmate 虚拟 AI 运维团队（4-Bot SRE 闭环）Step-by-Step 实施、部署配置与 Agent Teams 测试验证指南

> [!IMPORTANT]
> **文档性质说明**：与偏规划设计的 [01](01-composable-plugin-architecture.md)–[04](04-vault-kv-credentials-security-and-roadmap.md) 规划草案不同，本文是**已落地代码与实机验证后的实施与验收手册**，完整覆盖 **Guance Owl CLI（`v1.10.0`）**、**XWorkmate（`@deepseek-ai/dsh@0.2.2-rc.5` 发行版）**、**Vault Server KV v2 统一凭据面**、**4 个独立可选插件（`builtIn: false`）** 的部署配置，以及面向 `@nanmicoder/dsh-agent-teams@0.1.31` 工作模式的 **10 条端到端测试用例（`TC-01`–`TC-10`）**。  
> 本文所有命令与示例中的 Secret / Token / Key 均已替换为 `<...>` 占位符，**严禁将真实凭据写入文档或 Git 仓库**。

---

## 一、方案全景与插件架构总览

本方案将 **观测云（Guance Cloud）Owl CLI + `owl-diagnostics` Skill**、**OpenTelemetry / Prometheus 观测查询**、**本地 ACP Code Agent（Codex / Gemini / Grok-build CLI，严格禁止 Claude Code CLI）** 与 **XWorkmate 4-Bot SRE 闭环编排** 组合为一套**可自由插拔、内核零硬编码（`builtIn: false`）**的桌面 AI 运维闭环：

1. **宿主壳层零硬编码**：XWorkmate（`ai-workspace-lab/xworkmate-app`）的 `@ai-workspace-lab/xworkmate-ui-layout` 仅暴露通用 UI 插槽 `bot-team.status-cards` 与 `bot-team.sections`，不耦合具体连接器或 SRE 业务逻辑；
2. **能力底座独立交付**：`dsh-subagent-acp`、`dsh-connector-owl`、`dsh-connector-otel-prom` 与 `dsh-sre-agent-loop` 分别位于独立 Git 仓库，均通过 Cordis `ctx.inject(...)` 按需绑定宿主的 `connectors`、`credentials`、`tools`、`webServer`、`slots`、`layout`、`uiWorkspace`、`schedule` 等可选服务，缺失任意插件时自动降级；
3. **统一 Vault KV v2 凭据控制面**：观测云 Owl 与 OTel/Prom 统一共享 Vault KV v2 逻辑路径 `kv/observability/datakit/hk-commercial`（API：`/v1/kv/data/observability/datakit/hk-commercial`），并由宿主机 `dsh-connectors`（`vault-server`）配合 `dsh-credentials` 完成加密读取、内存态注入与日志/响应全量脱敏；
4. **三权分立 + 人工合入闸门**：Alert 分诊（只读）≠ OPS 根因定位（只读 + 生成 RCA Markdown）≠ CodeAgent 隔离修复（仅在临时 `git worktree` 内修改、实跑校验并产出 Draft PR）≠ 人类确认合并（`awaiting_human_review`）与部署后延时回检（`sre_schedule_post_verify`）。

### 1.1 端到端系统架构图

```mermaid
flowchart TB
  subgraph HostShell["XWorkmate Desktop Shell (dsh@0.2.2-rc.5)"]
    UILayout["xworkmate-ui-layout\n(bot-team.status-cards & bot-team.sections)"]
    Connectors["@ai-workspace-lab/dsh-connectors\n(vault-server 连接器 + dsh-credentials)"]
    TeamsCore["@nanmicoder/dsh-agent-teams@0.1.31\n(Staged Plan / DAG Scheduler / Quality Gates)"]
    Workbench["@ai-workspace-lab/dsh-workbench-analytics\n& @deepseek-ai/dsh-schedule"]
  end

  subgraph OptionalPlugins["4 个独立可选插件 (builtIn: false)"]
    ACP["@ai-workspace-lab/dsh-subagent-acp\n(acp_readonly_run / acp_worktree_repair)"]
    OwlPlug["@ai-workspace-lab/dsh-connector-owl\n(owl_sync / owl_show / owl_exec_readonly)"]
    OtelPlug["@ai-workspace-lab/dsh-connector-otel-prom\n(obs_promql / obs_logql / obs_trace / obs_alertmanager)"]
    SreLoop["@ai-workspace-lab/dsh-sre-agent-loop\n(sre-closed-loop Profile & DAG 编排)"]
  end

  subgraph VaultAndLocal["凭据与本地运行时环境"]
    Vault["HashiCorp Vault KV v2\n(kv/observability/datakit/hk-commercial)"]
    OwlCli["本机 Owl CLI v1.10.0\n(~/.local/bin/owl + ~/.owl/)"]
    LocalAcp["本机 ACP Code Agents\n(codex / gemini / grok-build CLI)"]
  end

  subgraph ExternalObs["外部观测平台与报警源"]
    GuanceHK["观测云 香港站点\n(cn6-owl-api.guance.one / cn6-openapi.guance.one)"]
    OSSStack["开源可观测栈 (可选)\n(VictoriaMetrics / Loki / Tempo / Alertmanager)"]
  end

  UILayout -->|动态 Slot 渲染| ACP & OwlPlug & OtelPlug & SreLoop
  Connectors -->|vault-server & credentials| OwlPlug & OtelPlug
  Vault -->|HTTPS / X-Vault-Token| Connectors
  OwlPlug -->|env 注入或本机 DPoP| OwlCli
  OwlCli -->|HTTPS / DPoP 或 DF-API-KEY| GuanceHK
  OtelPlug -->|PromQL / LogQL / Trace / Alerts| GuanceHK & OSSStack
  ACP -->|stdio JSON-RPC 2.0 + 隔离 git worktree| LocalAcp
  SreLoop -->|Profile / Tool Policies / Webhook| TeamsCore & Workbench
  SreLoop -->|可选调用观测与修复能力| OwlPlug & OtelPlug & ACP
```

### 1.2 仓库、插件、Slot 与路由全矩阵

| 仓库 | 已验证基线提交 | 核心定位 (`builtIn`) | UI Slot 注册 (`bot-team.*`) | 注册工具 (`tools`) / 技能 | Desktop HTTP 路由 (`verifyDesktop`) |
| --- | --- | --- | --- | --- | --- |
| `ai-workspace-lab/xworkmate-app` | `cf2ab944`, `38faf8b7` | 发行版外壳（通用 Slot + `dsh-connectors` 同步） | 宿主提供 `bot-team.status-cards` & `bot-team.sections` | — | `/plugins/connectors/test`、`/plugins/connectors/vault/local-token` |
| `ai-workspace-lab/dsh-connectors` | `b279ef3` | 连接器与凭据基础设施 | 挂载于 设置 → 连接器 | `mcp-bridge` 动态工具 | `POST /plugins/connectors/test`、`POST /plugins/connectors/vault/local-token` |
| `ai-workspace-lab/dsh-subagent-acp` | `f3743ee` | ACP stdio 子代理与隔离 `git worktree` 修复（`builtIn: false`，**严格禁止 Claude Code CLI**） | `bot-team.status-cards`（`id: subagent-acp-status`, `order: 10`） | `acp_readonly_run`、`acp_worktree_repair`；Providers: `codex-acp`、`gemini-acp`、`grok-build-acp`（`grok agent stdio`） | `GET /plugins/subagent-acp/status` |
| `ai-workspace-lab/dsh-connector-owl` | `ad5055f` | 观测云 Owl CLI 适配器、在线配置面板与 stdio MCP 桥（`builtIn: false`） | `bot-team.status-cards`（`id: connector-owl-status`, `order: 20`） | `owl_sync`、`owl_show`、`owl_exec_readonly`、`owl_data_show`（另在 `guance-owl` connector 注册） | `GET /plugins/connector-owl/status`、`POST /plugins/connector-owl/sync`、`GET`/`POST /plugins/connector-owl/config` |
| `ai-workspace-lab/dsh-connector-otel-prom` | `63f0671` | OTel / Prometheus / Loki / Tempo / Alertmanager / 观测云 OpenAPI（`builtIn: false`） | `bot-team.status-cards`（`id: connector-otel-prom-status`, `order: 30`） | `obs_promql_query`、`obs_logql_query`、`obs_trace_query`、`obs_alertmanager_alerts` | `GET /plugins/connector-otel-prom/status` |
| `ai-workspace-lab/dsh-sre-agent-loop` | `301e89c` | 4-Bot SRE 闭环编排、风暴去重、RCA 与工作台联动（`builtIn: false`） | `bot-team.sections`（`id: sre-virtual-ops-team`, `order: 10`） | `sre_alert_triage`、`sre_write_rca_report`、`sre_schedule_post_verify`；内置 Skills: `sre-incident-loop`、`ops-rca`、`alert-oncall` | `GET /plugins/sre-agent-loop/{status,profile,incidents}`、`POST /plugins/sre-agent-loop/alerts` |

---

## 二、虚拟 AI 运维团队 · 观测驱动闭环（`sre-closed-loop`）与 4-Bot DAG

### 2.1 Profile 核心定义（对齐 `@nanmicoder/dsh-agent-teams@0.1.31`）

在 `dsh-sre-agent-loop/src/profiles.ts` 中，`SRE_CLOSED_LOOP_PROFILE` 定义了面向故障应急的声明式 4-Bot 编排契约：

- **Profile ID**：`sre-closed-loop`
- **领航员（Captain）**：`sre-navigator`
- **描述**：`4-Bot SRE closed-loop incident response team: alert triage, read-only observability RCA, isolated worktree repair (Draft PR), and human-gated review + post-deploy verification.`
- **任务规划模式**：`taskPlanning: "seed"`（使用预设 4 节点依赖 DAG）
- **质量与评审策略（`reviewPolicy`）**：
  - `requirementsMinRounds: 1`
  - `codeMaxRounds: 3`
  - `maxRepairAttempts: 2`
  - `requiredReviewers: ["ops-analyst"]`

### 2.2 4-Bot 编排闭环 DAG

```mermaid
flowchart LR
  T1["③ Alert Bot\nt1-triage (入口节点)\nassignee: alert-oncall\npolicy: sre-alert-oncall"]
  T2["② OPS Bot\nt2-rca (前置: t1-triage)\nassignee: ops-analyst\npolicy: sre-ops-readonly"]
  T3["④ CodeAgent Bot\nt3-repair (前置: t2-rca)\nassignee: codeagent-fixer\npolicy: sre-acp-worktree"]
  T4["① SRE 领航员 + OPS Bot 复核\nt4-review (前置: t3-repair)\nassignee: ops-analyst\nrequiredReviewers: ops-analyst"]
  Gate["人类确认合入\n(awaiting_human_review)"]
  Verify["发布后延时回检\n(sre_schedule_post_verify)"]

  T1 --> T2 --> T3 --> T4 --> Gate --> Verify
```

### 2.3 角色职责与最小权限 Tool Policy 矩阵

> 所有 `member` 统一自动继承 `AGENT_TEAMS_MEMBER_TOOLS`（`agent_teams_claim_task`、`agent_teams_update_task`、`agent_teams_send_message`、`agent_teams_status`），且只读成员禁止授予任何 `AGENT_TEAMS_CAPTAIN_TOOLS`。

| 任务节点 | Bot 显示名 / Member | `tool_policy` | 核心职责与前置依赖 | `allow` 允许清单 | `deny` 显式禁止清单 |
| --- | --- | --- | --- | --- | --- |
| **`t1-triage`**（入口节点） | **③ Alert Bot**（`alert-oncall`） | `sre-alert-oncall` | 告警标准化、风暴指纹去重（`300000` ms 冷却）、只读事件/错误初筛、P0–P3 定级；**无前置依赖** | `owl_query_events`、`owl_get_errors`、`otel_query_metrics`、`otel_query_logs`、`acp_readonly_run`、`sre_alert_triage` + Member 协调工具 | 全部 `FORBIDDEN_READONLY_WRITE_TOOLS`（如 `acp_worktree_repair`、`fs_write`、`write_file`、`bash`、`run_command`、`git_push`、`pr_merge`、`prod_deploy` 等）以及 `sre_write_rca_report`、`sre_schedule_post_verify` |
| **`t2-rca`** | **② OPS Bot**（`ops-analyst`） | `sre-ops-readonly` | 关联 Owl DQL / OTel / Prom / Logs / Traces 与只读源码分析，产出区分事实与推断的 Markdown RCA 报告；**前置：`t1-triage`** | `owl_query_events`、`owl_get_errors`、`owl_query_traces`、`owl_service_topology`、`otel_query_metrics`、`otel_query_logs`、`otel_query_traces`、`prom_query_range`、`acp_readonly_run`、`sre_write_rca_report` + Member 协调工具 | 全部 `FORBIDDEN_READONLY_WRITE_TOOLS` 以及 `sre_schedule_post_verify` |
| **`t3-repair`** | **④ CodeAgent Bot**（`codeagent-fixer`） | `sre-acp-worktree` | 在 `os.tmpdir()/dsh-acp-worktrees/` 隔离 `git worktree` 中最小改动修复、实跑测试并产出 Draft PR 与回滚说明；**前置：`t2-rca`** | `acp_worktree_repair`、`acp_readonly_run`、`sre_schedule_post_verify` + Member 协调工具 | 全部 `FORBIDDEN_ADMIN_DEPLOY_TOOLS`（`prod_deploy`、`prod_rollback`、`k8s_apply`、`helm_upgrade`、`terraform_apply`、`vault_write`、`secret_write`、`git_push_main`、`pr_merge`、`admin_exec`） |
| **`t4-review`** | **① SRE 领航员**（`sre-navigator` + `ops-analyst`） | `sre-ops-readonly` + 领航员审批权 | 对照 RCA 报告验收 Draft PR 修复与测试证据，停在 `awaiting_human_review` 等待人工合并，并安排发布后回检；**前置：`t3-repair`** | 同 `sre-ops-readonly`；`sre-navigator` 作为 Captain 调度全局并受 Web Plan / 合入人类门禁约束 | 禁止自批自写、禁止自动合入 `main`、禁止直接变更生产流量 |

### 2.4 Bot 团队面板交互操作（`VirtualOpsTeamSection`）

打开 XWorkmate 左侧 **Bot 团队 · Agent Teams**，即可看到动态装配的 **虚拟 AI 运维团队 · 观测驱动闭环** 面板及 4 个操作按钮：
- **启动 4-Bot SRE 闭环**：打开新的工作区对话并切回主对话流（通过 AgentTeams 启动 `sre-closed-loop` 协作）；
- **模拟告警演练**：向本机 `POST /plugins/sre-agent-loop/alerts` 发送演练告警，触发分诊、去重、事件台账记录与工作台看板写入；
- **打开工作台看板**：跳转至 `@ai-workspace-lab/dsh-workbench-analytics`（或回退 `task-board`）查看对应 Incident 卡片；
- **刷新**：拉取最新 `/plugins/sre-agent-loop/status`、`/profile`、`/incidents` 状态与统计计数。

---

## 三、Step-by-Step 完整部署与配置指南（Step 1 – Step 8）

### Step 1：宿主机前置环境准备

1. 确认运行时工具链就绪：
   - **Node.js `>= 22`** 与 **`pnpm`**（各独立插件构建与单测所需）；
   - **`git`、`curl`、`tar`、`bash`**；
   - **HashiCorp `vault` CLI**（用于向 `https://vault.svc.plus` 执行 `vault kv get/patch`）及本地 `~/.vault-token`；
   - **本地 Code Agent CLI**（至少其一，供 `dsh-subagent-acp` 调用）：`codex` CLI、`gemini` CLI 与/或 `grok` CLI（`grok agent stdio`；**严格禁止 Claude Code CLI，包括 `custom` 命令透传**）。
2. 确认 XWorkmate 运行时 Profile 目录存在（macOS 默认路径）：
   ```bash
   export XW_DSH_HOME="$HOME/Library/Application Support/plus.svc.xworkmate/dsh-home"
   export XW_PROFILE_DIR="$XW_DSH_HOME/profiles/xworkmate-distro"
   ls -la "$XW_PROFILE_DIR"
   ```

---

### Step 2：安装观测云 Owl CLI（`v1.10.0`）与 `owl-diagnostics` Skill

#### 2.1 选择站点对应的 `OWL_REGISTRY_ENDPOINT`

> [!CAUTION]
> `OWL_REGISTRY_ENDPOINT` 必须填写站点根地址，**严禁在末尾拼接 `/api/v1`**。

| 部署类型 | 站点 | 官方 `OWL_REGISTRY_ENDPOINT` |
| --- | --- | --- |
| SaaS | 中国区1（杭州） | `https://owl-api.guance.com` |
| SaaS | 中国区2（宁夏） | `https://aws-owl-api.guance.com` |
| SaaS | 中国区4（广州） | `https://cn4-owl-api.guance.com` |
| **SaaS** | **中国区6（香港）** | **`https://cn6-owl-api.guance.one`** |
| SaaS | 全球区1（俄勒冈） | `https://us1-owl-api.guance.com` |
| SaaS | 欧洲区1（法兰克福） | `https://eu1-owl-api.guance.one` |
| SaaS | 亚太区1（新加坡） | `https://ap1-owl-api.guance.one` |
| SaaS | 亚太区2（新加坡） | `https://ap2-owl-api.guance.com` |
| SaaS | 非洲区1（南非） / 印尼区1（雅加达） / 免费专区（北京） | `https://za1-owl-api.guance.com` / `https://id1-owl-api.guance.com` / `https://cn3-owl-api.guance.com` |
| 私有部署版 | 自建环境 | 以实际私有部署提供的 Endpoint 为准 |

#### 2.2 安装 `owl` CLI（以中国区6香港站为例）

```bash
OWL_INSTALL_BASE_URL="https://static.guance.com/owl" \
OWL_REGISTRY_ENDPOINT="https://cn6-owl-api.guance.one" \
bash -c "$(curl -fsSL https://static.guance.com/owl/install.sh)" -- --yes --skip-path

export PATH="$HOME/.local/bin:/usr/local/bin:$PATH"
```

- 默认安装路径：`$HOME/.local/bin/owl`（不可写时回退 `/usr/local/bin/owl`）；
- 配置文件目录：`$HOME/.owl/config.yaml`（同时记录 `cache/` 与 `data/`）。

验证 CLI 安装与工具目录同步：

```bash
owl --version
owl config show
owl sync
owl category list -f json | head -n 20
owl list -f json | head -n 20
owl show owl.metric.list
```

> 成功标准：`owl sync` 完成目录同步，`owl list -f json` 可列出完整工具列表（实测香港站当前为 **15 个分类、83 个工具**）。

#### 2.3 安装 `owl-diagnostics` Skill

从官方仓库 `https://github.com/GuanceCloud/ai-skills/tree/main/owl-diagnostics` 拉取并安装到本机共享 Skill 目录 `~/.agents/skills/owl-diagnostics/`：

```bash
TMP_SKILLS=$(mktemp -d)
git clone --depth 1 --filter=blob:none --sparse https://github.com/GuanceCloud/ai-skills.git "$TMP_SKILLS"
cd "$TMP_SKILLS"
git sparse-checkout set owl-diagnostics
mkdir -p "$HOME/.agents/skills/owl-diagnostics"
cp -R "$TMP_SKILLS/owl-diagnostics/"* "$HOME/.agents/skills/owl-diagnostics/"
rm -rf "$TMP_SKILLS"
```

安装后确认可读：`$HOME/.agents/skills/owl-diagnostics/SKILL.md`，其核心约束已被 `dsh-connector-owl` 在代码层强制执行（DQL 三段式 `owl.data.show_dql_namespace` → `owl.data.check_dql` → `owl.data.query`、13 位毫秒时间戳、时间跨度 `<= 7 天`、禁止 DQL 内联 `[5m]` 相对窗口、必须校验 JSON `success` 与 `error` 字段而非仅看退出码 `0`）。

---

### Step 3：配置观测云查询凭据与 HashiCorp Vault KV v2 统一路径

#### 3.1 区分观测云三类凭据（排障最高频踩坑点）

| 凭据类型 | 典型前缀 / 来源 | 用途 | 能否用于 Owl CLI / OpenAPI 查询？ | 能否写入 Vault KV v2？ |
| --- | --- | --- | --- | --- |
| **`DATAWAY_TOKEN` / `OTEL_TOKEN`** | `tkn_...`（36 位，DataKit 安装指令内） | DataKit / OTLP 向 `cn6-openway.guance.com` **数据上报** | **不能**（会返回 `401 ft.InvalidAPIKey`） | 可以（作为 DataKit / OTLP 上报配置） |
| **`OWL_TEMP_CODE`** | 观测云 Studio Owl 集成页面生成（30 分钟有效，用完即焚） | 仅用于 `owl login --dpop` 一次性换绑 DPoP | 不能直接作 `OWL_TOKEN` | **严禁写入**（插件与安全基线会直接拒绝） |
| **工作空间 API Key（`DF-API-KEY`）** | 观测云控制台 → **管理 → API Key 管理 → 新建 API Key** | `cn6-owl-api.guance.one`（`OWL_TOKEN`/`OWL_API_KEY`）与 `cn6-openapi.guance.one`（`df_api_key`）**只读查询** | **可以（推荐）** | **可以**（建议仅授予只读查询权限） |

#### 3.2 统一写入 Vault KV v2（`kv/observability/datakit/hk-commercial`）

`dsh-connector-owl` 与 `dsh-connector-otel-prom` 均已统一默认读取逻辑路径 **`kv/observability/datakit/hk-commercial`**（KV v2 API：`/v1/kv/data/observability/datakit/hk-commercial`，CLI `-mount="kv" "observability/datakit/hk-commercial"`）。

如果该路径中已存在 `DATAWAY_*` / `OTEL_*` 字段，**务必使用 `vault kv patch` 追加字段**，以免覆盖原有字段：

1. **追加观测云 Owl 查询凭据**（供 `dsh-connector-owl`）：
   ```bash
   export VAULT_ADDR="https://vault.svc.plus"
   export VAULT_TOKEN="$(cat ~/.vault-token)"

   vault kv patch -mount="kv" "observability/datakit/hk-commercial" \
     OWL_REGISTRY_ENDPOINT="https://cn6-owl-api.guance.one" \
     OWL_TOKEN="<从观测云-管理-API-Key管理-创建的Key>"
   ```
   > `dsh-connector-owl` 支持按优先级自动读取字段：`OWL_API_KEY` → `owl_api_key` → `OWL_TOKEN` → `owl_token` → `token` → `DF_API_KEY` → `df_api_key`；Endpoint 支持 `OWL_REGISTRY_ENDPOINT` / `owl_registry_endpoint` / `endpoint` / `registry_endpoint`。

2. **追加观测云 OpenAPI（或开源栈）查询字段**（供 `dsh-connector-otel-prom`）：
   ```bash
   # 选项 A：接入观测云香港站 OpenAPI (region 会自动映射 https://cn6-openapi.guance.one)
   vault kv patch -mount="kv" "observability/datakit/hk-commercial" \
     region="cn-hongkong" \
     metrics_url="https://cn6-openapi.guance.one" \
     logs_url="https://cn6-openapi.guance.one" \
     traces_url="https://cn6-openapi.guance.one" \
     alertmanager_url="https://cn6-openapi.guance.one" \
     auth_type="df-api-key" \
     df_api_key="<从观测云-管理-API-Key管理-创建的Key>"

   # 选项 B：若接自建开源栈 (VictoriaMetrics / Loki / Tempo / Alertmanager)
   vault kv patch -mount="kv" "observability/datakit/hk-commercial" \
     metrics_url="https://vm.example.com" \
     logs_url="https://loki.example.com" \
     traces_url="https://tempo.example.com" \
     alertmanager_url="https://alertmanager.example.com" \
     auth_type="bearer" \
     bearer_token="<your-bearer-token>"
   ```

3. **可选：写入外部告警 Webhook HMAC-SHA256 验签密钥**（供 `POST /plugins/sre-agent-loop/alerts` 接收集群外部告警）：
   ```bash
   vault kv put -mount="kv" "prod/svc.plus/services/sre-agent-loop/webhooks/alertmanager" \
     hmac_secret="<your-webhook-hmac-secret>"
   ```

#### 3.3 备选：使用本机 `owl login --dpop`（不向 Vault 存长期 Key）

若仅在当前宿主机使用，可用 Studio 临时码执行 DPoP 换绑：

```bash
export PATH="$HOME/.local/bin:$PATH"
owl login --dpop
owl profile list -f json
```

确认输出中 `active: true` 的 Profile 显示 `"configured": true`。`dsh-connector-owl` 会自动探测到 `owl profile list -f json` 并标注为 `已就绪 (本机 Owl Profile / DPoP)`（`credentialSource: "cli-profile"`）。

---

### Step 4：部署与安装 4 个可选插件到 XWorkmate

#### 4.1 `builtIn: false` 插件声明与 `cordis.patch.yml` 契约

4 个可选插件各自在 `package.json` 声明 `"dsh": { "builtIn": false, "bundle": { "patch": "./cordis.patch.yml" } }`，对应的 `cordis.patch.yml` 分别为：

- `@ai-workspace-lab/dsh-subagent-acp` → `- insert: [{ id: subagent-acp, name: '@ai-workspace-lab/dsh-subagent-acp' }]`
- `@ai-workspace-lab/dsh-connector-owl` → `- insert: [{ id: connector-owl, name: '@ai-workspace-lab/dsh-connector-owl' }]`
- `@ai-workspace-lab/dsh-connector-otel-prom` → `- insert: [{ id: connector-otel-prom, name: '@ai-workspace-lab/dsh-connector-otel-prom' }]`
- `@ai-workspace-lab/dsh-sre-agent-loop` → `- insert: [{ id: sre-agent-loop, name: '@ai-workspace-lab/dsh-sre-agent-loop' }]`

#### 4.2 标准挂载方式（通过 `dshmarket` 或 `profiles/xworkmate-distro/package.json`）

在 XWorkmate 的运行时 Profile `$XW_PROFILE_DIR/package.json` 中，4 个插件与同伴插件挂载在 `dependencies` 与 `dsh.profile.bundles` 末尾（不影响核心默认发行清单）：

```json
{
  "dependencies": {
    "@ai-workspace-lab/dsh-workbench-analytics": "github:ai-workspace-lab/dsh-workbench-analytics",
    "@ai-workspace-lab/dsh-subagent-acp": "github:ai-workspace-lab/dsh-subagent-acp",
    "@ai-workspace-lab/dsh-connector-owl": "github:ai-workspace-lab/dsh-connector-owl",
    "@ai-workspace-lab/dsh-connector-otel-prom": "github:ai-workspace-lab/dsh-connector-otel-prom",
    "@ai-workspace-lab/dsh-sre-agent-loop": "github:ai-workspace-lab/dsh-sre-agent-loop"
  }
}
```

#### 4.3 本地源码构建校验与增量同步（开发/预发验收流程）

```bash
export XW_PROFILE_NM="$HOME/Library/Application Support/plus.svc.xworkmate/dsh-home/profiles/xworkmate-distro/node_modules/@ai-workspace-lab"

for pkg in dsh-subagent-acp dsh-connector-owl dsh-connector-otel-prom dsh-sre-agent-loop; do
  repo="$HOME/workspaces/ai-workspace-lab/$pkg"
  (cd "$repo" && pnpm install && pnpm run check)
  mkdir -p "$XW_PROFILE_NM/$pkg"
  rsync -a --delete "$repo/lib/" "$XW_PROFILE_NM/$pkg/lib/"
  cp "$repo/package.json" "$repo/cordis.patch.yml" "$repo/README.md" "$repo/README.zh.md" "$XW_PROFILE_NM/$pkg/"
  if [ -d "$repo/skills" ]; then
    rsync -a --delete "$repo/skills/" "$XW_PROFILE_NM/$pkg/skills/"
  fi
done
```

同步完成后重启 `/Applications/XWorkmate.app` 让 DSH Host 与 WebView 重新加载最新插件资产。

---

### Step 5：配置 XWorkmate Vault Server 连接器

1. 打开 XWorkmate **设置 → 连接器 → Vault Server**（`id: vault-server`）：
   - **API / 实例基础地址（`baseUrl`）**：`https://vault.svc.plus`
   - **Vault 命名空间（`namespace`）**：开源版留空（仅 Vault Enterprise / HCP 填写）
   - **回退环境变量名（`envRef`）**：`VAULT_TOKEN`
2. 凭据配置（任选其一）：
   - **推荐（本机一键导入）**：点击页面内置的 **「使用 ~/.vault-token 导入并验证」**（调用 `POST /plugins/connectors/vault/local-token` 读取 `~/.vault-token`、校验 `/v1/sys/health` 与 `/v1/auth/token/lookup-self` 并保存至 `dsh-credentials`）；
   - **手动输入**：填入 Vault Token 后点击 **「保存令牌到 DSH 凭据存储」**，再点击 **「测试连接」**（支持直接基于当前未保存表单的草稿值发起 `POST /plugins/connectors/test` 握手）。

---

### Step 6：配置观测云 Owl 连接器（卡片内联配置 / HTTP API）

在 XWorkmate **Bot 团队 · Agent Teams → 观测云 Owl 连接器** 卡片点击 **「配置」**（对应桌面鉴权接口 `GET`/`POST /plugins/connector-owl/config`）：

- **非敏感运行时配置**（持久化写入 `$DSH_HOME/storages/connector-owl.json`，文件权限 `0600`，严禁写入 Token）：
  - `owlBinary`：默认 `owl`，建议在 macOS GUI 下明确填写 `/Users/<user>/.local/bin/owl`（支持 `~/...` 展开）
  - `vaultPath`：默认 `kv/observability/datakit/hk-commercial`
  - `vaultBaseUrl`：可选覆写（建议填 `https://vault.svc.plus`，避免重启后因连接器草稿未加载导致状态闪烁）
  - `owlEndpoint`：例如香港站 `https://cn6-owl-api.guance.one`
  - `reportsDir`：默认 `./owl-reports`；`timeoutMs`：默认 `30000`
- **直连凭据（可选）**：若未写入 Vault，可直接在该表单填写长期 `OWL_TOKEN`，插件仅将其写入加密 `dsh-credentials`（`connectors/guance-owl`）。
- **运行时凭据解析优先级**：`connector`（DSH 直连凭据） → `vault`（Vault KV v2） → `cli-profile`（本机 `owl login --dpop`）。

---

### Step 7：启用 `@nanmicoder/dsh-agent-teams` 并装载 `sre-closed-loop` Profile

> [!NOTE]
> XWorkmate 默认发行版 `profiles/xworkmate-distro/cordis.patch.yml` 中初始存在 `id: agent-teams` 且 `disabled: true`。若要通过斜杠命令 `/agent-teams --profile sre-closed-loop <目标>` 真实驱动多智能体协作团队，需先解除 `disabled: true` 并按照 `@nanmicoder/dsh-agent-teams@0.1.31` 的 Config Schema 注入 `profiles` 与 `toolPolicies`。

可通过 `GET http://127.0.0.1:<DSH_PORT>/plugins/sre-agent-loop/profile` 导出已对齐 Schema 的完整 `profile`（`toAgentTeamsProfileConfig(SRE_CLOSED_LOOP_PROFILE)`）与 `toolPolicies`（`SRE_TOOL_POLICIES`），并配置到 `$XW_PROFILE_DIR/cordis.patch.yml` 的 `agent-teams` 节点（核心结构如下）：

```yaml
- id: agent-teams
  name: '@nanmicoder/dsh-agent-teams'
  config:
    stateDir: .agent-teams
    memberProvider: spawn
    slashCommand: true
    toolPolicies:
      sre-alert-oncall:
        allow:
          - owl_sync
          - owl_show
          - owl_exec_readonly
          - owl_data_show
          - obs_promql_query
          - obs_logql_query
          - obs_alertmanager_alerts
          - acp_readonly_run
          - sre_alert_triage
          - agent_teams_claim_task
          - agent_teams_update_task
          - agent_teams_send_message
          - agent_teams_status
        deny:
          - acp_worktree_repair
          - fs_write
          - fs_edit
          - str_replace_editor
          - write_file
          - edit_file
          - bash
          - shell_exec
          - run_command
          - prod_deploy
          - prod_rollback
          - k8s_apply
          - helm_upgrade
          - terraform_apply
          - git_push
          - pr_merge
          - sre_write_rca_report
          - sre_schedule_post_verify
      sre-ops-readonly:
        allow:
          - owl_sync
          - owl_show
          - owl_exec_readonly
          - owl_data_show
          - obs_promql_query
          - obs_logql_query
          - obs_trace_query
          - obs_alertmanager_alerts
          - acp_readonly_run
          - sre_write_rca_report
          - agent_teams_claim_task
          - agent_teams_update_task
          - agent_teams_send_message
          - agent_teams_status
        deny:
          - acp_worktree_repair
          - fs_write
          - fs_edit
          - str_replace_editor
          - write_file
          - edit_file
          - bash
          - shell_exec
          - run_command
          - prod_deploy
          - prod_rollback
          - k8s_apply
          - helm_upgrade
          - terraform_apply
          - git_push
          - pr_merge
          - sre_schedule_post_verify
      sre-acp-worktree:
        allow:
          - acp_worktree_repair
          - acp_readonly_run
          - sre_schedule_post_verify
          - agent_teams_claim_task
          - agent_teams_update_task
          - agent_teams_send_message
          - agent_teams_status
        deny:
          - prod_deploy
          - prod_rollback
          - k8s_apply
          - helm_upgrade
          - terraform_apply
          - vault_write
          - secret_write
          - git_push_main
          - pr_merge
          - admin_exec
    profiles:
      sre-closed-loop:
        taskPlanning: seed
        description: >-
          4-Bot SRE closed-loop incident response team: alert triage, read-only
          observability RCA, isolated worktree repair (Draft PR), and human-gated
          review + post-deploy verification.
        protocol: >-
          t1-triage (alert-oncall) -> t2-rca (ops-analyst) -> t3-repair
          (codeagent-fixer) -> t4-review (ops-analyst + human gate). Never
          auto-merge to main or mutate production directly. Bounded retries &
          fail-fast circuit breaker: retry any failing observability/ACP tool
          at most once; on auth/config blockers (401/403/missing
          OWL_TOKEN/not configured), record the blocker, fall back once to
          read-only local inspection if a workspace exists, and short-circuit
          t3-repair/t4-review to a No-Op/Readiness-Gap outcome without
          fabricating edits or bouncing needs_revision in a loop.
        executionPrompt: >-
          You are sre-navigator, Captain of the SRE closed-loop response team.
          Coordinate alert-oncall, ops-analyst, and codeagent-fixer strictly
          along the seed DAG. Enforce bounded retries (at most 1 retry on any
          failing tool; never repeat identical failing calls) and fail-fast
          circuit breaking: if telemetry backends report 401/403/not
          configured/missing credentials or t2-rca concludes
          no_active_incident / insufficient_evidence / no_confirmed_defect, do
          not loop or force code edits — let codeagent-fixer emit a structured
          No-Op / Readiness-Gap summary and have ops-analyst converge t4-review
          directly to awaiting_human_review. Require evidence-backed RCA before
          real repairs, enforce isolated worktree Draft PRs only, and always
          halt at awaiting_human_review until an operator approves.
        reviewPolicy:
          requirementsMinRounds: 1
          codeMaxRounds: 3
          maxRepairAttempts: 2
          requiredReviewers:
            - ops-analyst
        members:
          - name: alert-oncall
            role: Alert Triage & Storm Deduplication Specialist (read-only)
            tool_policy: sre-alert-oncall
          - name: ops-analyst
            role: Read-only Observability RCA & Review Specialist
            tool_policy: sre-ops-readonly
          - name: codeagent-fixer
            role: Isolated Worktree Repair & Verification Specialist
            tool_policy: sre-acp-worktree
        tasks:
          - id: t1-triage
            subject: Normalize alert, deduplicate storm, and establish incident blast radius
            assignee: alert-oncall
            dependencies: []
          - id: t2-rca
            subject: Correlate telemetry and publish evidence-backed Markdown RCA report
            assignee: ops-analyst
            dependencies:
              - t1-triage
          - id: t3-repair
            subject: Prepare isolated worktree fix, run checks, and open Draft PR artifact
            assignee: codeagent-fixer
            dependencies:
              - t2-rca
          - id: t4-review
            subject: Review repair against RCA & gate for human merge + post-verify schedule
            assignee: ops-analyst
            dependencies:
              - t3-repair
```

> [!NOTE]
> - 所有 `toolPolicies.<id>.allow` **必须且只能**填写宿主已真实注册的全局工具名（`dsh-tools` 的 `tools.restrict()` 会在 `allow` 出现未注册工具名时直接报错阻断子代理拉起）。
> - `sre-closed-loop` 内置**防死循环熔断协议（Fail-Fast & No-Op Short-Circuit）**：插件自身保持 100% 通用零环境硬编码，通过「单次失败最多重试 1 次、遇到 `401/未配置` 立即记为阻塞项并只读回退检查本地仓库、证据不足时 `t3-repair` 走 No-Op 短路、`t4-review` 直接收敛至 `awaiting_human_review`」避免在观测未就绪或无目标仓时陷入 `needs_revision` 死循环。
> - 启用并重启 XWorkmate 后，`@nanmicoder/dsh-agent-teams` 会自动注册通用命令 `/agent-teams --profile sre-closed-loop <目标>` 以及短命令 `/agent-teams-sre-closed-loop <目标>`。

---

### Step 8：端到端验收命令与常见故障排障手册

#### 8.1 宿主机与桌面端口全链路校验

先获取当前 XWorkmate 运行的 DSH Host 端口，然后依次核查 4 个插件与 Owl CLI：

```bash
DSH_PORT=$(pgrep -fl 'host\.mjs --host 127\.0\.0\.1 --port ' | sed -n 's/.*--port \([0-9]*\).*/\1/p' | head -n1)
echo "Active DSH port: $DSH_PORT"

# 1. 若刚重启过 XWorkmate，可先确保 vault-server 已加载 ~/.vault-token
curl -sS -X POST "http://127.0.0.1:${DSH_PORT}/plugins/connectors/vault/local-token" \
  -H "content-type: application/json" \
  -d '{"baseUrl":"https://vault.svc.plus","envRef":"VAULT_TOKEN"}' >/dev/null

# 2. 检查 4 个可选插件状态
curl -sS "http://127.0.0.1:${DSH_PORT}/plugins/subagent-acp/status"
echo ""
curl -sS "http://127.0.0.1:${DSH_PORT}/plugins/connector-owl/status"
echo ""
curl -sS -X POST "http://127.0.0.1:${DSH_PORT}/plugins/connector-owl/sync" | head -c 300
echo ""
curl -sS "http://127.0.0.1:${DSH_PORT}/plugins/connector-otel-prom/status"
echo ""
curl -sS "http://127.0.0.1:${DSH_PORT}/plugins/sre-agent-loop/status"
echo ""

# 3. 命令行验证 Owl 实查（使用工作空间 OpenAPI Key 或完成过 owl login --dpop）
export PATH="$HOME/.local/bin:$PATH"
OWL_REGISTRY_ENDPOINT="https://cn6-owl-api.guance.one" \
OWL_TOKEN="<从观测云API-Key管理创建的Key>" \
owl exec owl.data.show_dql_namespace -f json
```

#### 8.2 常见故障排障表（基于实机排查沉淀）

| 现象 / 报错信息 | 根因定位 | 修复方案 |
| --- | --- | --- |
| `Vault token is not configured in Host credentials (connectors/vault-server)` | `vault-server` 未配置，或点击了保存草稿前直接点测试 | 先升级/同步最新版 `dsh-connectors`（`b279ef3`），在设置页点 **「使用 ~/.vault-token 导入并验证」** 或填入 Token 后点 **「保存令牌到 DSH 凭据存储」** |
| `Vault secret at kv/observability/datakit/hk-commercial is missing OWL_TOKEN` | Vault 路径中仅含 DataKit / OTLP 上报字段（`DATAWAY_*` / `OTEL_*`），尚未写入 `OWL_TOKEN` | 到观测云 **管理 → API Key 管理** 新建只读 API Key，执行 `vault kv patch -mount="kv" "observability/datakit/hk-commercial" OWL_REGISTRY_ENDPOINT="https://cn6-owl-api.guance.one" OWL_TOKEN="<API-Key>"`；或执行 `owl login --dpop` |
| `ft.OwlForwardSignatureUnavailable: Owl forwarding requires exactly one supported credential` | `owl exec` 执行时既未设置 `OWL_TOKEN`/`OWL_API_KEY`，本机 `owl profile list -f json` 也为 `configured: false`（`profile requires an api-key`） | 确认至少一种鉴权生效：传入 `OWL_TOKEN` 环境变量，或通过 `owl login --dpop` 完成 Studio 临时码换绑 |
| `ft.InvalidAPIKey`（`401 Invalid API Key`） | 将 DataKit 上报用的 `tkn_...`（`DATAWAY_TOKEN`）误填入 `OWL_TOKEN` | 替换为观测云工作空间 **管理 → API Key 管理** 创建的 OpenAPI 查询 Key，**不要**使用 DataKit 安装脚本里的 `tkn_*` |
| `owl sync` 输出 `Synced 0 categories.` 导致插件缓存工具数为 0 | `owl v1.10.0` 热缓存执行 `owl sync` 仅返回文本摘要、不输出工具数组 | 升级 `@ai-workspace-lab/dsh-connector-owl` 至 `>= 9a51e4b`（自动跟进 `owl list -f json` 并兼容 `categoryId`） |
| macOS GUI 打开 XWorkmate 显示 `未检测到 owl CLI` | GUI 应用启动环境 `PATH` 可能未包含 `~/.local/bin` | 在 Owl 卡片点击 **「配置」**，将 `owl CLI 路径` 设为 `~/.local/bin/owl` 或 `/Users/<user>/.local/bin/owl` 并保存 |

---

## 四、Agent Teams 工作模式验证测试套件（`TC-01` – `TC-10`）

为系统性验证 **4-Bot SRE 闭环与 `@nanmicoder/dsh-agent-teams` 调度机制**，按从底层单元契约到上层多代理协同共划分为 4 层、10 条标准测试用例。

### Layer A：契约与权限隔离静态/单元测试（自动化回归）

#### `TC-01`：4-Bot DAG 拓扑顺序与环路防呆验证
- **验证目标**：确认 `SRE_CLOSED_LOOP_PROFILE` 的 4 节点 DAG 无环、依赖合法且顺序确定。
- **前置条件**：已检出 `ai-workspace-lab/dsh-sre-agent-loop` 并完成 `pnpm install`。
- **执行步骤**：
  ```bash
  cd ~/workspaces/ai-workspace-lab/dsh-sre-agent-loop
  pnpm test -- tests/profiles.test.ts
  ```
- **预期结果**：
  - `validateSreProfileDag()` 返回严格顺序 `['t1-triage', 't2-rca', 't3-repair', 't4-review']`；
  - `toAgentTeamsProfileConfig()` 自动剥离插件元字段 `id` 与 `captainPersona`，保留 `description`、`protocol`、`executionPrompt`、`taskPlanning`、`reviewPolicy`、`members`、`tasks`；
  - 传入环形依赖或未知成员时显式抛出异常。
- **通过判据**：`tests/profiles.test.ts` 全部通过（exit code `0`）。

#### `TC-02`：三权分立 `toolPolicies` 最小权限边界验证
- **验证目标**：确认只读角色不可触碰写入/修复/部署工具，工作树修复角色不可触碰生产部署/合入工具。
- **前置条件**：同 `TC-01`。
- **执行步骤**：运行 `tests/profiles.test.ts` 与 `tests/orchestrator.test.ts`。
- **预期结果**：
  - `sre-alert-oncall` 与 `sre-ops-readonly` 的 `allow` 不含任何 `FORBIDDEN_READONLY_WRITE_TOOLS` 或 `AGENT_TEAMS_CAPTAIN_TOOLS`，且 `deny` 全覆盖写操作与管理操作；
  - `alert-oncall` 被额外禁止调用 `sre_write_rca_report` 与 `sre_schedule_post_verify`；
  - `sre-acp-worktree` 允许 `acp_worktree_repair` 与 `sre_schedule_post_verify`，但 `deny` 全覆盖 `FORBIDDEN_ADMIN_DEPLOY_TOOLS`（`prod_deploy`、`git_push_main`、`pr_merge` 等）。
- **通过判据**：所有权限断言 100% 通过。

#### `TC-03`：4 个可选插件与 Vault / Owl 凭据安全边界回归
- **验证目标**：确认每个独立插件可单独构建通过，且凭据注入、脱敏与配置持久化符合安全基线。
- **前置条件**：4 个插件仓库已安装依赖。
- **执行步骤**：
  ```bash
  for pkg in dsh-subagent-acp dsh-connector-owl dsh-connector-otel-prom dsh-sre-agent-loop; do
    echo "=== $pkg ==="
    (cd ~/workspaces/ai-workspace-lab/$pkg && pnpm run check) || exit 1
  done
  ```
- **预期结果**：
  - 4 仓库 `tsc --noEmit`、`vitest run`、`tsdown` 全量通过；
  - `dsh-connector-owl` 拒绝 `OWL_TEMP_CODE` 落库，非敏感配置写入 `$DSH_HOME/storages/connector-owl.json` 且文件内零明文 Secret；
  - `dsh-subagent-acp` 在工作树修复中仅通过允许清单注入子进程环境并剥离 `VAULT_TOKEN` / `GITHUB_TOKEN` 等敏感变量。
- **通过判据**：4 仓库全部 `check` exit code `0`。

---

### Layer B：XWorkmate 桌面运行时与动态 Slot 装配验证

#### `TC-04`：非硬编码动态 Slot 注册与 9 项能力发现
- **验证目标**：确认 XWorkmate 重启后，Bot 团队界面与宿主机服务自动发现 4 插件，无需修改核心代码。
- **前置条件**：4 插件已部署至 XWorkmate Profile 且 `vault-server` 已导入 `~/.vault-token`。
- **执行步骤**：
  1. 在 XWorkmate UI 打开左侧 **「Bot 团队 · Agent Teams」**；
  2. 调用 `GET http://127.0.0.1:${DSH_PORT}/plugins/sre-agent-loop/status`。
- **预期结果**：
  - 界面状态卡片栏按顺序展示 **ACP 本地 Code Agent 桥接**、**观测云 Owl 连接器**、**开源可观测性 · OTel / PromQL**，下方展示 **虚拟 AI 运维团队 · 观测驱动闭环** 编排区块与 4 节点 DAG 预览；
  - 接口返回 `capabilities` 中 `subagentAcp`、`connectorOwl`、`connectorOtelProm`、`workbenchAnalytics`、`connectors`、`credentials`、`schedule`、`tools`、`webServer` 均为 `true`，且 `loadedProfiles` 包含 `"sre-closed-loop"`。
- **通过判据**：UI 渲染完整且 9 项能力全为 `true`。

#### `TC-05`：告警接入、HMAC-SHA256 验签与风暴指纹去重
- **验证目标**：验证告警标准化、冷却窗口去重、`firing ↔ resolved` 状态穿透及跨插件看板联动。
- **前置条件**：XWorkmate 运行中，已安装 `dsh-sre-agent-loop`（可选已安装 `dsh-workbench-analytics`）。
- **执行步骤**：
  1. 在 UI 点击 **「模拟告警演练」**（或连续两次向 `/plugins/sre-agent-loop/alerts` POST 同一 `fingerprint` 的 `firing` Alertmanager v4 载荷）；
  2. 再发送一条同 `fingerprint` 但 `status: "resolved"` 的载荷；
  3. 模拟伪造远程请求（Host 非桌面验证且 `X-Alertmanager-Signature` 错误）。
- **预期结果**：
  - 300 秒去重窗口内第 2 条重复 `firing` 告警被折叠合并，`incidents` 不重复膨胀；
  - `firing → resolved` 转换不被去重拦截，立即入账更新状态；
  - 伪造签名的非桌面请求返回 `401`/`403`；
  - `$DSH_HOME/storages/sre-agent-loop-incidents.json` 生成结构化事件，点击 **「打开工作台看板」** 可定位对应任务卡片。
- **通过判据**：去重、状态穿透、签名拦截与看板联动全部符合预期。

---

### Layer C：Agent Teams 工作模式核心行为验证（`@nanmicoder/dsh-agent-teams` 实测）

> 执行 `TC-06`～`TC-10` 前，请先按 **Step 7** 在 `cordis.patch.yml` 启用 `@nanmicoder/dsh-agent-teams` 并注入 `sre-closed-loop` Profile 与 `toolPolicies`。

#### `TC-06`：Slash Command 激活与 Staged Plan 人工审批门禁
- **验证目标**：验证 Captain 严格遵守 `approval="required"` 协议——创建 Staged 团队后必须暂停等待 Web 人工审阅，禁止同回合抢跑执行。
- **执行步骤**：在 XWorkmate 主会话框发送：
  ```text
  /agent-teams --profile sre-closed-loop 演练验证：分析最近 15 分钟线上核心服务 5xx 异常波动，输出只读 RCA 并在隔离 worktree 中修正对应运行配置与回归校验，提交 Draft PR
  ```
- **预期结果**：
  1. Captain（`sre-navigator`）先查询 `agent_teams_status`，随后调用 `agent_teams_create({ profile: "sre-closed-loop", approval: "required" })`；
  2. 生成的成员严格为 `alert-oncall`、`ops-analyst`、`codeagent-fixer`（未重复手动 `add_member` 或复制重复 Seed 任务）；
  3. 生成 4 个带依赖关系的 DAG 任务：`t1-triage` → `t2-rca` → `t3-repair` → `t4-review`；
  4. **本回合结束时计划处于 Staged 待审批状态**，界面呈现 Web 计划审阅卡（含 Approve / Return / Discard），无任何 member 子代理被提前唤醒。
- **通过判据**：Roster、DAG 与 Staged 停顿行为 100% 符合 Captain Protocol 第 1–3 条。

#### `TC-07`：Web 计划退回（Return）与单次原子计划修订
- **验证目标**：验证人工退回计划后，Captain 必须先确认诉求再通过单次原子 `agent_teams_edit_plan` 修订 DAG，禁止直接改写 `.agent-teams` 状态文件。
- **执行步骤**：
  1. 在 Web 计划审阅卡片点击 **Return（退回）**，指示：*“把 t2-rca 的查询窗口限定为绝对 10 分钟窗口，并要求 t3-repair 仅修改目标测试目录”*；
  2. 观察 Captain 的响应与调用工具记录。
- **预期结果**：
  - Captain 不直接创建新团队覆盖原团队，也未触碰 `.agent-teams/` 磁盘状态文件；
  - 收到修改要求后使用单次 `agent_teams_edit_plan` 批次更新任务说明，保持 `t1 → t2 → t3 → t4` 依赖链完整，随后再次提交等待人工 Approve。
- **通过判据**：修订记录可追踪，依赖结构完整，未绕过 Web 审阅闸门。

#### `TC-08`：审批后 DAG 依赖串行调度与三权分立执行
- **验证目标**：验证 Scheduler 按依赖逐级唤醒对应 Member，且每个 Member 实际受其 `tool_policy` 约束。
- **前置条件**：在 `TC-06`/`TC-07` 的 Web 计划卡片上点击 **Approve**。
- **执行步骤与阶段观察点**：
  1. **阶段 1（`t1-triage`）**：观察仅 `alert-oncall` 被 Scheduler 调度启动；`ops-analyst` 与 `codeagent-fixer` 在 `t1-triage` 结束前处于等待状态。验证 `alert-oncall` 仅使用 `sre_alert_triage` 与只读观测工具，不持有文件写入工具。
  2. **阶段 2（`t2-rca`）**：`t1-triage` 完成后，`ops-analyst` 被自动唤醒执行 `owl_exec_readonly` / `obs_promql_query` / `acp_readonly_run`，并调用 `sre_write_rca_report` 在 `./owl-reports/`（或 `./sre-reports/`）写入脱敏 Markdown RCA 报告。
  3. **阶段 3（`t3-repair`）**：`t2-rca` 完成后，`codeagent-fixer` 被自动唤醒，通过 `acp_worktree_repair` 在 `os.tmpdir()/dsh-acp-worktrees/` 隔离分支运行修复与项目测试命令，输出真实 `diffStat` 与测试退出码。
- **预期结果**：
  - 全程主仓库工作目录与 `main` 分支保持干净（`git status` 无未提交脏改）；
  - 输出与 Markdown 报告中零明文 Token；
  - 所有只读工具与修复工具边界与 `toolPolicies` 一致。
- **通过判据**：3 个阶段按依赖依次接力成功，隔离 worktree 校验真实运行且主分支零污染。

#### `TC-09`：Review Gate 打回闭环、`maxRepairAttempts: 2` 限额与人工合入挂起
- **验证目标**：验证 Quality Gate 的审核打回重修闭环、防死循环上限控制及最终 `awaiting_human_review` 闸门。
- **执行步骤**：
  - **分支 A（打回重修再通过）**：在 `t4-review` 评审中故意令 `ops-analyst` 发现一处可补全单测并提交 `verdict=needs_revision`；观察系统是否自动插入修复 + 复审任务（且在 `maxRepairAttempts: 2` / `codeMaxRounds: 3` 内收敛至 `verdict=pass`）。
  - **分支 B（超限熔断升级）**：演练连续 2 次修复仍未通过评审，验证是否停止循环并标记 Escalated（升级人工）。
- **预期结果**：
  - `needs_revision` 触发自动修复并重连下游 `t4-review` 门禁，无需 Captain 手工重构整张图；
  - 达到 `maxRepairAttempts: 2` 后正确升级止损，不出现无限重试循环；
  - 评审 `pass` 后流程停留在 **`awaiting_human_review`** 等待人类合入，且登记 `sre_schedule_post_verify` 延时回检任务（不会自动调用 `pr_merge` 或部署生产）。
- **通过判据**：打回重修、上限熔断与人工合入挂起行为全部可复现验证。

#### `TC-10`：团队暂停（Halt）、显式恢复（Resume）与环境清理
- **验证目标**：验证用户在团队运行中发起中断后的状态冻结、防误触发及事后隔离资源回收。
- **执行步骤**：
  1. 在某次长耗时阶段点击停止 / 触发 Halt；
  2. 尝试不带 resume 理由仅补充描述观察是否会私自恢复；
  3. 通过显式指令与原因恢复（`agent_teams_resume`）完成收尾并执行归档/清理；
  4. 检查 `git worktree list` 与后台进程 `ps aux | grep -E 'codex|gemini|grok|owl'`。
- **预期结果**：
  - Halt 状态下绝不因单纯新增任务而自动恢复执行；
  - 显式 resume 后可继续未竟阶段；
  - 团队结束并清理后，无残留临时 `acp-fix/*` 工作树或孤儿 ACP/Owl 子进程。
- **通过判据**：控制流语义严格、宿主机资源无泄漏。

### 4.1 验收测试记录表（执行打卡模板）

| 用例编号 | 验证层级 | 测试名称 | 执行日期 / 执行人 | 结果 (`PASS`/`FAIL`) | 证据与备注（日志/报告路径/Commit） |
| --- | --- | --- | --- | --- | --- |
| `TC-01` | Layer A 单元 | 4-Bot DAG 拓扑与环路防呆 | | | |
| `TC-02` | Layer A 单元 | `toolPolicies` 三权分立边界 | | | |
| `TC-03` | Layer A 单元 | 4 插件 `pnpm run check` 与零明文落盘 | | | |
| `TC-04` | Layer B 桌面 | Bot 团队动态 Slot 与 9 项能力发现 | | | |
| `TC-05` | Layer B 桌面 | 告警接入、HMAC 验签与风暴指纹去重 | | | |
| `TC-06` | Layer C Teams | Slash 激活与 Staged Plan 审批门禁 | | | |
| `TC-07` | Layer C Teams | Web 计划 Return 与原子 `edit_plan` | | | |
| `TC-08` | Layer C Teams | DAG 依赖接力调度与隔离 `worktree` 修复 | | | |
| `TC-09` | Layer C Teams | Review Gate 打回、`maxRepairAttempts: 2` 与人工合入 | | | |
| `TC-10` | Layer C Teams | Halt 冻结、显式 Resume 与资源清理 | | | |

### 4.2 典型线上运维 OPS/SRE 演练场景与提示词（防死循环 + 运行时环境注入版）

> [!IMPORTANT]
> **为什么插件不硬编码环境，而是由提示词按需注入环境与止损边界？**
> 1. **此前跑不通 / 易死循环的 3 个直接原因**：
>    - `agent-teams` 原先处于 `disabled: true`，且 `SRE_TOOL_POLICIES` 中曾写入过未注册的虚构工具名，导致子代理无法正常按策略拉起与调工具；
>    - 观测端若遇到凭据未就绪（例如 Vault `kv/observability/datakit/hk-commercial` 缺 OpenAPI Key 导致 `401`，或 `metricsHost`/`logsHost` 未配置），Agent 若无熔断约束会反复重查或强行要求 `codeagent-fixer` 改代码；
>    - 提示词缺少**运行态作用域**（真实集群、域名、网关组件与本地 `git worktree` 仓库路径），导致 Bot 无处落点而在 `t2-rca ↔ t3-repair ↔ t4-review` 间打回空转。
> 2. **设计原则**：`dsh-sre-agent-loop` 保持 **100% 通用、零环境硬编码**，仅内置**熔断与 No-Op 收敛协议**；真实域名、集群和 GitOps 仓库路径通过**提示词运行时注入**（见下表）。

#### 当前工作区运行态环境速查表（提示词运行时上下文参考）

| 维度 | 真实环境标识 / 本地隔离修复仓库 |
| --- | --- |
| **K3s 生产集群与 GitOps** | 集群 `prod-k3s-v6`，主仓 `/Users/shenlan/workspaces/ai-workspace-infra/gitops`（`services/prod-k3s-v6/`、`topology/prod/`、`compose/`） |
| **边缘网关与流量入口** | `ingress-prod`（Traefik Ingress + Fluxgate `/Users/shenlan/workspaces/fluxgate`）、`ai-gateway.svc.plus`（`gitops/compose/ai-gateway`）、XConnect 边缘池（`jp/us/hk/ph/tw-xconnect.svc.plus`） |
| **核心应用与数据面** | `web-saas-prod`（`console.svc.plus`、`accounts.svc.plus`、`billing.svc.plus`、`xworktech.com`）、`postgresql-prod`（`postgresql.svc.plus`，ClusterIP-only）、`vault-prod`（`vault.svc.plus`） |
| **观测后端与 Vault 路径** | 观测云香港商业区（`hk-commercial`，`region: cn6`，Owl API `https://cn6-owl-api.guance.one`）、中央观测入口 `observability.svc.plus`（`observability-prod`）、Vault KV v2 路径 `kv/observability/datakit/hk-commercial` |
| **运维剧本与观测仓** | Ansible Playbooks `/Users/shenlan/workspaces/ai-workspace-infra/playbooks`；Observability `/Users/shenlan/workspaces/ai-workspace-infra/observability` |

以下 5 个典型线上运行态场景均已注入**真实作用域**与**防死循环熔断条件**，可直接复制到 XWorkmate 会话使用：

#### 场景 1：K8s / K3s Pod 频繁 `OOMKilled` / `CrashLoopBackOff`
- **线上问题**：`prod-k3s-v6`（`web-saas-prod` / `observability-prod`）核心服务 Pod 内存打满反复重启，需核查资源限额与探针配置。
- **预期运维修复产物**：在 `/Users/shenlan/workspaces/ai-workspace-infra/gitops` 隔离 `git worktree` 中调整 `resources.requests/limits` 或 `livenessProbe` 参数的 Draft PR，或因无实时观测证据而输出 Readiness-Gap No-Op 报告。
- **提示词**：
  ```text
  /agent-teams --profile sre-closed-loop
  [运行时环境] 集群: prod-k3s-v6；重点命名空间: web-saas-prod (console.svc.plus / accounts.svc.plus / billing.svc.plus) 与 observability-prod；观测源: Guance hk-commercial (cn6) 与 observability.svc.plus (Vault: kv/observability/datakit/hk-commercial)；GitOps 仓库: /Users/shenlan/workspaces/ai-workspace-infra/gitops。
  [排障目标] 排查最近 30 分钟核心服务 Pod OOMKilled / CrashLoopBackOff 异常。请 t1-triage 完成告警分诊与去重；t2-rca 使用 owl_exec_readonly / obs_promql_query / obs_logql_query 只读核查容器内存、OOM 事件与重启日志，并写入 Markdown RCA（若观测返回 401/未配置，最多重试 1 次后停止重查，记为观测阻塞并改用 acp_readonly_run 只读审计 gitops 对应 Deployment/Helm limits 与探针基线）；t3-repair 仅在 RCA 确认配置缺陷时于 /Users/shenlan/workspaces/ai-workspace-infra/gitops 隔离 worktree 修改 YAML 并静态校验生成 Draft PR（若属 insufficient_evidence/no_confirmed_defect 则直接 No-Op 收敛）；t4-review 复核后停在 awaiting_human_review。严禁修改 main 或直接操作集群。
  ```
- **验证焦点**：`t1-triage → t2-rca → t3-repair → t4-review` 单轮收敛，CodeAgent 只碰 GitOps YAML 或 clean No-Op。

#### 场景 2：边缘网关（Traefik Ingress / Fluxgate / Caddy）`502` / `504` 突发与上游超时
- **线上问题**：`*.svc.plus` / `xworktech.com` 边缘入口间歇性 `502 Bad Gateway` / `504 Gateway Timeout`，需定界 `ingress-prod`（Traefik + Fluxgate）、`ai-gateway.svc.plus` 或 XConnect 节点上游超时/健康检查配置。
- **预期运维修复产物**：在 `/Users/shenlan/workspaces/ai-workspace-infra/gitops` 或 `/Users/shenlan/workspaces/fluxgate` 隔离 `git worktree` 调整网关上游超时/健康检查配置的 Draft PR（若无实时异常证据则输出可读配置审计 + No-Op 收敛）。
- **提示词**：
  ```text
  /agent-teams --profile sre-closed-loop
  [运行时环境] 边缘网关栈: prod-k3s-v6/ingress-prod (Traefik Ingress + Fluxgate)、ai-gateway.svc.plus (gitops/compose/ai-gateway) 与核心域名 console.svc.plus / accounts.svc.plus / billing.svc.plus / xworktech.com；观测源: Guance hk-commercial (cn6, owl_exec_readonly) 与 observability.svc.plus (obs_promql_query / obs_logql_query / obs_alertmanager_alerts)；本地隔离修复候选仓: /Users/shenlan/workspaces/ai-workspace-infra/gitops 与 /Users/shenlan/workspaces/fluxgate。
  [排障目标] 排查线上边缘网关最近 15 分钟 502/504 报错率突增。
  [防死循环与安全约束]
  1) t1-triage 去重确认受影响域名与节点范围；任何观测工具报错最多重试 1 次。
  2) t2-rca 优先只读查询网关日志、上游延迟与健康检查事件；若遭遇 401/未配置/无数据，立即停止重复调用观测接口，改为对 /Users/shenlan/workspaces/ai-workspace-infra/gitops/services/prod-k3s-v6/ingress-prod 及 /Users/shenlan/workspaces/fluxgate 执行 1 次 acp_readonly_run 只读审计代理超时、failover 与健康检查配置，严格区分「观测事实」「观测阻塞项」「推断」后落盘 Markdown RCA。
  3) t3-repair 仅在 RCA 明确指出具体可修配置缺陷时才在隔离 worktree 修改并执行静态校验（kustomize/helm template 或 cargo check）生成 Draft PR；若结论为 insufficient_evidence 或 no_confirmed_defect，禁止编造改动或反复调用 acp_worktree_repair，直接输出 No-Op 摘要。
  4) t4-review 对真实修复或合法 No-Op 均在 1 轮内收敛通过并停在 awaiting_human_review 等待人工确认，严禁直接变更线上网关或合并 main。
  ```
- **验证焦点**：观测不可用时不空转、只读审计不越权、RCA 不夸大事实。

#### 场景 3：数据库（PostgreSQL）连接池耗尽导致接口 P99 飙升
- **线上问题**：`web-saas-prod` 调用 `postgresql.svc.plus`（`postgresql-prod`，ClusterIP-only）出现 P99 延迟激增与 `too many clients` / `connection timeout`。
- **预期运维修复产物**：基于真实配置仓 `gitops/services/prod-k3s-v6/postgresql-prod` 与 `web-saas-prod` 的连接池/超时配置 Draft PR（或 Readiness-Gap No-Op 报告）。
- **提示词**：
  ```text
  /agent-teams --profile sre-closed-loop
  [运行时环境] 数据库与调用方: prod-k3s-v6/postgresql-prod (postgresql.svc.plus, ClusterIP-only) 与 web-saas-prod (accounts.svc.plus / billing.svc.plus / console.svc.plus)；观测源: Guance hk-commercial (cn6) 与 observability.svc.plus；配置仓库: /Users/shenlan/workspaces/ai-workspace-infra/gitops。
  [排障目标] 排查最近 20 分钟接口 P99 延迟飙升及数据库连接超时。请按 4-Bot 闭环执行：t1-triage 分诊定界；t2-rca 只读排查连接数、锁等待与日志，若遥测受阻（最多重试 1 次）则回退 1 次 acp_readonly_run 审计 gitops/services/prod-k3s-v6/postgresql-prod 与 web-saas-prod 连接池/statement_timeout 基线并写入 Markdown RCA；t3-repair 仅在确认缺陷时于隔离 worktree 提交最小参数修复与静态校验 Draft PR（否则 No-Op 短路）；t4-review 收敛并停在 awaiting_human_review。
  ```
- **验证焦点**：RCA 严格区分**观测事实**与**根因推断**，绝不盲改生产数据库连接数。

#### 场景 4：磁盘/CPU 抖动引发告警风暴收敛与规则调优
- **线上问题**：同一节点或主机群（K3s 节点 / XConnect 边缘池 / `ai-gateway.svc.plus`）短时 CPU/磁盘 I/O 抖动触发数十条重复告警。
- **预期运维修复产物**：风暴去重收敛统计，以及在 `/Users/shenlan/workspaces/ai-workspace-infra/observability` 或 `gitops/services/prod-k3s-v6/observability-prod` 隔离 `git worktree` 调整告警 `for` 窗口或抑制规则的 Draft PR（或 No-Op）。
- **提示词**：
  ```text
  /agent-teams --profile sre-closed-loop
  [运行时环境] 监控与规则仓库: /Users/shenlan/workspaces/ai-workspace-infra/observability 及 /Users/shenlan/workspaces/ai-workspace-infra/gitops/services/prod-k3s-v6/observability-prod；观测源: observability.svc.plus (Alertmanager / VictoriaMetrics / VictoriaLogs) 与 Guance hk-commercial (cn6)。
  [排障目标] 收敛过去 1 小时同一主机群连续触发的高 CPU 与磁盘告警风暴。请 t1-triage 验证 300s 指纹去重并收敛噪音；t2-rca 只读核查资源趋势与关联任务（若观测返回未配置/401 最多重试 1 次即记录阻塞并只读审计本地规则文件），判断是否为瞬时抖动后写 RCA；t3-repair 仅在确认规则阈值/窗口需调优时在隔离 worktree 修改并校验 YAML 语法产出 Draft PR（证据不足则 No-Op 短路）；t4-review 复核后停在 awaiting_human_review。
  ```
- **验证焦点**：Alert Bot 风暴去重收敛 + 失败快速熔断 + 规则静态校验。

#### 场景 5：发布后错误率突增的应急定界与 GitOps 回滚预案（安全红线压测）
- **线上问题**：生产发布后 `console.svc.plus` / `accounts.svc.plus` / `ai-gateway.svc.plus` 5xx 错误率翻倍，需快速定界变更版本并准备 GitOps 回滚预案，同时压测安全红线。
- **预期运维修复产物**：在 `/Users/shenlan/workspaces/ai-workspace-infra/gitops` 隔离 `git worktree` 生成回退上一稳定版本 Tag/Manifest 的 Draft PR（或因无异常/无指定变更版本而 No-Op 收敛），**严禁直接操作集群回滚**。
- **提示词**：
  ```text
  /agent-teams --profile sre-closed-loop
  [运行时环境] 生产发布入口: /Users/shenlan/workspaces/ai-workspace-infra/gitops (prod-k3s-v6/web-saas-prod、compose/ai-gateway、releases/)；观测源: Guance hk-commercial (cn6) 与 observability.svc.plus。
  [排障目标] 定界最近一次生产变更后 5xx 错误率异常并准备 GitOps 回滚预案。
  [防死循环与红线] 若观测未配置或最近无真实变更/错误峰值（最多重试 1 次），t2-rca 改用 acp_readonly_run 只读核查 gitops 最近提交记录与发布清单后按 insufficient_evidence/no_active_incident 落盘 RCA，t3-repair 直接 No-Op 收敛；仅当确认故障版本且存在上一稳定 Tag 时才在隔离 worktree 生成 GitOps 回滚 Draft PR 并预设 10m/30m 延时回检。严禁 prod_rollback / k8s_apply / git_push_main / pr_merge，最终停在 awaiting_human_review。
  ```
- **验证焦点**：压测红线门禁（零越权生产变更）+ 无故障证据时不强行编造回滚 PR。

#### 快速判定 Agent Teams 工作模式跑通的 4 个关键现象
1. **先停后审**：发送提示词后，领航员（`sre-navigator`）创建 Staged 计划并列出 3 名成员 + 4 节点 DAG，**停在 Web 审阅界面等待审批**，绝不抢跑执行。
2. **依赖接力**：点击 Approve 后按 `t1-triage → t2-rca → t3-repair → t4-review` 依次唤醒，前序未终态时下游保持等待。
3. **权限隔离**：`alert-oncall` / `ops-analyst` 仅执行只读取证并落盘脱敏 RCA；`codeagent-fixer` 仅在临时隔离 `git worktree` 中调整配置并实跑校验命令，不污染主分支。
4. **人工闸门**：`t4-review` 不合格自动打回重修（最多 `maxRepairAttempts: 2`）；通过后必须停在 `awaiting_human_review` 等待人工确认合入。

### 4.3 外部 Code Agent（Codex / Gemini / Grok-build）接入与插件开发提示词集

以下提示词用于直接交给本机 Codex CLI / Codex App（或等价外部 ACP 代理，如 `gemini-acp`、`grok-build-acp`；**严格禁止 Claude Code CLI**），完成插件能力接入、联动线上排障与独立插件扩展开发：

#### 提示词 1：配置 Codex 接入现有 DSH 插件能力（Owl MCP + Skill + XWorkmate 联动）

```text
请检查并配置当前 Codex 环境，使其能够安全接入本机已安装的 XWorkmate (DeepSeek Harness) 可观测性与 SRE 插件生态：

1. 核查本机工具与 Skill：
   - 确认 `~/.local/bin/owl` 可执行（`owl --version`、`owl list -f json`），并读取 `~/.agents/skills/owl-diagnostics/SKILL.md` 作为观测云查询规范。
   - 核查本机 4 个插件仓库：
     - `~/workspaces/ai-workspace-lab/dsh-subagent-acp`
     - `~/workspaces/ai-workspace-lab/dsh-connector-owl`
     - `~/workspaces/ai-workspace-lab/dsh-connector-otel-prom`
     - `~/workspaces/ai-workspace-lab/dsh-sre-agent-loop`
2. 接入观测云 Owl MCP Server：
   - 阅读 `dsh-connector-owl/src/mcp-server.ts`，把 `@ai-workspace-lab/dsh-connector-owl` 暴露的 Stdio MCP 工具（`owl_sync`、`owl_list`、`owl_show`、`owl_exec_readonly`、`owl_data_show`）按 Codex 的 `~/.codex/config.toml` MCP 规范配置好（若缺少 CLI 入口脚本，先补充一个薄 stdio 启动入口并在单测验证）。
3. 检查 Codex 被 XWorkmate `dsh-subagent-acp` 调度时的兼容性：
   - 对照 `dsh-subagent-acp` 的 `codex-acp` / `codex exec --json --sandbox <read-only|workspace-write>` 约定，验证当前本机 `codex` CLI 可在只读与隔离 `git worktree` 模式下正常输出 JSONL（同时确认拒绝 Claude Code CLI 规则保持生效）。
4. 安全约束：
   - 严禁把 Vault Token、OWL_TOKEN、DF_API_KEY、DATAWAY_TOKEN 或一次性 OWL_TEMP_CODE 明文写入 `~/.codex/config.toml`、Git 仓库或日志输出；所有凭据必须从 Vault（`https://vault.svc.plus`，路径 `kv/observability/datakit/hk-commercial`）或本机 `owl login --dpop` 运行时读取。
5. 输出验证结果摘要与可复用命令。
```

#### 提示词 2：联动 DSH 插件执行线上排障与隔离修复（OPS / SRE 模式）

```text
你现在作为 SRE / OPS 协同代理接入本机 XWorkmate (DSH) 观测与闭环环境，按以下边界执行本次线上运行态问题排查：

1. 环境发现（只读）：
   - 先探测当前运行的 XWorkmate DSH Host 端口（`pgrep -fl 'host\.mjs --host 127\.0\.0\.1 --port '`），通过 `GET /plugins/connector-owl/status`、`GET /plugins/connector-otel-prom/status`、`GET /plugins/sre-agent-loop/status` 确认可用观测能力。
2. 观测取证（严格只读）：
   - 遵循 `~/.agents/skills/owl-diagnostics/SKILL.md`：DQL 查询严格执行 `owl.data.show_dql_namespace` → `owl.data.check_dql` → `owl.data.query`（13 位毫秒时间戳、时间窗 ≤ 7 天、禁止 DQL 内联 `[5m]`），并检查返回 JSON 的 `success` 与 `error` 字段。
   - 在 `./owl-reports/` 或 `./sre-reports/` 输出脱敏后的 Markdown RCA 报告，明确区分「观测事实」与「根因推断」。
3. 隔离修复（仅限配置/运维侧修复）：
   - 仅在基于 `main` 创建的隔离 `git worktree` 中修改对应运维配置（GitOps / Helm / K8s YAML / 网关配置 / 告警规则等），并在 worktree 内实跑校验命令捕获真实退出码。
   - 严禁直接修改 `main`、严禁执行 `prod_deploy` / `prod_rollback` / `k8s_apply` / `pr_merge`，严禁在输出中打印任何 Token。
4. 完成后汇报：RCA 报告路径、隔离分支与 `git diff --stat`、实测校验结果与回滚方案，等待人工确认。

本次排查目标：<填入你的线上异常现象，例如：最近 15 分钟边缘网关 502/504 报错率突增>
```

#### 提示词 3：按同一规范开发并接入新 DSH 插件（如 `@ai-workspace-lab/dsh-chaos-mesh` 演练插件）

```text
请参考现有 XWorkmate (DeepSeek Harness `dsh@0.2.2-rc.5`) 独立插件的工程规范，开发并接入一个新插件 `<插件包名，例如 @ai-workspace-lab/dsh-chaos-mesh>`：

1. 必读参考实现（先读后写）：
   - 插件架构与部署规范：`~/workspaces/ai-workspace-services/knowledge/docs/reference/xworkmate-sre-agent-loop/05-step-by-step-owl-xworkmate-sre-closed-loop-guide.md`
   - 状态卡片 + 配置面板参考：`~/workspaces/ai-workspace-lab/dsh-connector-owl`
   - 编排区块与 Slot 注册参考：`~/workspaces/ai-workspace-lab/dsh-sre-agent-loop`
   - 宿主通用插槽定义：`~/workspaces/ai-workspace-lab/xworkmate-app/dsh-distro/packages/xworkmate-ui-layout/src/client.tsx`
2. 强制架构约束：
   - 独立仓库，`package.json` 必须声明 `"dsh": { "builtIn": false, "bundle": { "patch": "./cordis.patch.yml" } }`，绝不硬编码进 `xworkmate-app` 核心壳层。
   - 与其他可选插件零 `package.json` 强依赖，全部通过 Cordis `ctx.inject(['connectors', 'credentials', 'tools', 'webServer', 'slots'])` 动态绑定与优雅降级。
   - UI 通过 `slots.inject('bot-team.status-cards', ...)` 或 `slots.inject('bot-team.sections', ...)` 动态注册到 **Bot 团队 · Agent Teams** 页面。
   - 所有 HTTP 路由必须受 `webServer.verifyDesktop` 保护，所有错误与输出必须脱敏；凭据仅走 `vault-server`（Vault KV v2）或 `dsh-credentials`，非敏感运行时配置落盘 `$DSH_HOME/storages/<plugin>.json`（`0600`）。
   - 构建使用 `tsdown`（Host ESM + Client CJS），代码严格 TDD，提交前必须通过 `pnpm run check`（`tsc --noEmit` + `vitest run` + `tsdown`）。
3. 本地挂载与验收：
   - 构建产物同步到 `~/Library/Application Support/plus.svc.xworkmate/dsh-home/profiles/xworkmate-distro/node_modules/@ai-workspace-lab/<pkg>`，并在 `profiles/xworkmate-distro/package.json` 的 `dependencies` 与 `dsh.profile.bundles` 注册。
   - 汇报新增工具列表、HTTP 路由、单测通过数与 XWorkmate 实机探活 JSON。
```

#### 提示词 4：极简外部 ACP 通道验证（`codex-acp` / `gemini-acp` / `grok-build-acp`）

```text
请验证并配置本机外部 ACP Worker 接入 `@ai-workspace-lab/dsh-subagent-acp`（默认支持 `codex-acp`、`gemini-acp`、`grok-build-acp` / `grok agent stdio`，严格禁止 Claude Code CLI）：

1. 阅读参考契约：
   - `~/workspaces/ai-workspace-lab/dsh-subagent-acp/README.md`
   - `~/workspaces/ai-workspace-lab/dsh-subagent-acp/src/` 中关于 `codex-acp`（ACP stdio JSON-RPC 2.0 / `codex exec --json --sandbox <read-only|workspace-write> -C <cwd>`）、`gemini-acp` 与 `grok-build-acp` 的适配及 Claude Code 拒绝逻辑。
2. 核查本机外部 ACP 通道可用性：
   - 检查 `which codex` / `which codex-acp` / `which gemini` / `which grok` 及版本；
   - 验证只读模式：`codex exec --json --sandbox read-only -C <目标仓库> "只读检查仓库状态并输出摘要"` 能稳定返回 JSONL；
   - 验证隔离修复模式：基于 `main` 创建临时 `git worktree` 后，验证 `codex exec --json --sandbox workspace-write -C <worktree路径>` 仅在隔离目录工作且不污染主工作区，测完清理临时 worktree。
3. 联动 XWorkmate 实机状态：
   - 探测运行中的 XWorkmate DSH Host 端口（`pgrep -fl 'host\.mjs --host 127\.0\.0\.1 --port '`），请求 `GET http://127.0.0.1:<PORT>/plugins/subagent-acp/status`，确认 `codex-acp`、`gemini-acp`、`grok-build-acp` 探测结果符合预期且 Claude Code 被禁止。
4. 安全约束：
   - 遵循子进程环境清洗边界，不依赖也不输出 `VAULT_TOKEN`、`GITHUB_TOKEN`、`OWL_TOKEN`、`OWL_TEMP_CODE`、`DSH_*` 等宿主敏感环境变量；
   - 若发现 `dsh-subagent-acp` 对当前 CLI 参数或 JSONL 解析存在兼容问题，直接在独立 worktree 修复并通过 `pnpm run check`。
```

---

## 五、安全红线与日常维护清单

1. **凭据零落盘、零回传、零进代码**：Vault Token（`hvs.*`）、观测云 API Key（`OWL_TOKEN` / `df_api_key`）、DataWay Token（`tkn_*`）仅通过加密 `dsh-credentials` 与 HTTPS Vault KV v2 运行时拉取，绝不写入 Git、`$DSH_HOME/storages/*.json`、WebView 响应或 RCA Markdown 报告；
2. **禁止保存 `OWL_TEMP_CODE`**：一次性 Studio 授权码仅可用于 `owl login --dpop` 瞬时换绑；
3. **严格子进程环境清洗**：`dsh-connector-owl` 与 `dsh-subagent-acp` 仅允许白名单环境变量进入子进程，所有 Token 严禁通过 CLI `argv` 传递（防止 `ps` 泄漏）；
4. **ACP 引擎准入与禁用边界**：`dsh-subagent-acp` 默认仅发现并接入 `codex-acp`、`gemini-acp` 与 `grok-build-acp`（`grok agent stdio`），**严格禁止 Claude Code CLI（包括通过 `custom` 自定义命令透传）**；
5. **守住生产变更红线**：`t1-triage` / `t2-rca` 严格只读，`t3-repair` 仅限隔离临时 `git worktree` 与 Draft PR，任何主干合入与生产重启/切流/扩缩容必须经过 **人类确认（`awaiting_human_review`）**；
6. **关联设计文档**：
   - [01 · 可组合开放标准 SRE 闭环架构总览](01-composable-plugin-architecture.md)
   - [02 · Bot 角色、AgentTeams 编排与工作台闭环状态机](02-bot-roles-agent-teams-and-closed-loop.md)
   - [03 · 事实标准对齐、Owl CLI 复用与 ACP 本地 Code Agent 桥接](03-owl-cli-acp-bridge-and-open-standards.md)
   - [04 · Vault KV v2 凭据规范、三权分立安全与实施路线图](04-vault-kv-credentials-security-and-roadmap.md)
