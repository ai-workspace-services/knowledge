# XConnect 产品站

依据 [Portal #570](https://github.com/ai-workspace-services/portal/issues/570) 与 [产品独立域名设计模板](../product-domain-saas-template.md)。

## 设计稿

- [移动端三页总览](mobile-three-pages-design.png)
- [开始使用及连接暂停](mobile-onboarding-design.png)

## 实现预览

| 路径 | 手机端 390 × 844 | 桌面端 1440 × 900 |
| --- | --- | --- |
| `/` | [产品首页](mobile-home.png) | [产品首页](desktop-home.png) |
| `/panel` | [用户中心](mobile-panel.png) | [用户中心](desktop-panel.png) |
| `/panel/subscription` | [订阅页](mobile-subscription.png) | [订阅页](desktop-subscription.png) |

预览来自本地浏览器，账户、价格、流量和支付状态为测试数据。设计图为视觉参考，页面上的套餐价格与结算金额以服务端目录与报价为准。

## 实现任务

1. 首页保留原产品内容，手机端突出下载、查看套餐和我的订阅。
2. 用户中心优先显示套餐、剩余流量和到期日，保留订单、下载和可折叠连接引导。
3. 订阅页提供单列套餐、服务端报价和支付确认，保留原订单继续支付及现有续费管理。
4. Accounts 声明产品支付回跳行为。Frontend Router 转发产品域首页。GitOps 按环境声明域名，待应用版本和支付回跳验收后启用。
