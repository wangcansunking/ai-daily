---
title: "MiniMax M4上昇腾，SSD接走长对话缓存"
date: "2026-12-05"
weekday: "星期六"
slug: "minimax-m4-ssd-ascend"
category: "big-tech-models"
description: "MiniMax 用稀疏注意力、SSD 缓存和昇腾 950DT 部署万亿级旗舰，公开模型工作点与 API 入口。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/minimax-m4-ssd-ascend.png"
batch: "morning"
cover_style: "conceptual-3d"
---

# MiniMax M4上昇腾，SSD接走长对话缓存

一款 2.74 万亿参数的模型，推理时每个 token 调用其中 660 亿参数，还敢把部分长对话 KV 缓存挪到 SSD。MiniMax M4 最有意思的地方，藏在国产加速器和存储之间：模型算到这一层时，下一段要用的数据已经在路上。

## 要点速览

- M4 是 MiniMax 新一代原生多模态旗舰，采用混合专家架构，支持 100 万 token 上下文。
- 官方技术报告称，昇腾 950DT 部署在每用户每秒 100 token 的工作点，可做到每芯片每秒 1,589 token 的总吞吐。
- MSA2 稀疏注意力与 MFlashKV 配合，让系统能提前从 SSD 读取即将用到的历史缓存。
- 模型已能通过 API 使用。早班截稿时，官方仓库仍将权重标作待发布。

## 万亿参数怎么跑起来

参数总量描述模型里有多少权重，单 token 激活量描述一次计算调动了多少权重。M4 的专家由路由器按输入选择，660 亿约占总参数的 2.4%。对部署方，专家虽然只启用一部分，整套权重仍要在系统里放得下，也需要考虑加速器之间的数据交换。

再往下看，模型有另一笔内存开销。一次跨文件编程任务可能来回运行工具、反复读代码，长对话里的历史会变成注意力使用的 KV 缓存。上下文越长、同时服务的人越多，常驻显存的缓存就越大。这个问题单靠减少活跃专家解决不了。

![M4 模型与稀疏注意力架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/m4-architecture.png)

*图片来源：MiniMax M4 技术报告，图 3，2026-12-03。*

这也是 M4 做稀疏注意力的原因。它先挑出需要回看的历史块，并压缩索引和缓存的表示，省去反复扫描大段无关内容。技术报告称，与团队的上一版 MSA 相比，单 token 的 KV 占用降至四分之一；这是一项架构比较，无法直接换算成接口便宜四倍。

## SSD 读得慢，模型就早点发请求

高速显存像工作台，先放索引、常用块和马上会用到的历史信息。完整的历史 KV 缓存可以放在本地或远端 SSD。MFlashKV 负责把这些记录按需要提到工作台，磁盘访问与计算尽量重叠。

![MFlashKV 提前两层发起异步读取](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/m4-mflashkv.png)

*图片来源：MiniMax M4 技术报告，图 11，2026-12-03。*

MiniMax 的做法是在目标注意力层执行前两层，就确定要回看的块。如果块还留在高速显存，直接拿来用。如果只在 SSD，就发起异步读取，前面的层继续算，等真正轮到这一层再接手。

这套设计尤其适合多轮任务。用户追问一份早先读过的合同，服务端可以只把相关历史块搬回显存；并发请求同时翻回旧内容时，存储吞吐也会被拉高。

关键变化是从“读到再算”转成“边算边读”。报告也写清了边界：只要选中的块还未全部到齐，目标层就得等。长会话并发越高时，块命中率、读请求排队和设备互联一起决定尾部延迟。

| 数字 | 公开口径 | 对部署的含义 |
| --- | --- | --- |
| 2.74 万亿 / 660 亿 | 总参数 / 单 token 激活参数 | 权重存放规模与单次计算量分开看 |
| 100 万 token | 模型上下文上限 | 给长会话留空间，缓存压力仍随任务变化 |
| 1,589 token/s/芯片 | 单用户 100 token/s 工作点，厂商测试 | 分清平台总吞吐与单人生成速度 |

## 昇腾对比 GB300，有一个重要前提

M4 的官方图把单用户生成速度放在横轴，把每颗芯片服务所有请求的总吞吐放在纵轴。在每用户 100 token/s 的位置，报告给昇腾 950DT 上的 M4 标出了 1,589 token/s/芯片。换句话说，前者对应屏幕上字往外冒的速度，后者对应每颗芯片为所有请求合计生成 token 的速率。

![M4 官方能力与服务吞吐对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/m4-chart.png)

*图片来源：MiniMax M4 技术报告，图 1，2026-12-03。*

报告注明，对照组的 GB200 和 GB300 数据来自 SemiAnalysis InferenceX。图上的模型也有差异，因此这是一组实际模型与部署组合之间的比较，不能据图推出同一模型换芯片后一定更快。这个工作点给了外界一个可比较的坐标：当单用户生成速度已经确定，还能比较不同部署为所有用户交付的总吞吐。

## API 已上线，能接长任务也能读视频

M4 已接入 OpenRouter 和 Vercel AI Gateway。编程用户可以让它接管一次需要多轮工具调用的工作，例如追一条贯穿前端、接口和数据层的报错。此类任务体现的是多轮坚持同一目标的能力，一次漂亮的代码补全只覆盖了其中很短的一段。

多模态的入口是读图与读视频。技术报告解释了画面怎样进入模型主干：图像和视频帧经过视觉编码，再和文字放进同一输入序列。实际接入时仍要以服务商开放的模态为准。能拿视频作输入，和负责输出一段生成视频是两种能力。

![M4 图像与视频编码流程（Video）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/m4-video.png)

*图片来源：MiniMax M4 技术报告，图 4，2026-12-03。*

12 月 4 日，MiniMax 还发布了 Forge V2 的训练系统说明。技术报告描述的路线是让多个集群分别训练擅长不同任务的模型，再把不同专家的能力蒸馏进统一模型。这解释了为什么 M4 的发布同时披露算力调度和模型指标：硬件既要支撑上线推理，也决定长任务训练能跑到什么规模。

截至截稿，API 已可调用，官方仓库列出的权重仍待发布。单卡爱好者若想本地运行，还得等权重、许可与量化部署的实际资料。

一句话，M4 最值得关注的成绩，是把万亿级模型、国产加速器与 SSD 缓存组成了一套可对照的推理方案。

## 来源

- [MiniMax M4 官方仓库与权重状态](https://github.com/MiniMax-AI/MiniMax-M4)
- [MiniMax M4 技术报告](https://raw.githubusercontent.com/MiniMax-AI/MiniMax-M4/main/docs/MiniMax_M4_Technical_Report.pdf)
- [MiniMax Forge V2 官方文章](https://www.minimax.io/blog/forge-v2)
- [OpenRouter 模型页](https://openrouter.ai/minimax/minimax-m4)
- [Vercel AI Gateway 上线公告](https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway)
