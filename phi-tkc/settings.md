# 配置与日志

## 桌面设置与预设

在「设置」可管理输出路径、语言、诊断日志和渲染服务器。要复用渲染参数，请在渲染页保存预设。支持 YAML 存储的桌面版本使用 `config.yml` 保存应用设置，使用 `presets.yml` 保存渲染预设。备份或检查文件前，先退出应用。

| 平台 | 配置目录 | 桌面诊断日志 `Phi-TKC.log` 所在目录 |
| --- | --- | --- |
| Windows | `Phi-TKC.exe` 所在目录 | `Phi-TKC.exe` 所在目录 |
| Linux | `${XDG_CONFIG_HOME}/com.cnmdbook.phi.tkc`，默认 `~/.config/com.cnmdbook.phi.tkc` | `${XDG_STATE_HOME}/com.cnmdbook.phi.tkc`，默认 `~/.local/state/com.cnmdbook.phi.tkc` |
| macOS | `~/Library/Application Support/com.cnmdbook.phi.tkc` | `~/Library/Logs/com.cnmdbook.phi.tkc` |

上表中的 XDG 变量仅在使用绝对路径时生效。Windows 写入失败时，请检查程序目录是否对当前用户可写。旧版本可能使用其他存储格式，以实际文件为准。 [桌面存储实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/desktop_storage.rs)

## 收集诊断信息

- **桌面 App**可在「设置」打开「写入诊断日志」。平时默认关闭，关闭后会保留已有日志，崩溃诊断仍会尽量写入本机。任务中若显示「保存日志」，可同时导出该任务的详细信息。
- **移动 App**可在「设置」打开「收集诊断日志」，或使用「分享日志」。应用如果在下次打开时提示上次崩溃，可点「导出日志」获取最近那一次崩溃的诊断信息。基础崩溃诊断保存在本机，由用户选择是否分享。
- **CLI 和独立服务器**主要在终端记录消息。可在终端复现并保存相关输出。服务启动日志可能包含自动生成的访问令牌，分享前请删除该行或遮盖令牌。

设置页的常规日志大小上限默认 `2048 KB`，可设置为 `64–8192 KB`。提交反馈前应检查日志是否包含本机路径、账户信息或其他敏感内容。 [日志大小实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/log_limit.rs)
