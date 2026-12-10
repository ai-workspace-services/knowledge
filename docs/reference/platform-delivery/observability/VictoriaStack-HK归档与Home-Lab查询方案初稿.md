# Observability 开源解决方案设计：读写分离与存算分离

状态：初稿。更新日期：2026-12-10。

本方案延续[远端 S3 归档网关与存算分离规划](./VictoriaStack-远端S3归档网关与存算分离规划.md)，明确三个域名、归档协议和增量导入流程。香港节点负责遥测接收与长期归档，Home-Lab 运行 Grafana 和 VictoriaMetrics、VictoriaLogs、VictoriaTraces，承担在线查询与分析。

| 域名 | 服务 | 部署位置 |
| --- | --- | --- |
| `obs-ingest.svc.plus` | 可观测数据网关。HTTPS + Basic Auth，接收 OTLP/HTTP | HK |
| `obs-archive.svc.plus` | 可观测数据归档。通过独立只读凭据列举和下载批次 | HK 私网 |
| `observability.svc.plus` | 可观测性控制台。Grafana 通过集群内 Service 查询三引擎 | Home-Lab |

## 设计定位

本方案以 Grafana、VictoriaMetrics、VictoriaLogs、VictoriaTraces 和 JuiceFS 为核心组件，建设读写分离、存算分离的开源可观测性平台。写入入口与归档读取入口采用不同域名和权限。香港负责接收和归档，Home-Lab 导入数据并执行索引、查询及分析。

| 组件 | 职责 |
| --- | --- |
| Grafana | 仪表盘、交互查询与可视化 |
| VictoriaMetrics | 指标存储、索引及查询 |
| VictoriaLogs | 日志存储、索引及查询 |
| VictoriaTraces | 链路存储、索引及查询 |
| JuiceFS | 归档文件系统与 S3 对象存储之间的数据访问，计划部署 |

Home-Lab 的三个 Victoria 引擎仍需本地在线数据和索引。香港持久化归档，双方之间由增量导入实现数据交接。当前存储使用 S3FS，JuiceFS 迁移需另行验收。

## 数据流

1. 标准 OTel 采集端设置 `OTEL_EXPORTER_OTLP_ENDPOINT=https://obs-ingest.svc.plus/ingest/otlp` 和 `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`，发送至 `/ingest/otlp/v1/{metrics,logs,traces}`。
2. HK 复用 Fluxgate 的 HTTPS 入口，由 vmauth 验证写入凭据并映射至归档接收器的 `/v1/{metrics,logs,traces}`。接收器保留原始负载、协议元数据、长度和 SHA-256，完成持久化后应答。
3. Home-Lab 导入任务从只读归档接口拉取已完成批次，经校验后分别送入本地三个 Victoria 引擎。Grafana 保留现有数据源 UID。

## 首期交付

- **OTLP metrics**。复用 VictoriaStack 归档接收器，补齐 OTLP metrics 路径及 protobuf、gzip 验收。保留现有 OTLP logs、OTLP traces、Remote Write 和 JSON Lines。采集端使用现有有界队列承担断网补发。
- **归档只读接口**。为 `obs-archive.svc.plus` 提供按信号列举及按批次 ID 下载。分页游标覆盖跨小时和迟到批次，列表只发布已完成的文件。Home-Lab 通过接口读取归档文件，JuiceFS 管理底层 S3 对象。写入、读取和主机管理使用独立身份。
- **持续增量导入**。复用单批回放的校验与转发逻辑，增加按信号持久记录进度、失败重试、已导入批次记录和延迟监控。目标引擎确认导入后才推进进度，保留原事件时间。对提交后应答丢失的批次验证重复处理行为。

## 存储与验收

- HK 现有归档角色使用 S3FS。JuiceFS 单独迁移，使用独立 S3 前缀、HK 本地 SQLite、内存缓存和关闭 writeback。验证挂载失败时拒绝写入、S3 断连恢复、主机重启与 SQLite 备份恢复。以实测确定缓存预算、峰值内存和已应答批次的恢复范围。
- Home-Lab 为在线数据和索引预留独立卷，优先使用非 Windows C 盘存储。在线保留期按容量实测决定，较老数据按需从 HK 回放。核对 Windows 实际释放空间与旧数据可恢复性后再回收旧卷。
- 先以真实探针写入带唯一标识的三种信号，从归档接口校验原始批次，再从 Grafana 查回指标、日志和 Trace ID。验证无权限访问被拒绝、导入器重启续跑以及采集端断连补发。
- 新旧入口并行验证后再迁移探针，核对三信号和现有采集依赖后缩减中心 Collector。保留旧入口与旧数据卷直至切换验收；保存新链路积压，便于回退后补导。

## 交付归属

VictoriaStack 负责接收器、读取接口和导入逻辑。Playbooks 负责 HK 服务、Fluxgate、vmauth 与 JuiceFS 生命周期。GitOps 负责 Home-Lab 导入任务、Victoria 在线卷和 Grafana 数据源。接入网关已运行，归档只读接口、持续增量导入及 Grafana 端到端查询仍待交付验收。

- [VictoriaStack 现有归档服务与回放](https://github.com/ai-workspace-infra/VictoriaStack/tree/e197039/deployment/victoria-archive)
- [Playbooks 现有归档角色](https://github.com/ai-workspace-infra/playbooks/tree/99f5e9ce/roles/vhosts/victoria_archive)


## 总体架构

```text
生产探针 / OTel SDK
  │ HTTPS + Basic Auth · OTLP/HTTP
  ▼
obs-ingest.svc.plus · HK
  Fluxgate → vmauth → Victoria Archive 接收器
                            │
                      归档文件系统 → S3
                            │
obs-archive.svc.plus · HK 私网（规划）
  │ 只读列举、下载与完整性校验
  ▼
Home-Lab 增量导入
  ├─ VictoriaMetrics  指标计算与查询
  ├─ VictoriaLogs     日志计算与查询
  └─ VictoriaTraces   链路计算与查询
           │ 集群内 Service
           ▼
observability.svc.plus · Grafana
```

## 域名与身份

| 名称 | 域名 | 位置 | 作用 |
| --- | --- | --- | --- |
| 可观测数据网关 | `obs-ingest.svc.plus` | HK | 接收标准 OTLP/HTTP 三信号 |
| 可观测数据归档 | `obs-archive.svc.plus` | HK 私网 | 归档批次只读列举和下载 |
| 可观测性控制台 | `observability.svc.plus` | Home-Lab | Grafana 用户入口 |

生产写入凭据来源为 Vault KV `kv/prod/services/observability/obs-ingest-writer`，包含 `username` 和 `password`。采集写入和归档读取采用独立身份。业务、系统管理及审计身份按三权分立实施，授予必要的最小权限。

标准客户端设置 `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`，指标、日志、链路依次发送 `/ingest/otlp/v1/metrics`、`/ingest/otlp/v1/logs` 和 `/ingest/otlp/v1/traces`。Fluxgate 提供 TLS，vmauth 执行 Basic Auth，归档接收器在持久化批次后确认请求。

## 接入、存储和计算边界

香港网关保存原始 OTLP 批次及其协议元数据、长度和 SHA-256。采集侧使用有界持久队列和重试，监控失败及溢出。现有 Vector 主机保留采集源，通过本机转换链将指标和日志送入网关。应用链路通过 OTLP 接入。

当前 HK 使用 AWS S3 东京区 `ap-northeast-1` 的 S3FS 挂载，bucket `sit-victoria-archive` 挂载在 `/srv/victoria_archive`。该既有 bucket 继续由 S3FS 使用。JuiceFS 是独立的目标存储阶段，使用独立 bucket 或前缀，元数据存于 HK 本地 SQLite。计划使用 `--cache-dir=memory --cache-size=64 --buffer-size=64` 并关闭 writeback。内存与持久性以实际测试为准。

归档只读 API 只发布完整批次，支持按信号分页、稳定游标和下载，允许发现迟到批次。Home-Lab 按信号执行列举、下载、长度及 SHA-256 校验、导入和进度持久化。目标确认后推进进度，并处理重试与应答丢失引起的重复。Victoria 三引擎仍需在线数据及索引存储，在线保留期以实际容量决定。

## 实施进度与验收边界

| 项目 | 状态 | 证据与待办 |
| --- | --- | --- |
| OTLP 网关 | 已运行 | 公网三信号认证写入及匿名拒绝已验证 |
| HK、JP01–JP05、US01 节点 | 已接入 | 指标和日志归档批次已回读及校验 |
| PROD K3s | 已接入 | 集群 Collector 的测试指标和日志已归档回读 |
| PH 节点 | 未完成 | SSH 握手超时，待连通后按批次实施 |
| JuiceFS | 规划 | 挂载保护、断链、重启及 SQLite 恢复待验证 |
| 归档只读接口 | 规划 | 列举、下载、访问拒绝和完整性待验证 |
| Home-Lab 持续增量导入 | 规划 | 断点续跑、迟到数据、重复处理与积压监控待验证 |
| Grafana 端到端 | 未验收 | 需验证三信号导入后可经既有数据源查询 |

Playbooks 接入和后续批处理见 [PR #1094](https://github.com/ai-workspace-infra/playbooks/pull/1094)、[PR #1095](https://github.com/ai-workspace-infra/playbooks/pull/1095) 与 [PR #1096](https://github.com/ai-workspace-infra/playbooks/pull/1096)。VictoriaStack OTLP metrics 支持见 [PR #5](https://github.com/ai-workspace-infra/VictoriaStack/pull/5)。生产 K3s 采集配置见 [GitOps PR #1121](https://github.com/ai-workspace-infra/gitops/pull/1121)。

## 实施顺序

1. 以现有采集数据逐节点验证接收和归档，保留断连队列和明确的恢复路径。
2. 独立验证 JuiceFS、S3 访问、SQLite 一致性备份与恢复，再逐服务切换。
3. 交付私网只读接口和 Home-Lab 持续增量导入，覆盖权限拒绝、重启续跑、重复投递与迟到数据。
4. 保留 Grafana 数据源 UID，在面板查回三信号。记录写入、归档、导入、查询四个环节的时间及结果。

迁移期间保留现有数据和服务回退能力。切换后的新数据需定义补导或回放路径。生产变更按固定版本、主机身份及实际运行证据验收。
