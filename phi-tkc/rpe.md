# RPE 谱面

可以通过导入归档包渲染 RPE 谱面，也可以在桌面 App 绑定 RPE 的本地资源目录。移动 App 可尝试直接导入已有谱面包。

## 绑定 RPE 目录

1. 打开桌面 App 的「RPE」页面，选择「绑定 RPE」。
2. 选中同时包含 `PhiEdit.exe` 和 `Resources` 的 RPE 根目录。应用会检查这两个项目是否存在。
3. 在列表里找到所需谱面，点选后进入渲染流程。要改用另一个 RPE 安装目录，可先「解绑 RPE」，再选择新目录。

如果列表为空，先检查根目录的 `Chartlist.txt` 是否完整。仅在没有 `Chartlist.txt` 时，应用才会尝试扫描 `Resources` 中以数字命名的文件夹，并读取其中的 `info.txt`。检查谱面目录、文件名和索引是否一致。如果手里只有发布用谱面包，直接去「渲染」导入更方便。 [目录读取实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/lib.rs)

## 噪域、着色器和小数分组

- **噪域**使用 `blockAreaList` 数据。可根据成片需要切换游戏 UI 和噪域的叠放顺序。
- **着色器**要看谱面效果以及当前平台和构建支持的渲染路径。可通过本地演示确认效果。远程服务会拒绝用户上传的自定义 GPU 着色器，含这类素材的谱面可先尝试受支持的本地路径。
- **小数 `linkgroup`** 的支持已在 1.4.7 源码提交中加入。使用 1.4.6 等较早版本遇到相关解析失败时，保留原谱面，检查更新发布或使用包含修复的构建。发布区的附件以实际公布为准。 [小数分组修复](https://github.com/CMDBookDevelope/Phi-TKC/commit/3a923683) · [最新发布](https://github.com/CMDBookDevelope/Phi-TKC/releases/latest)
