# 平台交付与节点运维文档

本目录汇集专项参考文档、跨组件总体架构、双轨可观测性规范以及代际集群交付手册。规划和目标图不代表代码已实现或线上已验收；运行状态以各文档标注的观察时间、GitOps 提交哈希与实际集群回执为准。

> [!IMPORTANT]
> **核心交付归档与白皮书**：
> - 📋 [**Hand-Off 交付与交接报告 (终态完整版)**](Hand-Off-交付与交接报告-终态完整版.md)：全量架构对齐、SIT 与 PROD 双集群 DataKit / VictoriaMetrics 修复回执、标准仪表盘调试及异构时序映射。
> - 📘 [**Web Console 前端全量路由与后端微服务 API 目录统计白皮书**](Web-Console-前端全量路由与后端微服务-API-目录统计白皮书.md)：181 项全量监控资产收敛（65 前端页面路由 7 大类 + 116 后端微服务 API 8 大类）、三级树状分组架构规范、Flagger 渐进发布与门禁联动（0/1/2 状态映射、Billing 未配置金丝雀 Not configured 规范、双色加权流量切分条）以及 VictoriaMetrics 动态遥测接入规范。

---

## 目录分层架构 (Subdirectory Structure)

```
docs/reference/platform-delivery/
├── README.md                                             # 平台交付索引与总体导航
├── Hand-Off-交付与交接报告-终态完整版.md                   # 双集群全量交付与交接总报告
├── Web-Console-前端全量路由与后端微服务-API-目录统计白皮书.md # 181 项全量监控资产、三级树状架构、Flagger金丝雀与动态遥测白皮书
├── architecture/                                         # 基础运行环境、身份契约与统一交付架构
├── observability/                                        # 可观测性、Grafana 面板、观测云双轨与 MetricMap
├── clusters/                                             # 节点与集群环境独立归档
│   ├── prod-k3s-v6/                                      # 生产集群 (PROD-K3S-V6) 专属规划与运行手册
│   └── sit-k3s-v6/                                       # 测试集群 (SIT-K3S-V6) 特性泳道与乐高架构
└── agent-delivery/                                       # AI 协同接力、向量归档与网络边界试点
```

---

## 一、总体架构与基础契约 (`architecture/`)

| 文档名称 | 核心内容与技术边界 |
| :--- | :--- |
| [OpenplatForm Delivery Architecture](architecture/OpenplatForm-Delivery-Architecture.md) | 基础运行环境、统一架构拓扑图、多环境发布演进与安全边界。 |
| [通用 Vault 工作负载身份契约](architecture/通用-Vault-工作负载身份契约.md) | 外部 Vault、ESO 与业务工作负载间的身份认证、Secret 声明与跨集群迁移设计。 |
| [Linux OS 三类操作身份：最小实施草案](architecture/Linux-OS三类操作身份-最小实施草案.md) | `root`、`operator`、`auditor` 三权分立运维账号权限模型与安全基线。 |
| [环境与业务发布解析：最小实施草案](architecture/环境与业务发布解析-最小实施草案.md) | 环境分层语义、域名解析策略与业务发布规范。 |
| [GitHub Actions 流水线实施草案](architecture/GitHub-Actions流水线实施草案.md) | CI/CD 流水线编排规范与自动化质量门禁。 |
| [K3s role 职责与依赖清单](architecture/K3s-role职责与依赖清单.md) | Ansible K3s 角色拆分、输入变量定义与依赖矩阵。 |
| [Infrastructure-MCP-Server 统一入口与多模态智能体接入实施方案](architecture/Infrastructure-MCP-Server统一入口与多模态智能体接入实施方案.md) | 基础设施模型上下文协议聚合中枢（含 ssh-mcp-server）、`https://mcp.svc.plus` 统一入口、四种多模态智能体接入模式与可观测性下联实测。 |
| [QMD 单体运行与分布式异步同步架构规范](architecture/QMD单体运行与分布式异步同步架构规范.md) | 确立 QMD 坚守单体运行与分布式异步同步原则；定义极简模式（QMD + SQLite + sync）、简单的分布式模式（QMD Hub-Spoke）、扩展模式（QMD + PG vector）与企业持久存储模式（QMD + PG vector + 外部归档 Google Drive/S3）四级阶梯架构规范。 |
| [QMD Hub-Spoke 部署回执（2026-11-14）](architecture/QMD-Hub-Spoke部署回执-20261114.md) | box Spoke（QMD + SQLite + sync）↔ sit-k3s-v6 Hub（QMD + PG17/pgvector + Drive 归档 + Delta Sync API）部署、验证结果与规范差异。 |
| [QMD Hub 登录：qmd login 统一认证使用说明](architecture/QMD-Hub-qmd-login统一认证使用说明.md) | `qmd login` 交互/非交互（一次给全 MFA）登录 qmd.svc.plus 或自定义 Hub，复用 accounts.svc.plus；命令、退出码、凭据存储与 Hub `whoami` 契约。 |
| [多集群网络互联与全局 CIDR 规划架构规范白皮书](architecture/多集群网络互联与全局CIDR规划架构规范白皮书.md) | `10.0.0.0/8` 全局多集群 CIDR 四维正交分配矩阵、Submariner VS Cilium ClusterMesh VS Kube-OVN (OVN-IC) 横向选型对比，以及 `k3s-cluster-server` Role 的工程化互斥约束与双可选支持设计。 |

---

## 二、中央监控与可观测性体系 (`observability/`)

本模块覆盖权威源 VictoriaMetrics（`https://observability.svc.plus`）与观测云（Guance Cloud）双轨指标采集、时序映射、面板规范与租户隔离设计。

| 文档名称 | 核心内容与技术边界 |
| :--- | :--- |
| [**Web Console 前端全量路由与后端微服务 API 目录统计白皮书**](Web-Console-前端全量路由与后端微服务-API-目录统计白皮书.md) | **【资产与发布白皮书】** 181 项全量监控资产（65 前端路由 7 大类 + 116 后端 API 8 大类）系统收敛梳理、前端/后端/大类/子组件三级树状分组架构规范、Flagger 金丝雀发布与门禁联动（0/1/2 映射、Billing 未配置金丝雀 Not configured 规范、双色流量切分条）及 VictoriaMetrics 动态遥测接入规范。 |
| [**DataKit 跨云可观测性与 OpenTelemetry 数据网关交付白皮书**](observability/DataKit跨云可观测性与OpenTelemetry数据网关交付白皮书.md) | **【体系白皮书】** 双轨可观测性战略定位、Vault KV v2 路径按 `observability` 领域类别极致收敛（`observability/datakit/bj-free` vs `observability/datakit/hk-commercial`）、Playbook/GitOps 动态无缝切换契约、4 大 Prometheus 端点实盘采集与 OpenTelemetry 数据网关接入规范。 |
| [**SIT-K3S-V6 VictoriaMetrics 到观测云双轨采集与 MetricMap 映射交付手册**](observability/SIT-K3S-V6-VictoriaMetrics到观测云双轨采集与MetricMap映射交付手册.md) | **【核心交付】** 权威源 VictoriaMetrics 与观测云 MetricMap 链路映射总览、DataKit 4 大 Target 抓取规范、GitOps/Playbook 幂等交付及免费额度超限（`kodo.beyondDataUsage`）诊断手册。 |
| [**SIT 共享观测与双集群探针交接及 PROD 旧服务端退役验收报告**](observability/SIT共享观测与双集群探针交接及PROD旧服务端退役验收报告.md) | **【验收报告】** SIT 共享观测服务端与双集群探针全链路交接验收，权威 DNS 切流、PROD 全量指标汇聚、Flagger 金丝雀认证查询、Grafana 凭据同步与 PROD 旧服务端无损退役运行回执。 |
| [**可观测数据接入、归档与存算分离白皮书**](observability/可观测数据接入归档与存算分离白皮书.md) | **【体系白皮书】** 读写分离、存算分离的开源 Observability 正式方案；2026-12-14 修订明确生产 OpenCost 已停止、Home-Lab `opencost.svc.plus` 为声明承载面。 |
| [**多云 FinOps 与 OpenCost 部署白皮书规划**](observability/多云FinOps与OpenCost部署白皮书规划.md) | **【规划草案 v0.2】** 台账/账单/分摊/差异四结果；对照 GitOps #1154–#1164 声明与待验收门禁。 |
| [**多云 FinOps 统一资源与成本盘点台账（v1）**](observability/多云FinOps统一资源与成本盘点台账-v1.md) | **【只读快照】** 2026-12-13 AWS/GCP/Linode/UCloud 盘点；不编造金额。 |
| [**可观测数据解决方案**](../../../products/solution/open-platform/observability/可观测数据解决方案.md) | **【解决方案】** 写入/归档/只读同步/按需计算落地路径。 |
| [**多云 FinOps 与 OpenCost 解决方案**](../../../products/solution/open-platform/observability/多云FinOps与OpenCost解决方案.md) | **【解决方案】** OpenCost 部署边界与 FinOps 放行门禁。 |
| [**解决方案合集 v1.1**](../../../products/solution/解决方案合集-v1.1.md) | **【合集】** Open Platform 方案清单与状态（v1.0 基线保留）。 |
| [21个 Grafana 面板数据流检查与修复验收报告](observability/21个Grafana面板数据流检查与修复验收报告.md) | 21 个 Grafana 核心面板的数据流校验、图表指标源梳理与修复验收回执。 |
| [Antigravity：21个 Grafana 面板数据流检查与修复提示词](observability/Antigravity-21个Grafana面板数据流检查与修复提示词.md) | Agent 自动化修复与数据流逐 Panel 核验工程提示词。 |
| [Grafana 独立 PostgreSQL 与 GitOps 持久化规划](observability/Grafana独立PostgreSQL与GitOps持久化规划.md) | 共享业务 PostgreSQL 实例、独立 `grafana` 数据库、生命周期与 GitOps 持久化配置。 |
| [Grafana 租户隔离与 Portal 嵌入规划](observability/Grafana租户隔离与Portal嵌入规划.md) | 客户组织隔离、数据源白名单、Portal JWT 同源单点登录与防跨租户越权。 |
| [Grafana 面板丢失排查与恢复规划](observability/Grafana面板丢失排查与恢复规划.md) | V5（21面板）与 V6 差异核验、UID 恢复、ConfigMap 声明与现场检查。 |
| [Pro Custom 与 Grafana 升级完整规划](observability/Pro-Custom与Grafana升级完整规划.md) | Pro Custom 专项架构决策、固定源码证据与四页面集成规划。 |
| [Pro Custom 专属资源工作台规划](observability/Pro-Custom专属资源工作台规划.md) | 功能边界、权益配额、创建任务与 Grafana 快捷入口。 |
| [Pro Custom 与 Grafana 分阶段交付验收规划](observability/Pro-Custom与Grafana分阶段交付验收规划.md) | 阶段依赖矩阵、验收标准、回退方案与多阶段里程碑。 |
| [PROD-K3S-V6 ServiceLB、Caddy 与 Datakit 修复提示词](observability/PROD-K3S-V6-ServiceLB-Caddy与Datakit修复提示词.md) | 历史生产现场 ServiceLB 穿透、Caddy 外部接入与 DataKit OOM 排障参考。 |
| [**全栈可观测性与 Agent 节点采集治理交接报告 (Hand-Off)**](observability/observability-agent-telemetry-handoff.md) | **【核心交付】** `observability.svc.plus` 监控集群入口故障 RCA、全网 8 个 Edge Agent 节点指标/流量 100% 采集上报矩阵、Vault 权威路径统一标准（`kv/data/CICD/domains/svc.plus` 与 `kv/data/CICD/observability`）及运维指引。 |
| [**Grafana 渐进式发布矩阵面板去 Mock 化与 Operations 控制台对齐技术白皮书**](observability/grafana-progressive-release-panel-and-operations-alignment.md) | **【核心交付】** 彻底移除自研插件 `progressive-release-matrix-panel` 内部硬编码 Mock 数据，建立规范的 NO DATA 基线与优雅降级契约；Next.js Portal 动态 CORS 改造与 `/api/billing/plans` 状态全链路对齐。 |
| [EXPORTER_NODE_ID 唯一性约束与重复标识引发账单乒乓循环处置](observability/2026-11-23-exporter-node-id-uniqueness-and-billing-pingpong.md) | 归并自 `cloud-neutral-infra/docs`：记录 `playbooks#1046` 与 `xconnect-edge-agent#167` 的强制唯一性约束及排障处置。 |

---

## 三、集群环境专项 (`clusters/`)

### 1. 生产集群 (`clusters/prod-k3s-v6/`)
- [PROD-K3S-V6 模块化交付与特性架构规划](clusters/prod-k3s-v6/PROD-K3S-V6-模块化交付与特性规划.md) — 生产单节点 8 大 HelmRelease、权威域名矩阵、Vault KV v2 路径契约、全链路三权分立及 2C4G 高密度配额调优规范。
- [PROD-K3S-V6 独立节点、集群冷启动规划与部署状态归档](clusters/prod-k3s-v6/PROD-K3S-V6-规划与部署状态归档.md) — 节点规格、持久化卷规划、集群冷启动与运行状态基线归档。
- [PROD-K3S-V6 用户迁移操作手册](clusters/prod-k3s-v6/PROD-K3S-V6-用户迁移操作手册.md) — 生产环境用户数据单向迁移、数据库初始化与割接验证。
- [PROD-K3S-V6 Accounts 迁移 API 单向同步规划](clusters/prod-k3s-v6/PROD-K3S-V6-Accounts迁移API单向同步规划.md) — 账户系统数据单向同步接口契约与网关限制。
- [PROD-K3S-V6 主机换机迁移规划（172.237.24.232 → 103.14.33.60）](clusters/prod-k3s-v6/PROD-K3S-V6-主机换机迁移规划-20261115.md) — 同代换机 P0–P8 阶段与放行门、无 DNS 的 --resolve 验收矩阵、PostgreSQL/Vault 数据通道，以及 P0 实测裁定（OS 族/容量两项未通过、数据目录降级经批准）。

### 2. 测试集群 (`clusters/sit-k3s-v6/`)
- [SIT-K3S-V6 模块化交付与特性泳道规划](clusters/sit-k3s-v6/SIT-K3S-V6-模块化交付与特性泳道规划.md) — 模块化乐高交付体系、免本地 Vault Server 设计，支持 Feature $\rightarrow$ SIT 特性泳道持续验证。
- [SIT-K3S-V6 换机执行清单](clusters/sit-k3s-v6/SIT-K3S-V6-换机执行清单.md) — 目标主机、Vault 身份、Playbooks 顺序、K3s 初始化状态，以及 Flux、服务验收和 DNS 切换的逐项状态。
- [SIT-K3S-V6 换机重部署与 DNS 切换手册](clusters/sit-k3s-v6/SIT-K3S-V6-换机重部署与DNS切换手册.md)。涵盖 SSH 预检、Playbooks 引导、Flux 接管、空环境验收及 DNS 回退。

---

## 四、AI 协同与边界试点 (`agent-delivery/`)

- [XConnect Agent 配置收敛与 Free 临时白名单规划](agent-delivery/XConnect-Agent配置收敛与Free临时白名单规划.md) — 三仓实施范围、零 SQL schema 改动、五字段兼容、五类节点验收与回滚。
- [本机 QMD 跨 Code APP 接力与 Knowledge 向量归档](agent-delivery/本机QMD跨CodeAPP接力与Knowledge向量归档.md) — 本机任务状态持久化、跨会话 Agent 接力、Ollama 向量计算与归档验收。
- [XConnect 日本 HAProxy 试点规划草稿](agent-delivery/XConnect-日本HAProxy试点规划草稿.md) — 边缘节点反向代理与连接优化草案。

## 架构决策记录（ADR）

- [ADR-0001：GitOps 三类执行器与单一配置负责人](architecture/ADR-0001-GitOps三类执行器与单一配置负责人.md)
