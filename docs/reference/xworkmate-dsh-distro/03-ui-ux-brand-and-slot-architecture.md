---
title: XWorkmate DSH 发行版：品牌视觉、插槽体系与 UI/交互设计规范
description: 总结 XWorkmate 基于 DeepSeek Harness 0.2.2-rc.5 插槽契约的品牌替换、双主题色板、首页去重、插件市场合并、账号设置收敛与 dsh-better-sidebar 交互规范。
slug: xworkmate-dsh-distro-03-ui-ux-brand-and-slot-architecture
lang: zh
tags:
  - xworkmate
  - ui-ux
  - branding
  - deepseek-harness
  - slots
---

# 03. 品牌视觉、插槽体系与 UI/交互设计规范

## 一、视觉与品牌基线

- **官方品牌图标**：统一以仓库 `assets/branding/xmate_desktop_logo.svg`（Worky-Bot 暖橙色圆角机器人图标）及其 PNG 变体为唯一视觉真源，覆盖左上角品牌位、首页空态 Hero 图标、应用图标与页面标识，彻底消除上游鲸鱼 Logo、`DSH 本地构建` 标签与黑底 commit hash 徽标。
- **双主题设计 Token**：

| 语义角色 | 浅色模式（Light） | 深色模式（`body[data-ds-dark-theme]`） |
| :--- | :--- | :--- |
| 侧栏背景 `--xw-sidebar-bg` | `#F4F6FA` | `#171C28` |
| 主画布背景 `--xw-canvas-bg` | `#FFFFFF` | `#141422` |
| 主强调色 `--xw-accent-primary` | `#0B57D0` | `#4B8FE8` |
| 细分隔边框 `--xw-border-subtle` | `#E4E8F0` | `#2B3245` |
| 卡片圆角 | `12px–14px` | `12px–14px` |

- **导航图标一致性**：左侧主导航所有图标统一使用 `16×16` 单色线性 SVG（`stroke="currentColor"`、`strokeWidth="1.5–1.75"`），严禁混用彩色 Emoji（如 `🤖`）或字符符号（如 `⊞`）。

---

## 二、DSH `0.2.2-rc.5` 核心 UI 插槽映射表

| 目标区域 | 上游 DSH 插槽 / 服务 | XWorkmate 接管插件与策略 |
| :--- | :--- | :--- |
| 左上角品牌图标 & 字标 | `sidebar.brand.mark`、`sidebar.brand.name` | `xworkmate-ui-brand`（通过 `cordis.patch.yml` 禁用 `ui-brand-official`） |
| 首页空态品牌图标 & 文案 | `conversation.hero.brand.mark`、`conversation.hero.frame`、`@deepseek-ai/dsh-client-locale` (`conversation` 命名空间) | `xworkmate-ui-brand` 替换鲸鱼图标并覆盖 `hero.headline` / `hero.preview` / `placeholder.hero`，替换掉 `探索未至之境 预览版` |
| 首页快捷启动卡片 | `conversation.input.dock` | `xworkmate-ui-home` 在空态下提供 2×2 卡片（`dsh-chat-import`、`/deja`、`AgentTeams`、`ai-desktop.svc.plus`） |
| 左侧主导航 | `sidebar.panellist` + `main` | 保持精简核心入口；**不内置**工作台统计占位页（由可选插件 `dsh-workbench-analytics` 按需注册） |
| 插件市场入口合并 | `plugins.tab`（`dsh-client-ui-plugin-manager`） vs `sidebar.panellist` | `dshmarket` 已在「插件」页注册 `plugins.tab`（顶部可见 `已安装 \| 插件市场`）；左侧栏默认收起/取消固定独立的「插件市场」冗余入口 |
| 右侧与底部工作台 | `sidebarRight` / `dsh-better-sidebar` | `dsh-better-sidebar` 为唯一首选工作台（文件/编辑/变更/终端/子代理）；在 `profile/cordis.patch.yml` 中禁用被替代的 `ui-sidebar-files`，保留底层依赖 `ui-sidebar-right`、`ui-sidebar-documentpreview`、`ui-sidebar-terminal` |
| 账号与远程互联配置 | `settings.section` (`svcplus-account`、`xconnect-one`) | `dsh-svcplus-account` 与 `dsh-xconnect-one` 在设置页面中渲染结构化卡片表单 |

---

## 三、实机首启暴露的 5 类 UI/插槽陷阱与设计规范

以下问题均来自 `XWorkmate.app` 实机首启截屏核查与上游源码（`@deepseek-ai/dsh-client-ui-*` 类型与运行时产物）逐行验证：

### 1. `ctx.theme.overrideTokens()` 白名单校验阻断品牌注册
- **现象**：左上角仍显示鲸鱼 + `DSH 本地构建 0.2.2-rc.5-...`，首页中心仍显示鲸鱼。
- **根因**：`ThemeRuntime.overrideTokens(source, tokens)` 内部调用 `validateOverrides()` 严格校验 token 名称，传入自定义 `--xw-*` 键会直接抛出异常，导致 `xworkmate-ui-brand` 的 `apply()` 在注册 `sidebar.brand.*` 和 `conversation.hero.brand.mark` 之前中断。
- **规范**：自定义 `--xw-*` 变量仅通过 `ctx.effect` 注入 `<style>`；传给 `ctx.theme.overrideTokens()` 的对象只能包含合法 `--dsw-*` 键并用异常隔离，品牌插槽优先完成注册。

### 2. 首页「双 Hero / 双工作区按钮」与孤立 CSS 失效
- **现象**：上游 `探索未至之境 预览版 + 默认工作区` 与 `xworkmate-ui-home` 的第二套标题 + 灰底原生 `选择本地或远程工作区目录` 按钮上下堆叠，且 `src/styles.css` 未被注入导致卡片标题与 badge 粘连。
- **规范**：
  - 复用 DSH 原生 Hero 容器与原生 `默认工作区 / 标准模式` 工具条，通过 `conversation.hero.brand.mark` + `dsh-client-locale` 替换为 XWorkmate 品牌与文案。
  - `conversation.input.dock` 仅渲染精致的 2×2 启动卡片，不重复渲染标题或未样式化的工作区按钮。
  - 浏览器插件的所有运行时 CSS 必须随 `src/client.tsx` 内联注入并在 `ctx.effect` 清理函数中移除，不留未加载的孤立 `.css` 文件。

### 3. `settings.models.sign-in` 导致完整登录表单泄露进左侧窄栏底部
- **现象**：首次启动未配置模型时，完整无样式的 `XWorkmate Account` 登录表单直接展开在 240px 宽的左侧栏最下方，`Sign In` 按钮被截断。
- **根因**：`dsh-client-ui-settings-general` 占据 `sidebar.settings` 并托管 `settings.onboarding`，进而渲染 `settings.models.sign-in`。
- **规范**：完整表单仅放于 `settings.section`（`id: 'svcplus-account'`）；`settings.models.sign-in` 仅提供紧凑的引导卡片/按钮，绝不撑破左侧窄栏。

### 4. `sidebar.footer.action` 塞入全宽文字按钮导致折行挤压
- **现象**：`accounts.svc.plus · 本地操作员` 被夹在 `ds-harness-remote` 与 `dsh-chat-import` 两个图标之间，折成两行。
- **规范**：`sidebar.footer.action` 是水平紧凑图标栏，应放置等高单色图标按钮（带状态点与 tooltip），点击直接打开设置的 `svcplus-account` 账号页。

### 5. 内置插件禁用/卸载策略在 UI 层的体现
- 对于 `XConnect-One` 及全部 16 项内置精选扩展：
  - 允许用户在配置页或插件列表中**独立关闭/重新启用**（`userToggleable: true`）。
  - UI 不渲染「卸载 / 删除」危险操作按钮（`data-removable="false"`），确保发行版开箱能力基线不被误删。
- 对于独立可选插件（如 `dsh-workbench-analytics`）：
  - 保持标准第三方插件行为，停用或卸载时通过 `ctx.effect` 自动移除其侧栏入口、主面板、HTTP 路由与 `<style>` 标签，零残留。
