# Shipyard 首期 · XConnect 个人首次订阅与开通

[目标架构](cloud-neutral-saas-architecture-whitepaper.zh.md#目标架构)中的 Ledger 和 Passbook 是逻辑职责。首期由 Accounts 继续处理 Stripe 与权益。选一个可在 Stripe 测试模式支付的 XConnect 固定周期套餐、一个新邮箱账号和一台手机。以服务端确认付款、正确开通和客户端首次成功连接为完成条件。团队、升级、按量充值、营销归因与支付服务迁移后置。

## 首期插件化边界

先按原路径完成任务 0–5。用现有测试固定 Accounts 支付与权益行为，保留单一写入方。首次练习选择可关闭的 Beacon 本地统计，按[插件接入约定](cloud-neutral-saas-architecture-whitepaper.zh.md#面向-ai-辅助开发的插件接入)提供清单、脱敏输入和验证命令。比较启用、禁用、消费失败三次演练中的订单、权益和连接结果，三者必须一致。首次交付采用仓库内注册，动态加载、独立进程和通用 SDK 后置。

## 代码基线

以下为 main 源码快照。部署版本、域名实际跳转、测试商户及可售价格须在任务 0 记录。

| 模块 | 复用点与待验证问题 |
| --- | --- |
| [Portal 注册](https://github.com/ai-workspace-services/portal/blob/9655f8a4/src/app/%28auth%29/register/RegisterContent.tsx#L548) | 已有 returnTo、登录回退和 App 完成分支。核对产品站进入 Console 后是否还指向订阅页；`/register/complete` 与域名分离 UX 拆解见[专项规划](xconnect-console-auth-domain-ux-plan.zh.md)。 |
| [Portal 回跳](https://github.com/ai-workspace-services/portal/blob/9655f8a4/src/modules/extensions/builtin/user-center/routes/subscription.tsx#L206) 与 [购买面板](https://github.com/ai-workspace-services/portal/blob/9655f8a4/src/modules/extensions/builtin/user-center/account/BillingOptionsPanel.tsx#L115) | 成功回跳立即及 3 秒后刷新。面板另查 pending，结算后刷新套餐、用量及节点。覆盖回调晚于刷新、面板未挂载、切账号和重新打开页面。 |
| [Accounts 报价](https://github.com/ai-workspace-services/accounts/blob/a051fdd3/api/stripe_subscription_purchase.go) 与 [Stripe 回调](https://github.com/ai-workspace-services/accounts/blob/a051fdd3/api/stripe.go#L1484) | 已有报价校验、购买状态与 invoice.paid 权益处理。核对首单关联、重复通知和部分写入失败。 |
| [Billing](https://github.com/ai-workspace-services/billing-service/blob/dbab57d/internal/service/service.go) | 消费用量快照，验证激活后的流量归属与重复快照去重。计量延迟不能阻塞首单开通。 |
| [Fluxgate](https://github.com/ai-workspace-xstream/fluxgate/blob/b2279b5/src/hybrid/mod.rs#L70) | 混合路由默认方法含 OPTIONS。按[入口计划](../01-console/plans/public-entrypoint-migration.md)核验实际 Host、路径和会话规则，单看方法不足以判断可分流。 |

## 最小任务与依赖

每项先复现，已有测试能证明的行为只补验收记录。0 完成后并行推进 1、2、3，4 依赖 2 和 3，5 汇合全链路。

| 编号及归属 | 最小交付 | 通过条件 |
| --- | --- | --- |
| 0 · 联调基线 | 记录隔离环境四个版本、路由、测试价格、Webhook 投递目标、初始套餐及赠送额度。先跑一次手机首购。 | 能追溯同一账号的报价、结算会话、订阅和发票。确认实际生效套餐，排除赠送权益造成的假成功。 |
| 1 · Portal / 入口 | 从产品站选套餐，按四域目标在 Console 注册、验邮、登录后回 /panel/subscription。只接受允许的站内路径，丢失选择时重新取价。 | 自动登录与手工登录均回正确产品。登录、面板、支付回跳和 API 直达自托管服务。关闭公开边缘上游后仍能首购。 |
| 2 · Portal / Accounts | 复用 /api/auth/stripe/checkout 与 /api/auth/stripe/subscription/pending。有效待付会话显示继续支付，过期后按服务端 retryable 和冷却期恢复。 | 双击、双标签和取消返回后只有一个可支付的首单。价格与产品不匹配时拒绝。账号 B 看不到 A 的会话。 |
| 3 · Accounts | 在 stripe_subscription_purchase_test.go 和 stripe 相关用例核对付款事件与账号、价格、订阅及账期的关联。回放同一事件及同一发票的不同通知，在权益写入失败后重试。 | 未确认付款不发付费额度。同一首单只入账一次、只生效一个周期。扣减部分额度后重放不会重置余额。 |
| 4 · Portal / Accounts | 复用现有状态查询。回跳后显示核验中，已确认付款但权益未就绪时显示开通中。若现有响应无法区分，先统一显示核验中，必要时增加只读字段。超时可重查。 | 模拟回调延迟 30 秒、先到、关闭浏览器及伪造成功参数。核验中禁重复购买，真实生效后清除提示，提供返回用户中心入口。 |
| 5 · XConnect / Billing | 在 /panel 核对套餐、额度、到期日及账单，进入开始使用，导入客户端并实际连接。回放一份带已知增量的用量快照两次。 | 同一账号可连接，流量只扣一次。若节点尚未就绪，单独提示连接配置状态，禁止引导重复付款。 |

## 放行与回退

保留手机端完整录屏和桌面回归结果，关联脱敏请求标识、支付事件、权益前后值、首次连接及用量差异。记录付款确认至权益可见的实际耗时。测试用的 30 秒是故障注入条件。

出现重复扣款、跨账号访问、错误开通或已收款长期未开通时暂停新增结算，保留回调接收与对账。按交易核实后仅重试失败步骤。入口异常时恢复 VPS 直达，前端异常时回退对应镜像。已入账的交易保留原始记录。
