---
title: XWorkmate DSH 发行版：Flutter 薄壳、嵌入式运行时与启动器架构
description: 详述 Flutter 薄壳职责收敛、DshRuntimeSupervisor 生命周期与就绪探测机制、host.mjs 用户自装插件持久化同步，以及最小白名单 NativeBridge 安全模型。
slug: xworkmate-dsh-distro-01-architecture-and-thin-shell
lang: zh
tags:
  - xworkmate
  - flutter
  - deepseek-harness
  - runtime
  - security
---

# 01. Flutter 薄壳、嵌入式运行时与启动器架构

## 一、Clean-Cut 瘦身与薄壳边界

转型为 DeepSeek Harness 发行版后，`xworkmate-app` 严格执行 **No Backward Compatibility（无向后兼容）** 原则：

- **全面下线**：删除了原 Flutter 业务代码共 313 个文件（包括 `lib/app/**`、`lib/features/**`、`lib/runtime/**`、`lib/widgets/**` 含全部旧侧栏与抽屉、`lib/theme/**`、`lib/models/**`、`lib/i18n/**` 以及孤立遗留包 `packages/flutter_webrtc_no_ios/`、`tool/`）。
- **薄壳保留模块**（`pubspec.yaml` 仅保留 `webview_flutter`、`url_launcher`、`file_selector`、`flutter_secure_storage`、`http`、`path_provider`、`package_info_plus`、`uuid`）：
  - `lib/main.dart`：薄壳入口。
  - `lib/shell/dsh_runtime_supervisor.dart`：本地 DSH Node 宿主进程监督器与移动端远端 HTTPS 校验器。
  - `lib/shell/native_bridge.dart`：最小白名单 JS↔Native 通道处理器。
  - `lib/shell/shell_webview_page.dart`：WebView 容器、首启加载态、脱敏日志故障面板与重试按钮。
  - `lib/shell/shell_app.dart`：顶层壳组合与生命周期管理。

### 桌面端 vs 移动端运行模式

| 平台 | 运行时来源 | 传输安全边界 | 未配置时行为 |
| :--- | :--- | :--- | :--- |
| **桌面端**（macOS / Linux / Windows） | 应用包内置 `Contents/Resources/dsh-runtime/`（自包含 Node `v24.20.0` + `dist/host.mjs` + `profile/`） | 严格绑定 `127.0.0.1:<ephemeral_port>`（仅回环允许 HTTP） | 找不到内嵌运行时直接进入 `error` 态，绝不静默降级到外部地址 |
| **移动端**（iOS / Android） | 不拉起本地 Node，连接配置的远端 HTTPS 节点（如 `https://ai-desktop.svc.plus`） | 强制 `https://` 且禁止 URL 内嵌凭据，拒绝任何非 TLS 降级 | 未配置时处于 `disconnected` 态 |

---

## 二、`DshRuntimeSupervisor` 进程监督与就绪契约

### 1. 隔离用户目录（`$DSH_HOME`）

- macOS 默认隔离目录为 Application Support 下的 `plus.svc.xworkmate/dsh-home/`，完全独立于官方 DeepSeek Harness 的 `~/.dsh/`。
- 启动前调用 `prepareUserHome()`：
  - 仅同步发行版层（`distro/distro.manifest.json` 与 `distro/profile/`）。
  - 永久保留用户数据目录：`sessions/`、`memory/`、`workspace/`、`storages/`、`.credentials.yaml`。

### 2. 启动、Token 捕获与无重定向就绪探测

1. 监督器分配临时空闲回环端口并生成 256-bit 随机 `DSH_AUTH_TOKEN`（仅通过子进程环境变量传递，严禁出现在 CLI 参数中）。
2. 启动 `node <runtimeDir>/dist/host.mjs --host 127.0.0.1 --port <port> --home <userHomeDir>`。
3. `@deepseek-ai/dsh-web-app@0.2.2-rc.5` 启动后在 stdout 打印：
   ```text
   dsh web: http://127.0.0.1:<port>/?token=<process_token>
   ```
   监督器解析该回环地址并立刻将 `<process_token>` 加入脱敏词表（日志缓冲区与 `DshRuntimeState.toString()` 均替换为 `[REDACTED]`）。
4. **关键就绪探测规则（`followRedirects = false`）**：
   - DSH Web 对 `GET /?token=<process_token>` 返回 `302/303` + `Set-Cookie: dsh-auth-...; HttpOnly; SameSite=Strict` + `Location: /`；而未携带 Cookie 直接请求 `GET /` 会返回 `401 Unauthorized`。
   - 监督器在 `_waitForReadiness()` 中必须使用 `http.Request('GET', activeProbeUri)..followRedirects = false` 配合 `_httpClient.send(request)`，在收到 `200 <= status < 400` 时立即判定就绪并排空响应流；若默认跟随重定向会丢失 Cookie，导致持续 `401` 直到 20 秒超时误杀宿主进程。
5. **异常退出退避与优雅关闭**：
   - 进入 `ready` 态后如子进程意外退出，执行有界指数退避重启（默认最多 3 次，超限进入 `error` 态）。
   - 关闭时执行 `SIGTERM` -> 等待宽限期（3 秒）-> 必要时升级 `SIGKILL`。

---

## 三、`host.mjs` 启动器与用户自装插件持久化

`dsh-distro/dist/host.mjs` 负责在应用内嵌只读运行时与可写 `$DSH_HOME/profiles/xworkmate-distro/` 之间建立启动同步桥。

### 早期整目录软链缺陷与现行持久化设计

早期版本直接覆盖 `package.json` 并把 `profiles/xworkmate-distro/node_modules` 整目录软链到应用包内的只读 `node_modules`，会导致两类问题：
1. 用户通过 `dshmarket` 或命令行安装的独立可选插件（如 `@ai-workspace-lab/dsh-workbench-analytics`）无法写入或会在重启后被清除。
2. 覆盖写入破坏应用包签名边界。

**现行 `host.mjs` 同步策略**：
- **`syncProfilePackageJson()`**：
  - 将发行版内嵌的 `dependencies` 与 `dsh.profile.bundles` 同步到目标 `package.json`，但**保留用户额外安装的依赖条目与 bundle 声明**。
  - 若 `$DSH_HOME/profiles/<profile>/cordis.patch.yml` 已存在，绝不覆盖用户对内置插件的启用/禁用配置。
- **`syncProfileNodeModules()`**：
  - 将目标 `node_modules` 维护为**真实可写目录**，而非单一整目录软链。
  - 遍历内嵌 `node_modules` 顶层条目：普通包逐项建立符号链接；`@scope` 命名空间（如 `@ai-workspace-lab/`、`@deepseek-ai/`）在目标侧建真实目录并对每个内置包逐项建软链。
  - 由此，用户自装的同命名空间可选包（如 `node_modules/@ai-workspace-lab/dsh-workbench-analytics`）可与内置包无缝共存，且在应用升级重启后持久保留。

---

## 四、最小白名单 `NativeBridge` 安全契约

WebView 中的 DSH 前端仅可通过 `window.xworkmateNative` 调用以下白名单方法，且全部强制来源校验（仅允许当前受信任的 loopback 或配置 HTTPS 源）：

| 方法名 | 用途 | 安全限制 |
| :--- | :--- | :--- |
| `pickDirectory` | 唤起系统原生文件夹选择器（供首页/工作区使用） | 必须由用户交互触发，禁止静默扫描磁盘 |
| `openExternalUrl` | 通过系统默认浏览器打开外部链接 | 仅允许 `https://`，拒绝 `http://`、`file://`、`javascript:` 与内嵌凭据 URL |
| `revealInFinder` | 在系统文件管理器中定位用户指定路径 | 仅限本地显式路径，不执行任意命令 |
| `getPlatformInfo` | 返回操作系统、架构与应用版本元信息 | 只读无敏感数据 |
| `secureStorageGet / Set / Delete` | 读写系统安全存储（Keychain / Keystore） | Key 必须以 `xworkmate.dsh.` 为前缀，禁止越界访问其他凭据 |

任何不在白名单内的方法或来源不匹配的调用一律直接拒绝。
