---
title: "XConnect GitOps + Flagger Canary 晋级发布核心 API 检查点白皮书"
lang: zh
date: 2026-12-24
tags:
  - xconnect
  - gitops
  - flagger
  - canary
  - api-checkpoints
  - release
category: reference
---

# XConnect GitOps + Flagger Canary 晋级发布核心 API 检查点白皮书

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](../../../../LICENSE)
[![Addendum: NO CLAUDE (MITNC-1.0)](https://img.shields.io/badge/Addendum-NO%20CLAUDE%20(MITNC--1.0)-red.svg)](../../../../LICENSE-MITNC-1.0)

日期：2026-12-24（Asia/Shanghai）  
状态：发布门禁规范与实施记录  
适用范围：XConnect 产品体系（`portal` / `console`、`accounts`、`billing-service`、`xconnect-controller`）的 GitOps + Flagger Canary 渐进发布  
配套清单：`shipyard-platform/gitops`（`services/prod-k3s-v6/web-saas-prod/canary-*.yaml`）

> **安全边界**：本文仅记录公开路由、协议契约、无副作用 HTTP 状态校验与分层验收方法，不包含任何凭据、Token、测试账号口令、密钥库路径或数据库敏感信息。

---

## 1. 背景与设计原则

在 GitOps + Flagger Canary 渐进发布中，仅依赖 `/api/ping` 或 `/readyz` 无法拦截路由丢失、鉴权边界退化（如未登录误返回 `200`/`500`）、注册/登录页面异常、配置或订阅同步端点失效等业务回归。

本白皮书将 XConnect 六大核心链路（**主页、注册、登录、节点、同步、订阅**）拆分为三层检查门禁：

| 层级 | 执行时机 | 探测约束 | 失败行为 |
| :--- | :--- | :--- | :--- |
| **`pre-rollout` 门禁** | 流量切换前（权重 `0%`） | 仅允许**公开只读 `200`** 与**无副作用、免密钥 fail-closed 探测（`400`/`401`）** | 立即拦截，拒绝进入灰度放量 |
| **`rollout` 周期探测** | 灰度放量期间（`10% → 50%`，每 `15s`） | 保持轻量、低延迟、无 DB 写压力（存活/就绪/轻量鉴权） | 连续失败达到阈值（`5` 次）自动回滚 |
| **晋级后认证冒烟** | Canary 达到 `Succeeded` 后 | 使用受控测试账号、签名或沙盒凭据执行完整端到端读写验证 | 记录回归并触发人工回滚 PR |

### 关键工程约束

1. **禁止将写操作或长周期凭据塞入 Flagger Webhook**：避免在每次灰度期间产生脏数据、触发邮件/支付副作用或因 Token 过期引发误回滚。
2. **按业务域拆分 `pre-rollout` Webhook**：确保 Flagger 事件日志可直接定位故障链路（页面 vs 注册登录 vs 同步订阅 vs 节点），并避免大量 `curl` 堆叠在单个 `15s` 超时窗口内。
3. **区分 `accounts` 与 `console` BFF 的会话语义**：
   - `accounts` 直连 `GET /api/auth/session`：未登录返回 **`401`**。
   - `console` BFF `GET /api/auth/session`：未登录返回 **`200`** 且响应体包含 `{"user":null}`。
4. **Canary 灰度期禁令**：当 `Canary` 处于 `Progressing`（权重 `> 0`）时，禁止重复触发 `flux reconcile helmrelease`，以免 Helm 升级干扰正在推进的 Canary 副本。

---

## 2. 四大 Flagger Canary 触发器矩阵

统一参数：`provider: traefik`、`progressDeadlineSeconds: 300`、`interval: 15s`、`threshold: 5`、`maxWeight: 50`、`stepWeight: 10`，执行器为 `flagger-loadtester`。

| Canary 对象 | 触发器名称 | 类型 | 超时 | 校验内容 |
| :--- | :--- | :--- | :--- | :--- |
| `web-saas-console` | `console-home-auth-pages-probe` | `pre-rollout` | `15s` | `GET /`、`GET /login`、`GET /register`、`GET /register/complete` 均为 `200` |
| `web-saas-console` | `console-pre-rollout-probe` | `pre-rollout` | `15s` | `GET /api/ping` 返回 `200` 且含 `"status":"ok"`；`GET /api/auth/session` 返回 `200` 且含 `"user":null` |
| `web-saas-console` | `console-rollout-probe` | `rollout` | `15s` | `GET /api/ping` 返回 `200` 且含 `"status":"ok"` |
| `web-saas-accounts` | `accounts-pre-rollout-probe` | `pre-rollout` | `15s` | `GET /healthz`（`200`）；`GET /api/ping`（`200` 含 `"status":"ok"`）；`GET /api/account/apple/catalog`（`401`）；`POST /api/account/apple/sync` 空 `{}`（`401`）；`POST /api/billing/apple/notifications` 空 `{}`（`400`） |
| `web-saas-accounts` | `accounts-auth-register-probe` | `pre-rollout` | `15s` | `GET /api/auth/registration-policy`（`200` 含 `"mode"`）；`POST /api/auth/login` 空 `{}`（`400`）；`GET /api/auth/session`（`401`） |
| `web-saas-accounts` | `accounts-sync-subscription-probe` | `pre-rollout` | `20s` | `GET /api/billing/plans`（`200` 含 `"plans"`）；`GET /api/auth/subscriptions`（`401`）；`GET /api/account/usage/summary`（`401`）；`GET /api/account/policy`（`401`）；`GET /api/account/service-readiness`（`401`）；`GET /api/auth/sync/config`（`401`）；`GET /api/auth/sync/subscription`（`401`） |
| `web-saas-accounts` | `accounts-rollout-probe` | `rollout` | `15s` | `GET /api/ping` 返回 `200` 且含 `"status":"ok"` |
| `web-saas-billing` | `billing-pre-rollout-probe` | `pre-rollout` | `15s` | `GET /readyz` 返回 `200` 且含 `"status":"ready"`；`GET /api/ping` 返回 `200` 且含 `"commit"` |
| `web-saas-billing` | `billing-rollout-probe` | `rollout` | `15s` | 同 `billing-pre-rollout-probe` |
| `web-saas-xconnect-controller` | `xconnect-controller-pre-rollout-probe` | `pre-rollout` | `15s` | `GET /healthz`（`200`）；`GET /readyz`（`200` 含 `"status":"ready"`）；`GET /api/agent-server/v1/nodes`（`401`） |
| `web-saas-xconnect-controller` | `xconnect-controller-sync-probe` | `pre-rollout` | `15s` | `GET /api/auth/sync/config`（`401`）；`GET /api/auth/sync/subscription`（`401`） |
| `web-saas-xconnect-controller` | `xconnect-controller-rollout-probe` | `rollout` | `15s` | `GET /readyz`（`200`）；`GET /api/agent-server/v1/nodes`（`401`） |

---

## 3. 六大核心链路 API 检查点总表

### 3.1 主页与健康探针

| 接口 / 页面 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /` | `portal`（`console.svc.plus` / `xconnect.svc.plus`） | `200` | Flagger `pre-rollout` |
| `GET /api/ping` | `portal` / `accounts` / `billing` | `200`（`portal`/`accounts` 含 `"status":"ok"`；`billing` 含 `"commit"`） | Flagger `pre-rollout` + `rollout` |
| `GET /healthz` | `accounts` / `xconnect-controller` | `200` | Flagger `pre-rollout` |
| `GET /readyz` | `billing` / `xconnect-controller` | `200` 且含 `"status":"ready"` | Flagger `pre-rollout` + `rollout` |

### 3.2 注册

| 接口 / 页面 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /register` | `portal` | `200` | Flagger `pre-rollout` |
| `GET /register/complete` | `portal` | `200` | Flagger `pre-rollout` |
| `GET /api/auth/registration-policy` | `accounts` | `200` 且含 `"mode"` | Flagger `pre-rollout` |
| `POST /api/auth/register/send` | `accounts` / `portal` | 受控测试邮箱发送验证码 | 晋级后认证冒烟 |
| `POST /api/auth/register/verify` | `accounts` / `portal` | 验证码核验 | 晋级后认证冒烟 |
| `POST /api/auth/register` | `accounts` / `portal` | 创建测试账号后清理 | 晋级后认证冒烟 |

### 3.3 登录与会话

| 接口 / 页面 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /login` | `portal` | `200` | Flagger `pre-rollout` |
| `POST /api/auth/login` | `accounts` | 空 `{}` 期望 `400`（排除 `500/502/504`） | Flagger `pre-rollout` |
| `GET /api/auth/session` | `accounts` | 未登录期望 `401` | Flagger `pre-rollout` |
| `GET /api/auth/session` | `console` BFF | 未登录期望 `200` 且含 `"user":null` | Flagger `pre-rollout` |
| `DELETE /api/auth/session` | `accounts` / `portal` | 登出清理会话 | 晋级后认证冒烟 |
| `POST /api/auth/mfa/verify` | `accounts` | MFA 动态码校验 | 晋级后认证冒烟 |
| `POST /api/auth/token/exchange` | `accounts` | Token 交换 | 晋级后认证冒烟 |
| `POST /api/auth/token/refresh`（别名 `/api/auth/refresh`） | `accounts` | Token 续签 | 晋级后认证冒烟 |
| `GET /api/auth/oauth/login/:provider` | `accounts` | OAuth 跳转入口 | 晋级后认证冒烟 |
| `GET /api/auth/oauth/mobile/:provider` | `accounts` | 移动端 OAuth 跳转 | 晋级后认证冒烟 |
| `POST /api/auth/oauth/{apple,google}/native` | `accounts` | 原生端 OAuth 验签 | 晋级后认证冒烟 |

### 3.4 节点

| 接口 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /api/agent-server/v1/nodes` | `xconnect-controller` | 未登录 `401`；认证 `200` | Flagger `pre-rollout` + `rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `GET /api/agent/nodes`（别名） | `xconnect-controller` / `portal` | 认证 `200` | 晋级后认证冒烟 |
| `GET /api/agent-server/v1/regional-pools` | `xconnect-controller` | 认证 `200` | 晋级后认证冒烟 |
| `GET /api/agent-server/v1/status` | `xconnect-controller` | 节点池健康状态 | 晋级后认证冒烟 |
| `POST /api/agent-server/v1/nodes/heartbeat` | `xconnect-controller` | 节点心跳上报（写操作） | 晋级后认证冒烟 |
| `GET /api/agent-server/v1/users`、`GET /api/agent-server/v1/users/events` | `xconnect-controller` | 节点侧用户与事件流 | 晋级后认证冒烟 |
| `POST /api/overlay/v1/registrations`、`GET /api/overlay/v1/enrollment/signed-config`、`GET /api/overlay/v1/gateway/signed-config`、`GET /gateways` | `xconnect-controller` | Overlay 注册与签名配置下发 | 晋级后认证冒烟 |

### 3.5 同步

| 接口 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /api/auth/sync/config` | `accounts` / `xconnect-controller` | 未登录 `401`；认证 `200` | Flagger `pre-rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `GET /api/auth/sync/subscription` | `accounts` / `xconnect-controller` | 未登录 `401`；认证 `200` | Flagger `pre-rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `GET /api/auth/sync/subscription/:format` | `accounts` / `xconnect-controller` | 未登录 `401`；认证 `200` | 晋级后认证冒烟 |
| `GET /api/agent-server/v1/subscription` | `xconnect-controller` | 认证 `200` | 晋级后认证冒烟 |
| `POST /api/account/apple/sync` | `accounts` | 空 `{}` 未登录期望 `401` | Flagger `pre-rollout` |
| `POST /api/auth/sync/ack` | `accounts` | 同步确认回执（写操作） | 晋级后认证冒烟 |
| `GET /api/auth/xworkmate/profile/sync` | `accounts` | 受保护档案同步 | 晋级后认证冒烟 |

### 3.6 订阅与计费

| 接口 | 归属服务 | 预期响应 / 断言 | 执行层级 |
| :--- | :--- | :--- | :--- |
| `GET /api/billing/plans` | `accounts` / `portal` | `200` 且含 `"plans"` | Flagger `pre-rollout` |
| `POST /api/billing/apple/notifications` | `accounts` | 空 `{}` 期望 `400` | Flagger `pre-rollout` |
| `GET /api/account/apple/catalog` | `accounts` | 未登录 `401` | Flagger `pre-rollout` |
| `GET /api/auth/subscriptions` | `accounts` / `portal` | 未登录 `401`；认证 `200` | Flagger `pre-rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `GET /api/account/usage/summary` | `accounts` | 未登录 `401`；**认证后重点监控响应延迟** | Flagger `pre-rollout`（`401`）/ 晋级后延迟冒烟 |
| `GET /api/account/policy` | `accounts` | 未登录 `401`；认证 `200` | Flagger `pre-rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `GET /api/account/service-readiness` | `accounts` | 未登录 `401`；认证 `200` | Flagger `pre-rollout`（`401`）/ 晋级后认证冒烟（`200`） |
| `POST /api/billing/stripe/webhook`（及 `/:profile`） | `accounts` | 非法签名拒收验签 | 晋级后认证冒烟 |
| `POST /api/auth/subscriptions/{cancel,resume,refresh,refund}`、`POST /api/auth/stripe/checkout`、`GET /api/auth/stripe/subscription/renewal` | `accounts` / `portal` | 沙盒 / 测试账号链路 | 晋级后认证冒烟 |

---

## 4. 晋级后认证冒烟与历史故障对照

以下接口曾在线上数据库锁堆积或缺少覆盖索引时触发 `502`/`504` 或超时，建议在每次 `web-saas-accounts` Canary 达到 `Succeeded` 后，用受控测试账号重点验证响应状态与延迟：

1. `POST /api/auth/login` → 确认可正常完成认证并签发会话（参考复盘：[2026-12-23 PG Advisory Lock 堆积与 DBA 审计](../incidents/2026-12-23-pg-advisory-lock-pileup-and-dba-audit.md)）。
2. `GET /api/account/policy` 与 `GET /api/account/service-readiness` → 确认无 `502` 级联报错。
3. `GET /api/account/usage/summary` → 确认冷查与缓存命中延迟均在预期范围内（无 `504`）。
4. `GET /api/agent-server/v1/nodes`、`GET /api/auth/sync/config`、`GET /api/auth/sync/subscription`、`GET /api/auth/subscriptions` → 确认认证用户返回 `200` 且载荷结构完整。

---

## 5. 基线验证记录（2026-12-24）

通过集群内 `flagger-loadtester` 实测各服务 Primary Service，确认所有新增 Flagger `pre-rollout` 检查点响应码与响应时间符合预期：

| 目标服务 | 端点 | HTTP 状态 | 耗时量级 |
| :--- | :--- | :--- | :--- |
| `console` | `GET /`、`GET /login`、`GET /register`、`GET /register/complete` | `200` | `23–82 ms` |
| `console` | `GET /api/ping`、`GET /api/auth/session`（`{"user":null}`） | `200` | `7–111 ms` |
| `accounts` | `GET /healthz`、`GET /api/ping`、`GET /api/auth/registration-policy`、`GET /api/billing/plans` | `200` | `3–18 ms` |
| `accounts` | `POST /api/auth/login`（`{}`）、`POST /api/billing/apple/notifications`（`{}`） | `400` | `4–16 ms` |
| `accounts` | `GET /api/auth/session`、`GET /api/auth/subscriptions`、`GET /api/account/usage/summary`、`GET /api/account/policy`、`GET /api/account/service-readiness`、`GET /api/account/apple/catalog`、`POST /api/account/apple/sync`（`{}`）、`GET /api/auth/sync/config`、`GET /api/auth/sync/subscription` | `401` | `2–70 ms` |
| `billing` | `GET /readyz`、`GET /api/ping` | `200` | `2–3 ms` |
| `xconnect-controller` | `GET /healthz`、`GET /readyz` | `200` | `2 ms` |
| `xconnect-controller` | `GET /api/agent-server/v1/nodes`、`GET /api/auth/sync/config`、`GET /api/auth/sync/subscription` | `401` | `2–72 ms` |

## 6. 变更与回滚说明

- 全部新增 `pre-rollout` Webhook 均已在现网 Primary Service 上实测通过；若某次版本变更刻意调整某端点路径或鉴权状态码，应在同一发布周期同步更新本白皮书与对应的 `canary-*.yaml`。
- 若新版本因检查点失败被 Flagger 拦截（`Failed`）或回滚，可先查看 `kubectl describe canary <name>` 定位具体失败的 Webhook 名称，再决定修复应用或回退镜像。

## License / 许可

- 主协议：[Apache-2.0](../../../../LICENSE)
- 附加协议：[NO CLAUDE License (`MITNC-1.0`)](../../../../LICENSE-MITNC-1.0)（来源：<https://github.com/the-shop/mitnc>）
