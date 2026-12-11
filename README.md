# Jekyll Now

此仓库沿用 [Jekyll Now](https://github.com/barryclark/jekyll-now) 模板，可以用 Jekyll 和 GitHub Pages 搭建响应式博客。

> 历史说明（2016 年 3 月）。旧版模板升级到 Jekyll 3 后，如遇构建警告或语法高亮异常，可参考[原项目的配置更新](https://github.com/barryclark/jekyll-now/pull/445/files)。

![Jekyll Now 主题截图](/images/jekyll-now-theme-screenshot.jpg)

## 快速开始

1. 派生模板仓库，将副本命名为 `你的GitHub用户名.github.io`。构建后可访问同名 GitHub Pages 地址。
2. 编辑 `_config.yml`，设置站点名称、简介、头像和社交链接。提交修改后，GitHub Pages 会重建站点。
3. 编辑 `_posts/2014-3-3-Hello-World.md` 发布第一篇文章。新文章放在 `_posts/`，文件名采用 `年-月-日-标题.md`，开头保留 [Jekyll 文章元数据](https://jekyllrb.com/docs/front-matter/)。

![派生仓库](/images/step1.gif)
![编辑配置文件](/images/config.png)
![第一篇文章](/images/first-post.png)

可以在 GitHub 网页上编辑，也可以克隆到本地后修改并推送。

## 本地预览

```bash
gem install github-pages
git clone https://github.com/yourusername/yourusername.github.io.git
cd yourusername.github.io
jekyll serve
```

预览地址为 <http://127.0.0.1:4000/>。模板支持 Markdown、语法高亮、Sass、Disqus 评论和 Google Analytics。

## 延伸阅读

- [用 Jekyll 和 GitHub Pages 搭建博客](https://www.smashingmagazine.com/2014/08/build-blog-jekyll-github-pages/)
- [其他主题和贡献名单](https://github.com/barryclark/jekyll-now#other-forkable-themes)
- [向上游项目报告问题](https://github.com/barryclark/jekyll-now/issues/new)

## 致谢

感谢 [Jekyll](https://github.com/jekyll/jekyll) 的维护者，感谢 Neil Orange Peel 的[社交图标](https://github.com/neilorangepeel/Free-Social-Icons)、Edward 的 [Solarized Light Pygments 配色](https://gist.github.com/edwardhotchkiss/2005058)、Joel Glovier 的订阅源示例，以及 [Jekyll Now 的所有贡献者](https://github.com/barryclark/jekyll-now/graphs/contributors)。
