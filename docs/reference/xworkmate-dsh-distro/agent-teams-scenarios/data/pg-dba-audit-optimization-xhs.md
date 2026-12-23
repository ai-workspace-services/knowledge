---
title: 用纯开源 PG DBA 工具矩阵，把几分钟锁死压到 203ms（零云厂商锁定）
slug: xworkmate-scenario-pg-dba-audit-xhs
lang: zh
tags:
  - PostgreSQL
  - DBA
  - 开源工具
  - AgentTeams
  - 性能优化
---

# 用纯开源 PG DBA 工具矩阵，把几分钟锁死压到 203ms

线上 PostgreSQL 17 突然出现锁等待堆积，一个账号调用卡死数分钟——修完短路判断后直接降到 **203 ms**。

复盘时我们顺手搭了一套 **不依赖任何商业托管平台（零 Supabase Cloud 锁定）** 的标准开源 PG DBA 工具矩阵，做成 AgentTeams 场景 #11：

- **交互式只读诊断**：`postgres-mcp`（Crystal DBA，强制 `--access-mode=restricted`）+ 只读副本角色
- **统计与锁排查**：`pg_stat_statements` + `pg_activity` + `pg_locks` / `pg_blocking_pids()`
- **计划与日志复盘**：`PEV2`（替代商业 pgMustard）+ `pgBadger` + `PgHero`
- **CI 迁移防回归**：`Squawk`（PR diff-only 阻断锁表 DDL）+ `SQLFluff`（规范检查）
- **4-Bot 闭环**：`pg-health-auditor` → `query-lock-profiler` → `migration-fixer` → `dba-gatekeeper`（人工闸门）

安全底线：
1. 审计严禁超级用户与写权限
2. 输出只含元数据统计，不含任何业务行
3. 删索引 / 改参数 / 历史表清理一律停在人工确认

完整白皮书见 `data/pg-dba-audit-optimization.md`。
