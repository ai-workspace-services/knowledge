# 多云 FinOps 与 OpenCost 解决方案

> 文档类型：可落地方案（Solution）  
> 版本：v1.0  
> 日期：2026-12-14（Asia/Shanghai）  
> 状态：基于白皮书规划、台账 v1 与 GitOps 已合并声明整理；**规划 ≠ 已对账 / 已出数**  
> 关联规划：[多云 FinOps 与 OpenCost 部署白皮书规划](../../../../docs/reference/platform-delivery/observability/多云FinOps与OpenCost部署白皮书规划.md)  
> 关联台账：[多云 FinOps 统一资源与成本盘点台账（v1）](../../../../docs/reference/platform-delivery/observability/多云FinOps统一资源与成本盘点台账-v1.md)  
> 关联观测方案：[可观测数据解决方案](./可观测数据解决方案.md)

本方案说明如何在现有观测存算分离架构上，落地「资源台账 + 厂商账单 + Kubernetes 分摊 + 差异」四份可对账结果，以及当前 OpenCost 应部署在哪里、不能部署在哪里。

---

## 1. 目标结果

必须能独立出示并互相勾稽的四份结果：

1. **云资源台账**：厂商 + 账号 + 区域 + 实例维度（见台账 v1）
2. **厂商原始账单**：CUR / 发票 / Billing Export 等，带账期与币种
3. **Kubernetes 成本分摊**：OpenCost allocation（按集群/命名空间等）
4. **账单与分摊差异**：未分摊、未覆盖、重复计算风险

规则：无法读取的范围记「未覆盖」；只有成功查询后的空集才记「0 资源」。不编造单价与实付金额。

---

## 2. 当前部署事实（声明级，2026-12-13/14）

### 2.1 生产集群（`prod-k3s-v6-ulhost`）

| 项 | 事实 | 来源 |
| --- | --- | --- |
| 生产 OpenCost 工作负载 | **已停止**：API / MCP / Flagger / 短保留指标实例移出 Flux 库存；namespace 保留 | GitOps [#1154](https://github.com/ai-workspace-infra/gitops/pull/1154)；`services/prod-k3s-v6-ulhost/opencost/kustomization.yaml` 仅含 `namespace.yaml` |
| 生产观测采集 | OTel Collector + cAdvisor/kubelet 指标进入既有认证 OTLP 归档 | [#1155](https://github.com/ai-workspace-infra/gitops/pull/1155) |
| 结论 | **不要**再把生产集群写成 OpenCost API 已上线；恢复生产 OpenCost 需要新的显式放行 PR 与验收 |

### 2.2 Home-Lab / macOS OrbStack（`dev-k3s-v6`）

| 项 | 事实 | 来源 |
| --- | --- | --- |
| Flux 入口 | `environments/clusters/dev-k3s-v6` 拉取 `services/homelab/opencost`、`external-secrets`、`flagger`、`external-dns` | [#1156](https://github.com/ai-workspace-infra/gitops/pull/1156)、[#1159](https://github.com/ai-workspace-infra/gitops/pull/1159)、workloads.yaml |
| OpenCost | Helm chart `opencost` `2.5.36`；`defaultClusterId: prod-k3s-v6-ulhost`；UI + MCP 开启；查询 `victoria-metrics.opencost-homelab.svc:8428` | `services/homelab/opencost/opencost.yaml` |
| 指标隔离 | 关闭本地集群自刮混入；按 `k8s_cluster_name` 过滤生产集群指标 | [#1162](https://github.com/ai-workspace-infra/gitops/pull/1162) |
| 归档同步 | `archive-sync` CronJob + checkpoint / 锁 / 重试 | [#1160](https://github.com/ai-workspace-infra/gitops/pull/1160)、[#1162](https://github.com/ai-workspace-infra/gitops/pull/1162) |
| 入口 | `https://opencost.svc.plus`：Traefik IngressRoute + Vault TLS + UI/MCP 分离 BasicAuth；ExternalDNS（Cloudflare）自动发布 | [#1163](https://github.com/ai-workspace-infra/gitops/pull/1163)、[#1164](https://github.com/ai-workspace-infra/gitops/pull/1164) |
| ESO / Flagger | ESO 限额上调；Flagger Helm 重试与超时加固 | [#1161](https://github.com/ai-workspace-infra/gitops/pull/1161)、[#1160](https://github.com/ai-workspace-infra/gitops/pull/1160) |

> **声明 vs 验收**：以上均为 GitOps 已合并声明。本方案不声称 OrbStack 上 Pod Ready、DNS 已全球解析、BasicAuth 登录成功或 CloudCost 已返回非空账单——这些仍属运行时验收项。

### 2.3 账单与台账基线

摘自台账 v1（采集时间约 2026-12-13 21:16–21:19 Asia/Shanghai），**不新增数字**：

| 平台 | 运行中摘要 | 账单要点 |
| --- | --- | --- |
| AWS `950604983695` | 2 Lightsail running；1 EC2 stopped + 关联/孤立 EBS | CUR `opencost-cur` HEALTHY 但 `Executions: []`、Athena 0 行 |
| GCP（4/6 账号已认证） | 4 GCE + 4 磁盘 | 有 Billing Account；缺 BigQuery Billing Export 明细；2 台 GCE 跑在 AI Studio 项目 |
| Akamai/Linode | 0 计算资源 | 2026-12 发票 4.26 USD，Object Storage CLI 缺口待核 |
| UCloud ulhost | 1× `prod-k3s-v6` 节点（2 vCPU / 3.83 GiB / 78.58 GiB） | 手工发票台账；OpenCost 默认 USD 估算须标 `estimated` |
| Cloudflare / 阿里云 / SaaS | 未认证或未对账 | 见台账缺口表 |

Home-Lab OpenCost 声明中 `cloudCost.enabled: true`，但 AWS CUR 仍无首批数据：启用开关 ≠ 已对账出数。台账仍将「有实际账单行」作为 CloudCost 放行证据。

---

## 3. 推荐目标拓扑

```text
多云库存只读身份 ──► 台账 v1（持续重跑）
厂商账单只读身份 ──► CUR / Billing Export / 发票台账
生产/边缘指标 ──► obs-ingest ──► 香港归档 ──►（按需）Home-Lab VictoriaMetrics
                                              │
                                              ▼
                                    OpenCost（Home-Lab 声明）
                                      UI/API/MCP @ opencost.svc.plus
                                      allocation ← K8s 指标
                                      cloudCost  ← 账单源（有数据后才验收）
```

原则：

1. **单一成本计算后端**：当前以 Home-Lab OpenCost 为声明后端；生产侧保持停止，避免双后端。
2. **库存、账单、DNS、归档同步身份分离**：Vault 路径按 FinOps 规划与台账 §6.2 契约，不把 CF Token、CUR 角色与写入凭据混用。
3. **VPS 账单与其上 K8s 分摊不可简单相加**：对账时分列。

---

## 4. 落地阶段与放行证据

| 阶段 | 做什么 | 放行证据（缺一不可） |
| --- | --- | --- |
| A. 台账基线 | 周期性重跑只读盘点；补齐未登录 GCP/Cloudflare/阿里云 | 更新台账版本；区分 0 资源 / 权限不足 / 未认证 |
| B. 观测指标可读 | 确认生产集群 node/KSM/cAdvisor 等进入归档或短期查询 | 瞬时与区间查询样本；与 [#1155](https://github.com/ai-workspace-infra/gitops/pull/1155) 对齐 |
| C. Home-Lab OpenCost 运行时 | Flux 收敛 `homelab-opencost`；`opencost.svc.plus` TLS + BasicAuth | Pod Ready；授权可打开 UI；`/allocation` 与 `/mcp` 鉴权边界实测 |
| D. 账单 | AWS CUR 首批投递 >0 行；GCP Export；UCloud 手工发票 | Athena/控制台非空；CloudCost API 非空或明确跳过并记录 |
| E. 对账 | 同账期、同币种对比账单、分摊、未覆盖 | 差异表；禁止把 estimated 当实付 |

生产 OpenCost 若需重新启用：单独 PR，默认关闭 UI，MCP/CloudCost 分权，并在 Home-Lab 后端退役或只读切换方案写清后再放行。

---

## 5. Vault 与 GitOps 边界（无密钥）

沿用规划路径契约（示例）：

```text
kv/prod/platform/finops/aws/inventory-readonly
kv/prod/platform/finops/aws/cloudcost-readonly
kv/prod/platform/finops/gcp/billing-export
kv/prod/platform/finops/linode/readonly
kv/prod/platform/finops/manual-ledger/ucloud
```

入口相关（已在 Ingress 声明中引用，**此处不抄写任何 secret 值 / roleId**）：

- TLS：`CICD/domains/svc.plus`
- UI/MCP BasicAuth：`prod/services/opencost/homelab-auth`
- ExternalDNS：Cloudflare 只读/限定 Token 路径（`prod/serverless/cloudflare`）

GitOps 只提交 ExternalSecret 引用与非敏感 values。

---

## 6. 运维与排障入口

| 症状 | 先查 |
| --- | --- |
| OpenCost 无 allocation | Home-Lab VictoriaMetrics 是否有 `prod-k3s-v6-ulhost` 标签指标；archive-sync cursor/锁 |
| CloudCost 为空 | CUR Execution、Athena 行数、开关与账单身份 |
| `opencost.svc.plus` 不通 | ExternalDNS 记录、Traefik IngressRoute、Vault TLS/BasicAuth ExternalSecret |
| ESO/Flagger 卡住 | [#1161](https://github.com/ai-workspace-infra/gitops/pull/1161) 限额与 [#1160](https://github.com/ai-workspace-infra/gitops/pull/1160) 重试是否收敛 |
| 台账与现场不一致 | 重跑只读采集；核对采集时间与账号登录态 |

Runbook 与主机侧细节继续落在 [ai-workspace-infra/docs](https://github.com/ai-workspace-infra/docs) 与 playbooks；本方案不复制密码或 Token。

---

## 7. 非目标

- 不在本文写入或回放任何 Access Key、Token、BasicAuth 密码、私钥。
- 不把 Home-Lab 声明自动等同为生产成本真相源已验收。
- 不清理 AWS 孤立卷 / 停机实例——仅台账风险提示，变更需单独授权。
- 不覆盖观测三信号写入实现细节（见可观测数据解决方案）。

---

## 8. 参考链接

- knowledge：[PR #466](https://github.com/ai-workspace-services/knowledge/pull/466)–[#469](https://github.com/ai-workspace-services/knowledge/pull/469)
- gitops：[PR #1154](https://github.com/ai-workspace-infra/gitops/pull/1154)–[#1164](https://github.com/ai-workspace-infra/gitops/pull/1164)
- OpenCost 声明目录：`services/homelab/opencost`、`services/homelab/external-dns`、`environments/clusters/dev-k3s-v6`
- 观测白皮书与台账：见文首链接
