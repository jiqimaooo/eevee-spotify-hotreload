# 热更新测试记录（Dev Hot-Reload Changelog）

> 记录每一次推送到 `jiqimaooo/eevee-spotify-hotreload` 热更新测试通道的构建改动，方便测试同学核对**构建时间**、**SHA-256 校验码**以及**本次重点验证内容**。
> 返回测试指南与快捷指令教程：[README.md](README.md) · 问题反馈：[主仓库 Issues](https://github.com/jiqimaooo/EeveeSpotifyReincarnated/issues)

---

## 2026-12-10 17:55:31 · `e1df026c` `最新 / Latest`

- **代码基线**：`6bec9e3+未提交测试改动`
- **产物大小**：`5.06 MiB`（`5305616` bytes）
- **SHA-256**：`e1df026c409eee5ee0a252396fcd576c5fb7907524546f24156ce365009a775b`
- **改动说明**：
  - 修复浅色模式下首页头像右侧筛选按钮点击后变白问题：切为绿底或取消模糊时自动撤回残留的浅色玻璃/白灰 contentView 覆盖层
  - 排除 Spotify 亮绿强调色被误判为深色保护背景导致的白字还原
  - 放宽窄芯片/32pt 清除按钮尺寸识别防止映射纯白或隐身
  - 新增 UIButton.setConfiguration: 拦截与点击切态后芯片子视图轻量重同步。

## 2026-12-10 16:35:43 · `6fc84ae9`

- **代码基线**：`6bec9e3+未提交测试改动`
- **产物大小**：`5.04 MiB`（`5289008` bytes）
- **SHA-256**：`6fc84ae94f58743ee7995569fc60903576d74bdbc93295091e8a4be9dc092dcb`
- **改动说明**：
  - 深度优化首页滑动与切换底部 Tab 首帧流畅度：AdaptiveTheme 新增深色模式零遍历快路径、类标志位掩码与单帧拓扑表面缓存、色彩与尺寸廉价判断前置剪枝并消除冗余图标定时器
  - UserDefault 新增线程安全内存解码缓存消除每帧 JSONDecoder 开销
  - GlassTabBar 与 GlassDockCollapse 缓存原生 TabBar 查找、避免非通透底栏全窗口扫描与冗余布局刷新
  - GlassNowPlayingBar 移除每 0.35 秒全子树重扫并缓存连接按钮/进度条/对齐几何
  - 关闭闲置通知监听探针并优化 HomeDeclutter/HomeGradient/PlaylistListPaint 滚动期遍历。

## 2026-12-10 14:58:38 · `4c2cc881`

- **代码基线**：`d1f07d4+未提交测试改动`
- **产物大小**：`4.99 MiB`（`5237504` bytes）
- **SHA-256**：`4c2cc8814773ee10212b4b85f71f4f6e187064ccab57d631317e110c199d064c`
- **改动说明**：
  - 修复浅色模式下个人中心顶部渐变硬断层、「编辑」按钮文字隐形及「没有歌单」黑色遮罩
  - 统一浅色模式下搜索页顶部筛选标签胶囊背景与选中样式
  - 根治浅色「跟随系统」冷启动闪黑背景问题
  - 支持 LiveContainer 模块文件夹独立热更新（@loader_path 与同目录加载资源）
