# Changelog

## 12.54.4-prod.01（versionCode 92）

- 新增「记录刷视频历史」，默认关闭。开启浏览历史和这项设置后，全屏刷到的视频播放约 2 秒才会记入历史，快速划过的不记。<br>
  Added optional history for videos you swipe to. Enable it alongside browsing history to record videos after about two seconds of full-screen playback. Quick skips don’t count.
- 新增「刷新后保持阅读位置」，默认关闭。首页更新时尽量留在刚才看到的帖子上，需要看新帖时仍可手动回顶。<br>
  Added “Keep reading position after refresh”. It’s off by default. Stay on the post you were reading when Home refreshes, and return to the top whenever you like.
- 新增回复关键词屏蔽。点回复旁的按钮，直接从原文选词或自己输入，选择范围和时长后保存到当前 X 账号的官方屏蔽词库。<br>
  Mute words directly from a reply. Select part of the original text or enter a phrase, choose where and how long to mute it, then save it to your X account’s muted words.
- XTQ 可在本机折叠命中的回复。点开查看原因、单独展开这一条，或把作者加入白名单。<br>
  XTQ can collapse matching replies on your device. See why a reply was hidden, expand just that reply or allow the author.
- 长按帖子中的普通视频即可选择「保存视频」，也可以继续用播放页菜单下载。<br>
  Long-press a video in a post to save it, or use the player menu as before.
- 下载通知新增已下载大小、平均速度和预计剩余时间。直播回放显示已完成的分段，GIF 转换时会单独提示。<br>
  Download notifications show the amount saved, average speed and time remaining when available. Replays show completed segments, and GIF conversion has its own status.
- 支持更长的直播回放，改进批量保存图片时的排队和取消处理。<br>
  Added support for longer broadcast replays and improved queuing and cancellation when saving multiple images.
- 修复长帖翻译后原文被截短的问题，改善滚动后切换原文与译文的体验。<br>
  Fixed truncated originals in translated long posts and improved switching between the original and translation after scrolling.
- 自动翻译遇到 X 限流时会先暂停，再逐步恢复。仍可手动尝试翻译。<br>
  Automatic translation now pauses and backs off when X limits requests. You can still try translating manually.
- 设置重新分组，支持中英文搜索，点结果即可展开对应分组并高亮选项。<br>
  Settings are grouped by task. Search in Chinese or English and tap a result to reveal and highlight it.
- 统一了各类弹窗的外观，改进设置自动保存、旧配置导入、历史记录更新和评论区滚动。<br>
  Updated dialogs and improved autosave, importing older settings, history updates and scrolling through replies.
- 适配 X 12.54.4-prod.01，改善 X 更新后的兼容性。<br>
  Updated XTQ for X 12.54.4-prod.01 and improved how it handles changes in X.

## 12.54.3-prod.01（versionCode 91）

- 修复部分设备上滚动帖子评论区时严重卡顿的问题。<br>
  Fixed severe stuttering on some devices when scrolling through replies.

## 12.54.3-prod.01（versionCode 90）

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

## 12.54.2-prod.01（versionCode 89）

- 适配 X 12.54.2，恢复浏览历史全文搜索、自动翻译和媒体下载菜单。<br>
  Updated XTQ for X 12.54.2, restoring full-text history search, automatic translation and the media download menu.
- 修复切回原文后重新打开帖子时可能再次显示译文的问题。<br>
  Fixed an issue where a translation could reappear after you chose the original text and reopened the post.

## 12.54.1-prod.01（versionCode 88）

- 适配 X 12.54.1-prod.01，恢复浏览历史、自动翻译、媒体下载和广告过滤等功能。<br>
  Updated XTQ for X 12.54.1-prod.01, restoring browsing history, automatic translation, media downloads and ad filtering.
- 新增 GIF 自动转换。由 XTQ 下载时，X 明确标为 GIF 的 MP4 动图会自动保存为循环播放的 .gif 文件，无需额外设置。<br>
  XTQ now automatically converts MP4 animations marked as GIFs by X into looping .gif files. No extra setup is needed.
- 普通视频和无法确认类型的媒体保留原格式。转换失败时保留 MP4。<br>
  Regular videos and media of unknown type keep their original format. If conversion fails, XTQ keeps the MP4.
- 修复退出图库后“保存原图”按钮可能留在其他页面的问题。<br>
  Fixed an issue where the Save original button could remain on screen after leaving the gallery.

已知问题：复制或分享的 X 链接仍可能带有部分参数。<br>
Known issue: Some parameters may remain in X links you copy or share.

## 12.53.0-prod.01（versionCode 87）

- 修复部分 X 12.53 安装包中，侧栏缺少“浏览历史”入口的问题。<br>
  Fixed a missing Browsing history shortcut in the sidebar on some builds of X 12.53.
- 改进 X 启动时的版本识别，避免同一版本因安装来源不同而选错适配方案。<br>
  XTQ now identifies the X version more reliably at startup, even when the same version comes from different sources.

XTQ 87 替代已撤回的 86 版，已安装 86 版的用户可直接覆盖更新。<br>
XTQ 87 replaces the withdrawn 86 release. You can update directly from version 86.

## 12.53.0-prod.01（versionCode 86，已撤回 / Withdrawn）

- 适配 X 12.53.0-prod.01，恢复浏览历史入口、自动翻译、视频下载和首页刷新控制。<br>
  Updated for X 12.53.0-prod.01, restoring the browsing history shortcut, automatic translation, video downloads and Home refresh controls.
- 修复再次打开长帖时，浏览历史中的完整正文可能被短预览覆盖的问题。<br>
  Fixed an issue where reopening a long post could replace its full text in browsing history with a short preview.
- 优化图库加载，减少打开图片和切换多图时的卡顿。<br>
  Reduced stutter when opening images and swiping through a gallery.
- 切换翻译目标语言后，排队中的翻译会按新选择处理。<br>
  Queued translations now use the newly selected target language.
- 改进诊断日志补传，解决部分设备上 XTQ 只能导出旧记录的问题。<br>
  Improved log recovery on devices where XTQ could only export older records.
- 若 X 未响应，可导出已有记录，或打开 X 后返回 XTQ 自动重试。<br>
  If X does not respond, share saved logs or open X and return to XTQ to retry automatically.

## 12.52.0-prod.01（versionCode 85）

- 适配 X 12.52.0-prod.01。<br>
  Supports X 12.52.0-prod.01.
- 修复浏览历史入口和返回定位。<br>
  Fixed browsing history access and return navigation.
- 修复自动翻译及原文/译文选择保留。<br>
  Fixed automatic translation and retention of original/translated text choices.
- 恢复视频下载和 GIF 保存入口，修复停止自动连播。<br>
  Restored video downloads and GIF saving, and fixed stopping auto-play.
- 修复广告（Ad）过滤不生效的问题。<br>
  Fixed ad filtering not working.
- 修复个人主页关注推荐过滤和 X 主题同步。<br>
  Fixed profile follow suggestions filtering and X theme syncing.
- 移除平板专用布局和侧栏过滤设置。<br>
  Removed tablet-specific layout and sidebar filtering settings.

## 12.51.0-prod.01（versionCode 84）

- 适配 X 12.51.0-prod.01，保留 X 12.48 起的适配，移除更早版本的专用兼容逻辑。<br>
  Updated for X 12.51.0-prod.01. Version-specific support now starts at X 12.48.
- 扩展浏览历史、翻译、媒体下载和播放等功能的动态适配，减少 X 更新后因内部名称变化造成的失效。<br>
  Expanded automatic compatibility checks for browsing history, translation, media downloads and playback when X renames internal components.
- 修复译文下方原文多出附件短链接、同名图片同时保存时冲突，以及部分设备主题同步失败的问题。<br>
  Fixed extra media links below translations, filename conflicts during simultaneous image saves, and theme sync failures on some devices.
- 更新设置页和诊断分享。在 X 12.49 上新增平板首页换位、隐藏热点和保持话题暂停选项。<br>
  Updated settings and diagnostic sharing. On X 12.49, you can swap tablet Home columns, hide trends and keep topics paused.

## 12.50.0-prod.01（versionCode 83）

- 适配 X 12.50.0-prod.01。<br>
  Supports X 12.50.0-prod.01.

## 12.49.0-prod.01（versionCode 82）

- 适配 X 12.49.0-prod.01。<br>
  Supports X 12.49.0-prod.01.
- 修复首次从浏览历史打开帖子时，侧栏仍遮住详情的问题。<br>
  Fixed the sidebar covering post details on the first open from Browsing History.
- 恢复全屏播放器中由 XTQ 接管的「下载视频」入口。<br>
  Restored the XTQ Download Video action in the full-screen player.

## 12.48.1-prod.01（versionCode 81）

- 适配 X 12.48.1-prod.01。<br>
  Supports X 12.48.1-prod.01.
- 修复 X 版本识别完成后自动翻译停止的问题。<br>
  Fix automatic translation stopping once the X version is resolved.

## 12.48.0-prod.01（versionCode 80）

- 适配 X 12.48.0-prod.01。<br>
  Supports X 12.48.0-prod.01.
- 历史数据暂时读取失败时，保留已有记录。<br>
  Keep existing history when a read temporarily fails.
- 修复旧设置草稿覆盖新值的问题，保存失败时可以重试。<br>
  Prevent older drafts from overwriting newer settings and allow failed saves to be retried.
- 清理未完整下载的文件，保留原图格式和相对下载目录。<br>
  Clean up incomplete downloads and preserve original image formats and relative download folders.
- 修复部分外语帖的语言判断和自动翻译重试。<br>
  Fix language detection and translation retries for some posts.

## 12.46.1-prod.01（versionCode 79）

- 适配 X 12.46.1-prod.01。<br>
  Supports X 12.46.1-prod.01.
- 修复部分帖子没有自动翻译，以及首页译文进入帖子详情后消失的问题。<br>
  Fixed missing automatic translations on some posts and translations disappearing when opening a post from Home.

## 12.45.1-prod.01（versionCode 78）

- 适配 X 12.45.1-prod.01。<br>
  Supports X 12.45.1-prod.01.
- 分享用的诊断文件会自动清理过期缓存，并限制缓存数量和大小。<br>
  XTQ now clears expired cached troubleshooting attachments and caps their number and size.
- 为了方便那些一直找历史版本的人，附上对应版本 X。<br>
  For anyone looking for older versions, I’ve included the matching X build.

## 12.44.0-prod.01（versionCode 77）

- 适配 X 12.44.0-prod.01。<br>
  Supports X 12.44.0-prod.01.
- 从浏览历史打开帖子后，返回直接恢复历史列表及滚动位置，修复手势返回时的首页闪现。<br>
  Returning from a post opened in Browsing History restores the list and scroll position without flashing the Home timeline.
- 修复自动翻译后回复原文开头多出被回复用户名的问题。<br>
  Removes the extra reply-recipient username from the start of the original text shown with automatic translations.
- 修复头像原图下载失败。使用自定义命名或目录保存图片时直接下载。<br>
  Fixes original avatar downloads. Images save directly with custom filenames or folders.
- 支持将已结束的未加密、连续 MPEG-TS 直播回放下载为 .ts 文件。<br>
  Adds .ts downloads for ended broadcasts with continuous unencrypted MPEG-TS replays.
- 更新可选的媒体下载弹窗样式。<br>
  Refreshes the optional media download dialog.

## 12.42.0-prod.01（versionCode 76）

- 适配 X 12.42.0-prod.01，继续支持浏览历史、自动翻译、媒体保存和播放控制等既有功能。<br>
  Supports X 12.42.0-prod.01 with existing features including browsing history, automatic translation, media saving, and playback controls.
- 修复侧栏「浏览历史」的时钟图标。<br>
  Fixes the clock icon next to Browsing History in the sidebar.
- 修复部分视频的播放菜单缺少「下载视频」入口的问题。<br>
  Restores the Download Video option in the playback menu for affected videos.

## 12.41.0-prod.01（versionCode 74）

- 适配 X 12.41.0-prod.01，更新浏览历史、自动翻译、原图保存与视频/GIF 下载、最高画质、停止自动连播、广告过滤及自动刷新控制等既有功能。<br>
  Updates existing features for X 12.41.0-prod.01, including browsing history, automatic translation, original-image saving and video/GIF downloads, highest-quality playback, stop-auto-advance, ad filtering, and automatic refresh control.
- 新增默认关闭的“跟随 X 深色模式”开关，让 XTQ 设置页与浏览历史跟随 X 当前外观；即使 X 与系统外观不同也跟随 X。关闭时仍保留原有跟随系统行为。<br>
  Adds an off-by-default “Follow X light/dark theme” switch for the XTQ Settings and Browsing history screens. It follows the active appearance selected in X even when it differs from the system; when off, the existing follow-system behavior remains.

## 12.40.0-prod.01（versionCode 73）

- 适配 X 12.40.0-prod.01，更新浏览历史、自动翻译、原图与视频下载、最高画质、停止自动连播、广告过滤和自动刷新控制。<br>
  Supports X 12.40.0-prod.01 with updated browsing history, automatic translation, original-image and video downloads, highest-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 修复新版原图识别、媒体浏览历史记录及详情页广告过滤。<br>
  Fixes original-image recognition, media browsing-history recording and ad filtering in post details for the new X version.
- 新增已完成译文复用，减少进入详情、查看图片或视频以及切页返回时的重复自动翻译；保留原文切换与目标语言选择。<br>
  Reuses completed translations to reduce repeated automatic translation when opening details, viewing images or videos, and returning from other pages; original-text and target-language choices remain available.
- 新增版本不匹配警示，在设置中标明适配版本与当前 X 版本，提醒匹配版本后再反馈。<br>
  Adds a version-mismatch warning in Settings showing the supported and installed X versions, with a reminder to match versions before reporting issues.

## 12.39.0-prod.01（versionCode 72）

- 适配 X 12.39.0-prod.01，更新浏览历史、自动翻译、原图与视频下载、最高画质、停止自动连播、广告过滤和自动刷新控制。<br>
  Supports X 12.39.0-prod.01 with updated browsing history, automatic translation, original-image and video downloads, highest-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 修复新版视频与 GIF 下载的媒体识别，恢复侧栏浏览历史入口及其时钟图标。<br>
  Fixes media recognition for video and GIF downloads in the new X version and restores the browsing-history sidebar entry and its clock icon.

## 12.38.1-prod.01（versionCode 71）

- 适配 X 12.38.1-prod.01，更新浏览历史、自动翻译、原图与视频下载、最高画质、广告过滤和自动刷新控制。<br>
  Supports X 12.38.1-prod.01 with updated browsing history, automatic translation, original-image and video downloads, highest-quality playback, ad filtering and automatic refresh control.
- 修复新版视频下载入口与停止自动连播，保留手动切换视频。<br>
  Fixes the video download entry and stop-auto-advance behavior in the new X version while preserving manual video switching.
- 修复新版浏览历史的时钟图标，并清理帖子分享链接新增的归因参数。<br>
  Fixes the browsing-history clock icon in the new X version and removes the new attribution parameter from shared post links.

## 12.37.2-prod.01（versionCode 70）

- 适配 X 12.37.2-prod.01，更新浏览历史、自动翻译、图库与视频下载、最高画质、停止自动连播、广告过滤和自动刷新控制。<br>
  Supports X 12.37.2-prod.01 with updated browsing history, automatic translation, gallery and video downloads, highest-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 修复摘要重访覆盖历史全文，以及分享链接净化未写回的问题。<br>
  Fixes previews overwriting full text in history and link cleanup not being applied to shared intents.
- 修复部分图片原图地址及自定义命名处理；设置保存失败时保留待保存内容并提示重试。<br>
  Fixes original-image URLs and custom naming for affected images; unsaved settings are retained with a retry prompt when saving fails.
- 改进翻译语言判断和下载结果排查信息。<br>
  Improves translation language detection and troubleshooting details for download outcomes.

## 12.36.1-prod.01（versionCode 68）

- 适配 X 12.36.1-prod.01，恢复浏览历史、自动翻译、原图与视频下载、最高画质、停止自动连播、广告过滤及自动刷新控制的新版兼容性。<br>
  Supports X 12.36.1-prod.01, restoring compatibility for browsing history, automatic translation, original-image and video downloads, highest-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 改进排查信息分享，准备附件时显示进度提示，并标注日志时间、版本、会话及记录完整性，便于识别旧日志和缺失记录。<br>
  Improves troubleshooting sharing with preparation feedback and log timestamps, versions, sessions and completeness indicators to identify older or missing records.

## 12.35.0-prod.01（versionCode 66）

- 适配 X 12.35.0-prod.01，恢复浏览历史、自动翻译、原图与视频下载、最高画质、停止自动连播、广告过滤及自动刷新控制的新版兼容性。<br>
  Supports X 12.35.0-prod.01, restoring compatibility for browsing history, automatic translation, original-image and video downloads, highest-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 修复新版侧栏中浏览历史的图标，恢复时钟样式。<br>
  Fixes the browsing-history icon in the new sidebar, restoring its clock appearance.
- 改进排查信息，补充模块加载状态与更完整的性能统计，便于定位问题。<br>
  Improves troubleshooting reports with module loading status and more complete performance statistics to help diagnose issues.

## 12.34.0-prod.01（versionCode 64）

- 适配 X 12.34.0-prod.01，恢复浏览历史、自动翻译、原图保存、高清播放、停止自动连播、广告过滤与自动刷新控制的新版兼容性。<br>
  Supports X 12.34.0-prod.01, restoring compatibility for browsing history, automatic translation, original-image saving, high-quality playback, stop-auto-advance, ad filtering and automatic refresh control.
- 修复新版视频下载菜单入口；开启 XTQ 视频接管后，有有效下载文件的原生禁止下载视频也可显示下载项。<br>
  Fixes the video download menu in the new X version; with XTQ takeover enabled, videos that hide native downloads can show a download action when a supported file is available.

## 12.33.1-prod.01（versionCode 63）

- 适配 X 12.33.1-prod.01，修复新版最高画质选择。<br>
  Supports X 12.33.1-prod.01 and fixes highest-quality video selection for this version.
- 修复“分享排查信息”在日志较多时无响应，改为分享完整文本文件，并附上当前模块、X 版本及导出时间。<br>
  Fixes unresponsive troubleshooting sharing with large logs by sending a complete text file with current XTQ/X versions and export time.
- 新增模块界面语言选择：跟随系统、简体中文和 English；设置页显示模块版本，并统一语言弹窗样式。<br>
  Adds app-language selection: system default, Simplified Chinese and English, plus the module version in Settings and a matching language-dialog style.

## 12.33.0-prod.01（versionCode 62）

- 修复浏览历史点击后先返回首页、长时间等待才打开帖子的问题，现可直接进入帖子详情。<br>
  Fixes history entries returning to Home and taking too long to open; entries now open post details directly.
- 适配 X 12.33.0-prod.01，恢复浏览历史、自动翻译、原图保存、视频下载、最高画质、停止自动连播及广告过滤的新版兼容性。<br>
  Supports X 12.33.0-prod.01, restoring browsing history, automatic translation, original-image saving, video downloads, highest-quality playback, stop-auto-advance and ad filtering for this version.

## 12.32.0-prod.01（versionCode 61）

- 新增浏览历史全文搜索，支持正文、作者和帖子 ID；优化历史页打开速度。<br>
  Adds full-text browsing-history search by body, author and post ID, with faster history opening.
- 适配 X 12.32.0-prod.01，保留翻译、原图保存、视频下载和播放控制。<br>
  Supports X 12.32.0-prod.01 while preserving translation, original-image saving, video downloads and playback controls.
- 新增“账号名_时间戳”文件名和自定义命名模板，保留原有命名选项与默认值。<br>
  Adds username_timestamp filenames and custom naming templates while preserving existing options and defaults.
- 修复已有首页缓存时，重启 X 仍自动刷新的问题。<br>
  Fixes automatic refresh on X restart when Home already has cached posts.
- 新增项目主页、交流群和发布频道入口，方便查看更新与反馈。<br>
  Adds project, community-group and release-channel links for updates and feedback.
- 增加卡顿、翻译和下载阶段诊断信息，便于定位问题。<br>
  Adds performance, translation and download-stage diagnostics to help investigate problems.

## 12.31.0-prod.01（versionCode 56）

- 适配 X 12.31.0-prod.01，恢复浏览历史入口与记录、自动翻译的原文与译文显示，以及广告过滤。<br>
  Supports X 12.31.0-prod.01, restoring browsing-history access and recording, original-plus-translated text, and ad filtering.
- 修复新版视频下载、原图保存与自定义命名；单媒体文件不再额外添加 `_1`，多媒体保留序号。<br>
  Fixes video downloads, original-image saving and custom filenames in the new X version; single-media files no longer get an extra `_1`, while multiple files retain their sequence numbers.
- 修复最高画质选择和停止自动播放下一条视频，保留手动切换。<br>
  Fixes highest-quality playback selection and stopping automatic advance to the next video while preserving manual switching.
- 新增“优先使用 Re:X”选项，默认关闭；开启后让出指定重叠功能并隐藏对应设置，关闭后恢复 XTQ 控制与原设置值。<br>
  Adds an optional “Prefer Re:X” mode, off by default. It yields selected overlapping features and hides their controls; turning it off restores XTQ control and saved settings.

## 12.30.0-prod.01（versionCode 51）

- 适配 X 12.30.0-prod.01，恢复浏览历史、翻译与内容过滤的新版兼容性。<br>
  Supports X 12.30.0-prod.01, restoring browsing history, translation and content filtering for this version.
- 修复新版 X 的视频下载菜单、最高画质选择、图库保存，以及停止连播和防自动刷新控制。<br>
  Fixes the video download menu, highest-quality selection, gallery saving, stop-auto-advance and automatic refresh controls in the new X version.
- 修复 X 原生“保存图片”未遵循自定义目录和文件命名的问题；默认设置继续使用原生保存。<br>
  Fixes X's native “Save image” ignoring custom folders and filenames; default settings retain native saving.

部分翻译请求仍可能超时，未取得译文时保留原文。<br>
Some translation requests may still time out; the original text remains when no translation is available.

## 12.29.1-prod.01（versionCode 46）

- 适配 X 12.29.1-prod.01。<br>
  Supports X 12.29.1-prod.01.
- 新增配置导入与导出，可通过 JSON 文件迁移设置；不包含浏览历史。<br>
  Adds settings import and export through JSON files for migration; browsing history is excluded.
- 新增媒体文件命名选项：账号名、昵称或用户 ID 搭配帖子 ID，也可选择仅帖子 ID 或时间戳；默认保留原命名规则。<br>
  Adds media filename options: username, display name, or user ID with the post ID, post ID only, or timestamp; existing naming remains the default.
- 新增阻止自动刷新开关：重启 X 或返回首页时保留已有缓存，手动下拉刷新及无缓存时的加载仍可使用。<br>
  Adds an option to prevent automatic refresh, keeping cached Home posts after restarting X or returning to Home while preserving manual pull-to-refresh and loading without a cache.
- 新增隐藏首页直播与 Spaces 栏的开关，默认关闭，不关闭空间功能。<br>
  Adds an option to hide the Home live and Spaces bar, off by default, while keeping Spaces available.
- 修复隐藏桌面图标后无法从 LSPosed 模块管理打开 XTQ 设置的问题。<br>
  Fixes opening XTQ settings from the LSPosed module manager when the launcher icon is hidden.

## 12.28.0-prod.01（versionCode 45）

- 适配 X 12.28.0-prod.01。
- Supports X 12.28.0-prod.01.
- 恢复该版本的翻译、浏览历史、图库、视频下载、最高画质和停止自动连播流程；目标不匹配时保留 X 原生行为。
- Restores the translation, browsing-history, gallery, video-download, highest-quality, and stop-auto-advance flows for this version; unmatched targets preserve X's native behavior.
- 新增“隐藏桌面图标”设置：启用后隐藏 XTQ 的系统桌面图标，仍可从 LSPosed 模块管理中打开 XTQ 设置；默认显示。
- Adds a “Hide desktop icon” setting. When enabled, it hides XTQ from the system launcher while settings remain available from the LSPosed module manager; the icon is shown by default.
- 保留已有功能和设置默认值；本版本没有移除用户可见功能。
- Existing features and setting defaults are preserved; no user-visible feature was removed.

## 12.27.1-prod.01（versionCode 44）

### 中文

- 修复视频下载失效和最高画质适配；已有功能和设置默认值保留。

### English

- Fixes video downloading and highest-quality adaptation while preserving existing features and defaults.

## 12.27.1-prod.01（versionCode 43）

### 中文

- 适配 X 12.27.1，修复帖子/作者读取、详情过滤、图库、视频下载和最高画质契约。
- 修复帖子/作者读取、详情过滤、图库和视频契约，保留已有功能和设置默认值。

### English

- Supports X 12.27.1 and fixes post/author readers, detail filtering, gallery, video downloads and highest-quality contracts.
- Fixes post/author readers, detail filtering, gallery and video contracts while preserving existing features and defaults.

## 12.27.0-prod.01（versionCode 42）

### 中文

- 适配 X **12.27.0-prod.01**，保留浏览历史、翻译、链接净化、媒体下载、过滤和视频控制，设置默认值不变，无功能移除。
- 修复视频下载被误判为图片，以及错误带入相邻视频的问题；保存当前视频的最高有效码率文件。
- 开启“视频下载接管”时，为原生隐藏下载项、但具有可下载文件的视频补出下载入口。
- 修复图库路由监听，调整翻译请求超时和调度节奏；关闭下载操作弹窗后直接保存。
- 已在 X 12.27.0 实机验证。本次未重跑其他 X 版本和所有旧功能的完整交互矩阵；不承诺所有视频格式均可下载。


### English

- Adapts to X **12.27.0-prod.01**, preserving browsing history, translation, link cleanup, downloads, filtering and video controls. Defaults are unchanged; no features were removed.
- Fixes videos being mistaken for cover images and unrelated videos being included. Saves the current video's highest valid bitrate file.
- With video download takeover enabled, exposes a download action for videos whose native menu hides it when a downloadable file is available.
- Fixes gallery route tracking, adjusts translation timeout and pacing, and saves directly when the action dialog is disabled.
- Verified on a real device running X 12.27.0. Other X versions and the full existing-feature interaction matrix were not retested. Not all video formats are supported.


## 12.25.2-prod.01（versionCode 40）

### 中文

- 保留浏览历史、链接净化、媒体下载、翻译、内容过滤和视频播放控制，已有设置默认值不变，无功能移除。
- 适配 X `12.25.2-prod.01`（`312252001`）。
- 功能开关、媒体字段及帖子/作者读取新增动态识别与缓存回退；不代表所有功能或未来版本均可自动适配。
- 修复回复页面重建后翻译被错误去重，以及敏感媒体未直接显示的问题。
- 更新视频事件与图库生命周期适配。
- 381 项单元测试通过；三种动态解析路径共 72 项过程检查通过。最终安装包实测帖子双语、历史保存/重启保留/重新打开和视频下载，下载文件完整解码通过。
- 本次未重新验证其他 X 版本，也未重跑所有旧功能的完整交互矩阵。

### English

- Preserves browsing history, link cleanup, media downloads, translation, filtering, and video playback controls. Existing defaults are unchanged; no features were removed.
- Supports X `12.25.2-prod.01` (`312252001`).
- Adds dynamic discovery and cached fallback for feature switches, media fields, and post/author readers; this is not universal or future-version compatibility.
- Fixes reply translation being incorrectly deduplicated after page recreation and sensitive media not displaying directly.
- Updates video-event and gallery-lifecycle compatibility.
- Passed 381 unit tests and 72 process checks across three resolution paths. The final APK passed bilingual post display, history saving/restart persistence/reopening, and video downloading with a complete decode check.
- Other X versions and the complete interaction matrix of all existing features were not retested for this release.

## 12.25.0-prod.01（versionCode 36）

### 中文

- 保留浏览历史、链接净化、原图与媒体下载、内容过滤、翻译和视频播放控制等已有功能，设置默认值保持不变。
- 适配 X `12.25.0-prod.01`（`312250001`）。
- 修复部分回复未自动翻译或只显示译文的问题，自动翻译完成后同时保留原文。
- 修复退出图片查看页后“保存原图”按钮残留的问题，覆盖系统返回、工具栏返回与边缘返回。
- 修复打开视频或翻页时误触发下载的问题；用户明确下载后只生成对应文件，后续翻页不追加下载。
- 实机验证回复双语、原图保存、图片返回和视频下载；本次未重新验证其他 X 版本。
- 本次没有新增用户可见功能移除。

### English

- Preserves browsing history, link cleanup, original-image and media downloads, filtering, translation, and video playback controls, with unchanged setting defaults.
- Adapts to X `12.25.0-prod.01` (`312250001`).
- Fixes replies that did not translate automatically or showed only the translation; completed automatic translations now retain the original text.
- Fixes lingering Save Original controls after system Back, toolbar Back, and edge-back gestures.
- Fixes unintended downloads when opening or changing videos. Explicit downloads save the selected content without adding downloads on later page changes.
- Verified bilingual replies, original-image saving, viewer exit, and video downloading on a real device. Other X versions were not retested for this release.
- No additional user-visible features were removed.

## 12.23.1-prod.01（versionCode 26）

### 中文

- 版本号对应已验证的主要适配版本 X `12.23.1-prod.01`（versionCode `312231001`）。
- 完成 X `12.23.1-prod.01` 的链接、媒体、过滤、敏感媒体、高质量视频、浏览历史与翻译适配。
- 自动翻译覆盖符合条件的短帖和回复，自动结果保留原文；目标语言默认跟随 X，也可明确选择固定语言。空正文会跳过，待处理内容会及时刷新，手动翻译路径保持不变。
- 图片保存按钮与视频/GIF 下载接管改为独立开关；关闭后分别保留 X 原生保存或下载方式。
- 新增可选的“不自动跳到下一个视频”设置，与帖子内横向轮播独立，仍可手动切换；既有设置默认值保持不变，该新设置默认关闭。
- 设置按类别分组并支持展开或收起，调整会自动保存并显示保存反馈；浏览历史抽屉入口随 X 语言本地化。
- 广告帖子过滤覆盖帖子详情中的嵌套模块。
- 延续浏览历史、链接净化、原图与媒体下载、广告/推广过滤、敏感媒体直显和清晰视频等既有功能。
- 本版本没有新增用户可见功能移除。

### English

- The version name matches the verified primary target, X `12.23.1-prod.01` (versionCode `312231001`).
- Adapts link, media, filtering, sensitive-media, high-quality-video, browsing-history, and translation behavior for X `12.23.1-prod.01`.
- Automatic translation now covers eligible short posts and replies while preserving the original text; the target follows X by default or can be set explicitly. Empty bodies are skipped, pending work is refreshed promptly, and manual translation remains unchanged.
- Image save buttons and video/GIF download takeover are separate switches; turning either off keeps X's native save or download behavior.
- Adds an optional “Do not automatically move to the next video” setting, independent of the in-post horizontal carousel; videos remain switchable manually, existing defaults are unchanged, and the new setting is off by default.
- Groups settings into collapsible categories, saves changes automatically with save feedback, and localizes the browsing-history drawer entry to X's language.
- Promoted-post filtering now covers nested modules in post details.
- Preserves existing browsing history, link cleanup, original-image and media downloads, ad/promoted-content filtering, sensitive-media display, and high-quality-video features.
- No additional user-visible features were removed in this release.

## 12.21.1-prod.05（versionCode 20）

### 中文

- 版本号直接对应主要适配的 X `12.21.1-prod.05`，便于快速识别兼容版本。
- 新增 X 原生短帖自动翻译，并在自动翻译结果中保留原文；手动翻译路径保持不变。
- 图片查看页新增“保存原图”和多图“全部保存”，视频与 GIF 下载行为保持不变。
- 完成 X `12.21.1-prod.05` 的链接、媒体、过滤、浏览历史与翻译目标适配。
- 移除不受支持的投票结果增强和媒体 URL 复制操作。
- 更新 XTQ 桌面图标。

### English

- The version name now directly matches the primary target, X `12.21.1-prod.05`, for immediate compatibility identification.
- Adds automatic short-post translation through X's native flow and preserves the original text in automatic results; manual translation remains unchanged.
- Adds “Save original” and multi-image “Save all” actions to the image viewer while preserving video and GIF download behavior.
- Adapts link, media, filtering, browsing-history, and translation targets for X `12.21.1-prod.05`.
- Removes the unsupported poll-result enhancement and media URL-copy actions.
- Updates the XTQ launcher icon.

## 0.0.1

### 中文

- 首个官方公开版本。
- 支持链接净化、媒体操作与下载、内容过滤和媒体显示增强。
- 支持 X 内本地浏览历史与独立 Hook 诊断。
- 适配 X 12.20.5 与 12.19.1 的已验证目标。
- X 12.20.5 的投票结果增强仍待继续适配。

### English

- First official public release.
- Supports link cleanup, media actions and downloads, content filtering, and media display enhancements.
- Includes local browsing history inside X and independent Hook diagnostics.
- Adapts the verified targets for X 12.20.5 and X 12.19.1.
- The poll-result enhancement for X 12.20.5 remained to be adapted.
