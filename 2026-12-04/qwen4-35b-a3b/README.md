---
title: "千问4开放权重，百万上下文跑上36 GB Mac"
date: "2026-12-04"
weekday: "星期五"
slug: "qwen4-35b-a3b"
category: "big-tech-models"
description: "阿里放出 Qwen4-35B-A3B 权重，拆解百万上下文和 36 GB Mac 演示背后的部署条件。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/qwen4-35b-a3b.png"
batch: "evening"
cover_style: "magazine-collage"
---

# 千问4开放权重，百万上下文跑上36 GB Mac

把两版产品手册、一叠截图和一段演示录像交给同一个模型，过去最省事的做法是直接调云端。12 月 4 日，阿里通义千问开放了 Qwen4-35B-A3B 的权重。这一次，百万 Token 上下文和图像、视频理解可以一起搬进本地环境。首发合作方甚至展示了在一台 36 GB 内存的 Mac 上装下百万上下文的方案。

## 要点速览

- Qwen4-35B-A3B 权重以 Apache 2.0 许可开放，原生上下文为 1,048,576 Token，接收文本、图像和视频，输出文本。
- 联合首发文章给出的口径是主体约 350 亿参数、每个 Token 激活约 38 亿，另有约 205 亿逐层嵌入参数。部署时需要把它们也算进去。
- LiteRT-LM 团队报告其特定构建能在 36 GB Mac 上跑百万上下文。换成 llama.cpp 的 Q4_K_M，主权重文件本身就有 36 GB。
- 首日已有原始权重、本地量化包和云端 API。开发者可以按硬件和工作负载选入口。

## 350 亿之外，还有一张 205 亿参数的表

阿里此前已推出旗舰 Qwen4-Max。这次开放的是同一代架构的另一个型号。变化很直接：开发者能够下载权重，在自己的运行时里量化、部署或做适配，也能把同一批业务素材留在本地处理。

模型名字里的 A3B 描述的是激活规模。模型有 256 个路由专家，每个 Token 选中其中 8 个，另走 1 个共享专家。不同 Token 可以走不同路线，所以哪怕一次只用到少量专家，部署时仍要为可能被选中的整套权重安排去处。

![千问 4 的文本、视觉和混合解码器架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/2026/12/04/qwen4-35b-a3b/qwen-arch.png)

*图片来源：Hugging Face 与千问团队首发文章的模型架构图，2026-12-04。*

名字里还有一笔容易漏掉的数。约 205 亿参数放在逐层 N-gram 嵌入表里。它用最近几个 Token 查表，每个位置只取 16 行。这种访问方式给运行时留出了腾挪空间，比如 oMLX 支持把这部分嵌入卸载到 SSD。看到 38 亿激活参数就按小模型预估整机开销，很容易买错配置。

百万上下文也有自己的省法。解码器按四层一组反复堆叠，前三层用固定大小的状态处理序列，第四层用稀疏注意力回看更早的内容。它先挑值得回看的 Token 组，再对组内的具体位置做注意力计算。长材料越多，这种选择性回看的价值越明显。

## 36 GB Mac 的演示，和 36 GB 的文件

LiteRT-LM 团队在首发文章中给出了 36 GB Mac 的结果。这个数字对应他们提供的模型构建和运行时，日常默认上下文是 262,144 Token，需要时才能抬到 1,048,576。它让本地长文档应用多了一个可试的选项，但仍要给系统和其他程序留出空间。

| 入口 | 首发版本 | 适合的起点 |
| --- | --- | --- |
| LiteRT-LM | 单文件构建，默认 256K 上下文 | 笔记本上试长文档、本地看图问答 |
| llama.cpp | Q4_K_M 主文件 36 GB，视觉投影文件约 903 MB | 已有 GGUF 工作流，想自己选量化 |
| vLLM / SGLang | 千问提供兼容的模型权重 | 已有推理服务器，要给应用接接口 |

下载大小只是磁盘开销。实际运行还要为推理缓存、视觉编码和系统进程留空间，首字延迟也会随输入长度和运行时而变。处理十页手册时，把窗口拉到百万没有什么收益。直接拿一组自己平时会用的截图或文档试跑，更容易判断交互速度能不能接受。

![LiteRT-LM 上的 Open WebUI 读图演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/2026/12/04/qwen4-35b-a3b/qwen-ramen.jpg)

*图片来源：LiteRT Community 首发文章 Open WebUI 读取拉面摊菜单演示，2026-12-04。*

在合作方的演示里，用户把菜单照片放进 Open WebUI，再用文字追加预算条件。同样的输入方式也适合读表盘、定位产品截图里的入口，或者把报表中的异常与原图位置一起返回。图片能直接进模型，流程里可以少接一套预先转文字的工具。

## 首发成绩有亮点，长素材也有取舍

Hugging Face 把千问模型卡里的部分成绩单独画了出来。发布方数据显示，Qwen4-35B-A3B 在一些任务上已经接近体积更大的 Qwen3.8-Flash-Next，有的项目还反超。分数没有在所有项目上沿同一个方向变化，选模型时值得把自己最常遇到的任务单独拎出来。

![不同模型在首发评测中的单项成绩对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/2026/12/04/qwen4-35b-a3b/qwen-bench.png)

*图片来源：Hugging Face 与千问团队首发文章的模型评测对比图，2026-12-04。*

视频尤其值得留心。Hugging Face 介绍的预处理以每秒两帧抽样，然后把相邻的采样帧成对送入视觉编码器。做场景梳理、找一段较长的操作，大体能从这个尺度受益。要追只有一瞬的弹窗或读飞快滚过的小字，可以额外给关键时刻的截图。

LiteRT 团队还把这个模型接进 Google Antigravity SDK，演示了从一个提示生成可交互的太阳系沙盘。这个例子展示的是一条完整的本地工具链。模型给出代码，工具在工作目录写文件，浏览器再运行成品。界面是合作方的示范，迁移到自己的项目时，可以先给一个临时目录和一个明确的小目标。

![用本地千问生成的交互式太阳系沙盘](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/2026/12/04/qwen4-35b-a3b/qwen-solar.jpg)

*图片来源：LiteRT Community 首发文章的 Antigravity 太阳系沙盘演示，2026-12-04。*

想知道它和自己的机器合不合拍，可以把手册提取成带页码的文本，再给模型两张截图和一小段操作录像。若客户端只支持图像，就把录像按时间点截成几帧。问一个跨材料的问题，请它在回答里给出页码或时间点，再和原素材对照。这样一次就能碰到长输入、视觉理解和实际响应速度。

Qwen4 这次真正打开的空间，是把长文档、图片和视频的理解放进一套用户能自己部署、替换和调优的模型里。

## 来源

- [阿里云百炼的新模型发布记录](https://www.alibabacloud.com/help/zh/model-studio/newly-released-models)
- [千问团队 Qwen4-35B-A3B 模型卡及权重](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Hugging Face 与千问团队首发文章](https://huggingface.co/blog/qwen4)
- [LiteRT Community 本地运行与演示](https://huggingface.co/blog/litert-community/qwen4-in-litertlm)
- [ggml-org 的 GGUF 文件与大小](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF/tree/main)
