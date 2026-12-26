# 部署方式（按原作者 bilawalsidhu/gods-eye-view）

## 原作者怎么联网
- 不是纯静态站。`npm run dev` 启动 Vite 服务（默认 http://localhost:4173），`vite.config.js` 的 `configureServer/configurePreviewServer` 挂载 `server/providers/local.js` + `live.js`，在同一进程提供全部 `/api/*`。
- Docker：仓库 `Dockerfile` 两阶段构建后 `npm run preview -- --host 0.0.0.0 --port 4173`，即常驻 Node 进程同时 serve 前端与后端；`compose.yaml` 映射 4173。
- 密钥只进服务端 `.env`（见 `.env.example`：AISSTREAM_API_KEY、OPENSKY_CLIENT_ID/SECRET、ADSBEXCHANGE_API_KEY、NASA_FIRMS_MAP_KEY、TOMTOM_API_KEY、MAPILLARY_ACCESS_TOKEN、OPENAI_API_KEY 等），或页面 POWER UP 面板（仅本机保存）。浏览器不直连带密钥上游。
- 服务端做长连接与缓存：AIS WebSocket 常驻缓存船舶、CelesTrak TLE 磁盘缓存、OpenSky 额度治理、Overpass/GTFS 等聚合变换。免密钥源也经服务端代理以避 CORS/限流。

## 本 fork 之前差异（已修正方向）
- 之前只把 `npm run build` 的 `dist` 部署到 Cloudflare Pages（纯静态），没有常驻 Node，`/api/*` 返回 SPA 首页 HTML，卫星/航班/船舶/AI 全部报错；Pages 环境变量里填密钥也不会生效，因为没有后端代码读它。
- 已补 `functions/api/[[path]].js` 作为 Pages 上的临时代理（免密钥源转发、AIS/AI 读 Pages 密钥），但它无法完全等价原作者：无常驻 AIS 缓存、无磁盘 TLE 缓存、CelesTrak/OpenSky 对 Cloudflare 出口返回 522 时只能兜底。

## 正确部署（二选一）
1. 常驻 Node/Docker（推荐，与原作者一致）：用仓库 Dockerfile 部署到 VPS/Render/Railway/Fly 等，环境变量按 `.env.example` 填，端口 4173；AI 对话把 OPENAI_API_KEY 填用户 xu-ai-api 密钥、OPENAI_BASE_URL 指向 https://xuapi.de5.net/v1（若服务端支持该变量，否则用 Pages 代理的 XU_AI_API_KEY）。
2. 继续 Cloudflare Pages：保留 functions 代理，在 Pages 设置→变量和密钥（生产）添加 AISSTREAM_API_KEY 与 XU_AI_API_KEY 后重新部署；接受卫星/航班上游对 CF 出口限流的限制。

## 清理原则
无数据/无密钥的图层入口不保留：transit/rail/news 等无上游配置的代理路由应删除；需密钥图层在密钥未填时显示未配置，不伪造数据。
