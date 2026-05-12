# 我的博客

这是一个给 GitHub Pages 准备的 Jekyll 静态博客骨架，包含首页、文章页、归档页、RSS、站点地图和 GitHub Actions 部署流程。

## 先改配置

打开 `_config.yml`，按你的仓库改这几项：

- `title` / `description`：站点标题和描述。
- `url`：发布后的主域名，例如 `https://USER.github.io`。
- `baseurl`：如果仓库是 `USER.github.io`，设为 `""`；如果仓库是普通项目仓库 `blog`，保留 `"/blog"`。
- `author`：作者名和邮箱，可留空。

## 本地预览

Windows 上先安装 Ruby 和 Bundler，然后在仓库根目录运行：

```powershell
gem install bundler
bundle install
bundle exec jekyll serve --livereload --baseurl ""
```

浏览器打开 `http://127.0.0.1:4000/`。`--baseurl ""` 只影响本地预览，部署时仍使用 `_config.yml` 里的 `baseurl`。

## 写文章

在 `_posts` 目录新增 Markdown 文件，文件名格式：

```text
YYYY-MM-DD-title.md
```

文章顶部需要 front matter：

```markdown
---
title: "文章标题"
date: 2026-05-12 00:00:00 +0900
tags:
  - notes
---
```

## 部署到 GitHub Pages

1. 在 GitHub 创建仓库，例如 `blog`。
2. 把本地代码推到 `main` 分支。
3. 进入仓库 `Settings -> Pages`。
4. 在 `Build and deployment` 里把 `Source` 设为 `GitHub Actions`。
5. 等 Actions 跑完后访问 Pages 给出的地址。

如果用项目仓库 `blog`，默认地址通常是 `https://USER.github.io/blog/`。如果用用户站点仓库 `USER.github.io`，把 `_config.yml` 的 `baseurl` 改成 `""`。
