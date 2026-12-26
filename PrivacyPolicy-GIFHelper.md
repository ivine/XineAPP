# GIF小助手隐私政策

版本 2.0.0 · 更新于 2026 年 12 月 26 日 · [English](#gifxzs-privacy-policy)

本政策适用于 iPhone、iPad 和 Mac 上的 GIF小助手（GIFxzs）。使用本应用无需注册账号。

**所有 GIF、图片、视频和实况照片的解码、编辑、合成与压缩均在你的设备本地完成，我们不会将你的媒体内容上传到开发者服务器。** 正式版会自动发送经过精简的崩溃诊断和匿名使用统计，用于修复问题并改进体验。我们不出售你的数据，也不将数据用于广告或跨应用追踪。

## 1. 设备上的数据

- **媒体与作品文件**：导入的素材副本、本地作品库、编辑草稿、压缩任务结果及临时导出文件保存在应用本机沙盒目录（`Application Support/GIFxzs` 及临时导出目录）中。
- **应用设置与使用记录**：语言、默认压缩强度等偏好设置，以及用于老用户升级欢迎提示和第 11 次启动后系统评分提醒的启动次数与迁移标记，保存在本机配置和系统 `UserDefaults` 中。
- **Agent 连线凭据与日志**：当你使用 Agent 连线功能时，随机生成的 Bearer 访问令牌保存在系统钥匙串（Keychain）中，最近 100 条脱敏调用摘要仅保留在设备本地。

## 2. 系统权限

- **照片图库**：用于读取你选择的 GIF、图片、视频与实况照片，以及将导出的 GIF 保存到相册。在 iOS / iPadOS 上支持仅授权部分照片。
- **本地网络**：仅在你手动开启 Agent 连线时用于监听本地端口（默认 `6615`），以便你信任的桌面端或局域网 AI Agent 连接协同编辑。该服务每次启动默认关闭，除健康检查外均需 Bearer 令牌鉴权；Agent 相册读取默认关闭，可按「关闭 / 仅选中 / 全部」分级授权，写入相册需独立授权。连接在你的设备与目标工具之间直接建立，不经过开发者中转服务器。若使用未加密的 HTTP / WebSocket，请仅在可信网络环境中使用。
- **后台处理与实时活动**：仅用于在设备上继续执行你提交的本地压缩队列并显示任务进度，不向外部服务器上传媒体内容。

你可以在设备的系统设置中随时调整或撤回上述权限。撤回某项权限后，对应功能可能无法使用。

## 3. 崩溃诊断与匿名使用统计

GIF小助手 2.0.0 正式版默认启用以下两项第三方服务（当前版本未提供应用内关闭开关）：

- **崩溃诊断（[Sentry](https://sentry.io/privacy/)）**：用于定位崩溃、应用卡顿（App Hang）及少量非致命错误（仅记录错误域以及必要的压缩模式、强度或体积区间等上下文）。我们已关闭默认个人身份信息上报（`sendDefaultPii`）、屏幕截图附件、视图层级、性能追踪和运行日志采集。
- **匿名使用统计（[PostHog](https://posthog.com/privacy)）**：用于了解功能使用情况与压缩稳定性。发送的数据包括随机生成的匿名安装标识、设备平台、应用版本与构建号、语言设置、默认压缩强度、启动次数、老用户/高活跃标识，以及素材导入、压缩完成/无收益/失败、编辑工具应用、导出和 Agent 工具调用等聚合事件。文件体积以区间记录。我们已关闭自动事件/页面采集、元素交互追踪、会话录屏与问卷功能。

为便于排查错误与事件关联，Sentry 会附带由 PostHog 生成的随机匿名安装标识；该标识不关联你的姓名、邮箱或 Apple ID。两项服务均不收集或上传你的媒体文件内容、文件名、文字图层内容、照片库元数据或本地网络地址。两项服务均使用美国区接收端（可能经开发者配置的中转域名转发），可能在你所在地区以外处理数据；建立网络连接时，接收方可见连接的来源 IP 地址。

## 4. 外部链接

应用设置中提供指向 [App Store 评价页](https://apps.apple.com/app/id1291703530?action=write-review) 和 [GitHub Issues](https://github.com/ivine/AppIssues/issues) 的外部链接。点击后将离开本应用并跳转至相应第三方平台，其在你访问期间的数据处理遵循各自平台的隐私政策。

## 5. 儿童隐私

本应用不面向 13 岁以下儿童，我们不会故意收集 13 岁以下儿童的个人身份信息。如果你是监护人并认为孩子向我们提供了相关信息，请通过下方方式联系我们以便处理。

## 6. 数据保留、删除与联系

- **本地数据**：你可以随时在应用内删除本地作品、清理临时导出缓存、轮换 Agent 访问令牌、清空调用日志，或直接卸载应用以移除沙盒内全部本地数据。
- **诊断与统计数据**：按 Sentry 与 PostHog 各项目的保留策略保存，到期后自动清理。

如对本隐私政策有任何疑问，或希望查询、删除与我们处理的数据有关的内容，请发送邮件至 [vinzry@163.com](mailto:vinzry@163.com)，或在 [GitHub Issues](https://github.com/ivine/AppIssues/issues) 反馈。请勿在邮件或公开 Issue 中发送访问令牌、密码或私人媒体。由于本应用没有账号体系且仅使用随机匿名安装标识，我们可能无法仅凭邮箱定位到某一条具体记录。

本政策如有更新，我们将在此页面发布新版本并更新上方日期，变更自发布之日起生效。

---

# GIFxzs Privacy Policy

Version 2.0.0 · Updated December 26, 2026 · [简体中文](#gif小助手隐私政策)

This policy covers GIFxzs (GIF小助手) on iPhone, iPad, and Mac. No account registration is required to use the app.

**All decoding, editing, composition, and compression of GIFs, images, videos, and Live Photos happen locally on your device. We do not upload your media content to developer servers.** Release builds automatically send minimal crash diagnostics and anonymous usage analytics to fix issues and improve the app. We do not sell your data or use it for advertising or cross-app tracking.

## 1. Data on Your Device

- **Media and Project Files**: Imported media copies, your local library, editing drafts, compression task results, and temporary export files are stored inside the app's local sandbox (`Application Support/GIFxzs` and temporary export directories).
- **Preferences and Usage Counters**: App preferences such as language and default compression strength, along with launch counters and migration flags used for the returning-user welcome dialog and the system rating prompt after the 11th launch, are stored in local app settings and `UserDefaults`.
- **Agent Connection Credentials and Logs**: If you use the Agent connection feature, the generated Bearer token is stored in the system Keychain, and the most recent 100 redacted call summaries are kept locally on your device.

## 2. System Permissions

- **Photos**: Used to read GIFs, images, videos, and Live Photos you choose, and to save exported GIFs to your photo library. On iOS and iPadOS, you can grant limited access to selected items only.
- **Local Network**: Used only when you manually enable the Agent connection server to listen on a local port (default `6615`) so AI agents you trust can collaborate over your network. The server starts off by default on every launch and requires a Bearer token for all endpoints except the health check. Photo library reading defaults to off and can be set to off, selected items only, or all photos, with photo saving controlled separately. Connections go directly between your device and the client tool without passing through a developer relay server. If using unencrypted HTTP or WebSocket, use it only on a trusted network.
- **Background Processing and Live Activities**: Used solely to continue your local compression queue and show real-time progress on device, without uploading media to external servers.

You can manage or revoke permissions at any time in system settings. Revoking a permission may prevent the related feature from working.

## 3. Crash Diagnostics and Anonymous Analytics

Release builds of GIFxzs 2.0.0 enable the following two third-party services by default (there is no in-app opt-out toggle in this version):

- **Crash Diagnostics ([Sentry](https://sentry.io/privacy/))**: Helps diagnose crashes, app hangs, and a small number of non-fatal errors (recording only the error domain and basic compression context such as mode, strength, or size bucket). Default personal information (`sendDefaultPii`), screenshots, view hierarchies, performance tracing, and log collection are disabled.
- **Anonymous Usage Analytics ([PostHog](https://posthog.com/privacy))**: Helps understand feature usage and compression reliability. Data includes a random anonymous installation ID, platform, app version and build number, language setting, default compression strength, launch count, returning/valuable-user flags, and aggregate events such as media import, compression completion/no-benefit/failure, editor tool application, export, and Agent tool invocations. File sizes are reported as bucket ranges. Automatic event/screen capture, element interaction capture, session replay, and surveys are disabled.

To correlate errors with events, Sentry attaches the random anonymous installation ID generated by PostHog. This ID is not linked to your name, email address, or Apple ID. Neither service collects or uploads your media content, filenames, text layer contents, photo library metadata, or local network addresses. Both services use US ingestion endpoints (which may be forwarded through a relay domain configured by the developer) and may process data outside your region. Network connections expose the source IP address to the recipient.

## 4. External Links

Settings includes external links to the [App Store review page](https://apps.apple.com/app/id1291703530?action=write-review) and [GitHub Issues](https://github.com/ivine/AppIssues/issues). Following these links opens third-party platforms governed by their own privacy policies.

## 5. Children's Privacy

This app is not directed at children under 13, and we do not knowingly collect personally identifiable information from children under 13. If you are a parent or guardian and believe a child has provided such information, please contact us using the details below.

## 6. Retention, Deletion, and Contact

- **Local Data**: You can delete local library items, clear temporary export caches, rotate the Agent access token, clear call logs inside the app, or uninstall the app to remove all local sandbox data.
- **Diagnostic and Analytics Data**: Retained according to each project's retention settings on Sentry and PostHog and removed upon expiry.

If you have questions about this policy or wish to inquire about or request deletion of data we process, email [vinzry@163.com](mailto:vinzry@163.com) or open an issue on [GitHub Issues](https://github.com/ivine/AppIssues/issues). Please do not include access tokens, passwords, or private media in emails or public issues. Because there is no user account system and events use only a random anonymous installation ID, we may be unable to locate a specific record from an email address alone.

We will post any updates on this page and revise the date above. Changes take effect immediately when posted.
