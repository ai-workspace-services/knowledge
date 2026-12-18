# CN 环境 Linux 海外软件安装与镜像源（Mirrors / Repo）配置指南

在国内网络环境下，Linux 用户安装软件最核心的痛点是：**官方默认软件源（Ubuntu / Debian / Fedora / Arch）连接极慢甚至超时、`apt update` 报错、Docker Hub / GitHub / Flathub 拉取失败**。

---

## 痛点一：系统自带软件源（apt / dnf / pacman）太慢或超时

**核心原则**：将系统基础软件源替换为国内高校或大厂镜像源（如**清华大学 TUNA**、**阿里云**、**中科大 USTC**），日常装软件速度可从几十 KB/s 提升到满速。

### 1. Ubuntu / Debian（APT 源）
- **图形界面（Ubuntu 桌面版最简单）**：
  打开 **软件和更新（Software & Updates）** → 在「下载自」下拉框选择 **其他站点** → 选择 `mirrors.tuna.tsinghua.edu.cn` 或 `mirrors.aliyun.com` → 关闭并刷新缓存。
- **命令行快速查看与更新**：
  修改 `/etc/apt/sources.list`（Ubuntu 24.04+ 为 `/etc/apt/sources.list.d/ubuntu.sources`）后执行：
  ```bash
  sudo apt update && sudo apt upgrade -y
  ```
  > 推荐使用清华源配置生成器：[mirrors.tuna.tsinghua.edu.cn/help/ubuntu/](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/)

### 2. Fedora / RHEL 系（DNF 源）
Fedora 默认使用 `metalink` 自动选源，国内有时会分配到海外节点，建议替换为清华源或阿里云源：
- 参考：[mirrors.tuna.tsinghua.edu.cn/help/fedora/](https://mirrors.tuna.tsinghua.edu.cn/help/fedora/)
- 替换后刷新缓存：
  ```bash
  sudo dnf clean all && sudo dnf makecache
  ```

### 3. Arch Linux / Manjaro（Pacman 源）
- 编辑 `/etc/pacman.d/mirrorlist`，将清华源或中科大源放到第一行：
  ```ini
  Server = https://mirrors.tuna.tsinghua.edu.cn/archlinux/$repo/os/$arch
  ```
- Manjaro 可直接一行命令自动测速选最快国内源：
  ```bash
  sudo pacman-mirrors -i -c China -m rank && sudo pacman -Syyu
  ```

---

## 痛点二：海外专属软件源（如 Flathub、PPA、Docker、GitHub）被拦截或超时

基础镜像源只包含系统包，像 **Flathub（Flatpak 应用商店）**、**Ubuntu PPA**、**Docker 镜像**、**GitHub Releases** 依然需要海外直连或专用镜像。

### 1. Flatpak / Flathub 加速
如果安装 Flatpak 应用极慢，可更换为上海交大（SJTUG）或中科大 Flathub 镜像：
```bash
flatpak remote-modify flathub --url=https://mirror.sjtu.edu.cn/flathub
```
*(若需恢复官方源：`flatpak remote-modify flathub --url=https://dl.flathub.org/repo/`)*

### 2. 终端走代理（下载 GitHub / PPA / Snap / Docker）
Linux 桌面环境设置里开了代理，**终端默认不会自动继承**，需要手动设置或开启代理软件的 TUN 模式：
- **临时让当前终端走代理**（假设本地代理端口为 `7890`）：
  ```bash
  export http_proxy=http://127.0.0.1:7890
  export https_proxy=http://127.0.0.1:7890
  ```
- **注意 `sudo` 不会保留环境变量**：使用 `sudo apt` 或 `sudo dnf` 时，需要加 `-E` 参数（或配置 `/etc/apt/apt.conf.d/proxy.conf`）：
  ```bash
  sudo -E apt update
  ```
- **最省心方案**：在网络代理客户端中开启 **TUN（虚拟网卡）模式**，所有终端和系统包管理器流量自动接管。

### 3. DNS 污染导致域名解析失败
如果遇到 `Temporary failure resolving` 或域名解析异常，请先按 [Linux DNS 缓存清理与修复指南](./dns-cache-cleanup-and-fix-linux.md) 将系统 DNS 设为 `1.1.1.1 / 8.8.8.8` 并清理 `systemd-resolved` 缓存。
