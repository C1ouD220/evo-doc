# Evo 使用文档

本仓库是 [Evo](https://github.com/Evo-Apex/Evo)（开源、轻量的战绩记录器 · for Apex Legends）的官方文档站点源码，基于 [VitePress](https://vitepress.dev/) 构建。

## 本地预览与构建

确保本机已安装 Node.js（建议 20+）：

```bash
# 安装依赖
npm install

# 本地开发预览（实时热更新）
npm run docs:dev

# 构建静态文件（输出到 docs/.vitepress/dist）
npm run docs:build

# 预览构建结果
npm run docs:preview
```

## 目录说明

- `docs/`：所有文档的 Markdown 源文件
- `docs/.vitepress/config.mts`：网站导航栏、侧边栏、搜索和基础配置
- `.github/workflows/deploy.yml`：推送到 `main` 分支后自动构建并部署到 GitHub Pages
