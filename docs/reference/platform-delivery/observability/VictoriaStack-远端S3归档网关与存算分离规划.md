# VictoriaStack 远端 S3 归档网关与存算分离规划

## 最小实施计划（2026-12-08）

先交付两条可独立验收的链路：Home-Lab 提供 Grafana 和 VictoriaStack 在线查询，HK 接收并将长期数据存入 S3。Grafana 近期查询走计算节点的 Victoria 服务；历史查询由计算节点按需从 S3 下载并回放到隔离实例。现有归档服务的 HTTP 接口接受遥测写入，不能作为 Grafana 数据源。

| 域名 | 私网解析目标 | 交付范围 |
| --- | --- | --- |
| `observability.svc.plus` | Home-Lab 的 One IP `10.67.0.7` | Grafana 展示和分析入口，Windows 转发至 WSL2/K3s Ingress，证书覆盖此域名。 |
| `victoria-archive.svc.plus` | `hk-xconnect-01.svc.plus` 的实际 One IP，部署前确认 | 指标、日志、链路归档写入。HK 复用 Fluxgate 443，按 Host/SNI 路由到本机 vmauth 和归档服务。恢复任务以独立只读身份直接访问 S3。 |
| `victoria-data.svc.plus` | 可选的 Home-Lab 私网查询入口 `10.67.0.7` | 如有跨集群查询客户端，由 Home-Lab 的 Ingress 和 vmauth 路由到本机 Victoria 查询服务。Grafana 同集群部署时直接使用 Kubernetes Service，首轮无需发布此域名。 |

两个拟上线记录都使用 XConnect 可见的私网 DNS，分别从用户设备和 WSL Pod 核对。若 `observability.svc.plus` 仍服务公网用户或旧采集端，先确认调用方并保留兼容路由，或逐个迁移其地址。有公网访问需求时，由独立可达的公网入口转发。对外解析的变更单独验收。

| 顺序 | 最小动作 | 放行证据与回退 |
| --- | --- | --- |
| 1. 固定基线 | 导出旧 Grafana 的 23 个 Dashboard 定义、文件夹和数据源配置，记录 UID 和旧入口。盘点 `observability.svc.plus` 现有查询、写入路径及调用方。 | 备份可读且能恢复。用候选域名和固定地址测试，不依赖提前修改现网记录。 |
| 2. 打通计算入口 | 确认 Windows One、Debian/K3s 开机启动和 Windows `10.67.0.7:443` 到 WSL Ingress 的转发。复用候选 Flux 交付的 VictoriaStack 和 Grafana。 | 从 One 客户端验证 TLS 和 Grafana 登录。核对 23 个 Dashboard UID、文件夹、变量、查询与数据源 UID，并用新鲜样本验收实际出图。验证重启后入口可恢复。 |
| 3. 打通 HK 归档 | 从 WSL Pod 验证 HK One 地址可达。复用既有归档候选和 Fluxgate，先在隔离 S3 前缀接入指标、日志、链路各一组可追踪样本。 | 确认有权限的写入成功、未授权请求被拒绝、独立读取方能从 S3 校验对象。确认挂载或 S3 失败时上游可重试、在线查询保持可用、HK 根盘没有遥测数据回落，短期凭据能续期。 |
| 4. 验收历史查询 | 由计算节点下载并回放一个小时间窗到隔离 Victoria 实例，通过临时 Grafana 数据源查询。 | 三类信号均保留原始事件时间，能按标签、日志标记或 trace ID 找回样本。记录恢复耗时和对象清单。在线 Dashboard 继续使用原数据源 UID。 |
| 5. 分批切换 | 先为现有采集端逐类接入独立的 HK 归档目标并保留在线写入，后将 One 私网中的 `observability.svc.plus` 指向 `10.67.0.7`。 | 验证实际访问命中新 Grafana，三类实时写入与归档继续正常。显示入口异常时恢复旧记录；归档异常时撤回相应写入目标并保留队列和桶对象。旧 SIT 保留为回退入口。 |

## Grafana 数据源与计算位置

指标、日志、链路的查询引擎和 Grafana 全部部署在 Home-Lab。Grafana 通过集群内 Service 访问在线 VictoriaMetrics、VictoriaLogs、VictoriaTraces，保留已有插件类型、数据源 UID、默认项及别名。用运行中的 Service 和实际 Grafana provisioning 确认地址，尤其核对链路插件现用的 Jaeger 或 Tempo 查询协议。

| 信号 | 在线数据源 | 历史数据源 |
| --- | --- | --- |
| 指标 | Home-Lab VictoriaMetrics 的 Prometheus 兼容查询接口，沿用现有指标插件配置 | 同协议的本地隔离恢复实例，独立 UID |
| 日志 | Home-Lab VictoriaLogs 的查询接口，沿用 VictoriaLogs 插件配置 | 同协议的本地隔离恢复实例，独立 UID |
| 链路 | Home-Lab VictoriaTraces 的查询接口，沿用现有 Jaeger 或 Tempo 插件配置 | 同协议的本地隔离恢复实例，独立 UID |

采集端向在线库和 HK 归档分别写入。Grafana 使用在线库出图。查看历史时，在 Home-Lab 触发按时间窗的恢复任务，用独立只读身份直接从 S3 下载对象，校验并保留原始事件时间回放到本地隔离实例，再于 Grafana Explore 或复用面板的副本选择相应历史数据源。历史恢复使用有上限的本地卷和清理期限，回放清单记录对象键及校验值以控制重复导入。在线面板的数据源 UID 保持稳定。HK 的 `victoria-archive.svc.plus` 只供采集端写入，其停机可影响归档进度，近期查询仍由本地引擎提供。

如确需把在线持久化也迁到 HK，可另行验证 Home-Lab 的 `vmselect`、`vlselect`、`vtselect` 与 HK 的 storage 组件。上游 storage 组件仍负责索引、读盘及部分筛选或查询处理，使用受支持的文件系统。这个模式无法满足 HK 仅使用 S3FS 且全部查询处理留在 Home-Lab 的约束。若需要对象存储上的历史数据即时查询，应单独交付和验证由 Home-Lab 运行的对象读取、索引和查询后端。 [VictoriaStack 存储](https://docs.victoriametrics.com/victoriastack/quick-start/#retention-and-storage) · [VictoriaMetrics 集群](https://docs.victoriametrics.com/victoriametrics/cluster-victoriametrics/#architecture-overview) · [VictoriaLogs 集群](https://docs.victoriametrics.com/victorialogs/cluster/#architecture) · [VictoriaTraces 集群](https://docs.victoriametrics.com/victoriatraces/cluster/#architecture)

## 目标

将 `sit-k3s-v6.svc.plus` 的工作负载分阶段迁移到 `Home-Lab-windows` 的 WSL2 + Debian + K3s。Windows/WSL 负责 SIT 计算、Grafana、VictoriaStack 在线查询及近期保留窗口；`hk-xconnect-01.svc.plus` 仅作为远端归档接收节点，通过 S3FS 把指标、日志和链路的原始请求批次写入专用 S3 前缀。其他 SIT 业务数据允许重建，Grafana 仪表盘定义必须完整保留。

独立归档入口使用 One 私网域名 `victoria-archive.svc.plus`，与 HK 节点现有域名区分开。它复用同一主机上 Fluxgate 的现有 443 listener，通过独立 Host/SNI 路由到本机 vmauth。候选 `deployment/victoria-archive/fluxgate-site.conf.example` 是 Fluxgate 所支持的 Caddyfile-compatible site fragment；应安装到 `/etc/fluxgate/conf.d/`，由现有 `/etc/fluxgate/Fluxgatefile` import。TLS 证书和私钥文件路径由证书 owner 交付，证书 SAN 必须覆盖该 hostname，后端只代理到 `127.0.0.1:18427`。先用目标 Fluxgate 版本执行 `fluxgate validate --strict-gitops --offline --config /etc/fluxgate/Fluxgatefile`，再通过 `fluxgate reload` 热加载。客户端直接使用归档 API 路径，不添加 URL 前缀。DNS、证书、Vault、Fluxgate 和主机配置均须按各自 owner 单独交付；本文件仅定义目标状态和验收门槛（[Fluxgate 配置示例](https://github.com/ai-workspace-xstream/fluxgate)）。

## 必须遵守的存储语义

VictoriaMetrics、VictoriaLogs 和 VictoriaTraces 的在线数据库依赖本地文件系统目录及各自索引。VictoriaStack 当前没有 S3 历史数据分层：官方文档说明 S3/GCS 用于备份，数据仍由本地盘承载；VictoriaTraces 的集群模式仍由 `vtstorage` 节点存储。不能把 S3FS 挂载目录用作任一引擎的 `-storageDataPath`，也不能把 vmauth 当作 S3 查询引擎。 [VictoriaStack 存储](https://docs.victoriametrics.com/victoriastack/quick-start/#retention-and-storage) · [VictoriaMetrics 集群](https://docs.victoriametrics.com/cluster-victoriametrics/) · [VictoriaTraces 存储](https://docs.victoriametrics.com/victoriatraces/#storage) · [S3FS 限制](https://github.com/s3fs-fuse/s3fs-fuse#limitations)

HK 节点保存的是带校验信息的**原始上报批次**，不是 Victoria 原生数据库分片。Grafana 直接查询近期样本时走计算节点；查询更久的历史数据时，先从 S3 下载批次、校验并回放到隔离恢复实例或临时数据源，再查询。对象存储上的即时查询需要具备相应协议、索引和查询能力的后端，并单独做一致性和故障恢复验收。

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
| S3 | SIT 专用 bucket/prefix | 保存不可变批次对象；生命周期策略管理保留。当前 S3FS 短期身份按 bucket 限定 `GetBucketLocation`、`ListBucket`、`GetObject`、`PutObject`，不含 `DeleteObject`；归档 HTTP API 不提供对象读取、查询或删除接口。历史回放仍使用独立只读身份。 |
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

- S3FS 的临时目录放在有容量上限的 tmpfs，不放在 HK 根文件系统。当前 VictoriaStack 候选模板示例为 `160M`，既有隔离测试记录显示 S3FS 1.97 至少需要约 110 MB 可用空间；HK 主机的实际 s3fs 版本、内存和写入语义仍须现场核验。达到 tmpfs 上限时必须失败关闭，不得切换到根盘临时目录。这里的“远端归档不占系统盘”限定为遥测对象及其临时缓冲不回落根盘；归档二进制、systemd 配置和常规日志仍会使用系统盘。
- `victoria-archive` 使用独立系统账户，只能写自身归档路径；vmauth 在 loopback 上接收，Fluxgate 只代理专用 Host/SNI。系统管理员负责安装和权限，不作为服务运行用户。
- HK S3FS 短期身份仅作用于专用桶，并包含 S3FS 所需的 bucket 元数据/列举及对象读取、写入权限，不授予删除权限；接收 API 只实现写入，历史回放身份另行只读；审计身份独立且强制只读。若策略必须达到 AWS IAM 意义的严格 PutObject-only，需改用直接 S3 上传实现并另行验收，不能把当前 S3FS 配置描述成严格 write-only。短期凭据由主机侧安全机制续期，秘密不得放入 Git、Fluxgate 静态文件或日志。
- 候选代码通过 S3FS 挂载单元把 `/run/victoria_archive_cache` 指向限额 tmpfs，写入失败不确认成功。部署验收需直接观察挂载源、服务身份、根盘用量和 STS 续期结果。

## 域名及执行归属

| 工作 | Owner | 放行证据 |
| --- | --- | --- |
| `victoria-archive.svc.plus` 的 One 私网解析 | XConnect/DNS 权威控制面（先核实实际 owner） | Windows、WSL/K3s 两侧都解析到经验证的 One 地址；公共 DNS 未误改。 |
| HK Fluxgate Host/SNI 路由及 TLS | Playbooks 与证书/Vault owner | 把候选 `fluxgate-site.conf.example` 安装为 `/etc/fluxgate/conf.d/victoria-archive.svc.plus.conf`；用运行中的 Fluxgate 版本 validate 后 reload。证书 SAN、证书链和 Host/SNI 仍须用 `curl --resolve victoria-archive.svc.plus:443:<One IP>` 验证 vmauth upstream 和 Basic Auth；原有路由不变。 |
| vmauth、归档二进制、S3FS、tmpfs、systemd、凭据续期 | Playbooks | 非 root 运行；挂载重连和凭据续期成功；HK 根盘无归档写入。 |
| 采集端独立归档目标、Vault 引用及有界队列 | GitOps/Flux；凭据由 Vault/ESO 交付 | 固定 revision；指标/日志/链路均有授权成功与拒绝证据；Git 无秘密值。 |
| S3 桶/前缀、权限和生命周期 | IaC/对象存储 owner | 权限范围、生命周期、费用和恢复窗口经审阅；回放身份只读验证通过。 |
| 历史批次下载、完整性校验和回放 | Playbooks/观测恢复流程 owner | 隔离实例查询到正确事件时间；保留对象清单与校验结果。 |

## 分阶段验收

1. **冻结基线**：记录旧 SIT 服务、HelmRelease/Flux 状态、Ingress 与依赖；导出 Dashboard JSON、变量、数据源 UID 和文件夹。面板副本可离线恢复。
2. **验收 Windows/WSL 底座**：检查 WSL 2 4 vCPU/6 GiB、systemd、K3s Ready、独立 Pod/Service CIDR、系统 Pod 镜像拉取、磁盘、开机任务。任何需重启的检查必须避免反复重启，先保存事件证据。
3. **验收 One 网络**：确认 One 登录/加入成功，目标是 `net-jp-xconnect-01`；分别验证 Windows 与 WSL/K3s 到 HK One IP 的路由、DNS、MTU、443/TLS。Accelerate 不代表 One 私网，两个功能分开验收。
4. **部署计算端**：使用目标专用 Flux 源和最小 Vault 工作负载身份，按入口、ESO、存储、PostgreSQL、VictoriaStack、MCP、Web SaaS 的依赖逐批部署。当前目标配置为 4 vCPU/6 GiB；核验全量负载在此规格下实测可运行，不能以 Pod Ready 或 requests 代替容量证据。
5. **部署 HK 归档端**：只读盘点目标主机现有服务/端口/资源；先对隔离 S3 前缀部署，通过 One 私网域名、TLS、鉴权和拒绝测试后再接真实采集。
6. **端到端数据验收**：从 Windows 与 WSL/K3s 分别发送三类唯一标记，确认本地近期查询成功、HK 创建对象、独立只读身份下载校验成功、隔离实例回放可查询。S3 拒写或 One 中断时归档端不确认成功且在线查询正常。
7. **验收 Grafana 并灰度**：逐项核对 23 个 Dashboard UID、标题、面板查询、变量、数据源 UID、文件夹；新样本面板能出图。然后才逐域名切换，保留旧 SIT 回退入口。

## 当前交付记录与 To process（2026-12-06）

**已完成的候选/静态证据**

- VictoriaStack 源码候选位于 [PR #1](https://github.com/ai-workspace-infra/VictoriaStack/pull/1)，当前实现版本为 [ac4282d](https://github.com/ai-workspace-infra/VictoriaStack/commit/ac4282d)。它提供原始请求归档服务、vmauth/systemd/S3FS 模板、短期凭据续期辅助程序和按需回放工具；属于归档实现，不是 Victoria 三种数据库的原生 S3 tier。当前补充了独立 `victoria-archive.svc.plus` Fluxgate Host/SNI/TLS site fragment，S3FS 会话权限和目录已泛化为 SIT 归档用途。PR 描述记录了 S3FS 1.97/160 MiB 挂载、隔离 S3 fixture 读回和拒写测试；本轮在 head `ac4282d` 复跑 `go test ./...` 和 Linux/amd64 静态构建均通过。PR 当前没有 GitHub CI 检查结果，尚未合并，服务未部署。
- Mac 通过已保存的 IP 主机密钥对 HK 做最新只读盘点：Debian 13、1 vCPU/1.9 GiB RAM、40 GiB 根盘（当前余 36 GiB）；Fluxgate active 并监听 80/443。S3FS 未安装、无 S3FS 挂载、无归档/vmauth 服务，18427 未监听。`/run` 为 tmpfs，约 197 MiB 可用，满足候选 160 MiB 临时区的静态空间需求；实际挂载、S3 访问、One 私网连通、证书和凭据续期仍未验收。
- GitOps 候选 PR [#1095](https://github.com/ai-workspace-infra/gitops/pull/1095) 的目标 Flux 根入口和分阶段依赖已合并，随后由 PR [#1097](https://github.com/ai-workspace-infra/gitops/pull/1097) 修正并保留现有 Secret Kustomization 名称；目标集群当前已固定到 Git revision `fea0da7d212cf9c366e415f5df417afeb520abb4`。按固定 OCI digest 及 chart 版本渲染后，已声明的稳态工作负载 requests 合计为 `1070m CPU / 3248Mi RAM`，limits 合计 `3950m CPU / 5184Mi RAM`。ESO 三组件无 requests/limits，VPA 三组件无 limits，初始化 Job、K3s、Flux 及系统开销不在合计中；DataKit 为 0 副本。此静态值不能证明 4 vCPU/6 GiB 全量运行可行。
- 对比旧 SIT 和候选 Grafana ConfigMap 内的 JSON：两边各 23 份，UID 无缺失/多余，规范化 JSON 完全相同。此项证明定义副本一致，不证明候选 Grafana 已部署或运行。

**待处理**

1. Windows/WSL 基线只读复核：Debian 12 WSL2 systemd 与 K3s 运行，节点 Ready；`cluster-cidr=10.44.0.0/16`、`service-cidr=10.45.0.0/16`，不与旧集群网段重叠。Windows 可见 `xconnect-one.exe` 进程，但 `xconnect-one` 服务不存在、无 One 网卡/专用路由，默认路由经 WLAN；WSL 无 One CLI/unit，去 One IP 的路由仍走 WSL 默认网关。WSL 对 `10.67.0.5:443` 的 TCP 连接超时。此路由与单端口探测都不能证明隧道握手或目标全量不可达，当前无 One 连通证据。Windows CLI `status` 返回通用 exit 1，因实际 state-dir 未确认未作状态推断。
2. Windows 最近一次启动时间记录为 2026-12-05 22:57；此前 22:51、22:57 重启由本任务的验证操作触发，21:52 的重启触发源仍未确认。当前不以反复重启做验收；需另行取得稳定开机启动证据。
3. Playbooks bootstrap PR [#1076](https://github.com/ai-workspace-infra/playbooks/pull/1076) 已增加 Debian/APT 支持，但 GitHub `layout` 检查被 PR 基线上已有的 `roles/gitea_mirror`、`roles/k6-performance` 目录失败阻断，未合并、未在 WSL 安装 Ansible/Git。Playbooks owner 需处理基线后才能走合并和本机 bootstrap。
4. Playbooks owner 已完成 HK 只读盘点；待可信短期身份/凭据及 S3 bucket contract 准备好后，再部署归档 systemd、vmauth、S3FS 限额 tmpfs 和凭据续期。独立 Host/SNI 片段已通过目标 Fluxgate v0.2.0 CLI 的离线严格校验，但证书文件尚不存在；部署时先验收 TLS 与 route，再保留既有 Fluxgate/业务及回退状态。
5. Vault/S3 owner 准备专用 S3FS 短期身份、只读回放和审计身份及 SIT bucket/prefix/lifecycle；不复用全局 root Vault 身份。
6. GitOps owner 在凭据及 One 网络门槛就绪后，为三类采集添加独立远端目标和有界持久队列，先发隔离标记样本。
7. 验证 4 vCPU/6 GiB 是否承载全量目标负载。当前 WSL 实测可用内存约 `5.8Gi`，K3s 节点为 `Ready`；Flux 已固定到 revision `fea0da7d212cf9c366e415f5df417afeb520abb4`。候选静态 requests 为 `1070m CPU / 3248Mi RAM`，但 ESO 无 requests，且 K3s/Flux 和系统开销、初始化峰值及稳态 RSS 尚未纳入。当前只有基础平台负载，不能据此宣称全栈容量通过；业务负载部署后采集峰值、重启/OOM 和稳定运行数据再验收，缺证据时不切入口。
8. 旧集群 live API 当前 SSH 查询返回 Unauthorized；需由独立审计身份取得只读 Flux/工作负载基线，再按阶段部署和验收。
9. 回放历史批次后验证旧 23 个面板定义和新鲜样本，随后才讨论 DNS、入口交接或下线旧集群。

**当前状态（2026-12-06 复核）：** Windows `.wslconfig` 为 4 vCPU/6 GiB（另有 1 GiB swap），Debian 12 WSL2 的 K3s 单节点 `win-jf51vj5qgu1` 为 `Ready`，Pod/Service CIDR 分别为 `10.44.0.0/16`、`10.45.0.0/16`。Flux source 已取到 revision `fea0da7d212cf9c366e415f5df417afeb520abb4`；基础、VPA Kustomization 已 Ready/Healthy。Flux、ESO、Traefik、VPA 与 kube-system 基础 Pod 共 13 个 `Running`，另有 1 个安装 Job `Completed`。目标 `sit-homelab-secrets` Kustomization 因 Vault JWT 登录问题保持 `suspend: true`，其 28 项 inventory 仍存在；业务 SecretStore/ExternalSecret 与业务 HelmRelease 尚未完成部署验收。Windows C 盘剩余约 3.0 GiB。HK 最新只读盘点确认 Fluxgate 现有 80/443 listener、无 S3FS 和归档 listener；PR #1 的 Go 单测与 Linux/amd64 构建通过但未合并。One 私网路由、TLS、三类新鲜遥测、Grafana 运行时面板核对和入口切换均未通过。

**Vault/Flux 根因复核与修复候选：** WSL 侧 ESO 当前 11 个 `SecretStore` 均为 `InvalidProviderConfig`，对应 `ExternalSecret` 未同步。只读 Vault 检查确认 GitOps 引用的 JWT auth mount 不存在；实际 replacement mount 的 issuer 与目标 K3s issuer 相同，11 个 reader role 的 ServiceAccount subject、audience、只读 policy 和 10 分钟 TTL 与声明相符。所需 11 个 KV 记录的 metadata 存在；没有读取或修改任何秘密值。PR [#1098](https://github.com/ai-workspace-infra/gitops/pull/1098) 修正 auth mount 引用，统一候选 root/source 与目标正在使用的 `sit-homelab-*` Flux 对象及依赖，并从候选 root 排除包含旧 SIT `root` cluster-admin 绑定的共享身份清单。PR 的 YAML-only、gitleaks 检查已通过；目标分支要求一位人工审批，当前 PR 尚未合并，变更尚未应用到集群。

**目标 SSH 状态：** 本轮 Mac 到 Windows 的 ICMP 和 TCP/22 探测成功，但多次 SSH banner 握手超时；尚未取得新的 Windows/WSL/K3s 状态，期间没有重启主机或更改目标服务。PR 合并并恢复 SSH 后，先应用受 Git 管理的 candidate root，验证 SecretStore/ExternalSecret Ready，再让依赖阶段按序启动；若 Vault 验证失败则暂停后续阶段。

## 参考

- [SIT-K3S-V6 换机重部署与 DNS 切换手册](../clusters/sit-k3s-v6/SIT-K3S-V6-换机重部署与DNS切换手册.md)
- [Grafana 面板丢失排查与恢复规划](Grafana面板丢失排查与恢复规划.md)
- [VictoriaStack 归档候选源码](https://github.com/ai-workspace-infra/VictoriaStack/tree/ac4282d/deployment/victoria-archive)
