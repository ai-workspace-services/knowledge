---
title: 参考资料总索引与 PDF 合订编排 / Reference index and PDF compilation plan
description:多云白皮书、总体架构、容灾、四仓契约、共用规范、数据库安全操作、三档权限、CMDB、AI Workspace、10 大核心服务 OrbStack 验证与性能调优规范及验收归档来源索引。
slug: index
lang: zh
tags:
  - docs
  - reference
  - multi-cloud
  - pdf
---

# 参考资料总索引与 PDF 合订编排

本页是参考资料的可编辑索引，服务于多云平台工程白皮书、总体架构评审和后续 PDF 合订准备。条目按主题分组，优先链接到本仓库真实文件；跨仓库条目使用固定 `origin/main` SHA 的 GitHub 链接，便于复核来源版本。实施规划条目不代表功能或运行验收已完成。

GitHub 组织入口：[ai-workspace-infra](https://github.com/ai-workspace-infra)。

## PDF 合订编排规则

### 中文主册

中文白皮书与总体架构正文按以下顺序作为主册：

1. [多云平台工程技术白皮书（中文）](multi-cloud-platform-engineering-whitepaper.zh.md)
2. [多云 Hybrid / Selfhost / Serverless 编排架构规划](../../content/02-iac-devops/cloud-infrastructure-devsecops-baseline/10-multi-cloud-orchestrator-architecture.zh.md)
3. [多云身份 Bootstrap 与状态契约](../../content/02-iac-devops/cloud-infrastructure-devsecops-baseline/11-cloud-oidc-bootstrap-contract.zh.md)
4. [Cloud OIDC Bootstrap：操作 TLDR](../../content/04-infra-platform/public-cloud-iaas/cloud-oidc-bootstrap-tldr.zh.md)
5. [平台操作中心与 Daily Snapshot 发布验收架构](../design/platform-operations-daily-snapshot.zh.md)

以上五项是主册正文，不以索引条目或链接清单替代正文。英文白皮书是独立版本，不重复夹入中文主册：[Multi-Cloud Platform Engineering Technical White Paper (English)](multi-cloud-platform-engineering-whitepaper.en.md)。

### 附录来源

混合部署与容灾指南、四仓契约、共用工程规范和专题索引作为附录来源。附录应保留原文标题、语言和来源版本；如果导出工具只支持链接快照，必须先把源文件纳入同一导出输入，再生成 PDF，不能把本页的链接打印结果宣称为完整正文。

### 当前导出能力

本仓库当前提供 Markdown 源文件、文档目录和内容服务/Portal 的渲染链路；本次核查未发现专用的 Markdown-to-PDF 脚本、Make 目标或已登记的 PDF 导出命令。因此，完整 PDF 导出方式仍是**待补能力**：需要在确定的导出环境中登记工具、字体、Mermaid/代码块处理和合订顺序后再执行。本文只准备源文件顺序和版本记录，不声称 PDF 已生成或已有可直接运行的导出命令。

## 部署形态专题归档

- [Proxy Server 三种部署形态与控制面边界](proxy-server-deployment-profiles.zh.md) · [English](proxy-server-deployment-profiles.en.md)：GitOps PR #428 原文归档，固定来源 `4c965e657441140c65ae50cfaa52b2c2647571f1`；仅文档归档，不改变主册基线或代表生产验收。

## 来源版本记录

- **knowledge**：本地工作树 `feat/ai-gateway-home-lab-practical-doc`，基线 `6765f91b39a3911298c41eb694159ad449710611`；本页及部分来源文件存在未提交本地修改，导出前需固定提交或快照。
- **platform-ops-toolkit**：`origin/main@14560c07dd6e57131ce5c34ac9996ee3c73ab86b`。
- **gitops**：`origin/main@f95197ef8e8078748f0b8471f9fe9aabd47cc0b7`。
- **iac_modules**：`origin/main@50ae2e67811cf54acedd47450f96dd02991be6b3`。
- **playbooks**：`origin/main@bde23b1f96668b850e1bcfaac1064bf029e6191a`。
- **xworkspace-core-skills**：`origin/main@0ece30c9aca907323b6bfbdf7d9995afe75d7916`。

## 技术调研白皮书

- [轻量全栈系统的特性环境、全链路泳道与渐进发布](feature-environments-traffic-lanes-k3s-whitepaper.zh.md)：环境边界 × 版本泳道 × 发布策略，涵盖成本、集群数量和 V5 Selfhost 演进；状态为研究建议。

## 一、白皮书与总体架构

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 1 | 多云平台工程技术白皮书 | zh | knowledge working tree | [docs/reference/multi-cloud-platform-engineering-whitepaper.zh.md](multi-cloud-platform-engineering-whitepaper.zh.md) |
| 2 | Multi-Cloud Platform Engineering Technical White Paper | en | knowledge working tree | [docs/reference/multi-cloud-platform-engineering-whitepaper.en.md](multi-cloud-platform-engineering-whitepaper.en.md) |
| 3 | 多云 Hybrid / Selfhost / Serverless 编排架构规划 | zh | knowledge working tree | [content/.../10-multi-cloud-orchestrator-architecture.zh.md](../../content/02-iac-devops/cloud-infrastructure-devsecops-baseline/10-multi-cloud-orchestrator-architecture.zh.md) |
| 4 | 多云身份 Bootstrap 与状态契约 | zh | knowledge working tree | [content/.../11-cloud-oidc-bootstrap-contract.zh.md](../../content/02-iac-devops/cloud-infrastructure-devsecops-baseline/11-cloud-oidc-bootstrap-contract.zh.md) |
| 5 | Cloud OIDC Bootstrap：操作 TLDR | zh | knowledge working tree | [content/.../cloud-oidc-bootstrap-tldr.zh.md](../../content/04-infra-platform/public-cloud-iaas/cloud-oidc-bootstrap-tldr.zh.md) |
| 6 | 平台操作中心与 Daily Snapshot 发布验收架构 | zh | knowledge working tree | [docs/design/platform-operations-daily-snapshot.zh.md](../design/platform-operations-daily-snapshot.zh.md) |

## 二、混合部署、容灾与运行时

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 7 | VPS + Serverless 混合部署极简成本架构规划与工程落地指南（含 7 章） | zh | knowledge working tree | [docs/zh/hybrid-serverless-architecture-vault-pipeline-plan/README.md](../zh/hybrid-serverless-architecture-vault-pipeline-plan/README.md) |
| 8 | 控制面混合云弹性容灾与零成本流量调度架构实践 | zh | knowledge working tree | [docs/zh/hybrid-serverless-architecture-and-zero-cost-failover.md](../zh/hybrid-serverless-architecture-and-zero-cost-failover.md) |
| 9 | 全栈三层立体容灾矩阵架构设计与工程落地 | zh | knowledge working tree | [docs/zh/full-stack-three-tier-fallback-matrix.md](../zh/full-stack-three-tier-fallback-matrix.md) |
| 10 | UAT Serverless 运行时拓扑、路由契约与全链路验证指南 | zh | knowledge working tree | [docs/zh/serverless-uat-runtime-topology-and-verification.md](../zh/serverless-uat-runtime-topology-and-verification.md) |
| 11 | Console Frontend Router 与 Edge Gateway 目标架构及实施计划 | zh | knowledge working tree | [docs/zh/frontend-edge-routing-target-architecture.md](../zh/frontend-edge-routing-target-architecture.md) |

## 三、四仓契约

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 12 | Multi-cloud account contract | en | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/05-cloud-infrastructure-and-iac/multi-cloud-account-contract.md](platform-ops-toolkit/05-cloud-infrastructure-and-iac/multi-cloud-account-contract.md) |
| 13 | 统一多云 IaC State 契约 | zh | iac_modules `origin/main@50ae2e67` | [iac_modules/docs/howto/unified-iac-state-contract.md](https://github.com/ai-workspace-infra/iac_modules/blob/50ae2e67811cf54acedd47450f96dd02991be6b3/docs/howto/unified-iac-state-contract.md) |
| 14 | 多云多环境交付与发布规范 | zh | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/01-architecture-and-standards/standards/multi-environment-delivery-and-release-standard.md](platform-ops-toolkit/01-architecture-and-standards/standards/multi-environment-delivery-and-release-standard.md) |
| 15 | 环境数据操作：统一控制面与执行归属 | zh | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/03-data-operations-and-migration/environment-data-operations.md](platform-ops-toolkit/03-data-operations-and-migration/environment-data-operations.md) |
| 16 | 独立 UAT / PROD 升级流水线 | zh | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/03-data-operations-and-migration/environment-upgrade.md](platform-ops-toolkit/03-data-operations-and-migration/environment-upgrade.md) |
| 17 | 执行职责迁移交接快照（2026-10-05） | zh | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/07-agent-and-execution-ownership/2026-10-05-ownership-migration-handoff.md](platform-ops-toolkit/07-agent-and-execution-ownership/2026-10-05-ownership-migration-handoff.md) |
| 18 | Cloud-Neutral Toolkit GitOps | en | gitops `origin/main@f95197ef` | [gitops/README.md](https://github.com/ai-workspace-infra/gitops/blob/f95197ef8e8078748f0b8471f9fe9aabd47cc0b7/README.md) |
| 19 | scripts/pipeline | en | iac_modules `origin/main@50ae2e67` | [iac_modules/scripts/pipeline/README.md](https://github.com/ai-workspace-infra/iac_modules/blob/50ae2e67811cf54acedd47450f96dd02991be6b3/scripts/pipeline/README.md) |
| 20 | scripts/pipeline | en | playbooks `origin/main@bde23b1f` | [playbooks/scripts/pipeline/README.md](https://github.com/ai-workspace-infra/playbooks/blob/bde23b1f96668b850e1bcfaac1064bf029e6191a/scripts/pipeline/README.md) |
| 21 | Vault authorization declarations | en | platform-ops-toolkit `origin/main@14560c07` | [platform-ops-toolkit/scripts/vault/README.md](https://github.com/ai-workspace-infra/platform-ops-toolkit/blob/14560c07dd6e57131ce5c34ac9996ee3c73ab86b/scripts/vault/README.md) |
| 22 | Vault KV v2 contract | en | gitops `origin/main@f95197ef` | [gitops/docs/vault-kv-paths.md](https://github.com/ai-workspace-infra/gitops/blob/f95197ef8e8078748f0b8471f9fe9aabd47cc0b7/docs/vault-kv-paths.md) |

## 四、共用工程规范

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 23 | Project Development Standard | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/project-development-standard/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/project-development-standard/SKILL.md) |
| 24 | Multi-Environment Delivery and Release Standard | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/multi-environment-delivery-and-release/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/multi-environment-delivery-and-release/SKILL.md) |
| 25 | Infrastructure-as-Code (IAC) 规范指南 | zh/en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/infrastructure-as-code-spec/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/infrastructure-as-code-spec/SKILL.md) |
| 26 | Config-as-Code (Playbooks) Specification | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/config-as-code-spec/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/config-as-code-spec/SKILL.md) |
| 27 | Execution ownership migration | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/execution-ownership-migration/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/execution-ownership-migration/SKILL.md) |
| 28 | GitOps Canonical Resource Delivery | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/gitops-canonical-resource-delivery/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/gitops-canonical-resource-delivery/SKILL.md) |
| 29 | CI/CD Workflow Specification | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/ci-cd-workflow-spec/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/ci-cd-workflow-spec/SKILL.md) |
| 30 | Zero-Trust Overlay Delivery Standard | en | xworkspace-core-skills `origin/main@0ece30c9` | [skills/engineering-standards/zero-trust-overlay-delivery/SKILL.md](https://github.com/ai-workspace-lab/xworkspace-core-skills/blob/0ece30c9aca907323b6bfbdf7d9995afe75d7916/skills/engineering-standards/zero-trust-overlay-delivery/SKILL.md) |

## 五、专题索引

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 31 | 撕破云厂高墙：把割裂的异构云拧成一股绳 | zh | knowledge working tree | [why-i-built-multi-cloud-iac-mesh-cn.md](../../why-i-built-multi-cloud-iac-mesh-cn.md) |
| 32 | Global Mesh 产品介绍与云中立现代架构深度白皮书 | zh | knowledge working tree | [docs/zh/products-global-mesh.md](../zh/products-global-mesh.md) |
| 33 | cloud-infrastructure-devsecops-baseline 目录 | mixed | knowledge working tree | [content/02-iac-devops/cloud-infrastructure-devsecops-baseline/](../../content/02-iac-devops/cloud-infrastructure-devsecops-baseline/) |
| 34 | 02-iac-devops 目录 | mixed | knowledge working tree | [content/02-iac-devops/](../../content/02-iac-devops/) |

## 六、数据库与安全操作

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 35 | Supabase 操作参考：专用只读角色、RLS 与受控连接 | zh | knowledge working tree | [docs/reference/supabase-operations.zh.md](supabase-operations.zh.md) |
| 36 | Supabase Operations Reference: Dedicated Read-only Role, RLS, and Controlled Connections | en | knowledge working tree | [docs/reference/supabase-operations.en.md](supabase-operations.en.md) |
| 37 | Platform Ops Toolkit Daily Main Snapshot 实施规划 | zh | knowledge working tree | [docs/reference/platform-ops-toolkit-daily-main-snapshot-plan.zh.md](platform-ops-toolkit-daily-main-snapshot-plan.zh.md) |
| 38 | 多云与 Serverless 动态 CMDB：独立 PostgreSQL 与 Grafana 落地规划 | zh | knowledge working tree · implementation-plan | [docs/reference/multi-cloud-cmdb-postgresql-grafana-plan.zh.md](multi-cloud-cmdb-postgresql-grafana-plan.zh.md) |
| 39 | 多云资源三档权限、IAM 与 Vault 安全集成及 Shared CMDB 技术规范白皮书 | zh | knowledge working tree · v1.2 · 云账号/OS/自建服务三层权限补充 · proposed-not-applied | [docs/reference/multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md](multi-cloud-iam-vault-cmdb-security-whitepaper.zh.md) |

## 七、AI Workspace、执行器与记忆

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 40 | AI Workspace、XWorkmate 多执行器与三级记忆技术白皮书规划（含独立 macOS / Home-Lab Workspace profiles） | zh | knowledge working tree · review-draft · proposed-not-applied | [docs/reference/ai-workspace-agent-memory-whitepaper-plan.zh.md](ai-workspace-agent-memory-whitepaper-plan.zh.md) |
| 41 | AI Workspace 三套架构版本图与迁移验收索引 | zh | knowledge working tree · review-draft · A historical / B transition / C target-pending | [docs/reference/ai-workspace-agent-memory-variants.zh.md](ai-workspace-agent-memory-variants.zh.md) |
| 42 | QMD + PG + 云盘三级任务聚合与记忆系统落地规范 | zh | knowledge working tree · v1.0-release · approved | [docs/reference/qmd-pg-cloud-drive-three-tier-memory-spec.zh.md](qmd-pg-cloud-drive-three-tier-memory-spec.zh.md) |
| 43 | QMD 单体运行引擎、分布式异步同步与渐进演进架构规范 | zh | knowledge working tree · v1.2-release · approved | [docs/reference/qmd-monolithic-engine-distributed-async-sync-spec.zh.md](qmd-monolithic-engine-distributed-async-sync-spec.zh.md) |
| 51 | 开源自主 AI Bot、云桌面与三级记忆全栈自建技术白皮书 | zh | knowledge working tree · v1.0-release · approved | [docs/reference/ai-bot-desktop-qmd-selfhost-whitepaper.zh.md](ai-bot-desktop-qmd-selfhost-whitepaper.zh.md) |

## 八、性能调优与容量规划

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 43 | XWorkTech 性能调优技术白皮书与工程规范 | zh | knowledge working tree · v1.0 · review-draft · 未执行环境变更或运行验收 | [docs/reference/performance-optimization-whitepaper.zh.md](performance-optimization-whitepaper.zh.md) |
| 43 | jp-xconnect 内存与日志优化分析报告（2026-10-10） | zh | knowledge working tree · reported-results-pending-follow-up | [docs/performance-optimization/jp-xconnect-memory-log-optimization-20261010.zh.md](../performance-optimization/jp-xconnect-memory-log-optimization-20261010.zh.md) |
| 44 | JP XConnect 稳定性增量配置验证报告（2026-10-14） | zh | knowledge working tree · v0.1 · prod-partial-validated | [docs/reference/performance-optimization-jp-xconnect-stability-20261014.zh.md](performance-optimization-jp-xconnect-stability-20261014.zh.md) |
| 45 | XConnect Free 节点大文件上传实测与优化验收（2026-10-18） | zh | knowledge working tree · v1.1 · partial-acceptance · Linux 58/60 & MacOS 27/60 | [docs/performance-optimization/xconnect-free-proxy-upload-acceptance-20261018.zh.md](../performance-optimization/xconnect-free-proxy-upload-acceptance-20261018.zh.md) |

### XConnect Zero 控制面/数据面解耦与混合部署规划

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [XConnect Zero 控制面与数据面解耦、混合部署及控制台全链路规划](xconnect-zero-control-data-plane/README.md) | 目标架构、职责边界与导航索引 | 规划草案 |
| [目标架构、控制/数据面边界与 Agent Proxy 混合部署规范](xconnect-zero-control-data-plane/01-architecture-and-hybrid-deployment.md) | 混合部署（同代理引擎、不同域名入口、各自独立 Xray 后端）与统一认证选点 | 规划草案 |
| [全链路接口契约、数据模型与控制台对齐规范](xconnect-zero-control-data-plane/02-wire-contracts-and-apis.md) | 本地遥测/apply 契约、Edge Agent 上报、One login/enroll 与 Portal 对齐 | 规划草案 |
| [后续任务拆解与跨仓并行调度矩阵](xconnect-zero-control-data-plane/03-task-breakdown-and-roadmap.md) | 跨 5 仓 16 个可执行开发任务（Task A1–E2，含分支/文件/验收标准）与 Wave 1–3 并行调度矩阵 | 规划草案 |
| [边缘节点 8 个 Role 职责边界、归属矩阵与组合编排规划](xconnect-zero-control-data-plane/04-ansible-role-decomposition-and-orchestration.md) | 8 个 Ansible Role 的单一职责、资源归属、契约变量、Proxy / Gateway 流量账单标签、组合场景与迁移步骤 | 规划草案 |
| [设计白皮书：FluxGate 扩展设计，443 端口 SNI 分流与蜂群模式下的 REALITY 调度](xconnect-zero-control-data-plane/12-fluxgate-443-sni-split-swarm-reality-design-whitepaper.zh.md)（[PDF](xconnect-zero-control-data-plane/12-fluxgate-443-sni-split-swarm-reality-design-whitepaper.zh.pdf)） | 主力 REALITY 与 HTTPS/XHTTP 备选线路共用 443，蜂群模式下 REALITY 本机优先、最多 1 跳溢出；只扩展 FluxGate；附 2026-12-12 后续进展 | 设计草案（Proposed） |
| [XConnect 发布证书与 Vault 管理白皮书](xconnect-zero-control-data-plane/13-xconnect-release-signing-vault-whitepaper.zh.md) | Android、Apple、Windows、Linux 发布凭据目录、权限和轮换流程 | 运维参考 |

### 客户端多区域下载与双镜像分发规划（2026-11-23）

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [客户端多区域下载与双镜像分发规划索引](client-distribution/README.md) | 锁定决策摘要、目录导航与跨仓职责归属 | 规划草案 |
| [XConnect 下载页微调、双镜像分发与 Vault/GitOps 对接规划](client-distribution/01-xconnect-download-page-and-dual-mirror-plan.md) | `console.svc.plus/download?product=xconnect` UX 与数据层优化、`cn-dl.svc.plus`（OSS）与 `dl.svc.plus`（R2）同构契约、Vault KV v2 / GitOps 模板及 Phase 1–3 任务单 | 规划草案 |

### XConnect 用户向导与排障指南

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [XConnect 用户向导与排障指南](xconnect-guides/README.md) | DNS 缓存清理与 CN 环境海外软件安装指南，含 Windows / macOS / Linux / LoongArch（预留）/ iOS / Android | 运维参考 |

### XWorkmate（开箱即用的 DeepSeek Harness 发行版）工程参考（2026-12-01）

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [XWorkmate DSH 发行版架构总览与文档索引](xworkmate-dsh-distro/README.md) | 发行版定位、零上游内核补丁原则、总体架构拓扑与跨仓库索引 | 已验证基线 |
| [Flutter 薄壳、嵌入式运行时与启动器架构](xworkmate-dsh-distro/01-architecture-and-thin-shell.md) | Clean-Cut 薄壳边界、`DshRuntimeSupervisor`、`host.mjs` 用户插件持久化与 `NativeBridge` 安全契约 | 已验证基线 |
| [插件分层治理、17 项内置精选扩展与 GitHub 镜像矩阵](xworkmate-dsh-distro/02-plugin-ecosystem-and-mirror-matrix.md) | 5 一等插件 + 17 内置扩展 + 独立可选插件 `dsh-workbench-analytics`、`ai-workspace-lab` 镜像矩阵与 `tsdown` 契约 | 已验证基线 |
| [品牌视觉、插槽体系与 UI/交互设计规范](xworkmate-dsh-distro/03-ui-ux-brand-and-slot-architecture.md) | Worky-Bot 品牌替换、DSH 0.2.2-rc.5 插槽映射、首页去重、`插件市场` 合并与 `dsh-better-sidebar` 规范 | 设计与实测总结 |
| [统一认证、安全红线与三大独立远端服务契约](xworkmate-dsh-distro/04-auth-security-and-remote-services.md) | `accounts.svc.plus` 登录/MFA/Sync、Fail-Closed 安全规则、`bridge`/`ai-desktop`/`mausbot` 独立部署与 `dsh-dbot-mausbot` 契约 | 基线与服务契约 |
| [构建打包、自动化验收与排障实战手册](xworkmate-dsh-distro/05-build-verification-and-troubleshooting.md) | 全链路门禁命令、实机联调 8 类工程避坑实录与独立可选插件安装验证流程 | 实测验证 |

### XWorkmate 可组合 SRE / OPS / Alert / CodeAgent 闭环插件规划（2026-12-02）

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [XWorkmate 可组合 SRE 闭环插件规划总览](xworkmate-sre-agent-loop/README.md) | 观测驱动 4-Bot 闭环定位、全插件化非内置原则、事实标准对齐、Vault 凭据托管与拓扑总览 | 规划草案 |
| [可组合插件化架构与解耦扩展规范](xworkmate-sre-agent-loop/01-composable-plugin-architecture.md) | 5 个独立可选插件矩阵（`builtIn: false`）、A–E 自由组合场景、Cordis 4.1 `ctx.inject` 可选发现与 `tsdown` 打包契约 | 规划草案 |
| [4-Bot 角色契约、AgentTeams 编排与全链路闭环](xworkmate-sre-agent-loop/02-bot-roles-agent-teams-and-closed-loop.md) | SRE 领航员 / OPS / Alert / CodeAgent 权限隔离、AgentTeams `profiles`/`toolPolicies`、工作台 5 列看板、Git Forge 与 `dsh-schedule` 闭环 | 规划草案 |
| [事实标准对齐、Owl CLI 复用与 ACP 本地 Code Agent 桥接](xworkmate-sre-agent-loop/03-owl-cli-acp-bridge-and-open-standards.md) | MCP / ACP / OTLP / Alertmanager v4 / `SKILL.md` 对齐、观测云 Owl CLI + `owl-diagnostics` 复用规程与 Gemini/Codex ACP 桥接 | 规划草案 |
| [Vault KV v2 凭据治理、安全红线与分阶段落地路线图](xworkmate-sre-agent-loop/04-vault-kv-credentials-security-and-roadmap.md) | Vault Server `kv/<scope>/svc.plus/...` 路径合同、按角色最小只读 Policy、凭据清洗与 Step 0 + Phase 1–4 路线图 | 规划草案 |

### 多 Agent 跨语言协同网络与 A2A 服务网格规划（2026-12-16）

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [XWorkmate 多 Agent 跨语言协同网络与标准 A2A 服务网格架构规划总览](xworkmate-a2a-agent-mesh/README.md) | ADR-001 两层解耦选型（`DSH + QMD` 交互层 + `A2A + 双语言 MCP Bridge` 服务网）、6 维对比矩阵（含 `obsyAgentTeams` 处置边界）、总体架构与原则 | 规划草案 |
| [本地现状核验摘要与技术选型决策依据](xworkmate-a2a-agent-mesh/00-local-baseline-audit-and-selection.md) | `obsyAgentTeams` / `dsh` / `qmd` / `Fluxgate` / `task-session-orchestrator` 只读核验基线与 Why Not Obsy / Why DSH + A2A 决策推导 | 已核验基线 & 规划 |
| [A2A 协议契约、双语言 MCP Bridge 与 QMD 协作时序规范](xworkmate-a2a-agent-mesh/01-protocol-contracts-and-dual-mcp-bridge.md) | A2A v1.0/v0.3 `agent-card.json`、任务状态机与 `input-required` 审批载荷、Go/TS 双语言 Bridge、6 个标准 `a2a_*` 工具契约及 QMD 时序 | 规划草案 |
| [DSH 插件集成、社区 A2A 方案评估与 DSH Headless Worker 设计](xworkmate-a2a-agent-mesh/02-dsh-plugin-integration-and-headless-worker.md) | DSH 插件边界、`dsh-connectors` 与社区 A2A/ACP 插件评估、Path A/B 接入路径与 `DSH Headless Worker` 安全红线 | 规划草案 |
| [`task-session-orchestrator` A2A 协议演进与 Go SRE 常驻 Agent 设计](xworkmate-a2a-agent-mesh/03-task-session-orchestrator-a2a-evolution.md) | 双形态 Orchestrator 增量 DDL 与 `fencing_token` 防脑裂调度、Form B/A 分流边界及 `go-sre-observer` 只读常驻 Agent 设计 | 规划草案 |
| [Fluxgate 边缘网关、零信任安全模型与分阶段落地路线图](xworkmate-a2a-agent-mesh/04-fluxgate-zero-trust-security-and-roadmap.md) | Fluxgate 零缓冲 SSE 与 `hybrid_proxy` 网关配置、`accounts.svc.plus` JWKS 鉴权、Vault KV v2 路径、OTel 观测与 Step 0–Phase 2 验收门槛 | 规划草案 |

### 全链路网络性能与双链路可观测性专题（2026-10-23）

| 文档 | 用途 | 状态 |
| --- | --- | --- |
| [客户端与代理节点深化实施规划](dual-link-client-edge-observability-implementation-plan.zh.md) | 工具选型、采集契约、任务与验收 | 规划，未部署 |
| [双链路实施与交付交接手册](dual-link-observability-handoff-handbook-20261023.md) | 交付基准、历史回执、PR 进展及校正 | 历史证据与规划分开记录 |
| [全链路网络性能分析白皮书](network-full-path-performance-whitepaper.zh.md) | TCP/TLS、双端重传、吞吐与 L4/L7 方法 | 诊断参考 |
| [JP 双入口诊断实测记录](network-performance-jp-comparison-20261023.zh.md) | TUN、DNS、TLS 与 mtr 数据及根因边界 | 有限样本，根因未确认 |

## 九、平台工程单机验证与本地基座

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 46 | 11 大核心服务类别 macOS OrbStack 单机部署与健康验收矩阵 | zh | knowledge working tree · v1.1-release · approved | [docs/reference/platform-core-services-orbstack-acceptance-matrix.zh.md](platform-core-services-orbstack-acceptance-matrix.zh.md) |

## 十、可观测性、CMDB 与基础设施 MCP 网关

| # | 标题 | 语言 | 来源版本 | 文件或入口 |
| ---: | --- | --- | --- | --- |
| 47 | Infrastructure-MCP-Server 部署、集中式可观测性、CMDB 与 QMD 记忆系统交付全景技术规范 | zh | knowledge working tree · v1.0-release · approved | [docs/reference/infrastructure-mcp-observability-cmdb-qmd-delivery-spec.zh.md](infrastructure-mcp-observability-cmdb-qmd-delivery-spec.zh.md) |
| 48 | Infrastructure-MCP-Server (mcp.svc.plus) 统一入口与多模态智能体接入实施方案 | zh | knowledge working tree · v1.0-release · approved | [docs/reference/infrastructure-mcp-server-unified-gateway-spec.zh.md](infrastructure-mcp-server-unified-gateway-spec.zh.md) |
| 49 | 全栈可观测性与 Agent 节点采集治理交接报告 (Hand-Off) | zh | knowledge working tree · v1.1-release · approved | [docs/reference/platform-delivery/observability/observability-agent-telemetry-handoff.md](platform-delivery/observability/observability-agent-telemetry-handoff.md) |
| 50 | Grafana 渐进式发布矩阵面板去 Mock 化与 Operations 控制台对齐技术白皮书 | zh | knowledge working tree · v1.0-release · approved | [docs/reference/platform-delivery/observability/grafana-progressive-release-panel-and-operations-alignment.md](platform-delivery/observability/grafana-progressive-release-panel-and-operations-alignment.md) |

## 使用与维护约束

- 本索引记录的是来源入口，不改变各仓库的架构结论、权限边界或部署授权。
- 导出前应重新核对固定 SHA、语言版本、图片/代码块/Mermaid 支持和章节顺序；未提交工作树不得直接作为已发布版本声明。
- 目录条目是导航，不等于已经把目录下所有文件纳入 PDF；若要合订完整附录，必须明确附录文件清单并将其加入导出输入。
- 不把不存在的文件、未验证的命令、凭据、内网地址或本机绝对路径写入公开索引。
- [开发环境工具清单](dev-environment-toolchain.zh.md)
- [Stripe 环境隔离规划](stripe-environments.zh.md)
- [Stripe 多主体混合架构与平迁指南（HK + US）](stripe-multi-entity-architecture.zh.md)
- [XConnect 项目文档归并索引（架构 / 规划 / 需求 / 故障复盘 / 运行手册）](xconnect-docs/README.md)
- [EXPORTER_NODE_ID 唯一性约束与重复标识引发账单乒乓循环处置](platform-delivery/observability/2026-11-23-exporter-node-id-uniqueness-and-billing-pingpong.md)
