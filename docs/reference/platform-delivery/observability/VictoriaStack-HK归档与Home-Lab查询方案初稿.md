# 可观测数据接入、归档与存算分离白皮书

**版本**：初稿  
**日期**：2026 年 12 月 11 日  
**适用范围**：生产环境遥测接入、香港节点归档、Home-Lab / 本机 macOS OrbStack 查询与成本分析

本白皮书设计一套读写分离、存算分离的开源 Observability 解决方案，核心组件包括 Grafana、VictoriaMetrics、VictoriaLogs、VictoriaTraces、OpenCost UI 和 JuiceFS。

## 一、建设目标

本方案建立统一的指标、日志和链路数据通路。生产节点将遥测数据发送到香港接入网关，香港节点负责认证、接收和归档。Home-Lab 按需启动，并从上次确认的位置补拉归档数据，由 VictoriaMetrics、VictoriaLogs、VictoriaTraces 完成索引、查询和分析，Grafana 提供统一展示入口。

香港承担数据存储与只读归档聚合职责。`obs-ingest.svc.plus` 是写入接入点，负责接收、写入与归档；`obs-archive.svc.plus` 是统一只读入口，合并承接归档批次只读列举、下载、增量同步及只读遥测查询 API；`observability.svc.plus` 是 Home-Lab / 本机 macOS OrbStack 的计算与分析控制台入口。

| 正式名称 | 域名 | 部署位置 | 职责 |
| --- | --- | --- | --- |
| **可观测写入网关 · Observability Ingest** | `obs-ingest.svc.plus` | 香港数据存储侧接入点（唯一要求 7×24 在线） | **接收 / 写入 / 归档**：通过 HTTPS、Basic Auth 接收 OTLP/HTTP 三信号并持久化至香港归档存储 |
| **可观测只读与归档查询 · Observability Archive & Read API** | `obs-archive.svc.plus` | 香港数据存储侧 / 私网只读聚合入口 | **只读 / 查询 / 列举 / 同步**：统一提供归档批次列举、下载、增量同步及只读遥测查询 API（合并原 `victoria-data.svc.plus`） |
| **可观测计算分析控制台 · Observability Console** | `observability.svc.plus` | Home-Lab / 本机 macOS OrbStack（Flux 托管） | **Console 计算 / 分析**：托管 VictoriaMetrics / VictoriaLogs / VictoriaTraces 三引擎、Grafana 可视化与 OpenCost UI 成本分析 |

面向采集端的写入网关沿用 `obs-ingest.svc.plus`。只有这条接收与持久化链路要求 7×24 在线，其运行依赖包括香港的鉴权、接收器、归档挂载和远端对象存储。`obs-archive.svc.plus` 在同步与只读查询窗口可用即可。本机休眠或关机时，香港仍持续接收并归档。`observability.svc.plus` 侧的 Grafana、OpenCost UI 及同集群调用方直接使用本地 Victoria Kubernetes Service。

## 二、总体架构

```text
生产节点 / OTel SDK / 采集探针
    │
    │ OTLP/HTTP · HTTPS · Basic Auth
    ▼
obs-ingest.svc.plus                         接收 / 写入 / 归档 · 香港（7×24 在线）
    │
    ├─ Fluxgate             TLS 与域名入口
    ├─ vmauth               写入认证与路径转发
    └─ Victoria Archive     接收并归档原始遥测批次
                 │
                 ▼
            香港归档挂载 ──→ AWS S3
                 │           对象存储
                 ▼
obs-archive.svc.plus                        只读 / 查询 / 列举 / 同步（统一只读聚合入口）
    │ 归档批次列举、下载、校验同步 & 统一只读遥测查询 API
    ▼
observability.svc.plus                      Console 计算 / 分析 · Home-Lab / 本机 OrbStack（Flux 托管）
    ├─ 按需增量导入（写入本地 Victoria 服务）
    ├─ VictoriaMetrics      指标索引与查询
    ├─ VictoriaLogs         日志索引与查询
    ├─ VictoriaTraces       链路索引与查询
    ├─ Grafana              统一可视化 Console（HelmRelease）
    └─ OpenCost UI          成本分析 Console（HelmRelease，查询本地 VictoriaMetrics）
```

首期建设分为三个相互衔接的能力：

1. 接收标准 OTLP metrics、logs 和 traces。
2. 提供归档批次的只读列举与下载。
3. 在 Home-Lab 启动或手动同步时校验并补导入增量批次。

## 三、香港可观测数据网关

### 3.1 接入协议

采集端统一使用：

```ini
OTEL_EXPORTER_OTLP_ENDPOINT=https://obs-ingest.svc.plus/ingest/otlp
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
```

标准 OTLP/HTTP 采集端分别发送：

| 信号 | 写入路径 |
| --- | --- |
| Metrics | `/ingest/otlp/v1/metrics` |
| Logs | `/ingest/otlp/v1/logs` |
| Traces | `/ingest/otlp/v1/traces` |

Fluxgate 负责域名、TLS 和入口转发。vmauth 校验 Basic Auth，并将三条路径转发给 Victoria Archive 接收器。接收器保存原始请求体与协议元数据，完成归档写入后返回响应。

生产写入凭据使用 Vault KV：

```text
kv/prod/services/observability/obs-ingest-writer
```

运行时通过受控的凭据交付方式使用 `username` 和 `password`。采集端的任务身份应仅拥有读取其所需凭据的权限。

### 3.2 节点与集群采集收敛

- **边缘节点（Vector 统一采集）**：已使用 Vector 的节点继续由本机 Vector 统一采集主机、进程、代理与日志源，并按职责分流：监控指标和日志经本机 OTLP 转换链（`vector-otlp`，启用 `batch` 聚合与有界持久队列）以 OTLP/HTTP 发往 `https://obs-ingest.svc.plus/ingest/otlp`；业务账单流量快照沿独立路径发往 `https://billing.svc.plus/v1/ingest/snapshots`。采集源、节点标识及标签随数据进入归档。
- **生产 K3s 集群（OTel Collector 统一上报）**：集群内由 `observability-otel-collector` 替代旧 `observability-agent-vmagent`，通过 `prometheus` receiver 抓取 `traefik`、`node-exporter`、`process-exporter`、`kube-state-metrics`、`postgres-exporter` 指标，连同业务应用的 OTel SDK traces 统一经 OTLP/HTTP 发往 `https://obs-ingest.svc.plus/ingest/otlp`。

应用可以直接使用 OTel SDK 发送 traces。接入节点应在真实采集数据中验证节点标识和原始事件时间。

### 3.3 数据接收与确认

Victoria Archive 按信号和接收时间保存批次。批次至少包含：

- 信号类型、接收时间和原始协议路径。
- 回放需要的非敏感请求头。
- 原始请求体、长度和 SHA-256。
- 可用于区分批次的对象标识。

接收端按 `metrics`、`logs`、`traces` 信号隔离并发写入槽位、缓存小时目录并提供有界等待，避免单一高流量信号阻塞或饿死其他信号；对不支持的格式、过大的请求、存储不可用和并发饱和返回明确错误。采集端根据响应重试，并监控队列积压和丢弃情况。成功响应对应的实际持久性，以存储故障和重启恢复测试为准。

## 四、香港归档存储

### 4.1 当前过渡存储（S3FS）

当前 HK 归档接收器暂以 S3FS 挂载 AWS S3 作为过渡存储：

```text
Bucket：sit-victoria-archive
区域：ap-northeast-1
挂载点：/srv/victoria_archive
```

S3FS 不满足完整 POSIX 文件系统特性（如原子重命名、目录并发一致性、随机读写与文件锁/元数据语义受限，高并发批次写入与目录列举易退化或出现一致性问题），因此不能作为长期生产归档挂载方案。现有 S3FS 仅作为过渡期方案承载已接入的网关数据；待 JuiceFS 验收并完成切换后，由 JuiceFS 全面取代 S3FS 挂载 AWS S3，S3FS 挂载点下线退出。

### 4.2 JuiceFS 取代 S3FS 挂载 AWS S3

新归档使用部署在香港节点的独立 JuiceFS 文件系统，全面取代 S3FS 作为 AWS S3 之上的完整 POSIX 文件系统挂载层。JuiceFS 将元数据保存在香港节点本地 SQLite，将对象数据存放在 AWS S3，以完整 POSIX 语义保障原子批次写入、高并发目录列举与可靠性。JuiceFS 是网关持久化链路的一环，随归档接收器常驻。

```text
Victoria Archive
    │
    ▼
JuiceFS 挂载目录（POSIX 语义，取代 S3FS）
    ├─ 元数据：HK 本地 SQLite
    ├─ 数据缓存：内存
    └─ 对象数据：AWS S3 独立 bucket 或前缀
```

首轮验证配置采用：

```text
--cache-dir=memory
--cache-size=64
--buffer-size=64
```

关闭 JuiceFS `writeback`，并为 SQLite 建立一致性备份与恢复流程。内存缓存、读写缓冲、FUSE 和内核页缓存共同影响节点实际内存，应通过真实流量测量。

JuiceFS 迁移按独立阶段执行。先验证挂载失败保护、数据写入、S3 回读、断链恢复、主机重启和 SQLite 恢复，再切换归档接收器至 JuiceFS 并下线 S3FS。新旧存储的对象命名空间与前缀独立管理。

### 4.3 归档读取与只读查询

`obs-archive.svc.plus` 合并承接原归档读取入口与原 `victoria-data.svc.plus` 只读查询 API，作为全链路统一的只读域（只读、查询、列举、同步），面向 Home-Lab 导入任务与外部只读调用方提供独立只读身份和私网访问路径。接口需要：

- 按信号列举已完成的归档批次，支持分页和断点续取。
- 按批次标识下载内容，支持增量同步。
- 返回长度、SHA-256 和必要的协议元数据。
- 避免将写入中的不完整批次发布给读取方。
- 支持迟到批次和短时中断后的重新发现。
- 对外部只读查询方统一提供只读遥测查询 API 路由（与归档读取共用 `obs-archive.svc.plus` 域），而 Home-Lab 增量导入任务仅通过集群内独立写入路径写入本地 Victoria 引擎。

过渡期间历史 S3FS 归档可由授权的只读身份从 S3 下载原始批次。JuiceFS 取代 S3FS 启用后，`obs-archive.svc.plus` 直接从香港的 JuiceFS 文件系统读取批次。底层 S3 保存的是 JuiceFS 数据块，复原原始文件需要 JuiceFS 元数据。本机通过只读接口下载完整批次即可，无需挂载 JuiceFS。 [JuiceFS 存储架构](https://juicefs.com/docs/community/architecture/)

## 五、Home-Lab 导入与查询

### 5.1 按需增量导入

Home-Lab 或本机启动查询栈后，导入任务按信号补拉上次成功导入之后的归档批次。查询界面展示已导入数据的最新时间。

```text
列举批次 → 下载 → 校验长度和 SHA-256 → 导入 Victoria 引擎 → 记录进度
```

导入任务按信号保存持久进度。目标引擎确认接收后推进进度。下载失败、校验失败和导入失败均应保留待处理状态并重试。

重试可能造成重复投递。实现时应记录批次标识和导入结果，对应答丢失的情况按信号验证目标数据，再决定重试。回放保留事件原始时间，避免以导入时间替代观测时间。

### 5.2 查询与展示

| 引擎 | 职责 |
| --- | --- |
| VictoriaMetrics | 指标存储、索引和查询 |
| VictoriaLogs | 日志存储、索引和查询 |
| VictoriaTraces | 链路存储、索引和查询 |
| Grafana | 仪表盘、关联查询和用户交互 |
| OpenCost UI | 基于同侧 VictoriaMetrics 指标提供集群与资源成本可视化 |

Grafana 与 OpenCost UI 作为 Console 计算与分析入口统一收口于 `observability.svc.plus`，在同集群内通过 Kubernetes Service 直接访问三引擎。已有数据源 UID 和仪表盘作为迁移验收对象。

外部只读查询与归档同步统一经由 `obs-archive.svc.plus` 提供（不再单独维护 `victoria-data.svc.plus` 域名）；导入任务则通过集群内独立写入路径写入本地 Victoria 引擎。Home-Lab 使用本地持久卷保存索引和导入进度。在线保留期由实际容量、写入速度和查询需求决定。长周期数据保存在香港归档，历史数据按需导入或在隔离实例中回放。

### 5.3 本机 macOS OrbStack / Home-Lab 的 Flux 独立部署

本机 macOS OrbStack 集群已运行 Flux 控制器（`source-controller`、`kustomize-controller`、`helm-controller`），客户端计算分析侧组件全部通过 `gitops` 独立集群目录（`environments/clusters/homelab-orbstack` 与 `services/homelab-orbstack/`）以 `HelmRelease` 声明并独立部署：

- **Victoria 三引擎**：复用 `oci://ghcr.io/ai-workspace-infra/observability-stack` `HelmRelease` 部署 VictoriaMetrics、VictoriaLogs、VictoriaTraces，数据落盘至本机 `local-path` 持久卷。
- **Grafana 查询控制台**：通过独立 `grafana` `HelmRelease` 部署于 `observability.svc.plus` Console 域下，直连同命名空间内的 Victoria 三引擎 Service。
- **OpenCost UI**：通过官方 `opencost` `HelmRelease`（`https://opencost.github.io/opencost-helm-chart`）部署，指向同集群内 VictoriaMetrics 查询 Service（`8428` 端口）及可选 `obs-archive.svc.plus` 只读查询入口，作为 Console 计算与成本分析能力按需查看。
- **三域名职责边界**：`obs-ingest.svc.plus` 专职接收、写入与归档（数据持久落盘至 HK JuiceFS + 本地 SQLite 元数据）；`obs-archive.svc.plus` 统一负责只读、查询、列举与同步；`observability.svc.plus` 在本机 OrbStack 仅承载 Console 计算分析栈（Victoria 三引擎、Grafana、OpenCost UI 与按需增量导入客户端），不挂载 JuiceFS。

## 六、可靠性与安全

### 6.1 凭据和身份

- 采集写入、归档读取、系统管理和审计使用独立身份。
- 网关写凭据从生产 Vault 路径交付，归档读取凭据仅授予只读能力。
- Vault 策略按实际消费者限制路径和操作，验证允许读取以及写入和相邻路径访问被拒绝。
- 节点业务进程使用独立身份运行，系统管理身份用于受审计的部署和恢复。

### 6.2 网络中断

采集端使用有界持久队列承受短时网络中断。Home-Lab 导入任务保留未完成批次及进度。队列容量按实际峰值流量和目标中断时长确定，并监控：

- 采集端待发送量、失败重试和丢弃量。
- 香港归档接收成功率、`503` 和写入延迟。
- Home-Lab 待导入批次、最早未导入时间及导入失败数。
- 本机恢复后追平归档积压所需的时间，以及当前可查询数据的最新时间。
- S3、JuiceFS 挂载与 SQLite 备份状态。

## 七、交付归属

| 仓库或组件 | 交付职责 |
| --- | --- |
| **VictoriaStack** | OTLP 归档接收器、批次格式、校验、回放及后续只读接口和增量导入逻辑 |
| **Playbooks** | HK 和节点上的服务、Vector 转换链、主机身份、配置与 ansible-pull 收敛 |
| **GitOps** | Home-Lab 工作负载、Vault 身份引用、Victoria 在线卷和 Grafana 数据源声明 |
| **Vault** | 写入与读取凭据、角色和授权策略 |
| **基础设施与 DNS** | 域名解析、网络路径、AWS S3 和证书相关资源 |

## 八、实施状态与后续阶段

| 阶段 | 状态 | 验收目标 |
| --- | --- | --- |
| **数据网关** | 已落地 | Fluxgate、vmauth 和 Victoria Archive 接收三信号，按信号并发隔离与目录缓存已上线 |
| **节点与集群采集接入** | 已落地 | 7 台在线边缘节点（`hk-01`、`jp-01..05`、`us-01`）Vector + `vector-otlp` 批处理上报零报错；`prod-k3s-v6` 已由 `observability-otel-collector` 替代 `vmagent` 统一 OTLP 上报（PH 节点忽略） |
| **JuiceFS 取代 S3FS 归档** | 待实施 | 以完整 POSIX 特性的 JuiceFS 取代 S3FS 挂载 AWS S3，完成故障恢复与切换验收后下线 S3FS |
| **只读归档与查询入口（`obs-archive.svc.plus`）** | 待实施 | 统一只读入口，支持归档批次列举、下载校验同步与只读遥测查询 API |
| **本机 OrbStack / Home-Lab Console（`observability.svc.plus`）** | 实施中 | 通过 Flux `HelmRelease` 独立部署 Victoria 三引擎、Grafana 与 OpenCost UI |
| **按需增量导入** | 待实施 | 本机关机期间香港持续归档，恢复后可断点续跑，补导入并查到原始时间戳 |
| **Grafana 端到端** | 待验收 | 三信号经归档、导入后可通过现有数据源查询 |

当前已经验证了接入网关、全部 7 台在线边缘节点与 `prod-k3s-v6` 集群到 HK 归档的链路。**完整目标**由三域名体系清晰承载：`obs-ingest.svc.plus` 7×24 接收写入与归档，`obs-archive.svc.plus` 统一负责只读、查询、列举与同步，`observability.svc.plus` 在 Home-Lab / 本机 OrbStack 按需启动并承担计算分析（Grafana、OpenCost UI 与 Victoria 三引擎）。监控遥测进入香港归档，业务用量和云账单沿独立链路写入。

相关实施记录包括 [VictoriaStack PR #5](https://github.com/ai-workspace-infra/VictoriaStack/pull/5)、[VictoriaStack PR #6](https://github.com/ai-workspace-infra/VictoriaStack/pull/6)、[GitOps PR #1121](https://github.com/ai-workspace-infra/gitops/pull/1121)、[GitOps PR #1126](https://github.com/ai-workspace-infra/gitops/pull/1126)、[Playbooks PR #1094](https://github.com/ai-workspace-infra/playbooks/pull/1094)、[PR #1095](https://github.com/ai-workspace-infra/playbooks/pull/1095) 和 [PR #1096](https://github.com/ai-workspace-infra/playbooks/pull/1096)。本文延续[远端 S3 归档网关与存算分离规划](./VictoriaStack-远端S3归档网关与存算分离规划.md)。
