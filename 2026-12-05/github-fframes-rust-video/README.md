---
title: "一天涨 481 星，fframes 把视频剪辑写进 Rust 函数"
date: "2026-12-05"
weekday: "星期六"
slug: "github-fframes-rust-video"
category: "github-trending"
description: "用 Rust 函数定义每一帧，从同一个动画模板反复生成短视频。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/github-fframes-rust-video.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# 一天涨 481 星，fframes 把视频剪辑写进 Rust 函数

每周都要出一条数据视频的人，最怕标题早改完了，字幕、数字和转场却还得挨个拖。fframes 把一条视频写成 Rust 程序，用时间和数据决定画面，在预览窗里一帧一帧地调。模板搭好了，下一条视频可以从换一份数据开始。

## 要点速览

- GitHub Rust 日榜第 5，累计 **5,216** 星，榜单显示当日新增 **481** 星。
- 每帧由 Rust 函数生成 SVG 树，原生预览支持拖动时间线、逐帧查看和 GPU 绘制。
- 第一条片子只做五秒，让三个数字按节奏入场，再换数据生成另一版。

## 视频的时间轴可以是一个函数

项目的 Hello World 是一个在画面里移动的方块，旁边显示当前帧号和秒数。源码里的 Video 定义包含每秒帧数、画布尺寸和时长，而 render_frame 会返回某一帧的 SVG 树。位置通过时间线与缓动算出来，绘制时拿到的是指定时刻的状态。

![Hello World 动画画面显示方块位置与帧号](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/fframes-hello-world.jpg)

*图片来源：fframes GitHub 示例图库（hello-world，取图日期），2026-12-05。*

换成发布会数字卡也是同样的思路。第 0 秒亮标题，第 1 秒让数字从低处滑进来，第 3 秒再补一句解释。把几个时刻和文字写进模板后，横屏版换一批数字只需改输入。竖屏版可以另设画幅，把标题与图表之间的间距单独调开。

省下拖拽的前提是这一套版式会重复用。单次 vlog 里，挑素材和选段花掉大部分时间，普通剪辑器更顺手。赛事比分、产品数据周报这种叙事骨架固定，每次换数字和短句的内容，更容易吃到代码模板的红利。

![Signal Lab 数据叙事短片的柱状图场景](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/fframes-signal-lab.jpg)

*图片来源：fframes GitHub 示例图库（signal-lab，取图日期），2026-12-05。*

## 先做一张能复用的五秒片头

用项目 README 的无助手路径，先装脚手架、建项目，再打开预览。机器需要 Rust 工具链。系统库与编码器按 README 的平台章节准备，Windows 和 macOS 的安装路径有差异。

- 安装脚手架：`cargo install --locked cargo-fframes`
- 生成项目：`cargo fframes new my-video`
- 打开预览：进入 my-video，执行 `cargo run --release -- preview`

1. 先让初始工程开出预览窗。拖一次时间线，找到画面开始变化的位置。项目 README 给出的快捷键里，逗号和句号可以向前后各走一帧。
2. 把练习限制在五秒、30 fps。先出标题，然后让三张数字卡分别在第 1、2、3 秒进来。结束画面留一秒以上，手机上才来得及把数字读完。
3. 把标题、三个数字和单位集中在一处。试着把 7% 换成 102.4%，让最容易撑破版式的输入先露面，再决定字号和卡片宽度。
4. 节奏确定后，用项目 CLI 的 --help 查看当前版本的导出命令。把字体、数据、画幅和导出参数跟模板一起保留，下次换数字时就有明确的起点。

| 想解决的问题 | 第一版只做什么 | 后续可加 |
| --- | --- | --- |
| 周报数字总在变 | 三个数字进场 | 用结构化数据批量填充 |
| 横竖版经常重排 | 同一份内容出一个画幅 | 为另一画幅单写排版 |
| 过场总对不上 | 固定三个入场时刻 | 加场景切换与声音对齐 |

如果用编码助手，可以让它只做一件事：「沿用脚手架，把首个场景改成五秒的三卡数字动画。先用假数据，保留预览入口，把文字和入场时刻集中定义。」第一次打开预览时，就能直接在时间线上指出哪段太快。

数字多长还可以玩出不同的节奏。三张卡一起滚，眼睛容易追不上；逐张亮起来，每张只留一处明显变化，观众更容易记住先后关系。第一次先去掉音效和背景粒子，等这三张卡单独站得住，再把音乐加进来。

以五秒、30 fps 为例，一条片子只有 150 帧。预览时把游标拨到数字刚进场、即将停稳和完全停稳三个位置，比从头重播更容易发现抖动。输入长短不同的两组数据时，也能回到同一帧判断布局是哪里挤开了。

## 首次构建和批量导出，分别计时

README 用「比 Remotion 快 30 倍以上」来宣传项目。这个数字来自项目方。对内容团队，更有意义的对比是用相同画幅、帧率、素材和编码设置，分别记冷启动、改一处后再次看到预览的等待，以及导出十个版本的时间。

![着色器示例中的立体材质效果](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/fframes-shaders.jpg)

*图片来源：fframes GitHub 示例图库（shaders，取图日期），2026-12-05。*

项目说明，在受支持的 macOS、Linux 架构上可下载预构建的 Skia 和 FFmpeg 库。其他目标或特性组合可能走源码编译，首次等待更长。README 还指出 CPU 后端会跳过 Skia，也没有预览窗。想试拖时间线，第一次就选支持原生预览的环境。

字体也是一个坑。一台开发机恰好装了某个字库，换台机器就可能变样。官方故障排查建议把所需字体放进项目的 media/ 目录，并使用准确的字体族名。做中文片头时，把最长标题、百分数和单位一起排进最窄画幅，比较容易发现溢出。

![机械臂运动示例的渲染画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/fframes-arm.jpg)

*图片来源：fframes GitHub 示例图库（arm，取图日期），2026-12-05。*

仓库里还有机械臂与着色器演示。第一次可以只借鉴示例怎么把位置和时间绑定，挑一个收到新数据就要重新导出的小场景。还能把两组输入留成样例，一组用短标题，一组用长数字，下回改布局时直接在这两组之间切换。

fframes 把可复用短片交给代码，把读起来舒服的那几帧留给人慢慢调。

## 来源

- [GitHub Trending Rust 日榜](https://github.com/trending/rust?since=daily)
- [fframes README 与示例图库](https://github.com/dmtrKovalenko/fframes)
- [Hello World 示例](https://github.com/dmtrKovalenko/fframes/tree/main/examples/hello-world)
- [fframes Rust API 文档](https://docs.rs/fframes)
