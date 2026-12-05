# XConnect Web 与 APP 节点同步不一致（HK 节点缺失）根因分析与修复记录

- **日期**：2026-12-05
- **影响范围**：XConnect Plus 账号在 Web 用户中心与桌面/移动端 APP 之间的节点列表同步（具体表现为 HK 节点 `hk-xconnect-01.svc.plus` 在 Web 可见、APP 缺失，仅展示 `jp-xconnect-01.svc.plus` 与 `jp-xconnect-02.svc.plus`）
- **安全与脱敏声明**：本文档所有示例请求头、订阅 token、UUID 及账号上下文均已脱敏（`[REDACTED]` 或合成测试 ID），不包含任何真实用户凭据或生产密钥；修复过程未修改 `init.sh`，亦未放宽任何节点授权名单或用户套餐/配额。

---

## 一、现象与环境边界

### 1. 故障现象
- 同一 Plus 账号在 Web 用户中心的「获取 VLESS 连接」区域可以看到并选中 `hk-xconnect-01.svc.plus`，同时也能看到 `jp-xconnect-01.svc.plus`、`jp-xconnect-02.svc.plus`。
- 该账号的 APP 同步结果曾只显示两个日本节点，缺少香港节点 `hk-xconnect-01.svc.plus`。
- HK Agent 已启动并向 Xray 同步了 28 个客户端；但这只证明节点端配置已下发，不能单独证明 APP 已收到并接受对应订阅。

### 2. 环境边界说明
- 排查沙箱环境中无该特定 Plus 账号的登录凭据、无 `prod-k3s-v6` kubeconfig，且本机 `owl` 缺少转发签名凭据（`ft.OwlForwardSignatureUnavailable`），因此未直接在线回放该特定账号的实时响应体或直连集群内 `agents` 实时表。
- 下述根因定位均基于 `portal`、`accounts`、`xconnect-controller`、`xconnect-app`、`gitops` 现网源码、K3s/Flux GitOps 配置与公开边缘探测结果完成，并已通过单元测试与回归测试覆盖验证。

---

## 二、逐项定位与根因分析

### 1. Web 节点选择器数据来源（`portal`）
- Web 组件 `AccountPanels.tsx` 中的 `VlessConnectionCard` 通过 `account.tsx` 调用 `fetchAgentNodes.ts`，请求 Portal BFF `/api/agent-server/v1/nodes`（前端过滤条件：`open_to_users === true`、`pool_count > 0`、`region`、`address`）。
- 在 `prod-k3s-v6` 集群内（`services/prod-k3s-v6/web-saas-prod/helmrelease.yaml`），Portal BFF 将 `RUNTIME_AGENT_SERVER_URL` 直接转发到集群内 Go 服务：
  `http://web-saas-xconnect-controller.web-saas-prod.svc.cluster.local:80/api/agent-server/v1/nodes`。

### 2. APP 同步请求链路与版本字段（`xconnect-app`）
- `desktop_sync_service.dart` 在用户点击同步时先后发起以下请求：
  1. `GET https://accounts.svc.plus/api/auth/network-access`
  2. `GET https://accounts.svc.plus/api/account/usage/summary`
  3. `GET https://accounts.svc.plus/api/agent-server/v1/nodes`（该接口不传 `since_version` 参数；仅 `/api/auth/sync/config` 支持 `since_version`）
- 公开边缘实测 `curl -sI https://accounts.svc.plus/api/agent-server/v1/nodes` 返回：
  - `HTTP/2 401`
  - `server: cloudflare`
  - `x-fluxgate-upstream: cf_worker`
- 这表明 APP 的外网流量经由 `ingress-prod` 的 Fluxgate `@xconnect_dual` 路由（`fluxgate-helmrelease.yaml`），**优先命中 Cloudflare Worker（`xconnect-controller-edge`）**，而非直接命中集群内 Go 控制器。

### 3. Web 与 APP 上游分裂及 1 小时无失效缓存（核心根因）
1. **上游实现分裂**：
   - **Web（Portal BFF）**：在集群内直连 Go `web-saas-xconnect-controller`（进程内持有实时心跳注册表 `s.registry`）。
   - **APP（外网边缘）**：经 Fluxgate 命中 Cloudflare Worker `xconnect-controller-edge`（无进程内实时内存注册表，仅读取 Postgres `agents` 与 `node_health_snapshots`）。
2. **1 小时强缓存且无主动失效机制**：
   - Cloudflare Worker `workers/xconnect-controller-edge/src/agent_server.ts` 默认设置 `DEFAULT_NODES_TTL_SEC = 3600`（1 小时），并同时写入按边缘 PoP 隔离的 `caches.default` 与全局 `XCONNECT_CACHE_KV`（`freshUntil = now + 3600s`）。
   - 集群内 Go 服务在 `services/prod-k3s-v6/web-saas-prod/helmrelease.yaml` 中也配置了 `XCONNECT_NODES_CACHE_TTL: "1h"`（覆盖了 Go 默认 `0s`）。
   - 当 HK 节点刚刚上线或恢复健康时，如果 APP 在此之前曾同步过一次，边缘 Worker（或特定 Cloudflare PoP）会在整整 **1 小时** 内持续返回 `X-Cache: HIT` 的旧 2 个 JP 节点列表，而 Web 直连集群内 Go 控制器已经能够拿到 HK + 2 JP 节点。

### 4. APP 本地解析、去重与旧版配置恢复检查（`xconnect-app`）
- 检查 `desktop_sync_service.dart`、`xray_config_writer.dart` 与 `network_access_policy.dart`：
  - 当服务端响应包含 `hk-xconnect-01.svc.plus`（`region: hk`、`open_to_users: true`、`resource_class: plus`、`transport: xhttp`、`security: tls`）时，APP 的 JSON 解析、VLESS XHTTP 出站生成与 `managedNodeId` 去重逻辑均不会丢弃 HK 节点。
- **隐藏回归点**：在 `lib/services/vpn_config_service.dart` 的旧版磁盘配置文件恢复列表 `VpnConfig._regionalNodeCodes` 中遗漏了 `'hk'`（仅包含其他区域代码），在跨节点/旧配置文件兼容恢复路径下会漏识别香港节点。

### 5. HK Agent 状态报告与 DB 回退缺口（次级根因）
- 在 Cloudflare Worker `agent_server.ts` 的 `loadNodeSnapshotsFromDB` 与 Go `internal/agentserver/service.go` 的 `mergedStatusSnapshots` 中：
  - 当 `agents` 表已有该节点记录、但 `groups` 字段为空（`[]`），且 `node_health_snapshots` 报了 `pricing_group = "plus"` 时，`else` 分支未能回填 `resource:plus`。
  - 集群内 Go 控制器因内存 `s.registry` 持有静态凭据中的 `groups` 仍可正常识别；但边缘 Worker 仅读 DB，导致 Worker 将 HK 节点视为 `resourceClass = ""` 静默跳过，无法返回给 Plus 账号。
- 同时发现 Go `internal/agentserver/service.go` 在从 DB 心跳补齐未上报的内存节点条目时，漏设了 `existing.Report.Xray.Running = a.Healthy`。

---

## 三、修复方案与关联 PR

| 仓库 | PR / Commit | 修改文件 | 修复内容 |
| --- | --- | --- | --- |
| `ai-workspace-services/xconnect-controller` | [xconnect-controller#17](https://github.com/ai-workspace-services/xconnect-controller/pull/17) (`495654f`) | `workers/xconnect-controller-edge/src/agent_server.ts` | 1. 将 `DEFAULT_NODES_TTL_SEC` 从 `3600` 降至 `15`（保留 `DEFAULT_STALE_NODES_TTL_SEC = 86400` 作为上游故障兜底）。<br>2. 在 `loadNodeSnapshotsFromDB` 中补齐 `pricing_group` -> `resource:<pg>` 回退，避免 `groups = []` 时丢弃 HK `plus` 节点。 |
| `ai-workspace-services/xconnect-controller` | 同上 (`495654f`) | `internal/agentserver/service.go` | 1. 在 `mergedStatusSnapshots` 中同步补齐 `pricing_group` -> `resource:<pg>` 回退。<br>2. 从 DB 心跳补齐未上报的内存节点时同步设置 `existing.Report.Xray.Running = a.Healthy`。 |
| `ai-workspace-services/xconnect-controller` | 同上 (`495654f`) | `workers/xconnect-controller-edge/src/agent_server.test.ts`, `internal/agentserver/service_test.go` | 新增回归测试：验证 `groups = []` + `pricing_group = "plus"` 场景下 Plus 账号返回 HK + 双 JP，受限账号仍被过滤，且节点列表缓存 TTL 为 `15s`。 |
| `ai-workspace-infra/gitops` | [gitops#1094](https://github.com/ai-workspace-infra/gitops/pull/1094) (`9e86e5c`) | `services/prod-k3s-v6/web-saas-prod/helmrelease.yaml` | 将 `XCONNECT_NODES_CACHE_TTL` 从 `"1h"` 调整为 `"15s"`。 |
| `ai-workspace-xstream/xconnect-app` | [xconnect-app#365](https://github.com/ai-workspace-xstream/xconnect-app/pull/365) (`7217db6`) | `lib/services/vpn_config_service.dart`, `test/sync/entitlement_sync_test.dart` | 1. 在 `VpnConfig._regionalNodeCodes` 中补齐 `'hk'`。<br>2. 新增 `entitlement_sync_test.dart` 回归用例：验证 Plus 账号同步同时包含 `hk-xconnect-01.svc.plus` 与双 JP 节点，且受限账号（如 Free 套餐或 `allowPlus: false`）仍按现有权限规则过滤。 |

---

## 四、脱敏请求/响应摘要与复现步骤

### 1. 复现步骤
1. 使用一个包含 `plus` 节点访问权限的账号先在桌面/移动端 APP 触发一次同步（此时 HK 节点尚未就绪或 `agents.groups` 为空但 `node_health_snapshots.pricing_group = 'plus'`）。
2. HK 节点上线并向控制器上报健康心跳后，同一时间窗口内在 Web 用户中心「获取 VLESS 连接」下拉框可见 `hk-xconnect-01.svc.plus`、`jp-xconnect-01.svc.plus`、`jp-xconnect-02.svc.plus`。
3. 同一账号在 APP 再次点击同步，边缘请求命中 Cloudflare Worker 1 小时缓存或 DB `groups` 缺失分支，APP 仅收到 `jp-xconnect-01.svc.plus` 与 `jp-xconnect-02.svc.plus`。

### 2. 脱敏请求/响应摘要（修复后预期）

**请求（APP 桌面端同步）**
```http
GET /api/agent-server/v1/nodes HTTP/2
Host: accounts.svc.plus
Authorization: Bearer [REDACTED]
```

**响应（Plus 账号，脱敏示例）**
```http
HTTP/2 200
content-type: application/json
cache-control: private, max-age=15
x-fluxgate-upstream: cf_worker
x-cache: MISS
```
```json
{
  "nodes": [
    {
      "id": "hk-xconnect-01.svc.plus",
      "region": "hk",
      "entryPoint": "hk-xconnect-01.svc.plus",
      "openToUsers": true,
      "resourceClass": "plus",
      "healthy": true,
      "transport": "xhttp",
      "security": "tls"
    },
    {
      "id": "jp-xconnect-01.svc.plus",
      "region": "jp",
      "entryPoint": "jp-xconnect-01.svc.plus",
      "openToUsers": true,
      "resourceClass": "plus",
      "healthy": true,
      "transport": "xhttp",
      "security": "tls"
    },
    {
      "id": "jp-xconnect-02.svc.plus",
      "region": "jp",
      "entryPoint": "jp-xconnect-02.svc.plus",
      "openToUsers": true,
      "resourceClass": "plus",
      "healthy": true,
      "transport": "xhttp",
      "security": "tls"
    }
  ]
}
```
> 注：受限账号（如 Free 套餐 / 未开通 Plus 权限）请求同一接口时，服务端权限过滤与客户端 `NetworkAccessPolicy` 均保持原策略不变，仅返回其授权范围内的节点。

---

## 五、本地验证结果与发布后复检清单

### 1. 本地验证结果
- `xconnect-controller`：
  - `go test ./...` 全部通过（含 `internal/agentserver/service_test.go` 新增 HK `pricing_group` 回退与 `Xray.Running` 补齐测试）。
  - `workers/xconnect-controller-edge` 下 `npm test` 全部通过（`15/15`, `0 fail`）。
- `xconnect-app`：
  - `flutter analyze`：`No issues found!`
  - `flutter test test/sync/`：`+67: All tests passed!`（包含 Plus 账号 HK + 双 JP 同步回归与受限账号过滤验证）。

### 2. 发布后在线复检清单（PR 合入并部署 `xconnect-controller-edge` / `prod-k3s-v6` 后执行）
1. 使用真实 Plus 账号（请求头脱敏）分别对比：
   - Web BFF `/api/agent-server/v1/nodes`
   - 边缘 `GET https://accounts.svc.plus/api/agent-server/v1/nodes`
   确认两者均包含 `hk-xconnect-01.svc.plus`、`jp-xconnect-01.svc.plus`、`jp-xconnect-02.svc.plus`，且边缘响应缓存周期不超过 15 秒。
2. 使用受限账号（Free 套餐）复测同一接口与 APP 同步，确认不包含 `resourceClass = plus` 的 HK/JP 节点。
3. 在客户端（macOS / iOS / Android）点击同步，确认节点列表与 VLESS XHTTP 配置落盘均同时包含 HK 与两个 JP 节点。
