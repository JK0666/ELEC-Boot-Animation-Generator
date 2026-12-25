# ELEC Boot Animation Generator

Create a boot animation from a local video or animated image in Kodi. Trim the clip, choose fit or center crop, and preview it before applying.

**[Download RC2 for Kodi](https://github.com/JK0666/ELEC-Boot-Animation-Generator/releases/tag/v1.1.0-rc2)** · Choose the `script.elec.bootanimation` ZIP under Assets. In Kodi, select **Add-ons → Install from zip file**. Open the add-on under Program add-ons. Installation alone leaves the boot screen unchanged.

| Platform | Output | Requirements |
| --- | --- | --- |
| LibreELEC Hades | 1080p or 4K at 24, 30 or 60 fps, 3–4 seconds | F1.3.2.9 x86_64, hades-picture, Python 3, libavcodec 63, libavutil 61, libswscale 10, one connected 32-bit Intel or AMD framebuffer at 1080p or 4K |
| CoreELEC | 1080p PNG sequence at 15 or 30 fps, up to 5 seconds | ARM or ARM64 with a compatible forbxy /flash/progress loader |

- Supply your own MP4, MOV, MKV, AVI, WebM, GIF or APNG. Codec support depends on FFmpeg. If missing, the add-on asks before downloading FFmpeg from GitHub with a gh-proxy.org fallback and SHA-256 verification.
- On Hades, choose the first or last frame for the static splash. The original is backed up under `/storage/backup/elec-bootanimation/original-backup`. CoreELEC uses `ce-original` under the same parent.
- **Back up your system first.** Applying or restoring may briefly enable writes to `/flash`. Keep power connected. Restore the original splash through the add-on before uninstalling.
- RC2 passed isolated tests. An earlier build booted on Intel. A full boot with this public ZIP remains unverified on Intel, AMD and CoreELEC.

## 简体中文

在 Kodi 中选择本地视频或动态图像，设置裁剪范围、时长与帧率，预览后再应用。支持英语、简体中文和繁体中文。请自行准备素材。

从上方下载页的 Assets 中选择插件 ZIP，在 Kodi 中通过“从 ZIP 文件安装”安装。安装后不会自动更改开机画面。

- LibreELEC Hades 可选择首帧或尾帧作为静态开机图，首次备份保留原图。CoreELEC 需要兼容的动画加载程序。具体版本和输出规格见上表。
- 请先备份系统。应用或还原时可能短暂写入 `/flash`，请勿断电。卸载前请先在插件内还原。
- 此版本已通过隔离测试，尚未在 Intel、AMD 或 CoreELEC 设备上完成公开版重启验证。

Independent add-on by **JK0666**. Special thanks to **forbxy**, author of the original CoreELEC Boot Animation Generator.
