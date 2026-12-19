# WebAgents 隐私政策

版本 1.0.0 · 更新于 2026 年 12 月 19 日 · [English](#webagents-privacy-policy)

本政策适用于 iPhone、iPad 和 Mac 上的 WebAgents。使用应用无需注册 WebAgents 账号。你可以保存并访问自己选择的 Web 服务。

**主机和服务配置保存在设备上。** 正式版会自动向 Sentry 发送经过过滤的崩溃诊断。PostHog 使用分析默认关闭，只有你开启「帮助改进 WebAgents」后才会运行。我们不出售你的数据，也不使用这些数据进行广告追踪。

## 1. 设备上的数据

WebAgents 在本机保存主机和服务名称、地址、端口、备注、连接设置、最近打开时间及应用偏好。标记为敏感的自定义请求头值保存在系统钥匙串中，其他请求头值随配置保存在本机。请将令牌等凭据标记为敏感值。

内置浏览器可能保存 Cookie、缓存和网站存储，以维持登录状态。删除服务和清除网站数据是两项独立操作。

## 2. 连接主机和网页

打开网页、检查服务状态或在你指定的主机上发现服务时，WebAgents 会向目标地址发起网络请求。启用定时检查后，应用在前台也会按设定间隔联系已保存的服务。目标服务可能收到你的网络地址、请求路径、适用的请求头和 Cookie。使用未加密的 HTTP 时，网络中的其他人可能看到传输内容。

你在网页中输入或上传的内容由该网站及其加载的服务处理。使用外部浏览器打开网页时，所选浏览器会收到网址。请查看相关服务的隐私政策。

如果使用内置的 Tailscale 连接，WebAgents 会在设备上保存连接状态，并与 Tailscale 交换登录、设备注册和组网所需的信息。可在应用中退出 Tailscale。详见 [Tailscale 隐私政策](https://tailscale.com/privacy-policy)。

## 3. 系统权限

- **本地网络**用于连接和检查局域网内的主机及服务。
- **摄像头和麦克风**供请求拍照、视频或录音的网页使用。请仅向你信任的网站授权。
- **照片**用于选择要上传的照片或视频，或将你选择保存的媒体添加到图库。使用系统选择器时，你可以只分享选中的项目。

你可以在设备的系统设置中管理权限。拒绝某项权限可能使对应功能无法使用。

## 4. 崩溃诊断与可选分析

**崩溃诊断**用于定位和修复故障。正式版会向 [Sentry](https://sentry.io/privacy/) 发送事件标识、时间、异常类别、线程和调用栈地址、应用版本、构建号及系统版本。发送前会过滤错误原文、网页地址、请求头和附件。此功能独立于下方的使用分析开关。

**使用分析**用于了解哪些功能有帮助。开启「设置 → 帮助改进 WebAgents」后，正式版会向 [PostHog](https://posthog.com/privacy) 发送随机安装标识、平台和应用版本，以及添加服务、切换会话、连接或加载结果等事件。数量和耗时按区间记录。随机标识可将同一次安装的多次使用关联起来。关闭后，应用停止发送分析事件并清理本地待发队列。已收到的事件不会因此自动删除。

两项功能均不录制屏幕或网页会话。我们不将主机名、服务名称、目标 IP、端口、搜索词、网页内容或登录凭据作为分析或诊断字段发送。两个服务均使用美国区接收端，可能在你所在地区以外处理数据。建立网络连接时，接收方可见连接的来源 IP。

## 5. 保留、删除和联系

你可以在应用中编辑或删除主机、服务及请求头，并在「设置 → 缓存与网站数据」中清除浏览数据。清除网站数据可能使你退出登录。有关网站自身保存的数据，请联系网站运营方。

诊断和分析记录按各项目的保留设置保存，到期后按服务提供商的机制清理。如需查询、更正或删除我们处理的数据，请发送邮件至 [vinzry@163.com](mailto:vinzry@163.com)。请勿发送密码或访问令牌。由于我们不使用 WebAgents 账号标识事件，可能无法仅凭邮箱定位具体记录。

政策如有调整，我们会在此页面发布新版本并更新日期。

---

# WebAgents Privacy Policy

Version 1.0.0 · Updated December 19, 2026 · [简体中文](#webagents-隐私政策)

This policy covers WebAgents on iPhone, iPad and Mac. You can save and open web services of your choice without creating a WebAgents account.

**Your host and service settings are stored on your device.** Release builds automatically send filtered crash reports to Sentry. PostHog usage analytics is off by default and runs only if you turn on “Help improve WebAgents.” We do not sell your data or use it for advertising tracking.

## 1. Data on your device

WebAgents stores host and service names, addresses, ports, notes, connection settings, last-opened times and app preferences locally. Custom header values marked as sensitive are stored in the system Keychain. Other header values are saved with your local configuration. Mark credentials such as access tokens as sensitive.

The built-in browser may store cookies, cached files and website data to keep you signed in. Removing a service and clearing its website data are separate actions.

## 2. Connections to hosts and websites

WebAgents contacts the destination when you open a page, check service availability or discover services on a host you specify. If periodic checks are enabled, the app also contacts saved services at the selected interval while in the foreground. Destinations may receive your network address, request path, applicable headers and cookies. Others on the network may be able to read data sent over unencrypted HTTP.

Websites and the services they load process what you enter or upload. Opening a page in an external browser shares its URL with that browser. The privacy policies of those providers apply.

If you use the built-in Tailscale connection, WebAgents stores connection state locally and exchanges information needed for sign-in, device registration and networking with Tailscale. You can sign out of Tailscale in the app. See the [Tailscale Privacy Policy](https://tailscale.com/privacy-policy).

## 3. Permissions

- **Local network** lets the app connect to and check hosts and services on your network.
- **Camera and microphone** let websites request photos, video or audio. Grant access only to sites you trust.
- **Photos** lets you select photos or videos to upload or add media you choose to save to your library. The system picker lets you share only selected items.

You can manage permissions in system settings. Denying access may prevent the corresponding feature from working.

## 4. Crash reports and optional analytics

**Crash reports** help us diagnose and fix failures. Release builds send [Sentry](https://sentry.io/privacy/) an event ID, timestamp, exception category, thread and stack addresses, app version, build number and operating system version. We filter out raw error messages, web addresses, request headers and attachments before sending reports. Crash reporting operates independently of the analytics setting.

**Usage analytics** helps us understand which features are useful. If you enable “Help improve WebAgents” in Settings, release builds send [PostHog](https://posthog.com/privacy) a random installation ID, platform, app version and events such as adding a service, switching sessions and connection or page load outcomes. Counts and durations are grouped into ranges. The ID can link events from the same installation. Turning this option off stops analytics transmission and clears the local queue. It does not automatically delete events already received.

Neither feature records your screen or web sessions. We exclude host and service names, destination IP addresses, ports, search terms, page content and credentials from analytics and diagnostic fields. Both providers use US ingestion endpoints and may process data outside your region. A network connection exposes its source IP address to the recipient.

## 5. Retention, deletion and contact

You can edit or delete hosts, services and headers in the app. To clear browsing data, go to Settings and open the cache and website data section. Clearing website data may sign you out. Contact the relevant website operator about information it retains.

Diagnostic and analytics records are kept according to each project's retention settings and removed under the provider's expiry process. For questions or requests to access, correct or delete data we process, email [vinzry@163.com](mailto:vinzry@163.com). Please do not send passwords or access tokens. Because we do not tie events to a WebAgents account, we may be unable to locate a specific record using your email address alone.

We will publish changes on this page and update the date above.
