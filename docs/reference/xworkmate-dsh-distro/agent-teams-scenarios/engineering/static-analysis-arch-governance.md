---
title: 场景白皮书（engineering）：静态分析、代码质量与架构约束治理闭环（static-analysis-arch-governance）
description: XWorkmate 第 10 个通用 AgentTeams 内置场景技术白皮书：围绕「代码质量门禁 vs 架构约束门禁 vs 周度清理巡检」三层职责矩阵、三阶段小步快跑演进路线与纯开源零常驻 CLI 工具栈，构建 4-Bot 静态分析与技术债治理闭环。
slug: xworkmate-dsh-distro-scenario-engineering-static-analysis-arch-governance
lang: zh
tags:
  - xworkmate
  - agent-teams
  - engineering
  - static-analysis
  - architecture-governance
  - code-quality
  - tech-debt
  - open-source
  - whitepaper
---

# 场景白皮书（`engineering`）：静态分析、代码质量与架构约束治理闭环（`static-analysis-arch-governance`）

> [!NOTE]
> 本文档为 **XWorkmate 第 10 个通用 AgentTeams 场景（已合入代码实现）** 的参考技术白皮书，所属分类为 **`engineering`（工程协同 / Engineering）**。
> 场景定义单源来自 `agent-teams-catalog.ts` 与 `scenario-config-dimensions.ts`，核心与扩展依赖严格遵循**纯开源免费优先（MIT / Apache-2.0 / GPL-compatible CLI，零商业 SaaS 订阅锁定、零常驻分析服务端）**原则，且保持**组织中立（org-agnostic）**，可复用于任意多语言微服务与 GitOps 仓库矩阵。

---

## 一、背景与场景定位

随着多仓库微服务、前端 Monorepo、数据库迁移脚本与声明式 GitOps 配置并行演进，单靠人工 Code Review 或零散的 Linter 配置极易陷入四类失控局面：

1. **PR 门禁边界混杂与“假绿”风险**：把全仓存量技术债扫描直接塞进 PR 阻断门禁会导致“改一行代码报几百条历史债”；反过来若加 `continue-on-error: true` 或缺失二进制校验，又会让安全/质量门禁形同虚设。
2. **死代码、僵尸依赖与跨层违规持续堆积**：TS/Next.js 未使用导出与循环依赖、Go 不可达函数与跨包越权引用、重复代码块、历史遗留组织名/废弃 Action 引用在日常迭代中无人收口。
3. **数据库 DDL 与 GitOps 配置债缺乏早期拦截**：高危锁表迁移（无 `CONCURRENTLY` 建索引、危险改列类型）、未校验的 K8s/Flux CRD、以及生产库长期零扫描大索引和僵尸表缺乏周期性量化视图。
4. **商业静态分析平台运维与授权成本高**：传统常驻代码分析服务器既消耗集群内存，又常绑定专有规则插件与商业许可证，不利于开源项目与轻量化工程团队落地。

`static-analysis-arch-governance` 通过 **2 路只读深度审计 + 1 路隔离 worktree 增量修复 + 1 道人工审批治理闸门（4-Bot DAG）**，以 **纯开源 CLI + GitHub Actions 驱动** 的零常驻架构，将「PR 快速质量底线」「PR 架构边界棘轮」与「周度清理巡检与热点排序」清晰分层，让技术债可量化、可清理、只降不升。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 契约配置值 |
| :--- | :--- |
| `id` | `static-analysis-arch-governance` |
| `category` | `engineering`（中文：`工程协同` / 英文：`Engineering`） |
| `badgeZh` / `badgeEn` | `静态治理` / `Static Arch` |
| `titleZh` | `静态分析、代码质量与架构约束治理闭环` |
| `titleEn` | `Static Analysis, Code Quality & Architecture Governance Loop` |
| `summaryZh` | `基于纯开源 CLI 工具栈按「PR 质量门禁 / 架构约束棘轮 / 周度清理巡检」三层职责矩阵执行 4-Bot 静态治理，覆盖死代码清理、依赖边界、Flutter/Dart UI（flutter analyze / dart_code_linter）、高危 SQL/GitOps、Ansible/IaC（ansible-lint / tflint / Checkov / Trivy）与跨仓目录布局契约（ls-lint / Conftest）及 90 天重构热点排序。` |
| `summaryEn` | `Run a pure open-source CLI 4-bot governance loop across PR quality gates, architecture boundary ratchets, and weekly tech-debt audits covering dead code, dependency boundaries, Flutter/Dart UI (flutter analyze / dart_code_linter), risky SQL/GitOps, Ansible/IaC (ansible-lint / tflint / Checkov / Trivy), cross-repo directory-layout contracts (ls-lint / Conftest), and 90-day churn hotspots.` |
| `deliverableZh` | `三层静态治理矩阵 + 统一周报 Issue（可删 Top 10 / 重构热点 Top 10 / 架构债） + 隔离 worktree 修复 PR + 人工放行检查单` |
| `deliverableEn` | `3-Layer Governance Matrix + Unified Weekly Audit Issue (Deletable Top 10 / Refactor Hotspots / Arch Debt) + Isolated Worktree Fix PR + Human Sign-Off Checklist` |
| `hasHumanGate` | `true`（强制启用规则阻断升级、大面积删代码 PR 与高危清理前的人工审批闸门） |
| `source` | `curated`（内置精选场景 #10） |

---

## 三、4-Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Trigger["PR 变更 / 周度 Cron (周一 01:30 UTC) / 手动盘点"] --> QA["1. quality-auditor (代码质量与死代码审计 · 只读)"]
    Trigger --> AG["2. arch-guard (架构边界与配置/SQL 守卫 · 只读)"]
    QA --> Fixer["3. cleanup-fixer (规则配置与安全清理 · 隔离 worktree)"]
    AG --> Fixer
    Fixer --> Gate["4. governance-gatekeeper (治理闸门与周报发布 · 人工审批)"]
    Gate -. "人工批准后合并清理 PR / 升级 Blocking 门禁 / 更新周报 Issue" .-> Merge["三阶段渐进收敛与主干护栏"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文标签 | 权限边界 | 泛化核心职责 |
| :--- | :--- | :--- | :--- |
| `quality-auditor` | `Quality-Auditor (质量与死代码审计)` / `Quality-Auditor (Quality & Dead Code)` | **严格只读** | 盘点各仓库既有 CI、测试与静态检查基线；运行 `Knip`、`deadcode`、`golangci-lint`（`unused`/`unparam`/`gocognit`/`nestif`）、`dart format --output=none --set-exit-if-changed`、`flutter analyze`、`dart_code_linter`（`check-unused-files` / `check-unused-code` / 复杂度）、`dependency_validator`、`flutter build --analyze-size`、`jscpd`、`gitleaks`、`actionlint` 以及 `yamllint`、`ansible-lint`、`ansible-playbook --syntax-check`、`ansible-test`、`tofu fmt -check`（`validate`）、`ls-lint`，结合 90 天 `git log` Churn 输出「可立刻删除 Top 10」与「重构热点 Top 10」，并显式区分 `ok` / `skipped` / `failed` 状态（严禁假绿）。 |
| `arch-guard` | `Arch-Guard (架构边界与配置守卫)` / `Arch-Guard (Arch & Config Guard)` | **严格只读** | 校验跨层与循环依赖（`dependency-cruiser` / `golangci-lint` `depguard` / `lakos` / `import_lint`）、Flutter/Dart UI 架构与无障碍约束（`dart_code_linter` Widget 反模式与嵌套深度、`custom_lint` / `riverpod_lint`、`flutter_a11y_agent` WCAG 审查）、`Opengrep` 遗留命名与不安全模式规则、`Squawk` / `SQLFluff` PostgreSQL 迁移高危 DDL 检查、`KubeLinter` / `kubeconform` / `flux-local` K8s 与 GitOps 配置合规性、Ansible/IaC 静态规范与安全检查（`tflint`、`terraform-docs --output-check`、`Checkov`、`Trivy` `trivy config`、`molecule`）、跨仓目录布局契约（`Conftest` OPA/Rego 与仓内 `repository-layout-contract` / `unittest`），以及严格只读角色的 DB 僵尸索引巡检口径。 |
| `cleanup-fixer` | `Cleanup-Fixer (规则落地与安全清理)` / `Cleanup-Fixer (Rule & Cleanup PR)` | **隔离 `worktree` 读写** | 在独立 Git `worktree` 中按三阶段小步快跑提交最小变更：落地 YAML/TOML 工具配置、目录布局契约（`.ls-lint.yml`、`Conftest`/布局契约测试）、Ansible/IaC lint 配置、补齐共享 `reusable-static-audit.yml` 与周报渲染脚本、清理经双路核验的低风险死代码/僵尸依赖/过期 workflow，并跑通类型检查、单测与回归验证（严格遵守 YAML-only 等仓库硬约束）。 |
| `governance-gatekeeper` | `Governance-Gatekeeper (治理闸门与审批)` / `Governance-Gatekeeper (Human Gate)` | **人工审批闸门前置** | 汇总三层矩阵执行完整性、误报收敛证据、回滚预案与统一周报 Markdown；在合入清理 PR、将 `Opengrep` / `depcruise` / `Squawk` 从周报预警升级为 PR Blocking 阻断、修改分支保护规则或发布 DB 索引清理建议前，强制停在人工确认闸门等待签字放行。 |

> [!IMPORTANT]
> **防假绿与安全边界红线**：
> 1. Layer 1 / Layer 2 PR 门禁**严禁使用 `continue-on-error: true`**；所有外部 GitHub Actions 必须固定完整 commit SHA，CLI 二进制须固定版本并校验 SHA-256。
> 2. 尊重目标仓既有约束（例如 GitOps 仓若要求 YAML-only，则严禁提交 `.json` 配置文件或可执行脚本，规则与脚本应托管在共享组织仓）。
> 3. 数据库健康巡检仅允许通过受限只读角色连接只读副本执行脱敏聚合查询（`pg_stat_user_tables` / `pg_stat_user_indexes`），严禁使用超级用户或具备写权限的凭据，任何 `DROP INDEX CONCURRENTLY` 仅作人工复核候选清单。

---

## 四、「代码质量门禁 vs 架构约束门禁 vs 周度清理巡检」三层职责矩阵

遵循 **「零常驻服务、纯开源 CLI、GitHub Actions 驱动」** 原则，严格隔离执行时机、阻断策略与输出形式：

| 维度 | Layer 1：代码质量门禁（PR 快速底线） | Layer 2：架构约束门禁（PR 边界 / Ratchet） | Layer 3：周度清理巡检（Scheduled Audit） |
| :--- | :--- | :--- | :--- |
| **核心目标** | 拦截低级错误、密钥泄露、语法/契约破损，保护主干可构建性 | 拦截跨层违规、目录契约破坏、新增历史遗留命名与高危 DB 变更 | 发现可删除代码/依赖、识别重构高价值热点、量化存量债务趋势 |
| **触发方式** | `pull_request`（+ `push: main` 按需） | `pull_request`（路径过滤须覆盖全部输入） | `schedule`（建议每周一 `01:30 UTC` / 北京时间 `09:30`）+ `workflow_dispatch` |
| **阻断策略** | **Blocking（硬红灯）** | **Blocking（增量/新违规）**；存量债务通过 baseline 棘轮（只降不升） | **Non-blocking（永不阻断研发 PR）**，统一汇总为周报 Issue |
| **目标耗时 / 权限** | ≤ 3–5 分钟；`permissions: contents: read` | ≤ 2 分钟；`permissions: contents: read` | ≤ 15 分钟；`contents: read` + `issues: write`（DB 只读巡检使用独立最小只读凭据） |
| **TS / Next.js** | `tsc --noEmit`、`eslint`、`vitest run` / `node --test`、`gitleaks`、`actionlint` | 既有边界检查脚本 + `dependency-cruiser` 增量检查（禁循环依赖与反向跨层）+ `Opengrep` diff 模式（仅扫 PR 新增行） | `Knip`（未使用文件/导出/依赖）、`dependency-cruiser` 全量清单、`jscpd`（`>= 10` 行重复块）、`Opengrep` 全仓存量、`git log` 90 天 Churn 热点 |
| **Go** | `go vet ./...`、`go test -race ./...`、`gitleaks`、`actionlint` | `golangci-lint`（`depguard` 包边界 + `errorlint`/`bodyclose`，配合 `--new-from-rev=origin/main`）+ `Opengrep` diff 模式 | `deadcode`（并列展示 `deadcode -test ./...` 与生产入口 `deadcode ./...`）、`golangci-lint`（`unused`/`unparam`/`ineffassign`/`gocognit`/`nestif`）、`jscpd`、`Opengrep` 全仓 + 90 天热点 |
| **Flutter / Dart UI** | `dart format --output=none --set-exit-if-changed .`、`flutter analyze --fatal-infos`、`flutter test`、`gitleaks`、`actionlint`（`analysis_options.yaml` 显式排除 `*.g.dart` / `*.freezed.dart` / `l10n`） | `dart_code_linter`（DCL，MIT 开源 `DCM` 替代，拦 Flutter Widget 反模式、非空断言与复杂度阈值）+ `custom_lint` / `riverpod_lint` + `lakos` / `import_lint`（禁止 `presentation/widgets` 直连 `data/repository` 或循环依赖）+ `Opengrep` diff 模式 | `dart_code_linter` 全量（`check-unused-files` / `check-unused-code` / `check-unused-l10n` + 圈复杂度/最大嵌套深度）+ `dependency_validator`（僵尸依赖与传递依赖越权）+ `jscpd`（Dart 重复块）+ `flutter build --analyze-size`（包体积趋势）+ `flutter_a11y_agent`（WCAG 无障碍与语义树巡检）+ 90 天 Churn 热点 |
| **PostgreSQL** | 既有 PG 集成 fixture 测试、`gitleaks`、`actionlint` | `Squawk`（仅扫 PR 新增/修改的 `*.up.sql`，拦截锁表/无并发建索引/高危改列）+ `SQLFluff`（`--dialect postgres`） | `SQLFluff` 全仓债务统计、`jscpd`（SQL 重复脚本）、**只读 DB 巡检**（零扫描大索引、低活性僵尸表、脱敏聚合） |
| **K8s / Flux / GitOps** | 既有 YAML-only / Schema 校验、`gitleaks`、`actionlint`、`kubeconform`（含 Flux CRD） | 既有仓内校验脚本 + `Opengrep` diff 模式（禁旧镜像前缀、`latest` 无 digest）+ `flux-local test`（仅扫活跃或受改动 overlay） | `KubeLinter` 全仓扫描（活跃路径与规划路径分组展示）、`flux-local diff` 渲染健康检查、`Opengrep` 全仓 + 90 天配置热点 |
| **Ansible / Playbooks** | `yamllint`、`ansible-playbook --syntax-check`、`ansible-test`（Collection Sanity）、`ansible-lint`（`--profile production` / `shared`）、`gitleaks`、`actionlint` | `ansible-lint` 严格规则（FQCN、Role 标准目录结构、幂等与变量命名）+ `Checkov` / `Trivy`（`trivy config`）增量配置安全校验 + `molecule`（关键 Role 双跑幂等收敛） | `molecule` 全量 Role 集成与收敛回归、`Checkov` / `Trivy` 全仓配置债扫描、`Opengrep` 全仓 + 90 天配置热点 |
| **Terraform / OpenTofu / IaC** | `tofu fmt -check` / `tofu validate`（兼容 `terraform fmt -check` / `validate`）、`gitleaks`、`actionlint` | `tflint`（含云厂商规则插件，拦未使用变量/输出与废弃属性）、`terraform-docs --output-check`（模块 `README.md` 一致性）、`Checkov` / `Trivy`（`trivy config`）高危安全策略阻断 | `tflint` 全量模块债务统计、`Checkov` / `Trivy` 全仓安全债汇总、`Opengrep` 全仓 + 90 天模块热点 |
| **跨仓目录结构与命名契约** | `ls-lint`（`.ls-lint.yml` 声明式校验目录层级与 `snake_case` / `kebab-case` 命名）+ 仓内目录布局单元测试（如 `repository-layout-contract` / `unittest`） | `Conftest`（OPA / Rego）约束允许顶层目录与组织红线（如禁业务脚本散落根目录、禁 GitOps 出现 `.json`） | 全仓命名与目录漂移清单、与 `execution-ownership-migration` 归属边界对账 |

---

## 五、三阶段小步快跑演进路线

所有阶段均以共享复用资产（`reusable-static-audit.yml`、`legacy-rules.yaml`、`render_weekly_report.py`、`upsert_weekly_issue.sh`）为底座，避免多仓复制粘贴脚本：

| 阶段 | 聚焦目标 | 核心开源 CLI 组合 | 最小交付物与防误报要点 |
| :--- | :--- | :--- | :--- |
| **Phase 1：立刻能删代码** | 建立零常驻周报底座、消除安全/门禁明显盲区、快速产出高置信度可删除候选 | `Knip` + `deadcode` + `flutter analyze` + `dart_code_linter`（`check-unused-files` / `check-unused-code`）+ `Opengrep`（首批 5–10 条通用/遗留模式规则）+ 补齐缺失 `gitleaks` / `go vet` / `actionlint` | 显式声明框架约定入口（如 Next.js App Router、脚本目录）避免 `Knip` 误报；Flutter/Dart 侧在 `analysis_options.yaml` 显式排除 `*.g.dart` / `*.freezed.dart` / `l10n` 生成代码；Go 侧区分 `deadcode -test ./...` 与 `deadcode ./...`；`Opengrep` 先在周报收敛至 0 误报，再于 PR 开启 diff-only 阻断。 |
| **Phase 2：指导重构拆解** | 用依赖边界、代码重复度与 90 天 Churn 热点驱动架构治理 | `jscpd` + `dependency-cruiser` + `golangci-lint`（`depguard` / `gocognit` / `nestif`）+ `dart_code_linter`（圈复杂度/嵌套深度）+ `custom_lint` / `riverpod_lint` + `lakos` + `dependency_validator` + `flutter build --analyze-size` + `flutter_a11y_agent` + 90 天热点评分 | 将仓库架构约束（如组件层禁直连服务端层、`internal/*` 禁反向依赖 `cmd/*`、`presentation/widgets` 禁直连 `data/repository`）编码进 `.dependency-cruiser.cjs`、`.golangci.yml` 与 `analysis_options.yaml`；PR 侧仅检查 `--new-from-rev=origin/main` 防存量爆炸；周报按 `score = log2(1 + commits_90d) * (1 + cognitive_complexity/20 + duplicated_lines/50)` 排序 Top 10（Flutter/Dart 侧接入 `dart_code_linter` 复杂度与包体积/无障碍趋势）。 |
| **Phase 3：配置、IaC 与 DB 债** | 覆盖 GitOps / K8s / Flux、Ansible / Terraform / OpenTofu、跨仓目录布局契约与 PostgreSQL 高危 DDL / 僵尸索引 | `kubeconform` + `KubeLinter` + `flux-local` + `ansible-lint` + `yamllint` + `ansible-playbook` / `ansible-test` + `molecule` + `OpenTofu` (`tofu`) + `tflint` + `terraform-docs` + `Checkov` + `Trivy` + `ls-lint` + `Conftest` + `SQLFluff` + `Squawk` + 只读 PG 统计视图 | 严格遵守 GitOps 仓 YAML-only 约束（`.kube-linter.yaml`，不提交 `.json` 或执行脚本）；IaC/Playbooks 仓落地 `.ls-lint.yml`、`ansible-lint --profile production`、自定义目录布局契约测试（如 `repository-layout-contract` / `unittest`）、`tflint`、`terraform-docs --output-check` 与 `trivy config` / `Checkov`；`Squawk` 仅拦截新增/变更 `*.up.sql` 避免改写历史迁移破坏 checksum；DB 只读巡检须在独立只读角色与只读副本就绪后开启，先在非生产/UAT 验证。 |

---

## 六、统一周报输出契约（Markdown / GitHub Issue）

各仓库复用同一份报告渲染脚本，从 `$RUNNER_TEMP/audit/*.json` 聚合生成 Markdown（**不向任何仓库提交 `.json` 扫描产物**），以滚动更新的置顶 Issue 或按周创建的 `tech-debt-audit` Issue 呈现：

```markdown
<!-- tech-debt-audit:schema=v1 repo=<org>/<repo> week=2026-W52 -->
# 周度静态分析与技术债巡检 — `<org>/<repo>` (2026-W52)

- **基线提交**：`<short-sha>`（`main`）
- **触发运行**：[Workflow Run #<id>](<run-url>) · 耗时 `<mm>m<ss>s`
- **执行完整性**：`knip: ok` | `deadcode: skipped (n/a)` | `golangci-lint: ok` | `jscpd: ok` | `depcruise: ok` | `opengrep: ok` | `sqlfluff: ok` | `kubelinter: ok` | `db-readonly: skipped`
- **本周结论摘要**：新增 `<+N>` / 消除 `<-M>` 项；**可直接删除候选 `<X>` 项**；**建议重构热点 `<Y>` 个**。

## 1. 指标趋势（对比上周基线）
| 指标维度 | 工具 | 本周数量 | 较上周 | 状态 | 备注 |
| --- | --- | ---: | ---: | --- | --- |
| 未使用文件 / 僵尸导出 | `Knip` / `deadcode` | 0 | 0 | ok | 排除测试与框架约定入口 |
| 未使用依赖 | `Knip` / `go mod` | 0 | 0 | ok | — |
| 重复代码率 (`>= 10` 行) | `jscpd` | 0.0% | 0.0% | ok | Top 5 重复对见 §3 |
| 架构依赖违规 / 环 | `depcruise` / `depguard` | 0 | 0 | ok | — |
| 高复杂度函数 | `gocognit` / `nestif` | 0 | 0 | ok | 阈值：gocognit > 20 / nestif > 5 |
| 历史遗留债命中 | `Opengrep` | 0 | 0 | ok | 规则包版本 `v1.0.0` |
| 配置 / SQL 债 | `KubeLinter` / `SQLFluff` | 0 | 0 | ok | 活跃与非活跃路径分组展示 |
| Flutter / Dart 静态分析与 Widget 债 | `flutter-analyze` / `dart-code-linter` | 0 | 0 | ok | 可选开关：`enable_flutter_analyze` / `enable_dart_code_linter`（默认 `false`，排除 `*.g.dart` / `*.freezed.dart` / `l10n`） |
| Ansible / IaC 与布局债 | `ansible-lint` / `tflint` / `Checkov` / `Trivy` / `ls-lint` / `Conftest` | 0 | 0 | ok | 含目录布局契约测试与模块文档一致性 |

## 2. 本周可立刻删除 Top 10（死代码 / 孤儿文件 / 僵尸依赖）
## 3. 重构热点 Top 10（近 90 天 Churn × 复杂度 / 重复度）
## 4. 历史遗留债 / 架构违规 Top 10（`Opengrep` / `depcruise` / `KubeLinter`）
## 5. 数据库健康快照（仅含 DB 巡检仓展示，脱敏聚合）
## 6. 未运行 / 失败项与排查链接（严禁静默省略）
```

---

## 七、依赖账单：插件、开源 CLI 工具栈与 Skills（纯开源免费优先）

### 7.1 XWorkmate 插件依赖（Plugins · 100% 开源免费，零专有插件）

| 插件 Name | 标记 | 定位 | 许可证 & 版权归属 | 上游 / 镜像仓库 | 费用说明 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | `required: true` | 4-Bot 编排与并行协作面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-connectors` | `required: true` | GitHub PR / Actions / Issue 连接器与 MCP 核心 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connectors | 开源免费，已内置于 XWorkmate |
| `dsh-deja` | `required: true` | 跨会话历史技术债基线、豁免决策与重构复盘检索 | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |
| `dsh-slack` | `required: false` | 可选周报摘要播报与人工闸门审批通知通道 | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，按需启用，不阻塞主闭环 |

> **合规剔除红线**：本场景**零引入**任何专有/商业静态分析平台（如商业 SaaS 扫描付费墙、闭源规则引擎或专有 IDE 插件），主闭环完全由本地开源 CLI 与 GitHub Actions 驱动。

### 7.2 纯开源静态分析 CLI 工具矩阵

| 工具 CLI | 覆盖语言 / 领域 | 所在职责层 | 开源许可证 | 上游地址 |
| :--- | :--- | :--- | :--- | :--- |
| `Knip` | TypeScript / JS / Next.js 死代码与未使用依赖 | Layer 3 | **ISC** | https://github.com/webpro-nl/knip |
| `deadcode` | Go 不可达函数检测（`golang.org/x/tools/cmd/deadcode`） | Layer 3 | **BSD-3-Clause** | https://pkg.go.dev/golang.org/x/tools/cmd/deadcode |
| `golangci-lint` | Go 聚合 Linter（`depguard`/`unused`/`gocognit`/`nestif`） | Layer 2 / 3 | **GPL-3.0** | https://github.com/golangci/golangci-lint |
| `jscpd` | 跨语言重复代码块检测（TS/JS/Go/SQL） | Layer 3 | **MIT** | https://github.com/kucherenko/jscpd |
| `dependency-cruiser` | TS/JS 模块边界与循环依赖校验 | Layer 2 / 3 | **MIT** | https://github.com/sverweij/dependency-cruiser |
| `Opengrep` | 跨语言自定义架构约束与历史遗留模式扫描 | Layer 2 / 3 | **LGPL-2.1** | https://github.com/opengrep/opengrep |
| `SQLFluff` | PostgreSQL SQL 语法与规范检查 | Layer 2 / 3 | **MIT** | https://github.com/sqlfluff/sqlfluff |
| `Squawk` | PostgreSQL 迁移高危 DDL（锁表/索引）检查 | Layer 2 | **GPL-3.0** | https://github.com/sbdchd/squawk |
| `KubeLinter` | K8s YAML 与 Helm 安全/可靠性最佳实践检查 | Layer 3 | **Apache-2.0** | https://github.com/stackrox/kube-linter |
| `kubeconform` | K8s & Flux CRD Schema 校验 | Layer 1 | **Apache-2.0** | https://github.com/yannh/kubeconform |
| `flux-local` | Flux Kustomization / HelmRelease 离线渲染与 Diff | Layer 2 / 3 | **Apache-2.0** | https://github.com/allenporter/flux-local |
| `gitleaks` | 密钥与敏感凭据防泄露门禁 | Layer 1 | **MIT** | https://github.com/gitleaks/gitleaks |
| `actionlint` | GitHub Actions Workflow 静态语法与安全检查 | Layer 1 | **MIT** | https://github.com/rhysd/actionlint |
| `ansible-lint` | Ansible Role / Playbook 规范与目录结构校验（`--profile production` / `shared`） | Layer 1 / 2 | **MIT** | https://github.com/ansible/ansible-lint |
| `yamllint` | YAML 基础语法、缩进与重复键校验 | Layer 1 | **GPL-3.0** | https://github.com/adrienverge/yamllint |
| `ansible-playbook` / `ansible-test` | Playbook 语法引用校验（`--syntax-check`）与 Collection Sanity 结构检查（`ansible-core`） | Layer 1 | **GPL-3.0** | https://github.com/ansible/ansible |
| `molecule` | Ansible Role 级容器/隔离集成与双跑幂等收敛测试 | Layer 2 / 3 | **MIT** | https://github.com/ansible/molecule |
| `ls-lint` | 跨仓目录层级与文件命名风格（`snake_case` / `kebab-case`）YAML 声明式门禁 | Layer 1 / 2 | **MIT** | https://github.com/loeffel-io/ls-lint |
| `OpenTofu`（`tofu`） | IaC HCL 格式与块引用校验（`tofu fmt -check` / `validate`，兼容 `terraform`） | Layer 1 | **MPL-2.0** | https://github.com/opentofu/opentofu |
| `tflint` | Terraform / OpenTofu HCL 静态分析（未用变量/输出、废弃属性、云厂商规则插件） | Layer 2 / 3 | **MPL-2.0** | https://github.com/terraform-linters/tflint |
| `terraform-docs` | IaC 子模块 `README.md` 输入/输出/资源文档一致性校验（`--output-check`） | Layer 2 | **MIT** | https://github.com/terraform-docs/terraform-docs |
| `Checkov` | 多栈 IaC（Terraform/OpenTofu/Ansible/K8s/Helm/Dockerfile）安全与合规策略扫描 | Layer 2 / 3 | **Apache-2.0** | https://github.com/bridgecrewio/checkov |
| `Trivy`（`trivy config`） | 多栈 IaC / K8s / Dockerfile 配置安全与最佳实践扫描 | Layer 2 / 3 | **Apache-2.0** | https://github.com/aquasecurity/trivy |
| `Conftest` | 基于 OPA/Rego 的跨仓目录布局契约与组织红线策略校验（可配合仓内 `repository-layout-contract` / `unittest`） | Layer 2 | **Apache-2.0** | https://github.com/open-policy-agent/conftest |
| `postgres-mcp`（Crystal DBA） | 标准 PostgreSQL 只读 DBA MCP 诊断（慢查询 `pg_stat_statements`、执行计划、虚拟索引、膨胀与健康检查；强制 `--access-mode=restricted` + 只读角色，不依赖 Supabase Cloud） | Layer 3 | **MIT** | https://github.com/crystaldba/postgres-mcp |
| `pg_stat_statements` / `pg_stat_user_*` | 标准 PostgreSQL 内置只读统计视图（Top-N 慢 SQL、顺序扫描、零扫描索引、膨胀/死元组、锁等待 `pg_locks` / `pg_blocking_pids()`） | Layer 3 | **PostgreSQL** | https://www.postgresql.org/docs/current/pgstatstatements.html |
| `PgHero` / `pg_activity` / `pgBadger` / `PEV2` | 标准开源 PG DBA 诊断工具链：健康面板（`PgHero`）、实时锁/活动 TUI（`pg_activity`）、日志复盘（`pgBadger`）、`EXPLAIN ANALYZE` 可视化（`PEV2`） | Layer 3 | **MIT / PostgreSQL / Apache-2.0** | https://github.com/ankane/pghero |
| `dart analyze` / `flutter analyze` | Flutter / Dart UI 静态分析、格式检查（`dart format`）、Widget 单测（`flutter test`）与产物包体积拆解（`flutter build --analyze-size`） | Layer 1 / 3 | **BSD-3-Clause** | https://docs.flutter.dev/testing/debugging |
| `very_good_analysis` / `flutter_lints` | Dart / Flutter 严格开源 Lint 规则集（`analysis_options.yaml`） | Layer 1 / 2 | **MIT / BSD-3-Clause** | https://pub.dev/packages/very_good_analysis |
| `dart_code_linter`（DCL） | 开源 `DCM` 社区分支：未使用文件/代码/l10n、圈复杂度、嵌套深度与 Flutter Widget 反模式 | Layer 2 / 3 | **MIT** | https://github.com/bancolombia/dart-code-linter |
| `custom_lint` + `riverpod_lint` | 自定义 Dart AST 架构规则与 Riverpod 状态管理静态约束 | Layer 2 | **MIT** | https://pub.dev/packages/custom_lint |
| `dependency_validator` | 检测 `pubspec.yaml` 未使用依赖、缺失依赖与传递依赖越权 | Layer 3 | **Apache-2.0** | https://pub.dev/packages/dependency_validator |
| `lakos` | Dart 目录/包依赖图生成与循环依赖检测 | Layer 2 / 3 | **MIT** | https://pub.dev/packages/lakos |
| `coverage`（`lcov`） | Dart / Flutter 单测与 Widget 测试覆盖率报告采集 | Layer 3 | **BSD-3-Clause** | https://pub.dev/packages/coverage |
| `alchemist` / Flutter DevTools | 跨平台 Golden UI 回归对比、Widget Rebuild / Frame Timing / 内存剖析 | Layer 3 | **MIT / BSD-3-Clause** | https://pub.dev/packages/alchemist |

> **Flutter / Dart 商业授权说明**：遵循本场景“零商业订阅锁定、纯开源优先”红线，商业版 `DCM`（Dart Code Metrics Pro）默认不纳入主闭环，优先使用开源 `very_good_analysis` + `dart_code_linter`（MIT）+ `custom_lint` + `dependency_validator` + `lakos` 组合。

### 7.3 必备技能（Skills · MIT 开源）

| Skill Name | 标记 | 核心约束内容 | 许可证 & 版权归属 | 上游归档位置 |
| :--- | :---: | :--- | :--- | :--- |
| `ci-cd-workflow-spec` | `required: true` | 跨仓复用工作流、动作固定 commit SHA、二进制 SHA-256 校验与防假绿标准 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/ci-cd-workflow-spec`） |
| `project-development-standard` | `required: true` | 独立 topic worktree 开发、PR 目标分支、跨仓联动与小步提交规范 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/project-development-standard`） |
| `programming-paradigms` | `required: true` | 模块边界划分、分层依赖约束与十二要素架构评审准则 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/programming-paradigms`） |
| `github-actions` | 推荐 | Reusable Workflow 输入输出契约、权限收敛与执行完整性设计 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/github-actions`） |
| `postgresql-development` | 推荐 | PostgreSQL 迁移安全、索引治理、锁/事务评审与只读统计视图规范（标准 PG 优先） | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/postgresql-development`） |
| `supabase-postgres-best-practices` | 可选 | 参考开源 `supabase/agent-skills` 中的标准 PostgreSQL 索引、锁、RLS 与查询优化规则（**仅复用标准 PG 规则，不绑定 Supabase Cloud 托管服务**） | **MIT** · `supabase` | https://github.com/supabase/agent-skills |
| `gitops-canonical-resource-delivery` | 推荐 | GitOps 声明式单源约束、YAML-only 边界与渲染验证规范 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/gitops-canonical-resource-delivery`） |
| `ansible-playbook` | 推荐 | Playbook 编排目标与顺序、Role 封装稳定能力、模板只做渲染、`defaults`/环境分离与双跑收敛验证 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/ansible-playbook`） |
| `config-as-code-spec` | 推荐 | Playbooks 与运维工具仓的 CMDB-first 交付、Vault/OIDC、目录/脚本职责与 IaC 交接标准 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/config-as-code-spec`） |
| `iac-hcl` | 推荐 | 根模块组装 vs 子模块封装边界、类型明确输入输出、稳定资源标识与 state 地址迁移 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/iac-hcl`） |
| `infrastructure-as-code-spec` | 推荐 | IaC 模块 YAML/Jinja 渲染模式、按环境隔离 state、禁止隐式回退默认值与 IaC→Ansible 交接 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/infrastructure-as-code-spec`） |
| `execution-ownership-migration` | 推荐 | 划清 Orchestrator、IaC、GitOps、Artifacts 与 Playbooks 的目录与执行归属，防同一资源多头声明 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/execution-ownership-migration`） |
| `dart-run-static-analysis` / `dart-fix-runtime-errors` / `dart-resolve-package-conflicts` | 推荐 | Flutter/Dart 官方插件技能：静态分析、运行时异常定位与 `pub` 依赖冲突修复 | **BSD-3-Clause** · `Flutter / Dart` | 本机 `flutter` 插件内置技能包 |
| `flutter-apply-architecture-best-practices` / `flutter-fix-layout-issues` / `flutter-build-responsive-layout` / `flutter-setup-declarative-routing` / `flutter-setup-localization` | 推荐 | Flutter 分层架构、布局溢出诊断、响应式布局与声明式路由/国际化治理 | **BSD-3-Clause** · `Flutter / Dart` | 本机 `flutter` 插件内置技能包 |
| `dart-add-unit-test` / `flutter-add-widget-test` / `flutter-add-integration-test` / `dart-collect-coverage` + `flutter_a11y_agent` | 推荐 | Dart/Flutter 单测、Widget/集成测试、覆盖率采集与 WCAG 无障碍专项审查 Subagent | **BSD-3-Clause** · `Flutter / Dart` | 本机 `flutter` 插件内置技能包 & `flutter_a11y_agent` |

---

## 八、工作区绑定与 7 维场景配置契约

### 8.1 绑定工作区（`workspaces`）

| Workspace ID | 中文 / 英文标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `app-repo` | 应用业务主仓 (TS / Go / Flutter-Dart) / Application Repo (TS / Go / Flutter-Dart) | `app-repo` | `worktree` | `false` |
| `gitops-repo` | GitOps 与基础设施声明仓 / GitOps Declarations Repo | `gitops` | `worktree` | `false` |
| `iac-playbooks` | IaC 与 Ansible Playbooks 仓 / IaC & Ansible Playbooks Repo | `iac-playbooks` | `worktree` | `false` |
| `shared-workflows` | 共享复用工作流与规则仓 / Shared Workflows & Rules Repo | `.github` | `reference` | `true` |

### 8.2 7 维场景配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['static-analysis-arch-governance']`）

| 维度 | 配置项 ID | 契约详情 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `static-governance-matrix` | 三层静态分析矩阵与三阶段演进规范（`sourceHint: static-analysis-arch-governance`, `scope: shared`, `readOnly: true`） |
| | `ci-cd-workflow-standards` | CI/CD 防假绿、SHA 固定与复用工作流规范（`sourceHint: ci-cd-workflow-spec`, `scope: shared`, `readOnly: true`） |
| | `repo-layout-iac-ansible-specs` | Ansible / IaC 与跨仓目录布局契约规范（`sourceHint: execution-ownership-migration / config-as-code-spec / infrastructure-as-code-spec`, `scope: shared`, `readOnly: true`） |
| | `deja-tech-debt-baselines` | `/deja` 历史技术债基线、豁免白名单与清理复盘库（`sourceHint: dsh-deja`, `scope: local`, `readOnly: false`） |
| **2. 自动化 (`automations`)** | `weekly-static-debt-audit` | 每周一 `30 1 * * 1`（`01:30 UTC` / 北京时间 `09:30`）：全仓只读周度清理巡检与 90 天热点汇总（`owner: xworkmate`, `mode: read-only`） |
| | `pr-quality-arch-gate` | `manual` / PR 触发：Layer 1 质量门禁与 Layer 2 架构增量棘轮（`owner: shared`, `mode: read-only`） |
| | `cleanup-rule-rollout-gate` | `manual`：清理死代码 PR 合入、规则升级为 Blocking 阻断与分支保护调整（`owner: xworkmate`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `github-pr-static-gate` | GitHub PR 质量与架构约束检查事件（`source: GitHub Actions / dsh-connectors`, `triggerType: webhook`, `targetHint: quality-auditor`） |
| | `weekly-tech-debt-cron` | 每周一 01:30 UTC 定时静态巡检与周报 Issue 触发（`source: GitHub Actions schedule`, `triggerType: poll`, `targetHint: arch-guard`） |
| | `manual-arch-audit-brief` | 人工发起跨仓静态盘点、新规则灰度或阶段推进 Brief（`source: XWorkmate Governance Brief`, `triggerType: manual`, `targetHint: quality-auditor`） |
| **4. Skills (`requiredSkills`)** | — | 见第 7.3 节（必选 3 项 + 推荐/可选通用与 Flutter/Dart UI 技能包及 `flutter_a11y_agent`，全开源免费） |
| **5. MCP 服务 (`mcpServices`)** | `github-mcp` | GitHub MCP（`endpoint: https://api.githubcopilot.com/mcp/`, `authRef: GITHUB_TOKEN / OIDC`, `readOnly: true`, `required: true`） |
| | `postgres-mcp` | 可选标准 PostgreSQL 只读 DBA MCP（`command: uvx postgres-mcp --access-mode=restricted`, `authRef: PG_READONLY_REPLICA_DSN（Vault/OIDC 只读角色）`, `readOnly: true`, `required: false`） |
| | `flutter_dart-mcp-server` | 可选 Flutter/Dart 静态分析与 UI 诊断 MCP（能力：`analyze_files` / `lsp` / `widget_inspector` / `get_runtime_errors` / `pub`；`readOnly` 审查优先，`required: false`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-static-governance-thread` | XWorkmate 静态治理主会话 Thread（`provider: dsh`, `target: #static-governance`, `botIdentity: @Governance-Captain`, `mode: Local Session Thread`） |
| | `slack-arch-governance-gate` | 可选 `#eng-governance` 周报播报与人工审批通道（`provider: slack`, `target: #eng-governance`, `botIdentity: @XWorkmate Governance`, `mode: 可选 · Socket Mode (dsh-slack)`, `authRef: DSH_SLACK_TOKEN（可选）`） |
| **7. 协作拓扑 (`collaboration`)** | 编排、审批与降级策略 | 拓扑：`quality-auditor (只读质量/死代码) + arch-guard (只读架构/SQL/GitOps/IaC/Ansible/Layout) -> cleanup-fixer (worktree 增量修复) -> governance-gatekeeper (人工闸门)`；`threadIsolation: true`，`mentionOnly: true`，`maxBotRelays: 4`；合入删代码 PR、升级 Blocking 规则、修改分支保护或输出 DB 索引删除动作前必须人工签字放行；当 GitHub MCP 或可选 `postgres-mcp` 离线时，自动降级为纯本地开源 CLI（`knip` / `deadcode` / `golangci-lint` / `jscpd` / `depcruise` / `opengrep` / `sqlfluff` / `squawk` / `kubelinter` / `kubeconform` / `flux-local` / `gitleaks` / `actionlint` / `ansible-lint` / `yamllint` / `ansible-playbook` / `ansible-test` / `molecule` / `ls-lint` / `tofu` / `tflint` / `terraform-docs` / `checkov` / `trivy` / `conftest` / `flutter analyze` / `dart_code_linter` / `dependency_validator` / `lakos`）与只读 `psql` 系统视图巡检（`pg_stat_statements` / `pg_stat_user_*` / `pg_locks` / `pg_activity` / `pgBadger` / `PgHero` / `PEV2`）执行并输出离线 Markdown 周报。 |

---

## 九、中英文可复用启动 Prompt 模板

* **中文启动模板（`promptZh`）**：
  > 请作为 AgentTeams Captain 启动「静态分析、代码质量与架构约束治理闭环」4-Bot 协同 DAG（零常驻服务、纯开源 CLI 优先、写操作与规则升级停在人工审批闸门）：
  > 1. **quality-auditor（只读质量与死代码审计）**：盘点目标仓库现有 CI 与静态检查缺口，运行 `Knip` / `deadcode` / `golangci-lint` / `flutter analyze` / `dart_code_linter` / `dependency_validator` / `jscpd` / `gitleaks` / `actionlint` 以及 `yamllint` / `ansible-lint` / `ansible-playbook --syntax-check` / `ansible-test` / `tofu fmt -check` (`validate`) / `ls-lint`，并结合 90 天 `git log` Churn 输出「可立刻删除 Top 10」与「重构热点 Top 10」，显式标注 `ok`/`skipped`/`failed` 严禁假绿；
  > 2. **arch-guard（只读架构边界与配置/SQL 守卫）**：运行 `dependency-cruiser` / `golangci-lint depguard` / `lakos` / `custom_lint`、`dart_code_linter`（Widget 反模式与嵌套深度）、`flutter_a11y_agent`（无障碍审查）、`Opengrep`、`SQLFluff` / `Squawk`、`kubeconform` / `KubeLinter` / `flux-local` 以及 `tflint` / `terraform-docs --output-check` / `Checkov` / `Trivy` (`trivy config`) / `Conftest` (OPA/Rego) / `molecule` 与仓内目录布局契约测试，核查跨层依赖、历史遗留模式、高危 DDL、IaC/Ansible 安全规范与跨仓目录结构合规性（尊重 YAML-only 等仓库硬约束）；
  > 3. **cleanup-fixer（隔离 worktree 增量落地）**：在独立 `worktree` 按 Phase 1->3 小步提交规则配置、目录布局契约（`.ls-lint.yml`、`Conftest`/布局契约测试）、Ansible/IaC lint 配置、共享复用工作流或高置信度死代码清理补丁，跑通 typecheck、单测与回归检查；
  > 4. **governance-gatekeeper（治理闸门与人工审批）**：渲染统一周报 Issue 草案（含趋势、Top 10 与执行完整性），在合入清理 PR、升级规则为 PR Blocking 阻断、调整分支保护或发布 DB 只读索引清理建议前停在人工确认闸门。

* **英文启动模板（`promptEn`）**：
  > Act as AgentTeams Captain and launch the "Static Analysis, Code Quality & Architecture Governance Loop" 4-bot DAG (zero always-on servers, pure open-source CLI stack, human-gated writes and blocking upgrades):
  > 1. **quality-auditor (read-only quality & dead-code audit)**: inventory existing CI and static check gaps, run `Knip` / `deadcode` / `golangci-lint` / `flutter analyze` / `dart_code_linter` / `dependency_validator` / `jscpd` / `gitleaks` / `actionlint` plus `yamllint` / `ansible-lint` / `ansible-playbook --syntax-check` / `ansible-test` / `tofu fmt -check` (`validate`) / `ls-lint` and 90-day `git log` churn scoring to emit Deletable Top 10 and Refactor Hotspots Top 10 with explicit `ok`/`skipped`/`failed` completeness (zero false greens);
  > 2. **arch-guard (read-only architecture, SQL, IaC & GitOps guard)**: run `dependency-cruiser` / `golangci-lint depguard` / `lakos` / `custom_lint`, `dart_code_linter` (Widget anti-patterns & nesting), `flutter_a11y_agent` (WCAG audit), `Opengrep`, `SQLFluff` / `Squawk`, `kubeconform` / `KubeLinter` / `flux-local`, plus `tflint` / `terraform-docs --output-check` / `Checkov` / `Trivy` (`trivy config`) / `Conftest` (OPA/Rego) / `molecule` and repository layout contract tests to verify layer boundaries, legacy patterns, risky DDL, IaC/Ansible posture, and directory-layout compliance (respecting repo constraints such as YAML-only);
  > 3. **cleanup-fixer (isolated worktree)**: apply minimal Phase 1-3 tool configs, directory-layout contracts (`.ls-lint.yml`, `Conftest`/layout contract tests), Ansible/IaC lint configs, reusable workflow wiring, or verified low-risk dead-code cleanup PRs inside an isolated worktree and pass typecheck, unit, and regression checks;
  > 4. **governance-gatekeeper (human approval gate)**: render the unified weekly audit Issue draft with execution completeness and pause at the human approval gate before merging cleanup PRs, promoting rules to PR blocking, changing branch protection, or recommending DB index drops.

---

## 十、落地验收门禁与安全红线

1. **零假绿纪律**：Layer 1/2 workflow 严禁出现 `continue-on-error: true`；Layer 3 报告必须列出所有工具的 `ok` / `skipped` / `failed` 状态，未运行或报错的工具严禁显示为“0 问题”。
2. **增量棘轮原则**：`Opengrep`、`dependency-cruiser`、`golangci-lint` 与 `Squawk` 接入 PR 阻断门禁时必须采用 diff-only / `--new-from-rev=origin/main` 或基线冻结，避免一次性引爆存量债务阻塞正常迭代。
3. **凭据与只读边界**：GitHub MCP 默认 `readOnly: true`；CLI 下载固定版本并校验 SHA-256；PostgreSQL 巡检仅允许只读角色连只读副本查询系统统计视图，输出绝不包含业务行数据。
4. **强制人工闸门（`hasHumanGate: true`）**：大面积删除代码、将告警规则升级为硬阻断、变更分支保护规则或提出生产索引清理动作，必须经过 `governance-gatekeeper` 人工签字确认后方可执行。

---

## 十一、配套权威复用工作流与模板索引（`shipyard-kit/.github`）

所有静态分析复用工作流、共享规则包、周报渲染脚本与各栈调用模板均以 **`shipyard-kit/.github`（`main` 分支）** 作为唯一权威源托管，业务仓只需拷贝最小配置与调用模板：

| 资产类别 | 说明 | GitHub 权威链接（`main`） |
| :--- | :--- | :--- |
| **复用工作流引擎** | 只读静态分析与技术债巡检引擎（含 `enable_flutter_analyze` / `enable_dart_code_linter` 可选开关，默认 `false`） | https://github.com/shipyard-kit/.github/blob/main/.github/workflows/reusable-static-audit.yml |
| **组织仓周度自检入口** | `shipyard-kit/.github` 自身周度静态巡检工作流 | https://github.com/shipyard-kit/.github/blob/main/.github/workflows/weekly-static-audit.yml |
| **共享 Opengrep 规则包** | 跨仓通用遗留组织名、退役网关与供应链安全规则（LGPL-2.1） | https://github.com/shipyard-kit/.github/blob/main/static-analysis/opengrep/legacy-rules.yaml |
| **统一周报渲染脚本** | 纯标准库 Python 聚合各工具 JSON 与 90 天 Churn 热点评分 | https://github.com/shipyard-kit/.github/blob/main/static-analysis/scripts/render_weekly_report.py |
| **滚动 Issue 更新脚本** | 幂等创建/更新每仓唯一滚动置顶周报 Issue | https://github.com/shipyard-kit/.github/blob/main/static-analysis/scripts/upsert_weekly_issue.sh |
| **多栈接入指南总览** | 三阶段演进矩阵、只读护栏与模板映射表 | https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/README.md |
| **Flutter / Dart UI 模板** | 周度调用工作流模板与 `analysis_options.yaml` 配置模板（排除 `*.g.dart` / `*.freezed.dart` / `l10n`） | [weekly-flutter-dart.yml](https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/workflows/weekly-flutter-dart.yml) · [analysis_options.yaml](https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/configs/analysis_options.yaml) |
| **TS / Next.js 调用模板** | `Knip` + `dependency-cruiser` + `jscpd` + `Opengrep` | https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/workflows/weekly-ts-nextjs.yml |
| **Go 服务调用模板** | `deadcode` + `golangci-lint` + `jscpd` + `Opengrep`（可选 SQL） | https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/workflows/weekly-go-service.yml |
| **GitOps YAML 调用模板** | YAML-only：`KubeLinter` + `flux-local` + `Opengrep` | https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/workflows/weekly-gitops-yaml.yml |
| **DB 只读巡检调用模板** | 受限于 `vars.ENABLE_DB_READONLY_AUDIT == 'true'` 与只读副本 DSN | https://github.com/shipyard-kit/.github/blob/main/static-analysis/templates/workflows/weekly-db-readonly.yml |
