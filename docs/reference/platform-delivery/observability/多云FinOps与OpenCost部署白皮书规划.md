# 多云 FinOps 与 OpenCost 部署白皮书规划

状态：v0.1，评审草案
范围：prod-k3s-v6、香港观测归档、Mac Home-Lab、多云 VPS 与 SaaS 账单。

## 1. 目标

建立四份可对账的结果：云资源台账、厂商原始账单、Kubernetes 成本分摊、账单与分摊差异。每份结果保留来源、采集时间、账号范围和币种。无法读取的账号或区域标记为未覆盖；只有成功查询后返回空列表才记为零。

## 2. 部署架构

```mermaid
flowchart LR
  C[生产集群和节点采集] --> I[香港 obs-ingest]
  I --> S[监控对象存储]
  S --> A[obs-archive 或授权对象回读]
  A --> V[香港 VictoriaMetrics 远程查询]
  A --> H[Home-Lab 按需隔离回放]
  V -->|私网 Prometheus 查询| O[prod-k3s-v6 OpenCost API / MCP]
  B[厂商账单数据源] -->|独立读取权限| O
  U[Mac OpenCost UI] -->|私网 API| O
```

- 香港 Data Gateway 承担 7×24 接入。保留当前归档链路进行验收，原生 S3 直写单独灰度。直写验收覆盖对象格式兼容、存储成功后应答、采集端持久队列、重试重复和回退。
- GitOps 为生产 OpenCost 声明独立 HelmRelease，关闭内置 UI 和 Prometheus，开启 MCP 和 CloudCost。Mac 运行独立 UI。已有 Home-Lab HelmRelease 包含后端和 UI，迁移时明确替换范围，避免出现两个成本计算后端。
- 生产 OpenCost 经私网访问 `obs-archive.svc.plus` 的 Prometheus 兼容查询。香港 VictoriaMetrics 从 JuiceFS 增量导入指标。归档写入独立持续运行，查询恢复后按游标补导。发布前从生产验证查询范围、容器指标和数据水位，再用现有 Flagger 渐进发布。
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

第 2 阶段通过后才部署生产 OpenCost。vmagent 写入域名迁移与 OpenCost 上线分别提交，以便独立回退。写入迁移前从实际采集端验证协议、鉴权和目标归档；保留原路由与队列回退指引，恢复后核对漏写和重复。

## 5. 已知现状与待确认项

- GitOps 主分支已有 Home-Lab OpenCost 声明。上次运行核对时，本机 OrbStack Flux 指向 SIT。生产 OpenCost 和 Mac UI 验收待执行。
- 生产可通过 SSH 到达，现有 operator 集群客户端证书过期。实际 Flux 根路径与版本以取得有效读取身份后的查询为准。
- AWS 归档只读会话待完成，EC2 和 Lightsail 数量、香港真实归档回读与停机补导入待核实。
- 新监控入口匿名响应 401。真实写入与查询端到端验收待完成，旧 Remote Write 配置切换待放行。

## 6. 相关设计

- [可观测数据接入归档与存算分离白皮书](./可观测数据接入归档与存算分离白皮书.md)
