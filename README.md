

# Grideaweb

Gridea 官方网站，一个优雅的静态博客客户端展示页面。

## 介绍

Grideaweb 是 [Gridea](https://gridea.dev/) 的官方门户网站，展示 Gridea 客户端的特色功能、可选主题模板以及详细的使用文档。网站采用现代化设计，支持亮色/深色主题切换，提供流畅的视觉体验和交互效果。

## 功能特点

- **响应式设计**：完美适配桌面端和移动端设备
- **双主题模式**：支持亮色和深色主题一键切换
- **主题展示**：提供多种精美主题模板预览，包括 Magazine、Terminal、Ink、Retro、Masonry、Sidebar、Pastel 等
- **功能展示**：通过动画效果展示 Gridea 的核心功能特性
- **文档中心**：提供完整的使用文档、部署指南、常见问题解答
- **流畅动画**：页面过渡、悬停效果、浮动形状等增强用户体验

## 项目结构

```
grideaweb/
├── index.html          # 首页
├── themes.html         # 主题展示页
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── main.js         # 交互脚本
├── assets/
│   ├── icons/          # 图标资源
│   └── images/         # 主题预览图片
└── docs/               # 文档页面
    ├── index.html      # 文档首页
    ├── articles.html   # 文章管理
    ├── backup.html     # 备份恢复
    ├── deploy.html     # 部署指南
    ├── faq.html        # 常见问题
    ├── logs.html       # 更新日志
    ├── preview.html    # 预览功能
    └── themes.html     # 主题使用
```

## 技术栈

- **HTML5** - 语义化标记语言
- **CSS3** - 现代化样式，包括 CSS 变量、动画、过渡效果
- **JavaScript** - 原生 JS 实现主题切换、滚动效果等交互

## 使用说明

### 本地预览

1. 克隆仓库到本地
2. 直接在浏览器中打开 `index.html` 文件即可预览

### 部署

本项目为纯静态网站，可直接部署到任何静态托管服务：

- Gitee Pages / GitHub Pages
- Vercel / Netlify
- Nginx / Apache 服务器

## 贡献

欢迎为本项目贡献力量：

1. Fork 本仓库
2. 创建新分支 (`git checkout -b feat/xxx`)
3. 提交更改 (`git commit -m 'feat: xxx'`)
4. 推送到分支 (`git push origin feat/xxx`)
5. 创建 Pull Request

## 许可

本项目采用 MIT 许可证开源。

## 相关链接

- [Gridea 官网](https://gridea.dev/)
- [Gridea GitHub](https://github.com/getgridea/gridea)
- [Gridea 主题商店](https://gridea.dev/themes)
