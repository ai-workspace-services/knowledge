# CN 环境 LoongArch（龙芯架构）海外软件安装与仓库扩展指南（预留）

> **状态说明**：本文档为 **LoongArch（`loong64`）** 架构系统（如 Loongnix、Debian loong64、Arch Linux for LoongArch 等）的海外软件安装、镜像源及生态扩展预留向导，后续将随客户端与软件源生态完善持续补充。

---

## 一、支持范围与平台边界声明

- **支持与预留范围**：Windows、macOS、Linux（含 `x86_64` / `arm64` 及本篇预留的 **LoongArch 龙芯架构**）、iOS、Android（原生 / 类原生及主流非限制生态）。
- **不支持范围**：其他国产系统/生态（包括华为 / 鸿蒙等）不包含在支持范围内。
  > 「选择了遥遥领先的人，不要没事去看远方」

---

## 二、镜像源与软件仓库扩展方向（预留）

1. **Loongnix / Debian `loong64` 镜像源**：
   - 优先使用官方或国内高校镜像站（如清华大学 TUNA、中科大 USTC）提供的 `loong64` 架构软件源，避免直连海外源超时。
   - 如遇域名解析异常，请先参考 [Linux DNS 缓存清理与修复指南](./dns-cache-cleanup-and-fix-linux.md) 将 DNS 设为 `1.1.1.1 / 8.8.8.8`。
2. **Arch Linux (`loong64`)**：
   - 关注 LoongArch 社区维护的 `loong64` 镜像仓库与 `pacman` 源配置。
3. **跨架构兼容与容器扩展（LATX / 容器化）**：
   - 针对尚未提供原生 `loong64` 构建的海外工具，后续将补充基于 **LATX 二进制翻译** 或 **容器（Docker / Podman）** 的运行与代理配置方案。
