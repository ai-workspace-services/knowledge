# 品牌官网、产品站与控制台的入口架构

用户从品牌官网了解产品，从 XConnect 独立站选择套餐，在 Console 完成登录和账户操作。历史官网仅逐步退出营销职责。下表区分变更前的匿名访问记录与目标设计，实施范围见 [Phase 1 迁移与回退](../plans/public-entrypoint-migration.md)。

| 域名 | 变更前基线 | 目标职责与搜索边界 |
| --- | --- | --- |
| xworktech.com | 首页 200，自指 canonical，本站可注册 | 唯一品牌官网，集中公司、产品概览、博客、文档与下载，维护品牌 sitemap 和自指 canonical |
| xconnect.svc.plus | 独立产品首页 200，本站可注册 | 独立维护功能、价格、下载、FAQ、产品 sitemap、自指 canonical 和 SoftwareApplication，订阅账户操作进入 Console |
| console.svc.plus | 首页 200 展示营销内容，匿名访问 /panel 返回 307 | 统一身份、用户中心与后台。登录、注册及私有业务页以 noindex 为目标，私有页不入 sitemap。保留公开协议与发现端点 |
| www.svc.plus | 首页 200，自指 canonical，博客和下载仍可访问 | 历史链接兼容入口，先临时引导首页访问，再逐页评估迁移 |
| svc.plus | 不在四域首页探测范围 | 保留基础设施根域，网页策略另议，不继承 www 规则 |

## 请求如何到达应用

Cloudflare Workers、Pages 和 FluxGate 分担路由、缓存与静态响应。Portal 负责页面导航和登录保护，frontend-router 负责边缘匹配。Traefik 入口后的 prod-k3s-v6 必须能独立承接四域全部流量，包括 API、回调和旧链接。边缘不可用时，源站仍须提供相同的业务语义。

两个容易漏测的分支会改变用户实际看到的页面。

- Console 首页可能由 FluxGate 静态规则直接响应。应核对路由优先级及响应来源。直连 VPS 若仍回源 Pages，只能证明入口可达，不能证明脱离边缘后的独立兜底。
- OpenNext 和 VPS 构建可能使用不同的 `NEXT_PUBLIC_CONSOLE_HOST`。分别检查实际链接与直接输入 URL 的结果，避免按钮指向 Console 而深链仍在原域登录。

## 登录后的边界

例如用户从产品站进入 `/panel/subscription`，应先到 Console 同路径，再由现有登录保护处理匿名请求。登录成功后恢复经校验的站内路径。产品来源仅接受约定值，禁止任意外部回跳。账户、账单和 `/panel/ops/*` 沿用服务端授权，普通账户不得通过直达链接获得管理权限。
