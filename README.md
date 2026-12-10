# EeveeSpotify 热更新测试通道（Dev Hot-Reload）

<p align="center">
  <a href="https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib"><img src="https://img.shields.io/badge/Direct%20Download-EeveeSpotify.dylib-1ED760?style=flat-square" alt="Download dylib" /></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-Update%20History-purple?style=flat-square" alt="Changelog" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated"><img src="https://img.shields.io/badge/Main%20Repo-EeveeSpotifyReincarnated-black?style=flat-square" alt="Main Repo" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest"><img src="https://img.shields.io/badge/Stable-Latest%20Release-blue?style=flat-square" alt="Stable Release" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues"><img src="https://img.shields.io/badge/Feedback-Issues-orange?style=flat-square" alt="Feedback" /></a>
</p>

<p align="center">
  <a href="#当前在线测试包">当前版本</a> · <a href="#最近更新记录">更新记录</a> · <a href="CHANGELOG.md">完整 Changelog</a> · <a href="#如何一起参与测试零重装-ipa-热更新">如何测试</a> · <a href="#第二步配置-ios-快捷指令2-秒一键热更新">快捷指令教程</a> · <a href="#english-guide">English</a>
</p>

> ⚡ **为什么来这里测试？**
> 本仓库是 [EeveeSpotifyReincarnated (jiqimaooo's Fork)](https://github.com/jiqimaooo/EeveeSpotifyReincarnated) 的**高频抢先测试通道**。每次修复 UI 细节或新功能后，会第一时间推送最新编译好的 `EeveeSpotify.dylib` 到这里（**更新速度远快于正式版**），方便大家一起真机实测与反馈；只有经过验证稳定后，改动才会正式合入主仓库并发布正式 `.deb`。
>
> ⚠️ **稳定性提示**：这里提供的是开发中的测试构建，可能随时更新或存在未定型变动。如果你只想稳定日常听歌，请前往主仓库下载 [**正式版 Release**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest)。

---

## 当前在线测试包

| 项目 | 值 |
| :--- | :--- |
| **构建时间** | `2026-12-10 19:24:03` |
| **代码基线** | `6bec9e3+未提交测试改动` |
| **SHA-256 校验** | `6d251281`（完整：`6d25128131dcab42343f7cae645d6ed091c07edbb79b696d22cf80ff65aecd68`） |
| **产物大小** | `5.06 MiB`（`5305616` bytes） |
| **本次测试内容** | 修复融合底栏状态下打开并关闭左侧设置侧边栏后，中间迷你播放条与圆形按钮向左偏移错位的问题；融合底栏圆钮与迷你播放条水平位置改为本地对称坐标系计算，彻底免疫侧边栏整体平移影响；展开态同步保护侧边栏平移期间的横向对齐，并禁止侧边栏滑出时污染底栏窗口缓存 |
| **直链下载** | [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) · [InitDeps.zip (首次依赖包)](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip) · [build-info.txt](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.txt) |

---

## 最近更新记录

### `2026-12-10 19:24:03` · 校验 `6d251281` **（当前最新）**
- 修复融合底栏状态下打开并关闭左侧设置侧边栏后，中间迷你播放条与圆形按钮向左偏移错位的问题
- 融合底栏圆钮与迷你播放条水平位置改为本地对称坐标系计算，彻底免疫侧边栏整体平移影响
- 展开态同步保护侧边栏平移期间的横向对齐，并禁止侧边栏滑出时污染底栏窗口缓存

### `2026-12-10 17:55:31` · 校验 `e1df026c`
- 修复浅色模式下首页头像右侧筛选按钮点击后变白问题：切为绿底或取消模糊时自动撤回残留的浅色玻璃/白灰 contentView 覆盖层
- 排除 Spotify 亮绿强调色被误判为深色保护背景导致的白字还原
- 放宽窄芯片/32pt 清除按钮尺寸识别防止映射纯白或隐身
- 新增 UIButton.setConfiguration: 拦截与点击切态后芯片子视图轻量重同步。

### `2026-12-10 16:35:43` · 校验 `6fc84ae9`
- 深度优化首页滑动与切换底部 Tab 首帧流畅度：AdaptiveTheme 新增深色模式零遍历快路径、类标志位掩码与单帧拓扑表面缓存、色彩与尺寸廉价判断前置剪枝并消除冗余图标定时器
- UserDefault 新增线程安全内存解码缓存消除每帧 JSONDecoder 开销
- GlassTabBar 与 GlassDockCollapse 缓存原生 TabBar 查找、避免非通透底栏全窗口扫描与冗余布局刷新
- GlassNowPlayingBar 移除每 0.35 秒全子树重扫并缓存连接按钮/进度条/对齐几何
- 关闭闲置通知监听探针并优化 HomeDeclutter/HomeGradient/PlaylistListPaint 滚动期遍历。

### `2026-12-10 14:58:38` · 校验 `4c2cc881`
- 修复浅色模式下个人中心顶部渐变硬断层、「编辑」按钮文字隐形及「没有歌单」黑色遮罩
- 统一浅色模式下搜索页顶部筛选标签胶囊背景与选中样式
- 根治浅色「跟随系统」冷启动闪黑背景问题
- 支持 LiveContainer 模块文件夹独立热更新（@loader_path 与同目录加载资源）

> 📋 查看全部历史热更新记录与详细校验值：[**CHANGELOG.md**](CHANGELOG.md)

---

## 如何一起参与测试（零重装 IPA 热更新）

推荐使用 **LiveContainer 模块文件夹 + iOS 快捷指令**：首次配置好一次性依赖后，以后每次更新都**不需要重新打包、重签名或重装 Spotify IPA**，手机点一下快捷指令 2 秒覆盖即生效，而且完全不影响你日常主力版 Spotify！

### 第一步：一次性环境准备（LiveContainer 推荐方案）

1. **安装原版未注入 Spotify IPA**：在 LiveContainer 中导入你自己的原版未注入 Spotify IPA（注：本仓库及主仓库均只提供开源插件产物，不分发闭源 Spotify `.ipa`）。
2. **创建独立模块文件夹**：打开手机自带「文件」App → 进入 `我的 iPhone / LiveContainer / Tweaks/`，新建文件夹 `EeveeSpotify`。
3. **放入一次性运行时依赖（一键下载）**：直接下载本仓库提供的一次性开源依赖包 [**InitDeps.zip**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip)（仅 1.9 MB，解压一次即可，后续热更新永远只需替换 `EeveeSpotify.dylib`），解压后把里面的 4 项直接放进 `LiveContainer/Tweaks/EeveeSpotify/` 目录中：
   - `EeveeSwiftProtobuf.framework`
   - `Orion.framework`（官方 `theos/orion` arm64/arm64e 运行时）
   - `EeveeSpotify.bundle`（多语言与配置文件资源包）
   - `KaraokeBackgroundShader.metallib`（卡拉 OK Metal 着色器）
   - 第一次也可顺手把 [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) 放进该目录（或直接运行下面的快捷指令自动下载）。
   - *说明：测试版 `EeveeSpotify.dylib` 已内置 `@loader_path` RPATH 并支持同目录自动加载 `.bundle` 与 `.metallib`，因此无需把插件注入 `.app` 内部。*
4. **绑定模块文件夹**：打开 LiveContainer → 长按测试版 Spotify → 进入「设置」→「Tweak / 模块文件夹」→ 选择刚刚建好的 `EeveeSpotify` 文件夹即可。

> **如果你使用越狱（Rootless）或其他独立 dylib 加载环境**：无需上述步骤，直接下载上方 [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) 替换对应路径下的原 `EeveeSpotify.dylib` 并重启 Spotify 即可。

---

### 第二步：配置 iOS 快捷指令（2 秒一键热更新）

为了彻底避开 GitHub 匿名 API 限流（免 Token）与 CDN 旧缓存，本仓库使用固定滚动 Release（`latest`）直链 + `?t=<随机数>` 实时穿透缓存。

在手机打开自带「快捷指令」App，新建一个快捷指令（可改名为 **「热更新」** 并添加到主屏幕），按下面顺序添加动作（**务必先存完 `.dylib` 再拉 `build-info.txt`**，顺着默认连线绝不会误把文本存成 dylib）：

1. **随机数字**
   - 范围填 `1` 到 `999999`（用于拼接 `?t=` 实时穿透缓存，确保 0 秒拉到最新一版）
2. **获取 URL 内容**（先下载最新动态库）
   - URL 填：`https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib?t=` + 点下方变量选择 **【第 1 步的随机数字】**
3. **如果**（安全防呆，默认自动连接第 2 步的 `.dylib`）
   - 点击第 2 步输出的 `URL 的内容` → 属性选择 **文件大小** → 条件选 **大于** → 填 `1000` `KB`
   - **如果成立**：
     1. **存储文件**：保存 **第 2 步的 `URL 的内容`**（确保选的是 `.dylib` 那一步！）
        - 关闭 **「询问存储位置」**
        - 存储位置选择 `我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`
        - 子路径填写 `EeveeSpotify.dylib`
        - 打开 **「覆盖现有文件」**
     2. **获取 URL 内容**（可选，存完 `.dylib` 后再拉取构建说明）：
        - URL 填：`https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.txt?t=` + 选择 **【第 1 步的随机数字】**
     3. **显示通知**：自动连接上一步的 `URL 的内容`（弹出最新构建时间、校验码和改动说明）
   - **否则**：
     - **显示提醒**：`下载失败（文件大小异常），请检查网络后重试`

### 日常测试流程
1. 点桌面 **「热更新」** 快捷指令 → 等待 2–3 秒弹出最新构建时间与校验码通知；
2. 上滑彻底划掉测试版 Spotify 后台 → 重新打开即可体验最新改动！

---

## 反馈问题

非常欢迎一起帮忙挑刺和反馈！测试中如果遇到浅色/深色模式错位、液态玻璃异常或交互问题，请前往主仓库 [**Issues**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues) 提交，建议附上：
- 问题页面截图或简短录屏；
- 手机型号、iOS 版本，以及当前开关状态（深色/浅色/跟随系统、液态玻璃开/关）；
- 快捷指令弹窗里显示的 **构建时间** 与 **校验码（前 8 位）**，方便精准定位到对应测试构建。

---

## English Guide

> ⚡ **Fast-Track Dev Testing Channel** for [EeveeSpotifyReincarnated (jiqimaooo's Fork)](https://github.com/jiqimaooo/EeveeSpotifyReincarnated).
> New UI fixes and tweaks are pushed here immediately as a standalone rootless `EeveeSpotify.dylib` before reaching stable releases. See [**CHANGELOG.md**](CHANGELOG.md) for every hot-reload update's details. For daily stable use, grab the latest `.deb` from [Stable Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest).

### Zero-Reinstall Hot-Reload Setup (LiveContainer)
1. Install a stock (unmodified) Spotify IPA in **LiveContainer** (no closed-source `.ipa` is distributed here).
2. Create folder `On My iPhone / LiveContainer / Tweaks / EeveeSpotify/`, download and unzip the one-time open-source runtime bundle [**InitDeps.zip**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip) (1.9 MB — contains `EeveeSwiftProtobuf.framework`, `Orion.framework`, `EeveeSpotify.bundle`, and `KaraokeBackgroundShader.metallib`) directly into that folder. The test `.dylib` ships with `@loader_path` RPATH and loads `.bundle` / `.metallib` directly from its own directory.
3. In LiveContainer, assign the `EeveeSpotify` tweak folder to your test Spotify app.

### iOS Shortcut Setup (No Token · No API Rate Limit · Zero Stale Cache)
1. **Random Number**: between `1` and `999999`.
2. **Get Contents of URL** *(download dylib first)*: `https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib?t=` + `[Random Number]`.
3. **If** `[Step 2 Contents]` → **File Size** is greater than `1000 KB`:
   - **Save File**: save `[Step 2 Contents]` to `On My iPhone / LiveContainer / Tweaks / EeveeSpotify`, Subpath `EeveeSpotify.dylib`, **Ask Where to Save = OFF**, **Overwrite If File Exists = ON**.
   - **Get Contents of URL** *(optional, fetch build info AFTER saving the dylib so Shortcuts never saves the text file by mistake)*: `https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.txt?t=` + `[Random Number]`.
   - **Show Notification**: `[Build Info Contents]`.
   - **Otherwise**: **Show Alert** `Download failed, please check your network.`

Tap the Shortcut, wait 2–3 seconds for the notification, force-quit and relaunch Spotify to test the latest build immediately. Please report findings with screenshots and the build SHA at [Issues](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues).

---

## 免责与合规说明 / Disclaimer

- 本仓库仅分发开源插件编译产物（`EeveeSpotify.dylib` / 一次性开源依赖 `InitDeps.zip`）与构建元数据，**绝不托管或分发闭源 Spotify `.ipa`**。
- 本仓库仅用于开发测试与问题验证，不保证每个测试构建的长期稳定性；最终稳定发布请以 [EeveeSpotifyReincarnated Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases) 为准。
