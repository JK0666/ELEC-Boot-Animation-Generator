# ELEC Boot Animation Generator

**[CE/LE ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0/script.elec.bootanimation-1.1.0.zip)** · **[RK3588 ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/rk-v1.1.0/script.elec.bootanimation.rk-1.1.0-RK3588-LE.zip)**

Choose one ZIP for your system. 在 Kodi 选择「从 ZIP 文件安装」，按设备选择其中一个安装包。

| Download 下载 | Platform 适用平台 | Scope 使用范围 |
|---|---|---|
| [CE/LE ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/v1.1.0/script.elec.bootanimation-1.1.0.zip) | CoreELEC ARM / ARM64 · LibreELEC Hades x86_64 | 1.1.0 · Static splash, then one animation on compatible CE devices. 静态过场后单次播放。 |
| [RK3588 ZIP](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/download/rk-v1.1.0/script.elec.bootanimation.rk-1.1.0-RK3588-LE.zip) | LibreELEC ARM64 · RK3588 / RK3588S | 1.1.0 · One-boot playback on R2011 only. 仅 R2011 可单次试播，其他机型仅检测。 |

## RK3588 / RK3588S · 1.1.0

Run diagnostics first. On a compatible R2011, select a local H.264 MP4, start with 1080p24 for 4 seconds, preview, then reopen the add-on to enable one boot. Installation alone does not start a test. Cancel and remove the test service before uninstalling.

内置离线 ARM64 FFmpeg。先运行兼容性检测。R2011 用户可选择本地 H.264 MP4，建议 1080p24、4 秒。预览后重新打开插件，选择下次开机试播。安装本身不会改变开机画面。卸载前请先取消并移除试播服务。

[RK3588 release notes](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/rk-v1.1.0)

## CE/LE · 1.1.0

[Release notes](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/v1.1.0) · [Kodi repository](https://jk0666.github.io/repository.jk0666/)

Choose a local H.264 MP4 with gentle motion, trim it, select a frame rate and preview. Reopen the add-on to apply. After upgrading an older CE animation, apply it again to update the splash. Restore the original before uninstalling. Keep power connected during changes.

- CoreELEC ARM/ARM64 · 1080p24 or 30, preferably 3–6 seconds. Select a still at 0.5 seconds, the first frame or the last. The AM6B-tested handoff uses one static image before systemd plays the animation once and holds the end until Kodi takes over. VSync and page flipping depend on hardware. Unsupported displays may retain the still. Use a shorter or simpler clip if the decoded cache exceeds 320 MiB.
- LibreELEC Hades x86_64 · Up to 4K30/60, preferably 4–6 seconds. Choose the first or last frame as the splash.

建议使用动作平缓的本地 H.264 MP4。选择片段、帧率并预览，重新打开插件后应用。旧版 CE 用户需重新应用一次才会更新过场图。操作期间请勿断电，卸载前先还原。

- CE 支持 1080p24/30，建议 3–6 秒。静态图可选第 0.5 秒、首帧或尾帧。AM6B 已验证静态过场接单次动画，保留尾帧至 Kodi 接管。硬件不兼容时可能只显示静态图。解码缓存超过 320 MiB 时请缩短或简化影片。
- LE Hades 支持最高 4K30/60，建议 4–6 秒，可选首帧或尾帧作为静态图。

Independent add-on by **JK0666**. Special thanks to **forbxy**, author of CoreELEC Boot Animation Generator.
