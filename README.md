# ELEC Boot Animation Generator

Turn a local video, GIF or APNG into a Kodi boot animation. Trim, fit or crop the clip, then preview it before applying.

**[Download RC7 for Kodi](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip)** · [Release notes](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/v1.1.0-rc7)

## What’s new in RC7

- Follow Kodi’s language automatically or choose English, Traditional Chinese or Simplified Chinese.
- Choose a frame rate and adjust the clip to 3–8 seconds. Boot logs are optional and off by default.
- On compatible CoreELEC devices, play once and hold the last frame. The player tries VSync and double buffering, falls back to timed or single-buffer playback when needed, and keeps native playback on unsupported layouts. Native playback may loop. Kodi can take over early.

| Platform | Output | Recommended clip |
| --- | --- | --- |
| CoreELEC ARM / ARM64 with a compatible `/flash/progress` loader | 1080p24 or 30 | 3–6 s plus a 1 s still tail. Try 24 fps on older devices. |
| LibreELEC Hades x86_64 with `hades-picture` | 1080p or 4K at 30 or 60 fps | 4–6 s. Choose the first or last frame for the static splash. |

## Quick start

1. In Kodi, open **Add-ons → Install from zip file** and select the downloaded ZIP.
2. Open **Program add-ons → ELEC Boot Animation Generator**. Choose a local clip, preferably an H.264 MP4 with gentle motion.
3. Set the duration and frame rate, preview, then reopen the add-on and apply. Installation alone leaves the boot screen unchanged.

Back up first. Keep power connected while applying or restoring. Restore the original splash before uninstalling. RC7 is a prerelease. Full boot and on-screen language switching still need hardware verification.

## 简体中文

[下载 RC7 插件](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0-rc7/script.elec.bootanimation-1.1.0.rc7.zip)

- 默认跟随 Kodi 语言，也可手动选择繁体中文、简体中文或英文。
- 支持 3–8 秒自动变速、帧率选择及可选启动日志。
- CE 支持 1080p24／30，建议 3–6 秒，另加 1 秒尾帧。旧机建议 24 fps。兼容设备支持单次播放并停留在尾帧。垂直同步或翻页不可用时自动降级，原生播放可能循环。
- Hades 支持 1080p 或 4K 30／60 fps，建议 4–6 秒，可选首帧或尾帧作为静态图。

在 Kodi 中选择「从 ZIP 文件安装」，打开插件，选择本地视频 → 设置时长及帧率 → 预览 → 重新打开插件并应用。建议使用画面变化平缓的 H.264 MP4。

请先备份，应用或还原时请勿断电，卸载前请还原原始画面。此预发布版仍待实机开机及语言切换验证。

Independent add-on by **JK0666**. Special thanks to **forbxy**, author of CoreELEC Boot Animation Generator.
