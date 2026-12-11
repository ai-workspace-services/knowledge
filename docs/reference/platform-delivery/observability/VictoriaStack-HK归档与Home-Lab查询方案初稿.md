# 可观测数据接入、归档与存算分离白皮书

**版本**：初稿  
**日期**：2026 年 12 月 10 日  
**适用范围**：生产环境遥测接入、香港节点归档、Home-Lab 查询分析

本白皮书设计一套读写分离、存算分离的开源 Observability 解决方案，核心组件包括 Grafana、VictoriaMetrics、VictoriaLogs、VictoriaTraces 和 JuiceFS。

## 一、建设目标

本方案建立统一的指标、日志和链路数据通路。生产节点将遥测数据发送到香港接入网关，香港节点负责认证、接收和归档。Home-Lab 按需启动，并从上次确认的位置补拉归档数据，由 VictoriaMetrics、VictoriaLogs、VictoriaTraces 完成索引、查询和分析，Grafana 提供统一展示入口。

香港承担数据存储职责。`obs-ingest.svc.plus` 是数据存储侧接入点，供采集端写入。`obs-archive.svc.plus` 是数据存储侧只读入口，供客户端同步已归档批次。Home-Lab 代表客户端计算分析侧，可以部署在 Mac 的 OrbStack 或其他查询环境。

| 正式名称 | 域名 | 部署位置 | 职责 |
| --- | --- | --- | --- |
| **可观测数据网关 · Observability Data Gateway** | `obs-ingest.svc.plus` | 香港数据存储侧接入点 | 通过 HTTPS、Basic Auth 接收 OTLP/HTTP 数据 |
| **可观测数据归档 · Observability Archive** | `obs-archive.svc.plus` | 香港数据存储侧，私网访问 | 提供归档批次只读列举和下载 |
| **可观测性控制台 · Observability Console** | `observability.svc.plus` | Home-Lab，可部署在本机 OrbStack | 提供 Grafana 用户入口和可视化分析 |
| **遥测查询 API** | `victoria-data.svc.plus` | 与 Home-Lab 或本机 Victoria 同侧 | 按需提供私网只读查询，供 OpenCost 等调用方使用 |

面向采集端的 **Observability Data Gateway** 沿用 `obs-ingest.svc.plus`。只有这条接收与持久化链路要求 7×24 在线，其运行依赖包括香港的鉴权、接收器、归档挂载和远端对象存储。归档读取接口在同步窗口可用即可。本机休眠或关机时，香港仍持续接收并归档。Grafana 和同集群调用方直接使用 Victoria Service。

## 二、总体架构

```text
生产节点 / OTel SDK / 采集探针
    │
    │ OTLP/HTTP · HTTPS · Basic Auth
    ▼
obs-ingest.svc.plus                         数据存储侧接入点 · 香港
    │
    ├─ Fluxgate             TLS 与域名入口
    ├─ vmauth               写入认证与路径转发
    └─ Victoria Archive     接收并归档原始遥测批次
                 │
                 ▼
            香港归档挂载 ──→ AWS S3
                 │           对象存储
                 ▼
obs-archive.svc.plus                        数据存储侧 · 香港私网
    │ 只读列举、下载与完整性校验
    ▼
Home-Lab                                    客户端计算分析侧
    按需增量导入
    ├─ VictoriaMetrics      指标索引与查询
    ├─ VictoriaLogs         日志索引与查询
    └─ VictoriaTraces       链路索引与查询
                 │
                 ▼
Home-Lab / 本机
    ├─ observability.svc.plus               Grafana
    └─ victoria-data.svc.plus               可选私网查询 API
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

### 3.2 现有 Vector 节点

已使用 Vector 的节点继续利用其现有采集源。指标和日志通过本机 OTLP 转换链发送到数据网关。转换链保留有界队列和重试能力，采集源、节点标识及标签随数据进入归档。

应用可以直接使用 OTel SDK 发送 traces。接入节点应在真实采集数据中验证节点标识和原始事件时间。

### 3.3 数据接收与确认

Victoria Archive 按信号和接收时间保存批次。批次至少包含：

- 信号类型、接收时间和原始协议路径。
- 回放需要的非敏感请求头。
- 原始请求体、长度和 SHA-256。
- 可用于区分批次的对象标识。

接收端应对不支持的格式、过大的请求、存储不可用和并发饱和返回明确错误。采集端根据响应重试，并监控队列积压和丢弃情况。成功响应对应的实际持久性，以存储故障和重启恢复测试为准。

## 四、香港归档存储

### 4.1 当前存储

当前 HK 归档接收器使用 S3FS 挂载 AWS S3：

```text
Bucket：sit-victoria-archive
区域：ap-northeast-1
挂载点：/srv/victoria_archive
```

现有 bucket 和 S3FS 归档链保留原有职责。当前已接入的网关数据使用该挂载进行归档。

### 4.2 JuiceFS 目标存储

新归档使用部署在香港节点的独立 JuiceFS 文件系统。SQLite 元数据保存在香港节点，对象数据存放在 AWS S3。JuiceFS 是网关持久化链路的一环，随归档接收器常驻。

```text
Victoria Archive
    │
    ▼
JuiceFS 挂载目录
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

JuiceFS 迁移按独立阶段执行。先验证挂载失败保护、数据写入、S3 回读、断链恢复、主机重启和 SQLite 恢复，再切换归档接收器。新旧存储的对象命名空间独立管理。

### 4.3 归档读取

`obs-archive.svc.plus` 面向 Home-Lab 导入任务，提供独立只读身份和私网访问路径。接口需要：

- 按信号列举已完成的批次，支持分页和断点续取。
- 按批次标识下载内容。
- 返回长度、SHA-256 和必要的协议元数据。
- 避免将写入中的不完整批次发布给读取方。
- 支持迟到批次和短时中断后的重新发现。

现有 S3FS 归档可由授权的只读身份从 S3 下载原始批次。JuiceFS 启用后，`obs-archive.svc.plus` 从香港的 JuiceFS 文件系统读取批次。底层 S3 保存的是 JuiceFS 数据块，复原原始文件需要 JuiceFS 元数据。本机通过只读接口下载完整批次即可，无需挂载 JuiceFS。 [JuiceFS 存储架构](https://juicefs.com/docs/community/architecture/)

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

Grafana 位于 `observability.svc.plus`，通过集群内 Service 访问三引擎。已有数据源 UID 和仪表盘作为迁移验收对象。

`victoria-data.svc.plus` 与查询引擎部署在同一侧，可在本机使用私网或本地解析。该入口只提供读取所需的查询 API，导入任务通过独立的集群内写入路径写入 Victoria。Home-Lab 使用本地持久卷保存索引和导入进度。在线保留期由实际容量、写入速度和查询需求决定。长周期数据保存在香港归档，历史数据按需导入或在隔离实例中回放。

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
| **数据网关** | 已落地 | Fluxgate、vmauth 和 Victoria Archive 接收三信号，认证写入可用 |
| **节点采集接入** | 部分完成 | 已接入节点的真实指标和日志可从归档回读。PH 节点仍待连通后处理 |
| **JuiceFS 归档** | 待实施 | 独立文件系统、故障恢复和存储切换验证 |
| **只读归档接口** | 待实施 | Home-Lab 身份能够列举、下载并校验已完成批次 |
| **按需增量导入** | 待实施 | 本机关机期间香港持续归档，恢复后可断点续跑，补导入并查到原始时间戳 |
| **Grafana 端到端** | 待验收 | 三信号经归档、导入后可通过现有数据源查询 |

当前已经验证了接入网关和部分节点到 HK 归档的链路。**完整目标**是采集端持续写入，香港可靠归档，Home-Lab 按需启动并补齐停机期间的归档数据，再通过 Grafana 或 Victoria 查询 API 使用。监控遥测进入香港归档，业务用量和云账单沿独立链路写入。

相关实施记录包括 [VictoriaStack PR #5](https://github.com/ai-workspace-infra/VictoriaStack/pull/5)、[GitOps PR #1121](https://github.com/ai-workspace-infra/gitops/pull/1121)、[Playbooks PR #1094](https://github.com/ai-workspace-infra/playbooks/pull/1094)、[PR #1095](https://github.com/ai-workspace-infra/playbooks/pull/1095) 和 [PR #1096](https://github.com/ai-workspace-infra/playbooks/pull/1096)。本文延续[远端 S3 归档网关与存算分离规划](./VictoriaStack-远端S3归档网关与存算分离规划.md)。
