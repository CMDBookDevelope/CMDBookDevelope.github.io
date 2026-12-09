# 命令行示例

桌面程序带 `-i` 启动时会进入无头渲染，每次处理一个任务。示例以 `Phi-TKC` 已在 `PATH` 中为前提。如果你在便携目录里，可用 `./Phi-TKC`（Linux、macOS）或 `.\Phi-TKC.exe`（Windows PowerShell）。路径含空格时，请加引号。具体选项以当前构建为准。

```bash
Phi-TKC --help
Phi-TKC server --help
```

## 导出 1080p60 和结算画面

```bash
Phi-TKC -i "song.pez" -o "song-1080p.mp4" -r 1920x1080 -f 60 --result
```

`--result` 打开结算画面，默认结算时长为 3 秒。可用 `--ending` 设置时长，用 `--load` 启用加载动画。

## 简化 UI 或添加节奏时间线

```bash
Phi-TKC -i song.pez -o minimal.mp4 --dim 50 --ui score,combo
Phi-TKC -i song.pez -o rhythm.mp4 --rhythm-analysis --rhythm-notes tap,hold --rhythm-speed 1.2
```

`--ui` 仅显示列出的元素。可选项有 `score,combo,name,level,line,pb,pause`，也接受 `all` 和 `none`。`--hide-ui` 在 `--ui` 之后应用。`--rhythm-speed` 仅影响节奏底栏。要关闭缺少 BPM 列表时的音频估算，可传 `--rhythm-auto-bpm false`。

## 使用 CPU 编码和固定码率

```bash
Phi-TKC -i song.pez -o cpu.mp4 -e cpu --no-hw-accel --bitrate-control CBR -b 8000k
```

CPU 编码仍需能初始化图形渲染路径。若缺少编码器或素材，检查当前包的 FFmpeg、驱动以及程序目录。必要时使用 `--assets` 指向素材目录。

## 默认参数速查

| 选项 | 常用值或默认值 |
| --- | --- |
| `-i` / `--input` | 必填。传入谱面归档包。 |
| `-o` / `--output` | `output.mp4`，可指定绝对路径。 |
| `-r` / `--resolution` | `1920x1440`。 |
| `-f` / `--fps` | `30`。 |
| `-c` / `--crf` | `20`。`-b` / `--bitrate` 可覆盖这项。 |
| `--codec`、`--format` | `h264`、`mp4`。切换容器时也调整输出文件扩展名。 |
| `-e` / `--encoder` | `auto`。使用硬件编码前确认平台与驱动支持。 |
| `--target-audio`、`--audio-format` | `48000`、`flac`。 |

如需自动处理多份谱面，可由脚本逐份调用 CLI，为每份结果指定独立文件名，检查进程退出状态和日志。若要服务手机或浏览器，使用服务器子命令。 [远程渲染与 WebUI](#/remote) · [CLI 参数实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/render.rs)
