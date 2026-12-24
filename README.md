<p align="center">
  <img src="docs/previews/wotv.png" width="88" alt="悠视界 图标">
</p>

# 悠视界 · WoTV

> [!IMPORTANT]
> **强烈建议所有 1.1.x 用户尽快更新至 1.2.x 版本。**
>
> [前往下载最新版本](https://github.com/wuzhenghua-xijiang/wotv-releases/releases/latest)

悠视界 是一款基于 Flutter 的跨平台影视客户端，支持 Android 手机和平板、Android TV、iPhone / iPad、macOS 和 Windows。提供跨源搜索、剧集选择、收藏与播放记录、夸克网盘播放，并针对触控、键鼠和电视遥控器适配界面。

本仓库提供悠视界的安装包、应用更新清单、TVBox 接口和界面截图。

欢迎通过 Telegram 交流使用体验、反馈问题和获取更新信息。[@wotvlastest](https://t.me/wotvlastest)

本质是为了解决tvbox的桌面UI难看且不支持多端的问题才进行的ai生成.

## 版权保护

悠视界尊重著作权及其他合法权益。内置内容源参考 GitHub 等公开渠道中第三方分享的配置和接口，相关出处记录在应用的来源配置中。权利人或授权代理人可通过 [版权投诉 Issue](https://github.com/wuzhenghua-xijiang/wotv-releases/issues/new?template=copyright-takedown.yml) 或邮件 2483821509@qq.com 反馈作品、来源配置或链接的权利问题，我们会尽快核实并依法处理。敏感身份和权利证明材料请通过邮件提交，并注明 Issue 编号。

详细流程见 [版权保护与权利投诉处理](COPYRIGHT.md)，经核实的应用内下架记录见 [known.json](known.json)。

## 下载

| 系统 | 安装包 | 下载入口 |
| --- | --- | --- |
| Android 手机 / 平板 / Android TV | 通用 APK | [最新版本](https://github.com/wuzhenghua-xijiang/wotv-releases/releases/latest) |
| macOS | 通用架构 DMG | [最新版本](https://github.com/wuzhenghua-xijiang/wotv-releases/releases/latest) |
| iOS / iPadOS | IPA | [历史版本](https://github.com/wuzhenghua-xijiang/wotv-releases/releases) |
| Windows | x64 ZIP | [历史版本](https://github.com/wuzhenghua-xijiang/wotv-releases/releases) |

当前最新发布提供 Android 和 macOS 安装包。iOS / iPadOS、Windows 请在历史版本中查找对应附件；iOS 安装范围由该版本的签名决定。

## TVBox 接口

本接口开放给其它 TVBox 类应用导入使用。客户端需支持 `type=3` JavaScript 爬虫和站点独立 JAR。

在应用的「设置 → 配置地址 / 接口地址」中粘贴下面的地址并保存。

### 加速导入地址

```text
https://gh-proxy.com/https://raw.githubusercontent.com/wuzhenghua-xijiang/wotv-releases/main/fish-wotv.json?v=cf8dd2517dc2d528
```

### GitHub 直连地址

```text
https://raw.githubusercontent.com/wuzhenghua-xijiang/wotv-releases/main/fish-wotv.json?v=cf8dd2517dc2d528
```

当前配置包含 33 个站点，配套的 `wotv-source.js` 与 `wotv-api.jar` 由 v1.2.15 Release 提供，客户端会按配置中的地址加载。可查看[接口配置](fish-wotv.json?v=cf8dd2517dc2d528)、[固定版本接口](https://gh-proxy.com/https://github.com/wuzhenghua-xijiang/wotv-releases/releases/download/v1.2.15/fish-wotv.json?v=cf8dd2517dc2d528)及[配套附件](https://github.com/wuzhenghua-xijiang/wotv-releases/releases/tag/v1.2.15)。

## 界面截图

更新于 2026-11-30，展示 Android 真机与 macOS 后台运行时的实际界面，包含在线搜索、影片详情、全屏播放、收藏与观看记录、设置。Android 为 v1.1.87，macOS 为当前源码 v1.1.91。点击图片可查看原图，采集方式见[图片说明](docs/previews/README.md)。

<details open>
<summary><strong>Android</strong></summary>

| 首页 | 搜索 |
| --- | --- |
| [<img src="docs/previews/2026-11-30/android-home.jpg" width="300" alt="Android 真机首页，每日推荐、最近观看与热门片单">](docs/previews/2026-11-30/android-home.jpg) | [<img src="docs/previews/2026-11-30/android-search.jpg" width="300" alt="Android 真机跨源搜索结果">](docs/previews/2026-11-30/android-search.jpg) |

| 我的 | 设置 |
| --- | --- |
| [<img src="docs/previews/2026-11-30/android-account.png" width="300" alt="Android 真机我的页面，夸克账号、收藏与观看记录">](docs/previews/2026-11-30/android-account.png) | [<img src="docs/previews/2026-11-30/android-settings.png" width="300" alt="Android 真机设置页面，外观、首页频道、播放偏好与内容源">](docs/previews/2026-11-30/android-settings.png) |

### 全屏播放

[<img src="docs/previews/2026-11-30/android-player.png" width="960" alt="Android 真机横屏全屏播放，实际视频解码画面">](docs/previews/2026-11-30/android-player.png)

</details>

<details open>
<summary><strong>macOS</strong></summary>

### 首页

[<img src="docs/previews/2026-11-30/macos-home.png" width="960" alt="macOS 实际运行首页，侧栏分类、每日推荐与影片列表">](docs/previews/2026-11-30/macos-home.png)

### 搜索

[<img src="docs/previews/2026-11-30/macos-search.png" width="960" alt="macOS 实际在线搜索，侧边面板汇总多个来源的影片结果">](docs/previews/2026-11-30/macos-search.png)

### 详情

[<img src="docs/previews/2026-11-30/macos-detail.png" width="960" alt="macOS 实际影片详情，海报背景、立即播放与选集列表">](docs/previews/2026-11-30/macos-detail.png)

</details>

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=wuzhenghua-xijiang/wotv-releases&type=Date)](https://www.star-history.com/#wuzhenghua-xijiang/wotv-releases&Date)
