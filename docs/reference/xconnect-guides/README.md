# XConnect 用户向导与排障指南

本目录收录 XConnect 客户端上手、常见网络排障与系统配置向导，面向普通用户与技术支持人员，步骤清晰、可复制、可执行。

## 一、XConnect 客户端核心上手（3 步）

1. **登录与选线**：打开 XConnect，在 **连接器** 登录本账号同步节点（或点右上角 **`+`** 本地导入 / 扫码），返回首页选定节点启动连接（首次需允许系统安全隧道授权）。
2. **流量方式（设置 → 路由）**：默认 **智能路由**（国内域名与局域网直连，海外经节点）；如遇部分海外应用未走隧道，可切换 **全局代理**，下次连接生效。
3. **加密 DNS（设置 → DNS）**：默认已开启 DoH 与 **隧道 DNS 走代理**；如调整设置，断开重连隧道即可生效。

## 二、App 内 3 步快速自检（按症状定位）

| 常见症状 | 第一步先在 XConnect App 内操作 | 若仍未解决（链接直达系统向导） |
| :--- | :--- | :--- |
| 连不上 / 延迟高 / 掉线 | **设置 → 诊断 → 开始诊断**（查看本设备 → 路由器 → 节点延迟丢包，识别其他 VPN / 加速器冲突） | 切手机热点对比；检查节点或 [控制台](https://xconnect.svc.plus/panel) |
| 已连接但海外域名打不开 | **设置 → 修复**（一键「清理 DNS 缓存」或重置隧道） | [Windows DNS 修复](./dns-cache-cleanup-and-fix-windows.md) / [macOS](./dns-cache-cleanup-and-fix-macos.md) / [Linux](./dns-cache-cleanup-and-fix-linux.md) / [iOS](./dns-cache-cleanup-and-fix-ios.md) / [Android](./dns-cache-cleanup-and-fix-android.md) |
| 节点灰显 / 同步失败 | 看首页顶部 **铃铛通知** + **连接器 → 立即同步** | [控制台与订阅管理](https://xconnect.svc.plus/panel) |
| 国内环境装不上海外软件 / 商店搜不到 | — | 下方「CN 环境海外软件下载与安装指南」对应平台 |

*(需排查公网出口与系统环境，可使用 **设置 → 系统设置 → 应用隐私检查**。)*

## 三、全平台向导目录

- **DNS 缓存清理与海外域名解析修复（首选 `1.1.1.1` / 备用 `8.8.8.8`）**
  - [Windows 版](./dns-cache-cleanup-and-fix-windows.md)（含一键 `.bat` 脚本与 Win11/Win10 手动教程）
  - [macOS 版](./dns-cache-cleanup-and-fix-macos.md)（含图形界面设置、加密 DNS 与终端清缓存）
  - [Linux 版（GNOME / KDE 最新版）](./dns-cache-cleanup-and-fix-linux.md)（含 GNOME 设置、KDE Plasma 6 系统设置与 `resolvectl` 清缓存）
  - [iOS 版](./dns-cache-cleanup-and-fix-ios.md)（含 Wi-Fi DNS 配置、浏览器与系统缓存清理）
  - [Android 版](./dns-cache-cleanup-and-fix-android.md)（含私人 DNS DoT、Wi-Fi 静态 DNS 与浏览器缓存清理）

- **CN 环境海外软件下载与安装指南（解决国内网络与系统限制痛点）**
  - [Windows 版](./cn-app-install-windows.md)（含官网/GitHub 下载、`winget`、微软商店切区、SmartScreen 与运行库问题）
  - [macOS 版](./cn-app-install-macos.md)（含 App Store 切外区 ID、Homebrew 代理、解决“已损坏/无法验证开发者”）
  - [Linux 版（Mirrors / Repo）](./cn-app-install-linux.md)（含 Ubuntu/Debian/Fedora/Arch 国内镜像源、Flathub 加速与终端代理）
  - [LoongArch 版（龙芯架构预留）](./cn-app-install-loongarch.md)（含 `loong64` 镜像源与 LATX/容器扩展预留）
  - [iOS 版（切换海外 Apple ID）](./cn-app-install-ios.md)（含安全切区不退 iCloud、免税州注册要点与常见问题）
  - [Android 版（解决国产阉割版痛点）](./cn-app-install-android.md)（含开启 GMS、绕过纯净模式拦截、防偷梁换柱与正版 APK 渠道）

> **平台支持边界说明**：其他国产系统/生态（包括华为 / 鸿蒙等）不包含在支持范围内。「选择了遥遥领先的人，不要没事去看远方」

## 四、常用入口与进阶扩展（链接模式）

- 全平台客户端下载：[https://xconnect.svc.plus/download?product=xconnect](https://xconnect.svc.plus/download?product=xconnect)
- 控制台与节点 / 订阅管理：[https://xconnect.svc.plus/panel](https://xconnect.svc.plus/panel)
- 单台 VPS 443 端口一键自建脚本（Fluxgate-443）：[https://github.com/ai-workspace-xstream/Xray-examples/tree/main/Fluxgate-443](https://github.com/ai-workspace-xstream/Xray-examples/tree/main/Fluxgate-443)
- 技术支持邮箱：`support@xworktech.com`
- XConnect 项目架构、规划、运行手册与故障复盘归并索引：[docs/reference/xconnect-docs/](../xconnect-docs/README.md)
