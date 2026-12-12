# XConnect 发布证书与 Vault 管理白皮书

2026 年 12 月 12 日盘点。范围为 Vault KV v2 下的 `kv/prod/services/xconnect/` 发布凭据。记录只读取路径和版本元数据。版本大于零表示路径已有版本，不能据此判断证书有效、权限已交付或发布已验证。

## 凭据目录

下表路径相对于 `kv/prod/services/xconnect/`。调用 Vault KV v2 API 时使用 `kv/data/prod/services/xconnect/<相对路径>`。

| 相对路径 | 用途或预留用途 | 当前版本 |
| --- | --- | ---: |
| `android/play` | Google Play AAB 上传签名 | 1 |
| `apple/app-store` | Apple 商店分发凭据 | 1 |
| `release/apple/app-store-signing` | Apple 商店发布签名 | 1 |
| `apple/developer-id` | Apple Developer ID 签名 | 0 |
| `release/macos/developer-id` | macOS 直接分发签名 | 0 |
| `ios/app-store` | iOS App Store 发布 | 0 |
| `release/macos/homebrew` | Homebrew 分发凭据 | 0 |
| `linux/gpg` | Linux 软件包或仓库签名 | 0 |
| `linux/openbuild` | Open Build Service 发布凭据 | 0 |
| `linux/ppa` | PPA 发布凭据 | 0 |
| `windows/signing` | Windows 发布签名 | 0 |

版本 0 的路径为预留项。Apple 商店和 Developer ID 各有命名相近的路径，接入前由发布维护者核对实际消费者、字段契约和迁移顺序。Homebrew、Open Build Service 和 PPA 路径可能保存分发凭据，其字段类型需以接入契约为准。

## 权限与轮换

- 管理人员通过受控的运维入口完成写入、轮换和恢复。发布 CI 使用独立服务身份和短期 OIDC 认证，仅对实际消费的 KV 路径授予读取权限。审计人员检查元数据、策略和运行记录，权限强制只读且不开放私钥。
- keystore、私钥、密码、令牌和签名容器不得进入 Git 或构建日志。临时签名文件仅供当前构建使用，运行结束后清理。证书指纹、有效期、消费者和发布记录可单独归档。
- 轮换前核对商店当前登记、目标生效时间和 CI 权限。核验新私钥可以签名，且产物签名符合分发目标。Apple 发布同时核对 Team、签名用途、应用与扩展的 provisioning profile。Windows 和 Linux 按目标渠道验证产物签名。
- 先验证实际发布身份可读取指定路径，再切换工作流，最后移除确认为无消费者的旧权限。旧标签可能继续引用原工作流。商店更换上传密钥生效后，恢复旧 Vault 版本是否可用仍取决于商店当前登记。

## Android Play 切换记录

Google Play 上传密钥用于验收 AAB，应用签名密钥用于 Play 向用户分发 APK。两者分别核对。生产路径已有签名材料，新上传证书计划于 **2026 年 12 月 14 日 22:15** 生效，通知摘录未标明时区。实际切换以 Play Console 显示的新指纹已生效为准。

GitHub Actions 路径切换和精确读取权限分别由 [APP PR #378](https://github.com/ai-workspace-xstream/xconnect-app/pull/378) 和 [GitOps PR #1142](https://github.com/ai-workspace-infra/gitops/pull/1142) 跟踪。合并和运行状态以对应 PR 和发布记录为准。

Play 确认生效后更新 `android/play` 的签名字段，用新密钥重新签署 1.1.5（22）。提交封闭测试前对照 1.1.3（17）核对版本、签名和设备覆盖，确认此前 19,777 台设备的警告消失。
