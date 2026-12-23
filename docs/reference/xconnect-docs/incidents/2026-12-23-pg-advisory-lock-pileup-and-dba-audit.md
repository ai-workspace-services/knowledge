---
title: 2026-12-23 PostgreSQL 咨询锁堆积导致账号服务 502/504 故障复盘与 DBA 审计
description: 记录 public.expire_account_monthly_usage_reset 锁顺序缺陷引发的账号登录 502/504 复盘，以及基于 Supabase Postgres Best Practices (v1.1.1) 的 8 大类完整审计矩阵与 Batch 1–5 整改跟踪。
slug: 2026-12-23-pg-advisory-lock-pileup-and-dba-audit
lang: zh
date: 2026-12-23
updated: 2026-12-23
status: active
category: reference
tags: [postgresql, incident, postmortem, dba, audit, advisory-lock, accounts, prod-k3s-v6, supabase-best-practices]
---

# 2026-12-23 PostgreSQL 咨询锁堆积导致账号服务 502/504 故障复盘与 DBA 审计

> **关联文档**：Batch 5 架构演进 RFC（RLS 与最小权限分权、`numeric` 金额列迁移、流水表分区与冷归档）见 [2026-12-23-pg17-batch5-architecture-rfcs.md](2026-12-23-pg17-batch5-architecture-rfcs.md)；历史备份表由来见 [2026-11-23-duplicate-exporter-node-id-billing-pingpong.md](2026-11-23-duplicate-exporter-node-id-billing-pingpong.md)。

## 一、故障概览

- **发生时间**：2026-12-23 19:20–19:32 CST（11:20–11:32 UTC）
- **影响面**：`xconnect.svc.plus` / `console.svc.plus` 登录与账户接口（`POST /api/auth/login`、`GET /api/account/usage/summary` 返回 `504`；`/api/account/policy`、`/api/account/service-readiness` 返回 `502`；页面跳转 `/login?error=session_unavailable`）。
- **直接诱因**：PostgreSQL 17.12（`postgresql-prod/postgresql-postgresql-0`，`account` 库）中 `public.expire_account_monthly_usage_reset(target uuid, dual_bucket boolean)` 发生死循环式无效重算与 `pg_advisory_xact_lock` 锁堆积。
- **恢复与止血**：终止堆积连接并将 `audit_logs` 前置校验移入函数开头短路返回后，该热点账号函数执行时间降至 `203 ms`，`advisory` 锁等待归 `0`，线上完全恢复。

---

## 二、根因分析（死循环式的无效重算）

故障时刻 `account` 库 50/100 活跃连接中有 **28 个连接全部阻塞在 `Lock / advisory`**，最长等待近 4 分钟，全部在排队调用 `SELECT public.expire_account_monthly_usage_reset($1, $2)`。

经核查，全库仅有 1 个账号满足 `period_end <= now()`：
- **`account_uuid`**：`691c5728-be84-48da-b8f6-37418a57e5e8`
- **`period_end`**：`2026-12-23 07:53:10+00`
- **当月 `traffic_minute_buckets` 行数**：**160,086 行**（全表约 164 万行，表 `276 MB` + 索引 `244 MB`）
- **`audit_logs` 是否存在匹配的 `admin.monthly_usage.reset` 记录**：**`false`**（全表仅 16 行活记录）

而旧版函数（源码位于 `shipyard-kit/accounts` 的 `sql/migrations/2026120901_proxy_pause_provenance.up.sql:45-90` 与 `sql/init/accounts-native.sql:54-100`）执行顺序写反了：

1. **前置判断遗漏 `audit_logs` 条件**：仅检查 `period_end <= now()`，放行该账号；
2. **立即持有事务级咨询锁**：`PERFORM pg_advisory_xact_lock(hashtextextended(target::text, 0));`；
3. **在锁内执行重聚合扫描**：扫描该账号本月 **160,086 行** `traffic_minute_buckets` 计算 `usage` 与 `allowance`，触发大量 `DataFileRead` / `BufferIo`；
4. **最终 `UPDATE ... WHERE EXISTS (audit_logs ...)` 条件不满足**：更新 **0 行**，`period_end` 保持过期不变；
5. **级联雪崩**：`GetAccountQuotaState`（`accounting_postgres.go:620`）、`ListProxyBlockedAccountUUIDs`（`accounting_postgres.go:674`）及 `billing-service` 的 `GetQuotaState`（`postgres.go:175`，单样本最多调用 2 次）均在热路径触发该函数，每次请求都重复「加同一把锁 → 扫 16 万行 → 更新 0 行」，串行排队耗尽 `web-saas-accounts` 超时预算，对外表现为 `502/504`。

### 紧急止血修复（已在线上生效）

将 `EXISTS (SELECT 1 FROM public.audit_logs ...)` 合并进函数首行的 `IF NOT EXISTS (...) THEN RETURN; END IF;` 中，在获取 `pg_advisory_xact_lock` 与扫描 `traffic_minute_buckets` 之前直接短路返回，并同步规划为 `audit_logs` 补充面向 `details->>'target_uuid'` 的部分表达式索引（严禁在索引表达式中使用非 `IMMUTABLE` 的 `::timestamptz` 转换）。

> **源码同步**：已在 Batch 1 中通过新增版本化迁移（不修改已冻结的 `<=2026122301` 迁移）并同步 `sql/init/accounts-native.sql` 回填至 `shipyard-kit/accounts`，详见下文「四、Batch 1–5 整改跟踪表」。

---

## 三、Supabase Postgres Best Practices (`v1.1.1`) 8 大类完整审计矩阵

审计基线：
- **线上环境**：`PostgreSQL 17.12`（Debian `17.12-1.pgdg12+1`），单节点 `prod-k3s-v6`（`3.8 GiB` 内存），`account` 库总大小 **`1015 MB`**，缓存命中率 **`73.78%`**（显著低于健康基线 `>99%`）。
- **默认运行参数**：`shared_buffers = 128MB`、`work_mem = 4MB`、`effective_cache_size = 4GB`、`max_connections = 100`、`shared_preload_libraries = ""`，PG 容器限额 `requests 384Mi / limits 512Mi`（线上常驻约 `450Mi`）。
- **代码基线**：`shipyard-kit/accounts`（审计基准 `origin/main` = `1bd9401e`，修复基线 `a79f3fd0`）、`billing-service`（`d0e0386`）、`gitops`（`b95c6ed8`）、`artifacts`（`82c77ac`）。
- **规范框架**：`supabase-postgres-best-practices` `v1.1.1`（8 大类，按影响优先级从 CRITICAL 至 LOW 排序）。

### 汇总总览

| 优先级 | 类别（Prefix） | 影响等级 | 总体结论 | 关键发现（摘要） |
| --- | --- | --- | --- | --- |
| 1 | Query Performance (`query-`) | CRITICAL | **Fail（部分 Pass）** | 缓存命中率 **`73.78%`**；小表高频 `seq_scan`（调用量驱动）、`overlay_devices` 缺失单列/前导条件与重复索引、大表无界扫描；`billing_ledger` / `traffic_minute_buckets` 已有核心复合索引（Pass） |
| 2 | Connection Management (`conn-`) | CRITICAL | **Fail（部分 Pass）** | PG17 运行出厂默认参数，容器限额仅 **`512Mi`**，无超时保护，`distributed-web-saas-fullstack` Chart 摘要滞后于 `artifacts` PR #289；应用侧连接池配置已支持上限（Pass） |
| 3 | Security & RLS (`security-`) | CRITICAL | **CRITICAL Fail** | 全链路共用超级用户 `postgres`（`kv/prod/accounts/runtime`）绕过 RLS；**10 张线上启用 RLS 的表（`accounts-native.sql` 共 15 张）零 `CREATE POLICY`**；`identity-accounts.yaml` 契约冲突；启动期残留 DDL |
| 4 | Schema Design (`schema-`) | HIGH | **Fail（部分 Pass）** | **23 个外键**缺乏非部分前导索引（A–D 分组，PROD 视角 16 个为其子集）；13 处 `double precision`（含资金列）；2 张百万级流水表无分区；无主键遗留备份表 `46 MB`；`ControlledMigrate` 不支持 `CONCURRENTLY`；标识符与约束规范（Pass） |
| 5 | Concurrency & Locking (`lock-`) | MEDIUM-HIGH | **Pass（主缺陷已止血）** | `expire_account_monthly_usage_reset` 锁顺序缺陷已线上止血；其余 **11 个函数 / 38 个触发器**及 Go 侧 `hashtextextended` 锁键与加锁顺序一致性均通过审计 |
| 6 | Data Access Patterns (`data-`) | MEDIUM | **Fail** | `billing-service` 每样本无缓存查 `GetBillingProfile`、双倍调 `GetQuotaState`、冗余预 `SELECT`；`accounts` 存在 N+1 列表查询与空时间范围全量加载 |
| 7 | Monitoring & Diagnostics (`monitor-`) | LOW-MEDIUM | **Fail（部分 Pass）** | 未启用 `pg_stat_statements`；`postgres_exporter` 低于 `v0.17`（报 `checkpoints_timed` 不存在）且复用 `auditor`（报 `pg_ls_waldir` 权限拒绝）；`overlay_enrollment_sessions` 索引膨胀 **30:1**（`StartSessionCleanup` 为死代码，**须保留 `idx_overlay_enrollment_sessions_device_id`**） |
| 8 | Advanced Features (`advanced-`) | LOW | **Warn（Pass / N/A）** | `origin/main` 含 **21 个 JSONB 列**、零 GIN 索引；禁止盲目全量建 GIN，仅对 `audit_logs.details->>'target_uuid'` 建部分表达式索引 |

---

### 1. Query Performance（`query-` · CRITICAL）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `query-missing-indexes` | **Fail** | **A. 小表高频 `seq_scan`（堆仅 1–2 页，PG 因体积小优先顺序扫描，根因是调用频次与 N+1 而非缺 PK）**：<br>• `account_billing_profiles`（7 行，PK `account_uuid`，`seq_scan = 13.69M`）<br>• `account_quota_states`（123 行，PK `account_uuid`，`seq_scan = 8.40M`）<br>• `subscriptions`（2 行，PK `uuid` + `idx_subscriptions_user_uuid`，`seq_scan = 1.05M`）<br>• `overlay_devices`（10 行，复合 PK `(user_uuid, id)`，`seq_scan = 90.5K / idx_scan = 0`）：`internal/overlay/repository.go:593,609,648,662` 仅按 `WHERE id = ?` 查询/更新，无法命中前导列 `user_uuid`。<br>**B. 重复索引**：`accounts-native.sql:3110,3124` 中 `idx_overlay_devices_network(network_id)` 与 `idx_overlay_devices_network_id(network_id)` 完全重复（且与唯一索引 `idx_overlay_devices_network_address(network_id, wireguard_address)` 冗余）。<br>**C. 缓存命中率低**：实测 **`73.78%`**（`1015 MB` 库 vs `128MB` `shared_buffers`）。 | • Batch 1/2：删除重复索引 `idx_overlay_devices_network`（保留 `idx_overlay_devices_network_id`）。<br>• Batch 3：调升 `shared_buffers` 至 `256MB`、`effective_cache_size` 至 `1280MB`、`random_page_cost` 至 `1.1`（SSD `local-path`）。<br>• Batch 4：应用侧加缓存与批加载消除高频小表查询（仅当 `overlay_devices` 增长后才补 `(id)` 索引）。 |
| `query-partial-indexes` | **Warn** | • `audit_logs` 仅存在 `(action, created_at DESC)`（`accounts-native.sql:2939`），导致重置检查全量解析 JSON。<br>• `ListProxyBlockedAccountUUIDs`（`accounting_postgres.go:672-689`）与 `ListSuspendedAccountUUIDs`（`:706-707`）扫描全表（123 行暂可接受）。 | • Batch 1/2：新增部分表达式索引 `idx_audit_logs_monthly_reset_target ON public.audit_logs ((details->>'target_uuid'), created_at DESC) WHERE action = 'admin.monthly_usage.reset'`（**禁用 `::timestamptz` 转换**）。<br>• `account_quota_states > 10K` 行时再补状态部分索引。 |
| `query-index-types` | **Warn** | `billing_ledger`（`398 MB` / `1.64M` 行）缺少以 `created_at` 为前导列的索引。 | • Batch 1/2：新增轻量 `BRIN` 索引 `idx_billing_ledger_created_brin ON public.billing_ledger USING brin (created_at)`。 |
| `query-composite-indexes` / `query-covering-indexes` | **Pass** | • `billing_ledger` 已具备 `idx_billing_ledger_wallet_usd_account`（`2026120301_usage_summary_indexes.up.sql`）与 `idx_billing_ledger_account_created`，匹配 `accounting_postgres.go:453,499,509`。<br>• `traffic_minute_buckets` 已具备 `idx_traffic_minute_buckets_account_bucket` 与 `idx_traffic_minute_buckets_account_summary`。<br>• 大表历史高均值 `seq_scan`（`avg 543,891 rows/seq_scan`）系 `2026120301` 上线前扫描、统计信息陈旧或单重度账号占比约 33%（`~542K / 1.64M`）所致。 | • Batch 2：执行 `ANALYZE` 刷新统计信息。<br>• Batch 4：拦截空 `start`/`end` 无界历史扫描。 |

---

### 2. Connection Management（`conn-` · CRITICAL）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `conn-limits` | **Fail** | • **根因**：`gitops` `services/prod-k3s-v6/postgresql-prod/helmrelease.yaml` 未设置 `serverParameters` 或 `args`；`oci-repository.yaml:10` 固定在 `distributed-web-saas-fullstack@sha256:410f46ab...`，早于引入 `serverParameters` 渲染的 `artifacts` PR #289（`969cfa3`，2026-11-16）。`values.schema.json:231-236` 已支持任意字符串键值。<br>• **OOM 风险**：容器限额仅 `requests 384Mi / limits 512Mi`（线上常驻约 `450Mi`），宿主机总内存 `3.8 GiB`；直接抬高 `shared_buffers` 会触发 OOM Kill。<br>• `max_connections = 100`（线上峰值仅 ~22：12 本地 + 10 Hyperdrive）。 | • Batch 3：升级兼容别名 `distributed-web-saas-fullstack` 的 Chart 摘要至 PR #289+（**保留 compat alias**，避免复现 SIT `gitops#887` 卸载重装故障）；内存调为 `requests 512Mi / limits 768Mi`（若 `kubectl top node` 确认空闲 `>=1.2 GiB` 可进一步用 `768Mi/1Gi`）；设 `shared_buffers: '256MB'`、`effective_cache_size: '1280MB'`、`work_mem: '4MB'`、`maintenance_work_mem: '64MB'`、`max_connections: '60'`、`random_page_cost: '1.1'`。 |
| `conn-idle-timeout` | **Fail** | 出厂默认未配置 `idle_in_transaction_session_timeout`、`idle_session_timeout`、`lock_timeout`、`statement_timeout`，异常事务可长时间占锁（本次咨询锁阻塞近 4 分钟）。 | • Batch 3：`idle_in_transaction_session_timeout: '30s'`、`idle_session_timeout: '10min'`、`lock_timeout: '5s'`、`statement_timeout: '30s'`。<br>• **防误杀**：在 `backup-cronjob.yaml:74`（`pg_dumpall`）、`migratectl` 与 `identity-accounts` 会话中显式配置 `PGOPTIONS="-c statement_timeout=0"`。 |
| `conn-pooling` | **Pass（待收敛上限）** | `accounts`（`cmd/accountsvc/main.go:2085,2090`）、`billing-service`（`cmd/billing-service/main.go:140,143`）、`migratectl`（`cmd/migratectl/api.go:242`、`internal/migrate/db.go:20`）均已支持 `MaxOpenConns`/`MaxIdleConns`；边缘侧已有 Cloudflare Hyperdrive（`xconnect-controller-pg`）。 | • Batch 3/后续：核算并收敛各服务池上限，确保总连接数 `<= 50`（留足 10 个运维/迁移余量）。 |
| `conn-prepared-statements` | **Warn** | Cloudflare Hyperdrive（`pg-xconnect-prod.svc.plus`）运行于事务级连接池模式。 | • 确保 Node/Worker PG 驱动禁用命名预处理语句（`prepare: false` / simple protocol），防止跨会话语句冲突。 |

---

### 3. Security & RLS（`security-` · CRITICAL）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `security-privileges` | **CRITICAL Fail** | • 所有在线与冷备工作负载硬编码 `POSTGRES_USER: postgres`，共用同一 Vault 路径 `kv/prod/accounts/runtime`（`database-vault-secrets.yaml:61-102`）：`accounts`（`helmrelease.yaml:260-263,280`）、`billing`（`L317-320,329`）、`xconnectController`（`L376-379,403`）、冷备 `web-saas-task-session-orchestrator`（`noncore-standby-workloads.yaml:118-123`）与 `web-saas-xworkmate-profile-bridge`（`L206-211`），以及 Cloudflare Hyperdrive（`cloudflared-pg-tunnel.yaml:1-2,19-22`）。<br>• **启动期 DDL 越权漂移**：`cmd/accountsvc/main.go:674-842` 仍在启动时执行 `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE`。<br>• **Pass（基础路径已存在）**：`postgresql-prod/vault-secrets.yaml` 已预置 `admin`（L76）、`operator`（L154）、`auditor`（L232）三套 ExternalSecret，但业务尚未接入。 | • **Batch 5 / RFC-1**：拆分 `accounts_app` / `billing_app` / `hyperdrive_app` / `accounts_migration` / `postgres_exporter` / `auditor`；移除 `main.go` 启动期 DDL；按 Canary 与 Hyperdrive 分阶段无损切换并轮换 `admin` 凭据。 |
| `security-rls-basics` / `security-rls-performance` | **CRITICAL Fail** | • **超级用户绕过 RLS**：业务连接均为 `postgres`，所有 RLS 形同虚设。<br>• **零策略阻断风险**：`accounts/sql/init/accounts-native.sql:4362-4446` 对 **15 张表**启用了 RLS（线上活跃 **10 张**：`finance_*`、`mfa_recovery_codes`、`network_teams*`、`team_agent_enrollments`），但 `accounts/sql/` 内 **0 条 `CREATE POLICY` / `FORCE ROW LEVEL SECURITY`**（仅 `*_test.go` 临时创建）。直接切换至 `NOSUPERUSER NOBYPASSRLS` 角色将导致全部 10 张线上表读写全拒。<br>• **Chart 契约冲突**：`artifacts:...subcharts/postgresql/templates/identity-accounts.yaml:32-47,69-86` 强制 `operator`/`auditor` 无成员关系（`\quit 22`/`24`）、无对象所有权（`\quit 25`/`26`），每次 Helm 升级先全量回收再按空 allowlist（`tables: []`）重授权，且不支持函数 `EXECUTE` 授权。 | • **Batch 5 / RFC-1**：在 `accounts` 新增覆盖全部 10 张线上 RLS 表的显式策略与回归测试；解决 `identity-accounts.yaml` 契约与函数 `EXECUTE` 授权缺口后，再执行灰度切换。 |

---

### 4. Schema Design（`schema-` · HIGH）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `schema-primary-keys` | **Fail** | 生产库滞留遗留备份表 `traffic_minute_buckets_backup_20261123`（**`46 MB` / `47,759,360` B**，**无主键**，0 索引）。**实测修正（`#29`）**：`pg_stat_user_tables.n_live_tup = 0` 系从未 `ANALYZE` 所致，**精确 `SELECT count(*)` 为 `278,619` 行活记录**。<br>**全组织引用扫描（`#20`）**：`gitops`、`playbooks`、`ai-workspace-service/accounts`、`ai-workspace-infra/accounts`、`artifacts` 的 `origin/main` 均为 **0 引用**；全组织仅命中历史文档 `ai-workspace-infra/docs:runbooks/2026-11-23-exporter-node-id-uniqueness-and-billing-pingpong.md:59`。 | • Batch 2：已核验 `postgresql-backup-data` 中 `pg_dumpall` 备份存在且记录精确大小/行数，**未删除**；若需保留历史取证请单独归档后，再经人工确认执行 `DROP TABLE`。 |
| `schema-foreign-key-indexes` | **Fail** | `origin/main` `sql/init/accounts-native.sql` 共 **62 个外键**，其中 **23 个**缺少非部分前导索引（PROD 视角 16 个为其子集，因 `any(indkey)`/部分/复合匹配口径差异）。**完整 A–D 分组见下表**。 | • Batch 1：在 `2026122303` 为 8 张高优先级小表外键补建索引（Group B 的 `task_runs(session_id)` + Group D 的 7 张）。 |
| `schema-data-types` | **Fail** | 存在 **13 处 `double precision` 命中**（12 个列 + `2026122302` 中 1 个 `CHECK`）：`billing_ledger.{amount_delta,balance_after}`、`account_quota_states.current_balance`、`account_billing_profiles.{base_price_per_byte, 4 multipliers}`、`traffic_minute_buckets.multiplier`、`node_health_snapshots.{error_rate,health_score}`、`core_usage_events.quantity`。 | • **Batch 5 / RFC-2**：采用扩展-收缩迁移，**优先迁移资金列**（`billing_ledger.{amount_delta,balance_after}`、`account_quota_states.current_balance`；PAYG 已下线使 `traffic_charge = 0`）；观测/评分指标可保留或延后。 |
| `schema-partitioning` | **Warn（延后）** | `traffic_minute_buckets`（`520 MB` / `1.64M` 行）与 `billing_ledger`（`398 MB` / `1.64M` 行）合计 `918 MB`（占全库 90%+）；当前增速约 `24K 行/天`（`~700K 行/月`、`~7.5 MB/天`），远低于 Supabase 1 亿行分区建议阈值。 | • **Batch 5 / RFC-3**：不作紧急热修；当表逼近 `~50M` 行或产生 **90 天冷归档/留存需求**时按影子分区表方案实施。 |
| `schema-lowercase-identifiers` / `schema-constraints` | **Pass** | 表/列/索引均采用小写 snake_case；核心事实表具备 `append_only` 触发器保护，`users` 具备 `users_no_delete_trg` 禁止硬删。 | • 持续由 Squawk PG17 + CI 门禁守护。 |
| **迁移器 `CONCURRENTLY` 约束** | **Warn（重要运维边界）** | `migratectl controlled-migrate`（`internal/migrate/controlled.go:35-100+`）**强制将每个迁移文件包在 `tx, err := conn.Begin(ctx)` 内**，且 `splitMigrationSQL` 显式拒绝 `BEGIN`/`COMMIT`/`ROLLBACK`/`START`/`END`，因此**无法执行 `CREATE/DROP INDEX CONCURRENTLY` 或 `REINDEX CONCURRENTLY`**（报错 `25001`）。另约 24 个历史文件（含 `2026120901_proxy_pause_provenance.up.sql:1,92`）残留 `BEGIN;...COMMIT;`。 | • **大表操作规范**：先通过 `psql -v ON_ERROR_STOP=1` 自动提交模式（Batch 2）在线执行 `CONCURRENTLY`，再将等效非 `CONCURRENTLY` 的 `IF NOT EXISTS` DDL 写入 `sql/migrations/` 并同步 `sql/init/accounts-native.sql` 保持新库初始化一致。 |

#### 23 个缺少非部分前导索引的外键分组（A–D 完整清单）

| 分组 | 说明与处置策略 | 明细（共 23 处） |
| --- | --- | --- |
| **Group A（4 处）** | 已被非前导复合全量索引覆盖；**延后**（除非出现按该 FK 的父表删除或独立过滤） | 1. `bridge_credentials(tenant_id)`（`bridge_credentials_user_tenant_idx(user_uuid,tenant_id,status)`，`ON DELETE CASCADE`）<br>2. `rbac_role_permissions(permission_key)`（PK `(role_key,permission_key)`，`ON DELETE CASCADE`）<br>3. `referral_settlement_items(reward_id)`（PK `(settlement_id,reward_id)`，`ON DELETE RESTRICT`）<br>4. `traffic_stat_checkpoints(account_uuid)`（PK `(node_id,account_uuid)`，`ON DELETE CASCADE`） |
| **Group B（6 处）** | 仅被部分（partial）前导索引覆盖；保留部分索引，仅高风险可删父表补全量索引 | 5. `finance_invoices(subscription_uuid)`（`WHERE subscription_uuid IS NOT NULL`，`RESTRICT`）<br>6. `mfa_recovery_codes(user_uuid)`（active only，`RESTRICT`）<br>7. `mfa_reset_requests(user_uuid)`（pending only，`RESTRICT`）<br>8. `password_recovery_challenges(user_uuid)`（active only，`RESTRICT`）<br>9. `referral_rewards(referrer_uuid)`（pending/eligible only，`RESTRICT`）<br>10. **`task_runs(session_id)`**（`WHERE client_request_id <> ''`，`CASCADE`）— **高优（Batch 1 补建）** |
| **Group C（2 处）** | 复合外键的前导列已有索引；**延后**（追加写账务表） | 11. `finance_payments(invoice_id,account_uuid,amount_minor,currency)`（`finance_payments_invoice_uk(invoice_id)`）<br>12. `finance_refunds(payment_id,currency)`（`finance_refunds_payment_created_idx(payment_id,created_at)`） |
| **Group D（11 处）** | 完全无索引的单列外键：**7 处立即补建（Batch 1）**；**4 处审计人字段延后**（`users_no_delete_trg` 禁止硬删 `users`） | **立即补建（7 处）**：<br>13. `task_sessions(account_uuid) -> users(uuid)`（`CASCADE`）<br>14. `scheduler_decisions(account_uuid) -> users(uuid)`（`CASCADE`）<br>15. `subscription_extension_ledger(subscription_uuid) -> subscriptions(uuid)`（`RESTRICT`）<br>16. `subscription_lifecycle_states(operation_id) -> finance_operations(id)`（`NO ACTION`）<br>17. `referrals(referral_code) -> referral_codes(code)`（`RESTRICT`）<br>18. `referral_reward_campaign_snapshots(campaign_revision) -> referral_campaign_revisions(revision)`（`RESTRICT`）<br>19. `referral_rewards(invitee_uuid) -> users(uuid)`（`RESTRICT`）<br>**延后（4 处审计人 FK）**：<br>20. `mfa_reset_requests(reviewer_uuid)`<br>21. `referral_campaign_revisions(actor_uuid)`<br>22. `referral_reward_events(actor_uuid)`<br>23. `referral_settlements(completed_by)` |

---

### 5. Concurrency & Locking（`lock-` · MEDIUM-HIGH）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `lock-advisory` | **Pass（缺陷已止血 / 锁键一致）** | • **缺陷**：`public.expire_account_monthly_usage_reset` 在校验 `audit_logs` 前获取 `pg_advisory_xact_lock` 并扫描 16 万行（已线上止血）。<br>• **Pass（锁键一致性）**：`hashtextextended(target::text, 0)`（64-bit）在 SQL 函数、`billing-service/internal/repository/postgres.go:514`、`internal/store/monthly_usage_reset.go:45` 与 `internal/store/operator_proxy_pause.go:39` 完全一致。 | • Batch 1：将线上短路逻辑回填至 `2026122303` 迁移与 `sql/init/accounts-native.sql`。 |
| `lock-short-transactions` / `lock-deadlock-prevention` | **Pass（附轻微提示）** | • Go 侧 `ResetMonthlyUsage`、`SetOperatorProxyPause` 与 `billing-service` `WithAccountTransaction` 均先取 `pg_advisory_xact_lock`；`internal/store/postgres.go:795,806` 与 `:1026,1037` 均按 `account_billing_profiles` → `account_quota_states` 固定顺序加锁。<br>• **轻微提示**：`CreditTopUp`（`accounting_postgres.go:443-447`）直接对 `account_quota_states` 执行 `FOR UPDATE` 未取咨询锁（无死锁环，但可能短暂等待 `billing-service` 事务）。 | • 持续遵循硬规则：**热路径存储过程/触发器严禁在加锁前遗漏轻量短路条件，严禁对百万级流水表做无界扫描**。 |
| `lock-skip-locked` | **Pass / N/A** | 未发现队列轮询型行锁争用热点。 | — |

#### 12 个自定义 PL/pgSQL 函数与 38 个触发器审计清单

`origin/main` 的 `sql/init/accounts-native.sql` 共含 **12 个自定义 PL/pgSQL 函数与 38 个触发器**（线上初期统计 10/22 未计入后期/自动生成的 `trg_*` 时间戳与版本维护触发器）：
- **CRITICAL（已止血、Batch 1 回填）**：`expire_account_monthly_usage_reset(target, dual_bucket)`。
- **Pass（其余 11 个函数均无锁扫描缺陷）**：
  - 轻量索引/主键校验：`guard_pending_account_credentials()`（`FOR KEY SHARE` on `users(uuid)` PK）、`validate_finance_invoice_subscription()`（PK 校验 `subscriptions(uuid)`）、`snapshot_referral_campaign()`（命中 `referral_campaign_effective_idx`）。
  - 纯内存/异常保护：`keep_operator_proxy_pause()`、`reject_finance_fact_mutation()`、`bump_version()`、`set_updated_at()`、`guard_pending_account_deletion()`、`reject_account_lifecycle_event_mutation()`、`reject_referral_campaign_mutation()`、`reject_user_hard_delete()`。

---

### 6. Data Access Patterns（`data-` · MEDIUM）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `data-n-plus-one` | **Fail** | • `billing-service`：`GetBillingProfile`（`postgres.go:324-328`）在 `service.go:421` **每条样本无缓存查询**；`GetQuotaState`（`postgres.go:174-182`）在 `service.go:429,464` **每条样本最多调用 2 次**（连带重复触发 `expire_account_monthly_usage_reset`）。<br>• `accounts`：列表循环内 N+1 调用 `GetAccountQuotaState`（`api/api.go:3790`）、`ListSubscriptionsByUser`（`api/api.go:3809`、`api/stripe_reconciliation.go:291`）及管理端 handler（`admin_plan_groups.go:195,283`、`admin_subscription_records.go:527,575`、`admin_whitelist_groups.go:95,127,339`）。 | • Batch 4（`billing-service`）：`GetBillingProfile` 加短 TTL（10s）内存缓存；复用单次 `GetQuotaState` 结果。<br>• Batch 4（`accounts`）：`api/api.go:3790,3809` 批量加载。 |
| `data-upsert` | **Fail** | `billing-service/internal/repository/postgres.go:76,134` 在写入前执行冗余 `minuteBucketExists` / `ledgerExists` 预 `SELECT`。 | • Batch 4：改为 `INSERT ... ON CONFLICT ... RETURNING (xmax = 0)` 原子判重。 |
| `data-pagination` | **Fail** | • `CountTrafficMinuteBuckets`（`accounting_postgres.go:245-248`，`api/accounting.go:570` `adminCollectorStatus`）执行 `SELECT COUNT(*)`。<br>• `ListTrafficMinuteBuckets`（`accounting_postgres.go:361-365`，`api/accounting.go:577`）无界 `ORDER BY bucket_start ASC`。<br>• `api/accounting.go:534` 在 `start`/`end` 为空时加载单账号全部历史分钟桶（重度账号约 `542K` 行）。 | • Batch 4（`accounts`）：保护空 `start`/`end` 查询上限；`adminCollectorStatus` 评估改用 `pg_class.reltuples` 近似值或缓存计数。 |
| `data-batch-inserts` | **Pass** | `PruneExpiredEnrollmentSessions` 已采用分批清理逻辑（问题在于未接入启动，见 Monitoring）。 | • Batch 1/2：按 500–1000 行分批清理。 |

---

### 7. Monitoring & Diagnostics（`monitor-` · LOW-MEDIUM）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `monitor-pg-stat-statements` | **Fail** | `SHOW shared_preload_libraries;` 为空，无法统计历史慢查询 Top-N 与累计耗时；同时未配置 `log_min_duration_statement`。 | • Batch 3：`shared_preload_libraries: 'pg_stat_statements'`、`pg_stat_statements.max: '2000'`、`pg_stat_statements.track: 'top'`、`log_min_duration_statement: '250ms'`；PG Pod 重启后执行 `CREATE EXTENSION IF NOT EXISTS pg_stat_statements;`。 |
| **`postgres_exporter` PG17 与权限报错** | **Fail** | • `gitops` `postgresql-prod/helmrelease.yaml:66-72`（同病：`sit-k3s-v6/postgresql-sit/helmrelease.yaml:71-74`）使用 `artifacts` `values.yaml:55` 固定的旧镜像 `postgres-exporter@sha256:386b12d1...`（早于 `v0.17`），报 `column "checkpoints_timed" does not exist`（PG17 已移至 `pg_stat_checkpointer`）。主机角色 `playbooks:roles/vhosts/postgres_exporter/defaults/main.yml:3` 已在 `0.19.1`。<br>• 违反 `subcharts/postgresql/README.md:48` 复用 **`auditor`** 账号（零角色成员，`identity-accounts.yaml:78`），持续报 `permission denied for function pg_ls_waldir`；且严禁给 `auditor` 授 `pg_monitor`（会触发 Helm Job `\quit 24`）。 | • Batch 3（`artifacts`）：升级 `metrics.image` 至 `postgres-exporter:v0.19.1`（并可选透出 `metrics.args`）。<br>• Batch 3（`gitops`）：新建专用 `postgres_exporter` 登录角色（`GRANT pg_monitor`）与 Vault 路径 `kv/prod/database/postgresql/exporter`、ExternalSecret `postgresql-exporter`，修复 `prod` 与 `sit` `helmrelease.yaml` 并建议将 `metrics.resources.limits.memory` 从 `64Mi` 提至 `96Mi`。 |
| `monitor-vacuum-analyze` | **Pass（Batch 2 已止血，待 Batch 1 挂载定时清理）** | • `overlay_enrollment_sessions` 整改前总大小 **`36 MB`**：表体仅 `1.2 MB`（`2,881` 行 / 过期 `>24h` 实测 `63` 行；早先观测窗口含 2,815 行已过期记录），4 个索引膨胀至 **`35 MB`**（索引/表比近 **30:1**）。<br>• **根因（死代码）**：`internal/overlay/cleanup.go:18-72` 已实现 `PruneExpiredEnrollmentSessions` 与 `StartSessionCleanup`（默认 1h 周期 / 24h 保留期），但 `git grep StartSessionCleanup` 仅命中 `cleanup.go`，**从未在 `cmd/accountsvc/` 启动**。<br>• **关键索引纠偏（保留！）**：`idx_overlay_enrollment_sessions_device_id`（`accounts-native.sql:3152`）虽在观测窗口内 `idx_scan = 0`，但 `DeleteNetwork`（`internal/overlay/repository.go:322-324`）执行 `DELETE FROM overlay_enrollment_sessions WHERE device_id IN ?`，**必须保留，严禁删除**！ | • Batch 1：在 `cmd/accountsvc/main.go` 挂载 `StartSessionCleanup`（支持 context 优雅退出）。<br>• **Batch 2（已完成）**：分批删除 63 行过期 `>24h` 行 + `REINDEX TABLE CONCURRENTLY`（索引 **`35 MB` → `584 kB`，回收 `-34.26 MiB` / `-98.36%`**；`device_id` 索引已保留并从 `1816 kB` 降至 `40 kB`）+ `ANALYZE`。 |
| `monitor-explain-analyze` | **Pass** | 故障已通过 `pg_stat_activity`、表/索引统计与函数执行计划闭环定位。 | • Batch 2：保留 `audit_logs` 索引创建后的 `EXPLAIN` 实测证据。 |

---

### 8. Advanced Features（`advanced-` · LOW）

| 规则 ID | 状态 | 实测现状 / 证据 | 整改方案与归属 |
| --- | --- | --- | --- |
| `advanced-jsonb-indexing` | **Warn** | `origin/main` 共含 **21 个 `jsonb` 列**（`2026122302` 之前 16 个 + `2026122302` 新增 5 个），当前 **0 个 GIN 索引**。**严禁盲目对全部 21 列建立 GIN 索引**（会造成显著写放大与膨胀）。 | • Batch 1/2：仅针对热点谓词补充部分表达式索引 `idx_audit_logs_monthly_reset_target`；未来仅在确实出现通用 `@>` 包含查询时按需增加 `gin (details jsonb_path_ops)`。 |
| `advanced-full-text-search` | **Pass / N/A** | 当前 `account` 核心库无全文检索需求。 | — |

---

## 四、Batch 1–5 整改跟踪表

> [!NOTE]
> 以下 commit SHA、PR 链接与生产前后实测指标已按 2026-12-23 主线程收口状态回填。

| 批次 | 范围与载体 | 核心整改内容 | 状态 | Commit / PR | 关键验证 / 线上前后对比 |
| --- | --- | --- | --- | --- | --- |
| **Batch 1** | `shipyard-kit/accounts`<br>分支 `fix/pg-dba-batch1-batch4`<br>（worktree `accounts-pg-dba-fixes`） | • 新增迁移 `2026122303_db_perf_hotfix`（无 `BEGIN/COMMIT`，兼容 `ControlledMigrate`）回填 `expire_account_monthly_usage_reset` 短路修复<br>• `idx_audit_logs_monthly_reset_target`（无 `::timestamptz`）、删 `idx_overlay_devices_network`、补 8 处高优外键索引、加 `idx_billing_ledger_created_brin`<br>• 同步 `sql/init/accounts-native.sql`<br>• 在 `cmd/accountsvc/main.go` 挂载 `StartSessionCleanup` | **PR 已开** | `212699e4` · [accounts#423](https://github.com/shipyard-kit/accounts/pull/423) | 本地 PG 17.11 `down→up→up` 通过；`go test` 全绿（`squawk`/`sqlfluff` 本机未安装，按 `.squawk.toml` PG17 规范编写，待 CI 校验） |
| **Batch 2** | `prod-k3s-v6` 线上无损维护<br>（`postgresql-prod/postgresql-postgresql-0`，`account` 库） | • 核验 `postgresql-backup-data` 最新 `pg_dumpall` 备份<br>• 分批清理 `overlay_enrollment_sessions` 过期 `>24h` 行（63 行）+ `REINDEX TABLE CONCURRENTLY`（**保留** `idx_overlay_enrollment_sessions_device_id`）<br>• `DROP INDEX CONCURRENTLY IF EXISTS idx_overlay_devices_network`（线上不存在，安全 no-op）<br>• `CREATE INDEX CONCURRENTLY idx_audit_logs_monthly_reset_target` & `idx_billing_ledger_created_brin`<br>• `ANALYZE` 四张核心表<br>• 核实 `traffic_minute_buckets_backup_20261123` 行数/大小与 PG18 预检事实 | **已完成**（遗留备份表待人工确认） | 线上无锁维护（`#29` / `#30`） | • 最新备份：`pg_all_databases_20261223_110001.sql.gz`（`93M`，`2026-12-23 19:00:48 +0800`）<br>• DB `account`：`1019 MB` → **`985 MB`（`-34.17 MiB`）**<br>• `overlay_enrollment_sessions` 索引：`35 MB` → **`584 kB`（`-34.26 MiB` / `-98.36%`）**<br>• `indisvalid = false`：**`0`**；等待锁：**`0`**<br>• `audit_logs` `EXPLAIN`：`Seq Scan` `0.129 ms / 20 buf` → `Index Scan` **`0.025 ms / 1 buf`**（5.2× 提速）<br>• `billing_ledger` BRIN：**`+24 kB`**，`Bitmap Index Scan` `4.131 ms`<br>• 累计缓存命中率：`73.74%` → `73.79%`（待 Batch 3 调升 `shared_buffers` 后显著抬升）<br>• 遗留备份表：**`278,619` 行 / `46 MB`（待用户确认是否删除）** |
| **Batch 3** | `artifacts`（`fix/pg17-exporter-v0191`）+<br>`gitops`（`fix/pg17-tuning-and-exporter`） | • `artifacts`：升级 `metrics.image` 至 `postgres-exporter:v0.19.1`（可选暴露 `metrics.args`）<br>• `gitops`：PG 容器 `512Mi/768Mi` + `serverParameters`（含 `pg_stat_statements`、`shared_buffers=256MB`、`max_connections=60`、各类超时）<br>• `backup-cronjob.yaml` 加 `PGOPTIONS="-c statement_timeout=0"`<br>• 专用 `postgres_exporter` 角色与 ExternalSecret（修复 `prod` 与 `sit`） | **PR 已开**（`gitops` Draft） | • `artifacts`: `6c131a0` · [artifacts PR](https://github.com/shipyard-platform/artifacts/pull/318)<br>• `gitops`: `df4d2358` · [gitops#1279](https://github.com/shipyard-platform/gitops/pull/1279) | • `helm lint` / `helm template` / `kubectl kustomize` 全绿；`test_web_saas_independent_releases.py` 8/8 通过<br>• 前置运维（Vault `kv/{prod,sit}/database/postgresql/exporter`、PG 角色 `GRANT pg_monitor`、Chart 摘要推进、`CREATE EXTENSION pg_stat_statements`）：`待执行` |
| **Batch 4** | `billing-service`（`fix/pg-dba-batch4-queries`）+<br>`accounts`（`fix/pg-dba-batch1-batch4`） | • `billing-service`：`GetBillingProfile` 短 TTL（10s，上限 10000 含负缓存）缓存、合并双倍 `GetQuotaState`、`INSERT ... ON CONFLICT ... RETURNING (xmax = 0)`<br>• `accounts`：`api/api.go:3790,3809` N+1 批加载、`api/accounting.go:534` 空时间范围防护、`adminCollectorStatus` count 优化 | **PR 已开** | • `billing-service`: `2c0cb67` · [billing-service#78](https://github.com/shipyard-kit/billing-service/pull/78)（**CI 全绿**）<br>• `accounts`: `212699e4` · [accounts#423](https://github.com/shipyard-kit/accounts/pull/423) | • `billing-service`: `go vet` + `go test -race ./...` 全绿；GitHub CI 5/5 通过<br>• `accounts`: `TestAdminTrafficAccountDefaultsToBoundedRange`、`TestAdminListUsersUsesBatchStore` 与相关包单测通过 |
| **Batch 5** | 架构演进 RFC（本文同目录文档） | • **RFC-1**：RLS 策略补齐与非 Superuser 最小权限分权切换<br>• **RFC-2**：金额与余额列 `double precision` → `numeric` 扩展-收缩迁移<br>• **RFC-3**：`traffic_minute_buckets` / `billing_ledger` 按月 `RANGE` 分区与 90 天冷归档<br>• **RFC-4**：PostgreSQL 17.12 → PostgreSQL 18.x 安全升级方案（蓝绿新 PVC + 逻辑导入） | RFC 已起草（待评审） | [2026-12-23-pg17-batch5-architecture-rfcs.md](2026-12-23-pg17-batch5-architecture-rfcs.md) | 架构评审与排期：`待评审`（PG18 预检已完成，`#30`） |

---

## 五、推荐引入的 PostgreSQL DBA 工具链

1. **CI 迁移静态审计（防坏 SQL 合入）**：
   - **`squawk`**（Rust CLI，已在 `shipyard-kit/accounts` PR #421 升级至 PG17 规则）：在 PR 阶段自动拦截缺 `CONCURRENTLY` 建索引、大表加非空列锁表、危险 `ALTER TABLE` 重写等问题。
   - **`sqlfluff`（PostgreSQL dialect）**：统一迁移 SQL 格式与基础反模式检查。
2. **线上只读 DBA 诊断与 MCP 集成**：
   - **`postgres-mcp`（Crystal DBA / Postgres MCP Pro，只读模式）**：结合 `pg_stat_statements` 自动输出缓存命中率、表/索引膨胀、`EXPLAIN ANALYZE` 索引建议与健康评分（生产环境务必绑定只读 DB 角色 `auditor`）。
   - **Supabase Postgres Best Practices Skill（`v1.1.1`）**：提供 8 大类索引、连接、安全/RLS、Schema、锁与监控评审规范。
   - **内置 `postgresql-development` 技能**：开发/评审迁移前同步加载，配套本库定期只读巡检脚本。
