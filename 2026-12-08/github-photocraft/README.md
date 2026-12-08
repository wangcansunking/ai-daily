---
title: "PhotoCraft 84K 星，PSD 图层也能用命令行改"
date: "2026-12-08"
weekday: "星期二"
slug: "github-photocraft"
category: "github-trending"
description: "拆解 PhotoCraft 的 PSD 兼容口径，从局部蒙版做到命令行批处理。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/photocraft.png"
batch: "noon"
cover_style: "magazine-collage"
---

# PhotoCraft 84K 星，PSD 图层也能用命令行改

想给一张 PSD 换个标题，最怕打开时图层还在，另存一次，蒙版边缘和文字描边就变了样。PhotoCraft 把图层、曲线和文字塞进一个纯 Rust 编辑器，还让命令行能调用同一套操作。12 月 8 日，它在 GitHub Rust 日榜排第 7，趋势页显示 83,562 星、今日新增 221 星。

## 要点速览

- 开发团队公布了 PSD 往返结果：psd-tools 测试集 309 个文件里，307 个重存后渲染一致。
- 曲线、色阶、蒙版和文字是活图层，第二天打开稿子还能改参数。
- 500 多条命令共用一个注册表，桌面端、CLI 和 MCP 能调用同一套编辑动作。
- 官方测试集有自己的样本范围，交付前可以用自己的字体、蒙版和混合模式试一轮。

## 纯 Rust 图像编辑器，先拿 PSD 开刀

图像编辑器难搬的是文件里的关系。一张活动海报看起来只有底图、标题和日期，打开图层却可能有十几项：标题挂描边，底图上压曲线，角落的渐变只允许出现在一个蒙版里。只要上下两层的合成顺序变了，导出的小图就能换一张脸。

PhotoCraft 将这套工作放在原生应用里。官方 README 展示了葛饰北斋《神奈川冲浪里》上的一张说明卡：文字还可以改，阴影是图层样式，曲线面板能叠着直方图调色。项目说明这些示例用真实应用离屏渲染生成。

![曲线与文字图层](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/photocraft/github-photocraft-demo.jpg)

*图片来源：PhotoCraft 官方仓库实录 · 曲线与文字图层，2026-12-08。*

这里最值得传给同事的是「继续改」。客户把刊期从周五挪到下周一，你打开分层文件，改字、调字距，再把色阶收一点，原照片仍留在底下。需要一张社媒图时，另外导出缩图，给印刷的分层源文件继续保留。

## 307/309 量的是重存后的画面

按项目说明，307/309 对应 psd-tools 样本打开、重存后的渲染结果；另一组混合 ag-psd 和 psd-tools 的文件，项目报告是 169/170。两个数都来自作者的测试语料。含专用字体、旧插件或复杂智能对象的团队模板，得用自己的源文件判断。

| 手里有什么 | 可以从哪开始 | 容易遇到什么 |
| --- | --- | --- |
| 分层活动海报 | 改标题，副本另存 PSD | 字体替换后可能重新换行 |
| 产品图片 | 加色阶或曲线，保留原层 | 到交付尺寸再判断锐化强度 |
| 一整组同规格素材 | 将固定动作写成一条批处理 | 带蒙版的局部调整要逐张看 |

文件结构与渲染是两件事。PhotoCraft 会重写图像资源、图层记录和合成图，所以磁盘上的新旧文件字节会变化。项目还区分了独立的 PSD 读写组件与进编辑器后的文档模型。团队还要继续用原编辑器接手时，可以保留源稿，并在接手工具里把另存稿真的打开一次。

交给同事前，可以多做一个小动作：让对方把标题改长一倍，再关掉一层调色。只看预览图时两份稿可以长得一模一样，这两个动作会马上暴露文字是否还能编辑、调整是否还挂在图层上。

![色阶和直方图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/photocraft/github-photocraft-adjustments.jpg)

*图片来源：PhotoCraft 官方仓库实录 · 色阶和直方图，2026-12-08。*

## 第一张图就试一次「只动局部」

1. 从项目 Releases 或官网下载对应平台的构建，用一张有前景和背景的练习 PSD 开局。先复制文件，再把背景和待修改的目标层分别命名。
2. 选中前景，建立色相／饱和度调整层，给它加蒙版。把颜色推明显一些，再打开与关闭调整层，看看变化有没有越过边缘。
3. 在标题层改几个字。留意字宽把哪里挤换行，描边有没有盖住细笔画。缺字体时先保留旧稿，从字体和样式开始定位差异。
4. 另存分层 PSD，再用 Export As 导出一张 JPEG。在缩图里看看标题和蒙版边缘，再打开 PSD 改一次调层和文字。

![选区与色相蒙版](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/photocraft/github-photocraft-masks.jpg)

*图片来源：PhotoCraft 官方仓库实录 · 选区与色相蒙版，2026-12-08。*

这个练习能把两种工作分开。PSD 用来交接修改权，JPEG 用来交接最终画面。比如网站同事只要 1200 像素的图，设计同事明天还要换标语，两人拿到的是同一份设计的不同交付物。

同一套做法也适合产品照。第一版把包装背景降饱和，第二版客户突然想恢复原来的背景色，只要把调整层关掉就能继续。等图改到第四版的时候，那一块独立的蒙版往往比多存三张平面备份更省时间。

## 桌面端调一次，命令行重复二十次

项目在 GPU 端用 wgpu 做合成，另外保留 CPU 合成器作对照，并用 256×256 的稀疏瓦片和写时复制管理像素。直观一点，修一小块区域时，历史记录可以围绕动过的瓦片保存变化；一整张大图仍会受图层、尺寸以及机器资源影响。

它更有意思的设计是把菜单动作放进一个注册表。官方示例用 `photocraft-cli run` 执行单份编辑，用 `photocraft-cli batch --actions grade.json --in ./raw --out ./graded` 把同一组动作铺到目录里。用了 MCP 客户端的团队，还可从 `photocraft-cli mcp` 入口了解同套操作。

可以先做十几张缩略图的流水线：输入目录保留原文件，输出放另一个目录，先拿一张高反差、另一张低反差的图片找出都能接受的参数，再批量跑。需要在每张图上重新勾边的蒙版留给人工，固定缩放和导出设置交给脚本。

同一套动作以后要交给同事接着跑，把动作文件、源图与输出规格放在一起，比发一条「我大概拉了一下曲线」的消息更容易复现。规格变了，就从上次交付的动作文件改起。

![导出预览与文件估算](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/photocraft/github-photocraft-export-light.jpg)

*图片来源：PhotoCraft 官方仓库实录 · 导出预览与文件估算，2026-12-08。*

能同时留下可编辑的 PSD 和可重复执行的处理步骤，是 PhotoCraft 比一份平面导出更值得上手的地方。

## 来源

- [GitHub Trending · Rust 日榜](https://github.com/trending/rust)
- [PhotoCraft 仓库、功能与 PSD 测试口径](https://github.com/storytold/photocraft)
- [PhotoCraft 项目发布页](https://github.com/storytold/photocraft/releases)
- [PhotoCraft 官网](https://getartcraft.com/apps/photocraft)
