---
title: 事实标准对齐、Owl CLI 复用与 ACP 本地 Code Agent 桥接
description: 详述全链路采用 MCP、ACP、OTLP/PromQL、Alertmanager v4、Agent Skills 等开源事实标准，以及复用观测云 Owl CLI/Skill 桥接本机 Codex/Gemini/Grok-build CLI（并严格禁止 Claude Code CLI）的工程方案。
slug: xworkmate-owl-acp-open-standards
lang: zh
date: 2026-12-02
status: proposed-not-applied
tags:
  - mcp
  - acp
  - opentelemetry
  - promql
  - alertmanager
  - owl
  - codex-cli
  - gemini-cli
  - grok-build-cli
  - reference
---

# 03 · 事实标准对齐、Owl CLI 复用与 ACP 本地 Code Agent 桥接

> [!NOTE]
> 本文为**规划草案（`proposed-not-applied`）**。其中关于观测云 Owl CLI 与 `owl-diagnostics` Skill 的命令规程依据官方发布文档核实记录；标准 MCP/ACP 插件代码与适配桥接器为待实现规划。

---

## 一、开源通用事实标准对齐表

每一层均优先采用社区事实标准，使同一套 Bot 逻辑和知识资产可以在 DSH、本地终端 CLI 与自建云平台之间无缝迁移：

| 层次 | 选用事实标准 | 为什么不用私有协议 | 在 XWorkmate 中的落地点 |
|---|---|---|---|
| **工具协议** | **MCP**（Model Context Protocol, JSON-RPC 2.0） | 一次封装，DSH Host 与任意支持 MCP 的本地 CLI 均可复用 | 复用 `@ai-workspace-lab/dsh-connectors` 内置 `mcp-bridge`；开源 Prometheus/VM/Grafana MCP 与 Owl Adapter 同态接入 |
| **子代理通信** | **ACP**（Agent Client Protocol, JSON-RPC 2.0 stdio） | 屏蔽各家 CLI 参数/事件流差异，避免“一个 CLI 写一套解析器” | `@ai-workspace-lab/dsh-subagent-acp` 对接 Codex CLI / Gemini CLI / Grok-build CLI（**严格禁止 Claude Code CLI，含 `custom` 命令透传**） |
| **遥测信号与查询** | **OpenTelemetry (OTLP)** + **PromQL** / **LogQL** / **TraceQL** | 兼容 CNCF 与 `observability.svc.plus` 自建 VictoriaMetrics + Vector 栈 | `@ai-workspace-lab/dsh-connector-otel-prom` 原生直查；Owl `metrics` 命名空间亦支持 PromQL |
| **告警事件格式** | **Alertmanager Webhook v4** + **CloudEvents 1.0** | 行业标准 Webhook 载荷与信封字段，兼容 Prometheus / vmalert / Grafana | `/plugins/sre-agent-loop/webhook/alerts` 标准入口，观测云事件经轻量映射进入同一管道 |
| **排障与值守知识** | **Agent Skills 开放规范（`SKILL.md`）** | 纯 Markdown + 前置元数据，无运行时锁定，人与各 Agent 共读 | 直接复用 `owl-diagnostics/SKILL.md` 与自建 `sre-incident-loop/SKILL.md` |
| **代码变更隔离** | **`git worktree`** + **Git Forge REST/GraphQL** + **Conventional Commits** | 原生 Git 隔离多任务并行修改，同时支持 GitHub / GitLab / Gitea | 复用 `dsh-connectors`（`github`/`gitlab`/`gitea`）与 `dsh-workbench-analytics` 看板 |
| **调度语义** | **标准 5 段 Cron / RFC 5545 RRULE / IANA TimeZone** | 跨重启可持久化、可读性强 | 复用左侧独立 `@deepseek-ai/dsh-schedule`（`ctx.schedule`） |

---

## 二、复用观测云 Owl CLI 与 `owl-diagnostics` Skill

### 1. 标准安装与认证边界（严格对齐 `owl/skill.md` 与 Vault 原则）
- **引导参数**：`OWL_REGISTRY_ENDPOINT`（观测云中心 Owl CLI Endpoint，以 `http://` 或 `https://` 开头，**不得拼接 `/api/v1`**）与一次性短期凭证 `OWL_TEMP_CODE`。
- **关键禁忌**：
  1. `OWL_TEMP_CODE` 仅用于安装阶段一次性换取长期 Token，**不能**直接当 API Key 调用接口，**不能**写入长期配置或 Vault。
  2. 永远不要向用户索要或暴露明文 `OWL_TOKEN`；在任何输出、日志、报告与前端接口中隐藏 API Key 与 Token。
  3. 在桌面插件化集成规划中，换绑完成后建议将长期凭据迁移至 **Vault Server KV v2** 托管（详见 [04-vault-kv-credentials-security-and-roadmap.md](04-vault-kv-credentials-security-and-roadmap.md)）。

### 2. 工具发现与 DQL 三段式规范（对齐 `owl-diagnostics/SKILL.md`）
`@ai-workspace-lab/dsh-connector-owl` 在执行诊断工具时必须在代码与提示词层面强制遵守官方规程：
1. **目录同步与自省（不猜参数）**：执行前检查工具目录，必要时运行 `owl sync`；调用任何未知工具前先执行 `owl show <tool>` 获取精确 Schema，默认优先只读工具。
2. **10 大观测域标准化路由**：
   - 错误：`owl.errors.list`
   - 日志：`owl.logging.list` → `owl.data.query`
   - 指标：`owl.metric.list` → `owl.data.query`
   - APM / 链路：`owl.apm.list` → `owl.data.query`（跨同组织工作空间可用 `owl.data.same_org.trace.query`）
   - 事件：`owl.event.list`
   - RUM / 网络 / Profiling / 账单：`owl.rum.list`、`owl.network.list`、`owl.profile.list`（+ `owl.profiling.get_summary` / `owl.profiling.parse`）、`owl.billing.list`
3. **DQL 查询三段式**：
   - 先用 `owl.data.show_dql_namespace` 获取精确 `dql_namespace`（原样透传，不猜测改写）；
   - 再用 `owl.data.check_dql` 校验语法；
   - 最后用 `owl.data.query` 执行（必传 13 位毫秒级 `start_time` / `end_time`，单次时间窗 ≤ 7 天；不要在内联 DQL 中写 `[5m]` 这类与外部绝对时间窗冲突的相对窗口，PromQL 除外）。
4. **双层结果核验与标准报告沉淀**：
   - `owl.data.query` 结果落盘为本地数据文件，通过 `owl data list` / `owl data show <file-id>` 读取；**禁止**只凭进程退出码 `0` 判定成功，必须解析响应中的 `success` 与 `error` 字段。
   - 所有交付诊断必须保存为 `./owl-reports/` 下的标准 Markdown 报告，包含：**绝对时间范围、数据域与所用工具、总体结论、证据摘要、明确标为“推断”的推测项、后续步骤与缺口**。

### 3. 向开源标准协议收敛：Owl CLI → Standard MCP Adapter
为使 Owl 能力无需为每个客户端（DSH / Codex CLI / Gemini CLI / Grok-build CLI）重复写包装器，`@ai-workspace-lab/dsh-connector-owl` 规划内置一个轻量 **Stdio MCP Server Adapter**：
- 将 `owl list`、`owl show`、`owl exec`（仅白名单只读工具集，写工具默认关闭或走审批）与 `owl data show` 映射为标准 MCP `tools/list` 与 `tools/call`。
- 当本地 `codex`、`gemini` 或 `grok-build` CLI 通过 ACP 启动排查任务时，Host 可直接把该标准 MCP 端点与 `owl-diagnostics` Skill 一并注入给 CLI，使不同编码引擎复用同一份观测能力。

---

## 三、通过标准 ACP 桥接本地 Code Agent（Codex / Gemini / Grok-build 等）

### 1. 本机支持引擎与禁用边界
默认支持发现与调度的 3 类引擎（均走标准子进程 + 凭据清洗隔离调度）：
- **Codex CLI**（`codex-acp`）：优先使用 `codex-acp`（ACP stdio），或自动适配为 `codex exec --json --sandbox <read-only|workspace-write> -C <cwd> <prompt>` JSONL 流解析。
- **Gemini CLI**（`gemini-acp`）：通过 `gemini --acp`（ACP stdio）或无头模式 `-p ... -o stream-json` 接入，`readonly` 强制 `--approval-mode plan`，`worktree_repair` 使用 `--approval-mode auto_edit`。
- **Grok-build CLI**（`grok-build-acp`）：通过官方 `grok agent stdio` 命令以标准 ACP stdio 接入。
- **Antigravity CLI**（`agy`）：由现有内置扩展 `@ai-workspace-lab/dsh-subagent-antigravity` 注册为 `ctx.subagents` Provider（`antigravity`），可与通用 ACP 插件并行共存、互为备份。
- **Claude Code CLI 严格禁止边界**：`dsh-subagent-acp` 显式拒绝任何直接或间接的 `claude` / `claude-code` / `@anthropic-ai/claude-code` 请求（包括通过 `custom` 自定义命令参数透传）。

### 2. `@ai-workspace-lab/dsh-subagent-acp` 协议生命周期与安全隔离

```mermaid
sequenceDiagram
  participant Host as DSH Host (@ai-workspace-lab/dsh-subagent-acp)
  participant Wt as 隔离 git worktree
  participant Cli as 本地 Code Agent (Codex / Gemini / Grok-build ACP)

  Host->>Host: 从环境/Vault Scrubbing 仅注入该引擎所需最小变量
  alt mode == worktree_repair
    Host->>Wt: git worktree add 从 main 派生独立工作目录
  end
  Host->>Cli: 启动子进程 (stdio) 并发送 ACP initialize
  Cli-->>Host: 返回 capabilities
  Host->>Cli: session/new (绑定 cwd、只读/worktree 权限、MCP 工具、owl-diagnostics SKILL.md)
  Host->>Cli: session/prompt (传入 RcaReport / ./owl-reports/ 证据路径 + 任务契约)
  loop 流式输出与状态更新
    Cli-->>Host: session/update (思考进度 / 工具调用请求 / 文本摘要)
  end
  Cli-->>Host: prompt 完成回执
  alt mode == worktree_repair
    Host->>Wt: 宿主独立运行 git diff --stat 与项目测试/lint 命令
    Host-->>Host: 记录真实命令与退出码，生成 RepairArtifact
  end
```

### 3. 两种严格隔离的执行模式
1. **`readonly` 模式（供 SRE 领航员 / OPS Bot / Alert Bot 调用）**：
   - 将 ACP `cwd` 绑定到只读视图，Tool Policy 禁用文件写入与状态变更命令；仅用于结合堆栈/日志研判源码根因、定位疑似 commit 与给出修改建议。
2. **`worktree_repair` 模式（供 CodeAgent Bot 调用）**：
   - 宿主先以 `main` 为基线创建独立隔离 `git worktree`，锁定 CLI 只能在该 worktree 内修改；
   - **真实验证原则**：CodeAgent 自述“已修复”不构成完成条件，**必须由 Host 在该 worktree 中实跑仓库配置好的测试/静态检查命令并捕获退出码 0**，连同真实 diff 一并回传给 AgentTeams 评审门禁（`quality-gates`）。
