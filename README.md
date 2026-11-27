# nous3508-apps

Nous 的工具站，独立于主站部署，挂在 `https://nous3508.github.io/nous3508-apps/`。

## 内容

| 路径 | 说明 |
|---|---|
| `/` | 入口页 |
| `/chat/` | AI 对话（多模型，API Key 存在浏览器本地） |
| `/account/` | 账号与设置 |

## 部署

纯静态站点，由 GitHub Actions 发布到 Pages：

1. 仓库 **Settings → Pages**，Source 选 **GitHub Actions**
2. 推送到 `main` 即自动构建发布（`.github/workflows/deploy.yml`）

## 注意

页面里的资源路径是 `/nous3508-apps/...` 前缀。**如果重命名仓库，需要全局替换这个前缀**，否则样式与脚本会 404。

主站：<https://nous3508.github.io/>