# 三组织仓库归类与迁移清单

清单取自 GitHub API，2026-12-21。当前为公开仓库快照，历史五个组织加新建 Products，共 110 个仓库。目标归类是初步建议，逐项核对代码及发布依赖后确定。

候选归属为 Shipyard 12、Products 73、Infra 17、待确认 8。

GitHub 仓库地址属于组织。各组织通过 Topics、README 导航和 Teams 归类。每个仓库逐一迁移并核对 Actions、OIDC、密钥、镜像、Release 和外部调用。fork 是否转移、归档或保留需单独评审。

## 推荐组织与产品目录

| 目标组织 | 逻辑目录 | 覆盖范围 |
| --- | --- | --- |
| Shipyard · shipyard-kit | Core、Portal、应用插件、内容与社区 | 身份与计费、产品门户、内容及版本分发。Core 先稳定契约，服务保留现有写入边界。 |
| Products · shipyard-products | XConnect、XWorkmate、Agentic Desktop、产品生态 | 三个首批客户端、产品控制面、Agent 应用及其插件。fork 单独标注来源。 |
| Infra · ai-workspace-infra | GitOps、IaC、Playbooks、Observability、网关 | 现有基础设施组织继续承接，Fluxgate 候选迁入此处。 |

逻辑目录通过组织首页、仓库 Topics 和按需设置的 Teams 呈现。仓库仍为独立仓库，单独维护分支、Issue、Release、Actions 和权限。

## 逐批迁移与验收

| 批次 | 代表仓库 | 门槛 |
| --- | --- | --- |
| 0 · 基线 | 全部仓库 | 记录仓库 ID、源和目标组织、默认分支、fork 上游、可见性、Release、密钥名称、Actions 与外部消费者。 |
| 1 · XConnect One | shipyard-products/xconnect-one | 已转移。新 OIDC 登录、R2 与 OSS 路径已验证。Distribution 通知密钥路径缺失，实际通知待验证。 |
| 2 · XConnect App | ai-workspace-xstream/xconnect-app | 一次只迁移一个。先核对 Vault OIDC、Apple / Android / Windows 签名、商店、分发、工作流调用和密钥作用范围。 |
| 3 · XWorkmate App | ai-workspace-lab/xworkmate-app | 按同样方式验证平台矩阵、版本分发及组织级 Actions 依赖。 |
| 4 · 其他产品服务 | 控制面、Bridge、任务编排、桌面项目与插件 | 按调用链与数据所有权分批，迁移前在目标组织核对同名仓库。 |
| 5 · Infra 与 fork | Fluxgate、观测组件和上游 fork | 核对镜像、依赖锁定、上游同步及部署引用，逐仓库选择迁移、保留或归档。 |
| 6 · 导航整合 | 组织主页、docs 与发布目录 | 在仓库迁移验收后调整主页、Logo、文档与索引，逐项解决重名。 |

初始 GitHub API 清单只证明调用方能看到的公开仓库。私有仓库、组织级密钥、应用安装、保护规则和外部系统引用需使用相应权限进一步核验。当前 CLI 对原组织级 Actions 密钥清单返回 403，因此不能据此判断依赖为空。

## 全量仓库

### Shipyard

| 当前仓库 | 默认分支 | 类型 | 状态 | 简述 |
| --- | --- | --- | --- | --- |
| [shipyard-kit/accounts](https://github.com/shipyard-kit/accounts) | main | own | 活跃 | Production-ready Account Service: Auth, MFA, and Agent Coordination. Core backbone of the svc.plus e |
| [shipyard-kit/billing-service](https://github.com/shipyard-kit/billing-service) | main | own | 活跃 | 待补充 |
| [shipyard-kit/content-service](https://github.com/shipyard-kit/content-service) | main | own | 活跃 | 待补充 |
| [shipyard-kit/distribution](https://github.com/shipyard-kit/distribution) | main | own | 活跃 | Unified multi-platform, multi-OS package repository engine for repo.svc.plus and cn-repo.svc.plus |
| [shipyard-kit/ebooks](https://github.com/shipyard-kit/ebooks) | main | own | 活跃 | XWork 电子书：Markdown 源 + 构建脚本，CI 构建 PDF |
| [shipyard-kit/edge-gateway](https://github.com/shipyard-kit/edge-gateway) | main | own | 活跃 | 待补充 |
| [shipyard-kit/frontend-router](https://github.com/shipyard-kit/frontend-router) | main | own | 活跃 | 待补充 |
| [shipyard-kit/knowledge](https://github.com/shipyard-kit/knowledge) | main | own | 活跃 | 云原生应用工坊的内容资产仓库，用于存放工程咨询、技术长文、随笔与 Workshop 文档。 |
| [shipyard-kit/marketing-email-service](https://github.com/shipyard-kit/marketing-email-service) | main | own | 活跃 | Standalone Go marketing, onboarding, and preference email microservice (VPS/K3s only) |
| [shipyard-kit/portal](https://github.com/shipyard-kit/portal) | main | own | 活跃 | The Open Cloud Control Panel for the Cloud Neutral Toolkit. Build "escape pods" to save your infrast |
| [shipyard-kit/portal-public-config](https://github.com/shipyard-kit/portal-public-config) | main | own | 活跃 | Dual-form public portal configuration microservice (Cloudflare Worker primary + Go cold-standby fall |
| [shipyard-kit/postgresql](https://github.com/shipyard-kit/postgresql) | main | fork | 活跃 | Production-ready PostgreSQL with vector search, Chinese tokenization, and message queue.  High-perfo |

### Products

| 当前仓库 | 默认分支 | 类型 | 状态 | 简述 |
| --- | --- | --- | --- | --- |
| [ai-desktop-lab/XDock](https://github.com/ai-desktop-lab/XDock) | main | own | 活跃 | Independent classic desktop dock for macOS 26+ and Linux GNOME, KDE Plasma, Xfce and DDE. Design sta |
| [ai-desktop-lab/XLaunch](https://github.com/ai-desktop-lab/XLaunch) | main | own | 活跃 | Classic amber AI launcher for macOS 26+ and Linux GNOME, KDE Plasma, Xfce and DDE. Cross-desktop cor |
| [ai-desktop-lab/cua](https://github.com/ai-desktop-lab/cua) | main | fork | 活跃 | Scale computer-use 2.0 with open-source drivers, cross-OS sandboxes, and benchmarks for training, ev |
| [ai-desktop-lab/ego-lite](https://github.com/ai-desktop-lab/ego-lite) | main | fork | 活跃 | The fastest browser for AI agents to run browser automation, built for sharing your logged-in browse |
| [ai-desktop-lab/grok-build-desktop](https://github.com/ai-desktop-lab/grok-build-desktop) | main | fork | 活跃 | Grok Build Desktop — a native desktop client for the official Grok Build CLI. Claude-Desktop-style c |
| [ai-desktop-lab/grok-build-vscode](https://github.com/ai-desktop-lab/grok-build-vscode) | main | fork | 活跃 | Grok Build Desktop (Windows, macOS) + GUI for Grok Build CLI (Grok 4.7; extensions for VS Code, Curs |
| [ai-desktop-lab/isobuilder](https://github.com/ai-desktop-lab/isobuilder) | master | own | 活跃 | 待补充 |
| [ai-desktop-lab/magpie](https://github.com/ai-desktop-lab/magpie) | main | fork | 活跃 | Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and us |
| [ai-desktop-lab/orca](https://github.com/ai-desktop-lab/orca) | main | fork | 活跃 | Orca lets you run a fleet of bots with your own subscription (e.g. Claude Code, Grok, Agy, Codex). A |
| [ai-desktop-lab/xworkmate-remote-desktop](https://github.com/ai-desktop-lab/xworkmate-remote-desktop) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/CLIProxyAPI](https://github.com/ai-workspace-lab/CLIProxyAPI) | main | fork | 活跃 | Wrap Antigravity, ChatGPT Codex, Claude Code, Grok Build as an OpenAI/Gemini/Claude/Codex compatible |
| [ai-workspace-lab/DSH-better-sidebar](https://github.com/ai-workspace-lab/DSH-better-sidebar) | main | fork | 活跃 | 开放的侧边栏底座，支持三方拓展注册新侧边栏页面。内置文件渲染编辑/终端/侧边对话/Git/子代理页面 ｜ Open sidebar foundation, supports third-party e |
| [ai-workspace-lab/DeepSeek-Bot](https://github.com/ai-workspace-lab/DeepSeek-Bot) | main | fork | 活跃 | A team of long-lived bots for DeepSeek Harness, with main bots, bot-to-bot messages and group chats. |
| [ai-workspace-lab/OpenMausBot](https://github.com/ai-workspace-lab/OpenMausBot) | main | fork | 活跃 | Open-source Grok Bot alternative with a virtual machine that bots can use |
| [ai-workspace-lab/X-Memory-Hub](https://github.com/ai-workspace-lab/X-Memory-Hub) | main | own | 活跃 |  Memory Hub A local-first shared memory hub for OpenClaw, Codex, Claude Code, OpenCode, and AI Works |
| [ai-workspace-lab/agent-browser](https://github.com/ai-workspace-lab/agent-browser) | main | fork | 活跃 | Browser automation CLI for AI agents |
| [ai-workspace-lab/ai-aggregator](https://github.com/ai-workspace-lab/ai-aggregator) | main | own | 活跃 | AI Aggregator deployment entrypoints, gateway modes, and acceptance runbooks |
| [ai-workspace-lab/ai-desktop](https://github.com/ai-workspace-lab/ai-desktop) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/antigravity-codex-theme](https://github.com/ai-workspace-lab/antigravity-codex-theme) | main | fork | 活跃 | Google Antigravity 桌面端增强插件：Codex 昼夜主题、自定义本机字体、5h/7d 模型额度、本地用量与分析、侧栏活动视图、2,100+ 中文界面与右键菜单汉化、实时会话状态与用量 |
| [ai-workspace-lab/awesome-dsh-plugin](https://github.com/ai-workspace-lab/awesome-dsh-plugin) | main | fork | 活跃 | A curated list of plugins for DeepSeek Harness (dsh) · DeepSeek Harness 插件精选列表 |
| [ai-workspace-lab/cyber-wuxia-chronicles](https://github.com/ai-workspace-lab/cyber-wuxia-chronicles) | main | own | 活跃 | A playable Web 3D cyber-wuxia chronicle adapted from public Git history. |
| [ai-workspace-lab/deepseek-harness](https://github.com/ai-workspace-lab/deepseek-harness) | master | fork | 活跃 | DeepSeek Harness: Everything is a Plugin. |
| [ai-workspace-lab/ds-harness-remote](https://github.com/ai-workspace-lab/ds-harness-remote) | main | fork | 活跃 | 基于 DeepSeek Harness 插件机制构建的远程访问方案，通过低延迟、端到端加密的 P2P 网络，支持使用 PC、移动端 和 Web 随时访问本地设备上的DSH 、CodeX、Cursor、 |
| [ai-workspace-lab/dsh-Go](https://github.com/ai-workspace-lab/dsh-Go) | main | fork | 活跃 | dsh-go — DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。 |
| [ai-workspace-lab/dsh-a2a-bridge](https://github.com/ai-workspace-lab/dsh-a2a-bridge) | main | own | 活跃 | Standalone MCP & A2A (Agent-to-Agent) bridge connecting Codex, Antigravity (AGY), DeepSeek Harness ( |
| [ai-workspace-lab/dsh-agent-teams](https://github.com/ai-workspace-lab/dsh-agent-teams) | main | fork | 活跃 | DeepSeek Harness 的 Agent Teams 多智能体协作插件，支持多个 AI Agent 组成团队，协同完成复杂任务，实现任务分配、并行执行、成员通信与团队协作。 AgentTeam |
| [ai-workspace-lab/dsh-aistudio-cloud-provider](https://github.com/ai-workspace-lab/dsh-aistudio-cloud-provider) | main | own | 活跃 | Compliant Google AI Studio (Gemini API) cloud provider plugin for DeepSeek Harness with matrix accou |
| [ai-workspace-lab/dsh-chat-import](https://github.com/ai-workspace-lab/dsh-chat-import) | main | fork | 活跃 | Import conversation history from 25+ AI coding agents into DeepSeek Harness as resumable sessions —  |
| [ai-workspace-lab/dsh-client-ui-task-board](https://github.com/ai-workspace-lab/dsh-client-ui-task-board) | main | own | 活跃 | DeepSeek Harness task board plugin (@linxin666/dsh-client-ui-task-board), mirrored from zhu109009365 |
| [ai-workspace-lab/dsh-connector-otel-prom](https://github.com/ai-workspace-lab/dsh-connector-otel-prom) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/dsh-connector-owl](https://github.com/ai-workspace-lab/dsh-connector-owl) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/dsh-connectors](https://github.com/ai-workspace-lab/dsh-connectors) | main | own | 活跃 | connectors plugin for DeepSeek Harness (dsh). |
| [ai-workspace-lab/dsh-deja](https://github.com/ai-workspace-lab/dsh-deja) | main | fork | 活跃 | Claude Code, Codex & Cursor memory — local MCP memory, session history search & coding agent handoff |
| [ai-workspace-lab/dsh-import-newapi](https://github.com/ai-workspace-lab/dsh-import-newapi) | main | fork | 活跃 | Import the copied connection information from the new API site with a single click / 一键从new api站点导入复 |
| [ai-workspace-lab/dsh-market](https://github.com/ai-workspace-lab/dsh-market) | main | fork | 活跃 | The plugin market inside DeepSeek Harness — browse, search, one-click install · DSH 可视化插件市场 |
| [ai-workspace-lab/dsh-mobile-plugin](https://github.com/ai-workspace-lab/dsh-mobile-plugin) | main | fork | 活跃 | AI-HUB for DeepSeek Harness: iOS/Android client with mobile API (/api/mobile/v1), outbound relay tun |
| [ai-workspace-lab/dsh-nvidia-cloud-provider](https://github.com/ai-workspace-lab/dsh-nvidia-cloud-provider) | main | fork | 活跃 | NVIDIA NIM cloud provider plugin for DeepSeek Harness (dsh). |
| [ai-workspace-lab/dsh-ollama-cloud-provider](https://github.com/ai-workspace-lab/dsh-ollama-cloud-provider) | main | fork | 活跃 | Ollama Cloud LLM provider plugin for DeepSeek Harness (dsh). |
| [ai-workspace-lab/dsh-profile-backup-rollback-and-cloud-sync](https://github.com/ai-workspace-lab/dsh-profile-backup-rollback-and-cloud-sync) | main | own | 活跃 | XWorkmate DSH plugin for profile snapshot backup, plugin list/version import-export, state rollback, |
| [ai-workspace-lab/dsh-session-superagent](https://github.com/ai-workspace-lab/dsh-session-superagent) | main | fork | 活跃 | DSH 会话级 superagent：盯一个 GitHub 仓库，有变化就唤醒会话。凭证不进模型，返回统一脱敏。 |
| [ai-workspace-lab/dsh-sre-agent-loop](https://github.com/ai-workspace-lab/dsh-sre-agent-loop) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/dsh-subagent-acp](https://github.com/ai-workspace-lab/dsh-subagent-acp) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/dsh-subagent-antigravity](https://github.com/ai-workspace-lab/dsh-subagent-antigravity) | main | own | 活跃 | One-shot Google Antigravity subagent provider for DeepSeek Harness (dsh) |
| [ai-workspace-lab/dsh-workbench-analytics](https://github.com/ai-workspace-lab/dsh-workbench-analytics) | main | own | 活跃 | Optional standalone Workbench Analytics Dashboard plugin for DeepSeek Harness (dsh) and XWorkmate |
| [ai-workspace-lab/homebrew-tap](https://github.com/ai-workspace-lab/homebrew-tap) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/litellm](https://github.com/ai-workspace-lab/litellm) | litellm_internal_staging | fork | 活跃 | Python SDK, Proxy Server (AI Gateway) to call 100+ LLM APIs in OpenAI (or native) format, with cost  |
| [ai-workspace-lab/new-api](https://github.com/ai-workspace-lab/new-api) | main | fork | 活跃 | A unified AI model hub for aggregation & distribution. It supports cross-converting various LLMs int |
| [ai-workspace-lab/openclaw-multi-session-plugins](https://github.com/ai-workspace-lab/openclaw-multi-session-plugins) | main | own | 活跃 | OpenClaw logical isolation support for multi-session plugin runtimes. |
| [ai-workspace-lab/opencode](https://github.com/ai-workspace-lab/opencode) | dev | fork | 活跃 | The open source coding agent. |
| [ai-workspace-lab/postgresql.svc.plus](https://github.com/ai-workspace-lab/postgresql.svc.plus) | main | fork | 活跃 | Production-ready PostgreSQL with vector search, Chinese tokenization, and message queue.  High-perfo |
| [ai-workspace-lab/qmd](https://github.com/ai-workspace-lab/qmd) | main | fork | 活跃 | mini cli search engine for your docs, knowledge bases, meeting notes, whatever. Tracking current sot |
| [ai-workspace-lab/scoop-bucket](https://github.com/ai-workspace-lab/scoop-bucket) | main | own | 活跃 | Official Scoop bucket for svc.plus / ai-workspace-lab applications (XConnect, XWorkmate) |
| [ai-workspace-lab/xworkmate-app](https://github.com/ai-workspace-lab/xworkmate-app) | main | own | 活跃 | XWorkmate is a Flutter-based AI workspace shell for running assistant threads, local or remote gatew |
| [ai-workspace-lab/xworkmate-bridge](https://github.com/ai-workspace-lab/xworkmate-bridge) | main | own | 活跃 | Unified ACP bridge for XWorkmate. Exposes one APP-facing endpoint and routes requests to Codex, Open |
| [ai-workspace-lab/xworkspace-console](https://github.com/ai-workspace-lab/xworkspace-console) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/xworkspace-core-skills](https://github.com/ai-workspace-lab/xworkspace-core-skills) | main | own | 活跃 | 面向 XWorkmate / OpenClaw / Codex 等 AI Workspace 的生产级工程规范与技能聚合库（覆盖工程、运维、开发规范、绑定引擎及上游多模态与市场技能生态）。 |
| [ai-workspace-xstream/Hey](https://github.com/ai-workspace-xstream/Hey) | main | fork | 活跃 | A native network tunnel and protocol debugging client for HarmonyOS NEXT. Bring your own server. |
| [ai-workspace-xstream/Xray-core](https://github.com/ai-workspace-xstream/Xray-core) | main | fork | 活跃 | Xray, Penetrates Everything. Also the best v2ray-core. Where the magic happens. An open platform for |
| [ai-workspace-xstream/Xray-examples](https://github.com/ai-workspace-xstream/Xray-examples) | main | fork | 活跃 | Some examples of uses for Xray-core. |
| [ai-workspace-xstream/apisix](https://github.com/ai-workspace-xstream/apisix) | master | fork | 活跃 | The Cloud-Native API Gateway and AI Gateway |
| [ai-workspace-xstream/demo-repository](https://github.com/ai-workspace-xstream/demo-repository) | main | own | 活跃 | A code repository designed to show the best GitHub has to offer. |
| [ai-workspace-xstream/gately](https://github.com/ai-workspace-xstream/gately) | main | fork | 活跃 | Open-source, auditable network gateway for homelabs, NAS and servers: DDNS, STUN traversal, port for |
| [ai-workspace-xstream/haproxy](https://github.com/ai-workspace-xstream/haproxy) | master | fork | 活跃 | HAProxy Load Balancer's development branch (mirror of git.haproxy.org) |
| [ai-workspace-xstream/libXray](https://github.com/ai-workspace-xstream/libXray) | main | fork | 活跃 | Xray-core wrapper, support all platforms. |
| [ai-workspace-xstream/xconnect-app](https://github.com/ai-workspace-xstream/xconnect-app) | main | own | 活跃 | XConnect — An open-source AI Connectivity Accelerator for users worldwide. 支持 iOS / Android / macOS  |
| [ai-workspace-xstream/xconnect-edge-agent](https://github.com/ai-workspace-xstream/xconnect-edge-agent) | main | own | 活跃 | 待补充 |
| [ai-workspace-xstream/xconnect-gateway](https://github.com/ai-workspace-xstream/xconnect-gateway) | main | own | 活跃 | Independent XConnect Zero-managed Linux relay runtime |
| [ai-workspace-xstream/xconnect-proxy](https://github.com/ai-workspace-xstream/xconnect-proxy) | main | own | 活跃 | 待补充 |
| [shipyard-kit/ai-aggregator-gateway](https://github.com/shipyard-kit/ai-aggregator-gateway) | main | own | 活跃 | AI Aggregator Gateway contracts, adapters, and Home-Lab deployment bundle |
| [shipyard-kit/task-session-orchestrator](https://github.com/shipyard-kit/task-session-orchestrator) | main | own | 活跃 | Dual-form task-session orchestrator (Cloudflare Worker + SQLite Durable Objects primary, Go origin c |
| [shipyard-kit/xconnect-controller](https://github.com/shipyard-kit/xconnect-controller) | main | own | 活跃 | 待补充 |
| [shipyard-kit/xworkmate-profile-bridge](https://github.com/shipyard-kit/xworkmate-profile-bridge) | main | own | 活跃 | Dual-form XWorkmate profile and bridge credential microservice (Cloudflare Worker + SQLite Durable O |
| [shipyard-products/xconnect-one](https://github.com/shipyard-products/xconnect-one) | main | own | 活跃 | Independent XConnect One CLI: signed configuration sync and private VPN runtime; optional XConnect A |

### Infra

| 当前仓库 | 默认分支 | 类型 | 状态 | 简述 |
| --- | --- | --- | --- | --- |
| [ai-workspace-infra/Infrastructure-MCP-Server](https://github.com/ai-workspace-infra/Infrastructure-MCP-Server) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/VictoriaLogs](https://github.com/ai-workspace-infra/VictoriaLogs) | master | fork | 活跃 | Fast and easy to use database for logs, which can efficiently handle terabytes of logs |
| [ai-workspace-infra/VictoriaMetrics](https://github.com/ai-workspace-infra/VictoriaMetrics) | master | fork | 活跃 | VictoriaMetrics: fast, cost-effective monitoring solution and time series database |
| [ai-workspace-infra/VictoriaStack](https://github.com/ai-workspace-infra/VictoriaStack) | main | fork | 活跃 | This repo contains documentation and configuration examples for VictoriaStack |
| [ai-workspace-infra/VictoriaTraces](https://github.com/ai-workspace-infra/VictoriaTraces) | master | fork | 活跃 | Fast and easy to use database for traces, which can efficiently handle terabytes of trace spans. |
| [ai-workspace-infra/artifacts](https://github.com/ai-workspace-infra/artifacts) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/diagram-generator](https://github.com/ai-workspace-infra/diagram-generator) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/gitops](https://github.com/ai-workspace-infra/gitops) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/global-mesh](https://github.com/ai-workspace-infra/global-mesh) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/iac_modules](https://github.com/ai-workspace-infra/iac_modules) | main | own | 活跃 | 一个面向多云环境和混合基础设施的一体化 DevOps 工具集。以 GitOPS声明式配置为核心，覆盖基础设施部署、Kubernetes 资源、配置自动化、应用构建管理、监控运维优化等关键能力。 |
| [ai-workspace-infra/observability](https://github.com/ai-workspace-infra/observability) | main | own | 活跃 | End-to-end observability solution leveraging OpenTelemetry agents for unified data collection, integ |
| [ai-workspace-infra/observability-auth-proxy](https://github.com/ai-workspace-infra/observability-auth-proxy) | main | own | 活跃 | Lightweight Traefik ForwardAuth proxy for Grafana SSO integration with accounts.svc.plus |
| [ai-workspace-infra/orchestrator](https://github.com/ai-workspace-infra/orchestrator) | main | own | 活跃 | 基于AI驱动的 迁移自动化 |
| [ai-workspace-infra/playbooks](https://github.com/ai-workspace-infra/playbooks) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/postgresql.svc.plus](https://github.com/ai-workspace-infra/postgresql.svc.plus) | main | own | 活跃 | Production-ready PostgreSQL with vector search, Chinese tokenization, and message queue.  High-perfo |
| [ai-workspace-infra/process-exporter](https://github.com/ai-workspace-infra/process-exporter) | master | fork | 活跃 | Prometheus exporter that mines /proc to report on selected processes  |
| [ai-workspace-xstream/fluxgate](https://github.com/ai-workspace-xstream/fluxgate) | main | own | 活跃 | Fluxgate — Rust + Pingora 轻量级反向代理 |

### 待确认

| 当前仓库 | 默认分支 | 类型 | 状态 | 简述 |
| --- | --- | --- | --- | --- |
| [ai-desktop-lab/.github](https://github.com/ai-desktop-lab/.github) | main | own | 活跃 | Organization profile and global configuration for ai-desktop-lab |
| [ai-workspace-infra/.github](https://github.com/ai-workspace-infra/.github) | main | own | 活跃 | 待补充 |
| [ai-workspace-infra/docs](https://github.com/ai-workspace-infra/docs) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/.github](https://github.com/ai-workspace-lab/.github) | main | own | 活跃 | 待补充 |
| [ai-workspace-lab/docs](https://github.com/ai-workspace-lab/docs) | main | own | 活跃 | 待补充 |
| [ai-workspace-xstream/.github](https://github.com/ai-workspace-xstream/.github) | main | own | 活跃 | 待补充 |
| [ai-workspace-xstream/docs](https://github.com/ai-workspace-xstream/docs) | feature/user-quickstart-wizard-runbook | own | 活跃 | 待补充 |
| [shipyard-kit/.github](https://github.com/shipyard-kit/.github) | main | own | 活跃 | 待补充 |

## 命名冲突与迁移顺序

- 历史组织均有独立组织主页 .github。目标组织已有主页，不能同名转移，需人工整合内容并确认保留策略。
- 多个组织拥有 docs、postgresql.svc.plus 等同名仓库。迁移前核对内容、上游、发布消费者与目标命名，禁止自动覆盖。
- 第一批为 xconnect-one、xconnect-app、xworkmate-app。每次通过发布验证后再迁移下一项。
- 第二批按产品服务、插件、基础设施和第三方 fork 分组，对每个仓库单独评估身份与发布链。
- 原组织的 GitHub Apps、Actions 组织密钥、环境与外部 OIDC 绑定需要按新归属重新核验。公开仓库清单不包含未授权访问的私有资产。
