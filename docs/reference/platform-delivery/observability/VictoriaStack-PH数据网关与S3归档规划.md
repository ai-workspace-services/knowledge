# VictoriaStack 远端 S3 归档网关与存算分离规划

## 目标

将 `sit-k3s-v6.svc.plus` 的工作负载分阶段迁移到 `Home-Lab-windows` 的 WSL2 + Debian + K3s。Windows/WSL 负责 SIT 计算、Grafana、VictoriaStack 在线查询及近期保留窗口；`hk-xconnect-01.svc.plus` 仅作为远端归档接收节点，通过 S3FS 把指标、日志和链路的原始请求批次写入专用 S3 前缀。其他 SIT 业务数据允许重建，Grafana 仪表盘定义必须完整保留。

独立归档入口建议使用 One 私网域名 `victoria-archive.svc.plus`，与 HK 节点现有域名区分开。它复用同一主机上的 Fluxgate HTTPS 监听器，通过独立 Host/SNI 路由到本机 vmauth。DNS、证书、Vault、Fluxgate 和主机配置均须按各自 owner 单独交付；本文件仅定义目标状态和验收门槛。

## 必须遵守的存储语义

VictoriaMetrics、VictoriaLogs 和 VictoriaTraces 的在线数据库依赖本地文件系统目录及各自索引。VictoriaStack 当前没有 S3 历史数据分层：官方文档说明 S3/GCS 用于备份，数据仍由本地盘承载；VictoriaTraces 的集群模式仍由 `vtstorage` 节点存储。不能把 S3FS 挂载目录用作任一引擎的 `-storageDataPath`，也不能把 vmauth 当作 S3 查询引擎。 [VictoriaStack 存储](https://docs.victoriametrics.com/victoriastack/quick-start/#retention-and-storage) · [VictoriaMetrics 集群](https://docs.victoriametrics.com/cluster-victoriametrics/) · [VictoriaTraces 存储](https://docs.victoriametrics.com/victoriatraces/#storage) · [S3FS 限制](https://github.com/s3fs-fuse/s3fs-fuse#limitations)

HK 节点保存的是带校验信息的**原始上报批次**，不是 Victoria 原生数据库分片。Grafana 直接查询近期样本时走计算节点；查询更久的历史数据时，先从 S3 下载批次、校验并回放到隔离恢复实例或临时数据源，再查询。若要让 Grafana 直接跨 S3 查询，仍需为三个引擎分别开发原生对象存储及索引/查询能力，并单独做一致性和故障恢复验收。

## 组件与数据流

```mermaid
flowchart LR
    subgraph Compute["Home-Lab-windows · WSL2 / K3s"]
      C["vmagent / Vector / OTel"] --> Q["VictoriaMetrics / Logs / Traces"]
      G["Grafana"] --> Q
      C -->|TLS + 独立凭据 + 有界持久队列| X["XConnect-One 私网"]
    end
    X -->|victoria-archive.svc.plus| F["HK Fluxgate"]
    F --> A["HK vmauth · loopback"]
    A --> W["victoria-archive · 非 root"]
    W --> M["S3FS · 受限 tmpfs"]
    M --> S[("SIT 专用 S3 前缀")]
    S -->|按需下载、校验、回放| R["隔离恢复实例 / 查询节点"]
```

| 位置 | 组件 | 职责 |
| --- | --- | --- |
| Home-Lab WSL2/K3s | vmagent、Vector、OTel Collector、VictoriaStack、Grafana | 采集三类信号，写入近期在线库；分别向归档目标发送批次；保留现有 Dashboard 定义。近期在线数据使用本地文件系统持久卷，不使用 S3FS。 |
| HK `hk-xconnect-01.svc.plus` | 现有 Fluxgate + 新 Host/SNI、vmauth、归档 systemd 服务、S3FS | 只校验授权、接收并归档请求；vmauth 仅监听 loopback；归档服务以无登录非 root 用户运行。复用 443，不覆盖既有服务/端口。 |
| S3 | SIT 专用 bucket/prefix | 保存不可变批次对象；生命周期策略管理保留；在线服务不具备删除归档数据的权限。 |
| 恢复计算节点 | 下载/校验/回放工具与隔离 Victoria 实例 | 按需恢复历史时间段；避免直接覆盖在线库或污染当前 Grafana 数据源。 |

## 上报、队列与归档格式

采集端对在线库和归档端采用独立写入链路、独立认证及互不阻塞的持久队列。HK 或 S3 不可用时，在线查询继续工作；归档队列限制磁盘预算、保留期限、重试间隔和背压。WSL 的虚拟磁盘仍占 Windows 主机盘，因此远端不占系统盘不代表发送端队列不占空间。

| 信号 | 归档接收路径 | 上报格式 |
| --- | --- | --- |
| 指标 | `/api/v1/write` | Prometheus Remote Write v1；试点显式设置 `forcePromProto`。 |
| 日志 | `/insert/jsonline` | JSON Lines，可 gzip。 |
| 链路 | `/v1/traces` | OTLP/HTTP，可 gzip。若有 OTLP 日志源，可单独使用 `/v1/logs`。 |

归档对象键按 `<signal>/YYYY/MM/DD/HH/<接收时间>-<随机ID>.batch` 生成，时间使用 UTC。对象内容包含协议路径、允许回放的请求头、原始请求体长度及 SHA-256，不包含入口认证头。成功响应必须等到对象写入、`fsync` 和关闭完成；存储失败返回可重试错误，不得回落到 HK 根盘。超时重试可能产生重复批次，恢复流程应记录已导入对象键和校验值。

## 远端系统盘、身份与凭据

- S3FS 的临时目录放在有容量上限的 tmpfs，不放在 HK 根文件系统。当前 VictoriaStack 候选模板示例为 `160M`，既有隔离测试记录显示 S3FS 1.97 至少需要约 110 MB 可用空间；HK 主机的实际 s3fs 版本、内存和写入语义仍须现场核验。达到 tmpfs 上限时必须失败关闭，不得切换到根盘临时目录。
- `victoria-archive` 使用独立系统账户，只能写自身归档路径；vmauth 在 loopback 上接收，Fluxgate 只代理专用 Host/SNI。系统管理员负责安装和权限，不作为服务运行用户。
- HK S3 写入身份仅授予专用桶/前缀上传所需权限；历史回放身份只读；审计身份独立且强制只读。短期凭据由主机侧安全机制续期，秘密不得放入 Git、Fluxgate 静态文件或日志。
- 候选代码通过 S3FS 挂载单元把 `/run/victoria_archive_cache` 指向限额 tmpfs，写入失败不确认成功。部署验收需直接观察挂载源、服务身份、根盘用量和 STS 续期结果。

## 域名及执行归属

| 工作 | Owner | 放行证据 |
| --- | --- | --- |
| `victoria-archive.svc.plus` 的 One 私网解析 | XConnect/DNS 权威控制面（先核实实际 owner） | Windows、WSL/K3s 两侧都解析到经验证的 One 地址；公共 DNS 未误改。 |
| HK Fluxgate Host/SNI 路由及 TLS | Playbooks 与证书/Vault owner | `curl --resolve` 验证 SAN、证书链和 vmauth upstream；原有路由不变。 |
| vmauth、归档二进制、S3FS、tmpfs、systemd、凭据续期 | Playbooks | 非 root 运行；挂载重连和凭据续期成功；HK 根盘无归档写入。 |
| 采集端独立归档目标、Vault 引用及有界队列 | GitOps/Flux；凭据由 Vault/ESO 交付 | 固定 revision；指标/日志/链路均有授权成功与拒绝证据；Git 无秘密值。 |
| S3 桶/前缀、权限和生命周期 | IaC/对象存储 owner | 权限范围、生命周期、费用和恢复窗口经审阅；回放身份只读验证通过。 |
| 历史批次下载、完整性校验和回放 | Playbooks/观测恢复流程 owner | 隔离实例查询到正确事件时间；保留对象清单与校验结果。 |

## 分阶段验收

1. **冻结基线**：记录旧 SIT 服务、HelmRelease/Flux 状态、Ingress 与依赖；导出 Dashboard JSON、变量、数据源 UID 和文件夹。面板副本可离线恢复。
2. **验收 Windows/WSL 底座**：检查 WSL 2 vCPU/4 GiB、systemd、K3s Ready、独立 Pod/Service CIDR、系统 Pod 镜像拉取、磁盘、开机任务。任何需重启的检查必须避免反复重启，先保存事件证据。
3. **验收 One 网络**：确认 One 登录/加入成功，目标是 `net-jp-xconnect-01`；分别验证 Windows 与 WSL/K3s 到 HK One IP 的路由、DNS、MTU、443/TLS。Accelerate 不代表 One 私网，两个功能分开验收。
4. **部署计算端**：使用目标专用 Flux 源和最小 Vault 工作负载身份，按入口、ESO、存储、PostgreSQL、VictoriaStack、MCP、Web SaaS 的依赖逐批部署。核验全量负载在 2 vCPU/4 GiB 实测可运行；不能以 Pod Ready 或 requests 代替容量证据。
5. **部署 HK 归档端**：只读盘点目标主机现有服务/端口/资源；先对隔离 S3 前缀部署，通过 One 私网域名、TLS、鉴权和拒绝测试后再接真实采集。
6. **端到端数据验收**：从 Windows 与 WSL/K3s 分别发送三类唯一标记，确认本地近期查询成功、HK 创建对象、独立只读身份下载校验成功、隔离实例回放可查询。S3 拒写或 One 中断时归档端不确认成功且在线查询正常。
7. **验收 Grafana 并灰度**：逐项核对 23 个 Dashboard UID、标题、面板查询、变量、数据源 UID、文件夹；新样本面板能出图。然后才逐域名切换，保留旧 SIT 回退入口。

## 当前交付记录与 To process（2026-12-05）

**已完成的候选/静态证据**

- VictoriaStack 源码候选已在 [PR #1](https://github.com/ai-workspace-infra/VictoriaStack/pull/1) 提交，分支 `feature/ph-s3fs-archive` 当前 head 为 `dc112a6`。它提供原始请求归档服务、vmauth/systemd/S3FS 模板、短期凭据续期辅助程序和按需回放工具；属于归档实现，不是 Victoria 三种数据库的原生 S3 tier。PR 描述记录了 S3FS 1.97/160 MiB 挂载、隔离 S3 fixture 读回和拒写测试；代码未合并，本轮未部署。
- 本地隔离测试记录验证 S3FS 1.97 使用 160 MiB tmpfs 的挂载空间；HK 主机的实际版本和容量尚未核实。
- GitOps 候选 PR [#1095](https://github.com/ai-workspace-infra/gitops/pull/1095) 已拆分目标 Flux 根入口和阶段依赖；静态渲染通过，尚未合并或应用。
- 对比旧 SIT 和候选 Grafana ConfigMap 内的 JSON：两边各 23 份，UID 无缺失/多余，规范化 JSON 完全相同。此项证明定义副本一致，不证明候选 Grafana 已部署或运行。

**待处理**

1. XConnect owner 排查历史 One 加入错误 `signed_config_future`。本轮从 Windows SSH 会话只读调用 One `status` 返回 `device_credential_storage_unavailable`，无法由此确认桌面会话中的 One 状态；需在可访问设备凭据的会话确认登录/加入，再验证 Windows、WSL/K3s 到 HK 的路由、DNS、MTU 和 TLS。Accelerate 接口不能证明 One 私网已通。
2. Playbooks owner 在 HK 上做只读服务和资源盘点，再部署归档 systemd、vmauth、S3FS 限额 tmpfs 和凭据续期；保留现有 Fluxgate/业务及回退状态。
3. Vault/S3 owner 准备专用写入、只读回放、审计身份与 SIT bucket prefix/lifecycle；不复用全局 root Vault 身份。
4. GitOps owner 在凭据及 One 网络门槛就绪后，为三类采集添加独立远端目标和有界持久队列，先发隔离标记样本。
5. 解决旧 SIT 实测约 6.3 GiB 与目标 4 GiB 的容量差距，通过减载或远端归档后实测证明全量 SIT 可用；缺证据时不切入口。
6. 旧集群 live API 当前 SSH 查询返回 Unauthorized；需由独立审计身份取得只读 Flux/工作负载基线，再按阶段部署和验收。
7. 回放历史批次后验证旧 23 个面板定义和新鲜样本，随后才讨论 DNS、入口交接或下线旧集群。

**当前状态：** GitOps PR 和知识库文档处于候选阶段。没有连接或修改 HK 主机、S3、Vault、One DNS，也没有把候选业务部署到 Windows WSL；TLS、三类新鲜遥测、完整 Dashboard 运行及切换门槛均尚未通过。

## 参考

- [SIT-K3S-V6 换机重部署与 DNS 切换手册](../clusters/sit-k3s-v6/SIT-K3S-V6-换机重部署与DNS切换手册.md)
- [Grafana 面板丢失排查与恢复规划](Grafana面板丢失排查与恢复规划.md)
- [VictoriaStack 归档候选源码](https://github.com/ai-workspace-infra/VictoriaStack/tree/feature/ph-s3fs-archive/deployment/ph-s3fs)
