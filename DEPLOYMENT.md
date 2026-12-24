# 部署说明

游戏入口为 `index.html`，六个资源分块位于 `assets/`。

公开访问地址：https://ysyansi.github.io/the-team-principal-2026/

本仓库使用纯静态文件，不需要 Jekyll 或 Node.js 构建。发布源可使用 `main` 分支根目录；如使用 GitHub Actions 发布，需要为 GitHub 连接补充 `workflow` 写权限后提交 `.github/workflows/pages.yml`。
