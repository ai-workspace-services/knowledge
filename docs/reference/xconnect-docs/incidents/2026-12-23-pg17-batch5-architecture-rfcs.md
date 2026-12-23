---
title: 2026-12-23 PostgreSQL 17 Batch 5 架构演进 RFC（RLS 分权、numeric 迁移、分区与 PG18 升级）
description: 针对 prod-k3s-v6 PostgreSQL 17.12 account 库的四个分阶段、可回滚架构演进 RFC：RLS 策略与非 Superuser 最小权限切换、double precision 到 numeric 扩展-收缩迁移、流水表按月 RANGE 分区与 90 天冷归档，以及 PostgreSQL 17.12 到 18.x 安全蓝绿升级方案。
slug: 2026-12-23-pg17-batch5-architecture-rfcs
lang: zh
date: 2026-12-23
updated: 2026-12-23
status: draft
category: reference
tags: [postgresql, pg18, rfc, rls, security, least-privilege, numeric, partitioning, retention, upgrade, prod-k3s-v6]
---

# 2026-12-23 PostgreSQL 17 Batch 5 架构演进 RFC

> **背景基线**：本文承接 [2026-12-23 PostgreSQL 咨询锁堆积导致账号服务 502/504 故障复盘与 DBA 审计](2026-12-23-pg-advisory-lock-pileup-and-dba-audit.md) 中的 Batch 5 规划，针对需要跨仓库协调、分阶段灰度且必须具备零数据丢失回滚能力的四项架构/版本演进变更给出可落地的工程方案。
>
> **状态**：`draft`（待架构评审与排期，**均不包含在 Batch 1–4 热修/调优中**）。

---

## RFC 总览与实施顺序建议

| RFC | 主题 | 优先级 | 触发条件 / 目标 | 预估风险 | 依赖前提 |
| --- | --- | --- | --- | --- | --- |
| **RFC-1** | RLS 策略补齐与非 Superuser 最小权限分权切换 | **P0（安全）** | 消除全链路 `postgres` 超级用户共用与 RLS 绕过 | 高（错配即全表拒访问） | `accounts` 补齐 RLS 策略 + 解决 Chart `identity-accounts.yaml` 契约 |
| **RFC-2** | 金额与余额列 `double precision` → `numeric` 扩展-收缩迁移 | **P1（账务精度）** | 消除浮点舍入误差（优先迁移资金列） | 中高（含 `append_only` 触发器配合与 Go 类型切换） | RFC-1 中迁移角色就绪（或单独受控维护窗口） |
| **RFC-3** | 流水表 `traffic_minute_buckets` / `billing_ledger` 按月 `RANGE` 分区与 90 天冷归档 | **P2（容量/留存）** | 支撑 `~50M` 行规模或 90 天冷归档合规要求 | 中（主键变更 + 原子切换） | 表逼近 `~50M` 行，或正式下达 `>90d` 留存/归档策略 |
| **RFC-4** | PostgreSQL 17.12 → PostgreSQL 18.x 安全升级方案 | **P2（大版本演进）** | 蓝绿新建 PG18 PVC + 逻辑迁移，默认启用 `data_checksums` 并消除历史膨胀 | 中（含 `pgmq` 扩展兼容与 `PGDATA` 挂载路径变更） | **必须先完成 Batch 1–3**（`pg_stat_statements` + `postgres_exporter:v0.19.1` + 备份验证）且镜像确认包含 `pgmq` PG18 构建 |

---

## RFC-1：RLS 策略补齐与非 Superuser 最小权限分权切换

### 1. 问题与现状基线

基于 `gitops`（`b95c6ed8`）、`artifacts`（`82c77ac`）与 `shipyard-kit/accounts`（`1bd9401e`）审计：

1. **全链路共用超级用户 `postgres`**：
   - `gitops:services/prod-k3s-v6/web-saas-prod/database-vault-secrets.yaml:61-102` 使 `accounts-db-runtime` 与 `billing-db-runtime` 指向同一 Vault 路径 `kv/prod/accounts/runtime`。
   - `web-saas-prod/helmrelease.yaml` 中 `accounts`（L260-263,280）、`billing`（L317-320,329）、`xconnectController`（L376-379,403），冷备 `noncore-standby-workloads.yaml` 中 `web-saas-task-session-orchestrator`（L118-123）与 `web-saas-xworkmate-profile-bridge`（L206-211），以及 Cloudflare Hyperdrive `xconnect-controller-pg`（经 `cloudflared-pg-tunnel.yaml:1-2,19-22`、`pg-xconnect-prod.svc.plus`）全部以 `postgres` 连接。
2. **两个硬阻塞项（直接切换必挂）**：
   - **零 RLS 策略**：`accounts/sql/init/accounts-native.sql:4362-4446` 对 **15 张表**执行了 `ENABLE ROW LEVEL SECURITY`（线上活跃 **10 张**：`finance_*`、`mfa_recovery_codes`、`network_teams*`、`team_agent_enrollments`），但 `accounts/sql/` 内 **没有任何 `CREATE POLICY` 或 `FORCE ROW LEVEL SECURITY`**（仅 `*_test.go` 临时创建）。一旦切到 `NOSUPERUSER NOBYPASSRLS`，所有线上读写会立即静默返回空集或报错拒绝。
   - **`identity-accounts.yaml` Chart 契约冲突**：`artifacts:oci/charts/web-saas-fullstack/subcharts/postgresql/templates/identity-accounts.yaml:32-47,69-86` 强制 `operator` / `auditor` 为 `NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT NOREPLICATION NOBYPASSRLS`，拒绝角色成员关系（`\quit 22`/`24`）与对象所有权（`\quit 25`/`26`），每次 Helm 升级先 `REVOKE ALL` 再按 allowlist（目前 `postgresql-prod/helmrelease.yaml:61-62` 为 `tables: []`、`sequences: []`、`views: []`）重授权，且**未支持函数 `EXECUTE` 授权**。
3. **启动期 DDL 漂移**：`cmd/accountsvc/main.go:674-842` 仍在进程启动时执行 `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE`，与运行角色最小权限原则冲突。

### 2. 目标角色与 Vault KV 权限矩阵

> [!IMPORTANT]
> 下列路径仅声明规范名称，**禁止在文档、日志或代码仓库写入任何口令值**。

| 数据库角色 | 登录/属性 | Vault KV 路径 | 权限边界 | 消费方 |
| --- | --- | --- | --- | --- |
| `accounts_owner` | `NOLOGIN` | 无 | 持有 `account` 库 schema 内业务表/序列/函数对象所有权（替代当前分散在 `root`/`postgres` 的所有权） | 仅由迁移角色在 DDL 阶段 `SET ROLE`（或受控授权） |
| `accounts_migration` | `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOINHERIT NOBYPASSRLS` | `kv/prod/database/postgresql/accounts_migration` | 仅在迁移窗口/Job 启用；允许执行 DDL（迁移期间 `statement_timeout = 0`） | `migratectl` / 发布前迁移 Job |
| `accounts_app` | `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS` | `kv/prod/database/postgresql/accounts_app` | 业务表最小 DML + 序列 `USAGE/SELECT` + 必需 PL/pgSQL 函数 `EXECUTE`（含 `expire_account_monthly_usage_reset`）；无 DDL | `web-saas-accounts`、`xconnectController`（评估是否再拆 `standby` 只读/受限角色） |
| `billing_app` | `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS` | `kv/prod/database/postgresql/billing_app` | 仅限计费/流量相关表 DML（`traffic_minute_buckets`、`billing_ledger`、`account_quota_states`、`account_billing_profiles`、`traffic_stat_checkpoints`、`node_health_snapshots` 等）+ 必要序列与函数 `EXECUTE` | `billing-service` |
| `hyperdrive_app` | `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS` | `kv/prod/database/postgresql/hyperdrive_app` | 仅限 Cloudflare Hyperdrive / Worker 控制器实际访问的表与函数最小 DML | Cloudflare Hyperdrive（`xconnect-controller-pg`） |
| `postgres_exporter` | `LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS` + `GRANT pg_monitor` | `kv/prod/database/postgresql/exporter` | 指标采集专用（Batch 3 落地，**严禁复用 `auditor`**） | `postgres_exporter`（`v0.19.1`） |
| `auditor` | `LOGIN NOSUPERUSER ... NOBYPASSRLS`、`default_transaction_read_only = on`、`statement_timeout = '15s'` | `kv/prod/database/postgresql/auditor`（已存在） | 严格只读白名单视图/诊断查询，禁止写与 `pg_monitor` | DBA 只读诊断 / `postgres-mcp` |
| `postgres` | 超级用户 | `kv/prod/database/postgresql/admin`（已存在） | 仅保留给 `backup-cronjob.yaml`（`pg_dumpall`，后续可评估替换为 `pg_read_all_data` 专用备份角色）及紧急故障恢复 | 备份 CronJob / 应急 |

同时收回默认公共权限：`REVOKE CREATE ON SCHEMA public FROM PUBLIC;`、`REVOKE ALL ON DATABASE account FROM PUBLIC;`（显式按角色授予 `CONNECT` 与 `USAGE`）。

### 3. 10 张线上 RLS 启用表的显式策略规划

> [!NOTE]
> `accounts-native.sql:4362-4446` 共启用 15 张表 RLS，线上活跃 **10 张**（`finance_*`、`mfa_recovery_codes`、`network_teams*`、`team_agent_enrollments`）。在编码阶段需逐表导出 `pg_class.relrowsecurity = true` 的完整线上清单，确保 **15/15 均纳入迁移与隔离测试**，不留遗漏。

| 表域 | 策略设计原则 | 事务上下文 GUC | 性能约束（`security-rls-performance`） |
| --- | --- | --- | --- |
| `finance_*`（线上活跃财务事实/发票/支付/退款/操作表） | • `accounts_app` / 租户请求路径：按 `account_uuid = NULLIF(current_setting('app.current_account_uuid', true), '')::uuid`（使用 `(SELECT current_setting(...))` initPlan 写法避免逐行求值）<br>• 系统对账/内部服务：`app.service_scope = 'internal'` 或单独受限 `USING` 策略<br>• `auditor`：只读策略（仅允许非敏感汇总/审计查询或明确批准的视图） | `SET LOCAL app.current_account_uuid = '...'` | 确保 `account_uuid` / `user_uuid` 列存在索引；禁止在策略内做相关子查询 |
| `mfa_recovery_codes` | 仅允许当前认证用户访问自身记录（`user_uuid = (SELECT NULLIF(current_setting('app.current_user_uuid', true), '')::uuid)`）；严禁跨用户读写 | `SET LOCAL app.current_user_uuid = '...'` | 复用/核验 `user_uuid` 索引 |
| `network_teams*` | 按团队归属与成员身份收口（`team_id` / `owner_user_uuid` / 成员子集校验，优先结合 `app.current_user_uuid` 与 `app.current_team_id`） | `SET LOCAL app.current_user_uuid` / `app.current_team_id` | 对成员关系表关联列确保索引命中 |
| `team_agent_enrollments` | 仅允许对应团队上下文或 `xconnectController` 授权范围读写；拒绝无上下文请求 | `SET LOCAL app.current_team_id` / `app.service_scope` | 确保 `team_id` 过滤走索引 |
| 其余 5 张（非线上活跃、但 `accounts-native.sql` 已启用 RLS） | 同步在 `accounts` 迁移中补齐最小拒绝默认/显式策略，防止未来功能启用后因缺策略报错 | 与上述约定一致 | 纳入统一 RLS 矩阵测试 |

**核心安全红线**：
- 业务事务内统一通过 `SET LOCAL` 传递上下文（与 Hyperdrive 事务级连接池天然兼容，严禁使用会话级 `SET` 导致串租户）。
- 在 `FORCE ROW LEVEL SECURITY` 开启前，验证对象所有者（`accounts_owner`）与迁移角色（`accounts_migration`）的回填/DDL 路径不受阻断。

### 4. `identity-accounts.yaml` 与启动期 DDL 收口

1. **Chart 契约解耦**：
   - **推荐路径**：`accounts_app`、`billing_app`、`hyperdrive_app`、`accounts_migration` 作为独立业务角色由声明式 SQL/受控 Job 或单独 Vault-synced Role manifest 管理，不与 `identity-accounts.yaml` 管控的 `operator`/`auditor` 混用。
   - **若继续由 `identity-accounts.yaml` 管理**：需先在 `artifacts` 扩展模板以支持函数 `EXECUTE` 授权清单与增量安全策略检查，且显式填充 `tables`/`sequences`/`views` allowlist。
2. **移除启动期 DDL**：
   - 逐步迁移并删掉 `cmd/accountsvc/main.go:674-842` 的 `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE`。
   - 改为启动时仅做 schema 版本断言（若版本低于期望则 fail-fast 提示先跑 `migratectl`）。

### 5. 分阶段零停机切换流程

| 阶段 | 动作 | 验收门禁 |
| --- | --- | --- |
| **Phase 0（Schema 与测试）** | 在 `shipyard-kit/accounts` 新增 RLS 策略迁移；移除 `main.go:674-842` 启动期 DDL；在 SIT/UAT 用 `NOSUPERUSER NOBYPASSRLS` 角色跑全量单测与跨租户隔离测试（验证「无 GUC 拒绝、他租户不可见、本租户正常读写」） | CI 与 SIT/UAT 100% 通过，0 条 `permission denied` / 意外空集 |
| **Phase 1（角色与 Vault 预置）** | 生产库创建 `accounts_owner` / `accounts_migration` / `accounts_app` / `billing_app` / `hyperdrive_app` 并写入对应 Vault KV；在 `database-vault-secrets.yaml` 新增独立 ExternalSecret（保留旧 `kv/prod/accounts/runtime` 不动） | `kubectl get externalsecret` 全部 Ready；用各新角色执行只读烟测与 `EXPLAIN` 验证 |
| **Phase 2（K3s 服务逐个 Canary 切换）** | 通过 Flagger Canary 严格按风险从小到大逐个切换 `POSTGRES_USER` 与 ExternalSecret 引用：**`billing` → `xconnectController` → `accounts`**；每个服务观测至少 30 分钟错误率、P95 延迟与 PG 日志 | 日志中 `0` 条 `permission denied`、`0` 条 RLS 空结果异常、`5xx` 无抬升 |
| **Phase 3（Hyperdrive 切换）** | 更新 Cloudflare Hyperdrive（`xconnect-controller-pg`）连接凭据为 `hyperdrive_app`；观察边缘 Worker 流量与 `pg_stat_activity` | `SELECT usename, application_name, count(*) FROM pg_stat_activity GROUP BY 1,2;` 确认**无业务/Hyperdrive 会话使用 `postgres`** |
| **Phase 4（收口与轮换）** | 更新冷备 `noncore-standby-workloads.yaml`；轮换 `kv/prod/database/postgresql/admin`；清理 `kv/prod/accounts/runtime` 中的 `DATABASE_URL`/`POSTGRES_PASSWORD` | 确认 `backup-cronjob` 连续成功 1 次且全链路无旧凭据依赖 |

### 6. 回滚方案

- **Phase 0**：RLS 策略未切流前，线上仍为 `postgres`（或回滚应用镜像/删除新增策略迁移）。
- **Phase 2（任一服务异常）**：立即将对应 Deployment 的 `POSTGRES_USER` / ExternalSecret 切回 `postgres`（`kv/prod/accounts/runtime` 在 Phase 4 前保持有效），Flagger 回滚至稳定版本，无需数据库结构回退。
- **Phase 3（Hyperdrive 异常）**：在 Cloudflare 控制台/配置中将 Hyperdrive 凭据切回原凭据即可秒级恢复。
- **Phase 4**：在确认所有运行态与冷备 Deployment 完成切换并稳定 7 天后再轮换 `admin` 与清理旧 Secret。

---

## RFC-2：金额与余额列 `double precision` → `numeric` 扩展-收缩迁移

### 1. 现状盘点（13 处 `double precision` 命中）

`origin/main` 共发现 **13 处**（12 列 + `2026122302` 中 1 个 `CHECK`）：

| 优先级 | 表与列 | 当前类型 | 业务含义 | 迁移策略 |
| --- | --- | --- | --- | --- |
| **P0（首批）** | `billing_ledger.amount_delta` | `double precision` | 账本余额变动（金额） | **优先扩展-收缩迁至 `numeric(20, 8)`** |
| **P0（首批）** | `billing_ledger.balance_after` | `double precision` | 变动后余额 | **优先扩展-收缩迁至 `numeric(20, 8)`** |
| **P0（首批）** | `account_quota_states.current_balance` | `double precision` | 当前钱包余额 | **优先扩展-收缩迁至 `numeric(20, 8)`** |
| **P1（后续）** | `account_billing_profiles.base_price_per_byte` | `double precision` | 单价系数 | 延后（随计费精度评估迁至 `numeric(24, 12)`） |
| **P1（后续）** | `account_billing_profiles` 的 4 个倍率列（`multipliers`） | `double precision` | 费率倍率 | 延后（或迁至 `numeric(12, 6)`） |
| **P1（后续）** | `traffic_minute_buckets.multiplier` | `double precision` | 分钟桶费率倍率 | 延后（520 MB 大表，避免无关重写；建议随 RFC-3 合并考量） |
| **P2（保留或延后）** | `node_health_snapshots.{error_rate, health_score}` | `double precision` | 节点健康观测指标 | 非资金字段，**建议保留 `double precision`** |
| **P2（保留或延后）** | `core_usage_events.quantity` + `2026122302` 中 1 个 `CHECK` | `double precision` | 通用用量数量 | 确认计费语义后决定是否迁至 `numeric` |

> [!TIP]
> **范围收敛依据**：PAYG（按量流量扣费）已下线，线上 **`traffic_charge = 0`**。因此首批迁移仅聚焦 **`billing_ledger.{amount_delta,balance_after}` 与 `account_quota_states.current_balance`** 三列钱包/账本金额字段，规避 `traffic_minute_buckets` 大表全量重写风险。

### 2. 目标类型、舍入规则与 Go 侧表示

- **SQL 目标类型**：`numeric(20, 8)`（支持最大 `±999,999,999,999.99999999`，覆盖美元及超小单位累计，杜绝 IEEE-754 二进制浮点误差如 `0.1 + 0.2 != 0.3`）。
- **舍入约定**：统一采用银行家舍入（PostgreSQL `round(numeric, scale)` 与应用层一致规则需在单测锁定，避免 1e-8 末位漂移）。
- **Go 侧类型策略**：
  - 优先评估 `shopspring/decimal`（或显式 `pgtype.Numeric` + 固定 `int64` 微美元封装，避免继续使用 `float64` 参与金额加减）。
  - **API/JSON 兼容性**：对外响应字段在过渡期保持现有 JSON 契约（若现为数字，需确认前端解析精度并规划 string-encoded decimal 版本升级；内部服务间禁止经 `float64` 中转）。

### 3. 扩展-收缩（Expand–Contract）五阶段迁移

> [!CAUTION]
> **`billing_ledger` 的 `append_only` 触发器**：`billing_ledger` 挂载了禁止变更事实行的保护触发器（如 `reject_finance_fact_mutation` 或对应 append-only 触发器）。执行 Phase 3 历史回填 `UPDATE` 前，必须通过**受控维护会话 GUC 白名单**或**按表明确评审的临时绕过窗口**处理，严禁盲目 `DISABLE TRIGGER ALL`。

| 阶段 | 数据库动作 | 应用动作 | 锁影响与安全护栏 |
| --- | --- | --- | --- |
| **Phase 1：Expand（扩列）** | 新增可空列：`amount_delta_num numeric(20,8)`、`balance_after_num numeric(20,8)`、`current_balance_num numeric(20,8)`（不设非默认 `DEFAULT` 触发重写）；添加双写同步触发器（若新列为空则由旧列 `round(old::numeric, 8)` 派生，或反之） | 保持不变（继续读写旧 `float8` 列） | PG17 `ADD COLUMN` 无默认值为纯元数据操作（毫秒级，`SET lock_timeout = '5s'`） |
| **Phase 2：Dual-Write（双写）** | 核验触发器与新应用双写行为一致 | `accounts` & `billing-service` 上线双写版本：金额运算在 Go 侧使用精确 `decimal`，同时写入旧列（`float64` 投影）与新列（`numeric`） | 持续校验写入行 `ABS(old::numeric - new) <= 1e-7` |
| **Phase 3：Backfill（分批回填）** | 通过 `psql` 自动提交脚本按时间/ID 游标每批 `5,000`–`10,000` 行回填 `*_num IS NULL` 的历史行（`billing_ledger` 1.64M 行约 170–330 批，批间 `pg_sleep(0.1)` 控制 IO 与 WAL）；随后执行 `ANALYZE` | 无变更 | 监控复制延迟、缓存命中率与 `autovacuum` 进度；`SET lock_timeout = '5s'` |
| **Phase 4：Verify & Cutover（核对与切读）** | 1. 核对 `COUNT(*) WHERE *_num IS NULL = 0`<br>2. 逐账号核对 `SUM(amount_delta_num)` 与 `current_balance_num` 差值<br>3. 为新列补齐 `NOT VALID` `NOT NULL` 检查约束后 `VALIDATE CONSTRAINT`（不阻塞写入） | 上线切读版本：读取与计算全部切至 `*_num`；继续短期双写旧列以保留即时回滚能力 | 观察至少 1 个完整账单/对账周期无精度告警 |
| **Phase 5：Contract（收缩）** | 停用双写触发器；确认无代码引用旧列后，`ALTER TABLE ... DROP COLUMN` 删除旧 `float8` 列并重命名或保持规范列名（如需重命名须配合视图/多阶段发布） | 清理双写代码路径 | 单独变更窗口执行，保留变更前全量备份 |

### 4. 回滚方案

- **Phase 1–2**：删除双写触发器与可空 `*_num` 列（或仅回滚应用镜像），业务无感。
- **Phase 3**：可随时中断游标脚本，下次断点续跑；旧列从未被修改，数据零风险。
- **Phase 4（切读阶段异常）**：直接将应用回滚至 Phase 2 镜像（仍在读取旧列且双写期间旧列与新列保持同步），实现秒级无损回退。
- **Phase 5**：**不可逆点**，仅在 Phase 4 稳定运行 ≥1 个完整账单周期并留存 `pg_dump` 后执行。

---

## RFC-3：流水表 `traffic_minute_buckets` / `billing_ledger` 按月 `RANGE` 分区与 90 天冷归档

### 1. 基线与触发阈值（非紧急热修）

- **当前体量**：
  - `traffic_minute_buckets`：`520 MB`（heap `276 MB` + idx `244 MB`），`1,638,895` 活行。
  - `billing_ledger`：`398 MB`（heap `225 MB` + idx `172 MB`），`1,640,540` 活行。
  - 合计 **`918 MB`**，增速约 **`24K 行/天`（`~700K 行/月`、`~7.5 MB/天`）**，远低于 PostgreSQL / Supabase 1 亿行分区建议值。
- **正式触发阈值（满足任一即可立项实施）**：
  1. 单表行数接近 **`~50M` 行**（按当前增速仍有充足缓冲期）；
  2. 单机盘容量/内存缓存命中率因历史热数据增长持续恶化；
  3. 业务或合规正式下达 **90 天在线留存 + 冷数据归档** 要求。

### 2. 分区键设计与主键约束调整

PostgreSQL 硬性约束：**分区表的每一个 `PRIMARY KEY` 或 `UNIQUE` 约束必须包含分区键**。

| 表名 | 分区策略与分区键 | 主键 / 唯一约束调整 | 局部索引规划 |
| --- | --- | --- | --- |
| `traffic_minute_buckets` | `PARTITION BY RANGE (bucket_start)`（按 UTC 自然月：`YYYY_MM`） | 审计并确认现有 PK / 唯一键（含 `(node_id, account_uuid, bucket_start, ...)` 或等效幂等键）均已包含 `bucket_start` | 保持 `(account_uuid, bucket_start)` 与 summary 等复合索引，PostgreSQL 自动下推至各月分区 |
| `billing_ledger` | `PARTITION BY RANGE (created_at)`（按 UTC 自然月：`YYYY_MM`） | **必须调整 PK 为 `(id, created_at)`**；同时核验所有幂等 `UNIQUE` 约束与外键引用（若有外部表引用 `billing_ledger(id)`，须先评估改为应用约束或复合引用） | 保留 `(account_uuid, created_at DESC)`、`idx_billing_ledger_wallet_usd_account` 与 `idx_billing_ledger_created_brin` |

> [!WARNING]
> **兜底默认分区与预创建机制**：
> 1. 为两张表均创建 `*_default` 默认分区（`DEFAULT`），防止极端时钟偏差或自动化延迟导致写入失败报错。
> 2. 新增月度预创建 CronJob，**始终提前创建未来 3 个月（`N+3`）的分区**，并在监控告警中配置「距离下一缺失分区 `< 30 天`」及「`*_default` 分区行数 `> 0`」告警。

### 3. 零停机影子表迁移方案

> [!IMPORTANT]
> 所有分区 DDL、`CREATE INDEX CONCURRENTLY` 及 `DETACH PARTITION CONCURRENTLY` 均须**在显式事务块之外执行**（通过 `psql -v ON_ERROR_STOP=1` 自动提交脚本），**不能**直接放进受限于单事务的 `migratectl controlled-migrate`。

1. **Phase 1：建影子分区表与预置分区**
   - 创建 `traffic_minute_buckets_p`、`billing_ledger_p`（含调整后的 `PRIMARY KEY (id, created_at)`），提前创建历史起止月份至 `N+3` 月分区及 `*_default` 分区，建立等效索引与触发器。
2. **Phase 2：双写同步**
   - 在原表挂载 `AFTER INSERT`（及若存在的 `UPDATE`）触发器同步写入影子分区表（处理 `ON CONFLICT DO NOTHING` 保证幂等）；同时验证单次写入延迟增量可接受。
3. **Phase 3：按月分批回填历史数据**
   - 从最早月份向最近月份逐月回填：`INSERT INTO *_p SELECT * FROM * WHERE <partition_key> >= $m_start AND <partition_key> < $m_end ON CONFLICT DO NOTHING;`。
   - **逐月对账**：比对原表与影子表的 `COUNT(*)` 及关键金额/流量字节 `SUM(...)`，偏差必须为 `0`。
   - 对影子表各月分区执行 `ANALYZE`。
4. **Phase 4：原子切换窗口**
   - 预检无长事务与锁等待，设定短 `SET lock_timeout = '3s';`：
     ```sql
     BEGIN;
     LOCK TABLE public.traffic_minute_buckets IN ACCESS EXCLUSIVE MODE;
     ALTER TABLE public.traffic_minute_buckets RENAME TO traffic_minute_buckets_legacy;
     ALTER TABLE public.traffic_minute_buckets_p RENAME TO traffic_minute_buckets;
     -- billing_ledger 同理执行，并在同一事务内卸载旧表双写触发器
     COMMIT;
     ```
   - 切换耗时仅毫秒级（纯目录元数据变更），切换后立即验证新写入落入当月分区、查询计划命中分区裁剪（Partition Pruning）。
5. **Phase 5：观察期与旧表退役**
   - 保留 `*_legacy` 只读 **至少 7–14 天**作为快速回滚兜底；确认无异常且完成一次全量 `pg_dumpall` 备份后，经人工审批再执行 `DROP TABLE *_legacy`。

### 4. 90 天冷归档与回收闭环

对于已超过 90 天窗口（且确认不再被在线月度重算、对账或申诉高频查询）的整月分区，严格执行「**先归档、再校验、后卸载、最后删除**」：

1. **导出冷档案**：将目标月分区导出为压缩列存/通用格式（Parquet 或 gzipped CSV）上传至对象存储冷备桶（按 `env/db/table/YYYY-MM/` 分路径），并生成 `SHA-256` 校验清单、行数与 `SUM` 摘要 JSON。
2. **离线校验与抽样恢复演练**：校验对象存储文件大小与 `SHA-256`，定期（至少每季度）在非生产临时库执行一次恢复演练确认可读取。
3. **无锁卸载**：使用 `ALTER TABLE public.<table> DETACH PARTITION public.<table>_YYYY_MM CONCURRENTLY;`（PG14+ 支持，**需自动提交执行，且不可在含 `DEFAULT` 分区约束检查阻塞时强行执行**）。
4. **留存宽限期后删除**：卸载后保留 7 天观察确认无查询报错，再经审批 `DROP TABLE public.<table>_YYYY_MM;` 瞬间释放磁盘空间（无 `VACUUM FULL` 膨胀开销）。

### 5. 回滚方案

- **Phase 1–3**：删除双写触发器与影子表 `*_p`，原表零改动、业务无影响。
- **Phase 4 切换后观察期内**：若出现分区裁剪异常、约束冲突或性能回退，可在单事务内将 `*_p` 与 `*_legacy` 名字互换回原状，并将切换窗口内写入新表的增量行（按 `<partition_key> >= $cutover_ts`）回灌至 `*_legacy` 后恢复服务。
- **冷归档阶段**：`DETACH PARTITION` 后宽限期内可直接 `ATTACH PARTITION` 挂回；若已 `DROP`，可从对象存储归档文件配合校验清单恢复至临时表或重挂分区。

---

## RFC-4：PostgreSQL 17.12 → PostgreSQL 18.x 安全升级方案

> [!IMPORTANT]
> **当前原则：保持 PostgreSQL 17.12 稳定运行，严禁跳过前置条件盲目升级大版本。** 升级前提是先完成 Batch 1–3（含 `pg_stat_statements`、`postgres_exporter:v0.19.1` 与 `backup-cronjob` 备份验证），并在 SIT 环境完成完整演练。

### 1. 为什么采用「全新 PG18 PVC + 逻辑 `pg_dumpall`/`pg_restore`（或逻辑复制切换）」而非原地 `pg_upgrade`

针对单节点 `prod-k3s-v6`（`3.8 GiB` 内存）上约 **`~1 GB`**（Batch 2 清理后实测 **`985 MB`**）的 `account` 库，全新 PG18 PVC + 逻辑迁移严格优于原地 `pg_upgrade`：

1. **零风险即时回滚**：原 PG17 PVC 与数据目录**完全不被修改**；一旦 PG18 切换后出现回归，直接将服务连接或 Service 指向切回 PG17 即可秒级恢复。
2. **默认开启 `data_checksums`**：线上 PG17 预检确认 `data_checksums = off`（见下文第 2 节）。通过 PG18 全新 `initdb` 逻辑导入可天然获得端到端数据页校验和保护，而原地 `pg_upgrade` 会被迫降级使用 `--no-data-checksums`。
3. **一次性清理历史表/索引膨胀**：逻辑导出导入会重建紧凑的堆与 B-Tree 索引，且避免 `pg_upgrade` 后还需额外重算统计信息/校验系统目录兼容性。
4. **窗口极短**：~1 GB 数据库（压缩备份实测仅 `93M`）在同机/内网恢复仅需分钟级；若追求近零停机，也可在 PG18 初始化结构后挂载 PG17 → PG18 逻辑复制槽追平再短暂切换。

### 2. 线上 PG18 预检实测基线（`#30`）与 Breaking Traps

| 检查项 | `prod-k3s-v6` PG17.12 实测结果 | PG18 影响与应对 |
| --- | --- | --- |
| `server_version` | `17.12 (Debian 17.12-1.pgdg12+1)` | 目标锁定 PG18 稳定小版本（如 `18.x` 最新补丁） |
| `data_checksums` | **`off`** | **Trap #1**：PG18 `initdb` 默认启用 `data_checksums`。采用新 PVC + 逻辑导入天然启用校验和；若误用 `pg_upgrade` 从 PG17 原地升级则必须显式传 `--no-data-checksums` |
| `PGDATA` 与挂载路径 | `PGDATA=/var/lib/postgresql/data/pgdata`，PVC 挂在 `/var/lib/postgresql/data`（`subPath=`） | **Trap #2**：PG18 官方 Docker 镜像将默认 `PGDATA` 改为 **`/var/lib/postgresql/18/docker`**，建议卷挂载点改为 **`/var/lib/postgresql`**，否则升级/重启易出现路径失配或误初始化空库 |
| `password_encryption` / 角色口令哈希 | `scram-sha-256`；共 `5` 个登录角色（**`0` `md5`、`5` `SCRAM-SHA-256`、`0` `NULL`**） | **Trap #3**：PG18 废弃 MD5 密码认证。当前线上 **0 个 MD5 阻碍项（Pass）**；新建角色（`accounts_app` / `billing_app` / `postgres_exporter` 等）须继续保持 `SCRAM-SHA-256` |
| 扩展清单（`account` 库） | `pgcrypto 1.3`、**`pgmq 1.8.0`**、`plpgsql 1.0`（`pg_stat_statements` 尚未安装） | **硬前置阻塞项**：**必须先确认 `ghcr.io/shipyard-kit/postgresql` 的 PG18 镜像已构建并验证包含兼容的 `pgmq` 版本（以及 `pg_stat_statements`）**，否则逻辑恢复会失败 |
| 字符集 / 排序规则 | `account` / `postgres` / `template0` / `template1` 均为 `UTF8`，`datlocprovider = c`，`en_US.utf8` | 与新 PG18 `initdb` 保持相同 encoding / locale，避免排序规则差异导致索引行为变化 |
| 时区缩写优先级 | 常规 UTC 存储，建议审计 SQL 字面量时区缩写 | **Trap #4**：PG18 调整了部分时区缩写优先级，需在 SIT 回归中重点验证 `billing_ledger` / `traffic_minute_buckets` 月界与重置时间计算 |

### 3. 前置条件与分阶段升级流程

#### 前置门禁（未全部完成前不得启动 PROD 切换）
1. **Batch 1–3 已落地并稳定运行**：`pg_stat_statements` 已启用、`postgres_exporter:v0.19.1` 稳定采集且零 PG17/18 兼容性报错、`backup-cronjob`（含 `PGOPTIONS="-c statement_timeout=0"`）连续成功校验。
2. **自定义镜像确认**：`ghcr.io/shipyard-kit/postgresql:18.x` 已完成构建并通过 `pgmq`、`pgcrypto`、`pg_stat_statements` 扩展加载烟测。
3. **宿主机内存评估**：`prod-k3s-v6` 可用内存约 `865Mi`（Batch 2 实测），蓝绿并行运行两套 PG 实例可能触及单机内存上限——需提前确认可用余量、临时扩容宿主机内存，或采用停写短维护窗口（`~5–10 min`）完成切换。

#### 分阶段执行步骤

| 阶段 | 环境与动作 | 验收门禁 |
| --- | --- | --- |
| **Phase 1：SIT 全流程演练** | 在 `sit-k3s-v6` 部署独立 PG18 实例（挂载 `/var/lib/postgresql`、`PGDATA=/var/lib/postgresql/18/docker`），用脱敏/真实体量 `pg_dumpall` 逻辑恢复，跑通 `accounts` / `billing-service` / `xconnectController` 全链路回归（含 `pgmq`、RLS、月界时间逻辑与 `postgres_exporter:v0.19.1`） | 恢复无报错；`SHOW data_checksums;` 为 `on`；全量单测/集成测试与监控面板全绿 |
| **Phase 2：PROD 预部署 PG18** | 新建独立 PVC 与 `postgresql-18` Release（沿用 Batch 3 调优 `serverParameters`，初始不对业务切流）；核验 `data_checksums = on`、`password_encryption = scram-sha-256`、扩展可创建 | PG18 Pod Ready，`pg_stat_statements` 与 `postgres_exporter:v0.19.1` 采集正常 |
| **Phase 3：切换窗口（逻辑导入或逻辑复制）** | **方案 A（推荐，短维护窗口）**：① 暂停写入流量（`accounts` / `billing` / Hyperdrive / CronJob）；② 在 PG17 执行最终 `pg_dumpall`（确认零错误）；③ 导入 PG18 并执行 `ANALYZE`；④ 校验每张核心表行数、金额 `SUM` 与序列 `last_value`；⑤ 切换 Service/连接目标至 PG18 并恢复流量。<br>**方案 B（近零停机）**：仅在需要 `<1 min` 停写时采用逻辑复制追平（注意序列不会自动复制，切换前必须同步 `setval`） | 校验和/行数/序列 100% 匹配；登录、计费上报、Hyperdrive、`pg_stat_statements`、`postgres_exporter` 无告警 |
| **Phase 4：观察期与 PG17 下线** | 保留 PG17 PVC 只读冷备 **至少 7–14 天**（停止写入防止脑裂）；完成 PG18 上至少一次 `pg_dumpall` 备份与恢复抽样后再经人工审批下线 PG17 PVC | 连续稳定运行无回归、PG18 备份恢复验证通过 |

### 4. 即时回滚方案

- **切换前（Phase 1–2）**：直接删除/缩容 PG18 资源，PG17 无任何变更。
- **切换窗口内校验失败（Phase 3）**：未恢复写入前直接将 Service/连接目标指回 PG17 并拉起业务，零数据丢失。
- **切换后发现回归（Phase 4 观察期内）**：若 PG18 已接收新写入，**严禁直接丢弃 PG18 切回旧快照**——须先停写并把 PG18 新增增量/最终全量数据回灌或核对确认可接受 RPO 后，再切回保留未动的 PG17 PVC。

---

## 评审签核清单（Sign-off Checklist）

- [ ] **RFC-1**：导出并核实线上 `pg_class.relrowsecurity = true` 全量表清单（覆盖全部 10 张活跃表及 `accounts-native.sql` 中其余 5 张表）
- [ ] **RFC-1**：确认 `identity-accounts.yaml` 解耦方案与 `cmd/accountsvc/main.go:674-842` 启动期 DDL 移除排期
- [ ] **RFC-1**：确认 `xconnect-controller-pg` Hyperdrive 切换窗口与旧 Secret 保留周期
- [ ] **RFC-2**：确认 Go 侧金额类型标准（`shopspring/decimal` vs `pgtype.Numeric` / 微美元 `int64`）与前端 JSON 兼容性
- [ ] **RFC-2**：确认 `billing_ledger` `append_only` 触发器在 Phase 3 回填期的受控维护放行机制
- [ ] **RFC-3**：明确 `>90d` 冷归档合规要求与对象存储归档桶生命周期（及触发阈值 `~50M` 行告警）
- [ ] **RFC-3**：核验是否存在外部系统直接依赖 `billing_ledger(id)` 单列唯一性（确认 PK 调整为 `(id, created_at)` 兼容性）
- [ ] **RFC-4**：确认 Batch 1–3 已在 PROD 落地稳定，且 `ghcr.io/shipyard-kit/postgresql` 的 PG18 镜像已包含兼容版 `pgmq`（对齐线上 `1.8.0`）与 `pg_stat_statements`
- [ ] **RFC-4**：确认 `prod-k3s-v6` 蓝绿并行内存余量及 `PGDATA=/var/lib/postgresql/18/docker`（挂载 `/var/lib/postgresql`）Chart 适配方案
