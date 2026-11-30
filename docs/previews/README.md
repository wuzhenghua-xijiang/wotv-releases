# 界面截图

更新于 2026-11-30。本批图片采集自 Android 真机和 macOS 后台运行的原生应用窗口，保留采集时实际显示的内容、账号状态、搜索结果与影片信息。

## 2026-11-30

Android 使用 Redmi 设备（型号 `24094RAD4C`）上的现有安装版 v1.1.87+463。首页与搜索页从 scrcpy MCP 的现有视频流保存，分辨率为 576 × 1280。我的、设置和全屏播放器通过 MCP 保存系统原始截图，竖屏为 1080 × 2400，横屏为 2400 × 1080。全屏播放图包含实际解码的视频画面。

macOS 使用当前源码 v1.1.91+471，源码提交为 `4999746bb895b6bf6420a12f77fd56a11e3fb7e3`。通过项目后台验证入口运行真实应用，使用现有配置与在线数据。导航通过生产组件回调完成，ScreenCaptureKit 按窗口采集原生画面，窗口始终保持未聚焦。截图分辨率为 1440 × 900。

| 文件 | 页面 | 尺寸 |
| --- | --- | --- |
| `2026-11-30/android-home.jpg` | Android 首页 | 576 × 1280 |
| `2026-11-30/android-search.jpg` | Android 搜索结果 | 576 × 1280 |
| `2026-11-30/android-account.png` | Android 我的 | 1080 × 2400 |
| `2026-11-30/android-settings.png` | Android 设置 | 1080 × 2400 |
| `2026-11-30/android-player.png` | Android 横屏全屏播放 | 2400 × 1080 |
| `2026-11-30/macos-home.png` | macOS 首页 | 1440 × 900 |
| `2026-11-30/macos-search.png` | macOS 搜索 | 1440 × 900 |
| `2026-11-30/macos-detail.png` | macOS 详情 | 1440 × 900 |

JPEG 保留 scrcpy 视频流编码，PNG 保留原始像素。图片尺寸、文件大小和 SHA-256 见 [2026-11-30/manifest.json](2026-11-30/manifest.json)。

## 历史预览 · v1.1.32

2026-11-05 的旧预览保留在当前目录，来源记录见 [manifest.json](manifest.json)。该批图片使用本地示例内容渲染。

手机、桌面和 TV 深浅色截图由沃TV v1.1.32 源码生成，源码提交为 `70678d3a7c7acdd903bf6a5bfbb16fb7db67b7f5`。截图用于展示对应平台的实际组件布局，不代表系统桌面或原生播放器的实机截图。影片、账号和播放记录为示例数据。

| 文件 | 页面 | 尺寸 |
| --- | --- | --- |
| `android-{home,search,detail,player,live,account}.png` | Android 手机：首页、搜索、详情、播放、直播、我的 | 390 × 844 |
| `desktop-{light,dark}-home.png` | 桌面版：浅色、深色首页 | 1440 × 900 |
| `android-tv-{light,dark}-home.png` | TV 版：浅色、深色首页，包含遥控器焦点 | 1280 × 720 |

Android 使用 `test/mobile_cinema_test.dart` 的原生组件截图入口，限定 `phone cinema pages retain media actions and fit the viewport` 场景，开启 `CAPTURE_MOBILE_CINEMA`。

桌面和 TV 使用 `test/ui_redesign_test.dart` 的平台配置、本地素材缓存和示例控制器，在独立截图入口中挂载生产 `AppShell`，选择「为你精选」栏目，并在 TV 上显示遥控器焦点。

图片均采用无损 PNG 压缩，输出像素与 Flutter 原图一致；来源、尺寸和文件 SHA-256 见 [manifest.json](manifest.json)。`wotv.png` 为现有应用图标，与当前源码一致。
