# 陈多伟的个人博客 · Duowei Chen Blog

[![Deploy Hugo site to Pages](https://github.com/chenduowei/chenduowei.github.io/actions/workflows/hugo.yml/badge.svg)](https://github.com/chenduowei/chenduowei.github.io/actions/workflows/hugo.yml)

基于 **Hugo** + **GitHub Actions** + **GitHub Pages** 的个人博客，记录生活、思考、投标工作和 AI 实践。写于 2021 年，2025 年底重新拾起，至今 38 篇文章。

在线访问 👉 [https://chenduowei.github.io/](https://chenduowei.github.io/)

---

## ✨ 这个博客是什么

一个单仓库、云端自动部署的极简博客：本地只写 Markdown，推送后 GitHub Actions 自动编译、上线，不用在本地生成静态文件。

- **快**：Hugo 静态生成，首页 27KB 左右，打开半秒上下
- **好看**：LoveIt 主题 + iOS 风格自定义（圆角卡片、磨砂顶栏、系统蓝、深浅色切换），干净、响应式
- **好用**：全文搜索（Pagefind，中文可用）、代码高亮、归档与标签、文章页阅读进度条、评论区（Utterances）
- **可控**：内容全是 Markdown，图片已压缩（15MB → 5.7MB），数据在自己手里，适合长期写

---

## 🛠 技术栈

- **Hugo 0.168 extended**：必须用 extended 版，主题要编译 SCSS；0.123 等旧版构建会失败（模板用了 0.168 才有的写法）
- **LoveIt 0.2.10**：主题 vendored 在 `themes/`（非 submodule），项目覆盖在 `layouts/`，全部 UI 自定义收敛在 `assets/css/_custom.scss`，删该文件即回滚到主题默认样式
- **Pagefind 1.6.0**：构建时生成搜索索引（已替代旧 Lunr 搜索），只索引文章正文
- **GitHub Actions + GitHub Pages**：推送即构建、部署

---

## 🚀 本地预览

```powershell
# 1. 克隆项目
git clone https://github.com/chenduowei/chenduowei.github.io.git
cd chenduowei.github.io

# 2. 安装 Hugo 0.168.0 extended 版（Windows 包）
# https://github.com/gohugoio/hugo/releases/download/v0.168.0/hugo_extended_0.168.0_windows-amd64.zip

# 3. 本地实时预览（包含草稿）
hugo server -D
```

访问 `http://localhost:1313`。

注意：本地 `hugo server` 下没有 Pagefind 索引，搜索框不会出现；搜索需完整构建后才可用（`hugo --minify` 后运行 `npx -y pagefind@1.6.0 --site public`）。

---

## ✍️ 写一篇新文章

在 `content/posts/` 下新建一个文件，编号接着上一篇走，标题就是文件名：

```text
content/posts/39.文章标题.md
```

Frontmatter 按老文章的样子写，`draft` 改成 `false` 才会发布：

```yaml
---
title: "文章标题"
date: 2026-12-04T12:00:00+08:00
draft: false
description: "一句话说清这篇写了什么，会用在分享卡片上"
tags: ["思考"]
---
```

正文开头用 `<!--more-->` 断开摘要。写完推送即发布：

```powershell
git add .
git commit -m "feat: 发布新文章"
git push
```

云端会自动跑：`hugo --minify` 构建 → `pagefind` 生成搜索索引 → 部署到 Pages。

---

## 📦 部署流程

```text
[本地写 Markdown] ──(git push)──> [GitHub 源码仓库] ──(Actions 云端编译)──> [GitHub Pages 上线]
```

---

## 🧭 目录结构

```text
.
├── content/
│   ├── posts/        # 文章（Markdown，38 篇）
│   ├── about/        # 关于页
│   └── images/       # 文章图片（已压缩，15MB → 5.7MB）
├── layouts/          # 项目覆盖（header / footer / 文章页 / 404 等，优先于主题）
├── assets/
│   ├── css/_custom.scss  # 全部 UI 自定义（iOS 风格，四轮打磨），不动主题源码
│   └── images/avatar.png
├── config.toml       # Hugo 全局配置
├── themes/           # LoveIt 主题（vendored，非 submodule）
├── static/           # 静态资源（favicon、og-cover 等）
├── .github/workflows/hugo.yml  # 部署工作流
└── .gitignore        # 忽略 public/ 等编译产物
```

---

## 🌱 最近打磨（2026-12-05）

- 看板娘 Live2D 钉死 0.9.2、空闲时加载，减弱动效时点按钮再显示
- 文章页加阅读进度条，首页卡片间距放宽、悬停只抬 2px
- 关于页删掉失效的网易云音乐链接
- Dependabot 提醒全部清零（Open 0）
- 简化：导航只剩主页/文章/标签/关于四项，去掉分类；关于页重写，只剩三段话和一句座右铭；标签从 60 个并成 11 个核心标签
- 第五轮打磨：按压动效（卡片、标签、导航、按钮按下去缩 0.97）、选中文字系统蓝浅底、页脚重设计（删掉运行计时器和访问量统计，改成两行居中）；关于页重写，去掉头像
- 第六轮打磨：社交按钮图标居中、推特小鸟换成 X、文章卡片去掉作者名和「发布于」、文章页去掉作者名、一级标题行距 1.4→1.55、文章底部「← 返回 / 主页」两个胶囊按钮、评论控件删除、页脚恢复原样（计时器和访问量加回来，年份 2021–2026）、标签由 11 个扩到 20 个、关于页重写（前者糊口，后者续命）
- 第七轮打磨：X 图标改 viewBox 留白光学对齐、导航悬停底框与文字居中、返回/主页按钮改小并给主页加房子图标、搜索放大镜严格居中、搜索文字统一左对齐、目录卡片宽度自适应且无目录时不显示、看板娘隐藏后可重开、页脚访问量字体统一、手机端归档列表标题截断不挤日期

更早的优化见提交记录：分享卡片、手机端溢出、评论区、搜索索引、图片压缩都在 2026-11-20 那轮做完了。

---

## 📜 许可

- **文章内容**：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)（见 `LICENSE`），转载请注明出处、非商业使用、相同方式共享
- **网站代码**（`layouts/`、`assets/`、`config.toml` 等）：[MIT](LICENSE-CODE)
- LoveIt 主题自带 MIT 许可（见 `themes/LoveIt/LICENSE`）

---

## 📬 联系方式

- **GitHub**：[https://github.com/chenduowei](https://github.com/chenduowei)
- **Email**：`duowei_chen@outlook.com`

> “文字是一个人最长期、最隐秘、最诚实的自我。”
