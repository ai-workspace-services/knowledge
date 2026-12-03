# VictoriaStack PH 交接与执行记录

关联 [规划 PR #441](https://github.com/ai-workspace-services/knowledge/pull/441) 和 [归档网关候选 PR #1](https://github.com/ai-workspace-infra/VictoriaStack/pull/1)。拓扑、协议和总体放行条件见 [PH 数据网关与 S3 归档规划](VictoriaStack-PH数据网关与S3归档规划.md)。

## Handoff

| 项目 | 当前状态 |
| --- | --- |
| PH | `ph-xconnect.svc.plus` 上 Fluxgate 运行中。S3FS 已挂载，归档网关和 vmauth 尚未运行。 |
| 归档存储 | AWS S3 桶 `sit-victoria-archive` 位于 `ap-northeast-1`，挂载到 `/srv/victoria_archive`。systemd 单元已启用，临时空间上限为 160 MiB。 |
| 写入身份 | `victoria-archive` 为非登录系统账号。PH 使用专用 IAM 身份 `ph-victoria-archive-sts`，签发仅限归档桶的 1 小时会话。引导凭据由 systemd-creds 使用 PH 主机密钥加密。 |
| 续期配置 | 挂载单元为 `srv-victoria_archive.mount`，S3FS 通过凭据插件在请求时刷新临近到期的会话。刷新日志标签为 `victoria-archive-sts`，记录签发事件和有效期。PH 上当前续期组件仍需纳入可重建的交付声明。 |
| SIT 查询端 | `10.67.0.5` 上的 VictoriaMetrics、VictoriaLogs、VictoriaTraces 和 Grafana 保留在线查询职责。归档小流量双写待验收。 |

## 执行记录

| 日期（北京时间） | 动作 | 结果 |
| --- | --- | --- |
| 2026-11-29 | 提交设计方案 | [Knowledge #441](https://github.com/ai-workspace-services/knowledge/pull/441) 已合并。记录实时写入、S3 归档和历史回放两条路径。 |
| 2026-11-30 | 验证隔离链路 | Fluxgate、vmauth、S3FS 和三个 Victoria 引擎已用隔离样本串联。指标、日志和链路写入后可读回并查询，匿名写入和归档身份查询均被拒绝。 |
| 2026-11-30 | 挂载真实 S3 | PH 服务账号写入 `_canary/ph-20261130T111240-059d4458dd7d.batch`。通过 S3 API 独立读回 376 字节，文件 SHA-256 和归档载荷校验通过。 |
| 2026-11-30 | 启用凭据续期 | 缩短会话的隔离测试在同一个 FUSE 挂载上签发 10 次。正式挂载切换到 1 小时会话，开机挂载单元已启用。正式环境服务账号写入并读回 `_canary/renewal-36fc4268f277426eb6e514362a71a3c7`。 |
| 2026-11-30 | 在线复核 | S3FS 为 `active` 且已启用，Fluxgate 为 `active`，续期样本可访问。签发日志确认正式 1 小时会话已发放。网关和 vmauth 为 `inactive`，候选 PR #1 仍开放。 |

## To process

| 顺序 | 待办 | 放行凭证 |
| --- | --- | --- |
| 1 | 将 PH 的续期组件、构建输入、systemd 配置和主机凭据注入纳入可重建的交付路径。 | 从固定版本复建。验证开机挂载和正常 1 小时会话跨续期窗口后仍可写入。当前已完成隔离加速续期演练，整机重启和正式续期窗口待验收。 |
| 2 | 发布并部署归档网关与 vmauth，给 SIT 接收身份注入独立凭据。 | 两个服务运行，Fluxgate 上归档路径 TLS 验证通过，匿名写入和查询被拒。既有 Fluxgate 路径通过回归。 |
| 3 | 从 `10.67.0.5` 发送三类标记样本。 | 三类对象在真实 S3 中独立读回并校验，在隔离 Victoria 实例中回放并查到。 |
| 4 | 启用 SIT 小流量双写并观察。 | 归档队列、上传错误和在线查询都达到预期。Grafana 保留现有面板 UID 与数据源。回退时停用 PH 归档目标，保留已归档对象及在线链路。 |

每完成一步，在执行记录追加日期、环境、版本和可核对的结果。记录密钥引用和脱敏状态，凭据由运行时注入。

## 2026-11-30 全套 SIT 替代推进

- 续期组件、编译入口和挂载单元模板已提交到 [VictoriaStack PR #1](https://github.com/ai-workspace-infra/VictoriaStack/pull/1)，提交 `dc112a6`。C 和 Python 语法校验及 Go 测试通过。仍需把构建制品和主机安装步骤接入固定版本交付，并验证干净主机重建。
- `10.67.0.5` 当前有 9 个 Ready HelmRelease。Accounts、Billing、Console、4 个 MCP Deployment 和两个 Grafana Deployment 均为 1/1。DataKit 保持 0 副本。Traefik Service 声明外部 IP `10.67.0.5`，现有桌面继续监听 8090。业务 HTTPS、原 Grafana 面板 UID 和共享入口仍需逐项验收。
- 历史 `sit-k3s-v6.svc.plus` SSH 可达，但当前 kubeconfig 访问 Kubernetes API 被拒。源业务清单和调用方依赖仍需逐项对照。
- PH、JP01、JP02 公共 SSH 均可访问，实际域名拼写为 `xconnect`。三个现有 Gateway 各自使用 `10.66.0.1`、`10.68.0.1`、`10.67.0.1`。从 SIT 已验证 JP02 网关的私网 SSH，PH 和 JP01 的网关地址未走 SIT One 接口。后续需要 Zero 签发监控接入配置。One 和 Gateway 独立管理服务、状态目录、接口和路由。同机 One 不接入本机正在承载的同一网段。私网连通后逐节点验证监控端口。

**监控网络决策（2026-11-30）**
复用 `10.67.0.5` 所在的 `10.67` Gateway 网络。已核对 `jp-xconnect-gateway-01.svc.plus` 和 JP02 解析到同一主机，SIT 经 One 接口可达 JP02 的 `10.67.0.1:22`。PH 和 JP01 的 One 使用各自独立的设备身份、状态目录和客户端接口接入，保留现有 Gateway。JP02 用网关地址参与采集。三台的 Node Exporter 当前只监听环回。接入验收需要 Zero 一次性邀请、私网路由及监控样本证据。
