# Linux（GNOME / KDE 最新版）DNS 缓存清理与修复指南（小白版）

## 为什么会出现海外域名打不开？

Linux 桌面发行版（如 Ubuntu、Fedora、Debian、Arch 等）默认通过路由器或运营商获取 DNS，国内运营商 DNS 经常缓存错误或过期的海外域名地址。即使切换网络或开启代理，系统的 `systemd-resolved` 和浏览器里仍可能保留旧缓存，因此需要：**修改系统 DNS + 清理系统与浏览器缓存**。

> **本指南目标配置**：
> - **首选 DNS 服务器**：`1.1.1.1`（Cloudflare）
> - **备用 DNS 服务器**：`8.8.8.8`（Google）

---

## 第一步：修改系统 DNS（按桌面环境二选一）

### 方式 A：GNOME 最新版（Ubuntu 24.04+ / Fedora Workstation 40+ 等）

1. 点击屏幕右上角状态栏 → 点 **设置**（齿轮图标）。
2. 在左侧栏选择 **Wi-Fi**（若插网线则选 **网络**）。
3. 点击当前已连接网络右侧的 **齿轮图标**（设置）。
4. 切换到 **IPv4** 标签页：
   - 找到 **DNS** 一栏，**关闭「自动」开关**。
   - 在下方输入框填写：`1.1.1.1, 8.8.8.8`（用英文逗号隔开）。
5. 点击右上角 **应用** 保存。
6. *(建议)* 关闭再重新打开一次该网络开关，让新 DNS 立即生效。

---

### 方式 B：KDE Plasma 最新版（KDE Plasma 6 / Kubuntu / Fedora KDE 等）

1. 点击左下角应用菜单 → 打开 **系统设置（System Settings）**。
2. 在左侧栏找到 **网络（Network）** → **连接（Connections）**（或点击右下角托盘网络图标上的设置按钮）。
3. 在中间列表点击你正在使用的连接（Wi-Fi 或有线连接）。
4. 在右侧切换到 **IPv4** 标签页：
   - **方法（Method）** 保持 **自动（Automatic）**，或者选择 **自动（仅地址）**（推荐，避免继续从路由器拿运营商 DNS）。
   - 在 **DNS 服务器（DNS Servers）** 输入框填写：`1.1.1.1, 8.8.8.8`。
5. 点击右下角 **应用（Apply）** 保存。
6. 断开并重新连接一次当前网络使其生效。

---

## 第二步：清理 Linux 系统 DNS 缓存

打开终端（快捷键通常为 **`Ctrl + Alt + T`**），根据系统使用的 DNS 服务执行对应命令（绝大多数现代发行版使用 `systemd-resolved`）：

```bash
sudo resolvectl flush-caches
```
*(如果是较老版本系统，`resolvectl` 不可用时可尝试：`sudo systemd-resolve --flush-caches`)*

验证缓存是否已清空（可选）：
```bash
resolvectl statistics
```

---

## 第三步：清理浏览器缓存 + 开启安全 DNS（非常关键）

1. **清理浏览器内置 DNS 缓存**
   - **Chrome**：地址栏输入 `chrome://net-internals/#dns` 回车 → 点 **`Clear host cache`**。
   - **Edge**：地址栏输入 `edge://net-internals/#dns` 回车 → 点 **`Clear host cache`**。
2. **开启浏览器加密 DNS（DoH）**（避免运营商拦截明文 DNS）
   - **Chrome**：设置 → 隐私和安全 → 安全 → 打开 **使用安全 DNS** → 选择 **Cloudflare (1.1.1.1)**。
   - **Edge**：设置 → 隐私、搜索和服务 → 安全性 → 打开 **使用安全的 DNS 指定如何查找网站的网络地址** → 选择 **Cloudflare (1.1.1.1)**。
   - **Firefox**：设置 → 隐私与安全 → 滑到最底部 **DNS over HTTPS** → 选 **提高保护** → 提供商选 **Cloudflare**。
3. **完全关闭浏览器并重新打开**。

---

## 第四步：验证是否生效

在终端运行：
```bash
resolvectl query github.com
```
或使用通用命令：
```bash
nslookup github.com
```
如果能看到通过 `1.1.1.1`（或 `8.8.8.8`）正常解析出 IP 地址，说明配置已生效。

---

## 常见问题排查

- **排查 IPv6 干扰**：在 GNOME 或 KDE 的同一网络设置窗口中，切换到 **IPv6** 标签页，将方法改为 **忽略（Ignore）** 或关闭自动 DNS，点 **应用** 后重连网络并再次执行 `sudo resolvectl flush-caches`。
- **如何恢复默认**：回到网络设置的 **IPv4** 标签页，把 DNS 的 **自动** 开关重新打开（或将方法改回「自动」并清空手动 DNS 输入框），点击 **应用** 即可。
