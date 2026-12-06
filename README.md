# Reelio 用户 Wiki

这是一份独立的 GitHub Pages 网站。网页与下载文件均位于当前仓库，无需复制 Reelio 主项目或运行构建。

1. 在 GitHub 新建独立的公开仓库，例如 `reelio-user-wiki`。
2. 把本目录里的文件推到新仓库的 `main` 根目录，包括 `.nojekyll`。根目录应该直接看到 `index.html`、`style.css` 和 `downloads/`。
3. 打开新仓库 **Settings → Pages**。选择 **Deploy from a branch**，分支选择 **main**，目录选择 **/(root)**，然后保存。
4. 在 Pages 设置里打开 GitHub 提供的网址。站内都使用相对链接，可以在普通项目站点的子路径下访问。

本地预览可在本目录运行 `python3 -m http.server 8000`，再打开 `http://localhost:8000`。

GitHub Pages 只发布使用说明。下载的 Compose 配置应放到你自己的 NAS 或服务器运行。已经填写密码的 `.env` 留在服务器本地。
