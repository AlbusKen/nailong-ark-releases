# 奶龙方舟（Nailong Ark）官方分发仓库

> 本仓库仅用于发布**奶龙方舟大众分发版**独立桌面程序及最小增量更新包，不包含源码。

## 快速下载（大陆网络优化镜像优先）

- **最新完整绿色版（Windows x64，解压即用）**：
  - [大陆高速镜像 1（推荐）](https://ghfast.top/https://github.com/AlbusKen/nailong-ark-releases/releases/latest/download/nailong-ark-public-win32-x64-v1.0.0.zip)
  - [大陆高速镜像 2](https://gh-proxy.com/https://github.com/AlbusKen/nailong-ark-releases/releases/latest/download/nailong-ark-public-win32-x64-v1.0.0.zip)
  - [GitHub Releases 原链](https://github.com/AlbusKen/nailong-ark-releases/releases/latest)

## 自动检测与一键最小更新

- 应用右上角默认显示当前版本号（如 `v1.0.0`），启动后及后台每 30 分钟自动通过大陆优化镜像静默检查新版本。
- 发现新版本后按钮自动变为 **「需要更新 vX.Y.Z」**，点击即可自动下载仅数 MB 的最小增量包、校验 SHA-256 并自动重启完成升级，**100% 保留你的设置、历史对话与自定义插件**。

## 开放插件与本地端口

- **自定义插件目录**：将插件放入 `<安装目录>/data/plugins/` 即可自动加载（支持前端侧边栏面板、生命周期 Hook、工具与 MCP）。
- **开放本地端口**：默认 `http://127.0.0.1:4242`（WebSocket: `ws://127.0.0.1:4242/ws`，可通过环境变量 `NAILONG_PORT` 自定义）：
  - `GET /api/health`：查看运行状态、版本与插件目录
  - `GET /api/plugins`：查询已加载插件列表
  - `POST /api/plugins/reload`：热重载插件目录

## 隐私与存储边界

- API 密钥、渠道配置、历史对话、浏览器登录态与文件回溯均独立保存在 `C:\Users\<用户名>\.nailong-ark\`；
- 缓存与开放插件位于 `<安装目录>\data\`，升级或迁移安装目录零隐私泄漏。