# 下载与安装

请从项目的 GitHub Releases 下载。下面以已发布的 **1.4.6** 为例列出附件。较新的版本可直接通过「最新发布」获取，附件齐全后再按系统和架构选择。 [最新发布](https://github.com/CMDBookDevelope/Phi-TKC/releases/latest) · [1.4.6 发布说明](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.6-1b78536)

## 选择发布附件

| 系统 | 下载哪种文件 | 怎样安装 |
| --- | --- | --- |
| Windows x64 | `*_x64-setup.exe`，或 `*_windows_x86_64.zip` / `.7z` | 安装版运行安装向导。便携版完整解压后启动 `Phi-TKC.exe`。 |
| Linux x64 | `*_amd64.deb`、`*_amd64.AppImage`，或 `*_linux_x86_64.tar.gz` | `.deb` 可交给支持的系统包管理器。AppImage 赋予执行权限后运行。便携包完整解压后启动程序。 |
| Apple Silicon Mac | `*_aarch64.dmg` | 打开镜像并将应用移到「应用程序」。若 Gatekeeper 拦截，确认文件来自官方发布页，再按系统提示处理。 |
| Android arm64-v8a | `Phi-TKC-android-arm64-*.apk` | 在设备上打开 APK，按系统提示允许相应来源安装。 |
| iOS / iPadOS | `Phi-TKC-*.ipa` | 发布的 IPA 未签名。使用自己的 Apple 团队和有效配置签名后安装。 |

GitHub 自动列出的 `Source code (zip)` 和 `Source code (tar.gz)` 用于源码构建。直接运行请选择 `Assets` 中对应系统的附件。

## 安装后打不开

- **Windows**：先确认安装了 WebView2 Runtime。便携版应保留整套目录，包含程序、DLL、素材及随包编码组件。部分编码路径可能还需要完整 FFmpeg。 [WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)
- **Linux AppImage**：确认文件有执行权限。遇到 FUSE 2 不可用时，可用 `--appimage-extract-and-run`，或改用 `.deb` / 便携包。 [1.4.6 发布说明](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.6-1b78536)
- **macOS**：确认芯片是 Apple Silicon。1.4.6 的 macOS 构建未签名，首次打开可能需要在「系统设置 → 隐私与安全性」确认。 [Apple 使用手册](https://support.apple.com/zh-cn/guide/mac-help/mh40616/mac)
- **Android**：1.4.6 的 APK 使用长期发行密钥。发布说明指出，从 1.3.8 起的官方版本可按签名规则覆盖更新。更早版本使用过临时密钥，遇到签名不匹配时要先备份数据，再卸载旧版并安装。 [1.4.6 发布说明](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.6-1b78536)

```bash
chmod +x Phi-TKC_1.4.6_amd64.AppImage
./Phi-TKC_1.4.6_amd64.AppImage --appimage-extract-and-run
```
