# 四域入口迁移与回退

仅 Phase 1 已获授权，发布与验收待取证。[入口架构](../architecture/public-entrypoints.md)列出变更前基线。四域首页曾同时返回 200，这一结果不能作为变更后的放行依据。

## Phase 1 只调整入口与导航

下表仅匹配明确的页面 GET 和 HEAD。检查首跳时关闭自动跟随，分别记录状态码和 Location。

| 请求主机 | 路径 | 预期首跳 |
| --- | --- | --- |
| www.svc.plus | 仅 `/` | 307 到 `https://xworktech.com/` |
| console.svc.plus | 仅 `/` | 307 到同域 `/panel`，匿名再跳 `/login?redirect=%2Fpanel` |
| xworktech.com、xconnect.svc.plus | `/login`、`/register`、`/panel`、`/panel/*` | 307 到 `https://console.svc.plus`，保持对应路径 |
| xworktech.com、xconnect.svc.plus | `/` | 保持 200，各自展示品牌或产品内容 |

官网和产品站的登录、注册、用户中心直接链接 Console。公开导航与页脚移除旧官网首页链接。保留 www 的博客、文档、下载、DNS、TLS 及机器发现端点。不得用整域通配替代精确路径匹配。

- 跨域仅保留白名单营销参数。用合成值验证允许的来源可达、token 和任意外部回跳被丢弃。证据只记参数名与判定。
- 排除认证 POST、API、支付通知、OAuth 和 SSO 回调。用隔离用例检查方法和路径，不在生产重放交易。保留 robots、sitemap、llms.txt、auth.md 和 `/.well-known/*`，单测 HTML 与 Markdown 协商及缓存隔离。
- 不改数据库、账户、身份系统或 DNS，不夹带待 SIT 验证的首页视觉改版。

## 分批放行与回退

1. 固定 Portal 镜像、边缘版本及 GitOps 修订，保存前一版本和路由。SIT 分别验证应用与边缘规则，检查 FluxGate 是否抢先返回静态首页。通过 GitOps、Flux 与 Flagger 灰度，记录每批修订和 Canary Succeeded 证据。
2. 每域分别从公网和保留原 Host、TLS SNI 的 prod-k3s-v6 直连入口执行上表，记录时间、版本、入口、方法、首跳、最终页面和响应来源。额外核查绕开边缘依赖时的源站能力，不能用公网结果填补直连缺项。
3. 桌面与移动端覆盖中英文，分开记录匿名、普通用户和管理员的登录、注册、退出、回跳及越权拒绝。验证 XConnect 订阅、支付与下载入口。审计身份仅查看授权脱敏结果，业务测试使用独立测试账户。
4. 出现循环、敏感参数泄漏、权限异常、批量 404、5xx 或认证错误上升时停止晋级。按受影响批次恢复边缘规则、GitOps 路由和前一镜像，撤销临时跳转后复测双入口，保留失败与恢复记录。缺少任一门禁证据时保持待验收。

## 后续计划，需另行批准

Phase 1 建议观察 7～14 天。Phase 2 先比对目标正文、语言和状态，再考虑将 www 首页、博客、文档和下载逐条 301 到品牌站对应页面，将 `/products/xconnect` 映射到产品站。无对应内容的路径保留待审，确认废弃后才考虑 410。同步评估 canonical、hreflang、JSON-LD、Open Graph 和站点地图，保留旧 sitemap 对照 Google 与 Bing 的抓取变化。

再观察 30～90 天后，Phase 3 才考虑退出旧站专用 SSR，保留 DNS、有效证书、轻量跳转和 VPS 同等能力。永久映射建议至少保留一年。观察期届满不会自动触发变更。
