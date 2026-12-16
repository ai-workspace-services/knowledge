# 多云 FinOps 统一资源与成本盘点台账（v1）

> [!NOTE]
> 本文档为第一版统一多云 FinOps 资源盘点与账单就绪基线报告，基于 2026-12-13 只读实时采集快照与观测指标生成。所有金额均以实测或明确标注的估算状态呈现，**不编造任何单价、到期日或订阅费用**。

---

## 1. 采集元数据与安全审计声明

### 1.1 采集时间与覆盖基线

| 采集对象 | 采集时间（UTC） | 采集时间（Asia/Shanghai） | 只读采集身份 / 数据来源 | 原始快照文件 |
| --- | --- | --- | --- | --- |
| **AWS** (`950604983695`) | `2026-12-13T13:17:20Z` | `2026-12-13 21:17:20 +08:00` | `arn:aws:sts::950604983695:assumed-role/finops-inventory-readonly/finops-v1-inventory`（18 个已启用 Region） | [aws_inventory.json](file:///Users/shenlan/.gemini/antigravity/brain/7f10796c-57ec-4ff0-974a-ffd9d837c1c7/scratch/aws_inventory.json) |
| **GCP**（4 个已认证账号） | `2026-12-13T13:16:11Z` | `2026-12-13 21:16:11 +08:00` | `gcloud` 只读会话：`astral3100@gmail.com`、`haitaopan@xworktech.com`、`haitaopanhq@gmail.com`、`manbuzhe2010@gmail.com` | [gcp_inventory.json](file:///Users/shenlan/.gemini/antigravity/brain/7f10796c-57ec-4ff0-974a-ffd9d837c1c7/scratch/gcp_inventory.json) |
| **Akamai / Linode** | `2026-12-13T13:17:10Z` | `2026-12-13 21:17:10 +08:00` | `linode-cli` 已认证会话（`haitaopanhq@gmail.com`） | [linode_inventory.json](file:///Users/shenlan/.gemini/antigravity/brain/7f10796c-57ec-4ff0-974a-ffd9d837c1c7/scratch/linode_inventory.json) |
| **UCloud** (`prod-k3s-v6`) | `2026-12-13T13:19:14Z` | `2026-12-13 21:19:14 +08:00` | VictoriaMetrics 只读指标查询（`kube_node_status_capacity{node="prod-k3s-v6"}`）+ 手工控制台/发票台账基线 | 实时只读查询（无落盘凭据） |

### 1.2 安全与合规声明

- **零变更声明**：本次采集与文档编制全过程严格遵循**只读原则**。未对任何云账号、计算实例、磁盘、公网 IP、IAM 策略、账单配置或 Kubernetes 集群执行停机、重启、删除、释放或配置修改操作。
- **零泄露与脱敏规则**：
  - 不包含任何 Access Key、Secret Key、API Token、OAuth Refresh Token、Session Token、密码、证书私钥或原始账单明细行（Line Item Dump）。
  - 所有 IPv4 地址严格脱敏为 `A.B.x.x` 格式，IPv6 地址仅保留前缀（本批次资源无公开暴露的 IPv6 地址）。
- **状态语义严格区分**：本台账严格区分以下五类结论，不混为一谈：
  1. `0 资源`：已通过有效只读 API 成功查询并确认目标资源集合为空。
  2. `API 未启用 (SERVICE_DISABLED)`：目标云服务 API 未启用，无法通过该接口确认归属或明细。
  3. `权限不足 (AccessDenied)`：只读身份缺少对应 Action 授权，存在核验盲区。
  4. `手工控制台/发票来源 (manual console/invoice source)`：供应商不支持自动化 API（如 UCloud `ulhost`），通过人工控制台/发票台账维护，不归类为自动化 CLI 缺口。
  5. `未认证`：本地尚未登录该账号或云平台，待后续交互授权后补录。

---

## 2. 多云总览汇总表

| 平台 | 认证状态 | 覆盖范围 | 运行中资源 | 停机 / 闲置资源 | 孤立资源 | 账单状态 | 主要缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **AWS** (`950604983695`) | 已认证（STS 只读角色） | 18 个已启用 Region（EC2 / EBS / EIP / Lightsail） | 2 Lightsail 实例 | 1 EC2 (`stopped`) + 1 挂载于停机实例的 EBS (`in-use`) | 1 EBS (`available`, 8 GiB `gp3`)；EIP 已验证为 `0 资源` | CUR 2.0 `opencost-cur` 状态 `HEALTHY`，但 `Executions: []`、Athena 返回 `0` 行；OpenCost CloudCost 保持 `false` | `lightsail:GetBundles` / `GetStaticIps` / `GetDisks` 返回 `AccessDeniedException`；CUR 首批投递未到达 |
| **GCP**（含 AI Studio） | 部分已认证（4 / 6 已知账号） | 4 账号 / 1 组织 / 7 项目（GCE / Disk / Static IP / Cloud Run / Cloud SQL / Billing） | 4 GCE 实例 + 4 已挂载磁盘 (`pd-balanced`, 10 GiB × 4) | 0 | 0（Static IP / Cloud Run / Cloud SQL 均已验证为 `0 资源`） | 3 账号共查见 4 个开放 Billing Account；`haitaopan@xworktech.com` 账单 API 为 `SERVICE_DISABLED`；尚未接入 BigQuery Billing Export 明细 | `manbuzhe2008@gmail.com`、`manbuzhe2026@gmail.com` 未登录；`gen-lang-client-0648439732`（AI Studio 项目）混用运行 2 台 GCE |
| **Akamai / Linode** | 已认证（`linode-cli`） | `haitaopanhq@gmail.com`（Linodes / Volumes / NodeBalancers / Domains / Invoices） | 0（已验证 `0 资源`） | 0 | 0（Linodes / Volumes / NodeBalancers / Domains 均为 `0 资源`） | 已获取近期 3 期汇总发票：`2026-10` 0.00 USD、`2026-11` 0.00 USD、`2026-12` 4.26 USD | `linode-cli object-storage buckets-list` 报错 `Action not found`（CLI 缺口，Object Storage 桶待核验） |
| **UCloud** (`ulhost`) | 手工控制台/发票来源（无自动化 API） | `prod-k3s-v6-ulhost` 集群单节点（VictoriaMetrics 容量观测 + 手工台账） | 1 K3s 宿主节点 (`prod-k3s-v6`: 2 vCPU / 3.83 GiB / 78.58 GiB) | 0 | 0 | 保留 OpenCost 默认 USD 估算值并持续标注 `estimated`；真实实付账单归属手工台账 | 非自动化 CLI 缺口；待从控制台/发票手工补录实例 ID、地域、到期日、计费周期与实付金额 |
| **Cloudflare** | 未认证 | 0（未采集） | 未知（未认证） | 未知（未认证） | 未知（未认证） | 未接入 | 需执行 `wrangler login` 或配置最小只读 API Token |
| **阿里云 (Alibaba Cloud)** | 未认证 | 0（未采集） | 未知（未认证） | 未知（未认证） | 未知（未认证） | 未接入 | 需配置 `aliyun` CLI 只读 RAM 凭据 |
| **SaaS 供应商** | 手工台账来源 | 0（尚未完成对账） | 待识别 | 待识别 | 待识别 | 待发票与银行/信用卡账单对账 | 需按发票/邮箱/SSO 盘点外部 SaaS 订阅 |

---

## 3. 统一资源清单（覆盖全部 15 项交接字段）

> [!TIP]
> 为保证 15 项交接字段完整且可读，下表按平台分节列出，每行严格包含全部 15 列：**平台、账号/项目、资源 ID、名称、地域、类型与规格、运行状态、脱敏地址、创建/到期时间、计费周期、费用及币种、标签、采集时间、证据来源、权限/信息缺口**。

### 3.1 AWS 资源清单（1 EC2 + 2 EBS + 2 Lightsail；其余 17 个 Region 及 18 Region EIP 均为 `0 资源`）

| 平台 | 账号/项目 | 资源 ID | 名称 | 地域 | 类型与规格 | 运行状态 | 脱敏地址 | 创建/到期时间 | 计费周期 | 费用及币种 | 标签 | 采集时间（UTC） | 证据来源 | 权限/信息缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AWS | `950604983695` | `i-0d975549c4003d0f1` | `tky-proxy.svc.plus` | `ap-northeast-1c` | EC2 / `t4g.micro` | `stopped` | 私网 `172.31.x.x`（无公网 IP） | 启动：`2026-11-12T00:33:06Z`；到期：N/A | 按需（待 CUR 核实） | 待 CUR 首批数据落地（当前 Athena 0 行） | `Name=tky-proxy.svc.plus` | `2026-12-13T13:17:20Z` | `aws ec2 describe-instances` (`aws_inventory.json`) | 缺实付账单行（CUR `Executions: []`）；实例处于停机状态 |
| AWS | `950604983695` | `vol-0d6e6e06b985544d6` | `（无 Name 标签）` | `ap-northeast-1c` | EBS / `gp3` 8 GiB | `in-use`（挂载于停机实例 `i-0d975549c4003d0f1`） | N/A | 创建：`2026-09-29T05:29:27Z`；到期：N/A | 按量（GB-月，待 CUR 核实） | 待 CUR 首批数据落地 | `无` | `2026-12-13T13:17:20Z` | `aws ec2 describe-volumes` (`aws_inventory.json`) | 缺实付账单行；挂载于已停机 EC2 仍可能持续计费；缺少标签 |
| AWS | `950604983695` | `vol-0292843beaa017898` | `（无 Name 标签）` | `ap-northeast-1a` | EBS / `gp3` 8 GiB | `available`（未挂载 / 孤立卷） | N/A | 创建：`2026-11-11T16:35:00Z`；到期：N/A | 按量（GB-月，待 CUR 核实） | 待 CUR 首批数据落地 | `无` | `2026-12-13T13:17:20Z` | `aws ec2 describe-volumes` (`aws_inventory.json`) | 缺实付账单行；孤立未挂载状态；缺少标签 |
| AWS | `950604983695` | `0300a55f-6168-4c5c-a9ca-64cdd50a7f75` | `jp-xconnect-01.svc.plus` | `ap-northeast-1a` | Lightsail / `micro_3_0`（Debian，非静态 IP） | `running` | 公网 `43.207.x.x` / 私网 `172.26.x.x` | 创建：`2026-11-22T14:47:09Z`（`+08:00` 为 `22:47:09`）；到期：N/A | Lightsail 套餐（待 `GetBundles`/CUR 核实） | 待 `GetBundles` / CUR 核实（不编造单价） | `无` | `2026-12-13T13:17:20Z` | `aws lightsail get-instances` (`aws_inventory.json`) | `lightsail:GetBundles` / `GetStaticIps` / `GetDisks` 返回 `AccessDeniedException`；缺少标签 |
| AWS | `950604983695` | `d6daf0bd-e953-4217-829c-e4aa22f0495b` | `jp-xconnect-02.svc.plus` | `ap-northeast-1a` | Lightsail / `small_3_0`（Debian，非静态 IP） | `running` | 公网 `3.113.x.x` / 私网 `172.26.x.x` | 创建：`2026-11-09T00:24:05Z`（`+08:00` 为 `08:24:05`）；到期：N/A | Lightsail 套餐（待 `GetBundles`/CUR 核实） | 待 `GetBundles` / CUR 核实（不编造单价） | `无` | `2026-12-13T13:17:20Z` | `aws lightsail get-instances` (`aws_inventory.json`) | `lightsail:GetBundles` / `GetStaticIps` / `GetDisks` 返回 `AccessDeniedException`；缺少标签 |

> 补充说明（AWS 零资源范围验证）：其余 17 个已启用 Region（`ap-east-1`, `ap-northeast-2`, `ap-northeast-3`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ca-central-1`, `eu-central-1`, `eu-north-1`, `eu-west-1`, `eu-west-2`, `eu-west-3`, `sa-east-1`, `us-east-1`, `us-east-2`, `us-west-1`, `us-west-2`）的 EC2、EBS、Lightsail Instances 以及全部 18 个 Region 的 EC2 EIP 均已验证为 `0 资源`。

---

### 3.2 GCP 资源清单（4 GCE + 4 Persistent Disks；Static IP / Cloud Run / Cloud SQL 均为 `0 资源`）

| 平台 | 账号/项目 | 资源 ID | 名称 | 地域 | 类型与规格 | 运行状态 | 脱敏地址 | 创建/到期时间 | 计费周期 | 费用及币种 | 标签 | 采集时间（UTC） | 证据来源 | 权限/信息缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GCP | `astral3100@gmail.com` / `project-16efb8c4-6313-4ec4-a2c` | `2319951546038304504` | `us-xconnect-01` | `us-west1-a` | GCE / `e2-custom-medium-1024` | `RUNNING` | 公网 `34.83.x.x` / 私网 `10.138.x.x` | 创建：`2026-12-07T09:44:58Z`（`-08:00` 为 `01:44:58`）；到期：N/A | 按量（结算账号 `015179-438F3F-D71E2A`） | 待 BigQuery Billing Export / 控制台账单核实 | `goog-ops-agent-policy=v2-template-1-7-0` | `2026-12-13T13:16:11Z` | `gcloud compute instances list` (`gcp_inventory.json`) | 缺实付账单导出金额；缺少业务成本归属标签（如 `service`/`env`） |
| GCP | `astral3100@gmail.com` / `project-16efb8c4-6313-4ec4-a2c` | `9187315020654228467` | `jp-xconnect-03` | `asia-northeast1-a` | GCE / `e2-custom-medium-1024` | `RUNNING` | 公网 `34.146.x.x` / 私网 `10.146.x.x` | 创建：`2026-12-09T08:11:10Z`（`-08:00` 为 `00:11:10`）；到期：N/A | 按量（结算账号 `015179-438F3F-D71E2A`） | 待 BigQuery Billing Export / 控制台账单核实 | `role=edge`, `service=xconnect` | `2026-12-13T13:16:11Z` | `gcloud compute instances list` (`gcp_inventory.json`) | 缺实付账单导出金额 |
| GCP | `astral3100@gmail.com` / `project-16efb8c4-6313-4ec4-a2c` | `3145255114264755960` | `us-xconnect-01` | `us-west1-a` | Persistent Disk / `pd-balanced` 10 GiB | `READY`（挂载于 `us-xconnect-01`） | N/A | 创建：`2026-12-07T09:44:58Z`；到期：N/A | 按量（GB-月） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute disks list` (`gcp_inventory.json`) | 缺实付账单导出金额；缺少标签 |
| GCP | `astral3100@gmail.com` / `project-16efb8c4-6313-4ec4-a2c` | `3465059843708335091` | `jp-xconnect-03` | `asia-northeast1-a` | Persistent Disk / `pd-balanced` 10 GiB | `READY`（挂载于 `jp-xconnect-03`） | N/A | 创建：`2026-12-09T08:11:10Z`；到期：N/A | 按量（GB-月） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute disks list` (`gcp_inventory.json`) | 缺实付账单导出金额；缺少标签 |
| GCP | `manbuzhe2010@gmail.com` / `gen-lang-client-0648439732` | `1247381032633943487` | `jp-xconnect-04` | `asia-northeast1-a` | GCE / `e2-custom-medium-1024` | `RUNNING` | 公网 `34.84.x.x` / 私网 `10.146.x.x` | 创建：`2026-12-09T16:01:21Z`（`-08:00` 为 `08:01:21`）；到期：N/A | 按量（结算账号 `01528B-E57FBB-CE441D`） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute instances list` (`gcp_inventory.json`) | 运行在 AI Studio 默认项目中（项目边界混用）；缺账单导出与标签 |
| GCP | `manbuzhe2010@gmail.com` / `gen-lang-client-0648439732` | `2967671831621047116` | `jp-xconnect-05` | `asia-northeast1-a` | GCE / `e2-custom-medium-1024` | `RUNNING` | 公网 `35.243.x.x` / 私网 `10.146.x.x` | 创建：`2026-12-09T10:29:57Z`（`-08:00` 为 `02:29:57`）；到期：N/A | 按量（结算账号 `01528B-E57FBB-CE441D`） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute instances list` (`gcp_inventory.json`) | 运行在 AI Studio 默认项目中（项目边界混用）；缺账单导出与标签 |
| GCP | `manbuzhe2010@gmail.com` / `gen-lang-client-0648439732` | `2722300350000580031` | `jp-xconnect-04` | `asia-northeast1-a` | Persistent Disk / `pd-balanced` 10 GiB | `READY`（挂载于 `jp-xconnect-04`） | N/A | 创建：`2026-12-09T16:01:21Z`；到期：N/A | 按量（GB-月） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute disks list` (`gcp_inventory.json`) | 缺实付账单导出金额；缺少标签 |
| GCP | `manbuzhe2010@gmail.com` / `gen-lang-client-0648439732` | `878889971261674316` | `jp-xconnect-05` | `asia-northeast1-a` | Persistent Disk / `pd-balanced` 10 GiB | `READY`（挂载于 `jp-xconnect-05`） | N/A | 创建：`2026-12-09T10:29:57Z`；到期：N/A | 按量（GB-月） | 待 BigQuery Billing Export / 控制台账单核实 | `无` | `2026-12-13T13:16:11Z` | `gcloud compute disks list` (`gcp_inventory.json`) | 缺实付账单导出金额；缺少标签 |

---

### 3.3 Akamai / Linode 资源与近期账单汇总（活跃资源 `0`）

| 平台 | 账号/项目 | 资源 ID | 名称 | 地域 | 类型与规格 | 运行状态 | 脱敏地址 | 创建/到期时间 | 计费周期 | 费用及币种 | 标签 | 采集时间（UTC） | 证据来源 | 权限/信息缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Akamai / Linode | `haitaopanhq@gmail.com` | `N/A（0 活跃资源）` | `Linodes / Volumes / NodeBalancers / Domains` | 全区 | 计算 / 块存储 / 负载均衡 / DNS 域名 | `0 资源`（已验证为空） | N/A | N/A | 月结发票（每月 1 日出账） | 近期发票总额：`2026-12-01` 4.26 USD（前两月 0.00 USD） | N/A | `2026-12-13T13:17:10Z` | `linode-cli` (`linode_inventory.json`) | `linode-cli object-storage buckets-list` 报错 `Action not found`（CLI 缺口，待核验 Object Storage 桶） |

**Linode 近期汇总发票（仅汇总口径，不含原始明细行）**：

| 发票编号 | 出账时间 | 标签 | 小计（USD） | 税费（USD） | 合计（USD） | 备注 |
| --- | --- | --- | --- | --- | --- | --- |
| `#32689405` | `2026-10-01T04:54:24` | `Invoice #32689405` | `0.00` | `0.00` | `0.00` | 零账单 |
| `#32883274` | `2026-11-01T04:49:58` | `Invoice #32883274` | `0.00` | `0.00` | `0.00` | 零账单 |
| `#33040753` | `2026-12-01T05:48:25` | `Invoice #33040753` | `4.26` | `0.00` | `4.26` | 当前活跃实例/卷/LB/域名为 0；建议核对 11 月历史用量及 Object Storage 是否仍有残留桶 |

---

### 3.4 UCloud 手工台账基线条目（`prod-k3s-v6`）

| 平台 | 账号/项目 | 资源 ID | 名称 | 地域 | 类型与规格 | 运行状态 | 脱敏地址 | 创建/到期时间 | 计费周期 | 费用及币种 | 标签 | 采集时间（UTC） | 证据来源 | 权限/信息缺口 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UCloud (`ulhost`) | `手工台账（待补录账号 ID）` / 集群 `prod-k3s-v6-ulhost` | `prod-k3s-v6`（K8s 节点名；UCloud 实例 ID 待手工补录） | `prod-k3s-v6` | `待手工控制台补录` | `ulhost` / K3s 单节点（VictoriaMetrics 实测容量：2 vCPU，3.83 GiB RAM [`4,116,353,024 B`]，78.58 GiB 临时存储 [`84,372,418,560 B`]，Pod 上限 110） | `RUNNING`（集群指标活跃） | `未采集（手工控制台台账）` | 创建/到期：`待手工控制台/发票补录` | `待手工控制台/发票补录` | **保留 OpenCost 默认 USD 估算值（标注 `estimated`）**；实付金额与币种待手工发票补录 | `deployment_environment=prod`, `k8s_cluster_name=prod-k3s-v6-ulhost` | `2026-12-13T13:19:14Z` | VictoriaMetrics `kube_node_status_capacity{node="prod-k3s-v6"}` + 手工台账基线 | **`manual console/invoice source`**（UCloud 不支持自动化 API，非自动化 CLI 缺口；待人工补录实例 ID、地域、到期日与实付金额） |

---

## 4. 停机资源、孤立磁盘与未绑定 IP 成本风险清单

> [!WARNING]
> 以下所有风险项仅基于只读盘点与拓扑关联识别。**任何清理、快照、释放或删除动作都必须先以账单证据（AWS CUR 2.0 首批数据或云控制台账单）二次确认，且在获得明确人工授权前严禁执行变更。**

| 风险等级 | 平台 | 资源 ID / 范围 | 名称 / 地域 | 当前状态 | 潜在成本与治理风险 | 建议核验与处置前提 |
| --- | --- | --- | --- | --- | --- | --- |
| **高（孤立存储）** | AWS (`950604983695`) | `vol-0292843beaa017898` | `（无 Name）` / `ap-northeast-1a` | `available`（8 GiB `gp3`，未挂载任何实例，创建于 `2026-11-11T16:35:00Z`） | 典型孤立 EBS 卷，无业务实例挂载但持续按容量产生存储费；缺少标签难以追溯归属 | 待 CUR 2.0 首批数据落地或控制台账单确认计费明细，并核实无需留存数据后，再经授权决定快照归档或删除 |
| **中（停机挂卷）** | AWS (`950604983695`) | `vol-0d6e6e06b985544d6` | `（无 Name）` / `ap-northeast-1c` | `in-use`（8 GiB `gp3`，创建于 `2026-09-29T05:29:27Z`，挂载于 `i-0d975549c4003d0f1`） | 尽管关联 EC2 已停机，挂载的 EBS 卷仍持续按 GB-月计费 | 与 `i-0d975549c4003d0f1` 联合评估业务是否下线；以账单证据确认后再经授权处置 |
| **中（长期停机）** | AWS (`950604983695`) | `i-0d975549c4003d0f1` | `tky-proxy.svc.plus` / `ap-northeast-1c` | `stopped`（`t4g.micro`，最近启动 `2026-11-12T00:33:06Z`） | 实例停机本身通常不产生 EC2 计算小时费，但持有 8 GiB `gp3` 卷持续计费，且长期停机易造成历史配置漂移 | 确认 `tky-proxy.svc.plus` 是否已被 Lightsail/GCP `jp-xconnect-*` 替代；未经授权不执行销毁 |
| **待核验（权限盲区）** | AWS (`950604983695`) | Lightsail Static IPs & Disks（14 个支持区域） | 全区 | `AccessDeniedException` | Lightsail 未挂载的静态 IP 会按小时计费，孤立 Lightsail 附加盘持续计费；当前只读角色无权查询，无法排除风险 | 为 `finops-inventory-readonly` 补充 `lightsail:GetStaticIps`、`lightsail:GetDisks` 后重跑只读扫描 |
| **待核验（CLI 缺口）** | Akamai / Linode | Object Storage Buckets | `haitaopanhq@gmail.com` | CLI 缺口（`Action not found`） | 2026-12-01 存在 `4.26 USD` 发票而计算/块存储/LB/域名均为 0，需排除残留 Object Storage 桶或历史月结费用 | 通过控制台或更新后的 CLI / API 只读查询确认 Object Storage 桶与 12 月账单来源 |
| **已验证清零** | AWS & GCP | AWS EC2 EIP（18 Region）；GCP Static Addresses（7 项目） | 全覆盖范围 | `0 资源` | 已通过只读 API 验证无未绑定 EC2 EIP 与 GCP 保留静态 IP | 随后续周期性盘点持续复核 |

---

## 5. GCP 与 AI Studio 组织、项目与账单归属独立核验表

> [!IMPORTANT]
> **关键治理发现**：`manbuzhe2010@gmail.com` 下的 **`gen-lang-client-0648439732`** 属于 Google AI Studio 自动生成的 `gen-lang-client-*` 项目（显示名 `Default Gemini Project`），但该项目同时启用了 `compute.googleapis.com` 并实际运行着 **2 台 GCE 实例（`jp-xconnect-04`、`jp-xconnect-05`）及 2 块 10 GiB `pd-balanced` 磁盘**。在后续成本分摊与项目治理中，不得简单按 `gen-lang-client-*` 前缀将其归类为纯 AI API 项目。

| GCP 账号 | 认证状态 | 组织（Organization） | 结算账号（Billing Account） | 项目 ID | 项目名称 | 项目归类 | 关键已启用 API | 活跃 IaaS 资源摘要 | 账单 / 权限核验结论 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `astral3100@gmail.com` | 已认证 | `organizations/556846462145` (`astral3100-org`, `ACTIVE`) | `billingAccounts/0185CE-B66A9E-DC3CB2` (`astral3100@gmail.com`, open) | `gen-lang-client-0794999650` | `Default Gemini Project` | **AI Studio 项目**（无组织父级） | `generativelanguage` | `0 资源`（无 GCE/Disk/IP/Run/SQL） | 账单已启用；纯 Gemini API 用途 |
| `astral3100@gmail.com` | 已认证 | `organizations/556846462145` (`astral3100-org`, `ACTIVE`) | `billingAccounts/015179-438F3F-D71E2A` (`我的结算账号`, open) | `project-16efb8c4-6313-4ec4-a2c` | `My First Project` | **GCP 基础设施项目**（隶属组织 `556846462145`） | `bigquery`, `compute`, `storage` | **2 GCE** (`us-xconnect-01`, `jp-xconnect-03`) + **2 Disks** (10 GiB × 2) | 账单已启用；核心边缘代理宿主项目之一 |
| `haitaopan@xworktech.com` | 已认证 | 无 | `SERVICE_DISABLED`（无法列出） | `cloudsvcdesign-410805` | `cloudsvcdesign` | **GCP 项目**（无组织父级） | `aiplatform`, `bigquery`, `generativelanguage`, `storage` | `0 资源`（无 GCE/Disk/IP/Run/SQL） | **`cloudbilling` API 返回 `SERVICE_DISABLED`**，账单归属无法通过 CLI 核验 |
| `haitaopan@xworktech.com` | 已认证 | 无 | `SERVICE_DISABLED`（无法列出） | `gen-lang-client-0704501405` | `Generative Language Client` | **AI Studio 项目**（无组织父级） | `generativelanguage` | `0 资源` | **`cloudbilling` API 返回 `SERVICE_DISABLED`**，账单归属无法通过 CLI 核验 |
| `haitaopanhq@gmail.com` | 已认证 | 无 | `billingAccounts/017E85-6BA479-C7F16F` (`我的结算账号`, open) | `gen-lang-client-0859439666` | `Gemini-` | **AI Studio 项目**（无组织父级） | `generativelanguage` | `0 资源` | 账单已启用；纯 Gemini API 用途 |
| `haitaopanhq@gmail.com` | 已认证 | 无 | `billingAccounts/017E85-6BA479-C7F16F` (`我的结算账号`, open) | `xworktech-prod` | `xworktech-prod` | **GCP 基础设施项目**（无组织父级） | `bigquery`, `storage` | `0 资源`（无 GCE/Disk/IP/Run/SQL；GCS/BQ 存量待账单核实） | 账单已启用；与 `gen-lang-client-0859439666` 共享同一结算账号 |
| `manbuzhe2010@gmail.com` | 已认证 | 无 | `billingAccounts/01528B-E57FBB-CE441D` (`My Billing Account`, open) | `gen-lang-client-0648439732` | `Default Gemini Project` | **AI Studio 项目（混用 GCE 基础设施）** | `compute`, `generativelanguage` | **2 GCE** (`jp-xconnect-04`, `jp-xconnect-05`) + **2 Disks** (10 GiB × 2) | 账单已启用；**AI Studio 项目承载基础设施 VM，需重点标注分摊边界** |
| `manbuzhe2008@gmail.com` | **未认证** | 未知 | 未知 | 待登录盘点 | 待登录盘点 | 待核验 | 待核验 | 待核验（非 0 资源） | 尚未在本地 `gcloud` 登录 |
| `manbuzhe2026@gmail.com` | **未认证** | 未知 | 未知 | 待登录盘点 | 待登录盘点 | 待核验 | 待核验 | 待核验（非 0 资源） | 尚未在本地 `gcloud` 登录 |

---

## 6. AWS CUR 2.0 / CloudCost 就绪状态与 Vault FinOps 路径规划

### 6.1 AWS CUR 2.0 与 OpenCost CloudCost 就绪核验

| 组件 / 检查项 | 标识 / 目标 | 当前状态 | 核验详情 |
| --- | --- | --- | --- |
| **AWS CUR 2.0 Export** | `opencost-cur` | `HEALTHY`（待首次投递） | 创建时间 `2026-12-13T11:25:45Z`（`19:25:45 Asia/Shanghai`）；当前 `Executions: []`（首个账单投递批次尚未生成） |
| **CUR S3 Bucket** | `opencost-cur-950604983695-us-east-1` | 就绪（无账单数据） | 当前仅存在 4-byte 投递校验测试对象，尚无 Parquet 账单文件 |
| **Glue Catalog 表** | `opencost.cur2` | `HEALTHY` | 已配置 Partition Projection（范围 `2026-01,NOW`），元数据 schema 正常 |
| **Athena 查询（盘点角色）** | `finops-inventory-readonly` | 链路通畅 / `0` 行 | 可正常执行只读 SQL 查询，因 S3 尚无 CUR 批次返回 `0` 行 |
| **Athena 查询（CloudCost 专用角色）** | `opencost-cloudcost-readonly` | 链路通畅 / 隔离通过 / `0` 行 | Athena 只读查询返回 `0` 行；最小权限隔离验证通过（`ec2:DescribeInstances` 显式拒绝测试通过） |
| **OpenCost CloudCost 开关** | `cloudCost.enabled` | **`false`（保持关闭）** | 按既定门禁，待 AWS CUR 2.0 首批数据落地且 Athena 返回 `> 0` 行后再切换启用；同时 `prod-k3s-v6`（UCloud）继续保留默认 USD 估算并标注 `estimated` |

### 6.2 Vault FinOps 路径规划（仅路径契约，零凭据值）

规划统一收敛在 Vault KV v2 路径 `kv/prod/platform/finops/...` 下，遵循**最小权限、独立只读角色、STS/OIDC 优先、审计隔离**原则：

```text
kv/prod/platform/finops/
├── aws/
│   ├── cloudcost-readonly      # OpenCost CloudCost 专用只读配置（角色 ARN、Athena workgroup/db/table、S3 桶坐标）
│   └── inventory-readonly      # 全区 FinOps 只读盘点元数据（角色 ARN、扫描 Region 列表）
├── gcp/
│   └── billing-export          # GCP BigQuery Billing Export 只读 SA 配置与 Billing Account / Project 映射
├── linode/
│   └── readonly                # Akamai/Linode 最小只读 PAT（account/linodes/volumes/object_storage:read_only）
├── cloudflare/
│   └── readonly                # Cloudflare 只读 API Token（Account Billing / Zones / Workers / R2 Read）
├── aliyun/
│   └── readonly                # 阿里云最小只读 RAM 凭据（ECS/OSS/BSS 只读）
├── manual-ledger/
│   └── ucloud                  # UCloud 手工台账索引与发票元信息（不含控制台密码）
└── saas/
    └── registry                # 外部 SaaS 订阅台账元数据与续费提醒配置
```

> 安全约束：严禁将根账号密钥、管理员 AK/SK 或云控制台登录密码写入上述路径；任何自动化流水线或 OpenCost 组件只能按需绑定对应子路径的最小只读 Vault Policy。

---

## 7. 未覆盖平台、权限缺口与下一步交互认证指引

| 优先级 | 平台 / 范围 | 缺口类型 | 具体缺口说明 | 下一步可执行指引（人工交互 / 最小授权） |
| --- | --- | --- | --- | --- |
| **P0** | **AWS CUR 2.0 / CloudCost** | 异步数据等待 | `opencost-cur` 创建于 `2026-12-13T11:25:45Z`，尚无首次投递批次（`Executions: []`） | 等待 AWS 首次投递完成（通常 8–24 小时）后，用 `opencost-cloudcost-readonly` 复核 Athena `opencost.cur2` 返回 `> 0` 行，再按审批开启 OpenCost CloudCost |
| **P1** | **AWS Lightsail** | 权限缺口 (`AccessDenied`) | `finops-inventory-readonly` 缺少 `lightsail:GetBundles`、`lightsail:GetStaticIps`、`lightsail:GetDisks` | 为 `finops-inventory-readonly` 仅追加上述 3 个只读 Action，重跑盘点以补齐套餐规格/参考单价，并确认是否存在未挂载静态 IP 或孤立附加盘 |
| **P1** | **GCP 缺失账号** | 未认证 | `manbuzhe2008@gmail.com` 与 `manbuzhe2026@gmail.com` 尚未在本地认证 | 执行 `gcloud auth login` 分别完成两账号只读登录，重新运行全账号盘点脚本纳入 v2 台账 |
| **P1** | **GCP `haitaopan@xworktech.com`** | `API 未启用 (SERVICE_DISABLED)` | `cloudbilling.googleapis.com` 未启用，导致无法通过 CLI 核验 `cloudsvcdesign-410805` 与 `gen-lang-client-0704501405` 的结算归属 | 在 GCP 控制台核验两项目结算绑定状态，或按需启用 `cloudbilling.googleapis.com` 后复查；同时规划对开放 Billing Accounts 开启 BigQuery Billing Export |
| **P1** | **UCloud (`prod-k3s-v6`)** | `manual console/invoice source` | UCloud 不支持自动化 API（非 CLI 缺口），当前缺少实例 ID、地域、到期日、计费周期与实付金额 | 从 UCloud 控制台与历史发票手工补录 `prod-k3s-v6` 基础台账字段；OpenCost 侧继续保留默认 USD 估算并标注 `estimated` |
| **P2** | **Cloudflare** | 未认证 | 尚未接入 Cloudflare 账号，未盘点域名、Workers/Pages、R2、Zero Trust 与订阅账单 | 执行交互式 `wrangler login`，或签发仅含 `Read` 权限的 Account/Billing/Zones/Workers/R2 API Token 存入 `kv/prod/platform/finops/cloudflare/readonly` |
| **P2** | **阿里云 (Alibaba Cloud)** | 未认证 | 本地未配置 `aliyun` CLI 只读凭据 | 在阿里云 RAM 创建专用只读角色/子账号（仅授 `ReadOnlyAccess` 与 `AliyunBSSReadOnlyAccess`），配置 `aliyun configure` 后纳入全区资源与账单盘点 |
| **P2** | **Akamai / Linode Object Storage** | CLI 缺口 | 本地 `linode-cli` 执行 `object-storage buckets-list` 返回 `Action not found`；2026-12-01 有 `4.26 USD` 发票 | 升级 `linode-cli` 或通过只读 API `GET /v4/object-storage/buckets` / 控制台核验是否存在残留对象存储桶，并核对 `#33040753` 发票构成 |
| **P2** | **SaaS 供应商** | 手工台账缺口 | 外部 SaaS（代码托管、域名注册商、AI 订阅、邮件/监控服务等）无统一云 API | 通过近 3 个月企业/个人信用卡账单、邮箱账单检索（`Invoice`/`Receipt`/`Renewal`）及 DNS/SSO 清单交叉汇总，按 15 项交接字段录入 `manual-ledger / saas` 台账并标注续费周期与到期日 |

---

## 8. 关联方案与修订说明（2026-12-14）

> 本节不修改上文任何资源数量、金额或采集时间，仅补充交叉链接与部署边界说明。

- **台账性质**：本文是 2026-12-13 只读快照基线，不是实时 CMDB。
- **OpenCost 边界**：生产 OpenCost 工作负载已由 GitOps [#1154](https://github.com/ai-workspace-infra/gitops/pull/1154) 停止；Home-Lab OpenCost / `opencost.svc.plus` 为 [#1156](https://github.com/ai-workspace-infra/gitops/pull/1156)–[#1164](https://github.com/ai-workspace-infra/gitops/pull/1164) 的**声明**承载面。CUR 仍无首批数据时，CloudCost 不得视为已对账。
- **可落地方案**：[多云 FinOps 与 OpenCost 解决方案](../../../../products/solution/open-platform/observability/多云FinOps与OpenCost解决方案.md) · [可观测数据解决方案](../../../../products/solution/open-platform/observability/可观测数据解决方案.md)
- **解决方案合集**：[v1.0 基线](../../../../products/solution/解决方案合集-v1.0.md) · [v1.1（本轮）](../../../../products/solution/解决方案合集-v1.1.md)
- **规划原文**：[多云FinOps与OpenCost部署白皮书规划](./多云FinOps与OpenCost部署白皮书规划.md)
- **观测白皮书**：[可观测数据接入归档与存算分离白皮书](./可观测数据接入归档与存算分离白皮书.md)
