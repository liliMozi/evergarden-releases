# Changelog / 更新日志

All notable releases of **Evergarden** for macOS and Windows.

## v1.5.6 (2026-12-31)

### Fixes / 问题修复
- [Windows] 修复了在 Windows 上打开系统「另存为」或「打开」文件对话框后，桌面壁纸可能消失且关闭对话框后无法自动恢复的问题；资源管理器重启后现在也会自动恢复桌面壁纸。
  - *[Windows] Fixed an issue on Windows where opening a system Save or Open file dialog could make desktop wallpapers disappear and fail to recover after closing the dialog; wallpapers also now recover automatically if Windows Explorer restarts.*
- [Windows] 修复了 Windows 上打开《赶稿》等交互动态壁纸时可能卡住直至加载超时的问题，并提升不同显卡环境下视频壁纸首帧启动的成功率。
  - *[Windows] Fixed an issue on Windows where opening interactive clip wallpapers such as On Deadline could hang until timing out, and improved first-frame video wallpaper startup reliability across graphics drivers.*
- [Windows] 改进 Windows 安装与卸载体验：覆盖升级时减少文件占用冲突并更可靠地等待旧版退出，在安装目录直接双击卸载程序现在也能正常启动卸载。
  - *[Windows] Improved the Windows installer and uninstaller: reduced file-lock conflicts during in-place upgrades, waited more reliably for the previous copy to exit, and allowed double-clicking the uninstaller in the install folder directly to start uninstalling.*
- 退出或重启 Evergarden 时会立即中止正在等待加载的壁纸任务，避免退出卡顿并让关闭过程更干脆。
  - *Quitting or restarting Evergarden now immediately cancels any slow wallpaper load in progress so the app exits cleanly without hanging.*

## v1.5.5 (2026-12-28)

### What's New / 新功能
- 《星图》的富士山街景重新制作：雨后的地面映出店铺、天空和车辆，黄昏从橙色过渡到深蓝，店里灯光明亮、货架齐全。
  - *Rebuilt the Mount Fuji street in Starmap: wet asphalt reflects the shop, sky, and parked cars, dusk transitions from orange to deep blue, and the shop interior is lit and stocked.*
- 《星图》着陆画面更真实：长城换成有质感的青砖，富士山街景与雪线重新修整，升空和下降途中地面细节也保持清晰；地球各景点之间切换时直接在云层中穿行，宇航员动作更自然。
  - *Upgraded Starmap landings with authentic Great Wall brickwork, refined Mount Fuji streets and snow line, full ground detail through climb and descent, in-cloud travel between Earth sites, and more natural astronaut motion.*
- 正在使用的刊物壁纸有新版本时会自动更新，你调过的设置保持不变。
  - *Active journal wallpapers now update automatically when a new release arrives while preserving your custom settings.*
- 网页壁纸现在可以播放声音，并跟随每块屏幕的壁纸音量、静音和自动避让。
  - *Web wallpapers can now play sound, following each display's wallpaper volume, mute, and automatic ducking.*
- 大幅提升主面板滚动、切页、预览开合、拖拽壁纸与设置页的跟手度和流畅度（大型壁纸库尤为明显），同时降低显卡与内存占用，暖纸观感保持不变。
  - *Significantly improved panel scrolling, tab switching, preview expansion, drag tracking, and Settings responsiveness—especially in large libraries—while reducing graphics and memory load and keeping the warm-paper look.*
- 加快双端切换与恢复 3D 壁纸的显示速度，优化面板关闭后再次打开的衔接体验，并打磨按钮、勾选、折展、搜索框、提示与加载过渡等交互细节。
  - *Sped up switching and resuming 3D wallpapers on both macOS and Windows, smoothed reopening the panel after closing, and polished micro-interactions across buttons, checkmarks, folds, search, tooltips, and loading states.*

### Fixes / 问题修复
- [Windows] 修复多处可能导致应用意外退出的问题：播放带背景音频的 Wallpaper Engine 场景、电脑休眠唤醒或切换显示器与 HDR 模式，以及长时间播放动态壁纸时更加稳定。
  - *[Windows] Fixed several Windows crashes when playing Wallpaper Engine scenes with background audio, after waking from sleep or switching displays/HDR modes, and during long-running wallpaper playback.*
- [Windows] 提升开机登录或资源管理器重启后把壁纸放到桌面上的稳定性，减少短暂的加载失败提示。
  - *[Windows] Improved reliability placing wallpapers on the desktop right after sign-in or when Windows Explorer restarts, reducing brief load failures.*
- [Windows] 改进 Windows 安装程序：避免受残留临时文件占用影响、在所选目录缺少写入权限时给出更明确的换路径提示，并在覆盖安装前留出更充裕时间等待旧版正常退出。
  - *[Windows] Improved the Windows installer to handle locked temporary files, give clearer folder-permission guidance, and wait longer for a running copy of Evergarden to exit cleanly before upgrading.*
- [Windows] 修复更新后《星图》第一次飞往部分景点时画面卡住数秒的问题。
  - *[Windows] Fixed Starmap freezing for several seconds on the first flight to some places after an update.*
- 修复许多 Wallpaper Engine 壁纸特效异常、图层错位、粒子和文字显示不对，以及人物头发等部位缺失的问题。
  - *Fixed many Wallpaper Engine wallpapers showing broken effects, misplaced layers, wrong particles or text, and missing character parts such as hair.*
- 插件命令执行完成后立即刷新操作列表并在执行期间防止重复点击，修复多步骤引导插件偶发提示找不到命令的问题。
  - *Plugin actions now refresh immediately after completing and prevent duplicate clicks while running, fixing occasional "command not found" errors in multi-step plugins.*
- [macOS] 修复《星图》夜晚着陆偶发单帧渲染失败、音频输出快速切换时场景音频重启偶发闪退的问题；短促系统提示音不再压低壁纸声音，切换耳机或音箱后声音恢复更可靠。
  - *[macOS] Fixed rare Starmap night-landing frame errors and scene audio restart crashes during rapid audio output switching; brief system alerts no longer duck wallpaper audio and recovery after changing headphones or speakers is more reliable.*
- 修复官方书架与园刊叠放壁纸展开被裁切在格子内的问题，恢复完整柔和外投影与焦点环，并确保每本园刊顶部只保留一个整刊轮播位。
  - *Fixed stacked decks in Built-in shelves and Journals clipping cards inside grid cells on expand, restored full outer shadows and focus rings, and kept a single whole-journal rotation slot at the top of each journal.*

## v1.5.2 (2026-12-21)

### What's New / 新功能
- 升级 Evergarden 双端实时光追 3D 引擎的画质与能效表现：阴影与反射更干净锐利，动态过渡更平滑，画面静止时显著降低显卡负载与整机耗电。
  - *Upgraded Evergarden's real-time 3D ray-tracing engine on both macOS and Windows with sharper shadows, cleaner reflections, smoother transitions, and substantially lower GPU usage and power draw when the desktop is steady.*
- 更新《星图》（可在《星辰记》卡片一键升级壁纸）：新增独立「月球」轨道视角，将「月球地出」重构为第三人称月球与右上角地球同框构图；金山岭长城新增随真实月相变化的星月夜光与月影，并大幅提升远处城楼与山脊石墙的清晰度。
  - *Updated Starmap (one-click wallpaper update available in Starlight): added a standalone Moon orbital view, redesigned Earthrise into a third-person framing with Earth rising in the upper-right sky, and added real-phase moonlight, lunar shadows, and clearer distant watchtowers to the Great Wall.*

### Fixes / 问题修复
- 修复 macOS 下切换 3D 场景后重新打开壁纸可能闪退或闪烁的问题，并彻底阻止本地图形缓存异常膨胀。
  - *Fixed a macOS graphics cache issue that could cause 3D wallpapers to flicker or close on launch after switching scenes, and stopped the local graphics cache from growing unnecessarily.*
- 修复《星图》河口湖便利店货架与售货机边缘的细微高光闪烁、夜间移动星空出现残影光晕，以及白天撒哈拉沙丘与远处山脊轮廓黑边锯齿的问题。
  - *Fixed subtle specular edge flickering on shelves and vending machines in Lake Kawaguchi, removed trailing glow halos behind moving night stars, and eliminated dark sawtooth edges along sunlit Sahara sand dunes and distant mountain ridges.*

## v1.5.1 (2026-12-21)

### What's New / 新功能
- 壁纸库顶栏新增可折叠搜索（支持 Cmd+F / Ctrl+F 唤起、多关键词匹配、Esc 清空或收起），并将大型 Wallpaper Engine 壁纸库的列表显示上限提升至 5,000 张。
  - *Added collapsible library search (Cmd+F / Ctrl+F with multi-keyword filtering and Esc to clear or close) and raised the large Wallpaper Engine library display limit to 5,000 wallpapers.*
- 壁纸卡片或顶部显示器条中的长名称被省略号截断时，鼠标悬停或键盘聚焦都会浮出自动换行的完整名称提示。
  - *Added wrapped full-title tooltips when long wallpaper names in cards or the top display bar are truncated with an ellipsis, visible on hover or keyboard focus.*

### Fixes / 问题修复
- 修复了「设置 → 账号」里的感谢信点击后无法打开的问题。
  - *Fixed thank-you letters in Settings -> Account not opening when clicked.*
- 修复了后台同步资料或头像与登录续期并发保存时意外掉登录的问题，并补齐保存重试、脱敏后的失效诊断记录以及服务端同设备短时重试宽限保护。
  - *Fixed unexpected account sign-outs when profile or avatar syncing overlapped with session renewal, and added save retries, sanitized sign-out diagnostics, and a brief same-device retry grace window on the server.*
- 大幅提升大型 Wallpaper Engine 壁纸库的打开速度与滚动流畅度：加快了 3D 场景筛查、为超大封面与动图生成压缩缩略图缓存，并启用列表按需加载。
  - *Greatly improved large Wallpaper Engine library opening speed and scrolling smoothness through faster 3D scene filtering, cached compressed thumbnails, and on-demand card loading.*
- 降低了播放 Wallpaper Engine 视频壁纸及面板隐藏期间的内存占用：闲置隐藏面板会自动休眠降低消耗，切换或关闭视频后会及时回收画面缓存。
  - *Reduced memory usage when playing Wallpaper Engine video wallpapers and while the panel is hidden by putting idle panels to sleep and reclaiming graphics memory promptly.*
- 提升了视频壁纸启动稳定性与程序正常退出可靠性，减少打开视频超时和异常退出。
  - *Improved video wallpaper startup reliability and clean app exit stability, reducing video open timeouts and unexpected exits.*

## v1.5.0 (2026-12-19)

### What's New / 新功能
- 全新支持 Evergarden 自研实时光线追踪 3D 引擎（macOS 与 Windows 双端同步）：3D 壁纸与创作者作品现在可直接呈现自然的软阴影、真实环境反光与色彩漫反射、水面波纹倒影、玻璃折射与大气光影，让 3D 画面更有质感、更加漂亮。
  - *Added Evergarden's self-developed real-time ray-tracing 3D engine on both macOS and Windows: 3D wallpapers and creator packages now render with natural soft shadows, colored light bounce, crisp water and metallic reflections, glass refraction, atmospheric fog, and distant clouds for dramatically richer, lifelike 3D imagery.*
- 新增单张壁纸一键原地更新：刊物或市场壁纸发布新版时，壁纸卡片右上角会常驻升级按钮，点击即可单独更新该壁纸并立即在桌面生效，无需升级整个应用，原有参数设置、喜欢状态与各屏分配均完整保留。
  - *Added one-click individual wallpaper updates: when a newer version of a journal or market wallpaper is available, an update button appears in the top-right corner of the card so you can refresh that wallpaper in place without reinstalling the app while keeping all your preferences, favorites, and screen assignments intact.*

## v1.3.54 (2026-12-18)

### What's New / 新功能
- 优化《星图》河口湖富士山远景层次：为远山加入更自然的空气透视雾化与克制的长焦轻微焦外，前景便利店与电线杆保持清晰锐利；远景天空新增柔和受光云层与随太阳方位变化的轻度镜头眩光，昼夜氛围更通透自然，同时保持原有低功耗与流畅表现。
  - *Refined Lake Kawaguchi's Mount Fuji view in Starmap with natural atmospheric haze and subtle telephoto soft focus so the distant peak separates cleanly from the crisp foreground convenience store and utility poles, along with softly lit distant clouds and gentle solar glare across day, sunset, and night while preserving existing performance and low idle power.*

## v1.3.53 (2026-12-18)

### What's New / 新功能
- 登录弹窗新增本机记住上次邮箱功能：下次重新登录时自动预填邮箱地址，并支持通过勾选开关或一键「清除已记住的邮箱」随时取消，仅存于本机且绝不保存验证码或登录凭据。
  - *The email sign-in dialog can now remember your last used email address locally on this device and pre-fill it next time, with a checkbox and one-click Clear saved email option (verification codes and login credentials are never saved).*

### Fixes / 问题修复
- 修复了创作与投稿页面的两处问题：本地待提交壁纸项目在 macOS 与 Windows 上均正常显示封面缩略图，提交前的权利确认开关点击后会立即同步切换开关样式。
  - *Fixed two issues in Creator Studio: local wallpaper projects now display their preview thumbnails properly on both macOS and Windows, and toggling the rights confirmation switch before submitting updates its visual state immediately.*
- 优化了 Wallpaper Engine 水流动态壁纸的流动幅度和波纹节奏，修复了 Windows 端播放部分动态场景时帧率意外减半的问题，并减少了重复的后台日志记录。
  - *Improved Wallpaper Engine water-flow animation so waves and currents move smoothly with natural amplitude and rhythm, fixed frame-rate drops to half speed during active playback on Windows, and reduced repetitive background log entries.*
- 当壁纸资源超出旧版本支持上限时，改为明确提示升级应用，不再仅显示通用应用失败提示。
  - *Added a clearer message when a wallpaper exceeds the resource limit supported by an older app version, prompting an update instead of showing a generic failure notice.*

## v1.3.52 (2026-12-18)

### What's New / 新功能
- 为《星图》宇航员升级动态环境光照：在轨道飞行中自然响应行星背阴面遮挡与行星反光，穿云着陆时随白昼、黄昏、日落与夜色连续过渡，并在夜间自然映出河口湖便利店的温暖街景回光与冰岛极光染色，不再出现夜间边缘异常发亮的问题。
  - *Upgraded the Starmap astronaut with physically grounded dynamic lighting across space and landing journeys: enters planetary shadow on the night side in orbit, catches soft planetshine and sky reflections, shifts smoothly through golden hour, dusk, and moonlight, and reflects local night ambience such as Lake Kawaguchi's warm storefront glow and Iceland's northern lights.*

### Fixes / 问题修复
- 修复了在 macOS 13–15（Ventura、Sonoma、Sequoia）上打开《星图》动态壁纸时可能无法加载的问题。
  - *Fixed an issue on macOS 13–15 (Ventura, Sonoma, and Sequoia) where opening Starmap could fail instead of displaying the scene.*
- 修复了 Windows 端打开《星图》时地球、云层、城市夜景与星空停留在低清晰度的问题；同时将首次载入准备移至后台进行，切换《星图》不再卡住界面，并显著降低显存占用。
  - *Fixed an issue on Windows where Starmap's Earth, clouds, city lights, and starfield could remain blurry at low resolution on launch, moved initial scene preparation off the UI thread so switching to Starmap no longer freezes the panel, and reduced memory usage.*
- 修复了 Windows 端进入冰岛黑沙滩着陆场景时的崩溃问题，并优化了旧版《星图》预览包的兼容处理，避免切换时卡顿。
  - *Fixed a crash on Windows when opening Iceland's black sand beach landing scene, and improved compatibility with older Starmap preview packs so they no longer stutter.*
- 修复了局域网跨设备联动中，远端屏幕播放额外刊物壁纸（如《星辰记·星图》）时缩略图破损的问题；同时补充离线本地缓存回退，远端暂时不可达时以暖纸占位柔和承接，不再露出系统破图图标。
  - *Fixed broken thumbnails on paired LAN displays when showing wallpapers from extra journals such as Starlight, added offline thumbnail cache fallback, and replaced broken-image icons with a quiet warm-paper placeholder when a remote preview is temporarily unavailable.*

## v1.3.51 (2026-12-18)

### What's New / 新功能
- 《星图》动态壁纸新增地表着陆漫游体验：支持从轨道平滑穿云降落至金山岭长城、河口湖富士山、冰岛黑沙滩、撒哈拉沙漠、乌尤尼盐沼与土卫六遗迹等地标场景，并新增“随机”时间与宇航员显示开关。
  - *Added 3D ground landing journeys to Starmap: descend smoothly through clouds from orbit to landmarks including the Great Wall at Jinshanling, Mount Fuji at Lake Kawaguchi, Iceland's black sand beach, the Sahara Desert, Salar de Uyuni, and Titan's ruins, with a new Random time option and traveler toggle.*
- 为《星图》地表场景引入实时光线追踪光照与反射：在金山岭长城、河口湖富士山、冰岛黑沙滩、撒哈拉沙漠与土卫六遗迹中呈现更真实的砖石漫反射、雪山细节、湿润地面倒影与柔和接触阴影，同时保持轻量的日常后台占用。
  - *Introduced real-time ray-traced lighting and reflections for Starmap's landing scenes—bringing realistic masonry bounce light, refined Mount Fuji snow details, wet-ground reflections, and soft contact shadows across the Great Wall, Mount Fuji, Iceland, the Sahara, and Titan while keeping background resource usage light.*
- 优化 3D 场景资源按需流式加载与静置节能策略：将重型地表模型迁移出主程序并按场景流式载入，主程序体积保持精简，静止画面收敛后自动降低桌面重绘频率。
  - *Optimized on-demand 3D scene streaming and idle power saving: moved heavy landing geometry into wallpaper packs for on-demand loading so the app stays slim, and automatically reduced desktop redraw frequency once still frames finish settling.*

### Fixes / 问题修复
- 修复了《星图》起飞穿云与多地标切换时的偶发卡顿、宇航员淡出重叠，以及河口湖便利店玻璃门在实时光影下的轻微闪烁问题。
  - *Fixed occasional hitches when lifting off through clouds or switching Starmap landmarks, overlap artifacts during traveler fade-out, and subtle temporal shimmer on the Lake Kawaguchi storefront glass door.*

## v1.3.50 (2026-12-18)

### What's New / 新功能
- 新增云端驱动新刊物能力：支持从云端直接下发新刊物的日夜封面、延展长卷、多语名称与主题折角配色并离线缓存，今后开办全新刊物也无需再等待或升级客户端。
  - *Enabled server-driven covers, localized titles, and styling for future journals so new official and free journals can launch directly to your shelf and Market without requiring an app update.*

### Fixes / 问题修复
- 修复了《自由诗》及扩展刊物页面中，远程壁纸预览缩略图显示空白以及壁纸包下载完成后提示无法打开的问题。
  - *Fixed an issue in Free Verse and other additional journals where remote preview thumbnails appeared blank and wallpaper packs could report "unable to open" after downloading.*

## v1.3.49 (2026-12-18)

### What's New / 新功能
- 全新上线免费官方刊物《自由诗》与第 01 期创刊号，收录四支开源高清自然白噪音动态壁纸（斯瓦蒂黑岩瀑、绿谷林瀑、松林落雪、碧海白浪），所有用户无需登录即可直接在书架或市场浏览、下载与整组轮换，支持断网保留已缓存内容。
  - *Added the new official free journal "Free Verse" featuring Issue 01: four openly licensed high-definition dynamic wallpapers with independent ambient soundscapes (Svartifoss Basalt Falls, Emerald Gorge Cascade, Snowfall in Pine Woods, and Turquoise Surf), ready to browse, download, and rotate without signing in.*
- 为《自由诗》绘制了暖纸与青夜双主题花鸟画书架封面及市场延展长卷，并优化了多本刊物并列切换时的展开收起动效。
  - *Added a bespoke botanical cover and widened scroll banner for Free Verse across the Journal shelf and Market, along with smoother transitions when switching between multiple journals.*

## v1.3.48 (2026-12-17)

### What's New / 新功能
- 为「已解决反馈」通知新增感谢信笺：现已支持一键收藏感谢信、导出暖纸信笺纪念图片，并可在「设置 → 账号」按「已收藏 / 全部」随时翻阅，登录账号后自动跨设备同步。
  - *Added personal thank-you letters to resolved feedback notices: you can now bookmark letters, export a keepsake warm-paper stationery image, browse Saved and All letters under Settings -> Account, and sync them across devices when signed in.*

### Fixes / 问题修复
- 修复了大体积刊物壁纸在慢速网络下可能提前中断下载的问题，并将下载超时提示与离线错误区分开，超时后保留已下载进度以便继续获取。
  - *Fixed an issue where large journal wallpaper downloads could cancel prematurely on slow connections, and separated slow-network timeout prompts from offline errors while preserving partial download progress.*
- 修复了在 Windows 上将 Wallpaper Engine 目录放在非系统盘时，可能因磁盘默认权限差异导致列表显示为空的问题，并在系统拒绝读取文件夹时给出明确提示。
  - *Fixed an issue on Windows where Wallpaper Engine folders located on secondary drives with custom permissions could show zero items instead of loading or prompting for folder access.*

## v1.3.47 (2026-12-17)

### What's New / 新功能
- 焕新「你反馈的问题已解决」通知卡片，直观展示修复版本、原反馈摘要与对应的更新内容，并支持一键查看完整更新日志。
  - *Redesigned the "Your Reported Issue Was Resolved" notice to show the fixing version, a summary of your original report, the matching update entries, and a direct shortcut to the full release notes.*
- 在开启匿名使用统计时，现已支持通过 Agent 控制发送反馈，发送前提供预览与二次确认，并会自动剔除误粘贴的凭据或本机文件路径。
  - *Agent control can now submit feedback with a two-step preview and confirmation when anonymous usage statistics are enabled, and feedback messages automatically redact accidentally pasted credentials or local file paths before sending.*

### Fixes / 问题修复
- 修复了下载刊物壁纸时，因登录状态或授权需要刷新而直接弹出英文报错的问题；现在会自动刷新凭据重试，需要重新登录时也会给出清晰的中文提示。
  - *Fixed an issue where downloading journal wallpapers could fail with a raw authorization error when a sign-in session needed refreshing; Evergarden now refreshes credentials automatically and shows clear guidance if re-signing in is required.*
- 修复了「设置 → 账号」中「最近邀请记录」折叠按钮点击后无法收起列表的问题。
  - *Fixed the collapse button on the "Recent Invites" list in Account settings not hiding the list when clicked.*
- 修复了 Windows 11 多屏环境下，桌面壁纸可能隐入系统背景后方但界面仍显示正在播放的问题。
  - *Fixed an issue on multi-monitor Windows 11 setups where desktop wallpapers could disappear behind the system background while still showing as playing.*
- 修复了 Windows 缺少系统视频解码扩展时，交互场景壁纸未给出清晰提示而在轮换期间重复报错的问题。
  - *Fixed missing video codec prompts for interactive scene wallpapers on Windows when required system video extensions are not installed, avoiding repeated error alerts during playlist rotation.*
- 修复了通过 Windows 安装程序覆盖升级或系统关机结束进程时，下次启动可能误报异常退出的问题。
  - *Fixed false unexpected-exit reports when upgrading through the Windows installer or when the system closes Evergarden during shutdown.*
- 改进了在 Windows 上添加 Wallpaper Engine 文件夹时的路径兼容性与失败提示。
  - *Improved folder access compatibility and error prompts when adding Wallpaper Engine folders on Windows.*

## v1.3.47-beta.2 (2026-12-16)

### What's New / 新功能
- 在开启匿名使用统计时，现已支持通过 Agent 控制发送反馈，发送前提供预览与二次确认，并会自动剔除误粘贴的凭据或本机文件路径。
  - *Agent control can now submit feedback with a two-step preview and confirmation when anonymous usage statistics are enabled, and feedback messages automatically redact accidentally pasted credentials or local file paths before sending.*

### Fixes / 问题修复
- 修复了 Windows 11 多屏环境下，桌面壁纸可能隐入系统背景后方但界面仍显示正在播放的问题。
  - *Fixed an issue on multi-monitor Windows 11 setups where desktop wallpapers could disappear behind the system background while still showing as playing.*
- 修复了 Windows 缺少系统视频解码扩展时，交互场景壁纸未给出清晰提示而在轮换期间重复报错的问题。
  - *Fixed missing video codec prompts for interactive scene wallpapers on Windows when required system video extensions are not installed, avoiding repeated error alerts during playlist rotation.*
- 修复了通过 Windows 安装程序覆盖升级或系统关机结束进程时，下次启动可能误报异常退出的问题。
  - *Fixed false unexpected-exit reports when upgrading through the Windows installer or when the system closes Evergarden during shutdown.*
- 改进了在 Windows 上添加 Wallpaper Engine 文件夹时的路径兼容性与失败提示。
  - *Improved folder access compatibility and error prompts when adding Wallpaper Engine folders on Windows.*

## v1.3.47-beta.1 (2026-12-14)

### What's New / 新功能
- 焕新「你反馈的问题已解决」通知卡片，直观展示修复版本、原反馈摘要与对应的更新内容，并支持一键查看完整更新日志。
  - *Redesigned the "Your Reported Issue Was Resolved" notice to show the fixing version, a summary of your original report, the matching update entries, and a direct shortcut to the full release notes.*

## v1.3.46 (2026-12-14)

### Fixes / 问题修复
- 修复了 Windows 在未重启期间连续收到多个版本更新后，点击「更新并重启」可能因文件被占用而失败的问题；同时避免后台预下载失败时反复重试，并确保待重启期间复制的 Agent 控制配置始终指向永久程序路径。
  - *Fixed an issue on Windows where clicking "Update and Restart" could fail with an access-denied error if multiple updates arrived before restarting, prevented repeated background update downloads after an installation failure, and ensured copying Agent control configuration while an update is pending always points to the permanent application path.*

## v1.3.46-beta.1 (2026-12-13)

### Fixes / 问题修复
- 修复了 Windows 在部分磁盘挂载或路径映射环境下，园刊、壁纸或 Wallpaper Engine 动图缩略图可能打不开的问题。
  - *Fixed an issue on Windows where Journals, wallpapers, or Wallpaper Engine animated thumbnails could fail to open on certain disk layouts or drive mappings.*
- 修复了插件自动更新与手动更新同时进行时可能发生冲突，导致更新回滚或误报失败的问题。
  - *Fixed a timing conflict when automatic and manual plugin updates ran at the same time, preventing unexpected rollbacks and false failure alerts.*
- 改进了 Windows 上网页壁纸在系统网页组件异常重置后的自动恢复能力，并修复了桌面目录经云盘同步重定向时安装程序无法创建桌面快捷方式的问题。
  - *Improved web wallpaper recovery on Windows when the browser component resets, and fixed desktop shortcut creation in the Windows installer when the Desktop folder is redirected by cloud sync.*
- 修复了 macOS 在切换壁纸过程中遇到外接显示器休眠或断开时可能误报显示错误的问题。
  - *Fixed spurious display errors on macOS when a monitor disconnects or wakes from sleep while switching wallpapers.*
- 将匿名使用统计的默认频率由每周一次调整为每天一次，以便更准确了解各版本稳定性；此前已手动选择「每周」或「关闭」的设置保持不变，也可随时在「设置 → 关于」中调整。
  - *Changed the default cadence of anonymous usage statistics from weekly to daily to better reflect active versions; existing Weekly or Off choices are preserved, and you can adjust this anytime in Settings → About.*

## v1.3.45-beta.3 (2026-12-12)

### Fixes / 问题修复
- 修复正式版更新域名白名单拦截 Alpha 内测通道的问题，解锁内测码后现可正常检测并完成应用内 Alpha 更新。
  - *Fixed an allowlist issue in release builds that prevented unlocked Alpha channel testers from detecting and downloading Alpha updates.*

## v1.3.45-beta.2 (2026-12-12)

### What's New / 新功能
- 在「设置 → 关于 → 更新通道」旁新增受控 Alpha 内测通道入口（输入内测码解锁），并升级「刊物」页支持展示多本已解锁刊物。
  - *Added an invite-gated Alpha update channel entry beside Update Channel in Settings → About, and upgraded the Journals tab to support displaying multiple unlocked journals side by side.*

### Fixes / 问题修复
- 打磨了「设置 → 关于」与好友邀请码的说明文案，并在账号余额与充值说明中明确标注余额及赠金仅限消费官方内容。
  - *Refined Settings → About and invite-code descriptions, and clarified that account balance and bonus credits apply to official Evergarden content only.*

## v1.3.45-beta.1 (2026-12-11)

### What's New / 新功能
- 右上角菜单新增「创作与投稿」：支持从文件夹、单个视频或图片新建壁纸草稿，也可复制指引与 AI 助手共创并自动同步项目；投稿前可预览市场卡片与体积、一键导入本地桌面试播，并在「审核进度」中随时查看审核反馈。
  - *Added Create & Submit in the top-right menu: start wallpaper drafts from a folder, video, or image—or co-create with your AI assistant with automatic draft sync—preview the market card and size budget, test wallpapers on your desktop, and track review feedback under Submissions.*

### Fixes / 问题修复
- 修复了刊物与壁纸合集展开时，若恰逢后台刷新或卡片阴影切换可能出现动画跳变的问题。
  - *Fixed an issue where expanding Journal and wallpaper collection stacks could jump mid-animation when a background refresh ran or as card shadows transitioned.*

## v1.3.44 (2026-12-11)

### Fixes / 问题修复
- 修复了刊物、内置分组与已下载市场合集在收起回叠时阴影延迟跳出的问题，阴影现已随卡片聚拢过程平滑渐现，并统一了市场合集的展开与收起动画。
  - *Fixed an issue where stack shadows appeared abruptly after collapsing Journal, built-in, and downloaded market collections; shadows now fade in smoothly as cards gather back into a stack, with unified expand and collapse animations for market collections.*

## v1.3.43 (2026-12-11)

### What's New / 新功能
- 桌宠（0.1.16）现可识别联动 Agent 执行终端命令与操作电脑的动作，并显示对应的状态气泡，不再统一显示为记笔记。
  - *Desktop Pets (0.1.16) now recognize terminal commands and computer-use actions from connected Agents and show matching status bubbles instead of generic note-taking.*

### Fixes / 问题修复
- 修复了 Windows 在暂停状态下切换视频壁纸时可能打不开首帧的问题，并在遇到系统不支持的视频格式时给出更明确的提示。
  - *Fixed an issue on Windows where switching to a video wallpaper while paused could fail to open the first frame, and improved messages when a video format is not supported by the system.*
- 修复了 Windows 上以管理员权限启动时，Wallpaper Engine 动图缩略图可能无法显示的问题。
  - *Fixed an issue on Windows where Wallpaper Engine GIF thumbnails could fail to display when Evergarden was launched with administrator privileges.*

## v1.3.42 (2026-12-11)

### What's New / 新功能
- 激活与充值弹窗现已自动识别 Pro 激活码、余额充值卡、好友邀请码与爱发电订单号，并会自动清理粘贴时带入的多余空格、全角符号与说明文字。
  - *Activation and top-up dialogs now automatically recognize Pro keys, top-up cards, invitation codes, and Afdian order numbers, and clean up extra spaces or fullwidth punctuation when pasted.*
- 新增紧急通知通道，遇到重要安全提醒或关键更新时可及时送达受影响的设备，平时保持静默不打扰。
  - *Added a priority notice channel so urgent security advisories or critical update alerts can reach affected devices promptly when needed.*

### Fixes / 问题修复
- 优化了激活码输入走错入口、达到设备上限或网络临时波动时的提示，一眼就能看出原因与下一步做法。
  - *Clearer, specific guidance when an activation code is entered in the wrong place, reaches its device limit, or hits a temporary network hiccup.*
- 检查更新遇到短暂网络波动时会自动重试一次，减少偶发的检查失败。
  - *Update checks now retry once automatically after a brief network interruption instead of failing right away.*
- 优化了刊物与壁纸合集收起回叠时的投影过渡，阴影现已柔和渐现，动画更加连贯自然。
  - *Stack shadows now fade in smoothly when collapsing Journal and wallpaper collections instead of popping in abruptly.*

## v1.3.41 (2026-12-11)

### What's New / 新功能
- Windows 现已直接支持播放 Wallpaper Engine 3D 场景壁纸，画面流畅且显卡与内存占用相比传统方式降低约一半。
  - *Windows now plays 3D Wallpaper Engine scenes directly on your desktop, with smooth motion and roughly half the graphics and memory footprint of traditional playback.*
- 全面升级 Wallpaper Engine 场景特效与粒子模拟，内置与创意工坊壁纸的光影、拖尾、反射与散景光斑还原更细腻。
  - *Upgraded Wallpaper Engine scene effects and particle simulation for richer lighting, trails, reflections, and soft bokeh across both built-in and Workshop wallpapers.*

### Fixes / 问题修复
- 桌宠 0.1.15 修复了鲸鱼娘欢呼动作脚底被裁切的问题，统一了她受惊思考时的视线朝向与翻包包方向，并清除了坐姿思考边缘的小残点。
  - *Desktop Pets 0.1.15 restores Whale Girl's complete shoes during cheering animations, aligns her alert/thinking gaze and pouch direction with all other companions, and removes a stray edge mark on seated thinking.*
- 修复了数十款 Windows Wallpaper Engine 场景壁纸中的画面错位、异常色块与变形问题。
  - *Fixed misalignment, color blocks, and distortion across dozens of Wallpaper Engine scenes on Windows.*

## v1.3.40 (2026-12-11)

### What's New / 新功能
- 打开 Evergarden 后会自动在后台静默下载内置壁纸，点选即可直接应用，无需等待。
  - *Built-in wallpapers now download automatically in the background after opening Evergarden, so you can apply them right away without waiting.*
- 桌宠 0.1.11 将全部五只内置角色重绘为原生像素画并配齐趴睡小枕头，同时开放自定义日常待机动作，创作者可自由扩展更多站立或坐姿动作。
  - *Desktop Pets 0.1.11 redraws all five built-in companions as crisp native pixel art with cozy sleeping pillows, and opens up custom standing or seated daily idle animations for pet creators.*
- 「设置 → 账号 → 充值」现已支持直接输入爱发电订单号核销入账，与充值卡密和 Pro 激活码统一入口。
  - *Settings → Account → Top Up now accepts Afdian order numbers in addition to top-up gift cards and Pro activation codes.*

### Fixes / 问题修复
- 进一步加固了应用内问题反馈与修复回执的文本过滤，保障诊断内容与提示信息安全可靠。
  - *Strengthened input sanitization for in-app feedback and resolved-issue receipts to keep diagnostic reports clean and safe.*

## v1.3.39 (2026-12-10)

### What's New / 新功能
- 如果你曾通过应用内反馈提交过问题，升级到包含修复的新版本后会收到「你上次反馈的问题已解决」提示；主面板标题栏同时新增一次性插件导入引导入口。
  - *When an update fixes an issue you previously reported through in-app feedback, Evergarden now lets you know after updating, and adds a quick titlebar shortcut to discover wallpaper-import plugins.*
- 桌宠 0.1.10 支持角色坐在窗沿或小板凳上直接思考、掏出小本本写字与翻找素色小布包而不再突然站起，并为全部联动气泡补齐六国语言文案。
  - *Desktop Pets 0.1.10 keeps companions seated on window ledges or wooden stools while thinking, writing in a pocket notebook, or rummaging through a small linen pouch, and localizes all speech bubbles across six languages.*

### Fixes / 问题修复
- 修复了点击桌面快捷方式或开始菜单图标无法唤起主界面的问题，并改进了开机自启开关的写入与状态校验，被系统或安全软件拦截时会直接给出提示，不再关闭设置后弹回关闭。
  - *Clicking the desktop shortcut or Start menu icon now opens and brings the main window to the front, and toggling 'Open at login' verifies Windows startup settings immediately instead of resetting after closing Settings.*
- 修复了中文等非英文用户名路径下的场景壁纸音频播放、动态 GIF 缩略图加载、Windows 11 24H2 桌面图标层级回退，以及开启系统专注助手时晴天树影静止的问题。
  - *Fixed Wallpaper Engine audio playback under non-English user folders, animated GIF previews, Windows 11 24H2 desktop-icon layering, and Sunny tree motion pausing while Focus Assist is active.*
- 优化了全部桌宠角色趴睡时的呼吸起伏动画，消除两帧之间的体型大小跳变。
  - *Smoothed the sleeping breathing animation across all desktop pets so characters rise and fall gently without changing size.*

## v1.3.38 (2026-12-10)

### What's New / 新功能
- 桌宠 0.1.9 现支持与小花零配置自动联动：同时打开即可自动打招呼唤醒，并为全部桌宠角色新增暖木书桌伏案写字与翻找资料动作。
  - *Desktop Pets 0.1.9 now links with Hana automatically out of the box with no setup required, wakes your companion onto the screen on connect, and adds warm wooden study-desk writing and book-rummaging animations for all pets.*
- 新增隐私安全的启动异常与崩溃诊断上报，便于更快定位并修复版本稳定性问题。
  - *Added privacy-safe startup and crash diagnostics so update stability issues can be spotted and resolved faster.*

### Fixes / 问题修复
- 调优了桌宠对话气泡的高度，使其在站立、坐窗沿与趴睡等姿态下都自然贴合在角色头顶上方。
  - *Adjusted desktop pet speech bubbles so they sit snugly just above each character's head across standing, window-sitting, and napping poses.*
- 修复了从系统托盘快速切换暂停、静音或调节音量时偶发的界面卡顿问题。
  - *Fixed a rare freeze when toggling pause, mute, or volume quickly from the system tray menu.*
- 消除了桌宠在静止休息或全部收起时的后台轮询唤醒，显著降低闲置时的处理器与电量开销。
  - *Eliminated background polling in Desktop Pets when characters are resting or hidden, reducing idle energy and processor usage.*

## v1.3.37 (2026-12-10)

### What's New / 新功能
- 「设置 → 关于」新增「每 15 分钟」自动检查更新频率与「更新通道」（稳定版 / 测试版 Beta）切换。
  - *Added an 'Every 15 minutes' automatic update check option and a Stable / Beta update channel selector in Settings → About.*
- 新版本后台下载就绪后，主面板标题栏会直接出现「重启更新」按钮，一键即可完成升级。
  - *Added a 'Restart to Update' button in the top titlebar once a new version is downloaded and ready, so you can update in a single click.*
- 新增分层免重启界面热更新与自动回滚保护：后续纯界面改进会在不重启应用、不中断动态壁纸的情况下静默生效。
  - *Added layered zero-restart UI hot-updates with automatic rollback protection, so future interface-only improvements apply smoothly without restarting Evergarden or interrupting your wallpapers.*

### Fixes / 问题修复
- 修复了 Windows 下多段视频互动壁纸在视频片段切换瞬间偶尔闪黑的问题。
  - *Fixed brief black flashes between video segments in multi-clip interactive wallpapers on Windows.*
- 修复了缩窄面板窗口时，折叠的单行分区（如「未归类」）会短暂将下方分区往下挤一格再跳回的问题。
  - *Fixed a brief layout jump where shrinking the panel width could momentarily push sections below a collapsed row downward.*
- 优化了慢速网络与系统代理下的更新下载稳定性，切换更新通道时会立即取消进行中的下载并刷新状态。
  - *Improved update download reliability over slower connections and system proxies, and ensured switching update channels immediately cancels in-progress downloads and refreshes status.*

## v1.3.36 (2026-12-10)

### Fixes / 问题修复
- 修复了 Windows 下主页「桌宠」页签中桌宠缩略图空白不显示的问题。
  - *Fixed an issue on Windows where desktop pet thumbnails appeared blank in the home Pets tab.*

## v1.3.35 (2026-12-10)

### What's New / 新功能
- 主面板右上角首次展示「让 Agent 控制」显性按钮，方便第一时间发现 AI 助手联动；点击打开一次后自动收纳回「…」菜单，保持顶栏清爽。
  - *Added a first-time 'Let Agent Control' button in the top-right titlebar so new users can discover AI assistant control right away; after your first visit it neatly retracts into the '…' menu.*
- 插件现可直接向你的 AI 助手开放自定义动作，让助手直接控制插件能力（桌宠插件已率先支持列出桌宠与指挥动作）。
  - *Plugins can now expose custom actions directly to your AI assistant, starting with Desktop Pets' pet listing and pet command actions.*
- 桌宠 0.1.8 现已内置四位新同伴（Claude 娘、Gemini 娘、GPT 娘、小花），与鲸鱼娘一同出现在主页「桌宠」栏可一键唤醒；在无窗口的空白处坐下时会自动垫一张像素风小木板凳不再悬空，轻轻晃动它们停靠的窗口还会触发俏皮互动反应。
  - *Desktop Pets 0.1.8 now includes four new AI companions (Claude, Gemini, GPT, and Hana) built right in alongside Whale Girl, gives floor-sitting pets a cozy little wooden stool so they never float in mid-air, and adds a playful reaction when you gently shake their window.*
- 「插件」页面新增「自动更新」开关（默认开启）与「检查更新」按钮：开启时自动更新无新增权限的新版本，关闭后可在插件列表或详情页手动更新。
  - *Added an Automatic updates switch (on by default) and a Check for Updates button on the Plugins page so you can choose between seamless updates and manual control.*

### Fixes / 问题修复
- 修复了 Windows 下 Evergarden 以管理员权限运行时桌宠插件可能无法启动的问题。
  - *Fixed a Windows startup issue where Desktop Pets could fail to launch when Evergarden ran with elevated privileges.*
- 修复了 Wallpaper Engine 场景壁纸音频滑条（如 0–100 刻度的雨声）轻微拖动即满音量的问题，统一了 Agent 指引页按钮尺寸，并精简了反馈提交成功提示。
  - *Fixed Wallpaper Engine scene sound sliders (such as rain volume on a 0–100 scale) jumping straight to full volume, unified button sizes in the Agent guide, and simplified the feedback confirmation notice.*

## v1.3.34 (2026-12-10)

### What's New / 新功能
- 安装桌宠插件后，主页新增「桌宠」专属标签栏：卡片默认静卧省电，悬停时唤醒微动画预览，支持一键开关与快捷配置。
  - *Added a dedicated Desktop Pets tab on the main panel when the Desktop Pets plugin is installed: pets rest quietly at idle, wake with a gentle preview animation on hover, and support one-click toggling and quick settings.*
- 首页第一栏更名为「壁纸与包」，将「Evergarden 内置」与「来自市场」清晰分区展示，「本地」栏专注于你自行导入的壁纸。
  - *Renamed the first home tab to Wallpapers & Packs, grouping Evergarden built-in packs and Market downloads into clear sections while keeping the Local tab focused on your own imports.*
- 精简「设置 → 账号」布局：余额与赠金合并为一行展示，在账户余额下方新增「投稿」入口，邀请码旁改为行内复制小图标，并移除账号卡片上多余的刷新按钮。
  - *Streamlined Settings -> Account: merged balance and bonus credit onto one row, placed Submit directly below account balance, added an inline copy icon next to your referral code, and removed the redundant refresh button on the account card.*
- 桌宠 0.1.7 带来更灵动的自主散步与窗沿轻跳、多只桌宠相遇或协助 AI 任务时的趣味互动、原生多语种对话气泡，以及大幅降低的日常渲染与待机占用。
  - *Desktop Pets 0.1.7 adds livelier autonomous strolling and playful window-edge drops, companion interactions when multiple pets meet or assist with AI tasks, native multi-language speech bubbles, and significantly lower idle CPU and rendering overhead.*

### Fixes / 问题修复
- 修复了行走中的桌宠可能持续把另一只休息中的同伴推着走的问题，并确保对话气泡清晰显示中文、日文、韩文与西里尔文字而不再出现缺字方块。
  - *Fixed an issue where a walking desktop pet could keep pushing another resting companion across the screen, and ensured speech bubbles display Chinese, Japanese, Korean, and Cyrillic text cleanly without missing-character boxes.*

## v1.3.33 (2026-12-10)

### What's New / 新功能
- 右上角菜单的「设置」下方新增「让 Agent 控制」入口，点开独立四步指引面板即可直接开启开关、安装命令行工具，并一键复制提示词让你的 AI 助手自动完成连接配置并带你了解定时或按场景换壁纸等玩法。
  - *Added a "Let an Agent control" entry in the top-right menu right below Settings, opening a dedicated 4-step guide where you can turn on Agent control, install the command-line tool, and copy a ready-to-use prompt so your AI assistant can set up the connection and walk you through wallpaper automations.*
- 内置指南与插件自带的创作技能现在会直接共享给已连接的 AI 助手和命令行；桌宠插件 0.1.6 直接提供桌宠创作技能，无需再手动导出。
  - *Built-in guides and plugin-provided skills are now shared directly with connected AI assistants and the command line; Desktop Pets 0.1.6 now provides its pet-creation skill automatically without needing manual export.*
- 壁纸新增简短的场景与氛围描述，方便 AI 助手一眼挑出贴合当下心情或天气的壁纸，也能为你的本地壁纸补写描述；AI 助手还支持逛官方和已订阅的市场，并在你确认后协助下载壁纸。
  - *Wallpapers now carry short scene-and-mood descriptions so AI assistants can pick matching wallpapers at a glance or add descriptions to your local wallpapers, and assistants can also browse official and subscribed markets to help download wallpapers with your confirmation.*
- 为刊物展开与收起时的底部提示加入了同步进出场动效，并精简了社区插件的卡片说明。
  - *Added a synchronized enter/exit animation for the footnote when opening or closing a journal stack, and tightened community plugin descriptions.*

## v1.3.32 (2026-12-10)

### What's New / 新功能
- 市场的「刊物」栏现在与壁纸、插件共用顶部来源栏与搜索框，切换分类时界面不再跳动，也支持直接搜索刊物。
  - *The Journals tab in Market now shares the top source bar and search box with Wallpapers and Plugins, keeping the layout steady when switching tabs and letting you filter journals directly.*
- 优化了「成为创作者」指引弹窗的排版，并更新了发给 AI 助手的引导内容，让第一次制作壁纸的创作者能先了解可做的形式并获得循序渐进的协助。
  - *Refined the "Become a creator" dialog layout and updated its AI assistant guide so first-time creators get a clearer introduction to wallpaper formats and step-by-step guidance.*

### Fixes / 问题修复
- 修复了选择有效的 PNG 图片作为账号头像时仍提示格式不支持的问题。
  - *Fixed an issue where selecting a valid PNG image for an account avatar could still report an unsupported image format.*
- 修复了 macOS 打开控制面板时，顶部显示器条中当前选中的屏幕卡片偶尔显示白屏、需要点选其他屏幕才刷出缩略图的问题。
  - *Fixed an issue on macOS where the selected display card in the top strip could stay blank white when opening the panel until another display was clicked.*
- 修复了 Windows 端交互式桌面壁纸无法响应点击，以及互动动画结束切回常态时偶发短暂黑屏的问题。
  - *Fixed issues on Windows where interactive desktop wallpapers did not respond to clicks and could briefly flash black when returning to the idle loop.*

## v1.3.31 (2026-12-10)

### What's New / 新功能
- 壁纸插件现在支持为单张壁纸添加右键菜单动作，并可在不联网的情况下预填内置脱敏反馈弹窗（配合 WE Bridge 1.0.5 新增「上报兼容性问题」右键入口）。
  - *Wallpaper plugins can now add right-click actions to individual wallpapers and prefill Evergarden's built-in sanitized feedback form without needing network access (paired with WE Bridge 1.0.5's "Report compatibility issue" action).*
- 「设置 → 关于」新增「成为创作者」指引，支持一键复制打包与投稿说明。
  - *Added a "Become a creator" guide in Settings → About so creators can copy ready-to-use instructions for packing and submitting wallpapers.*

### Fixes / 问题修复
- 修复了深色模式冷启动及切换外观时面板短暂闪白的问题。
  - *Fixed dark-mode startup and appearance sync so opening the panel or switching themes no longer flashes bright.*
- 修复了切换或点击交互式场景壁纸时偶发卡死或黑屏的问题。
  - *Fixed a freeze and black-screen issue that could occur when switching or clicking interactive scene wallpapers.*
- 优化了 Windows 安装器创建快捷方式的可靠性，即使桌面或开始菜单快捷方式写入受阻也能顺利完成安装。
  - *Improved Windows installer shortcut creation reliability so installation completes cleanly even when desktop or Start Menu shortcuts cannot be written.*

## v1.3.30 (2026-12-09)

### What's New / 新功能
- 插件市场新增社区插件学习交流说明与侵权联系下架入口。
  - *Added a concise study-and-exchange notice and takedown contact in the Plugin Market.*

### Fixes / 问题修复
- 完善了插件操作异常的日志记录与诊断上报信息，并在官方插件市场同步上线了 Windows 版下载组件修复。
  - *Improved plugin command error logging and diagnostics so issues include clear plugin context, alongside a Windows downloader fix in the official plugin market.*

## v1.3.29 (2026-12-09)

### What's New / 新功能
- 账号头像上传现在支持 WebP、HEIF、GIF 等更多常见图片格式。
  - *Account avatar upload now supports WebP, HEIF, GIF, BMP, TIFF, and AVIF images in addition to PNG and JPEG.*

### Fixes / 问题修复
- 修复了选择有效的 PNG 头像图片时误提示格式不支持的问题。
  - *Fixed an issue where selecting a valid PNG avatar could incorrectly report an unsupported file format.*
- 修复了 Windows 上部分显示器显示为原始设备编号的问题，改为展示显示器名称或清晰标签。
  - *Improved monitor name detection on Windows so screens show readable names instead of raw device paths.*
- 提升了 Windows 下插件的启动稳定性，并让问题反馈始终附带插件状态与近期异常日志。
  - *Improved plugin startup reliability on Windows and ensured feedback reports always include plugin status and recent error logs.*

## v1.3.28 (2026-12-09)

### What's New / 新功能
- 设置 → 关于新增「问题反馈」入口：支持填写说明与可选联系方式，发送前可预览经本机脱敏处理的最近 10 分钟日志并一键提交。
  - *Added one-click Send feedback in Settings → About: describe an issue or suggestion, preview locally sanitized logs from the last 10 minutes, and send directly.*
- 新注册 7 天内的账号现在可在「设置 → 账号 → 邀请好友」补填好友邀请码，绑定后双方立得赠金。
  - *Newly registered accounts can now enter a friend's invite code within 7 days in Settings → Account so both accounts immediately receive the invite reward.*

### Fixes / 问题修复
- 修复了设置窗口顶部标签栏偏右不居中的排版问题。
  - *Fixed an alignment issue in the Settings window top bar where the category tabs shifted off-center.*
- 修正了不支持的壁纸提示在 Windows 上误显示「这台 Mac」的问题，统一改为「这台电脑」。
  - *Replaced Mac-specific wording in unsupported wallpaper tooltips with neutral device wording so Windows no longer says Mac.*
- 优化了邮箱验证码登录的错误提示，并在每个刊物内页底部补充了「订阅期间下载的内容可以永久使用」说明。
  - *Improved sign-in email delivery feedback and added a quiet note at the bottom of each journal page confirming that downloaded wallpapers stay yours to keep.*

## v1.3.27 (2026-12-09)

### What's New / 新功能
- 新增桌宠支持，官方「桌宠」插件同步上架市场：可在桌面同时养一只或多只互动桌宠，支持停靠窗口顶边与 macOS Dock、自由拎起拖拽、导入自定义桌宠包，并与外部 Agent 联动。
  - *Added Desktop Pets support and launched the official Desktop Pets plugin in the Market: keep one or more interactive companions on your desktop, dock them on windows or the macOS Dock, drag them around, import custom pet packs, and connect with external Agents.*
- 重新整理了插件管理页：支持进入独立详情与子项设置页、放大插件图标、优化权限列表排版，拖入或双击插件包时自动识别安装。
  - *Redesigned the Plugins view with dedicated detail pages, larger plugin icons, clearer permission lists, and automatic recognition when dragging or opening plugin packages.*

### Fixes / 问题修复
- 修复了 macOS 下按 Cmd+H 会连带隐藏桌面壁纸的问题，现在只会隐藏控制面板。
  - *Pressing Cmd+H on macOS now hides only the Evergarden control panel without hiding your desktop wallpapers.*

## v1.3.26 (2026-12-09)

### What's New / 新功能
- 向局域网内其他设备的屏幕发送壁纸时，顶部屏幕卡片会立即显示目标壁纸，并在中央浮现圆形进度环，直至对方应用完成。
  - *Sending a wallpaper to another device on your local network now previews it immediately on that screen card with a circular progress ring until applied.*

### Fixes / 问题修复
- 调整了显示器卡片音量条顶部的留白，拉到最高音量时滑块不再紧贴上沿。
  - *Added breathing room at the top of the display card volume slider so the handle no longer touches the top edge at 100%.*

## v1.3.25 (2026-12-09)

### What's New / 新功能
- 同账号局域网多设备联动：登录同一 Evergarden 账号的 Mac 与 Windows 在同一 Wi-Fi 下自动发现彼此，顶部显示器条新增叠放远端设备卡片与平滑进出场动效，支持直接把壁纸拖到另一台电脑上播放或调节音量；可在「设置 → 账号」管理可信设备。
  - *Local network multi-device control: Mac and Windows computers signed into the same Evergarden account discover each other automatically on local Wi-Fi, appear as neatly stacked cards in the top display strip with smooth appearance animations, and let you drag wallpapers across computers or adjust remote volume directly. Manage trusted devices in Settings → Account.*
- 壁纸设置与笔记云同步：已登录账号的电脑之间可自动同步壁纸的个性化设置与保存的笔记内容。
  - *Account cloud sync for wallpaper settings and saved notes: your wallpaper adjustments and notes now stay in sync across signed-in computers.*
- 「设置 → 屏幕」新增晴天滤镜全局快捷键，随时一键开关窗影阳光效果。
  - *Added a global keyboard shortcut for toggling the Sunny filter in Settings → Display.*
- 上传账号头像时新增圆形裁切与自动图片压缩，选大图也能轻松直接保存。
  - *Added circular avatar cropping and automatic image compression when choosing an account avatar.*

### Fixes / 问题修复
- 精简了「设置 → 账号」里的 Pro 授权与邀请好友排版，《常青园刊》升级为更大方的拍立得风格大封面，更新预览图支持本地缓存，设置下拉框与说明文字也更清爽。
  - *Refined the Account, Pro license, and Invite Friends cards, gave Evergreen Journal a larger postcard-style cover, added local caching for update preview images, and simplified settings menus and descriptions.*
- 大幅提升了 Windows 端高清图片壁纸的切换速度，多块屏幕显示同一张壁纸或纯色壁纸时内存与显存占用显著降低。
  - *Significantly faster high-resolution image wallpaper switching and lower multi-monitor memory use on Windows.*
- 强化了弱网 Wi-Fi 下跨设备发送大视频壁纸的断点续传与稳定性，并为 Windows 安装程序补齐了专用网络局域网放行配置。
  - *Improved transfer reliability and automatic resume when sending large video wallpapers across devices over unstable Wi-Fi, and added automatic local-network firewall setup for elevated Windows installs.*

## v1.3.24 (2026-12-09)

### What's New / 新功能
- Pro 授权与早鸟领取统一绑定账号（免费版仍免登录）：在 Mac 与 Windows 上登录同一账号即可自动共享同一个支持者编号，最多支持 3 台设备（早鸟 2 台），无需再手动保管找回码。
  - *Unified Pro licenses with your Evergarden account (the free edition remains sign-in free): sign in on Mac and Windows with the same account to share one supporter number across up to 3 computers (2 for early-bird) without keeping recovery codes.*
- 新增后台自动核验与 30 天离线宽限：出差或断网时 Pro 功能最长可继续离线使用 30 天，重新连网后自动恢复；退出登录时本机 Pro 状态会同步收回。
  - *Added automatic background Pro verification with a 30-day offline grace period: your Pro features stay active offline for up to 30 days while traveling and restore automatically once reconnected, and signing out cleanly releases Pro on that computer.*
- 重复付费激活码支持当场三选一：账号已是 Pro 时再次输入未激活的付费激活码不会消耗原码，可直接选择「保留原码送给朋友」「按原购买价换成账号赠金」或「退成等值兑换码」。
  - *Added three choices when entering an unused paid Pro code on an account that already has Pro: keep the code untouched for a friend, convert its original purchase value into bonus credit, or turn it into a single-use gift code of the same value.*
- 已退兑换码支持未兑换重发：若不慎遗失且尚未被他人兑换，可在「设置 → 账号 → 账户余额」查看状态，并作废旧码重发一枚等值新码。
  - *Issued gift codes can now be reissued if lost before redemption: check status and revoke-and-reissue unused codes directly in Settings → Account → Balance.*

### Fixes / 问题修复
- 优化了尚未绑定账号的既有早鸟授权升级体验：登录账号后自动认领原有支持者编号，编号不会丢失。
  - *Smoothed the transition for existing unbound early-bird Pro devices: signing in automatically links your existing supporter number to your account without losing your number.*
- 优化了多设备超出上限后的同步表现：被替换的旧设备会清晰收回状态，不再与新设备互相顶替。
  - *Improved multi-device sync when exceeding the active device limit: a replaced older device cleanly clears its Pro status instead of repeatedly competing with newer devices.*

## v1.3.23 (2026-12-08)

### What's New / 新功能
- 新增书卷感版本更新弹窗：跨版本升级后，自动按「新功能」与「问题修复」汇总你上次版本以来的全部变化（仅显示当前系统相关内容），也可随时在「设置 → 关于 → 更新日志」中翻阅完整历史。
  - *Added an editorial What's New dialog: after upgrading across one or more versions, all changes since your previous version are automatically grouped under New features and Bug fixes for your system, and full history is always available in Settings → About → What's new.*
- 重构「设置 → 账号」布局，将各块业务拆清为「账号」「账户余额」「Evergarden Pro」与置于底部的「邀请好友」四张独立卡片。
  - *Reorganized Settings → Account into four distinct cards — Account, Balance, Evergarden Pro, and Invite friends at the bottom — so each area stays clean and focused.*
- 「账户余额」拆分为「余额」与「赠金」两行：余额旁新增「充值」入口，支持在应用内直接兑换充值卡密；赠金行仅保留纯粹的抵扣说明。
  - *Split Balance into separate Balance and Bonus credit rows: added an in-app Top up action beside Balance for redeeming card codes, and kept Bonus credit focused strictly on complimentary credit.*
- 邀请奖励规则移至「邀请好友」卡片的专属邀请码下方，清晰展示双方各得的赠金金额与已邀人数。
  - *Moved the referral reward explanation directly under your invite code in the Invite friends card, showing the bonus amount both sides earn and your invited count.*
- 刊物续订归回刊物卡片：在「市场 → 刊物」或「设置 → 壁纸」点击《常青园刊》的「续订」时，余额足够可直接用账户余额顺延 30 天，不再占用账号页赠金栏。
  - *Moved journal renewal back to journal cards: clicking Renew on Evergreen Journal in Market → Journals or Settings → Wallpaper now lets you extend by 30 days using your account balance whenever available.*

### Fixes / 问题修复
- 修复了免费账号连续下载官方刊物试看壁纸时，单个大文件因分段下载误触发每小时次数限制的问题。
  - *Fixed an issue where downloading large official journal preview packs on a free account could hit the hourly download limit too early.*
- 加固了账号登录、邀请奖励与订单核销流程的安全校验与异常提示，服务高峰期会给出更明确的繁忙提示。
  - *Hardened validation across account sign-in, referral rewards, and order verification, with clearer busy notices during traffic spikes.*

## v1.3.22 (2026-12-08)

### Fixes / 问题修复
- 修复了展开或收起壁纸分组、刊物封面时，卡片四角短暂闪黑的问题。
  - *Fixed brief black corners when expanding or collapsing wallpaper groups and journal covers.*
- 修复了在壁纸页展开或收起分组时，底部短暂闪出横向滚动条的问题。
  - *Fixed a horizontal scrollbar briefly flashing at the bottom of the wallpaper page when expanding or collapsing groups.*

## v1.3.21 (2026-12-08)

### What's New / 新功能
- 新增壁纸状态记忆：切换壁纸或重启应用后，3D 太阳系的当前星球、视角与实时开关等调整会自动恢复，不再回到初始画面。
  - *Wallpapers now remember your interactive state: after switching wallpapers or restarting, your selected planet, camera view, and real-time toggle in the 3D Solar System restore automatically.*
- 支持在壁纸设置中查看并一键清除单个壁纸保存的数据。
  - *Added a way to inspect and clear saved data for an individual wallpaper from its settings.*
- 支持在「设置 → 账号」中点击或拖入图片更换头像并跨设备同步，新增好友邀请卡片。
  - *In Settings → Account, click or drop an image to set a synced profile avatar, and view your friend invite card directly inside the app.*
- 市场顶部标签整理为「壁纸 / 刊物 / 插件」，「设置 → 壁纸」中以独立卡片展示已购刊物。
  - *Reorganized Market tabs into Wallpapers, Journals, and Plugins, and listed your purchased journals as dedicated cards under Settings → Wallpaper.*
- 「设置 → 关于」新增匿名使用统计频率选项（每周一次 / 每天一次 / 永不）。
  - *Added an anonymous diagnostics frequency selector (Weekly, Daily, or Never) under Settings → About.*
- 「设置 → 通用」新增命令行控制工具安装入口，动态壁纸创作指南扩充至 10 章。
  - *Added a one-click command-line tool installer under Settings → General and expanded the live wallpaper authoring guide to 10 chapters.*

### Fixes / 问题修复
- 修复了鼠标悬停在壁纸卡片上时，外侧四角短暂闪黑的问题。
  - *Fixed brief black outer corners when hovering over wallpaper cards.*

## v1.3.20 (2026-12-08)

### What's New / 新功能
- 优化主面板重开体验：面板闲置回收后再次打开时，会先瞬时显示上次关闭前的画面并平滑过渡，减少等待感。
  - *Smoother panel reopening: after idle memory release, reopening the panel immediately shows the previous frame and cross-fades cleanly instead of waiting on a blank screen.*
- 简化自动更新设置：开启自动检查更新后会自动在后台预下载新版本，重启即可完成升级。
  - *Simplified automatic updates: whenever automatic checks are enabled, new versions download quietly in the background and apply on restart.*
- 托盘图标改为左键双击打开主面板、右键打开快捷菜单，避免误触弹窗。
  - *Tray icon now opens the main panel on double-click and opens the quick menu on right-click, preventing accidental popups.*
- 菜单栏快捷菜单改为左边缘对齐图标并向右展开，靠近屏幕右侧时自动贴边翻转。
  - *Menu bar quick menu now aligns its left edge to the menu bar icon and expands rightward, flipping cleanly near the right edge of the screen.*

### Fixes / 问题修复
- 进一步降低了静态背景层较多的动态壁纸的日常渲染消耗。
  - *Further reduced everyday rendering workload for animated wallpapers with multiple static background layers.*

## v1.3.19 (2026-12-08)

### What's New / 新功能
- 大幅提升官方刊物壁纸的下载速度。
  - *Dramatically sped up downloads for official journal wallpaper packs.*
- 面板闲置 2 分钟后自动释放后台界面内存，日常驻留更轻盈。
  - *The main panel now automatically releases background interface memory after 2 minutes of idle time, keeping background usage lighter.*
- 降低 4K 视频与复杂动态场景壁纸播放时的处理器、显卡与内存占用；完全静止的场景不再重复绘制。
  - *Lowered processor, graphics, and memory usage for 4K video and animated scene wallpapers; completely still scenes pause extra drawing.*

### Fixes / 问题修复
- 优化了无交互网页壁纸的待机表现，不再在后台持续检测鼠标位置。
  - *Improved idle efficiency for non-interactive web wallpapers so they no longer poll cursor movement in the background.*

## v1.3.18 (2026-12-08)

### Fixes / 问题修复
- 修复了部分社区动态壁纸中序列帧动画、音效播放与预设图层叠加显示异常的问题。
  - *Fixed sprite animations, audio playback, and preset overlay layers displaying incorrectly in some community animated wallpapers.*
- 改进了壁纸预览图读取，遇到损坏或缺失资源时更稳妥地跳过而不中断列表。
  - *Improved wallpaper thumbnail loading to gracefully skip damaged or missing assets without interrupting your library list.*
