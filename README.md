# 个人主页维护指南

[访问网站](https://huqng.github.io/) · [检查发布进度](https://github.com/huqng/huqng.github.io/actions)

使用 Moonwalk 和 GitHub Pages。仓库与站点均公开，提交前请去掉隐私信息、密钥以及无权公开的素材。

## 新建项目

点击 [新建项目](https://github.com/huqng/huqng.github.io/new/main?filename=projects/demo.md)，把文件名改为 projects/项目英文短名.md。也可以从仓库首页选择 Add file → Create new file，输入完整路径。粘贴下方内容，修改后点 Commit changes 提交到 main。

~~~markdown
---
title: "相机标定实验"
desc: "记录标定板、相机参数与误差分析。"
order: 3
---

## 项目目标

这里填写项目介绍。

![示意图](/media/demo.jpg)

[下载报告](/media/report.pdf)

[返回首页](/)
~~~

文件开头的两行三短横线必须保留。projects 目录会自动套用文章布局，首页按 order 从小到大显示项目卡片。已有的 website.md 直接在根目录编辑，它们在文件头单独指定了类型和地址。

## 写博客

点击 [新建文章](https://github.com/huqng/huqng.github.io/new/main?filename=_posts/YYYY-MM-DD-notes.md)。文件名格式为 _posts/年-月-日-英文短名.md，例如 _posts/2026-12-29-first-post.md。替换日期和短名，日期使用实际发布日期。

~~~markdown
---
title: "第一篇笔记"
---

在这里写正文。支持 **加粗**、列表、代码块、图片和链接。

[返回首页](/)
~~~

按日期倒序展示。发布第一篇后首页自动显示博客入口。草稿可在文件头写 published: false，但 GitHub 仓库里的源文件仍然公开。

## 上传和引用文件

在仓库首页选择 Add file → Upload files，拖入包含文件的 media 文件夹并提交。之后可直接进入 media 目录上传。也可在根目录上传单个文件，引用时去掉下面路径中的 media/。文件名区分大小写，推荐使用小写英文和短横线。

~~~html
![图片说明](/media/photo.jpg)

<video controls playsinline preload="metadata" style="max-width:100%" src="/media/demo.mp4"></video>

<audio controls preload="none" style="max-width:100%" src="/media/voice.mp3"></audio>

[查看 PDF](/media/report.pdf)

<a download href="/media/data.zip">下载数据</a>
~~~

网页上传单个文件上限为 25 MiB。大型视频建议使用视频平台并在文章中放链接。仅上传文件不会创建项目卡片，需在文章或项目中引用。

## 修改与发布

打开相应文件 → 铅笔图标 → 修改 → Commit changes。个人简介位于 _config.yml 的 description。无需手工维护项目或博客列表。提交后在 Actions 查看 pages build and deployment，成功后刷新主页。

主题来自 [Moonwalk](https://github.com/abhinavs/moonwalk)，作者 Abhinav Saxena，采用 [MIT 许可](https://github.com/abhinavs/moonwalk/blob/1f82b0deecdb901a6a967b6eeb8ad7b8dfcbbc8e/LICENSE.txt)。
