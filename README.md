<p align="center">
  <a href="https://17hwliao.github.io/"><img src="favicon.png" width="96" height="96" alt="17hwliao 博客图标" /></a>
</p>

<h1 align="center">17hwliao 的博客</h1>

<p align="center">记录 Go 与 Agent 学习、项目实践，以及生活里的小片段。</p>

<p align="center">
  <a href="https://17hwliao.github.io/">访问博客</a> ·
  <a href="https://17hwliao.github.io/blog/">文章</a> ·
  <a href="https://17hwliao.github.io/projects/">项目</a> ·
  <a href="https://17hwliao.github.io/pictures/">相册</a> ·
  <a href="https://github.com/17hwliao/17hwliao-blog">源码</a>
</p>

这里是博客的 **GitHub Pages 静态发布仓库**。浏览入口为 **[17hwliao.github.io](https://17hwliao.github.io/)**；开发源码与内容维护位于 [17hwliao/17hwliao-blog](https://github.com/17hwliao/17hwliao-blog)。

| 学习笔记 | 项目实践 | 日常记录 |
| :--- | :--- | :--- |
| Go、Java、数据库与 Agent 相关笔记 | SQL Sentinel、AgentMesh、Zenix、TableCard 等项目展示 | 散落相册、故事与个人介绍 |

## 可以浏览什么

- 按时间与分类阅读文章，使用全站搜索查找内容。
- 查看项目介绍、运行画面及 README 快照。
- 翻看相册与个人介绍，切换站点外观，按需播放音乐。
- 订阅 [RSS](https://17hwliao.github.io/rss.xml)。

静态页面不运行服务端 API。GitHub 贡献图使用构建时的真实数据快照；留言目前保存在当前浏览器，不是全站共享留言。需要服务端支持的功能以 [Vercel 站点](https://17hwliao.vercel.app/) 为准。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| `index.html`、`blog/`、`projects/` 等 | 预生成页面 |
| `blogs/` | 文章 Markdown、元数据与配图 |
| `_next/`、`images/` 等 | 构建资源与公开图片 |
| `build-info.json` | 对应源码提交、构建时间与文章数量 |
| `.nojekyll` | 让 Pages 直接提供静态文件 |

## 内容更新方式

在源码仓库中编辑文章及配图，检查并提交到 `main` 后运行：

```sh
npm run publish:pages
```

发布脚本隔离构建根路径静态站，校验文章页面和本地配图，再向本仓库 `main` 分支追加静态提交。相同源码版本重复运行会跳过，不强制覆盖并发更新。本仓库是生成物，请在源码仓库修改页面或内容；本 README 模板位于源码的 `scripts/pages-repository.README.md`。

旧地址 `17hwliao.github.io/17hwliao-blog/` 不再维护；旧仓库关闭 GitHub Pages 后将失效。

## 技术与许可

源站采用 Next.js、React、TypeScript、Tailwind CSS 与 Motion，静态导出由 GitHub Pages 托管。静态资源的具体版本以 `build-info.json` 中对应的源码提交为准。

博客源码采用 **GPL-3.0-only**，详见 [LICENSE](LICENSE)。沿用代码的声明见 [NOTICE](NOTICE) 和 [LICENSES](LICENSES)。文章、图片、音乐及各项目快照按各自权利与许可处理，不随源码统一改为 GPL。

作者：[17hwliao](https://github.com/17hwliao) · 问题反馈：[源码仓库 Issues](https://github.com/17hwliao/17hwliao-blog/issues)
