# 热更新测试记录（Dev Hot-Reload Changelog）

> 记录每一次推送到 `jiqimaooo/eevee-spotify-hotreload` 热更新测试通道的构建改动，方便测试同学核对**构建时间**、**SHA-256 校验码**以及**本次重点验证内容**。
> 返回测试指南与快捷指令教程：[README.md](README.md) · 问题反馈：[主仓库 Issues](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues)

---

## 2026-12-10 14:47:01 · `4c2cc881` `最新 / Latest`

- **代码基线**：`d1f07d4+未提交测试改动`
- **产物大小**：`4.99 MiB`（`5237504` bytes）
- **SHA-256**：`4c2cc8814773ee10212b4b85f71f4f6e187064ccab57d631317e110c199d064c`
- **改动说明**：
  - 修复浅色模式下个人中心顶部渐变硬断层、「编辑」按钮文字隐形及「没有歌单」黑色遮罩
  - 统一浅色模式下搜索页顶部筛选标签胶囊背景与选中样式
  - 根治浅色「跟随系统」冷启动闪黑背景问题
  - 支持 LiveContainer 模块文件夹独立热更新（@loader_path 与同目录加载资源）
