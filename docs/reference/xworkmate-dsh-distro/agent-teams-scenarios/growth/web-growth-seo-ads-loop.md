---
title: 场景白皮书（growth）：官网增长、SEO/GEO 与投放交付闭环（web-growth-seo-ads-loop）
description: XWorkmate 第 9 个通用 AgentTeams 场景落地技术白皮书：泛化多域 SEO/AEO/GEO 与 AI Bot 治理、向导式官网设计、Google/ChatGPT/X/Reddit 广告合规归因与 GitOps Flagger 金丝雀发布的 4-Bot 闭环、7 维配置与全开源免费优先依赖清单。
slug: xworkmate-dsh-distro-scenario-growth-web-growth-seo-ads-loop
lang: zh
tags:
  - xworkmate
  - agent-teams
  - growth
  - seo
  - geo
  - aeo
  - paid-ads
  - modern-web-guidance
  - gitops
  - flagger
  - whitepaper
---

# 场景白皮书（`growth`）：官网增长、SEO/GEO 与投放交付闭环（`web-growth-seo-ads-loop`）

> [!NOTE]
> 本文档为 **XWorkmate 第 9 个通用 AgentTeams 场景（规划待实施）** 的落地技术白皮书，所属新增分类为 **`growth`（官网增长 / Growth & Web）**。
> 文档完整区分布局规划、代码实现目标与技能开源归档计划，确保全部默认必选依赖遵循**全开源免费（MIT / Apache-2.0）**原则。

---

## 一、背景与场景泛化定位

在多域名矩阵 SaaS 与开源产品体系的官网演进实战中，团队往往需要同时跨越四个通常割裂的工程域：

1. **多域名 SEO / AEO / GEO 与 AI Bot 策略治理**：理清公司品牌主域、基础平台服务主域、控制台域与独立产品域之间的 `canonical`、JSON-LD、`sitemap.xml`（防高并发/限流触发抓取失败）与 `llms.txt` 边界，并在放行 `Googlebot`、`AdsBot-Google`、`OAI-AdsBot` 等搜索/广告审核爬虫的同时执行边缘 WAF 策略。
2. **向导式官网架构与现代 Web 标准优化**：围绕多产品协同与开源解决方案梳理首屏选型向导、响应式布局（`@container`、`tabs`、原生 `<details>` 语义手风琴）、中文输入法防误触与 Core Web Vitals 优化。
3. **跨平台付费广告合规与归因链路**：同步满足 Google Ads、ChatGPT Ads（`ads.openai.com`）、X Ads 与 Reddit Ads 对落地页语言一致性、同域 HTTP 200 直达、零误导宣传、委婉合规文案以及 GTM / GA4 / Pixel 转化归因的审核要求。
4. **GitOps + Flagger Canary 渐进发布与线上实测**：通过隔离 `worktree` 提交 PR，经 Release Tag 触发镜像构建与 GitOps 晋级、边缘限流白名单同步，最后以 `Googlebot` / `OAI-AdsBot` 线上探针完成合规验收。

`web-growth-seo-ads-loop` 将上述完整实战链路**泛化为领域无关的 4-Bot 增长工程闭环**，可复用于任意多域名 SaaS、开发者工具与开源项目官网的改版、投放就绪改造与持续巡检。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 规划配置值 |
| :--- | :--- |
| `id` | `web-growth-seo-ads-loop` |
| `category` | `growth`（中文：`官网增长` / 英文：`Growth & Web`） |
| `badgeZh` / `badgeEn` | `增长闭环` / `Growth Loop` |
| `titleZh` | `官网增长、SEO/GEO 与投放交付闭环` |
| `titleEn` | `Web Growth, SEO/GEO & Ad-Ready Delivery Loop` |
| `summaryZh` | `将多域 SEO/AEO/GEO 与 AI 爬虫治理、向导式官网改版、多平台广告合规与转化归因、以及 GitOps 金丝雀发版串联为可复用的 4-Bot 增长工程闭环。` |
| `summaryEn` | `Reusable 4-bot growth engineering loop combining multi-domain SEO/AEO/GEO & AI bot governance, guided website redesign, multi-platform ad compliance & attribution, and GitOps Canary delivery.` |
| `deliverableZh` | `多域可见度基线报告、交互式改版原型、隔离 worktree PR 与合规/性能测试证据、广告追踪与边缘路由灰度验收清单。` |
| `deliverableEn` | `Multi-domain visibility baseline report, interactive redesign prototype, isolated worktree PR with compliance & perf verification, and ad-tracking + Canary rollout checklist.` |
| `hasHumanGate` | `true`（强制启用人工审批闸门） |

---

## 三、4-Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Auditor["1. visibility-ads-auditor (可见度与投放审计 · 只读基线)"] --> Architect["2. web-product-architect (官网架构与向导设计 · 原型与合规文案)"]
    Architect --> Builder["3. frontend-seo-builder (前端与策略实现 · 隔离 worktree)"]
    Builder --> Gatekeeper["4. release-gatekeeper (合规验收与灰度闸门 · 人工审批)"]
    Gatekeeper -. "获批后执行合并/Tag/Canary 与线上探针" .-> Prod["生产环境多域名验收 (Googlebot / OAI-AdsBot / CWV)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文名 | 权限边界 | 泛化核心职责 |
| :--- | :--- | :--- | :--- |
| `visibility-ads-auditor` | 可见度与投放审计 / Visibility & Ads Auditor | **严格只读** | 巡检多域名 `robots.txt`、`sitemap.xml`、`llms.txt`、`canonical`/JSON-LD、AI 爬虫与广告审核爬虫（`AdsBot-Google`、`OAI-AdsBot`）可达性；核查 GTM / GA4 / Pixel 转化归因与投放预算浪费基线。 |
| `web-product-architect` | 官网架构与向导设计 / Web Product Architect | **只读代码 + 原型产出** | 依据产品矩阵与广告平台落地页政策（Google/ChatGPT/X/Reddit Ads）输出向导式信息架构、桌面/移动端响应式原型、合规微调文案与 `modern-web-guidance` 现代 Web 改造清单。 |
| `frontend-seo-builder` | 前端与策略实现 / Frontend & SEO Builder | **隔离 `worktree` 读写** | 在独立 Git `worktree` 中落地 UI、多域 Host 路由/Metadata/JSON-LD、Sitemap 缓存与边缘 WAF/AI Bot 策略；跑通 `typecheck`、单测、排版阶梯与本地浏览器 CWV / A11y 验证。 |
| `release-gatekeeper` | 合规验收与灰度闸门 / Release Gatekeeper | **人工审批闸门前置** | 汇总测试与预检脚本证据并停在人工确认前；获批后方可执行 PR 合并、Release Tag、GitOps + Flagger Canary 渐进发布与线上 `Googlebot`/`OAI-AdsBot` 实测验收。 |

> [!IMPORTANT]
> **高风险写操作红线**：涉及 PR 合并、Cloudflare WAF 规则下发、DNS 记录切换、广告账户写操作或生产环境 Flagger Canary 晋级时，必须经由人工审批闸门确认，严禁 Agent 擅自越权执行。

---

## 四、依赖账单：插件（Plugins · 开源免费优先）

场景依赖严格遵循 **「全开源免费本地栈为必填（`required: true`），Freemium 或商业订阅 MCP 为可选（`required: false`），专有闭源插件坚决剔除」** 原则。

### 4.1 核心默认必选（100% 开源 + 本地免费运行，无付费门槛）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游地址 | 费用 / 运行说明 |
| :--- | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | 4-Bot 编排与协作面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-connectors` | 远程 MCP & GitHub/Cloud 连接器核心 | **MIT** · `ai-workspace-lab`（参考 `GooDAnDReaDY` MIT） | https://github.com/ai-workspace-lab/dsh-connectors | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-browser-use-bundle` | 本地浏览器渲染、截图与 CWV/A11y 实测（封装 Chrome DevTools MCP + Playwright MCP） | **MIT** · `ai-workspace-lab` / `Copyright (c) 2026 DeepSeek` | https://github.com/deepseek-ai/deepseek-harness （Distro: https://github.com/ai-workspace-lab/deepseek-harness ） | 开源免费，已内置于 XWorkmate |
| `chrome-devtools-mcp` (`chrome-devtools-plugin`) | 独立 Chrome DevTools MCP（LCP / A11y / DOM / Cookie 诊断） | **Apache-2.0** · `Chrome DevTools Team (Google)` | https://github.com/ChromeDevTools/chrome-devtools-mcp | 开源免费，可本地 `npx` 直跑 |
| `modern-web-guidance-plugin` | 现代 Web 标准检索与旧代码扫描（`npx modern-web-guidance`） | **Apache-2.0** · `Google Chrome` | https://github.com/GoogleChrome/modern-web-guidance | 开源免费，纯本地/开源 CLI |
| `dsh-deja` | 跨会话历史复盘与投放/改版记忆 | **MIT** · `Copyright (c) 2026 Vladislav Shulcz` | https://github.com/vshulcz/deja-vu （Distro: https://github.com/ai-workspace-lab/dsh-deja ） | 开源免费，已内置于 XWorkmate |

### 4.2 开源可选插件（`required: false`，按需开启，不阻塞主闭环）

| 插件 Name | 定位 | 许可证 & 版权归属 | 上游地址 | 费用 / 外部依赖与降级说明 |
| :--- | :--- | :--- | :--- | :--- |
| `dsh-slack` | Slack Socket Mode 审批与通知通道 | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-subagent-antigravity` | 通过 `agy` CLI 调度 Antigravity 子智能体 | **MIT** · `Copyright (c) 2026 ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-subagent-antigravity | 插件开源免费；运行需本机已装 `agy` |
| `whywontai` | AI 爬虫 `robots.txt` 与 SEO/AEO/GEO 6 维可见度扫描 | **MIT** · `Copyright (c) 2026 MVR Capital Holdings LLC` | https://github.com/mitchkj25/why-wont-ai | **Freemium**：插件 MIT；`check_robots` 免费免登录，深度扫描需免费账号 Key（超额付费），未登录自动降级本地探测 |
| `adspirer-analytics` | 只读跨平台广告（Google/ChatGPT Ads）、GA4/GSC 追踪审计 | **MIT** · `Copyright (c) 2025-2026 Adspirer` | https://github.com/Adspirer/adspirer-analytics-antigravity-plugin | **Freemium**：插件 MIT；远端 MCP `https://mcp.adspirer.com/analytics` 需账号并受套餐配额限制，未连接时跳过直接读代码/UTM 检查 |
| `semrush` | 深度关键词、外链、竞品与技术 SEO 审计 | **Apache-2.0** · `Copyright 2026 Semrush Inc.` | https://github.com/semrush/semrush-antigravity-plugin | **商业后端可选**：插件 Apache-2.0；远端 MCP 需 Semrush 付费 API 订阅 |
| `mobbin` | 真实产品 UI 截图与交互流参考库 | **MIT** · `Copyright (c) 2026 Mobbin` | https://github.com/mobbin/skills | **商业后端可选**：插件 MIT；远端 MCP 需对应 Mobbin 订阅计划 |

### 4.3 合规剔除项（严禁纳入开源场景依赖）

* **`product-design`**（OpenAI，`license: "Proprietary"`）：闭源商业插件，不纳入场景依赖；设计原型与降噪规范由开源 `modern-web-guidance` 与通用设计规范替代。
* **`generative_ui`**（宿主内置专有交互工具）：不作为开源场景硬依赖；在 XWorkmate 中统一改为生成本地静态 HTML / Next.js 预览页，并通过 `dsh-browser-use-bundle` / `chrome-devtools-mcp` 进行视口渲染与截图验真。

---

## 五、依赖账单：Skills（开源免费优先与归档计划）

### 5.1 核心必选 Skills（`required: true`）

| Skill Name | 归类 | 许可证 & 版权归属 | 上游地址 / 当前状态 |
| :--- | :--- | :--- | :--- |
| `modern-web-guidance` | 现代 HTML/CSS/JS、响应式、CWV 与无障碍 | **Apache-2.0** · `Google Chrome` | https://github.com/GoogleChrome/modern-web-guidance （`skills/modern-web-guidance`）· 开源可用 |
| `store-and-startup-homepage-spec` | 官网 30 秒审核就绪、同域 200 与合规验收 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/store-and-startup-homepage-spec`）· 已入库 |
| `gitops-canonical-resource-delivery` | GitOps 单源真相与 Flagger 金丝雀发布 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/gitops-canonical-resource-delivery`）· 已入库 |
| `network-dns-tls-edge-management` | 多域 DNS、TLS、边缘代理限流与爬虫放行 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/network-dns-tls-edge-management`）· 已入库 |
| `multi-domain-seo-geo-ai-bot-governance` | 多域 SEO/AEO/GEO、`robots`/`sitemap`/`llms.txt` 与 WAF 策略 | **自研（规划 MIT）** · `ai-workspace-lab` | **规划归档中**：将脱敏泛化后合入 https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `paid-ads-platform-onboarding` | Google / ChatGPT / X / Reddit Ads 落地页合规、UTM 与归因 | **自研（规划 MIT）** · `ai-workspace-lab` | **规划归档中**：将脱敏泛化后合入 https://github.com/ai-workspace-lab/xworkspace-core-skills |

### 5.2 推荐可选 Skills（`required: false`）

| Skill Name | 归类 | 许可证 & 版权归属 | 上游地址 / 当前状态 |
| :--- | :--- | :--- | :--- |
| `geo-seo-audit` | 10 步深度 GEO/SEO 顾问式审计与反浪费黑名单 | **自研（规划 MIT）** · `ai-workspace-lab` | **规划归档中**：同步归档至 https://github.com/ai-workspace-lab/xworkspace-core-skills |
| `chrome-devtools` / `a11y-debugging` / `debug-optimize-lcp` | 浏览器实测、无障碍审计与 LCP 优化 | **Apache-2.0** · `Chrome DevTools Team` | https://github.com/ChromeDevTools/chrome-devtools-mcp · 100% 开源免费 |
| `vault-eso-tls-certificate-governance` | 证书自动化与 Secret 轮换治理 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/operations-management/vault-eso-tls-certificate-governance`）· 已入库 |
| `check-ai-crawler-access` / `ai-visibility-scan` | Why Won't AI 爬虫可达性与 6 维可见度扫描 | **MIT** · `MVR Capital Holdings LLC` | https://github.com/mitchkj25/why-wont-ai · 可选（配套 Freemium MCP） |
| `adspirer-analytics-tracking-audit` / `adspirer-analytics-wasted-spend` | 转化追踪审计与浪费预算排查 | **MIT** · `Adspirer` | https://github.com/Adspirer/adspirer-analytics-antigravity-plugin · 可选（配套 Freemium MCP） |
| `technical-seo-audit` / `schema-markup` | Semrush 技术 SEO 与结构化数据审计 | **Apache-2.0** · `Semrush Inc.` | https://github.com/semrush/semrush-antigravity-plugin · 可选（商业订阅后端） |

---

## 六、工作区绑定与 7 维场景配置契约

### 6.1 绑定工作区（`workspaces`）

| Workspace ID | 角色标签 | 路径提示 (`pathHint`) | 隔离模式 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :--- |
| `portal` | 官网与前端工程仓 / Web Portal Repo | `portal` | `worktree` | `false` |
| `knowledge` | 品牌文案与合规知识库 / Docs & Brand Repo | `knowledge` | `reference` | `true` |
| `gitops` | 边缘路由、WAF 与 Flagger 发布仓 / GitOps Repo | `gitops` | `worktree` | `false` |

### 6.2 7 维配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['web-growth-seo-ads-loop']`）

| 维度 | 配置项 ID | 说明与契约 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `growth-seo-geo-specs` | 多域 SEO/GEO 与官网审核规范手册（`scope: shared`, `readOnly: true`） |
| | `growth-ads-compliance-guide` | Google/ChatGPT/X/Reddit 广告合规与转化归因基准（`scope: shared`, `readOnly: true`） |
| | `deja-growth-history` | `/deja` 历史官网改版、爬虫拦截与投放复盘记忆（`scope: local`, `readOnly: false`） |
| **2. 自动化 (`automations`)** | `growth-weekly-visibility-patrol` | 每周一 `0 9 * * 1`：多域 `robots.txt`/`sitemap.xml`/`llms.txt` 与 AI 爬虫可达性只读巡检（`owner: xworkmate`, `mode: read-only`） |
| | `growth-weekly-ads-attribution-audit` | 每周三 `0 10 * * 3`：跨平台广告浪费预算与 GA4/GTM 转化追踪只读审计（`owner: xworkmate`, `mode: read-only`） |
| | `growth-gated-rollout` | `manual`：官网改版 PR、WAF 规则下发与生产 Flagger Canary 晋级（`owner: shared`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `gsc-sitemap-index-alert` | Search Console 站点地图抓取异常或收录下跌告警（`triggerType: alert`） |
| | `ads-policy-tracking-poll` | 广告平台落地页审核拒登或归因掉线巡检（`triggerType: poll`） |
| | `manual-growth-campaign-brief` | 人工发起的官网产品重构、新域上线或营销活动 Brief（`triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | 见第五节（核心 6 项全开源/规划 MIT 归档 + 可选 6 项） |
| **5. MCP 服务 (`mcpServices`)** | `chrome-devtools-mcp` | 本地无密钥 Chrome DevTools MCP（`required: true`, `readOnly: false`） |
| | `whywontai` | `https://mcp.whywontai.com/`（`required: false`, `readOnly: true`，可选 Freemium） |
| | `adspirer-analytics` | `https://mcp.adspirer.com/analytics`（`required: false`, `readOnly: true`，可选 Freemium） |
| | `semrush` | `https://mcp.semrush.com/antigravity/v2/mcp`（`required: false`, `readOnly: true`，可选商业订阅） |
| **6. 消息通道 (`messageChannels`)** | `dsh-growth-thread` | XWorkmate 主会话线程（`provider: dsh`） |
| | `slack-growth-gate` | 可选 `#growth-release` 审批与巡检摘要通道（`provider: slack`, `mode: 可选 · Socket Mode (dsh-slack)`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与降级策略 | `threadIsolation: true`，`mentionOnly: true`，`maxBotRelays: 4`；PR 合并、WAF 策略发布、DNS 变更与生产灰度晋级前停留在人工审批闸门；若 `whywontai`/`adspirer-analytics`/`semrush` 未登录或离线，自动降级为本地 `curl`/`Googlebot` 探针 + 本地静态预览验证，确保主闭环不断裂。 |

---

## 七、中英文可复用启动 Prompt 模板

以下模板面向任意多域名网站通用化设计，不绑定单一产品名或固定域名：

* **中文启动模板（`promptZh`）**：
  > 启动【官网增长、SEO/GEO 与投放交付闭环】4-Bot 协作流：
  > 1. **可见度与投放审计（只读基线）**：核查目标主站与各产品域名的 `robots.txt`、`sitemap.xml`、`llms.txt`、`canonical`/JSON-LD、搜索与广告审核爬虫放行状态，以及 GTM/GA4/Pixel 归因健康度（外部 MCP 未登录时自动降级为本地探针）。
  > 2. **官网架构与向导设计**：依据目标产品矩阵与 Google/ChatGPT/X/Reddit Ads 合规要求，结合 `modern-web-guidance` 输出向导式信息架构、桌面/移动原型与审核友好的委婉文案。
  > 3. **前端与策略实现（隔离 worktree）**：在 `portal` 与 `gitops` 隔离 worktree 中实现页面改造、Metadata/JSON-LD、Sitemap 缓存及边缘限流白名单，跑通 `typecheck`、单测与本地浏览器 CWV/A11y 检查。
  > 4. **合规验收与灰度闸门（人工审批）**：提交变更对照表与探针证据并在人工审批闸门暂停；获批后执行 PR 合并、Release Tag、GitOps + Flagger Canary 晋级与线上爬虫实测验收。

* **英文启动模板（`promptEn`）**：
  > Launch the [Web Growth, SEO/GEO & Ad-Ready Delivery Loop] 4-bot workflow:
  > 1. **Visibility & Ads Auditor (Read-Only Baseline)**: Audit multi-domain `robots.txt`, `sitemap.xml`, `llms.txt`, `canonical`/JSON-LD, search & ad crawler reachability, and GTM/GA4/Pixel tracking health (gracefully fall back to local probes if optional remote MCPs are unauthenticated).
  > 2. **Web Product Architect**: Apply `modern-web-guidance` and multi-platform ad policies (Google, ChatGPT, X, Reddit Ads) to produce a guided IA, responsive desktop/mobile prototype, and policy-safe copy updates.
  > 3. **Frontend & SEO Builder (Isolated Worktree)**: Implement UI updates, host metadata/JSON-LD, sitemap caching, and edge rate-limit/WAF exemptions inside isolated `portal` and `gitops` worktrees, passing typecheck, unit tests, and local CWV/a11y checks.
  > 4. **Release Gatekeeper (Human Gate)**: Present verification evidence and pause at the explicit human approval gate before merging PRs, tagging releases, promoting GitOps/Flagger Canary rollouts, and running live crawler probes.

---

## 八、下一阶段工程落地实施清单与验收门禁

本白皮书评审通过后，后续代码实施分为三个有序阶段（当前尚未修改业务代码仓）：

### Phase A：自研 Skills 脱敏归档（`ai-workspace-lab/xworkspace-core-skills`）

1. 将本地沉淀的 3 个技能按 `MIT` 协议脱敏泛化（移除硬编码私有路径与特定会话上下文），补充示例与检查清单：
   * `multi-domain-seo-geo-ai-bot-governance`
   * `paid-ads-platform-onboarding`
   * `geo-seo-audit`
2. 归档至 `xworkspace-core-skills` 对应工程/运营规范目录，并同步更新 `skills/README.md` 索引。

### Phase B：XWorkmate 场景目录接入（`ai-workspace-lab/xworkmate-app`）

1. `dsh-distro/packages/xworkmate-ui/src/layout/agent-teams-catalog.ts`：
   * 在 `AgentTeamScenarioCategory` 与 `VALID_CATEGORIES` 新增 `'growth'`；
   * 在 `AGENT_TEAM_SCENARIO_CATEGORIES` 增加 `{ id: 'growth', labelZh: '官网增长', labelEn: 'Growth & Web' }`；
   * 在 `CURATED_AGENT_TEAM_SCENARIOS` 追加第 9 个模板 `web-growth-seo-ads-loop`。
2. `dsh-distro/packages/xworkmate-ui/src/layout/scenario-config-dimensions.ts`：
   * 补充 `CURATED_SCENARIO_CONFIG_DIMENSIONS['web-growth-seo-ads-loop']` 完整 7 维预设。
3. `dsh-distro/packages/xworkmate-ui/src/layout/scenario-artwork.ts`：
   * 新增第 9 张离线可用 Base64 SVG 封面图（延续深色磨砂玻璃几何风格）与 `FALLBACK_CATEGORY_GRADIENTS.growth`。
4. `dsh-distro/packages/xworkmate-ui/tests/agent-teams-catalog.test.ts`：
   * 将精选场景断言数量从 `8` 升级为 `9`，补齐分类筛选、全开源必选/可选标记、7 维渲染及 SSR 测试；
   * 执行 `pnpm --filter @ai-workspace-lab/xworkmate-ui typecheck` 与 `pnpm --filter @ai-workspace-lab/xworkmate-ui test` 全部通过。

### Phase C：多域上线与合规回归门禁

* **爬虫与边缘实测**：`Googlebot`、`AdsBot-Google`、`OAI-AdsBot` 对核心落地页与 `/sitemap.xml`、`/robots.txt`、`/llms.txt` 返回 HTTP `200`，且边缘并发限流策略豁免静态站点地图与机器人清单路由。
* **官网合规探针**：官网验收脚本全项通过，无跨站跳转、无死链外跳、隐私/条款/联系方式/删除入口齐备。
* **灰度发布**：GitOps + Flagger Canary 状态晋级为 `Succeeded` 后完成线上复测闭环。
