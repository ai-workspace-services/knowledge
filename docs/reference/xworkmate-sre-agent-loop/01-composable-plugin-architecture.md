---
title: 可组合插件化架构与解耦扩展规范
description: 定义 5 个独立可选插件（builtIn false）的职责矩阵、自由组合场景、Cordis 4.1 可选依赖发现机制与降级契约。
slug: xworkmate-sre-composable-plugin-architecture
lang: zh
date: 2026-12-02
status: proposed-not-applied
tags:
  - xworkmate
  - plugin-architecture
  - cordis
  - acp
  - mcp
  - owl
  - reference
---

# 01 · 可组合插件化架构与解耦扩展规范

> [!NOTE]
> 本文为**规划草案（`proposed-not-applied`）**。所有扩展插件均遵循 `dsh-workbench-analytics` 已验证的独立包模式：`"builtIn": false`，不进入 `xworkmate-app` 核心发行清单，不改动 `@deepseek-ai/dsh*` 或 `@nanmicoder/dsh-agent-teams` 源码。

---

## 一、乐高式独立可选插件矩阵

整个 SRE 闭环体系拆分为 **5 个职责单一、可独立启停与单独发布** 的标准 DSH 插件：

| 插件包名 | 定位 | 暴露的事实标准接口 | 可选协作对象（无强依赖） | 包状态 |
|---|---|---|---|---|
| **`@ai-workspace-lab/dsh-subagent-acp`** | 通用本地 Code Agent ACP 客户端 | ACP（JSON-RPC 2.0 stdio）→ `ctx.subagents`（`codex-acp`、`gemini-acp`、`grok-build-acp`）+ `acp_readonly_run` / `acp_worktree_repair` 工具（严禁 Claude Code CLI） | 独立可用；自动发现本机已安装 CLI 与 workspace `SKILL.md` | 规划中（Phase 1） |
| **`@ai-workspace-lab/dsh-connector-owl`** | 观测云 Owl CLI 适配插件 | MCP 工具代理 + `owl_sync` / `owl_show` / `owl_exec_readonly` / `owl_data_show` | 可选注入 `connectors`、`credentials`（读取 Vault 换绑结果）、可选加载 `owl-diagnostics` Skill | 规划中（Phase 2） |
| **`@ai-workspace-lab/dsh-connector-otel-prom`** | 开源可观测栈连接器 | PromQL / LogQL / TraceQL / Alertmanager Webhook v4 / CloudEvents 1.0 | 可选注入 `connectors`、`credentials`（从 Vault 读取监控认证），适配 `observability.svc.plus` 与 CNCF 栈 | 规划中（Phase 2） |
| **`@ai-workspace-lab/dsh-sre-agent-loop`** | 4-Bot AgentTeams 闭环编排包 | AgentTeams `profiles` + `toolPolicies` + `quality-gates` + 标准告警去重/分诊服务 + Runbook `SKILL.md` | 可选发现观测插件、ACP/Subagent 插件、`workbenchAnalytics`、`connectors`（Git/Vault）、`schedule` | 规划中（Phase 3） |
| **`@ai-workspace-lab/dsh-workbench-analytics`** | 工作台看板与 GitHub 同步插件 | `workbenchAnalytics` Host 服务 + `/plugins/workbench-analytics/{summary,board,github/*}` HTTP 接口 | 独立可用；为 SRE 闭环提供 5 列看板状态沉淀与 GitHub 同步能力 | 已有独立可选插件（增量扩展） |

---

## 二、典型自由组合矩阵（按需安装）

用户可根据团队基础设施状况（商用观测云、纯开源自建栈、或仅需本地 CLI 桥接）自由组合以上插件：

```mermaid
flowchart LR
  subgraph ComboA["组合 A · 本地编码增强"]
    A1["dsh-subagent-acp"]
  end

  subgraph ComboB["组合 B · 观测云单兵排障"]
    B1["dsh-connector-owl"]
    B2["dsh-subagent-acp"]
  end

  subgraph ComboC["组合 C · 开源自建栈 4-Bot 闭环"]
    C1["dsh-connector-otel-prom"]
    C2["dsh-subagent-acp"]
    C3["dsh-sre-agent-loop"]
    C4["dsh-workbench-analytics"]
  end

  subgraph ComboD["组合 D · 观测云 + CodeAgent 全闭环"]
    D1["dsh-connector-owl"]
    D2["dsh-subagent-acp"]
    D3["dsh-sre-agent-loop"]
    D4["dsh-workbench-analytics"]
  end
```

| 组合 | 安装的扩展插件集合 | 运行效果与降级边界 |
|---|---|---|
| **组合 A：纯本地 Code Agent 增强** | `dsh-subagent-acp` | 在任意 XWorkmate 对话或默认 AgentTeams 中，通过标准 ACP 直接调用本机 `codex` / `gemini` / `grok-build` CLI 与 worktree 隔离修复。 |
| **组合 B：观测云单会话排查** | `dsh-connector-owl` + `dsh-subagent-acp` | 在单会话中直接执行 `owl` 查询定位异常，再手派给本地 Codex / Gemini / Grok-build CLI 查看关联源码，无需启动 4-Bot 团队。 |
| **组合 C：纯开源可观测性 4-Bot 闭环** | `dsh-connector-otel-prom` + `dsh-subagent-acp` + `dsh-sre-agent-loop` + `dsh-workbench-analytics` | Alertmanager Webhook 触发 4-Bot 闭环，使用 PromQL/LogQL 定位根因，worktree 修复后同步工作台看板与 GitLab/GitHub Draft PR。 |
| **组合 D：观测云 Owl + 4-Bot 闭环** | `dsh-connector-owl` + `dsh-subagent-acp` + `dsh-sre-agent-loop` + `dsh-workbench-analytics` | 复用 Owl CLI 与 `owl-diagnostics` Skill 替代 PromQL 连接器，同一套 4-Bot 编排零代码修改即自动切换到 Owl 通道。 |
| **组合 E：无工作台最小闭环** | 任意观测插件 + `dsh-subagent-acp` + `dsh-sre-agent-loop` | 未安装 `dsh-workbench-analytics` 时，看板写入优雅降级为输出结构化 `./sre-reports/` Markdown 与 Git Issue，系统不报错。 |

---

## 三、Cordis 4.1 插件解耦契约（关键防坑准则）

在 `dsh@0.2.2-rc.5`（Cordis `~4.1.0`）的严格服务注入模型下，**所有可组合插件必须遵守以下 5 条运行时契约**：

### 1. 强制采用 `ctx.inject([...])` 进行可选服务绑定
Cordis `~4.1.0` 对未在 `export const inject` 中声明的属性访问会立即抛出 `cannot get property "<service>" without inject`，且直接调用 `ctx.get('<service>')` 在未声明注入时可能返回 `undefined`。
因此，跨插件协作**禁止**直接将可选插件写入 `inject` 数组（否则缺装该插件会导致整个插件无法启动），必须按以下模式动态挂载与释放：

```ts
// 正确示例：仅将核心必选服务写入 inject；可选服务全部走 ctx.inject(...) 回调
export const inject = ['tools'] // 或 client 端 export const inject = ['slots']

export function apply(ctx: Context): void {
  // 必选本地功能立即注册
  registerCoreCapabilities(ctx)

  // 可选：接入工作台看板（未安装 dsh-workbench-analytics 时静默跳过，不报错）
  ctx.inject(['workbenchAnalytics'], (wbCtx) => {
    const dispose = bindIncidentBoardSync(wbCtx)
    wbCtx.effect(() => dispose, 'sre-agent-loop: workbenchAnalytics')
  })

  // 可选：接入连接器注册表与 Vault（未安装 dsh-connectors 时降级为局部配置态）
  ctx.inject(['connectors'], (connCtx) => {
    const dispose = registerConnectorPackage(connCtx)
    connCtx.effect(() => dispose, 'sre-agent-loop: connectors')
  })

  // 可选：接入独立定时调度（未安装 dsh-schedule 时禁用自动巡检/回检创建）
  ctx.inject(['schedule'], (schedCtx) => {
    const dispose = bindPostDeployVerification(schedCtx)
    schedCtx.effect(() => dispose, 'sre-agent-loop: schedule')
  })
}
```

### 2. 基于能力前缀与接口契约的服务发现（不认插件名，只认标准接口）
`dsh-sre-agent-loop` 编排层不硬编码必须存在某个具体插件包，而是在运行时按**标准能力接口**探测可用组件：
- **观测能力发现**：扫描 `ctx.tools`（或注册到全局 MCP 注册表的工具）中声明 `sre.observability.read` 能力的工具集（如 `owl_*`、`prom_*`、`loki_*`、`mcp__<id>__*`），并向 OPS / Alert Bot 系统提示词动态注入当前可用工具清单。
- **Code Agent 发现**：读取 `ctx.subagents` 已注册 Provider（优先按策略路由 `codex-acp`、`gemini-acp`、`grok-build-acp`，同时兼容已有 `antigravity`；**严格禁止 Claude Code CLI，含 `custom` 命令透传**），若成员处于 `memberMaxDepth: 0` 模式，则通过 `acp_readonly_run` / `acp_worktree_repair` 工具网关完成调度。
- **Git Forge 发现**：优先通过 `dsh-connectors` 查询已启用的 `github` / `gitlab` / `gitea` 连接器实例，凭据均由 Vault KV v2 托管。

### 3. 包声明与打包基准
- 每个插件的 `package.json` 必须显式声明 `"dsh": { "builtIn": false, "bundle": { "patch": "./cordis.patch.yml" } }`。
- `dependencies` 中仅允许纯第三方协议工具库（无状态解析库、Zod/Schemastery 等），**禁止**互锁引用其他 `@ai-workspace-lab/dsh-*` 可选插件；`@deepseek-ai/*` 契约仅放在 `peerDependencies`。
- 如插件携带 Web UI（`./client`），必须使用 `tsdown` 打包为单个 CJS 懒加载包，并以 `window.__ModuleLoader__.load({ id, factory })` 封装，`['@deepseek-ai/cordis', 'react', 'react/jsx-runtime']` 保留在 `neverBundle`。
- 所有 Host HTTP 路由必须受 `webServer.verifyDesktop` 保护，并保持现有左侧 `自动化任务` 独立面板不被隐藏或劫持。
