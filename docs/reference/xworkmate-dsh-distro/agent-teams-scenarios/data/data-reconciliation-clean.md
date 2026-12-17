---
title: 场景白皮书（data）：多格式文件清洗 & 账单/日志对账（data-reconciliation-clean）
description: XWorkmate 第 5 个通用 AgentTeams 场景落地技术白皮书：以只读源数据隔离与幂等脚本生成为核心，通过 Parser -> Normalizer -> Reconciler 三角色闭环完成 CSV/JSON/日志去重、口径统一、差异核对与可复现交付。
slug: xworkmate-dsh-distro-scenario-data-data-reconciliation-clean
lang: zh
tags:
  - xworkmate
  - agent-teams
  - data
  - reconciliation
  - data-cleaning
  - python-shell
  - postgresql
  - whitepaper
---

# 场景白皮书（`data`）：多格式文件清洗 & 账单/日志对账（`data-reconciliation-clean`）

> [!NOTE]
> 本文档为 **XWorkmate 第 5 个通用 AgentTeams 场景（已合入场景目录实现）** 的参考技术白皮书，所属分类为 **`data`（数据对账 / Data）**。
> 场景遵循**非破坏性处理与确定性复现**原则：原始数据目录严格只读（`readOnly: true`），所有清洗产物、差异对账单与幂等脚本统一写入独立输出目录，杜绝 Agent 原地修改或破坏原始账单/日志。

---

## 一、背景与场景定位

研发与运营团队在处理多云账单、支付流水、导出报表或异构服务日志时，常遇到以下高频痛点：

1. **格式混杂、口径不一致**：同一批对账素材往往混杂 UTF-8/GBK CSV、嵌套 JSON、半结构化文本日志与多时区时间戳，字段命名、货币精度与主键 ID 格式不统一。
2. **手工处理不可复现且易毁坏源文件**：临时在本地用表格或单次命令修改数据，一旦口径变化或发现漏算，无法追溯中间逻辑，甚至误覆盖原始导出文件。
3. **异常差异定位成本高**：重复记账、缺失行、小数精度舍入误差与跨源总额偏差需要逐条交叉核对，纯靠人工排查效率低且极易遗漏。

`data-reconciliation-clean` 将上述工作抽象为 **Parser → Normalizer → Reconciler 3-Bot 非破坏性清洗对账流水线**，既产出现成可用结果，也沉淀幂等可复现的 Python/Shell 脚本与 SQL/Schema 口径说明。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 代码实现值 |
| :--- | :--- |
| `id` | `data-reconciliation-clean` |
| `category` | `data`（中文：`数据对账` / 英文：`Data`） |
| `badgeZh` / `badgeEn` | `数据对账` / `Data Clean` |
| `titleZh` | `多格式文件清洗 & 账单/日志对账` |
| `titleEn` | `Multi-Format File Cleaning & Reconciliation` |
| `summaryZh` | `批量解析 CSV/JSON/日志/报表，自动去重、统一字段口径、标出异常差异并生成可复现脚本。` |
| `summaryEn` | `Parse CSV/JSON/logs in batch, deduplicate and normalize schemas, flag discrepancies, and emit deterministic scripts.` |
| `deliverableZh` | `标准化数据集 (CSV/JSON) + 异常差异对账单 + 可复现清洗脚本` |
| `deliverableEn` | `Normalized Dataset (CSV/JSON) + Discrepancy Report + Cleaning Script` |
| `hasHumanGate` | `false`（通过源目录只读隔离 + 独立输出目录保障非破坏性执行） |

---

## 三、3-Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Source["workspace-data (只读原始数据目录)"] -. "只读扫描" .-> Parser["1. parser (解析提取 · Schema 与缺失模式归纳)"]
    Parser --> Normalizer["2. normalizer (字段标准化 · 幂等清洗脚本)"]
    Normalizer --> Reconciler["3. reconciler (异常核对 · 重复与偏差审计)"]
    Reconciler --> Output["staging-output (标准化 CSV/JSON + 对账单 + 脚本)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `parser` | Parser (解析提取) / `Parser (Extract)` | **严格只读** | 扫描指定目录中的 CSV、JSON 与日志文件样本，识别字符编码、分隔符、嵌套结构、字段映射字典及空值/脏数据模式，输出结构化 Schema 诊断报告。 |
| `normalizer` | Normalizer (字段标准化) / `Normalizer (Schema)` | **仅写 `staging-output`** | 基于 `parser` 诊断结果编写幂等、可重跑的清洗脚本（Python/Shell），统一时间戳（UTC/ISO-8601）、货币单位与主键 ID 口径，将标准化 CSV/JSON 写入 `staging-output`。 |
| `reconciler` | Reconciler (异常核对) / `Reconciler (Audit)` | **只读源 + 写对账单** | 交叉核对来源明细与汇总口径，精准标记重复记录、缺失条目、金额/计数偏差与超阈值异常行，同步更新任务看板并输出可执行修复建议清单。 |

> [!IMPORTANT]
> **非破坏性操作红线**：`workspace-data` 原始数据目录强制配置为 `readOnly: true`。任何角色严禁在原始数据目录执行原地覆盖（in-place edit）、删除或重命名操作；重复运行清洗脚本必须保证输出幂等一致。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

场景默认必选与推荐能力全部为开源实现，支持完全离线在本地处理敏感账单与日志，无需将原始数据上传至第三方商业云清洗服务。

### 4.1 核心与推荐插件清单

| 插件 Name | 定位 | 标记 | 许可证 & 版权归属 | 上游 / 发行仓库 | 运行说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 3-Bot 协作调度与线程隔离面板 | `required: true` | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@linxin666/dsh-client-ui-task-board` | 侧边栏多列对账任务看板与批次追踪 | 推荐 (`recommendedPlugins`) | **Apache-2.0** · `zhu1090093659 / linxin666` | https://github.com/zhu1090093659/dsh-web （Distro: https://github.com/ai-workspace-lab/dsh-client-ui-task-board ） | 开源免费，已内置于 XWorkmate；用于分批跟踪解析/清洗/核对子任务状态 |

---

## 五、依赖账单：Skills 列表

| Skill Name | 定位与职责 | 标记 | 许可证 & 归属 | 上游地址 / 状态 |
| :--- | :--- | :--- | :--- | :--- |
| `python-shell` | 规范 Python CLI 与 Shell 清洗脚本的输入契约、参数校验、错误处理与退出码设计 | `required: true` | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/python-shell`）· 已开源入库 |
| `data-autocleaning` | 异构数据自动质量检查、Schema 映射、去重与异常清洗最佳实践 | 推荐 (`requiredSkills`) | **Apache-2.0** · `Google LLC` | Data Agent Kit (`dak`) 生态插件 · 开源免费可用 |
| `postgresql-development` | 当对账结果需入库或以 SQL 核对汇总口径时提供安全事务、索引与查询规范 | 推荐 (`requiredSkills`) | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/postgresql-development`）· 已开源入库 |

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :--- |
| `workspace-data` | 只读原始数据目录 / `Read-Only Source Data` | `workspace-data` | `primary` | `true` |
| `staging-output` | 清洗产物输出目录 / `Normalized Output` | `staging-output` | `worktree` | `false` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['data-reconciliation-clean']`）

| 维度 | 配置项 ID | 说明与契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `reconcile-schema-dict` | 账单与日志字段映射字典（`sourceHint: workspace-data/schemas`, `scope: local`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `batch-reconcile-run` | 按批次非破坏性清洗对账（`schedule: manual`, `owner: xworkmate`, `mode: read-only`） |
| **3. 任务接入 (`taskIngestions`)** | `local-csv-json-drop` | 本地 CSV / JSON / 日志文件目录接入（`source: workspace-data`, `triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | 见第五节（`python-shell` 为必选，`data-autocleaning` 与 `postgresql-development` 为推荐扩展） |
| **5. MCP 服务 (`mcpServices`)** | `dsh-task-board-mcp` | Task Board 对账任务面板端点（`endpoint: dsh-client-ui-task-board`, `readOnly: false`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-data-audit` | XWorkmate 对账单输出通道（`provider: dsh`, `target: staging-output`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与隔离策略 | `Parser (只读扫描) -> Normalizer (幂等脚本) -> Reconciler (差异核对)`；启用 `threadIsolation: true`，确保各批次上下文与输出目录隔离。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板与 `CURATED_AGENT_TEAM_SCENARIOS` 中的 `data-reconciliation-clean` 定义保持一致，可直接由 XWorkmate 一键发起：

* **中文启动模板（`promptZh`）**：
  > 请启动「多格式文件清洗 & 账单/日志对账」AgentTeams 团队（非破坏性处理，禁止原地覆盖源文件）：
  > 1. Parser：扫描用户指定目录中的 CSV/JSON/日志样本，归纳字段结构、编码与缺失模式；
  > 2. Normalizer：编写幂等清洗脚本，统一时间戳/货币/ID 口径并输出标准化结果文件；
  > 3. Reconciler：交叉核对来源与汇总口径，列出重复记录、金额/计数偏差与修复建议清单。

* **英文启动模板（`promptEn`）**：
  > Launch the "Multi-Format File Cleaning & Reconciliation" AgentTeams workflow (non-destructive; never overwrite input files):
  > 1. Parser: inspect target CSV/JSON/log samples and document schema variations and missing values;
  > 2. Normalizer: produce an idempotent cleaning script and normalized output artifacts;
  > 3. Reconciler: cross-check totals, flag duplicates and anomalies, and emit a structured reconciliation report.

---

## 八、落地验收门禁与安全红线

1. **源文件零篡改验证**：对账完成后对比 `workspace-data` 内所有源文件的校验和（SHA256）与修改时间，必须与任务启动前完全一致。
2. **脚本幂等性门禁**：连续两次对同一输入集运行 `normalizer` 生成的清洗脚本，产出的标准化 CSV/JSON 行数、字段顺序与金额汇总必须完全一致，不产生重复追加。
3. **差异可审计门禁**：`reconciler` 输出的异常差异对账单必须明确列出样本行号/主键、源值、目标值与差额计算公式，不输出无证据的笼统“已核对一致”结论。
4. **本地数据隐私边界**：账单明细、个人 PII 或业务日志默认仅在本地工作区完成解析与对账；若需对外分享报告，必须先剥离账号 ID、客户邮箱等敏感列。
