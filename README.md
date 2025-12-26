# API-Call

说明：视频解析下载 API 调用

本仓库提供用于解析视频并下载的视频解析下载 API。以下为简要说明和示例用法，便于快速集成。

主要端点（示例）：
- POST /api/parse
  - 描述：解析视频链接，返回可下载的媒体信息（格式、清晰度、下载地址等）。
  - 请求参数（JSON）：
    - url: 要解析的视频链接（必填）
    - options: 解析选项（可选）
  - 返回示例（JSON）：
    {
      "title": "示例视频",
      "streams": [
        {"quality": "720p", "type": "mp4", "url": "https://..."},
        {"quality": "480p", "type": "mp4", "url": "https://..."}
      ]
    }

- GET /api/download?url={stream_url}
  - 描述：重定向或代理下载解析出的流地址，便于客户端直接下载。
  - 参数：
    - url: 流地址（必填，通常来自 /api/parse 的返回）

示例：

使用 curl 调用解析接口：

curl -X POST "https://your-domain.com/api/parse" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com/video/12345"}'

解析后使用返回的流地址下载：

curl -L "https://your-domain.com/api/download?url=https://stream.example.com/video.mp4" -o video.mp4

注意事项：
- 请遵守目标站点的使用条款和版权法律，仅在合法且被授权的情况下使用该服务。
- 如果接口需要鉴权，请在请求中加入相应的授权头（如 API-Key 或 Bearer Token）。

如果你希望我把这些说明写入其它文件（例如 docs/VIDEO_API.md）或需要更详细的示例（Node/Python/Go），请告诉我。
