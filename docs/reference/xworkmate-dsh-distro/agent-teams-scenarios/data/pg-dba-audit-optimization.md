---
title: 场景 #11：开源 PostgreSQL DBA 工具矩阵审计与优化闭环
description: 基于标准 PostgreSQL 开源 DBA 工具矩阵（zero Supabase Cloud 依赖）执行只读健康诊断、锁/慢 SQL 定位、索引膨胀与容量治理、迁移 DDL 阻断与人工审批闭环。
slug: xworkmate-dsh-distro-agent-teams-scenario-pg-dba-audit
lang: zh
tags:
  - xworkmate
  - agent-teams
  - postgresql
  - dba
  - postgres-mcp
  - squawk
  - open-source
---

# 场景 #11：开源 PostgreSQL DBA 工具矩阵审计与优化闭环

> **定位**：面向标准 PostgreSQL **最近三个主版本（PG 17 / PG 18 / PG 19，滚动跟进策略）**的 4-Bot 只读诊断与安全优化闭环。**100% 开源、零专有托管锁定（不依赖 Supabase Cloud 等商业托管平台）**，生产变更、索引删除与 `ALTER SYSTEM` 严格停在人工审批闸门。

---

## 一、典型实战背景（2026-12-23 `account` PG 17.12 案例）

1. **锁等待雪崩止血**：`expire_account_monthly_usage_reset` 在判断账号归属前即获取 `pg_advisory_xact_lock` 并扫描 16 万行 `traffic_minute_buckets`；将短路 `EXISTS (...)` 前置后，热点调用由数分钟降至 **203 ms**，锁等待归零。
2. **只读 DBA 审计发现**：
   - **P0**：`shared_preload_libraries` 未启用 `pg_stat_statements`；高频全表顺序扫描（`account_quota_states` 840 万次、`subscriptions` 105 万次、`overlay_devices` 9 万次）；`postgres_exporter` PG17 不兼容（`pg_ls_waldir` / `checkpoints_timed`）。
   - **P1**：流水表未分区/归档占比 90%+（`traffic_minute_buckets` 520 MB + `billing_ledger` 398 MB，`shared_buffers` 仍为默认 128 MB）；`overlay_enrollment_sessions` 索引膨胀近 30:1（表 1.2 MB / 索引 35 MB）；遗留 46 MB 无主键备份表。
   - **P2**：16 个外键缺失子表索引；热路径触发器/函数修复须回写版本化迁移防止新库回归。

---

## 二、4-Bot 协同 DAG 与职责边界

| Bot ID | 职责 | 权限模式 | 核心产出 |
| :--- | :--- | :--- | :--- |
| `pg-health-auditor` | 采集系统统计视图（`pg_stat_statements`、`pg_stat_user_tables/indexes`、`pg_locks`、`pg_stat_checkpointer`）、膨胀比、无主键表、缺失外键索引与参数基线 | 只读（`SELECT` / 只读副本） | 《PG 健康与容量审计快照》（脱敏聚合，绝不含业务行） |
| `query-lock-profiler` | 使用 `postgres-mcp --access-mode=restricted`、`pg_activity`、`PEV2`、`pgBadger` 分析 Top-N 慢 SQL、执行计划、阻塞链与虚拟索引收益 | 只读（`statement_timeout` 保护） | 《慢查询 / 锁等待 / 虚拟索引优化清单》 |
| `migration-fixer` | 在隔离 `worktree` 编写向前兼容迁移（`CONCURRENTLY` / `NOT VALID` / `lock_timeout` / 短路前置）并跑通 `squawk`（阻断）+ `sqlfluff`（规范）+ 本地 PG17 复验 | 隔离 `worktree` | 可审阅 SQL 迁移 PR + 回滚说明 + manifest checksum 校验 |
| `dba-gatekeeper` | 核验风险分级（P0/P1/P2）、观察周期（`stats_reset >= 30d`）、锁影响与回滚预案 | 人工审批闸门（`hasHumanGate: true`） | 上线/删索引/`ALTER SYSTEM`/重启授权检查单 |

---

## 三、标准开源 PostgreSQL DBA 工具矩阵（零 Supabase Cloud 锁定）

| 层次 / 用途 | 工具 / 扩展 | 许可证 | 核心能力 | 接入与安全要求 |
| :--- | :--- | :--- | :--- | :--- |
| **MCP 只读诊断** | [`crystaldba/postgres-mcp`](https://github.com/crystaldba/postgres-mcp) | **MIT** | 慢 SQL Top-N、增强 `EXPLAIN`、虚拟索引（Hypothetical Indexes）、膨胀与健康检查 | **强制 `--access-mode=restricted`** + 只读副本 DSN + `statement_timeout` |
| **统计与锁内置视图** | `pg_stat_statements` / `pg_stat_user_*` / `pg_locks` / `pg_blocking_pids()` / `pg_stat_checkpointer` | **PostgreSQL** | 归一化慢查询、顺序扫描、零扫描索引、死元组、阻塞链与 PG17 Checkpoint 统计 | 仅授权 `pg_monitor` / `SELECT` 系统视图，禁止 `postgres` 超级用户 |
| **实时 TUI 排障** | [`pg_activity`](https://github.com/dalibo/pg_activity) | **BSD-3-Clause** | 类似 `htop` 的活跃会话、等待事件与阻塞树实时视图 | 仅排障期通过只读账号连接 |
| **健康面板** | [`PgHero`](https://github.com/ankane/pghero) | **MIT** | 慢查询趋势、缺失索引建议、缓存命中率、连接与膨胀概览 | 可按需临时容器启动，不强制常驻写权限 |
| **日志离线复盘** | [`pgBadger`](https://github.com/darold/pgbadger) | **PostgreSQL** | 解析 PostgreSQL 日志生成慢查询、锁等待、Checkpoint 与错误 HTML 报告 | 离线只读日志文件，不直连主库 |
| **执行计划可视化** | [`PEV2`](https://github.com/dalibo/pev2) | **Apache-2.0** | 开源 `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` 可视化分析（替代商业 pgMustard） | 离线/本地静态页面渲染 |
| **CI 迁移 DDL 门禁** | [`Squawk`](https://github.com/sbdchd/squawk) + [`SQLFluff`](https://github.com/sqlfluff/sqlfluff) | **GPL-3.0 / MIT** | PR diff-only 阻断锁表 DDL（非 `CONCURRENTLY`、缺超时、删列等）与 PG 方言风格审计 | 历史迁移冻结基线，只拦截新增迁移（如 `> 2026122301`） |
| **监控采集兼容** | [`postgres_exporter`](https://github.com/prometheus-community/postgres_exporter) | **Apache-2.0** | 对接 PG17+ `pg_stat_checkpointer` 指标并校验最小只读权限 | 避免旧版查询已移除的 `checkpoints_timed` / 无权 `pg_ls_waldir` |

### 配套 Skills

| Skill | 标记 | 作用说明 | 依赖边界 |
| :--- | :---: | :--- | :--- |
| `postgresql-development` | `required: true` | 迁移、约束、索引、锁超时、事务与版本化校验规范 | 本机/开源标准 PG 通用 |
| `observability-slo-and-alerting` | 推荐 | 慢 SQL / 锁等待 / 连接数 / Exporter 兼容告警基线 | 标准指标 |
| `backup-disaster-recovery-and-data-migration` | 推荐 | 大表归档、分区切换、遗留备份表下线前的恢复校验 | 标准 PG 运维 |
| `supabase-postgres-best-practices` | 可选 | 仅作标准 PG 规则参考（无索引外键、RLS/View 安全、连接池） | **不绑定 Supabase Cloud 托管服务** |

---

## 三点五、版本支持策略（滚动跟进最近三个主版本：PG 17 / PG 18 / PG 19）

本场景与 DBA 工具链默认**滚动跟进 PostgreSQL 最近三个主版本**（当前窗口：**PG 17 / PG 18 / PG 19**；当 PG 20 发布时窗口顺延至 18/19/20）：

| 主版本 | GA 发布时间 | 监控 / 统计视图关键差异 | `squawk` / 工具链对齐要求 |
| :--- | :--- | :--- | :--- |
| **PG 17**（当前 `account` 线上基线 `17.12`） | 2024-09 | Checkpoint 统计已从 `pg_stat_bgwriter` 迁至 **`pg_stat_checkpointer`**；移除 `checkpoints_timed` 等旧列 | `.squawk.toml` `pg-version = "17.0"`；`postgres_exporter` 需兼容 PG17 视图 |
| **PG 18**（目标升级 / 兼容验收集） | 2025-09 | `pg_stat_checkpointer` 新增 `num_done`、`slru_written` 等字段；异步 I/O 与统计增强 | `.squawk.toml` 升级仓设为 `"18.0"`；CI 矩阵增加 PG18 验证 |
| **PG 19**（最新主版本 / 前瞻兼容） | 2026-11 | 新增增强型锁统计与 autovacuum 指标视图 | 跟进最新 `postgres_exporter` / `postgres-mcp` / `squawk` 对 PG19 的解析支持 |

- **本机验证建议**：保留 `postgresql@17` 复现线上，按需通过 `brew install postgresql@18 postgresql@19` 或隔离容器跑三版本回归。

---

## 四、7 维场景配置契约

- **知识库 (`knowledgeBases`)**：`pg-dba-audit-matrix`（本场景标准工具矩阵）、`pg-incident-case-archive`（`pg-advisory-lock-pileup-and-dba-audit` 复盘案例）、`deja-pg-waivers`（`/deja` 豁免与历史基线）。
- **自动化 (`automations`)**：周度只读健康快照（`30 2 * * 1`，`read-only`）；PR 新增迁移 diff-only Squawk/SQLFluff（`manual`，`read-only`）；`DROP INDEX CONCURRENTLY` / `VACUUM` / 参数调优人工审批门禁（`human-gated`）。
- **MCP (`mcpServices`)**：`postgres-mcp`（`stdio://uvx postgres-mcp --access-mode=restricted`，`PG_READONLY_REPLICA_DSN`，`readOnly: true`，`required: false`）+ `github-mcp`（`readOnly: true`，`required: true`）。
- **离线降级**：当 `postgres-mcp` 离线或无直连条件时，自动降级为只读 `psql` SQL 巡检脚本 + `pgBadger` 日志解析 + `PEV2` 计划审阅 + 本地 `Squawk`/`SQLFluff` CLI。

---

## 五、安全红线（不可妥协）

1. **绝不使用超级用户或写权限账号做 AI 审计**：强制专用只读角色 + 只读副本（如条件具备）+ `statement_timeout = '10s'`。
2. **输出零业务行数据**：巡检仅采集表名、索引名、行数估值、体积、扫描次数、锁 PID 与脱敏 SQL 指纹。
3. **删索引 / 删表 / 分区 / 参数修改必经人工闸门**：`idx_scan = 0` 且 `stats_reset >= 30d` 仅作候选，须核验业务代码与至少 1 个完整账期后方可 `DROP INDEX CONCURRENTLY`。
4. **禁止修改已上线历史迁移**：通过版本化新迁移（`> cutoff`）修补函数/索引并复验 schema manifest SHA-256。
