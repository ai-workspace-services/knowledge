---
title: 场景白皮书（content）：技术内容多端创作工厂（indie-content-factory）
description: XWorkmate 第 4 个通用 AgentTeams 场景落地技术白皮书：基于真实工程排障日志与 /deja 决策上下文，通过 4-Bot 协同与人工终审闸门并行产出深度长文、小红书图文文案与可复现 C+V 提示词的完整架构、7 维配置与开源依赖清单。
slug: xworkmate-dsh-distro-scenario-content-indie-content-factory
lang: zh
tags:
  - xworkmate
  - agent-teams
  - content
  - tech-writing
  - wechat
  - xiaohongshu
  - dsh-deja
  - whitepaper
---

# 场景白皮书（`content`）：技术内容多端创作工厂（`indie-content-factory`）

> [!NOTE]
> 本文档为 **XWorkmate 第 4 个通用 AgentTeams 场景（已合入场景目录实现）** 的参考技术白皮书，所属分类为 **`content`（技术创作 / Content）**。
> 场景坚持**事实先于文采**原则：所有长文与社媒卡片均从真实工程日志、`/deja` 历史决策记忆与工作台统计数据采编，并强制经过终审校对闸门核验，避免 AI 幻觉指标与虚假路径流出。

---

## 一、背景与场景定位

技术团队、独立开发者与开源维护者在做技术复盘和产品传播时，经常面临以下割裂与低效问题：

1. **素材散落、真实性难追溯**：排障过程、架构取舍和实测指标分散在终端日志、PR 讨论与个人会话中，写稿时反复翻找，容易凭印象写出与代码不符的路径或数据。
2. **一稿多端重复改写成本高**：同一组工程事实既要写成 1500 字以上、逻辑严谨的公众号/技术博客长文，又要拆分成适合小红书/社媒阅读节奏的短文案与可直接复制执行的 `C+V` 提示词清单，手工改写耗时极高。
3. **缺少事实核对与敏感信息脱敏闸门**：直接让大模型生成内容容易出现虚构 Benchmark、泄露内部域名/路径或丢失引用来源。

`indie-content-factory` 通过 **4-Bot 采编-并行创作-终审 DAG** 将真实工程证据转化为多端可发布技术内容，在源仓严格只读隔离的同时保留 `hasHumanGate: true` 人工终审门禁。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 代码实现值 |
| :--- | :--- |
| `id` | `indie-content-factory` |
| `category` | `content`（中文：`技术创作` / 英文：`Content`） |
| `badgeZh` / `badgeEn` | `内容工厂` / `Content Factory` |
| `titleZh` | `技术内容多端创作工厂` |
| `titleEn` | `Multi-Channel Tech Content Factory` |
| `summaryZh` | `从真实工程排查日志与截图提炼素材，并行产出深度长文、小红书图文文案与可复现 C+V 提示词。` |
| `summaryEn` | `Distill real debugging logs and screenshots into long-form technical articles, social carousel copy, and reproducible prompts.` |
| `deliverableZh` | `深度长文 (公众号/博客) + 小红书卡片文案 + C+V 提示词清单` |
| `deliverableEn` | `Deep-Dive Article + Social Card Copy + Copy-Paste Prompt Kit` |
| `hasHumanGate` | `true`（强制启用人工终审校对闸门） |

---

## 三、4-Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Miner["1. evidence-miner (事实采编 · 只读源仓与 /deja)"] --> Writer["2a. tech-writer (深度长文 · ~1500 字实战成稿)"]
    Miner --> Editor["2b. social-editor (社媒改写 · 3 篇卡片 + C+V 提示词)"]
    Writer --> Checker["3. fact-checker (终审校对 · 人工审稿闸门)"]
    Editor --> Checker
    Checker -. "逐条核对路径/指标/链接后放行" .-> Publish["docs 内容文档目录交付成稿"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `evidence-miner` | Evidence-Miner (事实采编) / `Evidence-Miner (Facts)` | **严格只读** | 从 `xworkmate-app` 等工程源仓记录、`/deja` 历史决策上下文、`dsh-workbench-analytics` 实验统计及本地截图提取 100% 可核验的事实清单，严禁虚构任何指标或日志。 |
| `tech-writer` | Tech-Writer (深度长文) / `Tech-Writer (Article)` | **写入 `docs` 草稿区** | 基于 `evidence-miner` 产出的事实基线与 `wechat-topic-outline-planner` / `wechat-draft-writer` 规范，撰写约 1500 字深度长文，覆盖问题背景、架构取舍、真实验证数据与可复现步骤。 |
| `social-editor` | Social-Editor (社媒改写) / `Social-Editor (Social)` | **并行写入 `docs` 草稿区** | 基于同一组真实证据并发拆分为 3 篇适合小红书/社交平台的图文短文案，并为每篇附带一句可直接 `C+V` 执行的 Prompt，同时规划高对比度封面视觉契约（`xhs-tech-cover-design`）。 |
| `fact-checker` | Fact-Checker (终审校对) / `Fact-Checker (Review)` | **人工审稿闸门前置** | 逐条交叉核对成稿中的文件名、命令、Benchmark 数值、脱敏边界与链接完整性；发现无证据支撑的断言立即退回修订，人工确认后方可将成稿交付至 `docs` 正式目录。 |

> [!IMPORTANT]
> **内容真实性与脱敏红线**：工程源仓（`xworkmate-app`）始终保持 `readOnly: true`；`fact-checker` 阶段未完成路径核验、敏感信息（本机绝对路径、密钥、内网凭证）剔除及人工终审确认前，严禁自动对外发布或推送任何渠道。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

场景默认必选与推荐能力全部基于开源组件与本地运行时，无需购买第三方 SaaS 写稿会员。

### 4.1 核心与推荐插件清单

| 插件 Name | 定位 | 标记 | 许可证 & 版权归属 | 上游 / 发行仓库 | 运行说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 4-Bot 团队编排与并行协作面板 | `required: true` | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `dsh-deja` | 跨会话决策上下文与历史排障记忆检索（`/deja`） | 推荐 (`recommendedPlugins`) | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate；离线时可退化为直接读取本地 `docs` 与 Git 提交记录 |
| `@ai-workspace-lab/dsh-workbench-analytics` | 工作台会话、模型用量与交付统计 MCP 数据源 | 推荐 (`recommendedPlugins`) | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-workbench-analytics | 开源独立可选插件（`builtIn: false`）；未安装时跳过工作台指标补充，不阻塞主写作链路 |

---

## 五、依赖账单：Skills 列表

| Skill Name | 定位与职责 | 标记 | 许可证 & 归属 | 来源与状态 |
| :--- | :--- | :--- | :--- | :--- |
| `wechat-topic-outline-planner` | 将粗点子、排障记录或语音底稿提炼为选题角度、主/备大纲与证据需求表 | `required: true` | 本地工作区技能（规划 **MIT** 脱敏归档） | 随工作区技能目录加载，计划泛化归档至 `ai-workspace-lab/xworkspace-core-skills` |
| `wechat-draft-writer` | 基于已确认大纲、参考资料与作者文风 DNA 产出高保真技术长文初稿并执行自检 | 推荐 (`requiredSkills`) | 本地工作区技能（规划 **MIT** 脱敏归档） | 随工作区技能目录加载，计划泛化归档至 `ai-workspace-lab/xworkspace-core-skills` |
| `xhs-tech-cover-design` | 生成 3:4 竖版高对比度小红书/公众号技术封面规范，自动规避边角裁切并执行截图脱敏 | 推荐 (`requiredSkills`) | 本地工作区技能（规划 **MIT** 脱敏归档） | 随工作区技能目录加载，计划泛化归档至 `ai-workspace-lab/xworkspace-core-skills` |

> [!TIP]
> 若用户工作区已接入 `ai-workspace-lab/xworkspace-core-skills`（MIT），还可在长文成稿后按需叠加开源组合技能 `evolutionary-social-copy-pack` 与 `article-to-image-series` 扩展多平台连载分发。

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :--- |
| `docs` | 内容文档目录 / `Docs Workspace` | `docs` | `primary` | `false` |
| `xworkmate-app` | 工程素材源仓 / `Source Engineering Repo` | `xworkmate-app` | `reference` | `true` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['indie-content-factory']`）

| 维度 | 配置项 ID | 说明与契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `engineering-notes-deja` | 真实排障日志与 `/deja` 决策素材库（`sourceHint: docs + dsh-deja`, `scope: local`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `weekly-content-digest` | 每周五 `0 18 * * 5` 触发每周工程实战素材汇总（`owner: xworkmate`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `session-evidence-import` | 手工导入本地会话日志、命令输出与截图素材（`source: Local Workspace / docs`, `triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | 见第五节（`wechat-topic-outline-planner` 为必选，`wechat-draft-writer` 与 `xhs-tech-cover-design` 为配套推荐） |
| **5. MCP 服务 (`mcpServices`)** | `dsh-workbench-analytics` | 工作台实验指标统计端点（`endpoint: dsh-workbench-analytics`, `readOnly: true`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-editorial-review` | XWorkmate 审稿工作台会话通道（`provider: dsh`, `target: xworkmate-session`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与审校策略 | `Evidence-Miner -> Tech-Writer + Social-Editor -> Fact-Checker (人工终审)`；开启 `threadIsolation: true`，强制在发布前逐条核对真实路径与实验数据。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板与 `CURATED_AGENT_TEAM_SCENARIOS` 中的 `indie-content-factory` 定义保持一致，可直接由 XWorkmate 一键发起：

* **中文启动模板（`promptZh`）**：
  > 请启动「技术内容多端创作工厂」AgentTeams 团队：
  > 1. Evidence-Miner：从当前仓库记录、/deja 决策上下文与实验数据中提取 100% 可核验的技术细节（绝不虚构指标）；
  > 2. Tech-Writer：撰写约 1500 字架构/实战深度长文（含问题背景、关键取舍、验证数据与可复现代码）；
  > 3. Social-Editor：基于同一组真实数据拆分为 3 篇图文短文案，并为每篇附带一句可 C+V 直接执行的提示词；
  > 4. Fact-Checker（人工审稿闸门）：逐条核对文件名、数据指标与链接完整性，确认后交付成稿。

* **英文启动模板（`promptEn`）**：
  > Launch the "Multi-Channel Tech Content Factory" AgentTeams workflow:
  > 1. Evidence-Miner: extract verified facts, metrics, and screenshots from workspace logs and /deja history (zero fabricated claims);
  > 2. Tech-Writer: draft a ~1500-word technical deep-dive with reproducible steps and metrics;
  > 3. Social-Editor: adapt the verified evidence into concise social card posts, each with a single copy-paste executable prompt;
  > 4. Fact-Checker (Human Review Gate): cross-check every metric, path, and link against source evidence before final sign-off.

---

## 八、落地验收门禁与安全红线

1. **零幻觉证据溯源门禁**：成稿中的每一项性能数字、命令参数、文件路径和架构结论，都必须能在 `evidence-miner` 的证据清单中回溯到原始文件、Git 提交或 `/deja` 会话记录。
2. **源仓只读隔离**：`xworkmate-app` 等工程源码仓在内容采编全过程中保持 `readOnly: true`，只允许向 `docs` 目录写入成稿与配图描述。
3. **敏感信息脱敏门禁**：发布前必须完成自动化与人工双重检查，确认无本机宿主路径（如用户主目录绝对路径）、内网 IP、Token、Cookie 或未脱敏截图残留。
4. **人工终审闸门（`hasHumanGate: true`）**：`fact-checker` 输出核对清单后必须等待人工明确确认，才视为场景闭环交付完成。
