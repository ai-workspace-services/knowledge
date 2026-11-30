# VictoriaStack PH 数据网关与 S3 归档规划

## 目标

SIT-K3S-V6 的 `10.67.0.5` 继续采集指标、日志和链路。PH 负责接收并经 S3FS 写入对象存储。VictoriaMetrics、VictoriaLogs、VictoriaTraces 和 Grafana 运行在算力充足的查询节点。查询节点保存在线索引和近期数据，S3 保存长期归档。需要查询历史数据时，查询节点直接从 S3 下载并回放。

VictoriaStack 三种数据库的在线存储都依赖文件系统，查询依赖引擎维护的本地索引。S3FS 挂载只供 PH 写入归档对象。在线查询和归档使用各自的写入链路。 [VictoriaStack 存储说明](https://docs.victoriametrics.com/victoriastack/quick-start/#retention-and-storage) · [S3FS 文件系统限制](https://github.com/s3fs-fuse/s3fs-fuse#limitations)

## 组件与数据流

```mermaid
flowchart LR
    SIT["SIT-K3S-V6 10.67.0.5"] -->|归档| FG["PH Fluxgate HTTPS"]
    FG --> AUTH["PH vmauth"]
    AUTH --> GW["PH 归档接收服务"]
    GW -->|S3FS| S3[("S3 长期归档")]
    SIT -->|实时写入| VM["查询节点 VictoriaStack"]
    S3 -->|按需下载及回放| VM
    G["Grafana"] -->|在线查询| VM
    VM --- DISK[("查询节点块盘")]
```

| 位置 | 组件 | 职责 |
| --- | --- | --- |
| SIT `10.67.0.5` | vmagent、Vector、OpenTelemetry Collector | 复用已有采集。实时写入和归档分别配置有上限的持久队列。 |
| PH | Fluxgate、vmauth、归档 systemd 服务、S3FS | Fluxgate 复用现有 HTTPS 入口。vmauth 只允许指定身份写入三类遥测。归档服务使用独立非 root 用户及环回地址。 |
| S3 | SIT 专用桶或隔离前缀 | 长期保存归档对象。通过桶的生命周期管理保留期。回放使用独立只读身份。 |
| 查询节点 | VictoriaMetrics、VictoriaLogs、VictoriaTraces、Grafana | 三个引擎分配独立块盘目录。Grafana 保留现有仪表盘 UID，数据源连接查询节点。 |

### 实时查询

采集端分别向现有查询节点和 PH 发送同一批数据。PH 或 S3 故障时，归档队列独立重试，在线查询继续接收数据。vmagent 可为多个写入目标维护各自的队列。Vector 和 OpenTelemetry Collector 在试点中验证两个目标的失败传播和队列上限。 [vmagent 多目标写入](https://docs.victoriametrics.com/victoriametrics/vmagent/#replication-and-high-availability) · [Vector 队列行为](https://vector.dev/docs/architecture/buffering-model/)

| 采集端 | 归档路径 | 格式 |
| --- | --- | --- |
| vmagent | `/api/v1/write` | Prometheus Remote Write v1，试点归档端显式启用 `forcePromProto`。 |
| Vector | `/insert/jsonline` | NDJSON，可用 gzip。 |
| OpenTelemetry Collector | `/v1/traces` | OTLP/HTTP，可用 gzip。采用 OTLP 的日志源也可写入 `/v1/logs`。 |

### 历史查询

PH 按信号和接收时间（UTC）保存批次，键名前缀为 `<signal>/YYYY/MM/DD/HH/`。每个对象保留可回放的协议元数据、原始请求体、长度和 SHA-256。查询节点用只读 S3 身份下载指定批次，校验完整性后按指标、日志或链路导入对应引擎。回放保留原始事件时间。接收时间仅用于定位对象，存在延迟上报时需扩大扫描范围。

历史数据先回放到隔离实例或隔离数据源。按查询时间范围设置恢复实例的保留期，避免回放的数据因过期被丢弃。记录已导入的对象键和校验值，遇到重试产生的重复批次时按需消重。恢复历史区间期间，现有 Grafana 仪表盘继续使用在线数据源。

## 磁盘、容量与权限

- PH 只为 S3FS 提供限额 `tmpfs` 临时空间。挂载失败时停止接收，上传失败时返回可重试错误，采集端保留批次。每批一个唯一对象，上传确认后才返回成功。网关按至少一次交付设计。 [S3FS 写入确认](https://github.com/s3fs-fuse/s3fs-fuse/wiki/FAQ#q-when-are-the-contents-of-a-file-guaranteed-to-be-stored-on-s3)
- PH 首轮只接入少量 SIT 数据。候选补丁将批次上限设为 4 MiB、并发设为 4。应以 PH 实际 S3FS 版本验证临时空间启动阈值和峰值内存。已知候选模板中的 64 MiB 在 S3FS 1.97 本地测试中低于其报告的 110 MB 要求，挂载失败，属于上线前必须解决的事项。
- 查询块盘从试点测得的日增长量、近期保留期与恢复所需空间反推。S3 成本按归档日写入量 × 保留天数，加上 PUT、LIST、GET 和恢复流量估算。试点记录批次数和上传请求数，确保小对象请求开销可接受。
- SIT 写入身份、PH S3FS 写身份、回放读取身份和日常审计身份分开。S3FS 仅访问指定归档范围，清理由桶生命周期完成。保密材料从运行时注入，遥测在发送前完成脱敏。

## 试点步骤和放行条件

| 步骤 | 必须取得的证据 |
| --- | --- |
| 1. 确认入口 | 任务中写的 `ph-xonnect.svc.plus` 在本次检查中返回 NXDOMAIN，`ph-xconnect.svc.plus` 有 DNS 记录。实施前核对 CMDB 主机及既有证书，从 `10.67.0.5` 验证 HTTPS、鉴权和未授权拒绝。 |
| 2. 验证归档 | 小流量发送带相同测试标记的三类数据。用独立只读身份调用 S3 API 读取对象并校验。确认数据只进入约定归档范围，PH 根盘无归档回落。 |
| 3. 验证故障及恢复 | 在隔离测试范围内模拟挂载中断或 S3 拒绝写入。确认网关未返回成功、归档队列会重试、实时链路持续可用。恢复后验证积压清空、对象可读，并记录重复批次和内存峰值。 |
| 4. 验证 Grafana | 在 Grafana 实时查到三类新样本。向隔离恢复实例回放旧时间窗后，核对原始时间戳、指标标签、日志字段和 trace ID。以现有面板 UID 清单核对面板与数据源。 |
| 5. 扩大范围 | 根据对象成本、延迟、队列容量和恢复耗时调整保留期与批次。回退时停用 PH 归档写入目标，保留既有在线查询及桶中的归档。 |

## 交付状态

方案处于规划阶段。候选代码已推送到 VictoriaStack 源码镜像的功能分支，包含归档接收服务、systemd 和 vmauth 模板以及历史回放工具。Go 测试和 Linux 构建已通过。S3FS 挂载受临时空间配置阻塞，真实 S3 往返、PH 部署和 Grafana 历史回放尚待验收。

- [VictoriaStack 归档候选代码](https://github.com/ai-workspace-infra/VictoriaStack/tree/8a4a1588af54cef71525e6355f6bb123def09356/deployment/ph-s3fs)
- [SIT-K3S-V6 换机重部署与 DNS 切换手册](../clusters/sit-k3s-v6/SIT-K3S-V6-换机重部署与DNS切换手册.md)
- [Grafana 面板丢失排查与恢复规划](Grafana面板丢失排查与恢复规划.md)

后续实测、当前运行状态及待办见 [PH 交接与执行记录](VictoriaStack-PH交接与执行记录.md)。上面的交付状态保留规划提交时的基线。
