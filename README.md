# EeveeSpotify 热更新测试通道（Dev Hot-Reload）

<p align="center">
  <a href="https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib"><img src="https://img.shields.io/badge/Direct%20Download-EeveeSpotify.dylib-1ED760?style=flat-square" alt="Download dylib" /></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-Update%20History-purple?style=flat-square" alt="Changelog" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated"><img src="https://img.shields.io/badge/Main%20Repo-EeveeSpotifyReincarnated-black?style=flat-square" alt="Main Repo" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest"><img src="https://img.shields.io/badge/Stable-Latest%20Release-blue?style=flat-square" alt="Stable Release" /></a>
  <a href="https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues"><img src="https://img.shields.io/badge/Feedback-Issues-orange?style=flat-square" alt="Feedback" /></a>
</p>

<p align="center">
  <a href="#当前在线测试包">当前版本</a> · <a href="#最近更新的功能信息尚未发布至正式-release">新功能与修复</a> · <a href="CHANGELOG.md">完整 Changelog</a> · <a href="#新手-3-步图文上手零重装-ipa-热更新">3 步图文上手</a> · <a href="#常见问题与排查-faq">常见翻车排查</a> · <a href="#english-guide">English</a>
</p>

> ⚡ **为什么来这里测试？**
> 本仓库是 [EeveeSpotifyReincarnated (jiqimaooo's Fork)](https://github.com/jiqimaooo/EeveeSpotifyReincarnated) 的**高频抢先测试通道**。每次修复 UI 细节或新功能后，会第一时间推送最新编译好的 `EeveeSpotify.dylib` 到这里（**更新速度远快于正式版**），方便大家一起真机实测与反馈；只有经过验证稳定后，改动才会正式合入主仓库并发布正式 `.deb`。
>
> ⚠️ **稳定性提示**：这里提供的是开发中的测试构建，可能随时更新或存在未定型变动。如果你只想稳定日常听歌，请前往主仓库下载 [**正式版 Release**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest)。

---

## 当前在线测试包

| 项目 | 值 |
| :--- | :--- |
| **版本进度** | 正式版 `v7.5.1.7` → **待发 `v8.0.0` 抢先测试** |
| **构建时间** | `2026-12-12 12:28:38` |
| **代码基线** | `37e962e` |
| **SHA-256 校验** | `76f74568`（完整：`76f7456844cdf7b11ccfbb7278441eac15e41386d2e0bf3abeb1632265f347e0`） |
| **产物大小** | `5.21 MiB`（`5463312` bytes） |
| **一键快捷指令** | [**① 首次一键安装与体检 (.shortcut)**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut) · [**② 日常 2 秒热更新 (.shortcut)**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut) |
| **单文件直链** | [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) · [InitDeps.zip (首次依赖包)](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip) · [build-info.json](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.json) · [build-info.txt](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.txt) |

---

## 最近更新的功能信息（尚未发布至正式 Release）

> 🚀 **待发正式版预览（`v7.5.1.7` → `v8.0.0`）**：以下新功能与修复均尚未发布至主仓库正式 Release，验收稳定后将随 **`v8.0.0`** 正式发版。

### 🔧 本次构建改动与修复（`2026-12-12 12:28:38` · 校验 `76f74568`）

- 彻底根治单词上浮与长音波动时的视觉抖动：活跃行改为 3.75x 超采样固定透明字形纹理（CGImage）+ 高质量亚像素双线性插值与 clip(to:mask:) 渐进扫光（彻底绕开 CoreText 逐帧像素量化与字体 hinting 闪烁，行静止自动释放缓存）
- 同步新增播放时钟 ±45ms 锁相防抖与亚毫秒 Double 连续时间轴，120Hz 全程如丝绸般纹丝不抖

### 🆕 最近的新功能（待发 `v8.0.0`）

- 1:1 复刻 Apple Music 沉浸式自定义歌词页：120Hz 原生 UIKit 引擎、严格对齐 iOS 原生歌词物理参数（普通词与中文 2s 阻尼弹簧柔浮不拆字、仅 ≥1.0s 且 ≤7 字母拖腔启用临界阻尼耦合波 + 横向呼吸舒展 + 0.40 上限克制柔白光晕）、0.75em 宽羽化丝绸扫光、弹簧波浪级联滚动、长间奏三点呼吸动画、对唱右对齐与伴唱展开、封面多 Pass Metal 动态流光背景
- 全入口零闪烁接管原生全屏歌词（含无时间轴静态歌词）：点击歌词胶囊、原生歌词卡片正文、放大按钮及播放页内嵌单行歌词，无论逐字、逐行还是无滚动纯文本歌词，均统一进入 Apple Music 流光背景页（无时间轴歌词自动切换清晰自由滚动阅读模式，彻底告别旧版半透明 Canvas 遮罩），同时保留原生顶栏分享 / 翻译 / 降人声按钮
- HomePod (AirPlay) & 蓝牙全自动音频延迟补偿：无需任何手动校准开关，实时感知 AVAudioSession 输出路由与系统实测 outputLatency（并辅以 AirPlay 2 基准兜底与 Spotify Connect 远控守卫），自动平滑对齐 HomePod / 蓝牙耳机真实发声时刻，点击歌词跳转零倒退
- 精简并自适应多语言的歌词设置项：移除冗余「反向」开关，保留默认 1.5 的「模糊强度」滑块（0.0~4.0 全行程真实动态缩放景深虚化），新增多语言内置兜底（单文件热更新即可自动跟随系统语言）

### 🛠️ 本轮累计修复（较正式版 `v7.5.1.7`）

- 彻底消除逐词与长音波动时的文字像素抽动与微小回跳抖动：改为 3.75x 超采样固定字形纹理亚像素高质量双线性渲染（关闭 CoreText 像素量化，静止自动释放内存）+ 播放时钟 ±45ms 锁相防抖与亚毫秒 Double 连续时间轴
- 修复带括号伴唱/和声歌词（如《Hello》高潮段）展开与收起时冻结相邻行波浪弹簧并发生高度溢出、导致上下两行歌词重叠的问题
- 修复无时间轴 / 无法滚动歌词且含 Canvas 视频动图背景时回退到 Spotify 旧版半透明原生歌词页的问题
- 修复连接 HomePod (AirPlay) 播放时手机自定义歌词比实际发声快约 1.5–2 秒的不同步问题
- 修复迷你播放器与下方歌单 / 列表歌曲重合时的点击穿透误点问题（覆盖滚动折叠下沉、底部横幅上抬及胶囊内部间隙，并同步加固折叠圆钮与液态玻璃底栏防穿透）
- 修复原生歌词卡片点击穿透与滑动冲突：采用非 UIControl 透明点击层保证播放页上下滑动顺畅不卡手
- 修复下拉关闭弹层闪回二次动画、原生入口切入/切出瞬时闪烁、打开瞬间闪紫底以及首帧歌词行距叠压下沉问题
- 修复点击任意歌词行跳转时从头（0:00）播放的 Bug，现已通过原生 Esperanto Seek 接口精准跳转并乐观防回弹
- 修复模糊强度滑块上限被封死与逐字高亮成排跳动 / 整行背底泛亮问题，恢复精准字形区域逐字扫光

> 📋 查看完整历史更新记录与详细校验值：[**CHANGELOG.md**](CHANGELOG.md)

---

## 新手 3 步图文上手（零重装 IPA 热更新）

推荐使用 **LiveContainer 模块文件夹 + 两款分工明确的 iOS 快捷指令**：首次装好环境后，以后每次更新都**不需要重新打包、重签名或重装 Spotify IPA**，点一下快捷指令 2 秒覆盖即生效，而且完全不影响你日常主力版 Spotify！

| 快捷指令 | 什么时候用 | 做什么 |
| :--- | :--- | :--- |
| [**① EeveeSpotify-Setup.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut)<br>（首次一键安装与体检） | **仅第一次配置**，或遇到闪退 / 没生效想查错时点一下 | 自动校验目录位置 → 自动建 `EeveeSpotify` 文件夹 → 下载并 **SHA-256 校验解压** `InitDeps.zip` → 下载校验最新 `EeveeSpotify.dylib` 并写入版本标记 → **5 项深层文件体检**。装完以后平时不用再点，可以直接删掉。 |
| [**② EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut)<br>（日常 2 秒极速热更新） | **以后每次更新**直接点桌面图标即可 | 导入向导只需选 **1 次** 文件夹，免 Token：拉取 `build-info.json` → 比对纯文本版本标记 `eevee-version.txt`（彻底避免 LiveContainer 重签名导致的误判及 iOS 27 `CODESIGNING` 运行时报错）→ 有新包才弹窗确认并校验下载覆盖。 |

> 💡 **旧版热更新快捷指令用户升级提醒**：如果你此前导入过旧版热更新快捷指令，并在运行后遇到 **「运行时出现问题」**，这是因为 LiveContainer 启动后会原地重签名 `EeveeSpotify.dylib`，iOS 27 禁止快捷指令直接对已被重签的本地 `.dylib` 计算哈希。重新导入上方新版 [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut) 即可彻底根治！

> 🌐 **国内网络环境提醒**：中国大陆网络访问 GitHub 直链（导入或运行快捷指令、下载依赖包/插件）时通常需要**先开启 VPN / 代理**。如提示「网络连接已中断」，请确认代理连接稳定或切换节点后重试。

---

### 第 1 步：在 LiveContainer 中导入纯原版未注入 Spotify IPA

打开 LiveContainer → 点左上角 **`+`** 导入你自己的**纯原版、未注入任何插件的 Spotify IPA**（注：本仓库及主仓库均只提供开源插件产物，不分发闭源 Spotify `.ipa`）。导入完成后会看到绿色的 Spotify 卡片。

> ⚠️ **务必确认是「纯原版未注入」的 Spotify IPA！**
> **切勿导入已经注入过 EeveeSpotify 或其他修改版/整合版的 Spotify IPA**——因为本方案会通过 LiveContainer 的「模块文件夹」动态加载最新版 `EeveeSpotify.dylib`，如果 IPA 本身已经内置了旧版插件，会造成**双份插件重复注入冲突**，轻则功能/界面异常、配置错乱，重则直接启动闪退！

<p align="center">
  <img src="docs/images/01-livecontainer-apps.png" width="320" alt="步骤 1 和 2：导入纯原版未注入 Spotify IPA 与长按进入设置" />
</p>

---

### 第 2 步：运行「一键安装与体检」快捷指令（强烈推荐 · 告别手动解压翻车）

1. 在 iPhone Safari 中点击下载并添加 [**EeveeSpotify-Setup.shortcut（首次一键安装与体检）**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut)；
2. 打开「快捷指令」App 直接点运行它（**无需进编辑器改任何步骤**）：
   - 弹窗点「好」后，在系统文件夹选择器中依次进入 **`我的 iPhone → LiveContainer → Tweaks`**，然后点右上角「打开」（如果你之前已经建好了 `EeveeSpotify` 文件夹，直接选 `EeveeSpotify` 也可以）；
   - 快捷指令会自动检测你选的位置对不对（自动拦截 `iCloud 云盘` 或非 `Tweaks` 目录）、自动创建 `EeveeSpotify` 文件夹、自动下载并 **SHA-256 校验解压** `InitDeps.zip`、自动下载并校验最新 `EeveeSpotify.dylib`；
   - 最后自动执行 **5 项深层文件体检**，看到弹窗显示 **`✅ 5/5 项校验通过`** 即代表文件位置与完整性 100% 正确！

#### ✅ 正确目录外观对照（给手动解压或核对的同学看）
装好后打开手机「文件」App 进入 **`我的 iPhone / LiveContainer / Tweaks / EeveeSpotify/`**，核心文件应包含以下 **5 项**（如图；运行过一键安装或热更新后还会自动生成一个极小的 `eevee-version.txt` 用于防崩溃版本比对，属正常文件请保留）：

<p align="center">
  <img src="docs/images/02-folder-contents.png" width="320" alt="正确目录路径与 5 项文件对照" />
</p>

<details>
<summary>👉 如果不想用安装快捷指令，点此展开「手动下载解压步骤」</summary>

1. 打开手机自带「文件」App → 进入 **`我的 iPhone / LiveContainer / Tweaks/`**，新建文件夹命名为 `EeveeSpotify`（注意大小写，**不要放在 iCloud 云盘**）；
2. 下载一次性开源依赖包 [**InitDeps.zip**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/InitDeps.zip)（约 `1.9 MB`），在手机「文件」App 中点击解压；
3. **重点防踩坑**：iOS「文件」App 解压后会自动包一层 `InitDeps` 文件夹，**请点进 `InitDeps` 文件夹里面**，把里面的 4 项（`EeveeSwiftProtobuf.framework`、`Orion.framework`、`EeveeSpotify.bundle`、`KaraokeBackgroundShader.metallib`）**直接移动**到 `LiveContainer/Tweaks/EeveeSpotify/` 下，**切勿把 `InitDeps` 文件夹本身整层塞进去**！
4. 下载最新的 [**EeveeSpotify.dylib**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib)（约 `5.2 MB`）同样放进 `LiveContainer/Tweaks/EeveeSpotify/`，确认一共 5 项且与上图一致即可。

</details>

---

### 第 3 步：在 LiveContainer 中绑定模块文件夹并配置日常热更新

1. 回到 LiveContainer 的「App」页，**长按 Spotify 卡片** → 点「设置」→ 点 **「模块文件夹」** → 选择刚刚建好的 **`EeveeSpotify`**（只需绑定这一次，以后永不用改！）：

<p align="center">
  <img src="docs/images/03-livecontainer-bind.png" width="320" alt="步骤 3：在 LiveContainer 中绑定 EeveeSpotify 模块文件夹" />
</p>

2. 返回点绿色 **「启动」** 打开测试版 Spotify，进设置即可看到 EeveeSpotify！
3. **配置日常 2 秒极速热更新**（以后每次有新测试包就点这个）：
   - 在 iPhone Safari 点击导入 [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut)；
   - **导入向导只需选 1 次目录**：添加时会弹出配置提示，点选 **`我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`**（直接选 `Tweaks` 也会自动识别）即可一劳永逸，无需进编辑器改多处位置（可添加到主屏幕改名为「热更新」）；
   - 以后更新只需：**点桌面「热更新」** → 看弹窗改动点「好」→ **上滑彻底划掉测试版 Spotify 后台重开**即生效！

> 💡 **进阶技巧（国内用户自动开关 VPN）**：`EeveeSpotify-HotReload.shortcut` 刻意保持极简清爽，如果你习惯让快捷指令自动连代理，导入后可在最开头加上你常用代理 App（如 Shadowrocket、Stash、Quantumult X 等）的「打开 VPN + 等待 2 秒」，末尾加「关闭 VPN」即可。

> **如果你使用越狱（Rootless）或其他独立 dylib 加载环境**：无需 LiveContainer，直接下载上方 [EeveeSpotify.dylib](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify.dylib) 替换原动态库并重启 Spotify 即可。

<details>
<summary>🛠️ 想手动从零新建「日常热更新」快捷指令？点此展开完整动作清单</summary>

在手机「快捷指令」App 新建快捷指令，按顺序添加：

1. **随机数字**：范围 `1` 到 `999999`（拼接 `?t=` 穿透缓存）
2. **获取 URL 内容**（先拉取不到 1 KB 的版本元数据）：
   - URL：`https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/build-info.json?t=` + 【第 1 步 随机数】
3. **从输入获取文本**：输入选【第 2 步 URL 的内容】*（必须：GitHub Release 响应头为 `application/octet-stream`，先转文本再解析字典才不会报错）*
4. **从输入获取字典**：输入选【第 3 步 文本】
5. 添加 4 个 **获取字典值**（来源均选【第 4 步 字典】），键依次填 `sha256`、`short_sha256`、`time`、`note`
6. **如果**（网络防呆）：【`sha256` 字典值】**没有任何值** → **显示提醒** `检测更新失败，请检查网络连接后重试` → **停止此快捷指令**
7. **从文件夹获取文件**（读取本地版本标记，**切勿直接对本地 `EeveeSpotify.dylib` 算哈希，否则会被 iOS 27 `CODESIGNING` 拦截报错**）：
   - 文件夹选 `我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`，路径填 `eevee-version.txt`，展开关闭 **「未找到时报错」**
8. **从输入获取文本**：输入选【第 7 步 文件】
9. **如果**（版本比对）：【第 8 步 文本】**包含**【`sha256` 字典值】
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
        - **文本** + **存储文件**：将【`sha256` 字典值】保存为同目录 `eevee-version.txt`（覆盖现有文件）
        - **显示通知**：`EeveeSpotify 热更新完成（[short_sha256]）` / `SHA-256 校验通过！划掉 Spotify 后台重开即可生效。`
        - **否则**：**显示提醒** `下载校验失败，未覆盖原文件，请检查网络后重试。`

</details>

---

## 常见问题与排查（FAQ）

<details>
<summary><b>Q1：我手动解压 InitDeps.zip 后，为什么看着和教程写的内容不一样？</b></summary>

常见有 4 个原因，**最省事的解决方式是直接运行一遍 [① EeveeSpotify-Setup.shortcut](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut) 自动校验解压修复**：
1. **iOS 自带「文件」App 自动多套了一层 `InitDeps` 文件夹**：请点进 `InitDeps` 里面把 4 项搬到 `EeveeSpotify/` 根目录，别把 `InitDeps` 整层塞进去；
2. **`.bundle` 显示为白色单文件图标**：iOS「文件」App 把 `EeveeSpotify.bundle` 识别为软件包（白纸 `BUNDLE` 图标，点不开）完全正常，如上图所示；
3. **用了第三方解压软件（如解压专家等）**：第三方工具会把 `.bundle` 展开成 60 多个 `.lproj/Localizable.strings` 文件让人看花眼，请改用自带「文件」App 或直接用本仓库的「一键安装快捷指令」；
4. **网络中断下成了残缺压缩包**：如果下载下来的 `InitDeps.zip` 不足 `1.9 MB`，解压就会残缺报错。使用「一键安装快捷指令」会自动校验完整 **SHA-256**，下坏了会自动拦截不会写入脏文件。

</details>

<details>
<summary><b>Q2：运行快捷指令提示「网络连接已中断」或「检测更新失败」怎么办？</b></summary>

GitHub Release 下载会 302 跳转到 `release-assets.githubusercontent.com` / `objects.githubusercontent.com`。中国大陆网络环境下请：
1. 确认已开启 VPN / 代理，且代理规则覆盖 GitHub 及 `githubusercontent.com`；
2. 若刚打开代理就立刻点快捷指令，可能握手尚未稳定，等 2 秒重试或换一个节点即可。

</details>

<details>
<summary><b>Q3：装完打开 Spotify 没看到 EeveeSpotify 设置，或者界面异常 / 启动闪退怎么办？</b></summary>

1. **先确认导入的是不是「纯原版未注入」的 Spotify IPA**：如果导入的是已经内置过 EeveeSpotify 或其他插件的修改版 IPA，再挂模块文件夹会双份重复注入导致冲突或闪退，请删除后重新导入纯原版脱壳 IPA；
2. 直接运行一次 [**① EeveeSpotify-Setup.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut)，让它自动做 5 项深层体检，看是否全部 **`5/5 项校验通过`**；
3. 确认 LiveContainer 里长按测试版 Spotify → 设置 → **模块文件夹**已选中 `EeveeSpotify`（参考第 3 步截图）；
4. 确认模块文件夹在 **`我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`**（本地目录），不要放在 `iCloud 云盘`；
5. 上滑卡片**彻底划掉 Spotify 后台**后重新从 LiveContainer 启动。

</details>

<details>
<summary><b>Q4：运行快捷指令突然弹出「运行时出现问题」怎么办？</b></summary>

这是旧版快捷指令在 **iOS 27 + LiveContainer** 下的已知系统限制：LiveContainer 启动 Spotify 时会原地重签名 `EeveeSpotify.dylib`，旧版快捷指令随后对磁盘上已被重签的 `.dylib` 调用「生成哈希（SHA-256）」时会被系统内核以 `CODESIGNING: Invalid Page` 终止。
**解决办法**：删除旧版快捷指令，重新导入本页最新版 [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut)（已改为比对纯文本版本标记 `eevee-version.txt`，彻底根治报错且不再受重签名影响）。

</details>

---

## 反馈问题

非常欢迎一起帮忙挑刺和反馈！测试中如果遇到浅色/深色模式错位、液态玻璃异常、歌词动效或交互问题，请前往主仓库 [**Issues**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues) 提交，建议附上：
- 问题页面截图或简短录屏；
- 手机型号、iOS 版本，以及当前开关状态（深色/浅色/跟随系统、液态玻璃开/关）；
- 快捷指令弹窗里显示的 **构建时间** 与 **校验码（前 8 位）**，方便精准定位到对应测试构建。

---

## English Guide

> ⚡ **Fast-Track Dev Testing Channel** for [EeveeSpotifyReincarnated (jiqimaooo's Fork)](https://github.com/jiqimaooo/EeveeSpotifyReincarnated).
> New UI fixes and tweaks are pushed here immediately as a standalone rootless `EeveeSpotify.dylib` before reaching stable releases. See [**CHANGELOG.md**](CHANGELOG.md) for every hot-reload update's details. For daily stable use, grab the latest `.deb` from [Stable Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases/latest).

### ✨ Unreleased Highlights (Ahead of `v7.5.1.7` → Upcoming `v8.0.0`)

**New Features (Not yet in stable release):**
- 1:1 Apple Music-style full-screen custom lyrics view: 120Hz native UIKit engine faithfully reproducing native iOS lyrics physics (2s damped whole-word & CJK spring rise, coupled critically-damped sustained-word wave with symmetric horizontal breathing & restrained 0.40 soft bloom for >=1s words), silky feathered sweep, spring cascade scrolling, 3-dot interlude breathing indicator, duet alignment & Metal fluid album-art background
- Zero-flicker takeover for all native fullscreen lyrics entry points, including static/unsynced lyrics rendered in a clean scrollable reading mode over the Apple Music fluid background
- Zero-config automatic audio output latency compensation for AirPlay (HomePod) and Bluetooth routes with Spotify Connect remote guard
- Streamlined localized lyrics settings with full-range adjustable Blur Intensity (default 1.5, 0.0–4.0) and built-in localization fallback

**Recent Fixes:**
- Eliminated glyph pixel jitter and micro-stuttering during word lift/wave animations via supersampled fixed glyph sprite bilinear rendering and a phase-locked sub-millisecond playback clock stabilizer
- Fixed overlapping lyric lines when parenthesized background harmony vocals expand/collapse rapidly (e.g. dense chorus sections)
- Fixed unsynced/non-scrolling lyrics on Canvas tracks falling back to Spotify's translucent native lyrics page
- Fixed custom lyrics running ~1.5–2s ahead of acoustic playback when streaming to HomePod over AirPlay
- Fixed mini player tap-through onto underlying playlist / track rows across collapsed dock, banner-lifted states, and capsule gaps
- Fixed lyrics card scroll vs. tap interference via a non-UIControl transparent tap shield
- Fixed dismiss flash, native-entry open/close flicker, initial purple background flash, and first-frame line overlap
- Fixed tapping a lyric line jumping back to 0:00 via native Esperanto seek bridging
### Two Purpose-Built iOS Shortcuts (Zero Re-Sign · SHA-256 Verified · No Token)
1. **First-Time Setup & Health Check**: [**EeveeSpotify-Setup.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut)
   - Run once for initial setup (or anytime to diagnose missing/misplaced files).
   - Prompts you to pick `On My iPhone / LiveContainer / Tweaks` (or an existing `EeveeSpotify` folder), rejects wrong paths (like iCloud Drive or Downloads), creates `EeveeSpotify/` automatically, downloads & SHA-256 verifies & extracts `InitDeps.zip` (`EeveeSwiftProtobuf.framework`, `Orion.framework`, `EeveeSpotify.bundle`, `KaraokeBackgroundShader.metallib`), installs the latest `EeveeSpotify.dylib`, and runs a 5-item deep verification check.
2. **Daily 2-Second Hot-Reload**: [**EeveeSpotify-HotReload.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-HotReload.shortcut)
   - Lightweight daily updater with a single one-time folder picker prompt during import (selecting either `EeveeSpotify` or `Tweaks` works).
   - Checks `build-info.json` against a lightweight plain-text `eevee-version.txt` marker (avoiding iOS 27 `CODESIGNING` crashes and LiveContainer in-place re-signing hash mismatches), previews changelogs on new builds, verifies SHA-256 on the downloaded stream, and overwrites safely.

### 3-Step LiveContainer Setup
1. Import a **clean, stock (unmodified / uninjected)** Spotify IPA into **LiveContainer** (no closed-source `.ipa` is distributed here).
   - **Important**: Do **not** use an IPA that already has EeveeSpotify or other tweaks pre-injected — loading `EeveeSpotify.dylib` via LiveContainer's Tweak Folder on top of a pre-injected IPA will cause duplicate-injection conflicts, UI glitches, or startup crashes.
2. Run [**EeveeSpotify-Setup.shortcut**](https://github.com/jiqimaooo/eevee-spotify-hotreload/releases/download/latest/EeveeSpotify-Setup.shortcut) and select `On My iPhone / LiveContainer / Tweaks` until you see **5/5 verified**.
3. Long-press Spotify in LiveContainer → **Settings** → **Tweak Folder** → select `EeveeSpotify`, then launch Spotify. For future updates, tap **EeveeSpotify-HotReload**, force-quit Spotify, and relaunch.

> **Network Note**: In regions with restricted access to GitHub (e.g., Mainland China), please enable a VPN/proxy before running the shortcuts.

Please report findings with screenshots and the build SHA at [Issues](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues).

---

## 开源协议、溯源与免责说明 / License, Attribution & Disclaimer

- **开源协议与源码**：本测试通道产出的 `EeveeSpotify.dylib` 严格遵循 [**GNU General Public License v3.0 (GPLv3)**](LICENSE) 协议，对应源码托管于主仓库 [**jiqimaooo/EeveeSpotifyReincarnated**](https://github.com/jiqimaooo/EeveeSpotifyReincarnated)（基于上游开源项目 [**SideloadLabs/EeveeSpotifyReincarnated**](https://github.com/SideloadLabs/EeveeSpotifyReincarnated) 独立增强维护，谨此致谢上游全部维护者与贡献者）。
- **合规红线**：本仓库仅分发开源插件编译产物（`EeveeSpotify.dylib` / 一次性开源依赖 `InitDeps.zip`）与构建元数据，**绝不托管或分发闭源 Spotify `.ipa`**，与 Spotify AB 无任何关联或背书。
- **稳定性提示**：本仓库仅用于开发测试与问题验证，不保证每个测试构建的长期稳定性；最终稳定发布请以 [EeveeSpotifyReincarnated Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases) 为准。
