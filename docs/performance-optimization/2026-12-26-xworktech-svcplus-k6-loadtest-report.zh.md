---
title: xworktech.com 与 svc.plus 全链路只读压测报告（k6 · 100–500 VUs）
description: 基于 k6 v2.4.0 对 xworktech.com 与 svc.plus 执行 5 -> 100 -> 250 -> 500 并发在线用户的分阶段全链路只读压测，同步采集 prod-k3s-v6（2 vCPU / 3.8Gi RAM）与 PostgreSQL 18.7 遥测，定位 SSR 吞吐平台与容量边界。
slug: xworktech-svcplus-k6-loadtest-report-20261226
lang: zh
category: performance-optimization
tags:
  - performance
  - k6
  - load-testing
  - k3s
  - postgresql
  - edge-architecture
---

# xworktech.com 与 svc.plus 全链路只读压测报告（2026-12-26）

> **结论摘要**：在严格只读、模拟真实在线用户思考时间（`1–2s` think time）的阶梯压测下，`xworktech.com` 与 `svc.plus` 全链路在 **100 VUs（68.58 req/s）** 与 **250 VUs（95.05 req/s）** 两个阶段均实现 **0.00% 错误率、零 5xx、零 429、零 OOMKill、零新增 Pod 重启**。系统真实吞吐平台出现在 **~95 req/s**：压升至 **500 VUs** 时，共享 `2 vCPU` 的 `prod-k3s-v6` 节点出现明显 CPU 调度饱和（1 分钟负载峰值达 `6.09`），`web-saas-console-primary`（Next.js SSR）先触及 `500m` CPU 瓶颈，导致前端层 `p95` 升至 `12,121.7 ms`、整体客户端 15s 超时错误率为 **`9.64%`（757/7,852）**；与此同时，Go 核心服务（`accounts` / `billing`）中位延迟仍稳定在 **`293–328 ms`**，PostgreSQL 18.7 连接数仅占用 **`14/40`** 且缓存命中率维持 **`98.26%`**。

---

## 1. 背景与目标

本报告承接两项前置演进工作：

1. **云中立 Core + Edge 弹性架构规划（会话 `b992c0f7`）**：确立了 `core-services/`（Go + PostgreSQL 单写者）与 `edge-services/`（轻量边缘运行时 + 可插拔 Bindings）分层，以及面向 1C1G/2C4G 节点与混合云场景的 `Fluxgate`（Rust / Pingora）+ Cloudflare 边缘分流路线。
2. **产品面板与认证体验演进（会话 `34c43cf4`）**：`xconnect.svc.plus` 与 `console.svc.plus` 面板界面持续迭代，需要建立可量化的生产只读基线，评估当前单节点 `prod-k3s-v6` 在并发在线用户增长下的真实承压边界。

本次压测的验证目标：

- 验证 `xworktech.com`、`xconnect.svc.plus`、`console.svc.plus`、`accounts.svc.plus`、`billing.svc.plus` 在 **100 / 250 / 500 并发在线用户**下的端到端吞吐、延迟分布与错误特征。
- 区分 **Frontend SSR / 边缘入口**、**无状态 Go API**、**数据库读取接口（DB-backed）** 与 **边缘/控制器 fail-closed 鉴权探针** 四层表现，精准定位首个容量瓶颈。
- 对照压测前、峰值与恢复后的 `prod-k3s-v6` 宿主资源及 PostgreSQL 18.7 指标，输出可落地的短/中/长期优化与弹性卸载建议。

---

## 2. 测试拓扑、接口矩阵与安全边界

### 2.1 全链路压测拓扑

```mermaid
flowchart LR
    K6["k6 v2.4.0 (macOS 压测端)<br/>只读 HTTP GET · 1–2s Think Time"]
    Edge["边缘接入 / 反向代理<br/>(xworktech.com / *.svc.plus)"]
    Console["web-saas-console-primary<br/>(Next.js SSR · 152–191Mi)"]
    Accounts["web-saas-accounts-primary<br/>(Go · 18–20Mi)"]
    Billing["web-saas-billing-primary<br/>(Go · 16–18Mi)"]
    XConnCtrl["web-saas-xconnect-controller-primary<br/>(Go · 14–15Mi)"]
    PG[("PostgreSQL 18.7<br/>postgresql-pg18-0 · max_conn=40")]

    K6 -->|"frontend"| Edge
    K6 -->|"api"| Edge
    K6 -->|"db_backed"| Edge
    K6 -->|"edge_ctrl (预期 401)"| Edge
    Edge --> Console
    Edge --> Accounts
    Edge --> Billing
    Edge --> XConnCtrl
    Accounts --> PG
    Billing --> PG
```

### 2.2 接口矩阵（共 4 层、13 个只读端点）

| 层级（`layer`） | 接口标识（`endpoint`） | 方法与 URL | 预期状态码 | 探测意图 |
| :--- | :--- | :--- | :---: | :--- |
| `frontend` | `fe_xworktech_home` | `GET https://xworktech.com/` | `200` | 品牌主站首页渲染与边缘链路 |
| `frontend` | `fe_xconnect_home` | `GET https://xconnect.svc.plus/` | `200` | 产品主入口首页渲染 |
| `frontend` | `fe_xconnect_login` | `GET https://xconnect.svc.plus/login` | `200` | 登录页 SSR 与路由响应 |
| `frontend` | `fe_xconnect_register` | `GET https://xconnect.svc.plus/register` | `200` | 注册页 SSR 与路由响应 |
| `frontend` | `fe_console_ping` | `GET https://console.svc.plus/api/ping` | `200` | Console 服务运行态存活与 Node 调度 |
| `api` | `api_accounts_healthz` | `GET https://accounts.svc.plus/healthz` | `200` | `accounts` 健康检查 |
| `api` | `api_accounts_ping` | `GET https://accounts.svc.plus/api/ping` | `200` | `accounts` API 基础延迟 |
| `api` | `api_accounts_reg_policy` | `GET https://accounts.svc.plus/api/auth/registration-policy` | `200` | 公开注册策略读取 |
| `api` | `api_billing_ping` | `GET https://billing.svc.plus/api/ping` | `200` | `billing` API 基础延迟 |
| `db_backed` | `db_accounts_billing_plans` | `GET https://accounts.svc.plus/api/billing/plans` | `200` | 公开套餐目录（DB/缓存读取） |
| `db_backed` | `db_billing_readyz` | `GET https://billing.svc.plus/readyz` | `200` | `billing` 数据库就绪探测 |
| `edge_ctrl` | `edge_ctrl_nodes_401` | `GET https://accounts.svc.plus/api/agent-server/v1/nodes` | `401` | 控制器节点列表未鉴权 fail-closed |
| `edge_ctrl` | `edge_ctrl_session_401` | `GET https://accounts.svc.plus/api/auth/session` | `401` | 会话查询未鉴权 fail-closed |

> 说明：脚本全局配置 `http.setResponseCallback(http.expectedStatuses(200, 401))`，确保 `edge_ctrl` 探针按预期返回 `401` 时不被 `http_req_failed` 误报为故障；同时通过严格逐接口 `check()` 与 `strict_status_error_rate` 对每个端点的唯一期望状态码（`200` 或 `401`）进行精确校验。

### 2.3 安全边界与中止红线

- **严格只读**：100% `HTTP GET`，零 `POST/PUT/DELETE`，零账号注册/登录爆破，零数据写入。
- **零凭据 / 零敏感信息**：脚本与报告不包含任何 API Key、Token、Cookie、密码、UUID 或生产主机公网 IP。
- **模拟真实在线节奏**：每轮迭代从 4 个层级各随机请求 1 个只读接口（Smoke 阶段遍历全部 13 个端点），迭代间插入 `sleep(1 + Math.random())`（`1–2s` think time），单请求超时 `15s`。
- **自动中止红线**：任意阶段触发以下任一条件立即中止并记录天花板：
  1. `prod-k3s-v6` 可用内存 `< 200 Mi`；
  2. Kubernetes 节点变为 `NotReady`；
  3. 单阶段 `strict_status_error_rate >= 30%`（`delayAbortEval: 20s`）。

本次压测全程**未触发**上述中止红线。

---

## 3. 分阶段压测结果总表

测试环境：`k6 v2.4.0`（连接复用开启，`discardResponseBodies: true`），执行时间窗口 `2026-12-25T16:08:50Z` – `2026-12-25T16:13:47Z`（北京时间 `2026-12-26 00:08` – `00:13`）。

| 阶段 | 负载曲线 | 总请求数 | 吞吐 (RPS) | 成功率 | 严格错误率 | `200` | `401` | `429` | `5xx` | NetErr (15s 超时) | avg (ms) | p50 (ms) | p90 (ms) | p95 (ms) | p99 (ms) | max (ms) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Smoke (5 VUs)** | 10s | 52 | 2.44 | 100.00% | **0.00%** (0) | 44 | 8 | 0 | 0 | 0 | 512.0 | 306.7 | 1,044.0 | 1,294.1 | 1,449.6 | 1,563.9 |
| **Stage 1 (100 VUs)** | 15s↑ + 30s稳态 + 5s↓ | 3,656 | 68.58 | 100.00% | **0.00%** (0) | 2,742 | 914 | 0 | 0 | 0 | 613.0 | 297.8 | 1,335.6 | 2,001.2 | 2,924.5 | 10,186.2 |
| **Stage 2 (250 VUs)** | 15s↑ + 30s稳态 + 5s↓ | 5,520 | **95.05** | 100.00% | **0.00%** (0) | 4,140 | 1,380 | 0 | 0 | 0 | 1,328.6 | 324.4 | 4,981.0 | 6,959.2 | 8,167.6 | 10,938.7 |
| **Stage 3 (500 VUs)** | 20s↑ + 30s稳态 + 10s↓ | 7,852 | **94.95** | 90.36% | **9.64%** (757) | 5,165 | 1,930 | 0 | 0 | 757 | 1,196.8 | 324.0 | 2,692.6 | 6,203.6 | 12,343.9 | 14,585.1 |

关键观察：

- **吞吐量在 250 VUs 即进入平台期**：`250 VUs` 为 `95.05 req/s`，并发翻倍至 `500 VUs` 后吞吐停留在 `94.95 req/s`，不再增长，符合典型 CPU/调度队列饱和特征。
- **零服务端应用层崩溃**：四个阶段累计 **17,080 次请求**，`429` 与 `5xx` 均为 **0**；500 VUs 阶段的 757 次失败全部为客户端 `status=0`（15s 超时/网络队列丢包），并非 Go 或 PostgreSQL 返回异常状态码。
- **长尾延迟集中于前端层**：500 VUs 的整体 `p50` 仍仅为 `324.0 ms`（与 250 VUs 的 `324.4 ms` 几乎一致），但 `p99` 飙升至 `12,343.9 ms`（+51.1% vs 250 VUs）。

---

## 4. 分层明细与热点定位

### 4.1 四层延迟与错误率对照

| 阶段 | 层级 | 请求数 | 错误率 (失败数) | avg (ms) | p50 (ms) | p90 (ms) | p95 (ms) | p99 (ms) | max (ms) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Smoke (5 VUs)** | `frontend` | 20 | 0.00% (0) | 799.7 | 741.1 | 1,338.8 | 1,350.9 | 1,521.3 | 1,563.9 |
| **Smoke (5 VUs)** | `api` | 16 | 0.00% (0) | 306.0 | 283.4 | 375.9 | 412.8 | 481.0 | 498.0 |
| **Smoke (5 VUs)** | `db_backed` | 8 | 0.00% (0) | 428.2 | 287.8 | 827.3 | 918.2 | 990.9 | 1,009.1 |
| **Smoke (5 VUs)** | `edge_ctrl` | 8 | 0.00% (0) | 288.4 | 283.1 | 306.8 | 316.2 | 323.7 | 325.6 |
| **100 VUs** | `frontend` | 914 | 0.00% (0) | 1,298.9 | 1,069.9 | 2,374.4 | 2,866.4 | 3,769.3 | 10,186.2 |
| **100 VUs** | `api` | 914 | 0.00% (0) | 411.6 | 280.7 | 848.9 | 1,034.7 | 1,379.2 | 2,597.6 |
| **100 VUs** | `db_backed` | 914 | 0.00% (0) | 399.2 | 289.8 | 759.3 | 978.8 | 1,449.4 | 2,421.0 |
| **100 VUs** | `edge_ctrl` | 914 | 0.00% (0) | 342.2 | 285.0 | 400.7 | 755.9 | 1,175.1 | 1,731.5 |
| **250 VUs** | `frontend` | 1,380 | 0.00% (0) | 3,937.6 | 3,726.6 | 7,732.5 | 8,066.4 | 8,917.9 | 10,938.7 |
| **250 VUs** | `api` | 1,380 | 0.00% (0) | 463.0 | 292.4 | 970.1 | 1,209.4 | 2,370.8 | 4,518.1 |
| **250 VUs** | `db_backed` | 1,380 | 0.00% (0) | 519.2 | 312.2 | 1,062.6 | 1,374.2 | 2,510.2 | 8,066.9 |
| **250 VUs** | `edge_ctrl` | 1,380 | 0.00% (0) | 394.5 | 298.1 | 752.1 | 940.9 | 1,449.9 | 4,560.9 |
| **500 VUs** | `frontend` | 1,964 | **19.96%** (392) | 3,410.1 | 1,802.6 | 10,493.0 | **12,121.7** | 13,381.7 | 14,585.1 |
| **500 VUs** | `api` | 1,964 | **9.73%** (191) | 417.0 | 294.8 | 874.9 | 1,108.1 | 2,278.8 | 4,698.1 |
| **500 VUs** | `db_backed` | 1,962 | **7.24%** (142) | 493.5 | 312.4 | 1,033.4 | 1,343.9 | 2,626.7 | 6,796.0 |
| **500 VUs** | `edge_ctrl` | 1,962 | **1.63%** (32) | 465.3 | 309.2 | 927.8 | 1,209.9 | 2,180.1 | 5,102.1 |

分层对比结论非常清晰：

- **`frontend` 是绝对主瓶颈**：在 250 VUs 时 `frontend` 中位延迟已从 `1,069.9 ms` 飙升至 `3,726.6 ms`（3.48×），500 VUs 时贡献了全链路超过一半的超时（**392 / 757，占比 51.8%**）。
- **Go 核心服务与 DB 读取极其稳健**：从 100 VUs 到 500 VUs（5 倍并发），`api`、`db_backed`、`edge_ctrl` 的 `p50` 始终保持在 **`280–312 ms`**（主要包含跨境网络 RTT），说明 Go 服务本身远未触及自身并发上限。

### 4.2 500 VUs 单接口热点排序（按错误率降序）

| 接口标识 | 层级 | 错误率 (失败/总数) | avg (ms) | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `fe_console_ping` | `frontend` | **30.95%** (121/391) | 3,334.2 | 1,671.8 | 11,421.5 | 12,338.7 | 13,033.1 |
| `fe_xworktech_home` | `frontend` | **22.28%** (86/386) | 1,307.8 | 1,047.2 | 3,300.0 | 7,416.3 | 10,469.0 |
| `fe_xconnect_login` | `frontend` | **17.12%** (69/403) | 5,098.2 | 4,044.6 | **13,026.9** | 13,696.4 | 13,826.0 |
| `fe_xconnect_home` | `frontend` | **16.00%** (60/375) | 1,419.6 | 1,188.1 | 3,248.1 | 5,765.4 | 13,284.5 |
| `api_billing_ping` | `api` | **14.84%** (73/492) | 407.7 | 293.9 | 1,162.6 | 1,842.9 | 3,279.1 |
| `fe_xconnect_register` | `frontend` | **13.69%** (56/409) | 5,628.5 | 4,566.7 | **13,199.6** | 13,632.7 | 14,585.1 |
| `db_billing_readyz` | `db_backed` | **10.83%** (106/979) | 458.1 | 302.5 | 1,284.6 | 2,525.9 | 4,704.6 |
| `api_accounts_ping` | `api` | **8.82%** (44/499) | 418.7 | 294.5 | 1,084.2 | 2,281.4 | 4,698.1 |
| `api_accounts_healthz` | `api` | **8.30%** (43/518) | 415.1 | 294.3 | 1,050.1 | 2,189.9 | 4,623.8 |
| `api_accounts_reg_policy` | `api` | **6.81%** (31/455) | 427.3 | 295.8 | 1,092.3 | 1,881.2 | 4,663.2 |
| `db_accounts_billing_plans` | `db_backed` | **3.66%** (36/983) | 528.7 | 322.0 | 1,431.4 | 2,801.7 | 6,796.0 |
| `edge_ctrl_session_401` | `edge_ctrl` | **1.76%** (17/966) | 408.7 | 293.1 | 1,010.6 | 1,955.7 | 4,737.2 |
| `edge_ctrl_nodes_401` | `edge_ctrl` | **1.51%** (15/996) | 520.1 | 327.7 | 1,397.3 | 2,177.0 | 5,102.1 |

> 注意：`fe_xconnect_login` 与 `fe_xconnect_register` 在 500 VUs 时平均延迟高达 `5.1–5.6 s`、`p95` 超过 `13 s`；而同属于 `console` Pod 服务的 `fe_console_ping` 错误率最高（`30.95%`），直接印证单实例 Node.js 事件循环被 SSR 页面渲染阻塞后连轻量 API 路由也会同步排队饿死。

---

## 5. `prod-k3s-v6` 与 PostgreSQL 18.7 实测遥测对照

宿主规格：`prod-k3s-v6`（**2 vCPU / 3.8Gi RAM（`3925Mi`） / 1.5Gi Swap（`1535Mi`）**），运行 `web-saas-prod` 与 `postgresql-prod`（PostgreSQL 18.7，`max_connections = 40`）。

| 快照阶段 | Load (1m) | Node CPU | Node Mem (`top`) | 可用内存 (`available`) | Swap 已用 | `console` Pod | `accounts` Pod | `billing` Pod | `xconnect-ctrl` Pod | PG 18.7 Pod | PG 连接数 (`max=40`) | `account` 库缓存命中率 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 1.03 | 293m (14%) | 2,870Mi (73%) | 788Mi | 197Mi | 2m / 152Mi | 1m / 18Mi | 4m / 16Mi | 2m / 14Mi | 17m / 193Mi | 13 / 40 | 98.3196% |
| `smoke` (5 VU) | 0.81 | 460m (23%) | 2,886Mi (73%) | 715Mi | 196Mi | 15m / 152Mi | 3m / 18Mi | 3m / 16Mi | 3m / 14Mi | 31m / 193Mi | 13 / 40 | 98.3201% |
| `100vu_peak` | 2.52 | 1,029m (51%) | 2,893Mi (73%) | 724Mi | 196Mi | 323m / 174Mi | 37m / 19Mi | 9m / 17Mi | 4m / 14Mi | 23m / 193Mi | 14 / 40 | 98.3218% |
| `100vu_post` | 2.43 | 895m (44%) | 2,910Mi (74%) | 747Mi | 215Mi | 436m / 184Mi | 31m / 20Mi | 34m / 17Mi | 7m / 15Mi | 78m / 196Mi | 14 / 40 | 98.2552% |
| `250vu_peak` | 2.24 | 1,276m (63%) | 2,847Mi (72%) | 710Mi | 209Mi | **500m / 191Mi** | 42m / 20Mi | 32m / 17Mi | 2m / 14Mi | 73m / 201Mi | 14 / 40 | 98.2571% |
| `250vu_post` | 2.07 | **1,420m (71%)** | 2,899Mi (73%) | 716Mi | 210Mi | 479m / 189Mi | 49m / 20Mi | 43m / 18Mi | 6m / 14Mi | 73m / 201Mi | 14 / 40 | 98.2575% |
| `500vu_peak` | **6.09** | 873m (43%) | 2,887Mi (73%) | 651Mi | 214Mi | 402m / 189Mi | 40m / 20Mi | 22m / 18Mi | 2m / 14Mi | 30m / 202Mi | 14 / 40 | 98.2599% |
| `500vu_post` | — | — | — | — | — | — | — | — | — | — | — | — |
| `recovery` (+15s) | 2.43 | 495m (24%) | 2,842Mi (72%) | 622Mi | 229Mi | 14m / 173Mi | 1m / 20Mi | 3m / 18Mi | 3m / 14Mi | 14m / 200Mi | 14 / 40 | 98.2616% |

遥测异常与稳定性说明：

- **`500vu_post` 瞬时 SSH 握手超时**：在 500 VUs 刚结束时（`2026-12-25T16:13:16Z`），只读采集脚本遭遇一次瞬时 SSH banner exchange 超时，表明 2 vCPU 在峰值刚结束时仍处于高调度队列状态；约 `25s` 后（`16:13:41Z`）执行 `recovery` 采集即完全恢复正常。
- **Pod 重启增量 = 0**：压测前至恢复后所有业务与数据库 Pod 均保持 `Running` 且 `Ready=true`；`web-saas-xconnect-controller-primary` 历史重启计数为 `1`（基线已存在，压测全程未变），其余所有 Pod（含 `console`、`accounts`、`billing`、`postgresql-pg18-0`）重启数始终为 `0`。
- **内存与 Swap 表现可控**：节点 `available` 内存从 `788 Mi` 轻微波动至 `622 Mi`（距 `200 Mi` 中止红线仍有 `422 Mi` 余量）；Swap 从 `197 Mi` 微增至 `229 Mi`（+32 Mi），无雪崩式换页或 OOMKill。

> [!NOTE]
> `500vu_peak` 时刻 `kubectl top` 采样的 Node CPU（`873m`）反而低于 `250vu_post`（`1,420m`），这符合 Metrics Server 采样窗口滞后 + 500 VUs 下连接超时与 `load average 6.09` 导致的内核调度争用现象。判断 CPU 瓶颈应同时参考 `load average`、`console` Pod 的 `500m` CPU 平台以及 `p95/p99` 断崖劣化。

---

## 6. 瓶颈定位与容量建议

### 6.1 根因定位

1. **首要瓶颈：单副本 `web-saas-console-primary`（Next.js SSR）CPU 饱和**。在 250 VUs 时已打满 `500m` CPU，导致单线程 Node.js 事件循环被 SSR 阻塞，`fe_xconnect_login` / `fe_xconnect_register` 与 `fe_console_ping` 同步排队至 `11–13 s`。
2. **次要瓶颈：共享 2 vCPU 宿主调度争用**。`accounts`、`billing`、`console`、`postgresql-pg18-0` 与 `cloudflared-pg-tunnel` 共处同一台 `2 vCPU / 3.8Gi` 节点，500 VUs 时 `load avg` 升至 `6.09`（> 3× 核心数），造成连带的网络层超时与 SSH 瞬时抖动。
3. **非瓶颈确认**：Go 核心 API 内存仅 `14–20 Mi`、CPU 峰值 `22–49m`；PostgreSQL 18.7 连接数稳定在 `14/40`（`idle=7 / null/bg=6 / active=1`），`account` 库缓存命中率高达 `98.26%`，短期内数据库远未达到容量上限。

### 6.2 容量边界结论

| 并发在线等级 | 当前 `prod-k3s-v6`（2C3.8G 单节点）表现 | 建议运行策略 |
| :--- | :--- | :--- |
| **≤ 100 VUs（~69 req/s）** | 稳态运行，0% 错误率，API `p95 ~1.0s`，前端 `p95 ~2.9s` | **安全舒适区**，可直接承载日常线上流量 |
| **100–250 VUs（~95 req/s）** | 0% 错误率，但前端 `p95` 劣化至 `8.1s`，CPU 接近饱和 | **预警区**，需开启静态化/边缘缓存并准备卸载 |
| **≥ 500 VUs（~95 req/s 平台）** | 前端超时 `19.96%`、整体超时 `9.64%`，`load avg 6.09` | **超载区**，禁止无边缘缓存/弹性副本情况下硬扛 |

### 6.3 分阶段优化建议

| 周期 | 优化项 | 具体措施 | 预期收益 |
| :--- | :--- | :--- | :--- |
| **短期（1–2 周）** | 静态页面边缘缓存与 SSR 减负 | 将 `xworktech.com/`、`xconnect.svc.plus/`、`login`、`register` 等可公开缓存页面配置 Cloudflare Edge Cache / SSG/ISR（设置合理 `s-maxage` + `stale-while-revalidate`），并将纯存活探测 `/api/ping` 移出重型 SSR 渲染进程 | 卸载 **70%+** 重复 SSR CPU 消耗，释放 `console` 事件循环，将 `prod-k3s-v6` 有效在线容量提升至 **250–500+ VUs** |
| **短期（1–2 周）** | K3s 资源隔离与告警阈值 | 为 `web-saas-console-primary` 配置明确的 CPU request/limit 与 Liveness/Readiness 探针解耦（避免事件循环抖动引发误杀）；在监控中增加 `node load > 3.0` 与 `console p95 > 2s` 告警 | 消除 SSR 抖动对 Go API 与控制面 SSH 运维通道的连带影响 |
| **中期（1–2 月）** | 落位 `edge-services/` 与 `Fluxgate` 分流 | 按 `b992c0f7` 规划推进 `Fluxgate`（Rust/Pingora，冷启动 `~5.4 MiB`）+ Cloudflare Workers 边缘前置静态与公开读取；对 `GET /api/billing/plans` 与 `/api/auth/registration-policy` 增加短期内存/KV 缓存 | 静态与只读配置类请求零回源或微秒级命中，单节点内存与 CPU 余量显著扩大 |
| **中期（1–2 月）** | PG 连接池治理与读写隔离 | 在真实写入与鉴权流量上升前引入 PgBouncer 交易级连接池，按服务拆解连接预算（防止 40 连接被突发长查询占满），保留 `postgresql-pg18-0` 单写者边界 | 在多副本扩展时依然维持可控的 PG 连接数与 `>98%` 缓存命中率 |
| **长期（季度级）** | 混合弹性卸载（Cloud Run / HPA） | 保持核心控制面与 PG 单写者运行在自托管节点；为 `console` 与无状态只读 API 配置 HPA 或突发 Cloud Run 副本卸载，结合 `Fluxgate` 有序回退链与 UTC `daily_budget` 实现成本可控的波峰弹性 | 无痛承接 **500–2,000+ VUs** 活动波峰，同时控制常驻基础设施成本 |

---

## 7. 复现方式

所有原始脚本与结果汇总均严格保持零凭据、零硬编码密钥、零写入。

### 7.1 阶梯式压测脚本摘要（`k6_fullchain_xworktech_svcplus.js`）

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

// 仅放行预期状态码 200 与 401（fail-closed 探针），逐端点通过 check() 严格校验
http.setResponseCallback(http.expectedStatuses(200, 401));

export const options = {
  stages: PROFILES[__ENV.MODE || 'smoke'].stages, // smoke | stage100 | stage250 | stage500
  summaryTrendStats: ['avg', 'min', 'med', 'p(90)', 'p(95)', 'p(99)', 'max'],
  discardResponseBodies: true,
  noConnectionReuse: false,
  thresholds: {
    strict_status_error_rate: [{ threshold: 'rate<0.30', abortOnFail: true, delayAbortEval: '20s' }],
  },
};

export default function () {
  // 每轮迭代按 4 层各发起 1 次只读 GET，并模拟真实在线思考时间 1-2s
  hit(pickOne(BY_LAYER.frontend));
  hit(pickOne(BY_LAYER.api));
  hit(pickOne(BY_LAYER.db_backed));
  hit(pickOne(BY_LAYER.edge_ctrl));
  sleep(1 + Math.random());
}
```

### 7.2 分阶段运行命令

```bash
# 1. Smoke 冒烟校验（5 VUs, 10s，遍历全部 13 个端点）
k6 run -e MODE=smoke -e SUMMARY_PATH=./summary_smoke.json k6_fullchain_xworktech_svcplus.js

# 2. Stage 1（100 VUs: 15s↑ + 30s稳态 + 5s↓）
k6 run -e MODE=stage100 -e SUMMARY_PATH=./summary_100vu.json k6_fullchain_xworktech_svcplus.js

# 3. Stage 2（250 VUs: 15s↑ + 30s稳态 + 5s↓）
k6 run -e MODE=stage250 -e SUMMARY_PATH=./summary_250vu.json k6_fullchain_xworktech_svcplus.js

# 4. Stage 3（500 VUs: 20s↑ + 30s稳态 + 10s↓）
k6 run -e MODE=stage500 -e SUMMARY_PATH=./summary_500vu.json k6_fullchain_xworktech_svcplus.js
```

### 7.3 后续 60 分钟耐力测试（Soak）准备

为进一步验证长时间运行下的内存泄漏、Swap 爬坡与鉴权链路稳定性，本次同步沉淀了未执行的 60 分钟 macOS Soak 脚本套件（使用 `caffeinate -dimsu` 防休眠，每 5 分钟只读采样 `prod-k3s-v6` 与 PG 18.7，支持 `avail RAM < 200Mi` 或 `err > 20%` 自动中止）：

- 场景 A（始终开启）：公开只读链路（安全稳态曲线：`100 VUs` 稳态 + 3 次轻波峰至 `200 VUs`）。
- 场景 B（按需开启）：通过本地最小权限环境文件（如 `chmod 600 ~/K6_TEST_ENV`）在运行时注入 `K6_TEST_EMAIL` / `K6_TEST_PASSWORD`（可选 `K6_AUTH_VUS=10` / `K6_LOGIN_RPS=1`），启用低频登录与鉴权只读链路遍历，绝不硬编码、落盘或记录凭据。

---

## 8. 与「macOS Chaos Mesh + GitOps + 观测云 + 手机端审批刹车」联动演练

本报告沉淀的阶梯压测与 60 分钟 macOS Soak 套件，可与 **`16698aac-3268-4a79-9f85-da84dbd894ee`** 的独立开发观察者实践（macOS Chaos Mesh + GitOps 存规则 + 观测云 + 手机端审批刹车）直接串联，形成**「流量注入 × 故障注入 × 实时观测 × 自动熔断 × 人工刹车」**闭环：

```mermaid
flowchart LR
  MacK6["macOS k6 Soak (caffeinate)\n100 -> 200 VUs + 1 RPS Auth"] --> Edge["xworktech.com / svc.plus\n(CF Edge + Fluxgate + K3s)"]
  Chaos["macOS Chaos Mesh\n延迟 / 丢包 / Pod 故障规则"] -.->|GitOps 声明| Edge
  GitOps["shipyard-platform/gitops\n阈值 / 探针 / 混沌规则真源"] --> Chaos
  Edge -->|OTel 0.1 采样 / 过滤探针| Collector["observability-otel-collector\n(prod-k3s-v6)"]
  Collector --> Guance["观测云 (Guance Cloud)\nAPM 拓扑 + p95 + 错误率"]
  Guance -->|命中告警阈值| Brake["自动熔断 (ABORT_REASON)\n+ 手机端审批刹车"]
  MacK6 -.->|avail RAM < 200Mi / err > 20%| Brake
```

### 联动演练建议（低风险、零生产写入）

1. **流量 × 故障双维叠加**：在 `100 VUs` 安全舒适区（`0%` 错误率）叠加 Chaos Mesh 网络延迟/丢包或单副本故障注入，验证 `Fluxgate` 回退、Cloudflare 边缘缓存兜底与 Go API `p50/p95` 抖动收敛速度；严禁在 `>= 500 VUs` 未减负前叠加混沌故障。
2. **规则统一进 GitOps**：把本次验证的红线（`avail RAM < 200Mi`、`err > 20%`、`node load > 3.0`、`console p95 > 2s`）、OTel `0.1` 可配置采样率与 Chaos Experiment 声明收敛到 `shipyard-platform/gitops`，避免散落本地临时命令。
3. **观测云统一盯盘**：演练期直接依赖 `observability-otel-collector` → 观测云（`gitops#1315/#1317` 已通，合并 `gitops#1318` 后补全 `accounts`/`billing`/`xconnect-controller` 拓扑连线）观察 SSR `500m` CPU 饱和、Span 错误率与依赖链路，保持 `prod-k3s-v6` 零重型分析服务端内存负担。
4. **自动熔断 + 手机端审批刹车**：命中安全红线时先由脚本/告警自动停流或触发 Flagger 回滚；如需放开 `500 VUs`、调整 PG 连接池上限或扩大故障面，必须经手机端审批确认后放行。

---

## 9. 60 分钟 macOS 持续压测实测结果（Soak · 含认证复杂链路）

- **执行时间窗**：`2026-12-25T16:15:55Z` ~ `2026-12-25T17:16:31Z`（`1h0m13s` 有效压测，`k6_rc=0`，`caffeinate -dimsu` 防休眠）
- **负载模型**：公开只读（`100 VUs` 稳态 + 3 次轻波峰至 `200 VUs`）+ `auth_readonly_journey`（`10 VUs`，8 接口只读用户旅程）+ `login_churn`（`1.00 iters/s` 限流探测）；测试凭据仅经本地 `chmod 600 ~/K6_TEST_ENV` 注入进程环境，零落盘、零日志输出。
- **总体指标**：总请求 **`379,221`**（均速 **`104.96 req/s`**），`avg=883.7ms` / `p50=417.8ms` / `p90=1,728.5ms` / `p95=3,281.3ms` / `p99=6,149.9ms` / `max=15,002.4ms`。
- **状态码分布**：`200`: `283,362` · `401`（预期 fail-closed）: `90,815` · **`5xx`: `0`** · `429`（登录限流保护）: `3,481` · `4xx_other`: `1,545` · `neterr`（15s 超时）: `18`；全程 **`0` OOMKill、`0` 中断迭代、`0` 新增 Pod 重启**。

### 9.1 60 分钟分层明细

| 层级 | 请求数 | 错误率 | avg (ms) | p50 (ms) | p95 (ms) | p99 (ms) | max (ms) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `frontend` | 90,815 | **0.02%**（17） | 1,851.7 | 1,244.1 | 5,304.4 | 6,650.6 | 15,002.4 |
| `api` | 90,815 | **0.00%**（0） | 387.9 | 290.6 | 984.2 | 1,182.4 | 7,108.9 |
| `db_backed` | 90,815 | **0.00%**（0） | 692.3 | 531.8 | 1,544.3 | 2,149.4 | 7,742.8 |
| `edge_ctrl` | 90,815 | **0.00%**（0） | 371.9 | 296.3 | 854.3 | 1,177.2 | 6,996.7 |
| `auth_chain`（10 VUs / 8 接口） | 12,360 | **12.51%**（1,546） | 2,727.0 | 1,260.2 | 8,829.4 | 10,716.3 | 15,002.3 |
| `auth_login`（`1 RPS` 限流验证） | 3,601 | **96.67%**（3,481× `429`） | 379.2 | 292.0 | 858.4 | 1,460.2 | 2,574.6 |

### 9.2 每 5 分钟遥测采样（`prod-k3s-v6` & PG 18.7）

| 时间点 | 可用内存 | Swap 已用 | Load (1m) | `console` | `accounts` | `billing` | `postgresql-pg18-0` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 664Mi | 216Mi | 0.72 | 5m / 173Mi | 1m / 18Mi | 4m / 17Mi | 18m / 199Mi |
| `t+5m` | 593Mi | 233Mi | 8.98 | 418m / 189Mi | 80m / 21Mi | 40m / 19Mi | **300m** / 250Mi |
| `t+10m` | 618Mi | 230Mi | 15.69 | 379m / 194Mi | 82m / 21Mi | 35m / 19Mi | **300m** / 251Mi |
| `t+15m` | 539Mi | 303Mi | 19.28 | 497m / 202Mi | 112m / 21Mi | 39m / 19Mi | **300m** / 233Mi |
| `t+20m` | 565Mi | 239Mi | 14.12 | 319m / 199Mi | 59m / 20Mi | 43m / 19Mi | 288m / 227Mi |
| `t+25m` | 565Mi | 252Mi | 13.66 | 362m / 201Mi | 69m / 20Mi | 41m / 19Mi | **301m** / 223Mi |
| `t+30m` | **499Mi** | 270Mi | **19.91** | 481m / 205Mi | 91m / 21Mi | 40m / 19Mi | **300m** / 267Mi |
| `t+35m` | 524Mi | 248Mi | 10.79 | 370m / 207Mi | 79m / 19Mi | 41m / 19Mi | **300m** / 240Mi |
| `t+40m` | 532Mi | 215Mi | 11.66 | 367m / 205Mi | 74m / 21Mi | 38m / 19Mi | 298m / 257Mi |
| `t+45m` | 555Mi | 295Mi | 10.75 | 487m / 213Mi | 89m / 21Mi | 43m / 19Mi | **300m** / 254Mi |
| `t+50m` | 553Mi | 273Mi | 15.19 | 346m / 207Mi | 78m / 21Mi | 42m / 18Mi | **300m** / 220Mi |
| `t+55m` | 580Mi | 290Mi | 9.29 | 328m / 207Mi | 70m / 21Mi | 42m / 19Mi | **300m** / 227Mi |
| `recovery` | 632Mi | 241Mi | 3.79 | 26m / 167Mi | 14m / 20Mi | 4m / 18Mi | 110m / 206Mi |

### 9.3 60 分钟耐力核心发现

1. **无内存泄漏、零 `5xx`**：1 小时 `379,221` 请求后内存回落至 `632Mi`（`console` 回落至 `167Mi`，`accounts` `20Mi`，`billing` `18Mi`，`postgresql-pg18-0` `206Mi`），Swap 仅波动 `+25Mi`（`216Mi → 241Mi`）。
2. **PostgreSQL `300m` CPU 上限成为复杂认证读链新瓶颈**：叠加 `10 VUs` 的 8 步认证读链路后，`postgresql-pg18-0` 几乎全程顶在 **`300m`** CPU Limit 上，带动 `load avg` 升至 `9–19.9`（恢复后回落至 `3.79`）。建议后续评估放宽 PG CPU Limit 并排查高频鉴权读接口的缓存/索引命中。
3. **登录限流护栏符合预期**：`login_churn` 单 IP 放行 120 次后持续返回 `429`（`3,481 / 3,601`），未触发密码哈希 CPU 雪崩。
4. **`auth_chain` 存在 1 条固定 `4xx` 路径**：`4xx_other = 1,545`，恰好等于 `12,360 / 8 = 1,545`，建议后续核对 8 步认证链路中返回非 `200` 的具体路由契约。

---

## 10. 边缘缓存 + Fluxgate + Nginx Ping 微缓存改造前后压测对照（Phase 1）与 Phase 2 OpenNext 双活路线

### 10.1 Phase 1 实际落地变更（零换运行时 · 可秒级回退）

1. **`shipyard-platform/gitops#1321`**（`91cff4c`）：
   - `ingress-prod/xconnect-product-route.yaml`：补齐 `xconnect.svc.plus/products/xconnect{,/}` 直达请求经 `fluxgate-console-failover` 卸载至 `xconnect-product-pages.pages.dev`（`w=100`，VPS 热备 `w=0`）。
   - `web-saas-prod/console-nginx-configmap.yaml`：为 `location = /api/ping` 新增 5 秒 Nginx 微缓存（`proxy_cache ping_cache`、`proxy_cache_lock on`、`?live=1`/`?nocache=1` 绕过），消除 `CONSOLE_PING_UPSTREAM_PROBE="true"` 引发的并发 `/readyz` 风暴。
   - `ingress-prod/cloudflare-edge-cache-rules.yaml`：以 YAML 固化两条 Cloudflare Free `http_request_cache_settings` 规则（仅缓存 `HTTP 200`）。
2. **Cloudflare 边缘缓存规则实机生效**：
   - `xworktech.com`（规则集 `dba4b053a8d14195a7943761d7945210`）：公开静态/文档 `HTTP 200` 缓存 `300s`，严格绕过 `Accept: text/markdown`、含 `session` Cookie、`/api/*`、`/panel*`、`/login*`、`/register*`、`/dashboard*`、`/referrals*`、`/download*`、`/.well-known/*` 及发现文件。
   - `svc.plus`（规则集 `e3a9c557a7014e62a69ce3bb380d26bf`）：`xconnect.svc.plus` 的 `/` 与 `/products/xconnect{,/}` 缓存 `300s`；匿名 `/login` 与 `/register` HTML 壳（无 query、无 `RSC`/`next-router-prefetch`/`next-router-state-tree`、无 `session` Cookie）缓存 `120s`、`browser_ttl=0`。
3. **双通道验收结果**：
   - 5 条公开入口首次 `MISS`、复访 **`HIT`**；`Accept: text/markdown`、`Cookie: xc_session=...`、`RSC: 1`、`/api/auth/session` 全部保持 **`DYNAMIC`**。
   - `console.svc.plus/api/ping` 首次 `x-ping-cache: MISS`、复访 **`x-ping-cache: HIT`**（响应含 `"status":"ok"`）；`?live=1` 与 `?nocache=1` 均返回 **`BYPASS`**。
   - `web-saas-console` Flagger Canary 无错自动晋级至 `Succeeded`（`weight=0, failed=0`）。

### 10.2 改造前后 k6 全链路对比（同脚本 `k6_fullchain_xworktech_svcplus.js`）

| 阶段 | 指标 | 改造前（Before） | 改造后（After Phase 1） | 变化 |
| :--- | :--- | ---: | ---: | ---: |
| **Smoke (5 VUs)** | RPS / p95 / `fe_p95` | `2.44` / `1,294.1ms` / `1,350.9ms` | **`6.04`** / **`332.7ms`** / **`387.7ms`** | **RPS +147.5%** · **p95 -74.3%** · **fe_p95 -71.3%** |
| **100 VUs** | RPS / 总请求 / Err% | `68.58` / `3,656` / `0.00%` | **`113.43`** / **`6,132`** / **`0.00%`** | **RPS +65.4%** |
| **100 VUs** | 整体 p50 / p95 / `fe_p50` | `297.8ms` / `2,001.2ms` / `1,069.9ms` | **`161.9ms`** / **`533.4ms`** / **`216.8ms`** | **p95 -73.3%** · **fe_p50 -79.7%** |
| **100 VUs** | `console` Pod CPU / 内存 | `323m` / `174Mi` | **`7m`** / **`119Mi`** | **CPU -97.8%** · **内存 -31.6%** |
| **250 VUs** | RPS / 总请求 / Err% | `95.05` / `5,520` / `0.00%` | **`240.78`** / **`13,432`** / **`0.01%`**（2 超时） | **RPS +153.3%（2.53×）** |
| **250 VUs** | 整体 p50 / p95 / `fe_p50` / `fe_p95` | `324.4ms` / `6,959.2ms` / `3,726.6ms` / `8,066.4ms` | **`223.2ms`** / **`784.7ms`** / **`240.5ms`** / **`1,613.3ms`** | **p95 -88.7%（8.9×）** · **fe_p50 -93.5%** |
| **250 VUs** | `console` Pod CPU / 内存 | **`500m`（打满）** / `191Mi` | **`15m`** / **`119Mi`** | **CPU -97.0%** · **内存 -37.7%** |
| **500 VUs** | RPS / Err%（全部 `neterr`，`5xx=0`） | `94.95` / `9.64%`（757 超时） | `82.46` / `13.60%`（994 超时） | 见下方根因说明 |
| **500 VUs** | 成功请求 p50 / p95 / `fe_p95` | `324.0ms` / `6,203.6ms` / `12,121.7ms` | **`174.8ms`** / **`666.0ms`** / **`1,486.8ms`** | **p95 -89.3%** · **fe_p95 -87.7%** |

- **500 VUs 瓶颈已发生本质转移**：改造后所有成功响应 `p95` 仅 `666.0ms`（`fe_console_ping` `max=1,174.4ms`、`dur_db_backed` `max=1,761.9ms`），`console` Node.js SSR **已不再是瓶颈**；但 `500vu_peak` 与随后的 `recovery` 采样均出现瞬时 SSH banner 超时（约 25s 后复核已完全恢复：`load avg 1.11`、`avail 636Mi`、`console 2m/131Mi`、`0` 新增 Pod 重启、`4/4` Canary `Succeeded`）。说明 500 VUs（~250–400 并发直连 TLS）已触及 **DNS-Only 源站（`console`/`accounts`/`billing`）与单机 TCP/连接/出口带宽瓶颈**（而非 Node.js CPU）。
- **稳定安全区显著跃升**：`prod-k3s-v6`（2C3.8G）无错误安全承载力从 **`≤ 100 VUs（~69 req/s）`** 提升至 **`≤ 250 VUs（~241 req/s，0.01% 超时，CPU 余量充裕）`**。

### 10.3 秒级进退回滚手册

- **2 秒关闭 Cloudflare 边缘缓存**（任一 Zone）：
  ```bash
  cf rulesets entrypoint replace http_request_cache_settings --zone <zone_id> --body '{"rules":[]}'
  ```
  - `xworktech.com`：`a342f194bf4f598ee62709ea2e4c885d`
  - `svc.plus`：`bf3427f83a2c52c8285ab3d741a6ee27`
- **5 秒切回 VPS `web-saas-console`**：将 `fluxgate-helmrelease.yaml` 中对应路由的 `cf_pages` / `xconnect_pages` 权重改 `0`、`console_pod` / `portal_origin` 改 `100`（5s `ArcSwap` 热重载无损生效）。
- **回退 `/api/ping` 5s 微缓存**：回滚 `console-nginx-configmap.yaml` 中 `ping_cache` 配置段即可。

### 10.4 Phase 2 路线图（OpenNext Workers 双活灰度）

- Cloudflare 账号 `svc-design` 中现有 `frontend-ssr-{auth,console,content,workspace}-prod` OpenNext Workers 最后部署时间为 `2026-10-06`（版本已陈旧），**Phase 1 刻意未将线上流量切入**。
- **Phase 2 推进步骤**：
  1. 在 `shipyard-kit/portal` CI 刷新 `frontend-ssr-{auth,console}-prod` 部署至最新 `main`；
  2. 在 `fluxgate-helmrelease.yaml` 中按 `weight: 0 → 10 → 50 → 100` 渐进放量，保留 VPS `web-saas-console` 热备兜底（`fallback_on_status 429 500-504 522 524`）；
  3. 同步评估放宽 `postgresql-pg18-0` 的 `300m` CPU Limit（应对 §9 60 分钟认证压测发现的 PG 限流）。

---

## 相关归档

- [性能优化归档索引](README.md)
- [边缘反向代理演进与低延迟流式传输性能优化全景报告](edge-reverse-proxy-performance-and-architecture-evolution-20261116.zh.md)
- [jp-xconnect 内存与日志优化分析报告](jp-xconnect-memory-log-optimization-20261010.zh.md)
