# Windows DNS 缓存清理与修复完整指南（小白版）

## 为什么会出现海外域名打不开？

你电脑默认用的是**运营商（电信 / 联通 / 移动）的 DNS**，它经常会缓存错误或过期的海外域名地址。即使你换了网络或开了代理，Windows 系统和浏览器里还记着旧的错误结果，所以需要做两件事：**换掉运营商 DNS + 清掉旧缓存**。

> **本指南目标配置**：
> - **首选 DNS 服务器**：`1.1.1.1`（Cloudflare）
> - **备用 DNS 服务器**：`8.8.8.8`（Google）

---

## 第一步：修改系统 DNS 并清理系统缓存（二选一）

### 方法一：一键脚本（最省事，推荐小白使用）

1. 在桌面空白处点**鼠标右键** → **新建** → **文本文档**。
2. 双击打开，将下面全部内容复制进去并保存：

```bat
@echo off
chcp 65001 >nul
title Windows DNS 一键修复工具 (1.1.1.1 / 8.8.8.8)

:: 检查管理员权限
net session >nul 2>&1
if %errorlevel% neq 0 (
    echo [提示] 请关闭本窗口，右键点击脚本选择【以管理员身份运行】！
    echo.
    pause
    exit /b 1
)

:menu
cls
echo ====================================================
echo   Windows DNS 修复工具（首选 1.1.1.1 / 备用 8.8.8.8）
echo ====================================================
echo.
echo   1. 一键修改 DNS 为 1.1.1.1 / 8.8.8.8 并清理缓存（推荐）
echo   2. 仅清理 Windows DNS 缓存
echo   3. 恢复默认（改回自动获取 DNS）并清理缓存
echo   0. 退出
echo.
set /p choice=请输入数字并按回车: 

if "%choice%"=="1" goto set_dns
if "%choice%"=="2" goto flush_only
if "%choice%"=="3" goto reset_dns
if "%choice%"=="0" exit /b 0
goto menu

:set_dns
echo.
echo 正在为当前已连接的网卡设置 DNS (1.1.1.1 / 8.8.8.8)...
powershell -NoProfile -ExecutionPolicy Bypass -Command "$adapters = Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true }; if (-not $adapters) { Write-Host '未检测到已连接的物理网卡，请检查网络。' -ForegroundColor Red; exit 1 }; foreach ($a in $adapters) { Write-Host ('正在配置: ' + $a.Name); Set-DnsClientServerAddress -InterfaceIndex $a.InterfaceIndex -ServerAddresses ('1.1.1.1','8.8.8.8') }"
echo.
echo 正在清理系统 DNS 缓存...
ipconfig /flushdns
echo.
echo [完成] 请继续执行「第二步：清理浏览器缓存」后重试网页！
pause
goto menu

:flush_only
echo.
echo 正在清理系统 DNS 缓存...
ipconfig /flushdns
echo.
echo [完成] 系统 DNS 缓存已清理。
pause
goto menu

:reset_dns
echo.
echo 正在恢复网卡为自动获取 DNS...
powershell -NoProfile -ExecutionPolicy Bypass -Command "$adapters = Get-NetAdapter | Where-Object { $_.Status -eq 'Up' -and $_.HardwareInterface -eq $true }; foreach ($a in $adapters) { Write-Host ('正在恢复: ' + $a.Name); Set-DnsClientServerAddress -InterfaceIndex $a.InterfaceIndex -ResetServerAddresses }"
echo.
echo 正在清理系统 DNS 缓存...
ipconfig /flushdns
echo.
echo [完成] 已恢复自动获取 DNS。
pause
goto menu
```

3. 把文件名从 `新建文本文档.txt` 改成 **`DNS一键修复.bat`**（系统弹窗询问是否更改扩展名时点「是」）。
4. **右键点击 `DNS一键修复.bat`** → 选择 **以管理员身份运行** → 输入 **`1`** 按回车，等待提示完成即可。

---

### 方法二：手动设置（不想用脚本时）

#### 1. 修改系统 DNS

- **Windows 11（推荐，可同时开启加密 DNS 防干扰）**
  1. 按 **`Win + I`** 打开「设置」→ 点左侧 **网络和 Internet**。
  2. 连 Wi-Fi 点 **WLAN → 硬件属性**；插网线点 **以太网**。
  3. 找到 **DNS 服务器分配** → 点 **编辑** → 改为 **手动** → 打开 **IPv4**：
     - **首选 DNS**：`1.1.1.1` → 下方「DNS over HTTPS」选 **开（自动模板）**
     - **备用 DNS**：`8.8.8.8` → 下方「DNS over HTTPS」选 **开（自动模板）**
  4. 点击 **保存**。

- **Windows 10（或通用控制面板方式）**
  1. 同时按 **`Win + R`**，输入 **`ncpa.cpl`** 回车。
  2. 找到正在使用的网络（**WLAN** 或 **以太网**），**右键 → 属性**。
  3. 双击 **Internet 协议版本 4 (TCP/IPv4)**。
  4. 勾选 **使用下面的 DNS 服务器地址**：
     - **首选 DNS 服务器**：`1.1.1.1`
     - **备用 DNS 服务器**：`8.8.8.8`
  5. 连续点 **确定** 保存关闭。

#### 2. 清理 Windows 系统 DNS 缓存
1. 同时按 **`Win + R`**，输入 **`cmd`** 回车打开黑框。
2. 输入下面命令并按回车：
   ```bat
   ipconfig /flushdns
   ```
3. 看到提示 **`已成功刷新 DNS 解析缓存`** 即可关闭窗口。

---

## 第二步：清理浏览器缓存 + 开启安全 DNS（非常关键，最容易漏）

Chrome 和 Edge 浏览器**自带独立的 DNS 缓存**，只清系统缓存往往不够，必须同时处理浏览器：

1. **清理浏览器内置 DNS 缓存**
   - **Chrome**：地址栏输入 `chrome://net-internals/#dns` 回车 → 点 **`Clear host cache`**。
   - **Edge**：地址栏输入 `edge://net-internals/#dns` 回车 → 点 **`Clear host cache`**。
   - *(可选)* 在同一页面左侧点 **Sockets** → 点 **`Flush socket pools`**。
2. **开启浏览器加密 DNS（DoH）**（避免运营商拦截普通明文 DNS 请求）
   - **Chrome**：设置 → 隐私和安全 → 安全 → 打开 **使用安全 DNS** → 选择 **Cloudflare (1.1.1.1)**。
   - **Edge**：设置 → 隐私、搜索和服务 → 安全性 → 打开 **使用安全的 DNS 指定如何查找网站的网络地址** → 选择 **Cloudflare (1.1.1.1)**。
3. **完全退出并重新打开浏览器**（确认右下角托盘也没有残留后台进程）。

---

## 第三步：验证是否修复成功

1. 按 **`Win + R`** 输入 **`cmd`** 回车，运行测试命令（以 `github.com` 为例）：
   ```bat
   nslookup github.com
   ```
2. 看到顶部服务器显示为 **`one.one.one.one`**（`1.1.1.1`），且下方正常返回了 IP 地址，说明系统 DNS 已生效。
3. 打开浏览器的**无痕 / 隐私窗口**，重新访问之前打不开的海外网站测试。

---

## 常见问题排查（如果做完还不行）

- **排查 IPv6 干扰**：部分宽带会通过 IPv6 下发运营商 DNS。按 **`Win + R`** 输入 **`ncpa.cpl`** → 右键当前网卡 **属性** → 暂时取消勾选 **Internet 协议版本 6 (TCP/IPv6)** → 点 **确定** → 再执行一次 `ipconfig /flushdns`。
- **排查 VPN / 代理软件缓存**：如果你正在使用 VPN 或代理工具，先**断开再重新连接一次**，让代理工具刷新自己的内部 DNS / TUN 缓存。
- **需要还原默认网络设置**：运行上面的 `DNS一键修复.bat` 输入 **`3`**，或在 `ncpa.cpl` 的 IPv4 属性里改回「自动获得 DNS 服务器地址」即可一键恢复。
