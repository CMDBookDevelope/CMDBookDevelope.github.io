# 平台与功能

| 平台 | 发布包架构 | 常用功能 |
| --- | --- | --- |
| Windows | x86_64 / x64 | 桌面界面、RPE 目录绑定、本地批量、CLI、HTTP 渲染服务器。GUI 需要 WebView2 Runtime。 |
| Linux | x86_64 / amd64 | 桌面界面、本地批量、CLI、HTTP 渲染服务器。无图形会话时也可运行受支持的无头渲染路径。 |
| macOS | Apple Silicon / arm64 | 桌面界面、本地批量、CLI、HTTP 渲染服务器。发布说明列出 macOS 11 或更新版本。 |
| Android | arm64-v8a | 原生预览与受支持的本机渲染、连接远程渲染器、分享成片与诊断日志。 |
| iOS / iPadOS | arm64 | 原生预览与受支持的本机渲染、连接远程渲染器、保存或分享成片与诊断日志。IPA 需自行签名。 |

桌面界面和 iPad 宽屏可显示渲染设置工作台，使用分类转轮切换选项。缩窄桌面窗口或进入 iPad 窄分屏后，界面会切换到紧凑布局。RPE 目录绑定和批量渲染入口仅在桌面 App 中提供。移动设备通常作为本地渲染客户端或远程客户端，也可直接用浏览器访问另一台电脑的 WebUI。 [应用导航源码](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src/App.vue) · [工作台源码](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src/RenderView.vue)

## 选择编码器

可用的编码器、分辨率、帧率、HDR 和 Alpha 组合由平台、显卡、驱动以及随包附带或系统提供的编码组件决定。远程渲染时应查看执行任务的服务器具备哪些能力。能运行 App、能预览谱面、能用某个编码器导出视频是三个需要分别确认的条件。

如果设备列表里没有想用的硬件编码器，可先尝试当前构建提供的 H.264 或 CPU 编码，再检查驱动和编码组件。CPU 编码切换的是视频编码路径，图形渲染仍有平台要求。 [桌面发布说明](https://github.com/CMDBookDevelope/Phi-TKC/releases/tag/v1.4.6-1b78536)
