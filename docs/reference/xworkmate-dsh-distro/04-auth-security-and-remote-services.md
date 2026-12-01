---
title: XWorkmate DSH 发行版：统一认证、安全红线与三大独立远端服务契约
description: 详述 accounts.svc.plus 登录/MFA/profile/sync 凭据平面、Fail-Closed 安全规则、bridge/ai-desktop/mausbot 三大远端服务独立部署规范与 dsh-dbot-mausbot 集成契约。
slug: xworkmate-dsh-distro-04-auth-security-and-remote-services
lang: zh
tags:
  - xworkmate
  - accounts
  - security
  - bridge
  - ai-desktop
  - mausbot
  - xconnect-one
---

# 04. 统一认证、安全红线与三大独立远端服务契约

## 一、`accounts.svc.plus` 统一身份认证与同步链路

发行版通过 `@ai-workspace-lab/dsh-svcplus-account` 完全替代上游 DeepSeek 官方登录（`cordis.patch.yml` 中显式禁用 `deepseek-account`、`ui-settings-account` 与 `ui-account-notifications`）：

```mermaid
sequenceDiagram
    participant UI as "Settings Account UI"
    participant Acct as "dsh-svcplus-account (Host)"
    participant Store as "Encrypted Host Credential Store"
    participant Remote as "accounts.svc.plus"
    participant Bridge as "dsh-bridge-connector"

    UI->>Acct: POST /plugins/svcplus-account/login
    Acct->>Remote: POST /api/auth/login
    alt MFA Required
        Remote-->>Acct: mfa_required + mfaToken
        Acct-->>UI: status=mfa-required (no raw token)
        UI->>Acct: POST /plugins/svcplus-account/mfa (6-digit TOTP)
        Acct->>Remote: POST /api/auth/mfa/verify
    end
    Remote-->>Acct: sessionToken + user profile
    Acct->>Store: Store encrypted sessionToken
    Acct->>Remote: GET /api/auth/xworkmate/profile/sync (Bearer sessionToken)
    Remote-->>Acct: BRIDGE_SERVER_URL / BRIDGE_AUTH_TOKEN / AI_DESKTOP_URL / MAUSBOT_*
    Acct->>Store: Store encrypted BRIDGE_AUTH_TOKEN (or missing-bridge-token)
    Acct-->>Bridge: Emit svcplus-account/state-changed
    Acct-->>UI: Return sanitized PublicState (booleans only)
```

### 强制安全红线（Fail-Closed）

1. **未登录即断连**：登出（`svcplus-account/signed-out`）或会话过期（`401`）时，立即清空内存与托管安全存储中的 `sessionToken` 与 `BRIDGE_AUTH_TOKEN`，停止一切出站请求；**绝不**回退到本地 ACP 端口（如 `127.0.0.1:3080`）或旧版托管默认端点。
2. **缺少 `BRIDGE_AUTH_TOKEN` 即断连**：禁止用 Gateway Profile Token 或其他服务的 Token 冒充桥接凭据。
3. **统一 `/acp/rpc` 协议边界**：登录并完成 `profile/sync` 后，所有远端 Provider 与 Gateway 执行一律走统一托管端点 `https://bridge.svc.plus/acp/rpc`，禁止直拼 `/acp-server/*` 或 `/gateway/*`。
4. **前端零明文凭据**：Host 路由 `/plugins/svcplus-account/state` 仅返回脱敏状态（`tokenConfigured: { session, bridge }`），禁止将任何 Token 写入前端 DOM、`localStorage`、`SharedPreferences`、日志或异常堆栈。
5. **严格 URL 信任策略**：`accounts.svc.plus` 与 `XConnect-One` 控制面/Gateway 远端地址强制 `https://` 且禁止 URL 内嵌账号密码（仅 loopback 本地调试允许 `http://127.0.0.1` / `localhost`）。

---

## 二、`XConnect-One` 内置零信任远程互联插件

`@ai-workspace-lab/dsh-xconnect-one` 将 `XConnect-One`（WireGuard-over-VLESS/XHTTP TLS）集成为发行版内置远端互联能力：

- **治理属性**：`builtIn: true`、`enabled: true`（默认启用）、`userToggleable: true`（支持随时关闭/重启）、`removable: false`（不可卸载）。
- **Host 路由**（均受 `webServer.verifyDesktop` 保护且对报错日志做凭据脱敏）：
  - `GET /plugins/xconnect-one/status`
  - `POST /plugins/xconnect-one/toggle`
  - `POST /plugins/xconnect-one/configure`
  - `POST /plugins/xconnect-one/diagnose`
- **默认控制面**：`https://accounts.svc.plus`；Gateway 地址可配置并执行 HTTPS 校验；宿主机未安装 `xconnect-one` CLI 时平滑降级提示而不阻塞应用启动。

---

## 三、三大独立远端服务部署架构（`deploy/svc-plus/`）

`xworkmate-app` 仓库中维护了三个完全解耦的远端服务部署包（每个服务独立持有 `docker-compose.yml`、`Caddyfile` 与 `k8s/{deployment,service,ingress,externalsecret,kustomization}.yaml`，支持独立发布、扩缩容与回滚）：

| 服务 | 域名 | 上游仓库 | 核心职责 | 容器端口 | 鉴权模型 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bridge** | `bridge.svc.plus` | `xworkmate-bridge` | 面向客户端的统一 ACP WebSocket/JSON-RPC 控制面（`/acp`、`/acp/rpc`）、无状态 Accounts 会话代理与 QMD 上下文代理 | `8787/tcp` | `Authorization: Bearer <BRIDGE_AUTH_TOKEN>`，经 `accounts.svc.plus/api/internal/bridge/credentials/introspect` 校验 |
| **AI Desktop** | `ai-desktop.svc.plus` | `xworkmate-remote-desktop` | Xvfb + GStreamer H.264 WebRTC 远端桌面与 CUA 操控 API（`/api/v1/desktop/*`、`/api/v1/devices/register`） | `8090/tcp` + `50000-50050/udp` | 浏览器会话支持 `xc_session` Cookie；Agent/CUA API **强制 Bearer Token**（拒绝仅 Cookie 请求）；DNS 需关闭阻断 UDP 的代理 |
| **MausBot** | `mausbot.svc.plus` | `OpenMausBot` | 多 Bot 群聊、`@mention` 轮次调度与人机审批暂停后端 | `3100/tcp`（内网） | 边缘 Caddy/Traefik `forward_auth` 校验 `accounts.svc.plus` 会话或 Bearer，剥离伪造 `X-Account-*` 头并注入可信身份与内部代理密钥 |

### HashiCorp Vault KV v2 凭据路径规范（ESO）

遵循 `prod-k3s-v6` 集群的 Vault OIDC/JWT 规范（`https://vault.svc.plus`），所有清单仅引用 `ExternalSecret`，严禁硬编码密钥：

- `kv/data/CICD/domains/svc.plus` -> `tls_fullchain_pem_b64`, `tls_key_pem_b64`
- `kv/data/prod/xworkmate/bridge` -> `BRIDGE_ACCOUNTS_SERVICE_TOKEN`, `INTERNAL_SERVICE_TOKEN`, `BRIDGE_QMD_INGEST_TOKEN`, `BRIDGE_QMD_MCP_TOKEN`
- `kv/data/prod/xworkmate/ai-desktop` -> `XRD_TOKEN`, `XRD_ICE_SERVERS`
- `kv/data/prod/xworkmate/mausbot` -> `MAUSBOT_INTERNAL_API_TOKEN`, `OPENAI_API_KEY`, `MAUSBOT_SESSION_SIGNING_SECRET`

> [!IMPORTANT]
> 三大远端服务的部署清单当前处于**交付基线已校验（Compose / Kustomize / YAML 语法通过）**状态；生产上线变更需按运维审批流程独立执行，不得在客户端发布流水线中顺带触发远端服务部署。

---

## 四、`@ai-workspace-lab/dsh-dbot-mausbot` 集成契约摘要

针对后续通过 `dsh-dbot` 接入 `mausbot.svc.plus` 的 **Bot 团队**场景（详见 `xworkmate-app` 仓库 `dsh-distro/docs/dsh-dbot-mausbot-contract.md`）：

1. **状态机**：`SIGNED_OUT_LOCKED` -> `AUTHENTICATING` -> `CONNECTED` <-> `DEGRADED_RECONNECTING`；任何 `401/403` 或主动登出立即退回 `SIGNED_OUT_LOCKED` 并清空内存缓存与待审批卡片。
2. **传输协议**：主通道 `wss://mausbot.svc.plus/ws`（Upgrade 握手携带 `Authorization: Bearer`，禁止 URL Query 传 Token），重连期降级至幂等 HTTP POST（携带 `clientRequestId` UUID v4）并通过 `after_seq` 重放增量事件。
3. **`@mention` 防循环护栏**：禁止 Bot 自提及触发递归；每轮跳数受 `hopCount < maxHops`（默认 `<= 4`）硬上限约束；支持 `[PASS]` 静默让渡与即时 `/stop` 中断。
4. **人机审批安全不变量（HITL）**：审批结果 `POST /api/v1/approvals/{approvalId}/answer` 严格校验归属用户，禁止 Bot 自审批；高危（`critical`）或只读房间禁止 `scope: "session"`；审批卡片严禁回显密钥明文；超时或登出自动 Fail-Closed 取消。
