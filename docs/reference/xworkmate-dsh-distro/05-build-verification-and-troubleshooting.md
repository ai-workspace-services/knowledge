---
title: XWorkmate DSH 发行版：构建打包、自动化验收与排障实战手册
description: 记录 XWorkmate DSH 发行版端到端构建与验证命令、实机联调中发现并解决的 8 类工程问题与根因，以及独立可选插件的安装、持久化与验收方法。
slug: xworkmate-dsh-distro-05-build-verification-and-troubleshooting
lang: zh
tags:
  - xworkmate
  - build
  - verification
  - troubleshooting
  - macos
  - runbook
---

# 05. 构建打包、自动化验收与排障实战手册

## 一、端到端构建与质量门禁

在 `xworkmate-app` 发行版工作树根目录依次执行以下完整门禁链：

```bash
# 1. DSH 发行版工作区安装、编译、类型检查与单元测试
pnpm -C dsh-distro install
pnpm -C dsh-distro run build
pnpm -C dsh-distro run typecheck
pnpm -C dsh-distro run test

# 2. 发行版清单、依赖闭包、client.js 格式与 dsh --dump-config 全量门禁
node dsh-distro/scripts/verify-distro.mjs

# 3. 打包自包含嵌入式 DSH 运行时（含 Node 二进制）
node scripts/bundle-dsh-runtime.mjs --bundle-node

# 4. Flutter 薄壳静态分析与单元/组件测试
flutter analyze
flutter test

# 5. 一键构建并签名 macOS XWorkmate.app（--debug 跳过 Release 签名/arch 校验）
bash scripts/build-macos-distro.sh --debug --skip-install
```

### 自动化门禁覆盖项（`verify-distro.mjs`）

1. 校验 `distro.manifest.json` 与 `profile/package.json` 一致性。
2. 校验全部 17 项 `defaultPlugins` 均满足 `builtIn: true`、`enabled: true`、`userToggleable: true`、`removable: false` 且 `distroPackageDir` 存在合法 `package.json`。
3. 拦截任何机器局部路径依赖（禁止 `file:` / `link:`）。
4. 强制全部 `@deepseek-ai/dsh*` 依赖与 `kernel.dshVersion`（`0.2.2-rc.5`）严格一致。
5. 校验所有声明 `dsh.client` 的 workspace 包均已编译出包含 `window.__ModuleLoader__.load(` 的浏览器包。
6. 在隔离临时 `$DSH_HOME` 中运行 `dsh --profile xworkmate-distro --dump-config`，要求退出码 `0` 且无意外 stderr 诊断（基线渲染 22 个 Bundle、228 条 Cordis 条目）。

---

## 二、实机联调沉淀的 8 类工程避坑实录

| # | 现象 | 根因 | 解决方案与防回归护栏 |
| ---: | :--- | :--- | :--- |
| 1 | `pnpm install` 报 `ERR_PNPM_IGNORED_BUILDS` | pnpm v12 默认拦截含原生编译脚本的依赖 | 在 `dsh-distro/pnpm-workspace.yaml` 显式配置 `allowBuilds`（`@deepseek-ai/dsh-subprocess-local`、`esbuild`、`koffi`、`node-pty`） |
| 2 | `dsh-nvidia-cloud-provider` 升级至 `0.2.2-rc.5` 类型报错 | 上游 `@deepseek-ai/dsh-llm@0.2.2-rc.5` 调整了错误码联合类型 | 映射 `UNSUPPORTED_MODEL` -> `MODEL_UNSUPPORTED`、`PROVIDER_HTTP_ERROR` -> `INVALID_REQUEST` / `MALFORMED_RESPONSE`，补齐 slots 类型导入 |
| 3 | `bundle-dsh-runtime.mjs` 拷贝运行时卡死超过 120 秒 | `fs.cpSync(..., { dereference: true })` 展开 pnpm `.pnpm` 符号链接造成指数级复制爆炸 | 改为 `{ dereference: false, verbatimSymlinks: true }` 仅保留符号链接结构 |
| 4 | `XWorkmate.app` 启动后约 20 秒宿主被杀死 | `DshRuntimeSupervisor` 用 `http.Client.get()` 探测 `/?token=...`，自动跟随 `302/303` 重定向到 `/` 时未保留 `Set-Cookie`，持续拿到 `401` 直到超时 | 改用 `http.Request('GET', uri)..followRedirects = false` 配合 `_httpClient.send()`，收到 `200–399` 立刻判定就绪，并补充回归单测 |
| 5 | 5 个自研 UI 插件在 DSH Web 中加载失败 | 仅用 `tsc` 编译 `client.tsx` 产出裸 ESM，不符合 `@deepseek-ai/dsh-client-modules` 惰性 CJS 协议 | 统一接入 `tsdown.config.ts` 输出 `window.__ModuleLoader__.load({ id, factory })`，并在 `verify-distro.mjs` 增加静态检测 |
| 6 | `/plugins/xconnect-one/status` 返回 HTTP 400 `service.refreshStatus is not a function` | `dsh-xconnect-one/src/index.ts` 中 `apply()` 调用 `ctx.plugin(XConnectOneService, config)` 返回的是 Cordis `ForkScope`，而非服务实例 | 改为 `const service = new XConnectOneService(ctx, config)`，补充覆盖 `apply()` + 路由调用的单元测试 |
| 7 | 安装独立可选插件后重启被清空，或 `dshmarket` 写 `node_modules` 失败 | `host.mjs` 每次启动强制覆写 `package.json` 并整目录软链只读 `node_modules` | 升级 `host.mjs` 为 `syncProfilePackageJson`（保留用户扩展）+ `syncProfileNodeModules`（真实可写目录 + 逐包软链） |
| 8 | macOS `flutter build macos --release` 报 `does not contain architectures "arm64 x86_64"` | Flutter 3.41.4 `release_unpack_macos` 按字符串顺序比对 `lipo -info`（实际胖二进制为 `x86_64 arm64`） | `build-macos-distro.sh` 支持 `--debug` 与 Release 失败自动回退 Debug 打包；正式签名 Release 需在对应修复版 Flutter SDK / CI 矩阵执行 |

---

## 三、实机活体验证清单

打包完成并启动 `XWorkmate.app` 后，按以下清单执行非侵入式验收：

1. **进程存活过超时阈值（> 25 秒）**：
   - 确认 `XWorkmate`、子进程 `Contents/Resources/dsh-runtime/node/bin/node ... dist/host.mjs` 与孙进程 `@deepseek-ai/dsh/lib/bin.js --profile xworkmate-distro` PID 稳定无重启循环。
   - 使用 `lsof -nP -a -p <dsh_pid> -iTCP -sTCP:LISTEN` 确认仅监听 `127.0.0.1:<port>`。
2. **认证与业务路由验收**（使用临时独立 `$DSH_HOME` 与临时端口启动打包产物内 `host.mjs`，避免暴露运行中主进程 Token）：
   - `GET /?token=<proc_token>`（禁止重定向）返回 `302`/`303` 且带 `Set-Cookie`。
   - 携带 Cookie 请求 `GET /` 返回 HTTP `200`，HTML 包含 `__DSH_BOOT__`，涵盖 5 个一等插件、`dsh-better-sidebar` 与全部 17 项内置精选扩展。
   - `GET /plugins/svcplus-account/state` 返回 HTTP `200` 脱敏 JSON（默认 `status: "signed-out"`，无 raw token）。
   - `GET /plugins/xconnect-one/status` 返回 HTTP `200` JSON（`enabled: true, builtIn: true, removable: false, userToggleable: true`）。
   - 校验 Boot 期间 stderr 行数为 `0`。

---

## 四、独立可选插件安装与验证示例（`dsh-workbench-analytics`）

将独立可选插件（如 https://github.com/ai-workspace-lab/dsh-workbench-analytics）安装到 XWorkmate DSH 运行时 Profile（`$DSH_HOME/profiles/xworkmate-distro`）的标准流程：

1. 确保 `host.mjs` 已为支持用户插件持久化的版本（`node_modules` 与 `@ai-workspace-lab/` 为可写目录）。
2. 从 GitHub 仓库拉取并执行 `pnpm install --frozen-lockfile && pnpm run build`，将编译后的 `package.json`、`cordis.patch.yml`、`lib/` 放入：
   ```text
   $DSH_HOME/profiles/xworkmate-distro/node_modules/@ai-workspace-lab/dsh-workbench-analytics/
   ```
3. 在 `$DSH_HOME/profiles/xworkmate-distro/package.json` 中追加：
   - `dependencies["@ai-workspace-lab/dsh-workbench-analytics"] = "github:ai-workspace-lab/dsh-workbench-analytics"`
   - `dsh.profile.bundles` 追加 `"@ai-workspace-lab/dsh-workbench-analytics"`
4. 执行离线配置验证（要求 stderr 为空且出现 `workbench-analytics` 挂载项）：
   ```bash
   DSH_HOME="$HOME/Library/Application Support/plus.svc.xworkmate/dsh-home" \
     /Applications/XWorkmate.app/Contents/Resources/dsh-runtime/node/bin/node \
     /Applications/XWorkmate.app/Contents/Resources/dsh-runtime/profile/node_modules/@deepseek-ai/dsh/lib/bin.js \
     --profile xworkmate-distro --dump-config | grep -A2 "workbench-analytics"
   ```
5. 重启 `XWorkmate.app` 即可在左侧栏看到「工作台」入口；如不再需要，从 `package.json` 和 `node_modules/@ai-workspace-lab/dsh-workbench-analytics` 移除即可彻底卸载且不影响发行版基线。
