<p align="center">
  <img src="docs/assets/xtq-icon.png" width="168" height="168" alt="XTQ icon">
</p>

<h1 align="center">XTQ</h1>

<p align="center">
  面向 X Android（<code>com.twitter.android</code>）的 LSPosed/Xposed 增强模块
  <br>
  An LSPosed/Xposed enhancement module for X Android
</p>
<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/com.tianqianguai.xtq/stargazers"><img src="https://img.shields.io/github/stars/Xposed-Modules-Repo/com.tianqianguai.xtq?style=for-the-badge&logo=github&label=Star" alt="GitHub Stars"></a>
  <a href="https://t.me/XTQ_Offical"><img src="https://img.shields.io/badge/Telegram-XTQ__Offical-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Official Group"></a>
  <a href="https://t.me/zhongjitianqianguai3"><img src="https://img.shields.io/badge/Telegram-Release_Channel-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="软件发布频道 / Release Channel"></a>
</p>
<p align="center">
你的 Star 是我持续适配和更新 XTQ 的最大动力。每一颗 Star 都对我至关重要！<br>
Your Star is my biggest motivation to keep XTQ compatible and up to date. Every Star is incredibly important to me!
</p>

当前公开版本：`12.54.3-prod.01`（versionCode 90）。<br>
Current public release: `12.54.3-prod.01` (versionCode 90).

主要适配版本：X `12.54.3-prod.01`（`312543001`）。<br>
Primary supported X version: `12.54.3-prod.01` (`312543001`).

## 本版更新 / This release

- 适配 X 12.54.3-prod.01，改进 X 更新后对翻译、刷新和媒体菜单的自动识别。<br>
  Updated XTQ for X 12.54.3-prod.01 and improved detection of translation, refresh and media menu components after X updates.
- 新增“保存 GIF”悬浮按钮，即使右上角没有菜单也能保存动图。<br>
  Added a floating “Save GIF” button that works even when the top-right menu is missing.
- 修复长按 GIF 时缺少“保存”或点击后弹出会员提示的问题。<br>
  Fixed missing Save actions and subscription prompts when saving a GIF with a long press.
- 开启“优先使用 Re:X”后，仍可通过这两种方式保存 GIF。<br>
  Both GIF save options remain available with “Prefer Re:X” enabled.
- 修复部分 GIF 保存后仍是 MP4 的问题。<br>
  Fixed an issue that left some GIFs as MP4 files.
- 修复自动翻译有时不按指定语言翻译的问题。<br>
  Fixed automatic translation sometimes ignoring the selected language.

已知问题：复制或分享的 X 链接仍可能带有部分参数。<br>
Known issue: Some parameters may remain in X links you copy or share.

## 功能 / Features

- **浏览历史**：在 X 内注入的侧边栏浏览历史，仅记录用户明确打开的帖子、视频或 GIF；不会记录滚动曝光、自动播放或仅查看图片。历史仅保留在本机并保持私密，支持全文搜索、重新打开记录和清空历史，不上传任何数据；列表按可见内容加载，减少打开等待。旧版截断记录需再次浏览后补全正文。<br>
  **Browsing history**: Injected inside X's sidebar, local browsing history records only posts, videos, or GIFs that the user explicitly opens; it does not record scroll exposure, autoplay, or image-only viewing. History stays local and private, supports full-text search, reopening entries and clearing history, and uploads no data. Visible rows are loaded as needed to reduce opening delays. Revisit older truncated entries to fill in their full text.
- **链接净化**：移除复制、分享和应用内跳转时 X 链接中的已知跟踪参数，并支持选择或配置分享域名。<br>
  **Link cleanup**: Removes known tracking parameters from X links copied, shared, or opened in the app, with selectable and configurable share domains.
- **原图与媒体下载**：图片查看页提供“保存原图”和多图“全部保存”，图片按钮与视频/GIF 下载接管分别控制；XTQ 管理的图片保存使用自定义目录和命名，默认配置保留 X 原生图片保存行为。视频与 GIF 下载优先选择非 HLS 最高码率直链；开启视频接管时，为原生隐藏下载项且有有效下载文件的视频补出入口。<br>
  **Original images and media downloads**: Adds “Save original” and multi-image “Save all” actions, with separate controls for image buttons and video/GIF download takeover. Images saved through XTQ use its custom folders and filenames; default settings retain X's native image saving. Video and GIF downloads prefer the highest-bitrate non-HLS direct variant. With takeover enabled, eligible videos with a supported file gain a download action even when the native menu hides it.
- **GIF 下载**：长按动图选择“保存”，或打开动图后点击“保存 GIF”悬浮按钮。XTQ 会将 X 明确标为 GIF 的 MP4 动图自动转为循环播放的 .gif 文件。无法识别来源类型或转换失败时保留原文件。<br>
  **GIF downloads**: Long-press a GIF and choose “Save”, or open it and tap the floating “Save GIF” button. XTQ converts MP4 animations marked as GIFs by X into looping .gif files. It keeps the original file if the source type is unknown or conversion fails.
- **直播回放下载**：视频下载由 XTQ 接管时，可将已结束的未加密、连续 MPEG-TS 直播回放保存为 `.ts` 文件。<br>
  **Broadcast replay downloads**: When XTQ handles video downloads, saves ended broadcasts with continuous unencrypted MPEG-TS replays as `.ts` files.
- **原生翻译增强**：复用 X 原生翻译自动处理符合条件的短帖和回复，在自动翻译结果中保留原文；目标语言默认跟随 X，也可明确选择固定语言。空正文会跳过，待处理内容会及时刷新，手动翻译路径保持不变。<br>
  **Native translation enhancements**: Reuses X's native translation flow to automatically translate eligible short posts and replies while preserving the original text; the target follows X by default or can be set explicitly. Empty bodies are skipped and pending work is refreshed promptly; manual translation remains unchanged.
- **译文复用**：在同次 X 运行中，复用同帖、同正文、同目标语言已完成的自动译文；已完成结果可直接用于重建后的页面。正文或目标语言变化时分别处理，并保留逐帖原文或译文选择。<br>
  **Translation reuse**: During the same X process, completed automatic translations can be reused for the same post, text and target language after page recreation. Changed text or target languages are handled separately, and each post's original or translated text choice is retained.
- **内容过滤**：可隐藏推广内容、推广用户和个人主页关注推荐，关闭帖子内横向轮播并减少页面提示条；广告帖子过滤覆盖帖子详情中的嵌套模块。<br>
  **Content filtering**: Can hide promoted posts, promoted accounts and profile follow suggestions, disable horizontal media carousels and reduce banners; promoted-post filtering also covers nested modules in post details.
- **视频播放控制**：可选关闭视频播放结束后自动进入下一个视频；该选项与帖子内横向轮播独立，仍可手动切换，默认关闭。<br>
  **Video playback control**: Optionally stops automatic movement to the next video after playback; this is independent of the in-post horizontal carousel, and videos remain switchable manually. It is off by default.
- **媒体显示选项**：提供敏感媒体显示和高质量视频选项；高清播放优先选择可用的高码率直连源，不改变 X 画质菜单中的“自动”选项文字。<br>
  **Media display options**: Provides sensitive-media display and high-quality video options. High-quality playback prefers an available higher-bitrate direct source without changing the Auto label in the X quality menu.
- **设置与反馈**：设置按类别分组并支持展开或收起，调整会自动保存并显示保存反馈；浏览历史入口随 X 语言本地化。<br>
  **Settings and feedback**: Groups settings into collapsible categories, saves changes automatically with save feedback, and localizes the browsing-history entry to X's language.
- **界面主题**：可选让 XTQ 设置页与浏览历史跟随 X 当前深浅色外观，即使 X 与系统外观不同也跟随 X；默认关闭，关闭后继续跟随系统。<br>
  **Theme appearance**: XTQ Settings and browsing history can optionally follow the active light/dark appearance selected in X, even when it differs from the system. Off by default; when off, they continue to follow the system.

首次使用主题同步时，先打开 X，再打开 XTQ 设置；如外观尚未刷新，可返回 X 后再次打开 XTQ 设置。<br>
To sync the theme for the first time, open X and then XTQ Settings. If the appearance has not refreshed yet, return to X and reopen XTQ Settings.
- **桌面图标**：可选隐藏 XTQ 的系统桌面图标；仍可从 LSPosed 模块管理中打开 XTQ 设置，默认显示。<br>
  **Launcher icon**: Optionally hides the XTQ icon from the system launcher; XTQ settings remain available from the LSPosed module manager, and the icon is shown by default.
- **动态适配**：浏览历史、翻译、图库、视频下载、播放及过滤等功能可在本机重新定位部分组件并缓存结果。X 改变功能逻辑时仍可能需要更新 XTQ。<br>
  **Dynamic compatibility**: XTQ can locate and cache components for history, translation, the gallery, video downloads, playback and filtering on your device. Changes to X behavior may still require an XTQ update.
- **持续暂停话题**：在受支持的 X 版本中保留你选择暂停的话题，直到你在 X 内取消选择。<br>
  **Keep topics paused**: Retains your selected paused topics on supported X versions until you unpause them in X.
- **配置迁移**：支持 JSON 设置导入与导出，不导出浏览历史。<br>
  **Settings transfer**: Imports and exports settings as JSON without browsing history.
- **下载命名**：提供账号名、昵称、用户 ID、帖子 ID 及时间戳等命名格式，也支持“账号名_时间戳”和自定义模板；单媒体不加多余序号，多媒体保留序号。<br>
  **Download filenames**: Offers naming formats using usernames, display names, user IDs, post IDs, or timestamps, including username_timestamp and custom templates; single-media files omit an unnecessary sequence suffix and multiple files retain their sequence numbers.
- **自动刷新控制**：可保留重启或返回首页时的缓存内容，手动刷新和无缓存加载保持可用，默认关闭。<br>
  **Automatic refresh control**: Can retain cached Home content across restarts and returns; manual refresh and loading without a cache remain available. Off by default.
- **首页直播空间栏**：可选隐藏首页直播与 Spaces 栏，空间功能和其他入口保留，默认关闭。<br>
  **Home live and Spaces bar**: Optionally hides the Home bar while preserving Spaces and other entry points. Off by default.

- **Re:X 共存**：可选“优先使用 Re:X”，默认关闭；让出指定重叠功能并隐藏对应设置，原设置值仍保留。浏览历史、翻译、XTQ 图片和 GIF 保存、最高画质和停止自动连播仍由 XTQ 控制。Re:X 视频下载的目录与命名由 Re:X 配置；此选项不会自动启用 Re:X 或修改其配置。<br>
  **Re:X coexistence**: Optional “Prefer Re:X” mode is off by default. It yields selected overlapping features and hides their controls while preserving saved values. Browsing history, translation, XTQ image and GIF saving, highest-quality playback and stop-auto-advance remain under XTQ control. Re:X manages its own video download folders and filenames; this option does not enable Re:X or modify its configuration.

- **版本提醒**：XTQ 与 X 版本不匹配时在现有版本卡片显示红色加粗提示，不禁用功能。<br>
  **Version warning**: Displays a bold red warning in the version card when XTQ and X versions differ, without disabling features.
- **社区与更新**：设置内提供项目主页、交流群和发布频道入口。<br>
  **Community and updates**: Settings link to the project, community group and release channel.
- **问题反馈**：诊断信息包含模块加载状态、功能触发和处理结果，以及卡顿、翻译和下载耗时，帮助定位异常。<br>
  **Problem reports**: Diagnostics include module loading status, feature activity and outcomes, and performance statistics for slowdowns, translation and downloads to help locate issues.

- **模块界面语言与版本**：可选择跟随系统、简体中文或 English；设置页同时显示 XTQ 与 X 版本，语言选择会保存。<br>
  **App language and version**: Choose system default, Simplified Chinese or English; Settings shows both XTQ and X versions and retains your language choice.
- **排查文件分享**：在 XTQ 设置中点“分享排查信息”，可将诊断日志导出为文本附件。报告会说明本次是否收到 X 的回应。没有已保存的记录时，XTQ 会提示如何重试。<br>
  **Sharing diagnostics**: Tap “Share info” in XTQ Settings to export logs as a text attachment. The report indicates whether X responded. If no logs are available, XTQ explains how to retry.

## 兼容性 / Compatibility

- 本版主要适配 X 12.54.3-prod.01。其他版本的兼容记录请参阅对应历史 Release。<br>
  This release targets X 12.54.3-prod.01. See past releases for other compatibility records.

每次 X 更新后，我都需要分析变化、构建候选并进行实机验证。<br>
After each X update, I analyze changes, build candidates, and test on real devices.

你的 Star 是我持续适配和更新 XTQ 的最大动力。每一颗 Star 都对我至关重要！<br>
Your Star is my biggest motivation to keep XTQ compatible and up to date. Every Star is incredibly important to me!
https://github.com/Xposed-Modules-Repo/com.tianqianguai.xtq
