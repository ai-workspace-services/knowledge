---
title: 场景白皮书（research）：竞品与开源生态深度调研（ecosystem-competitor-research）
description: XWorkmate 第 6 个通用 AgentTeams 内置场景技术白皮书：通过 Product 与 Tech 双路并行采编及 Synthesizer 矩阵综合，调研目标产品交互、插件市场、扩展架构与用户痛点，沉淀可落地的多维对标矩阵与分阶段演进路线图。
slug: xworkmate-dsh-distro-scenario-research-ecosystem-competitor-research
lang: zh
tags:
  - xworkmate
  - agent-teams
  - research
  - competitor-analysis
  - open-source
  - plugin-architecture
  - playwright-mcp
  - whitepaper
---

# 场景白皮书（`research`）：竞品与开源生态深度调研（`ecosystem-competitor-research`）

> [!NOTE]
> 本文档为 **XWorkmate 第 6 个通用 AgentTeams 场景（已合入代码实现）** 的参考技术白皮书，所属分类为 **`research`（生态调研 / Research）**。
> 场景定义单源来自 `agent-teams-catalog.ts` 与 `scenario-config-dimensions.ts`，全部默认与推荐依赖均遵循 **MIT 开源免费协议**。

---

## 一、背景与场景定位

在 AI 桌面客户端、Agent 编排平台与插件生态快速迭代的环境中，研发与产品团队在规划新插槽（Slot）、插件市场或跨端交互前，常因调研方式低效而走弯路：

1. **体验视角与架构视角脱节**：只看官网宣传和功能截图，忽略底层扩展机制（Skill 加载方式、MCP 托管模式、JSON 配置扩展性与权限沙盒），导致“抄到界面却落不了架构”。
2. **手工串行调研耗时且难复用**：逐个打开竞品站点、官方文档与 GitHub 仓库翻找插件列表与社区吐槽，结论散落在零碎笔记中，无法与内部架构 ADR 形成结构化映射。
3. **缺少分阶段最小改造成本评估**：调研报告停留在罗列功能清单，没有结合当前代码仓现有扩展点给出可落地的优先级路线图。

`ecosystem-competitor-research` 通过 **Product（产品体验）+ Tech（技术与插件）双路并行采编 + Synthesizer 综合矩阵（3-Bot 协同）**，实现全只读外部探索与内部架构映射，一次产出一份可直接进入工程评审的对标矩阵与落地路线图。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 契约配置值 |
| :--- | :--- |
| `id` | `ecosystem-competitor-research` |
| `category` | `research`（中文：`生态调研` / 英文：`Research`） |
| `badgeZh` / `badgeEn` | `生态调研` / `Research` |
| `titleZh` | `竞品与开源生态深度调研` |
| `titleEn` | `Competitor & Ecosystem Deep Research` |
| `summaryZh` | `多路并行调研目标产品交互、插件市场、扩展架构与用户痛点，沉淀可落地的产品对比矩阵。` |
| `summaryEn` | `Run parallel product UX and technical plugin architecture research to produce an actionable comparison matrix and roadmap.` |
| `deliverableZh` | `多维对标矩阵 + 架构优缺点拆解 + 分阶段落地路线图` |
| `deliverableEn` | `Comparison Matrix + Architecture Breakdown + Phased Adoption Roadmap` |
| `hasHumanGate` | `false`（外部只读采编 + 文档产出，不涉及生产变更） |
| `source` | `curated`（内置精选场景 #6） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Target["目标产品 / 开源生态文档与网页链接"] --> ScoutP["1. scout-product (产品体验 · 并行只读)"]
    Target --> ScoutT["2. scout-tech (技术与插件 · 并行只读)"]
    ScoutP --> Synth["3. synthesizer (矩阵综合 · 映射现有架构并产出路线图)"]
    ScoutT --> Synth
    Synth --> Output["docs/ 架构文档仓沉淀《对标矩阵 + 最小插件化改造路线图》"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文标签 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `scout-product` | `Scout-Product (产品体验)` / `Scout-Product (UX)` | **外部只读采集** | 调研目标竞品的首屏引导流程、场景模板广场、移动端/远程协同体验及真实用户高频吐槽点，提取交互范式与转化漏斗特征。 |
| `scout-tech` | `Scout-Tech (技术与插件)` / `Scout-Tech (Architecture)` | **外部只读采集** | 拆解竞品与开源项目的插件开放性（Skills 规范、MCP 接入方式、插件市场安装机制、JSON 声明式扩展与开源许可证）及可复用交互协议。 |
| `synthesizer` | `Synthesizer (矩阵综合)` / `Synthesizer (Synthesis)` | **只读代码 + 文档写入 (`docs`)** | 结合当前参考仓库（`xworkmate-app`）既有插槽与能力边界，综合双路调研结果，输出《多维对标矩阵 + 架构优缺点拆解 + 最小插件化改造路线图》。 |

> [!NOTE]
> **研究边界声明**：本场景 `hasHumanGate: false`，因为参考代码仓（`xworkmate-app`）严格锁定 `readOnly: true`，仅允许在调研与架构文档仓（`docs`）输出分析报告与路线图草案，不修改任何业务源码或生产配置。

---

## 四、插件与 Skills 依赖清单（开源免费优先）

### 4.1 插件依赖（Plugins）

| 插件 Name | 标记 | 定位 | 许可证 & 版权归属 | 上游 / 镜像仓库 | 费用说明 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | `required: true` | 3-Bot 并行采编与矩阵综合编排面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-browser-use-bundle` | 推荐 | 封装 Playwright MCP（Headless Chromium）与 Chrome DevTools MCP，支持无头抓取文档、页面交互与渲染验证 | **MIT** · `ai-workspace-lab` / `Copyright (c) 2026 DeepSeek` | https://github.com/deepseek-ai/deepseek-harness （Distro: https://github.com/ai-workspace-lab/deepseek-harness ） | 开源免费，已内置于 XWorkmate |
| `dsh-deja` | 推荐 | 检索团队过往调研结论、技术选型否定记录与历史架构上下文，避免重复踩坑 | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |

### 4.2 必备技能（Skills）

| Skill Name | 标记 | 核心约束内容 | 许可证 & 版权归属 | 上游归档位置 |
| :--- | :---: | :--- | :--- | :--- |
| `harness-workflow` | `required: true` | 工程闭环与小步快跑协同方法论，约束证据收集、取舍分析与分阶段交付节奏 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/harness-workflow`） |
| `programming-paradigms` | 推荐 | 模块边界、插件扩展槽位、状态管理与 Twelve-Factor 架构评估标准 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/development-standards/programming-paradigms`） |

---

## 五、工作区绑定与 7 维场景配置契约

### 5.1 绑定工作区（`workspaces`）

| Workspace ID | 中文 / 英文标签 | 路径提示 (`pathHint`) | 角色 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `docs` | 调研与架构文档仓 / Architecture Docs | `docs` | `primary` | `false` |
| `xworkmate-app` | XWorkmate 参考仓 / XWorkmate Repo | `xworkmate-app` | `reference` | `true` |

### 5.2 7 维场景配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['ecosystem-competitor-research']`）

| 维度 | 配置项 ID | 契约详情 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `architecture-adrs` | 内部架构 ADR 与插槽契约（`sourceHint: docs/architecture`, `scope: local`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `ecosystem-watch` | 按需竞品与开源生态调研（`schedule: manual`, `owner: xworkmate`, `mode: read-only`） |
| **3. 任务接入 (`taskIngestions`)** | `browser-research-targets` | 目标网站与文档链接采集（`source: dsh-browser-use-bundle`, `triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | `harness-workflow`（必选）、`programming-paradigms`（推荐） |
| **5. MCP 服务 (`mcpServices`)** | `playwright-mcp` | Playwright MCP Headless 浏览器采集（`endpoint: dsh-experimental-browser-use-playwright-mcp`, `readOnly: true`） |
| **6. 消息通道 (`messageChannels`)** | `dsh-research-report` | XWorkmate 调研输出文档（`provider: dsh`, `target: docs`） |
| **7. 协作拓扑 (`collaboration`)** | 编排策略 | 拓扑：`Scout-Product + Scout-Tech (并行采编) -> Synthesizer (矩阵综合)`；`threadIsolation: true` |

---

## 六、中英文可复用启动 Prompt 模板

* **中文启动模板（`promptZh`）**：
  > 请启动「竞品与开源生态深度调研」AgentTeams 团队：
  > 1. Scout-Product：调研目标竞品的首屏引导、场景模板广场、移动端协同体验与用户高频吐槽点；
  > 2. Scout-Tech：拆解其插件开放性（Skill/MCP/市场安装/配置扩展）与可复用交互模式；
  > 3. Synthesizer：结合当前仓库现有插槽与能力边界，输出《对标矩阵 + 最小插件化改造路线图》。

* **英文启动模板（`promptEn`）**：
  > Launch the "Competitor & Ecosystem Deep Research" AgentTeams workflow:
  > 1. Scout-Product: analyze onboarding flows, scenario plazas, mobile companion UX, and user pain points;
  > 2. Scout-Tech: dissect plugin openness (Skills, MCP, marketplace installs, JSON extensibility);
  > 3. Synthesizer: map findings onto current repository extension slots and produce a phased adoption roadmap.

---

## 七、落地验收门禁与安全红线

1. **事实可核验与反虚构约束**：对标矩阵中的所有功能断言、开源协议、Star/版本信息与架构插槽引用必须来自真实抓取页面或参考仓库代码实证；未公开或无法确认的数据须明确标注「未披露 / 待实测」，严禁脑补填充。
2. **许可证兼容性审查**：`Scout-Tech` 在引入外部开源组件或插件机制参考时，必须核对上游 SPDX 许可证（优先 `MIT` / `Apache-2.0`），严禁将闭源专有协议或强传染性未评估方案直接纳入建议落地清单。
3. **非侵入与反机器人合规**：Playwright MCP 仅以 `readOnly: true` 访问公开文档与产品页面，严格遵守站点访问频率与反爬边界，不得绕过登录鉴权或 CAPTCHA 人机验证；所有产出只落盘至 `docs` 目录，绝不越权修改 `xworkmate-app` 参考仓源码。
