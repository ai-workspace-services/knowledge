# XConnect 用户向导与排障指南

本目录收录 XConnect 客户端使用过程中的常见网络排障与系统配置向导，面向普通用户与技术支持人员，步骤力求清晰、可复制、可执行。

## 目录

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
