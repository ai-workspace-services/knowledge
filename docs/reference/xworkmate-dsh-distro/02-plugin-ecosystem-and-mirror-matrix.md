---
title: XWorkmate DSH 发行版：插件分层治理、17 项内置精选扩展与 GitHub 镜像矩阵
description: 完整记录 5 个一等发行版插件、17 项默认启用且不可卸载的内置精选扩展、独立可选插件 dsh-workbench-analytics、ai-workspace-lab 仓库镜像清单及 DSH 0.2.2-rc.5 插件构建契约。
slug: xworkmate-dsh-distro-02-plugin-ecosystem-and-mirror-matrix
lang: zh
tags:
  - xworkmate
  - deepseek-harness
  - plugins
  - ecosystem
  - cordis
---

# 02. 插件分层治理、17 项内置精选扩展与 GitHub 镜像矩阵

## 一、三级插件治理策略

XWorkmate DSH 发行版通过 `dsh-distro/distro.manifest.json`、`dsh-distro/profile/package.json` 与 `dsh-distro/scripts/verify-distro.mjs` 将所有插件严格划分为三个层级：

| 层级 | 数量 | 默认启用 | 用户可关闭 | 可卸载删除 | 声明位置 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **L1：一等发行版插件** | 5 | 是 | 否（发行版核心） | 否 | `distro.manifest.json -> distroPlugins` + `dsh-distro/packages/*` |
| **L2：内置精选扩展** | 17 | 是（`enabled: true`） | 是（`userToggleable: true`） | 否（`removable: false`） | `distro.manifest.json -> defaultPlugins` + `dsh-distro/packages/*` |
| **L3：独立可选插件** | 按需扩展 | 否（用户自装） | 是 | 是（`builtIn: false`） | 独立 GitHub 仓库，安装到 `$DSH_HOME/profiles/<profile>/` |

---

## 二、L1：5 个一等发行版核心插件

全部位于 `xworkmate-app` 仓库 `dsh-distro/packages/` 下，通过 `workspace:*` 纳入 pnpm monorepo：

| 包名 | 职责 | 关键路由 / 插槽 |
| :--- | :--- | :--- |
| `@ai-workspace-lab/dsh-svcplus-account` | `accounts.svc.plus` 登录、TOTP MFA、安全凭据存储、`profile/sync` 与 Settings 账号页；通过 `cordis.patch.yml` 禁用上游 `deepseek-account` 与 `ui-settings-account` | `/plugins/svcplus-account/{state,login,mfa,mfa/cancel,sync,signout}`；`settings.section` (`svcplus-account`) |
| `@ai-workspace-lab/dsh-bridge-connector` | 严格绑定 `ctx.svcplusAccount` 的统一 `/acp/rpc` 桥接执行器（登出或缺少 `BRIDGE_AUTH_TOKEN` 立即断连） | Host Cordis 服务（无独立 UI） |
| `@ai-workspace-lab/xworkmate-ui-brand` | 禁用上游 `ui-brand-official`，提供 Worky-Bot 品牌图标、字标与浅/深双主题 CSS 变量 | `sidebar.brand.mark`、`sidebar.brand.name`、`conversation.hero.brand.mark` |
| `@ai-workspace-lab/xworkmate-ui-layout` | 轻量桌面壳导航、顶栏工具、原生桥客户端，并确立 `dsh-better-sidebar` 为唯一首选工作台右侧栏 | `sidebar.panellist`、`conversation.session.header.utilities`、`sidebar.footer.action` |
| `@ai-workspace-lab/xworkmate-ui-home` | 空会话首页融合区与 4 张发行版快捷启动卡片（`dsh-chat-import` / `dsh-deja` / `dsh-agent-teams` / `ds-harness-remote`） | `conversation.input.dock`、`main` |

---

## 三、L2：17 项内置精选扩展与 `ai-workspace-lab` 镜像矩阵

所有 17 项均在 `dsh-distro/distro.manifest.json -> defaultPlugins` 中强制声明 `builtIn: true, enabled: true, userToggleable: true, removable: false`，且在 `dsh-distro/packages/` 均有对应封装目录，零本机 `file:`/`link:` 依赖：

| # | 包名 | 版本 / 来源 | 作用 | `bundleLayer` | 组织镜像仓库 |
| ---: | :--- | :--- | :--- | :---: | :--- |
| 1 | `@ai-workspace-lab/dsh-xconnect-one` | `workspace:*` | 内置 XConnect-One 零信任内网互联（WireGuard-over-VLESS/XHTTP TLS）与设置页 | `true` | [ai-workspace-xstream/xconnect-one](https://github.com/ai-workspace-xstream/xconnect-one) |
| 2 | `dshmarket` | `1.85.1` (npm) | 第三方插件应用市场（默认合并至「插件」页 `plugins.tab`） | `true` | [ai-workspace-lab/dsh-market](https://github.com/ai-workspace-lab/dsh-market) |
| 3 | `@ai-workspace-lab/dsh-connectors` | `workspace:*` | 远端 MCP & Cloud/DevOps Connectors（GitHub/Gitea/GitLab/Vault/Cloudflare/GCP 等） | `true` | [ai-workspace-lab/dsh-connectors](https://github.com/ai-workspace-lab/dsh-connectors) |
| 4 | `@ai-workspace-lab/dsh-subagent-antigravity` | `workspace:*` | Antigravity ACP 子代理提供者（`agy acp`） | `true` | [ai-workspace-lab/dsh-subagent-antigravity](https://github.com/ai-workspace-lab/dsh-subagent-antigravity) |
| 5 | `@deepseek-ai/dsh-browser-use` | `0.2.2-rc.5` (npm) | 浏览器操控提供者注册（由 `dsh-browser-use-bundle` 挂载） | `false` | [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) |
| 6 | `@deepseek-ai/dsh-cua-bundle` | `0.2.2-rc.5` (npm) | macOS Computer Use 操控与权限配置（仅 `darwin`） | `true` | [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) |
| 7 | `@deepseek-ai/dsh-experimental-browser-use-playwright-mcp` | `0.2.2-rc.5` (npm) | 按会话隔离的 Playwright MCP Chromium 工具（由 `dsh-browser-use-bundle` 挂载） | `false` | [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) |
| 8 | `@deepseek-ai/dsh-subagent-claude-code` | `0.2.2-rc.5` (npm) | Claude Code 官方 Agent SDK 子代理 | `true` | [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) |
| 9 | `@goodandready/dsh-ollama-cloud-provider` | `0.1.42` (npm) | Ollama Cloud 模型接入与额度展示 | `true` | [ai-workspace-lab/dsh-ollama-cloud-provider](https://github.com/ai-workspace-lab/dsh-ollama-cloud-provider) |
| 10 | `@ai-workspace-lab/dsh-nvidia-cloud-provider` | `workspace:*` | NVIDIA NIM 云模型提供者（已对齐 `dsh-llm@0.2.2-rc.5` 错误码；兼容别名 `@haitaopanhq/dsh-nvidia-cloud-provider`） | `true` | [ai-workspace-lab/dsh-nvidia-cloud-provider](https://github.com/ai-workspace-lab/dsh-nvidia-cloud-provider) |
| 11 | `@linxin666/dsh-client-ui-task-board` | `0.4.22` (npm) | 侧边栏多列任务看板与 Host 侧定时执行 | `true` | [ai-workspace-lab/dsh-client-ui-task-board](https://github.com/ai-workspace-lab/dsh-client-ui-task-board) |
| 12 | `@nanmicoder/dsh-agent-teams` | `0.1.31` (npm) | AgentTeams 多智能体协同团队 | `true` | [ai-workspace-lab/dsh-agent-teams](https://github.com/ai-workspace-lab/dsh-agent-teams) |
| 13 | `ds-harness-remote` | `0.6.8` (npm) | 端到端加密远程访问与跨设备协同（默认 `serverUrl: https://ai-desktop.svc.plus`） | `true` | [ai-workspace-lab/ds-harness-remote](https://github.com/ai-workspace-lab/ds-harness-remote) |
| 14 | `dsh-better-sidebar` | `0.33.0` (npm) | 首选右侧/底部工作台（文件渲染编辑、终端、Git 与子代理；替代已下线的 `ui-sidebar-files`） | `true` | [ai-workspace-lab/DSH-better-sidebar](https://github.com/ai-workspace-lab/DSH-better-sidebar) |
| 15 | `@ai-workspace-lab/dsh-browser-use-bundle` | `workspace:*` | 标准化浏览器能力聚合 Bundle（替代历史本机路径软链） | `true` | [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) |
| 16 | `dsh-chat-import` | `0.26.9` (npm) | 从 Claude Code / Codex / ChatGPT / Cursor / Gemini / OpenCode 等工具导入历史会话 | `true` | [ai-workspace-lab/dsh-chat-import](https://github.com/ai-workspace-lab/dsh-chat-import) |
| 17 | `dsh-deja` | `0.25.2` (npm) | 跨会话长期记忆与 `/deja` 上下文恢复（fork 自 `deja-vu` 并命名为 `dsh-deja`） | `true` | [ai-workspace-lab/dsh-deja](https://github.com/ai-workspace-lab/dsh-deja) |

> [!TIP]
> `dsh-browser-use` 与 `dsh-experimental-browser-use-playwright-mcp` 在清单中标记 `bundleLayer: false` 并由 `@ai-workspace-lab/dsh-browser-use-bundle` 统一挂载，避免在 `dsh.profile.bundles` 中重复插入同一服务引发路由冲突。

---

## 四、L3：独立可选插件 —— `@ai-workspace-lab/dsh-workbench-analytics`

为了保持发行版核心精简，原 XWorkmate 客户端中的**工作台数据统计看板**已独立为非内置 DSH 插件仓库：

- **仓库地址**：https://github.com/ai-workspace-lab/dsh-workbench-analytics （`main` 分支）
- **定位**：`dsh.builtIn: false`，不进入发行版 `distro.manifest.json` / `profile/package.json`，支持用户按需安装到 `$DSH_HOME/profiles/xworkmate-distro` 并随时停用或卸载。
- **核心能力**：
  - **Host 侧只读聚合**（`GET /plugins/workbench-analytics/summary?range=all|30d|7d`）：受 `webServer.verifyDesktop` 保护，直接读取 `$DSH_HOME/sessions/` 下的真实会话日志（兼容 `.v4.jsonl.zstd` 与 `.jsonl`）。
  - **5 大视图**：`数据总览`、`模型分析`、`我的待办`、`项目 / 专项`、`收件箱`，支持 `全部 / 30日 / 7日` 实时联动和 `+` 新建会话。
  - **数据总览看板**：2×4 KPI 卡片（`TaskThreads` / `消息` / `总 Tokens` / `活跃天数` / `待处理` / `推进中专项` / `已归档产物` / `最常用模型`）、52 周 GitHub 风格活跃贡献热力图、修复列宽重叠与截断问题的最近 `TaskThreads` 表格，以及右侧洞察栏（`7 日工作负荷趋势`、`本周节奏` 环形进度、`AI 整理建议`）。

---

## 五、DSH `0.2.2-rc.5` 插件开发强契约

任何新接入或自研的 DSH 插件必须满足以下三条硬规范：

1. **浏览器模块格式（`window.__ModuleLoader__.load`）**：
   - `@deepseek-ai/dsh-client-modules@0.2.2-rc.5` 使用惰性 CJS 模块表加载浏览器代码，**不支持直接加载 `tsc` 输出的裸 ESM `import ... from "react"`**。
   - 必须使用 `tsdown` 输出双目标产物：
     - Node 侧：`lib/index.js`（ESM + `.d.ts`）。
     - 浏览器侧：`lib/client.js`（CJS、`platform: 'browser'`、仅保留 `@deepseek-ai/cordis` / `react` / `react/jsx-runtime` 为 external），并包装 `banner` / `intro` / `footer`：
       ```js
       window.__ModuleLoader__.load({ id: "<package-name>", factory: (require) => {
         var module = { exports: {} }; var exports = module.exports;
         // bundled code
         return module.exports;
       } });
       ```
   - `dsh-distro/scripts/verify-distro.mjs` 已内置静态门禁，强制校验每个声明 `dsh.client` 的 workspace 包其 `exports["./client"]` 产物包含 `window.__ModuleLoader__.load(`。
2. **跨包复用的 React 组件不得从 `./client` 导入**：
   - 浏览器 `./client` 产物包含 `window.__ModuleLoader__` 包装，不能被其他包在 Node/Vitest 或 `tsdown` 中直接导入。跨包共享的纯 React 组件（如 `XWorkmateBrandMark`）应拆出独立模块并从包根入口导出。
3. **Cordis v4 服务实例化契约**：
   - 注册 HTTP 路由时必须持有真实的 `Service` 实例（`const service = new MyService(ctx, config)`），**不得**将 `ctx.plugin(MyService, config)` 返回的 `ForkScope` 强转为服务实例，否则路由处理调用业务方法时会抛出 `is not a function`。
