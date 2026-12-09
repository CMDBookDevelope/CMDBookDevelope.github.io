# HTTP API、鉴权与限制

浏览器从 `/login` 登录并使用会话 Cookie。API 客户端在请求头中发送 `Authorization: Bearer <令牌>`。不要把令牌放进 URL、公开脚本或截图。在可信的本地服务上测试以下命令，先在当前 shell 安全设置 `PHI_TKC_SERVER_TOKEN`。

## 路由

| 方法和路径 | 用途 |
| --- | --- |
| `GET /` | 打开 WebUI，尚未登录的浏览器会跳转到 `/login`。 |
| `GET /render`（WebSocket） | 订阅任务状态。 |
| `GET /api/status` | 查询版本、服务实例和运行状态。 |
| `GET /api/capabilities` | 查询服务端按视频编码分组的编码器名称和可用采样数。此接口已集成于新源码；较早发布或不同构建可能尚未提供。不要据此假设某个尚未发布的安装包含此功能。 |
| `GET /api/jobs` | 查询任务列表。 |
| `POST /api/render` | 以 `multipart/form-data` 提交谱面包和渲染参数。成功受理返回 `202` 和任务 `id`。 |
| `GET /api/jobs/{id}` | 查询任务状态与进度。 |
| `GET /api/jobs/{id}/download` | 下载已完成的结果。 |
| `POST /api/jobs/{id}/cancel` | 取消任务。 |

仅支持能力查询的构建才提供 `/api/capabilities`。访问时需要鉴权。若接口不存在，先检查服务端版本。若能力探测暂不可用，请检查服务端日志和实际安装的编码组件。 [HTTP 路由和能力查询实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/server.rs)

## 从终端提交谱面包

```bash
base='http://127.0.0.1:6787'
curl -fsS -H "Authorization: Bearer ${PHI_TKC_SERVER_TOKEN:?}" "$base/api/status"
curl -fsS -H "Authorization: Bearer ${PHI_TKC_SERVER_TOKEN:?}" \
  -F 'file=@song.pez' -F 'resolution=1920x1080' -F 'fps=60' \
  "$base/api/render"
```

必需文件字段是 `file`，内容应是有效谱面 ZIP（例如 `.pez`）。可选文件字段包括 `respack`、`avatar`、`backgroundVideo`。分辨率与帧率可通过 `resolution`、`fps` 传入。客户端也可按服务端实现使用 `params` JSON 字段提交 `info` 和 `config`。

用返回的 `id` 请求单个任务。等 `status` 为 `done` 后下载。鉴权头对查询和下载同样适用。

```bash
id='用提交返回的 id 替换此值'
curl -fsS -H "Authorization: Bearer ${PHI_TKC_SERVER_TOKEN:?}" "$base/api/jobs/$id"
curl -fsS -H "Authorization: Bearer ${PHI_TKC_SERVER_TOKEN:?}" \
  "$base/api/jobs/$id/download" -o result.mp4
```

示例按默认 MP4 输出命名。提交任务时若选择了 MOV，保存时使用对应扩展名。

## 服务器限制

| 项目 | 限制 |
| --- | --- |
| 并发 | 同一服务一次渲染一个任务，最多接纳两个任务，上传、校验、排队和运行都计入这两个名额。忙时返回 `503`。 |
| 上传 | 单次请求总大小最多 256 MiB。其中谱面包最多 128 MiB、资源包最多 48 MiB、头像最多 8 MiB、背景视频最多 192 MiB；分项限额不能代替 256 MiB 总请求上限。 |
| 素材 | 仅接受独立的 MP4 / MOV 或 WebM / MKV 作为远程背景视频。播放列表和上传的自定义 GPU 着色器会被拒绝。 |
| 输出尺寸 | 最终宽和高都不超过 4096，像素数不超过 `4096 × 2160`。帧率范围为 `1–240 fps`，另有像素数乘帧率不超过 `4096 × 2160 × 120` 的限制。节奏底栏也计入最终画幅。 |
| 任务时长 | 服务端最多渲染 30 分钟或 120,000 帧，并限制单个输出文件与工作目录用量。 |
| 结果保留 | 成片最多保留 1 小时。12 条已结束任务的记录上限和 2 GiB 结果配额都可能使成片提前被清理。停止服务会清理本次临时文件。 |

遇到 `401` 先检查令牌，`413` 先检查请求和附件大小。`503` 出现在提交任务时通常表示服务忙或正在停止，稍后查询服务状态再试。离线播放或后续剪辑请先下载成片。 [服务端限制与任务实现](https://github.com/CMDBookDevelope/Phi-TKC/blob/main/src-tauri/src/server.rs)
