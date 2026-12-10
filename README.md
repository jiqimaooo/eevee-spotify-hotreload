# EeveeSpotify 热更新测试仓库（Dev / Hot-Reload）

> ⚠️ **开发测试专用**：本仓库仅用于 [EeveeSpotifyReincarnated](https://github.com/jiqimaooo/EeveeSpotifyReincarnated) 日常开发期间的真机零重装热更新验证，产物为未正式发版的中间构建，可能随时变更或存在未稳定问题。
>
> 如需稳定正式版 `.deb`，请前往主仓库 [Releases](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/releases)。

---

## 当前在线测试包

| 项目 | 值 |
| :--- | :--- |
| **构建时间** | `2026-12-10 13:54:43` |
| **代码基线** | `4922b15+未提交测试改动` |
| **SHA-256 校验** | `4c2cc881`（完整：`4c2cc8814773ee10212b4b85f71f4f6e187064ccab57d631317e110c199d064c`） |
| **产物大小** | `4.99 MiB`（`5237504` bytes） |
| **测试内容** | 修复浅色个人中心头部渐变、编辑按钮及空歌单黑色遮罩 |

---

## 仓库结构与维护机制

- `EeveeSpotify.dylib`：最新编译的 rootless 动态库测试产物（已配置 `@loader_path` RPATH，搭配 LiveContainer 模块文件夹独立热更新，无需重签或重装 Spotify IPA）。
- `build-info.json`：本次构建的元数据（时间、基线、完整 SHA-256、字节大小与改动说明）。
- **单 Commit 防膨胀机制**：每次推送均通过孤立分支单 Commit 覆盖 `main`，仓库历史永远仅保留最新 1 条提交，体积稳定在 ~2 MB。

---

## 手机端零缓存热更新配置（iOS 快捷指令，免 Token）

> 通过先查询 `/commits/main` 获取最新 Commit SHA，再按精确 SHA 从 `raw.githubusercontent.com` 拉取纯 `application/octet-stream` 二进制流，彻底规避 `main` 分支 5 分钟 CDN 旧缓存与响应头编码解析风险，且无需配置任何 Token。

1. **获取 URL 内容**（`GET`）：`https://api.github.com/repos/jiqimaooo/eevee-spotify-hotreload/commits/main`
2. **获取词典值**：从第 1 步结果读取键 `sha`
3. **获取词典值**：从第 1 步结果读取键 `commit.message`
4. **获取 URL 内容**（`GET`）：`https://raw.githubusercontent.com/jiqimaooo/eevee-spotify-hotreload/<第2步sha>/EeveeSpotify.dylib`
5. **如果** 第 4 步结果的**文件大小 > 1000 KB**：
   - **存储文件**：覆盖保存到 `我的 iPhone / LiveContainer / Tweaks / EeveeSpotify`，子路径 `EeveeSpotify.dylib`（关闭询问位置、开启覆盖现有文件）
   - **显示通知**：`热更新完成：<第3步commit.message>`
   - 否则弹窗提示下载失败，不覆盖本地旧文件。

> 提示：GitHub 未认证 API 每小时有 60 次请求额度，日常真机热更新完全够用。
