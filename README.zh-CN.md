# Cactus — Hexo 个人博客主题

**简体中文** · [English](README.md)

面向个人博客与作品展示的轻量、响应式 [Hexo](https://hexo.io/) 主题。本仓库保留并定制 [Pieter Robberechts 的 Cactus 上游主题](https://github.com/probberechts/hexo-theme-cactus)，以下演示与原配置手册均指向上游。

:cactus: [原主题演示](https://probberechts.github.io/hexo-theme-cactus/)

![界面截图](https://user-images.githubusercontent.com/2175271/137625287-24a4ac77-fbc9-4c99-a4cd-90455d93d13c.png)

## 最先了解

| 内容 | 文件 |
| --- | --- |
| 主题设置 | [_config.yml](_config.yml) |
| 页面与文章模板 | [layout/](layout/) |
| 样式与客户端资源 | [source/](source/) |
| 多语言文本 | [languages/](languages/) |
| 主题开发 | [package.json](package.json)（`npm run lint`、`npm test`）、[gulpfile.js](gulpfile.js) |

这是一个主题，而非独立运行的 Hexo 网站。原版本为 3.0，原文档注明 Hexo 3 及以上兼容；未重新验证全部 Hexo/Node 组合。

## 快速开始：从空白博客到一篇文章

安装与所用 Hexo 版本兼容的 Node.js 和 npm（[Hexo 文档](https://hexo.io/docs/)）。以下命令在新的本地目录运行：

```bash
npx hexo-cli init my-blog
cd my-blog
npm install
git clone https://github.com/ksda9001/hexo-theme-cactus.git themes/cactus
```

如要使用原始上游版本，可改用 `https://github.com/probberechts/hexo-theme-cactus.git`。然后在站点根目录的 `_config.yml` 中设置：

```yaml
theme: cactus
```

继续运行：

```bash
npx hexo new post "我的第一篇文章"
npx hexo server
```

编辑生成的 `source/_posts/` 文章，在浏览器打开终端显示的本地地址（通常 http://localhost:4000），应看到包含新文章的 Cactus 博客。若仍显示 Landscape，检查 theme 值与主题目录是否检出；若内容或样式过期，可先 `npx hexo clean`，再 `npx hexo generate`。静态输出位于 `public/`。新增独立页面可用 `npx hexo new page about`，编辑 `source/about/index.md`。[发布文档](https://hexo.io/docs/one-command-deployment.html) 可供后续独立核对。

## 功能

响应式设计、四种配色、可选代码高亮、导航菜单、本地搜索、项目列表、多语言文案、Disqus 与 Utterances 评论、Google/Baidu/Umami 统计及 Font Awesome 图标。

## 配置

可编辑 `themes/cactus/_config.yml`，也可在站点主配置中通过 `theme_config` 覆盖主题：

```yaml
# 站点 _config.yml：覆盖主题的 colorscheme
theme_config:
  colorscheme: white
```

### 颜色与导航

内置 [dark](https://probberechts.github.io/hexo-theme-cactus/cactus-dark/public/)、[light](https://probberechts.github.io/hexo-theme-cactus/cactus-light/public/)、[white](https://probberechts.github.io/hexo-theme-cactus/cactus-white/public/)、[classic](https://probberechts.github.io/hexo-theme-cactus/cactus-classic/public/) 四种配色，设置 `colorscheme: light` 即可更改。也可以在 `source/css/_colors` 中自建主题配色。

```yaml
nav:
  home: /
  about: /about/
  articles: /archives/
  projects: https://github.com/
posts_overview:
  show_all_posts: false
  post_count: 5
```

如需在主页列出全部文章，将 `show_all_posts` 改为 true。

### 项目与社交链接

在站点 `source/_data/projects.json` 中创建项目清单：

```json
[
  {
    "name": "Hexo",
    "url": "https://hexo.io/",
    "desc": "静态博客框架"
  }
]
```

主题配置中可定义社交链接：

```yaml
social_links:
  - icon: github
    link: https://github.com/your-account
    label: GitHub
copyright:
  start_year: 2026
  end_year:
```

图标名参见 [Font Awesome](https://fontawesome.com/icons?d=gallery&s=brands)；label 可选。版权年份默认使用当前年份，以上年份仅作占位示例。

### 语言与 RTL

原文档列出 en、ar、pt-BR、ca、zh-CN、nl、fr、de、it、kr、fa、pl、ru、es、zh-TW、tr、ua、vi。请使用 [languages/](languages/) 实际存在的语言文件，将 Hexo 主配置的 `language` 指定为所需语言，例如 `zh-CN`。

如需新增日语，可设 `language: ja`，复制 `themes/cactus/languages/default.yml` 为 `ja.yml`，逐一翻译字符串。Cactus 的语言切换不是多语言站点系统；参见 [Hexo i18n 手册](https://hexo.io/docs/internationalization.html)。阿拉伯语、波斯语等可设置 `direction: rtl`，原主题同时使用 [Vazir](https://github.com/rastikerdar/vazir-font) 字体。

### RSS、统计与 CDN

RSS：`rss: false` 关闭（默认），`rss: atom.xml` 指定链接，留空则配合 [hexo-generator-feed](https://github.com/hexojs/hexo-generator-feed) 插件。

可选统计配置（真实 ID 请填入自己的站点设置，默认先关闭统计）：

```yaml
google_analytics:
  enabled: false
  id: YOUR_GOOGLE_ANALYTICS_ID
baidu_analytics:
  enabled: false
  id: YOUR_BAIDU_ANALYTICS_ID
cloudflare_analytics:
  enabled: false
  id: YOUR_CLOUDFLARE_ANALYTICS_ID
umami_analytics:
  enabled: false
  id: YOUR_UMAMI_WEBSITE_ID
  host: https://analytics.example.com
  script_name: umami.js
```

原文档指出资源默认使用 [cdnjs](https://cdnjs.com/)。可设置：

```yaml
cdn:
  enable: false
```

若仅替换部分 CDN 资源，将 enable 改为 true 并配置 `jquery`、`clipboard`、`font_awesome`、`justified_gallery_css`、`justified_gallery_js` 中需要的 URL。统计、CDN、评论均可能发出外部请求，发布前核对隐私和当前服务可用性。

### 评论

[Disqus](https://disqus.com/) 可在其[管理页面](https://disqus.com/admin/create/)注册站点，随后配置：

```yaml
disqus:
  enabled: false
  shortname: YOUR_SITE
```

[Utterances](https://utteranc.es/) 使用 GitHub Issue 承载评论；按官方指导授权自己的评论仓库：

```yaml
utterances:
  enabled: false
  repo: owner/repository
  issue_term: pathname
  label: utteranc
  theme: github-light
```

确认相关服务及数据行为后再将相应 enabled 改为 true，不要把仓库授权凭据写进配置。

### 代码高亮

在 [上游高亮配色目录](https://github.com/probberechts/hexo-theme-cactus/tree/master/source/css/_highlight) 挑选名称，设置 `highlight: COLORSCHEME_NAME`。

### 标签、分类与站内搜索

文章 front matter 示例：

```yaml
---
title: 标签与分类
tags:
  - Foo
  - Bar
categories:
  - Baz
---
```

```bash
npx hexo new page tags
npx hexo new page categories
```

分别在生成页面的 front matter 中加 `type: tags` 和 `type: categories`，设置 `tags_overview: true` 可在首页展示标签概览，并在菜单添加 `tag: /tags/` 和 `category: /categories/`。

搜索需先安装并创建页面：

```bash
npm install hexo-generator-search --save
npx hexo new page search
```

将 `source/search/index.md` 的 front matter 加上 `type: search`，在菜单添加 `search: /search/`。重新 generate 后，在本地预览检查站内搜索。若无结果，先确认索引插件正常生成文件，再检查菜单路由。

## 署名与许可

[MIT](LICENSE)，保留原作者和配色贡献者署名。[English](README.md) 保留上游的详细配置说明、教程及示例。当前更新仅为文档，不代表已测试所有插件与版本。
