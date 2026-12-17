---
title: 场景白皮书（engineering）：五端协同构建 & 合规发版闭环（multi-platform-release-loop）
description: XWorkmate 第 7 个通用 AgentTeams 内置场景技术白皮书：基于 Fastforge 与 AgentTeams 调度本地 Mac 与远程 Linux/Windows 节点，完成五端打包、全量回归测试、三端商店合规审查与 Distribution 目录对账的人工审批发版闭环。
slug: xworkmate-dsh-distro-scenario-engineering-multi-platform-release-loop
lang: zh
tags:
  - xworkmate
  - agent-teams
  - engineering
  - fastforge
  - multi-platform
  - release
  - app-store-compliance
  - whitepaper
---

# 场景白皮书（`engineering`）：五端协同构建 & 合规发版闭环（`multi-platform-release-loop`）

> [!NOTE]
> 本文档为 **XWorkmate 第 7 个通用 AgentTeams 场景（已合入代码实现）** 的参考技术白皮书，所属分类为 **`engineering`（工程协同 / Engineering）**。
> 场景定义单源来自 `agent-teams-catalog.ts`、`scenario-config-dimensions.ts` 与配套插件 `@ai-workspace-lab/dsh-release-agent-loop`，默认核心依赖全部采用 **MIT 开源免费协议**。

---

## 一、背景与场景定位

跨端桌面与移动应用（同时覆盖 **macOS、iOS、Android、Windows、Linux** 五端）在发版过程中长期面临四重工程摩擦：

1. **多端版本号与签名状态割裂**：`pubspec.yaml` 版本号/Build ID 与五端原生配置文件（Xcode `Info.plist` / Android `build.gradle` / MSIX / AppImage）容易失步，或因重复占用不可变 Tag 导致发布冲突。
2. **混合算力节点调度复杂**：macOS/iOS 必须依托本地或专用 Apple Silicon 节点签名打包，而 Linux 与 Windows 往往通过远程构建节点并行产包，人工切换终端极易遗漏测试或产物摘要。
3. **三端应用商店合规门槛高**：Apple App Store（如 `2.1` / `3.1.1` / `5.4` / `5.1.1(v)`）、Google Play Data Safety 与 Microsoft Store MSIX 清单各有严格的审核红线，漏审即遭拒审退回。
4. **产物摘要与分发目录对账易出错**：构建产物的 64 位 SHA256 摘要台账、GitHub Releases 资源与 `distribution` 分发目录 PR 之间若未做自动化校验，公开下载链接可能出现 404 或校验和不匹配。

`multi-platform-release-loop` 将「版本预检 → 混合节点五端构建与测试 → 三端商店合规与 SHA256 核验 → 人工闸门放行与 Distribution 对账」固化为标准化 **4-Bot 发版工程闭环**。

---

## 二、场景元信息（`AgentTeamScenarioTemplate` 契约）

| 字段 | 契约配置值 |
| :--- | :--- |
| `id` | `multi-platform-release-loop` |
| `category` | `engineering`（中文：`工程协同` / 英文：`Engineering`） |
| `badgeZh` / `badgeEn` | `五端发版` / `5-Platform Release` |
| `titleZh` | `五端协同构建 & 合规发版闭环` |
| `titleEn` | `5-Platform Build, Test & Release Loop` |
| `summaryZh` | `基于 Fastforge 与 AgentTeams 协同调度本地 Mac 与远程 Linux/Win 节点，完成五端打包、全量回归测试、三端商店合规审查与 Distribution 目录对账。` |
| `summaryEn` | `Coordinate local Mac and remote Linux/Windows nodes via Fastforge & AgentTeams for 5-platform packaging, full regression tests, 3-store compliance audits, and Distribution catalog sync.` |
| `deliverableZh` | `五端构建产物 + SHA256 摘要台账 + 合规审查单 + Distribution PR` |
| `deliverableEn` | `5-Platform Artifacts + SHA256 Ledger + Store Compliance Report + Distribution PR` |
| `hasHumanGate` | `true`（强制停在 `awaiting_human_approval` 等待人工放行） |
| `source` | `curated`（内置精选场景 #7） |

---

## 三、多 Bot 协作拓扑与权责边界

```mermaid
flowchart LR
    Pre["1. preflight-auditor (Preflight · 版本与环境预检 · 只读)"] --> Build["2. platform-builder (Builder · 五端构建与测试 · 隔离 worktree + 混合节点)"]
    Build --> QA["3. qa-compliance (QA-Compliance · 商店合规与 SHA256 核验 · 只读)"]
    QA --> Pub["4. release-publisher (Publisher · 停在 awaiting_human_approval 人工闸门)"]
    Pub -. "人工放行后提交 Distribution PR 与公开链接巡检" .-> Dist["Distribution 目录同步与线上下载验收 (HTTP 200/302 + SHA256)"]
```

### 角色职责与操作边界

| 角色 ID | 中文 / 英文标签 | 权限边界 | 核心职责 |
| :--- | :--- | :--- | :--- |
| `preflight-auditor` | `Preflight (版本与环境预检)` / `Preflight (Parity & Env)` | **严格只读** | 核对 `pubspec.yaml` 版本号与 Build ID 在 macOS、iOS、Android、Windows、Linux 五端原生配置的一致性，检查 Fastforge / Flutter / Signing 工具链就绪状态，阻断重复 `(appRepo, tag, buildNumber)` Tag 冲突。 |
| `platform-builder` | `Builder (五端构建与测试)` / `Builder (5-Platform Build)` | **隔离 `worktree` + 混合节点执行** | 并行调度本地 Mac（macOS `dmg`/`pkg`/`zip` & iOS `ipa`）、远程 Linux（Linux `appimage`/`deb`/`rpm` & Android `apk`/`aab`）与远程 Windows（`exe`/`msix`/`zip`），跑通 `flutter analyze`、`flutter test`、`go test` 并记录完整 64 位 SHA256 摘要。 |
| `qa-compliance` | `QA-Compliance (合规与摘要核验)` / `QA-Compliance (Store Audit)` | **严格只读** | 审查 Apple App Store（`2.1` / `3.1.1` / `5.4` / `5.1.1(v)`）、Google Play Data Safety 与 Windows MSIX 身份清单，核验全量产物 64 位 SHA256 台账完整性。 |
| `release-publisher` | `Publisher (人工闸门与分发)` / `Publisher (Human Gate)` | **人工审批闸门前置** | 停在 `awaiting_human_approval` 等待人工放行；获批后方可执行提交 `distribution` 目录 PR、抽检公开下载链接 HTTP `200`/`302` 与 SHA256 一致性，并生成脱敏发版报告。 |

> [!IMPORTANT]
> **不可变发版红线**：任何对已发布 `(appRepo, tag, buildNumber)` 的覆盖尝试必须被预检直接拒绝；未经 `awaiting_human_approval` 显式放行，严禁创建正式 Release、合入 `distribution` 目录 PR 或推送商店提审。

---

## 四、插件与 Skills 依赖清单（开源免费优先）

### 4.1 插件依赖（Plugins）

| 插件 Name | 标记 | 定位 | 许可证 & 版权归属 | 上游 / 镜像仓库 | 费用说明 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| `@nanmicoder/dsh-agent-teams` | `required: true` | 4-Bot 发版流水线编排与协同面板 | **MIT** · `Copyright (c) 2026 程序员阿江 (Relakkes)` | https://github.com/NanmiCoder/dsh-agent-teams （Distro: https://github.com/ai-workspace-lab/dsh-agent-teams ） | 开源免费，已内置于 XWorkmate |
| `@ai-workspace-lab/dsh-release-agent-loop` | 配套核心 | 五端构建、商店合规审计、64 位 SHA256 校验与不可变发版闸门工具集 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-release-agent-loop | 开源免费（独立 L3 插件按需安装） |
| `@ai-workspace-lab/dsh-subagent-acp` | 推荐 | 通过 ACP 调度独立子智能体执行隔离 worktree 修复与跨节点构建校验 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-subagent-acp | 开源免费（独立 L3 插件按需安装） |
| `@ai-workspace-lab/dsh-connectors` | 推荐 | GitHub Releases / Actions 连接器与远端 MCP 桥接 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/dsh-connectors | 开源免费，已内置于 XWorkmate |
| `dsh-slack` | 可选 | Slack Socket Mode `#finops` 审批播报与发版留痕 | **MIT** · `Copyright (c) 2026 STARDUSTLC666` | https://github.com/STARDUSTLC666/dsh-slack | 开源免费，已内置于 XWorkmate |

### 4.2 必备技能（Skills）

| Skill Name | 标记 | 核心约束内容 | 许可证 & 版权归属 | 上游归档位置 |
| :--- | :---: | :--- | :--- | :--- |
| `app-store-release-playbook` | `required: true` | Apple App Store / Microsoft Partner Center / Google Play 三平台审核合规、素材尺寸与字段核验 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/app-store-release-playbook`） |
| `ci-cd-workflow-spec` | 推荐 | CI/CD 职责分离、不可变制品、OIDC 最小权限与防假绿门禁 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/ci-cd-workflow-spec`） |
| `multi-environment-delivery-and-release` | 推荐 | 多环境发布隔离、Tag 治理与升级回滚策略 | **MIT** · `ai-workspace-lab` | https://github.com/ai-workspace-lab/xworkspace-core-skills （`skills/engineering-standards/multi-environment-delivery-and-release`） |

---

## 五、工作区绑定与 7 维场景配置契约

### 5.1 绑定工作区（`workspaces`）

| Workspace ID | 中文 / 英文标签 | 路径提示 (`pathHint`) | 角色 (`role`) | 只读 (`readOnly`) |
| :--- | :--- | :--- | :--- | :---: |
| `xworkmate-app` | XWorkmate 构建工作树 / XWorkmate Worktree | `xworkmate-app` | `worktree` | `false` |
| `distribution` | Distribution 分发目录 / Distribution Catalog | `distribution` | `worktree` | `false` |
| `xworkmate-bridge` | Bridge 兼容校验仓 / Bridge Repo | `xworkmate-bridge` | `reference` | `true` |

### 5.2 7 维场景配置明细（`CURATED_SCENARIO_CONFIG_DIMENSIONS['multi-platform-release-loop']`）

| 维度 | 配置项 ID | 契约详情 |
| :--- | :--- | :--- |
| **1. 知识库 (`knowledgeBases`)** | `release-compliance-checklist` | 三端商店合规与 Fastforge 发布手册（`sourceHint: docs/README_TESTING.md`, `scope: local`, `readOnly: true`） |
| **2. 自动化 (`automations`)** | `release-tag-pipeline` | 版本发布人工触发五端构建（`schedule: manual`, `owner: xworkmate`, `mode: human-gated`） |
| **3. 任务接入 (`taskIngestions`)** | `git-release-branch` | Release 分支与分发目录状态（`source: dsh-release-agent-loop`, `triggerType: manual`） |
| **4. Skills (`requiredSkills`)** | — | `app-store-release-playbook`（必选）、`ci-cd-workflow-spec`（推荐）、`multi-environment-delivery-and-release`（推荐） |
| **5. MCP 服务 (`mcpServices`)** | `github-release-mcp` | GitHub Releases / Actions MCP（`endpoint: https://api.githubcopilot.com/mcp/`, `authRef: GITHUB_TOKEN / OIDC`, `readOnly: false`, `required: true`） |
| **6. 消息通道 (`messageChannels`)** | `slack-release-gate` | Slack `#finops` 审批播报（`provider: slack`, `target: #finops`, `botIdentity: @XWorkmate FinOps`, `mode: Socket Mode (dsh-slack)`, `authRef: DSH_SLACK_TOKEN`） |
| **7. 协作拓扑 (`collaboration`)** | 编排与闸门策略 | 拓扑：`Preflight -> Builder (Mac/Linux/Win 并行) -> QA-Compliance -> Publisher (人工闸门)`；`threadIsolation: true`，`maxBotRelays: 4`；审批闸门：`停在 awaiting_human_approval 等待人工确认后提交 Distribution PR` |

---

## 六、中英文可复用启动 Prompt 模板

* **中文启动模板（`promptZh`）**：
  > 请作为 AgentTeams Captain 启动「五端协同构建 & 合规发版闭环」，严格按 4 阶段 DAG 协同调度：
  > 1. Preflight（只读）：核对 pubspec.yaml 版本号与 Build ID 在 macOS、iOS、Android、Windows、Linux 五端原生配置的一致性，检查 Fastforge / Flutter / Signing 就绪状态并阻断重复 Tag；
  > 2. Builder（隔离 worktree + 混合节点）：并行调度本地 Mac（macOS dmg/pkg/zip & iOS ipa）、远程 Linux（Linux appimage/deb/rpm & Android apk/aab）与远程 Windows（exe/msix/zip），跑通 flutter analyze / flutter test / go test 并记录 64 位 SHA256；
  > 3. QA-Compliance（只读）：审查 Apple App Store（2.1 / 3.1.1 / 5.4 / 5.1.1(v)）、Google Play Data Safety 与 Windows MSIX 清单，核验全量产物 SHA256 台账；
  > 4. Publisher（人工审批闸门）：停在 awaiting_human_approval 等待人工放行，确认后提交 Distribution 目录 PR、抽检公开下载链接 HTTP 200/302 与 SHA256 一致性并输出脱敏发版报告。

* **英文启动模板（`promptEn`）**：
  > Act as AgentTeams Captain and launch the "5-Platform Build, Test & Release Loop" 4-stage DAG:
  > 1. Preflight (read-only): verify pubspec.yaml version+build parity across macOS, iOS, Android, Windows, and Linux native configs, validate Fastforge/SDK readiness, and prevent immutable tag collisions;
  > 2. Builder (isolated worktree + hybrid nodes): fan out builds and test suites across local Mac (macOS dmg/pkg/zip & iOS ipa), remote Linux (Linux appimage/deb/rpm & Android apk/aab), and remote Windows (exe/msix/zip), recording 64-char SHA256 digests;
  > 3. QA-Compliance (read-only): audit Apple App Store (2.1, 3.1.1, 5.4, 5.1.1(v)), Google Play Data Safety, and Windows MSIX identity alongside the SHA256 artifact ledger;
  > 4. Publisher (Human Approval Gate): pause at awaiting_human_approval for sign-off before opening the Distribution catalog PR, verifying public HTTP 200/302 + SHA256 parity, and emitting a redacted release report.

---

## 七、落地验收门禁与安全红线

1. **五端构建与测试真实全绿**：`flutter analyze`、`flutter test` 与后端兼容测试 `go test` 必须在真实节点上执行并通过，禁止跳过失败断言或使用空壳构建产物伪造通过状态。
2. **SHA256 与不可变 Tag 门禁**：全部五端产物（`dmg`/`pkg`/`zip`/`ipa`/`appimage`/`deb`/`rpm`/`apk`/`aab`/`exe`/`msix`）必须具备完整的 64 位 SHA256 摘要校验，且发布后抽检公开分发 URL 返回 HTTP `200`/`302` 并与台账摘要严格一致。
3. **发版报告自动脱敏与人工审批**：`dsh-release-agent-loop` 强制停在 `awaiting_human_approval`（`humanApproved: true`）后才允许执行写操作；发版报告严禁包含明文 Bearer Token、GitHub Token、Vault Token、签名证书密码或私钥内容。
