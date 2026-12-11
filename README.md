# EeveeSpotify 热更新测试通道（Dev Hot-Reload）

<p align="center">
  <a href="https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib"><img src="https://img.shields.io/badge/Direct%20Download-EeveeSpotify.dylib-1ED760?style=flat-square" alt="Download dylib" /></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-Update%20History-purple?style=flat-square" alt="Changelog" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated"><img src="https://img.shields.io/badge/Main%20Repo-EeveeSpotifyReincarnated-black?style=flat-square" alt="Main Repo" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest"><img src="https://img.shields.io/badge/Stable-Latest%20Release-blue?style=flat-square" alt="Stable Release" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues"><img src="https://img.shields.io/badge/Feedback-Issues-orange?style=flat-square" alt="Feedback" /></a>
</p>

<p align="center">
  <a href="#当前在线测试包">当前版本</a> · <a href="#最新更新记录">最新更新</a> · <a href="CHANGELOG.md">完整 Changelog</a> · <a href="#如何一起参与测试零重装-ipa-热更新">如何测试</a> · <a href="#第二步配置-ios-快捷指令2-秒一键热更新">快捷指令教程</a> · <a href="#english-guide">English</a>
</p>

> ⚡ **为什么来这里测试？**
> 本仓库是 [EeveeSpotifyReincarnated (jiqimaooo's Fork)](https://github.com/jiqimaooo/EeveeSpotifyReincarnated) 的**高频抢先测试通道**。每次修复 UI 细节或新功能后，会第一时间推送最新编译好的 `EeveeSpotify.dylib` 到这里（**更新速度远快于正式版**），方便大家一起真机实测与反馈；只有经过验证稳定后，改动才会正式合入主仓库并发布正式 `.deb`。
>
> ⚠️ **稳定性提示**：这里提供的是开发中的测试构建，可能随时更新或存在未定型变动。如果你只想稳定日常听歌，请前往主仓库下载 [**正式版 Release**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest)。

---

## 当前在线测试包

| 项目 | 值 |
| :--- | :--- |
| **构建时间** | `2026-12-11 20:03:23` |
| **代码基线** | `cae4b76+未提交测试改动` |
| **SHA-256 校验** | `a9258653`（完整：`a9258653f387d5b3bb3c99a27898710dee37e1d3091ae873a60b29e0b8486462`） |
| **产物大小** | `5.15 MiB`（`5395088` bytes） |
| **本次测试内容** | Apple Music 歌词页 v2.5 原生入口零闪烁直通：放弃原生页嵌子视图，改为双保险源头拦截（原生卡片右上角展开钮前置拦截 + UIViewController.present 拦截 FullscreenElementViewController），展开与收起 100% 同胶囊按钮零闪烁、下拉不再露出原生暂停底栏；新增专辑封面同步首帧初始化与缓存，彻底消除打开瞬间闪紫底 |
| **直链下载** | [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) · [InitDeps.zip (首次依赖包)](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip) · [一键导入快捷指令 (.shortcut)](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut) · [build-info.json](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.json) · [build-info.txt](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.txt) |

---

## 最新更新记录

### `2026-12-11 20:03:23` · 校验 `a9258653` **（当前最新）**
- Apple Music 歌词页 v2.5 原生入口零闪烁直通：放弃原生页嵌子视图，改为双保险源头拦截（原生卡片右上角展开钮前置拦截 + UIViewController.present 拦截 FullscreenElementViewController），展开与收起 100% 同胶囊按钮零闪烁、下拉不再露出原生暂停底栏
- 新增专辑封面同步首帧初始化与缓存，彻底消除打开瞬间闪紫底

> 📋 查看更多历史更新记录与详细校验值：[**CHANGELOG.md**](CHANGELOG.md)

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

### 第二步：配置 iOS 快捷指令（智能版本检测 + SHA-256 校验 · 2 秒一键热更新）

为了彻底避开 GitHub 匿名 API 限流（免 Token）与 CDN 旧缓存，本仓库使用固定滚动 Release（`latest`）直链 + `?t=<随机数>` 实时穿透缓存；每次运行先拉取不到 1 KB 的 `build-info.json` 与手机本地 `EeveeSpotify.dylib` 的真实 **SHA-256** 比对——**有新包才弹窗显示改动并询问更新，已是最新直接提示退出不浪费流量；下载后还会二次校验 SHA-256，确认无损才覆盖写入**。

#### 方式一：一键导入现成签名快捷指令（推荐）
1. 在 iPhone Safari 中点击下载 [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut)，点开直接「添加快捷指令」；
2. 打开该快捷指令编辑，仅需把下面 **2 处文件夹位置** 点选成 **`我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`** 即可一劳永逸：
   - 中段：`从路径 EeveeSpotify.dylib 获取 [文件夹] 中的文件`
   - 末尾：`将 URL 的内容 存储到 [文件夹]`（子路径 `EeveeSpotify.dylib`）

> 🌐 **国内网络环境提示**：中国大陆网络访问 GitHub 下载直链及导入/运行快捷指令时可能需要先连接 VPN / 代理。如果你习惯让快捷指令自动开关代理，可在导入后自行在开头添加对应代理 App（如 Shadowrocket、Stash、Quantumult X 等）的「打开 VPN + 等待 2 秒」动作，并在末尾添加「关闭 VPN」动作。

#### 方式二：手动新建快捷指令（完整动作清单）
在手机「快捷指令」App 新建快捷指令（可改名为 **「热更新」** 并添加到主屏幕），按顺序添加：

1. **随机数字**：范围 `1` 到 `999999`（拼接 `?t=` 穿透缓存）
2. **获取 URL 内容**（先拉取不到 1 KB 的版本元数据）：
   - URL：`https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.json?t=` + 【第 1 步 随机数】
3. **从输入获取文本**：输入选【第 2 步 URL 的内容】*（必须：GitHub Release 响应头为 `application/octet-stream`，先转文本再解析字典才不会报错）*
4. **从输入获取字典**：输入选【第 3 步 文本】
5. 添加 4 个 **获取字典值**（来源均选【第 4 步 字典】），键依次填 `sha256`、`short_sha256`、`time`、`note`
6. **如果**（网络防呆）：【`sha256` 字典值】**没有任何值** → **显示提醒** `检测更新失败，请检查网络连接后重试` → **停止此快捷指令**
7. **从文件夹获取文件**（读取本地现有动态库）：
   - 文件夹选 `我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`，路径填 `EeveeSpotify.dylib`，展开关闭 **「未找到时报错」**
8. **生成哈希**：输入选【第 7 步 文件】，类型选 **SHA256**
9. **如果**（版本比对）：【第 8 步 哈希】**是**【`sha256` 字典值】
   - **如果成立（已是最新，不下载）**：
     - **显示提醒**（关闭取消按钮）：标题 `当前已是最新版本`，内容 `当前版本（[short_sha256]）已是最新，无需更新。`
   - **否则（检测到新包 → 询问确认 → 下载并二次校验 SHA-256）**：
     1. **显示提醒**（**开启「显示取消按钮」**，点「取消」自动中止，点「好」继续更新）：
        - 标题：`发现新测试包（[short_sha256]）`
        - 内容：`构建时间：[time]` / `改动说明：[note]` / `点击「好」立即拉取更新。`
     2. **获取 URL 内容**（下载最新动态库）：
        - URL：`https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib?t=` + 【第 1 步 随机数】
     3. **生成哈希**：输入选【上一步 URL 的内容】，类型选 **SHA256**
     4. **如果**：【下载文件的 哈希】**是**【`sha256` 字典值】
        - **存储文件**：保存【下载的 URL 的内容】到 `我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`，子路径 `EeveeSpotify.dylib`，关闭 **「询问存储位置」**，开启 **「覆盖现有文件」**
        - **显示通知**：`EeveeSpotify 热更新完成（[short_sha256]）` / `SHA-256 校验通过！划掉 Spotify 后台重开即可生效。`
        - **否则**：**显示提醒** `下载校验失败，未覆盖原文件，请检查网络后重试。`

### 日常测试流程
1. 点桌面 **「热更新」** 快捷指令 → 无新包直接提示已是最新；有新包则预览改动说明，点「好」2 秒完成下载校验并覆盖；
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

### iOS Shortcut Setup (Smart Update Check · SHA-256 Verified · No Token)
- **One-Click Import (Recommended)**: Download [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut) on iPhone Safari, add it to Shortcuts, then bind the two folder pickers (`Get File` & `Save File`) to `On My iPhone / LiveContainer / Tweaks / EeveeSpotify`.
- **Network Note**: In regions with restricted access to GitHub (e.g., Mainland China), please enable a VPN/proxy before running the shortcut (you can optionally add your proxy app's Start/Stop VPN actions at the beginning and end of the shortcut).
- **How It Works**:
  1. Generates a **Random Number** (`1`–`999999`) and fetches `https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.json?t=[Random Number]` (< 1 KB).
  2. Converts the `application/octet-stream` payload via **Get Text from Input** → **Get Dictionary from Input**, and reads `sha256`, `short_sha256`, `time`, and `note`.
  3. Computes the local `EeveeSpotify.dylib` **SHA256** hash (**Get File from Folder** with *Error If Not Found = OFF* → **Generate Hash: SHA256**).
  4. If the hashes match, alerts **"Already Up to Date"** and exits without downloading.
  5. Otherwise, shows a confirmation alert with build time & changelog (**Cancel** aborts, **OK** downloads `https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib?t=[Random Number]`), verifies the downloaded file's **SHA256** against the server hash, overwrites `EeveeSpotify.dylib`, and posts a completion notification.

Force-quit and relaunch Spotify after updating. Please report findings with screenshots and the build SHA at [Issues](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues).

---

## 免责与合规说明 / Disclaimer

- 本仓库仅分发开源插件编译产物（`EeveeSpotify.dylib` / 一次性开源依赖 `InitDeps.zip`）与构建元数据，**绝不托管或分发闭源 Spotify `.ipa`**。
- 本仓库仅用于开发测试与问题验证，不保证每个测试构建的长期稳定性；最终稳定发布请以 [EeveeSpotifyReincarnated Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases) 为准。
