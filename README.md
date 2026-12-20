# dalamudplugins

Mobeilan 的第三方 Dalamud 插件仓库。

在 Dalamud 的设置里打开「自定义插件仓库」，添加下面这个地址，就可以在线安装和更新：

```
https://raw.githubusercontent.com/Mobeilan/DalamudPlugins/main/pluginmaster.json
```

## 收艇队列

- 内部名：SubmarineQueue
- 版本：1.3.6.0
- 作者：Mobeilan
- 命令：`/sq`

纯AI制作 内置收艇并一键收取可选取的同账号下不同角色艇房的小工具。

## 游戏浏览器

- 内部名：GameBrowser
- 版本：1.0.8.0
- 作者：Mobeilan
- 命令：`/web`

在游戏窗口里打开网页。`/web` 打开浏览器，`/web 网址` 直接访问，支持多标签页同时打开多个网页。打开后键盘仍留在游戏里，只有输入文字时才会交给插件；其他插件窗口被选中时会显示在网页前面。设置里可以导入火狐或 Edge 导出的密码 CSV，密码只加密留在本机。需要本机已安装 Microsoft Edge WebView2 运行时。

## 网易云音乐

- 内部名：CloudMusic
- 版本：2.0.2.0
- 作者：Mobeilan
- 命令：`/wyy`

在游戏里搜索和播放网易云音乐。进游戏后自动打开迷你条，主界面可以调节迷你条大小。`/wyy` 打开主界面，`/wyy mini` 打开迷你条。可以扫码登录后查看我喜欢的音乐和歌单，并显示封面和歌词。播放时会关掉游戏里的背景音乐，暂停后恢复。会员歌曲在当前账号不能完整播放时不会改放试听。

## Spotify

- 内部名：SpotifyPlayer
- 版本：1.0.2.0
- 作者：Mobeilan
- 命令：`/spotify`

在游戏窗口中打开 Spotify 网页播放器。`/spotify` 打开主界面，`/spotify mini` 打开迷你条，`/spotify next`、`/spotify prev`、`/spotify pause` 切歌或暂停。登录、搜索、歌单和歌词都使用 Spotify 自己的页面。播放时会关掉游戏里的背景音乐，过场、读图和副本中会压低音量。需要本机已安装 Microsoft Edge WebView2 运行时。迷你条要显示当前歌词，需要先在网页里打开歌词模式。

## 验证监控

- 内部名：VerificationMonitor
- 版本：0.1.3.0
- 作者：Mobeilan
- 命令：`/vmon`

统一读取已加载插件的验证到期时间，在服务器信息栏显示状态点，并在到期前提醒。只读取插件已经提供的状态。

## 自动Roll点与退本

- 内部名：AutoRollLeave
- 版本：1.0.2.0
- 作者：Mobeilan
- 命令：`/arl`、`/rollleave`

轻量级 FF14 副本掉落自动 Roll 点与自动退本插件。支持需求模式、贪婪模式、放弃模式和禁用Roll点模式（手动Roll）。副本结束后会在检测到所有掉落物都已 Roll 完并结算后自动退本；若有进行中的 Roll 点会忽略 30 秒超时，仅在没有箱子或一直无人开箱满 30 秒时兜底自动退本。支持顶部信息栏快捷切换模式、悬浮倒计时条以及随时一键取消本次退本。

## 自动刺鱼

- 内部名：AutoSpear
- 版本：1.0.3.0
- 作者：Mobeilan
- 命令：/autospear、/spear、/spear mini

独立全自动刺鱼插件（支持 Navex / vnavmesh，无依赖时自动降级为半自动刺鱼）。支持 2.0～7.0 刺鱼笔记一键补全、未解锁渔场一次性全刺解锁与指定鱼/灵砂挂机，内置 AutoHook 同款判定框与红绿参考线、高速鱼提前量补偿、鱼影前置与三大直觉鱼专攻策略、水下跨点自动上坐骑、迷你悬浮窗模式、换渔场安全清包与落地自动精选。小地图能看到方位时会直飞鱼影或刺鱼点；鱼影已触发且当前普通渔场没有其他未解锁鱼时会速刺离点，鱼影点里不再刺前置鱼。进游戏不会自动弹出主界面或迷你窗。
