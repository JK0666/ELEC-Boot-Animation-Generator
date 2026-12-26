# ELEC Boot Animation Generator

**[CE/LE ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip)** · **[RK3588 ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/rk-v1.1.0/script.elec.bootanimation.rk-1.1.0-RK3588-LE.zip)**

Choose one ZIP for your system. 在 Kodi 选择「从 ZIP 文件安装」，按设备选择其中一个安装包。

| Download 下载 | Platform 适用平台 | Scope 使用范围 |
|---|---|---|
| [CE/LE ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip) | CoreELEC ARM / ARM64 · LibreELEC Hades x86_64 | RC7 · Manual download only. CE may restart the animation. 手动下载，CE 可能重复起播。 |
| [RK3588 ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/rk-v1.1.0/script.elec.bootanimation.rk-1.1.0-RK3588-LE.zip) | LibreELEC ARM64 · RK3588 / RK3588S | 1.1.0 · One-boot playback on R2011 only. 仅 R2011 可单次试播，其他机型仅检测。 |

## RK3588 / RK3588S · 1.1.0

Run diagnostics first. On a compatible R2011, select a local H.264 MP4, start with 1080p24 for 4 seconds, preview, then reopen the add-on to enable one boot. Installation alone does not start a test. Cancel and remove the test service before uninstalling.

内置离线 ARM64 FFmpeg。先运行兼容性检测。R2011 用户可选择本地 H.264 MP4，建议 1080p24、4 秒。预览后重新打开插件，选择下次开机试播。安装本身不会改变开机画面。卸载前请先取消并移除试播服务。

[RK3588 release notes](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/rk-v1.1.0)

## CE/LE · 1.1.0 RC7

Turn a local video, GIF or APNG into a Kodi boot animation. Trim, fit or crop the clip, then preview it before applying.

**[Download RC7 for Kodi](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip)** · [Release notes](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/v1.1.0-rc7)

### What’s new in RC7

- Follow Kodi’s language automatically or choose English, Traditional Chinese or Simplified Chinese.
- Choose a frame rate and adjust the clip to 3–8 seconds. Boot logs are optional and off by default.
- On compatible CoreELEC devices, play once and hold the last frame. The player tries VSync and double buffering, falls back to timed or single-buffer playback when needed, and keeps native playback on unsupported layouts. Native playback may loop. Kodi can take over early.

| Platform | Output | Recommended clip |
| --- | --- | --- |
| CoreELEC ARM / ARM64 with a compatible `/flash/progress` loader | 1080p24 or 30 | 3–6 s plus a 1 s still tail. Try 24 fps on older devices. |
| LibreELEC Hades x86_64 with `hades-picture` | 1080p or 4K at 30 or 60 fps | 4–6 s. Choose the first or last frame for the static splash. |

### Quick start

1. In Kodi, open **Add-ons → Install from zip file** and select the downloaded ZIP.
2. Open **Program add-ons → ELEC Boot Animation Generator**. Choose a local clip, preferably an H.264 MP4 with gentle motion.
3. Set the duration and frame rate, preview, then reopen the add-on and apply. Installation alone leaves the boot screen unchanged.

Back up first. Keep power connected while applying or restoring. Restore the original splash before uninstalling. RC7 is a prerelease. Full boot and on-screen language switching still need hardware verification.

### CE/LE 使用说明

[下载 RC7 插件](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip)

- 默认跟随 Kodi 语言，也可手动选择繁体中文、简体中文或英文。
- 支持 3–8 秒自动变速、帧率选择及可选启动日志。
- CE 支持 1080p24／30，建议 3–6 秒，另加 1 秒尾帧。旧机建议 24 fps。兼容设备支持单次播放并停留在尾帧。垂直同步或翻页不可用时自动降级，原生播放可能循环。
- Hades 支持 1080p 或 4K 30／60 fps，建议 4–6 秒，可选首帧或尾帧作为静态图。

在 Kodi 中选择「从 ZIP 文件安装」，打开插件，选择本地视频 → 设置时长及帧率 → 预览 → 重新打开插件并应用。建议使用画面变化平缓的 H.264 MP4。

请先备份，应用或还原时请勿断电，卸载前请还原原始画面。此预发布版仍待实机开机及语言切换验证。

Independent add-on by **JK0666**. Special thanks to **forbxy**, author of CoreELEC Boot Animation Generator.
