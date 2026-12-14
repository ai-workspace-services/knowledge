# products/solution — 产品解决方案

Open Platform 可复用解决方案与运行手册。网站「解决方案合集」页面由 portal 的 `open-platform.json` 驱动；**本目录是 knowledge 源清单与方案正文**。

## 合集版本

| 版本 | 说明 |
| --- | --- |
| [解决方案合集 v1.1](./解决方案合集-v1.1.md) | **当前推荐**：含可观测数据、FinOps/OpenCost 与既有 IaC 方案 |
| [解决方案合集 v1.0](./解决方案合集-v1.0.md) | 基线：仅 IaC 方案 + portal 四组登记 |

## 方案目录

| 目录 | 内容 |
| --- | --- |
| [open-platform/IAC](./open-platform/IAC/) | GCP OIDC Bootstrap、账号切换、XConnect+Vault 迁移 |
| [open-platform/observability](./open-platform/observability/) | 可观测数据、多云 FinOps 与 OpenCost |

约定：解决方案写落地路径；白皮书/规划写语义与目标；台账写某次只读快照。GitOps 已合并 ≠ 运行时已验收。
