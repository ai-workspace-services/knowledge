# 多云 FinOps 与 OpenCost 部署白皮书规划

状态：v0.2，评审草案（2026-12-14 修订，Asia/Shanghai）
范围：prod-k3s-v6-ulhost、香港观测归档、Mac Home-Lab（dev-k3s-v6 / OrbStack）、多云 VPS 与 SaaS 账单。
说明：本文是**规划**。已合并的 GitOps 声明单独标注；未经验收的运行态不得写成已上线。

## 1. 目标

建立四份可对账的结果：云资源台账、厂商原始账单、Kubernetes 成本分摊、账单与分摊差异。每份结果保留来源、采集时间、账号范围和币种。无法读取的账号或区域标记为未覆盖；只有成功查询后返回空列表才记为零。

## 2. 部署架构

```mermaid
flowchart LR
  C[生产集群和节点采集] --> I[香港 obs-ingest]
  I --> S[监控对象存储]
  S --> A[obs-archive 或授权对象回读]
  V[生产 VictoriaMetrics 短期查询] --> O[生产 OpenCost API/MCP]
  A --> H[Home-Lab 按需隔离回放]
  V -->|私网 Prometheus 查询| O[prod-k3s-v6 OpenCost API / MCP]
  B[厂商账单数据源] -->|独立读取权限| O
  U[Mac OpenCost UI] -->|私网 API| O
```

- 香港 Data Gateway 承担 7×24 接入。保留当前归档链路进行验收，原生 S3 直写单独灰度。直写验收覆盖对象格式兼容、存储成功后应答、采集端持久队列、重试重复和回退。
- **当前声明**：生产 OpenCost 工作负载已停止（[#1154](https://github.com/ai-workspace-infra/gitops/pull/1154)）；Home-Lab（dev-k3s-v6）承载 OpenCost UI/API/MCP 与同命名空间 VictoriaMetrics，入口 `opencost.svc.plus`（[#1156](https://github.com/ai-workspace-infra/gitops/pull/1156)–[#1164](https://github.com/ai-workspace-infra/gitops/pull/1164)）。避免同时存在两个成本计算后端。
- 若未来恢复生产 OpenCost：单独 PR，默认关 UI，MCP/CloudCost 分权，并写清与 Home-Lab 后端的切换/退役。指标侧继续复用节点与集群状态采集及 cAdvisor 归档（[#1155](https://github.com/ai-workspace-infra/gitops/pull/1155)）；香港持续归档供历史回放。
- 厂商账单使用独立的写入流程和存储权限。OpenCost 只从已验收的账单数据源读取。CloudCost 开关、API 非空和金额对账分别验收。
- API/MCP 通过私网或受控入口提供。Mac UI 使用 API 身份。MCP 单独验证授权边界与实际工具权限。

## 3. Vault、台账和权限

```text
kv/<env>/platform/finops/cloud/<provider>/<account-id>/inventory-readonly
kv/<env>/platform/finops/cloud/<provider>/<billing-scope-id>/billing-readonly
kv/<env>/platform/finops/vps/<provider>/<account-id>/inventory-readonly
kv/<env>/platform/finops/saas/<provider>/<org-id>/usage-readonly
```

优先使用短期角色。KV 记录角色或连接引用，只有厂商需要静态 Token 时才存实际凭据。每条记录登记 owner、消费者、权限范围、轮换和撤销方式。账号邮箱放在受控台账，路径使用稳定账号标识。GitOps 只声明引用，生产 OpenCost 仅获授自己所需账单路径；库存、归档回读和 DNS 管理各用独立身份。

台账以厂商 + 账号 + 区域 + 实例 ID 去重，记录实例名、规格、状态、环境、负责人、成本中心、数据来源和采集时间。库存范围包括 AWS EC2/Lightsail、GCP Compute Engine、Akamai/Linode、UCloud/ULightHost，以及已确认由其他厂商承载的节点。DNS、Cloudflare、AI Studio 等费用另记服务用量。已有证据确认 4 台 GCP XConnect VM 正在运行，这个数字仅代表已覆盖范围。

对账先统一账期、币种、折扣、税费和抵扣口径。账单实际费用、未分摊费用、自建节点配置单价和 Kubernetes 分摊分别保留。按集群、命名空间和成本中心对账，避免把 VPS 账单与该 VPS 上的 Kubernetes 分摊重复相加。

## 4. 实施与放行

| 阶段 | 交付物 | 放行证据 |
| --- | --- | --- |
| 1. 身份与库存 | AWS 只读会话、生产 Flux 根路径、首版资源台账 | 核对 AWS 主体，记录 EC2/Lightsail 每区域结果；从生产获取 Flux 根路径、来源和已应用版本 |
| 2. 归档与查询 | 香港归档回读、Mac OrbStack 停机补导入、采集链路报告 | 对真实归档校验长度和 SHA-256；恢复后按原时间戳查到停机窗口样本；采集端确认认证写入和队列状态 |
| 3. 生产 OpenCost | 独立 HelmRelease、Mac UI 配置、回退提交 | GitOps 合并与 Flux 实际收敛；从生产查询 node-exporter、KSM、cAdvisor 瞬时和区间数据；分摊 API 出数、MCP 权限和 Mac UI 连通 |
| 4. 扩展 FinOps | 独立账单接入、首份账期对账、补全账号覆盖 | CloudCost 有实际账单记录；按同账期和币种与厂商对账；列出未分摊和未覆盖范围 |

观测归档回读与停机补导入（原第 2 阶段）仍是账单/分摊验收前提。**生产 OpenCost 当前保持停止**；成本分析先在 Home-Lab 声明栈上做运行时验收。若再启用生产 OpenCost，须单独提交、可独立回退，并与 Home-Lab 后端切换方案一并评审。写入域名迁移与 OpenCost 变更继续分开提交。

## 5. 已知现状与待确认项（2026-12-14）

### 5.1 已合并的 GitOps 声明（不等于运行时已验收）

| 项 | 状态 | 来源 |
| --- | --- | --- |
| 生产 OpenCost 工作负载 | **已停止**；opencost kustomization 仅保留 namespace | [gitops #1154](https://github.com/ai-workspace-infra/gitops/pull/1154) |
| 生产 cAdvisor 经现有 collector 归档 | 声明已合并 | [gitops #1155](https://github.com/ai-workspace-infra/gitops/pull/1155) |
| Home-Lab OpenCost（dev-k3s-v6） | HelmRelease / VictoriaMetrics / archive-sync / Vault ESO 声明已合并 | [gitops #1156](https://github.com/ai-workspace-infra/gitops/pull/1156)–[#1162](https://github.com/ai-workspace-infra/gitops/pull/1162) |
| `opencost.svc.plus` Ingress/TLS/BasicAuth | 声明已合并 | [gitops #1163](https://github.com/ai-workspace-infra/gitops/pull/1163) |
| ExternalDNS 自动发布 | 声明已合并 | [gitops #1164](https://github.com/ai-workspace-infra/gitops/pull/1164) |
| FinOps 台账 v1 | 已入库 knowledge | [knowledge #469](https://github.com/ai-workspace-services/knowledge/pull/469) |

### 5.2 仍待确认 / 待验收

- Home-Lab OpenCost：Pod Ready、`opencost.svc.plus` 鉴权登录、allocation/MCP 实际出数。
- AWS CUR 首批投递与 Athena 非空行；CloudCost 有真实账单记录前不得宣称对账完成（台账 v1：CUR `Executions: []`、Athena `0` 行）。
- 香港真实归档回读抽样（长度 + SHA-256）与停机补导入按原时间戳查询。
- 未登录平台：GCP `manbuzhe2008@gmail.com` / `manbuzhe2026@gmail.com`、Cloudflare、阿里云、SaaS 发票台账。
- 生产集群 operator kubeconfig / Flux 根路径以有效只读身份现场查询为准（历史证书过期问题仍可能存在）。
- 监控写入入口匿名 401 为预期；授权写入与查询端到端仍须单独回执。

### 5.3 规划与方案交叉链接

- 可落地方案（非白皮书原文拷贝）：[多云 FinOps 与 OpenCost 解决方案](../../../../products/solution/open-platform/observability/多云FinOps与OpenCost解决方案.md)
- 观测落地路径：[可观测数据解决方案](../../../../products/solution/open-platform/observability/可观测数据解决方案.md)
- 台账快照：[多云FinOps统一资源与成本盘点台账-v1](./多云FinOps统一资源与成本盘点台账-v1.md)
- 解决方案合集：[v1.1](../../../../products/solution/解决方案合集-v1.1.md)

## 6. 相关设计

- [可观测数据接入归档与存算分离白皮书](./可观测数据接入归档与存算分离白皮书.md)
