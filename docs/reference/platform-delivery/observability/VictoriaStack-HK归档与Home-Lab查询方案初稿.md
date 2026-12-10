# VictoriaStack 香港归档与 Home-Lab 查询方案

状态：初稿。更新日期：2026-12-10。

本方案延续[远端 S3 归档网关与存算分离规划](./VictoriaStack-远端S3归档网关与存算分离规划.md)，明确三个域名、归档协议和增量导入流程。香港节点负责遥测接收与长期归档，Home-Lab 运行 Grafana 和 VictoriaMetrics、VictoriaLogs、VictoriaTraces，承担在线查询与分析。

| 域名 | 服务 | 部署位置 |
| --- | --- | --- |
| `obs-ingest.svc.plus` | 可观测数据网关。HTTPS + Basic Auth，接收 OTLP/HTTP | HK |
| `obs-archive.svc.plus` | 可观测数据归档。通过独立只读凭据列举和下载批次 | HK 私网 |
| `observability.svc.plus` | 可观测性控制台。Grafana 通过集群内 Service 查询三引擎 | Home-Lab |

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

VictoriaStack 负责接收器、读取接口和导入逻辑。Playbooks 负责 HK 服务、Fluxgate、vmauth 与 JuiceFS 生命周期。GitOps 负责 Home-Lab 导入任务、Victoria 在线卷和 Grafana 数据源。三个域名及运行链路均待部署验收。

- [VictoriaStack 现有归档服务与回放](https://github.com/ai-workspace-infra/VictoriaStack/tree/e197039/deployment/victoria-archive)
- [Playbooks 现有归档角色](https://github.com/ai-workspace-infra/playbooks/tree/99f5e9ce/roles/vhosts/victoria_archive)
