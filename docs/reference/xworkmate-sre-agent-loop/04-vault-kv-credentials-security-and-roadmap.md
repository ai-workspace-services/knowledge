---
title: Vault KV v2 凭据治理、安全红线与分阶段落地路线图
description: 定义 SRE 4-Bot 闭环插件扩展使用的 Vault Server KV v2 凭据路径规范、最小权限 Policy、运行时安全边界与分阶段验收计划。
slug: xworkmate-sre-vault-kv-and-roadmap
lang: zh
date: 2026-12-02
status: proposed-not-applied
tags:
  - vault
  - kv-v2
  - security
  - least-privilege
  - owl
  - roadmap
  - reference
---

# 04 · Vault KV v2 凭据治理、安全红线与分阶段落地路线图

> [!IMPORTANT]
> **文档状态：规划草案（`proposed-not-applied`）**。本文沿用 [CMDB 多云采集与数据库 Vault 路径规划](../cmdb-vault-paths.zh.md) 与 [多云资源三档权限及 Vault 安全集成白皮书](../multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md) 的 Vault KV v2 命名约定。这里声明路径契约、字段结构与授权边界，**不创建真实 Vault 记录、Policy 或 Role**。

---

## 一、Vault Server KV v2 凭据存储规范

全部外部集成凭据（观测云 Owl、Prometheus/VictoriaMetrics/Alertmanager、Webhook HMAC、GitHub/GitLab 自动化 Token）**统一收敛至 Vault Server KV v2**，不再分散存放在仓库 `.env`、`localStorage` 或明文插件配置文件中。

### 1. 逻辑路径与字段合同（`kv/<scope>/svc.plus/...`）

> 说明：下表列出 KV v2 **逻辑路径**；通过 Vault HTTP API 读取时需要在 mount（`kv`）后插入 `/data/`（如 `kv/data/observability/datakit/hk-commercial`），列举元数据则使用 `/metadata/`，且仅管理员或轮换流程拥有写与 list 权限。

| 用途 | 逻辑 KV v2 路径 | 字段合同与安全约束 |
|---|---|---|
| **观测云 Owl CLI 换绑凭据** | `kv/observability/datakit/<workspace>`（默认 `hk-commercial`；带 scope 时 `kv/<scope>/observability/datakit/<workspace>`） | `OWL_REGISTRY_ENDPOINT`、`OWL_TOKEN`（及 `DATAWAY_URL`、`OTEL_EXPORTER_OTLP_ENDPOINT` 等共享观测凭据）；**禁止存入一次性 `OWL_TEMP_CODE`**，仅存换绑后的长期凭据；默认只读范围优先 |
| **可观测性（VictoriaMetrics / Prom / Loki / Tempo / 观测云）** | `kv/observability/datakit/<binding>`（默认 `hk-commercial`，如 `-mount="kv" "observability/datakit/hk-commercial"`） | `region`、`metrics_url`、`logs_url`、`traces_url`、`alertmanager_url`、`auth_type`（`none` \| `bearer` \| `basic` \| `df-api-key` \| `api-key`）、`df_api_key` / `bearer_token`、`username`、`password`，及 DataKit/OTLP 上报字段 `DATAWAY_*` / `OTEL_EXPORTER_OTLP_*`（仅授予 `read` 查询权限） |
| **标准告警 Webhook 验签密钥** | `kv/<scope>/svc.plus/services/sre-agent-loop/webhooks/<source>` | `source`（`alertmanager` / `owl`）、`hmac_secret`、`allowed_issuers`、`rotated_at`；供 Host Webhook 入口验签 |
| **Git Forge 自动化凭据（GitHub / GitLab / Gitea）** | `kv/<scope>/svc.plus/services/sre-agent-loop/integrations/git/<forge>/<org>` | `api_base_url`、`token` / GitHub App Installation 私钥引用、`allowed_repos`；仅限 `issues` 读写与创建 `pull_requests`（Draft PR），**禁止 `repo:admin`、禁止直推保护分支** |
| **ACP 本地 CLI 可选 API Key（如需脱离本机 OAuth）** | `kv/<scope>/svc.plus/services/sre-agent-loop/integrations/acp/<engine>` | `engine`（`codex` / `gemini` / `grok-build`）、`env_vars`（受限 API key map）；优先使用本机已登录 CLI 会话（免静态密钥）；**严格禁止 Claude Code CLI** |

- `<scope>` 按环境严格隔离：`dev`、`uat`、`shared`、`prod`。UAT/桌面插件默认只允许读取对应环境或明确授权的 `readonly` 记录，**禁止跨越环境复用或赋予通配符路径 `kv/data/*`、`shared/*`**。

---

## 二、桌面端与远端运行的 Vault 接入链路

```mermaid
flowchart LR
  User["工程师 / DSH Desktop"] -->|OAuth / X-Vault-Token (短期)| VaultConn["dsh-connectors · vault-server"]
  CI["CI / Server Bot (OIDC JWT)"] -->|Vault OIDC / JWT Role| VaultSrv["Vault Server (KV v2)"]
  VaultConn -->|Host 内存读取 kv/data/<scope>/svc.plus/...| HostCache["Host 受控内存会话\n(永不进 browser / localStorage / 磁盘缓存)"]
  VaultSrv --> VaultConn
  VaultSrv --> CI
  HostCache -->|按角色裁剪最小凭据| OwlAdapter["dsh-connector-owl / otel-prom"]
  HostCache -->|注入单次命令 env + 立即清洗| AcpSpawn["dsh-subagent-acp (git worktree)"]
  HostCache -->|仅传 Issue/PR API Header| GitSync["dsh-workbench-analytics / GitHub"]
```

### 运行时安全交付 5 项硬规则
1. **桌面连接器复用 `dsh-connectors` 的 `vault-server`**：
   - 用户只需在 XWorkmate 的 **设置 → 连接器 → Vault Server** 配置 `baseUrl`（HTTPS）、`namespace` 并通过短期 Token / OIDC 认证，该连接器会话凭证由 Host `@deepseek-ai/dsh-credentials` 托管；
   - 后续 `dsh-connector-owl`、`dsh-connector-otel-prom`、`dsh-sre-agent-loop` 全部向配置好的 `vault-server` 实时拉取或短期缓存到 **Host 内存** 中的精确 `kv/data/...` 记录，实现“单一真源在 Vault，本机零明文持久化”。
2. **禁止 Token 出现在命令行参数或配置档案中**：
   - 严禁以 `--token <secret>` 形式传参，防止被 `ps`、Shell 历史、审计日志或 `owl bug-report` 捕获；仅通过受控的进程 `env` 或 Unix 权限 `0600` 临时凭据文件（用完即删）交付给子进程。
3. **强制 Credential Scrubbing（凭据剥离）**：
   - `dsh-subagent-acp` 拉起 `codex` / `gemini` / `grok-build` CLI 时，Host 先构造白名单子进程环境：除了该 CLI 必需鉴权变量外，**剥离 `VAULT_TOKEN`、其他环境监控写密钥、Git 管理员 Token 及云账号凭据**，防止 Code Agent 在排查或写测试时误读或外泄不相关凭据。
4. **前端与缓存零泄漏**：
   - 所有 `/plugins/*` HTTP 路由仅返回脱敏状态（如 `vaultPath`、`configured: true`、`login`、`lastSyncAtMs`），严禁将 Token 返回给 WebView DOM；
   - `DSH_HOME/storages/workbench-analytics-github.json`、`workbench-analytics-board.json` 与 `./owl-reports/*.md` 中不得包含任何 Token、Endpoint 密钥参数或内部认证头。
5. **错误与日志自动脱敏**：
   - 任何异常堆栈、HTTP 错误和输出文本在上抛到 AgentTeams / 工作台前必须执行正则与已知 Secret 字符串脱敏替换（沿用 `dsh-workbench-analytics` 已验证的 `redactSecret` 模式）。

---

## 三、Agent / Vault Policy 最小权限矩阵

| Policy / Bot 身份 | 允许读取的 Vault KV v2 路径前缀 | 禁止读取的凭据 | Host `tool_policy` 配合约束 |
|---|---|---|---|
| **`sre-alert-oncall`**（Alert Bot） | `kv/data/<scope>/svc.plus/services/sre-agent-loop/webhooks/*`<br>`kv/data/observability/datakit/*`（只读查询部分） | Git PR 写 Token、ACP 写权限、任何部署/数据库写凭据 | 仅允许分诊、查告警与低风险只读核查 |
| **`ops-analyst`**（OPS Bot） | `kv/data/observability/datakit/*`（只读视图） | Git 写 Token、Webhook Secret、云控制面写密钥 | `sre-ops-readonly` 禁用一切代码写入工具 |
| **`codeagent-fixer`**（CodeAgent Bot） | **仅允许 Git Draft PR Token（在创建 PR 步骤由 Host 代调，不暴露给 CLI 进程）**；本地 CLI 自身鉴权 | 一切观测写凭据、`VAULT_TOKEN`、PROD 任何业务密钥 | CLI 运行被锁在独立 `git worktree`，禁止直推 `main` |
| **凭据轮换管理员（Human / Bootstrap Job）** | 对应路径的 `/data/` 与 `/metadata/` create/update 权限 | — | 常驻 Bot 与插件**永不持有** Vault 写/删权限 |

---

## 四、高危操作防线与熔断机制

1. **高危动作人审门禁（Human-in-the-Loop）**：
   - CodeAgent 仅创建 **Draft PR**，任何合入 `main`、触发 CI/CD 发布、K8s 扩缩容/重启或告警大范围静默，默认**阻塞等待人工批准**。
2. **告警风暴消噪与循环熔断**：
   - 按 `fingerprint`（Monitor ID + Service + Env）实施冷静期去重，防止同一故障重复拉起多个 AgentTeams；
   - `quality-gates` 强制 `maxRepairAttempts: 2`，同时对单次 `owl` 查询与单次 ACP CLI 运行配置硬超时与输出大小上限，超限立即标记工作台看板为 **`已失败`（`failed`）** 并转交人工。

---

## 五、分阶段实施路线图与验收标准

| 阶段 | 范围与交付物 | 关键验收门禁 | 状态 |
|---|---|---|---|
| **Step 0：Vault 路径就绪与本机 Owl 验证** | ① 在 Vault KV v2 按本规范建好开发测试只读路径；<br>② 获取真实 `OWL_REGISTRY_ENDPOINT` 与一次性 `OWL_TEMP_CODE`，按 `owl/skill.md` 安装并验证 `owl sync/list/show`；<br>③ 导入 `owl-diagnostics/SKILL.md` | `owl --help`、`owl config show`（不输出明文 Token）、`owl sync`、`owl category list`、`owl show` 全通过；Vault `kv/data/...` 可读 | 待执行 |
| **Phase 1：`@ai-workspace-lab/dsh-subagent-acp`** | 独立可选插件仓库；实现标准 ACP JSON-RPC stdio 客户端，桥接本机 `codex` / `gemini` / `grok-build` CLI（严格禁止 Claude Code CLI），支持 `readonly` 与 `worktree_repair` 双模式 + 凭据清洗 + 单测 | Vitest + `tsc` + `tsdown` 全绿；实测对真实仓库触发只读分析与隔离 `git worktree` 修复，Host 捕获真实测试退出码 | 待启动 |
| **Phase 2：`@ai-workspace-lab/dsh-connector-owl` & `dsh-connector-otel-prom`** | 两个互相独立、均从 Vault `kv/data/...` 读取凭据的观测连接器插件；Owl 插件含只读工具组与 Stdio MCP 适配器；OTel/Prom 插件对接 VictoriaMetrics/Alertmanager | Mock 测试 + 实机与 `vault-server` 连接器联调通过；零明文凭据落盘或泄漏到 WebView | 待启动 |
| **Phase 3：`@ai-workspace-lab/dsh-sre-agent-loop`** | 4-Bot AgentTeams `profiles` + `toolPolicies` + `quality-gates` + 标准 Alertmanager v4 / CloudEvents 入口 + `SKILL.md` Runbook 编排 | 模拟故障注入可跑通 `Alert 分诊 → OPS 写 ./owl-reports/ RCA → CodeAgent worktree 修复 → SRE 审阅 Draft PR` | 待启动 |
| **Phase 4：工作台、Git 与自动化任务端到端联调** | 增量扩展 `dsh-workbench-analytics`（`owl-incident` 看板来源与观测洞察卡片）+ `dsh-schedule` 发布后 10m/30m 延时回检 | 合并修复 PR 后，定时任务自动回查观测指标，恢复后看板自动移至 `已完成` 并回写 GitHub Issue | 待启动 |

---

## 关联文档

- [本专题总览 README](README.md)
- [01 · 可组合插件化架构与解耦扩展规范](01-composable-plugin-architecture.md)
- [02 · 4-Bot 角色契约、AgentTeams 编排与全链路闭环](02-bot-roles-agent-teams-and-closed-loop.md)
- [03 · 事实标准对齐、Owl CLI 复用与 ACP 本地 Code Agent 桥接](03-owl-cli-acp-bridge-and-open-standards.md)
- [CMDB 多云采集与数据库 Vault 路径规划](../cmdb-vault-paths.zh.md)
