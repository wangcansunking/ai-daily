---
title: "Meta 开放 30B：百万词元装进 32 GB？"
date: "2026-12-20"
weekday: "星期日"
slug: "muse-glimmer-1-5-local-coding-2026-12-20"
category: "big-tech-models"
description: "Glimmer 1.5 靠量化权重和缓存缩小占用；英伟达 Cascade-3 则让每个 token 只激活约 3B 参数。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261220-glimmer-local.png"
batch: "morning"
cover_style: "concept-3d"
---

# Meta 开放 30B：百万词元装进 32 GB？

本地编程助手读文件、看报错截图、反复跑测试，一轮还没结束，日志已经滚了几屏。Meta 给 Muse Glimmer 1.5 抛出一个数字：用 4-bit KV 缓存，32 GB 内存能容纳约百万 token 的上下文。英伟达同期交付另一个约 30B 的模型，每个 token 只激活约 3B 参数。两家的数字在讲不同的事。

## 要点速览

- Glimmer 1.5 是约 30B 参数的稠密模型，可读图片和视频，输出文本；Meta 按 Apache 2.0 开放权重，提供 INT4、NVFP4 两种量化版本。
- 32 GB 对应 Meta 的 4-bit KV 缓存条件，不是任意运行时、任意显卡都能承载百万 token 的保证。
- Cascade-3 总参数约 30B，每个 token 激活约 3B；1,048,576 token 是模型卡的配置上限，不是家用设备实测。
- 74.1 是 Meta 自测的 DeepSWE v1.1 成绩；独立评测 Artificial Analysis 的 v5.1 指数 31 属于另一套测试，两数不能横比。

## 同一套架构，Meta 重练了一次

Glimmer 1.5 沿用 1.0 架构重新训练。它能把图像和视频作为输入，输出仍是文本。编程场景里，这让助手有机会把一张界面截图和对应的代码一起读，而不用人先把布局问题翻译成一长段提示。

开放权重和本地运行也不是一回事。前者指 Meta 给出模型文件和许可；后者还要看设备、推理后端能加载哪种格式。Meta 给了全精度权重，也提供 INT4 和 NVFP4，方便支持相应格式的后端少搬一些权重数据。官方模型卡还能看到地区可用性提示。

### 先装权重，再给正在读的东西留空间

把 300 亿个参数按每个 4 bit 粗算，仅权重就是约 15 GB（十进制）。这是估算，不是下载文件的精确大小或跑起来的峰值：量化还有额外数据，运行时也会占内存，部分组件未必按同样精度存储。

KV 缓存是另外一块。生成下一个 token 时，模型可以复用此前 token 的键和值，不必把整段历史重新算一遍。历史越长，缓存通常越大。把权重压到四位，不会自动把 KV 缓存一起压到四位。

![Glimmer 1.5 两种四位权重格式的部署参数表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/glimmer-quantization.png)

*图片来源：Meta AI Research，2026-12-18。*

Meta 的 32 GB 说法针对采用 4-bit KV 缓存的部署。技术文另举了 24 GiB 显卡的例子：可容纳 512K 上下文；如果把视觉编码器交给 CPU，才可到 1M。表里的内存数字还排除了运行时计算和激活缓冲。

读这组数字时，整机 RAM、统一内存和独立显存不能混用。模型装得下，也不代表输入一交就会有回应：读入大片代码要等多久，之后每秒能生成几个 token，是两回事。

![Glimmer 1.5 在不同设备上的预填充和解码吞吐曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/glimmer-throughput.png)

*图片来源：Meta AI Research，2026-12-18。*

官方设备图把预填充和解码分开报，批次大小为 1。预填充大致决定把长提示交给模型后要等多久，解码则影响接下来文字冒出来的速度。长上下文很有用，但把一整个仓库原样塞进去，不一定比先交给模型相关文件更省时间。

## 英伟达的 3B，省的是每一步要算的部分

Nemotron-Labs Cascade-3 也有约 30B 总参数，用的是混合专家架构（MoE）。路由按 token 选择一部分专家来处理，约 3B 激活参数描述的是一步动用的量，而不是仓库里只放了 3B 权重。

| 指标 | Meta Glimmer 1.5 | NVIDIA Cascade-3 |
| --- | --- | --- |
| 参数 | 约 30B，稠密 | 约 30B 总量，约 3B 激活，MoE |
| 本次公开文件 | 全精度、INT4、NVFP4 | 首批权重含 13 个 safetensors 分片 |
| 长上下文口径 | 32 GB 为带 4-bit KV 缓存的部署说法 | 1,048,576 token 为模型配置上限 |
| 权重许可 | Apache 2.0 | OpenMDW 1.1 |

英伟达官方仓库首个含权重的版本于北京时间 12 月 19 日 07:14 入库。13 个文件是同一组权重的分片，不是 13 个可以任选其一的小模型。研究文章页面标的是 12 月 18 日，和权重进仓是各自独立的时间点。

![英伟达模型卡上 Cascade-3 的八项智能体编程测试柱状图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/cascade-3-results.png)

*图片来源：英伟达 Hugging Face 模型卡，2026-12-19。*

当输入把 token 路由给不同专家，推理引擎仍得拿到相应权重。权重摆在显存里、留在系统内存里，或者在两者之间搬运，都会影响实际表现。激活量小可以减少计算，但不能拿「30 除以 3」推导出十倍速度或十分之一内存。

## 74.1 和 31，回答的是两种问题

Meta 的 DeepSWE v1.1 自测里，Glimmer 1.5 的 xhigh 档是 74.1，Glimmer 1.0 的 high 档是 4.4。两者推理强度不同，分差不能全归给版本升级，也不能当成换个编辑器和工具组合就能复制的成绩。

![Meta 发布的 Glimmer 1.5 模型评测表，含 DeepSWE v1.1](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/glimmer-benchmarks.png)

*图片来源：Meta AI Research，2026-12-18。*

Artificial Analysis 另给 Glimmer 1.5 xhigh 的 Intelligence Index v5.1 打了 31 分。它是综合指数，不是 DeepSWE 分数；Meta 技术文另外引过该指数的 v5.0.2，也不能和 v5.1 直接相减。英伟达的研究图同样有自己的对照对象与测试设置，这里不据此给两款模型排位。

实际使用更像连续几轮的小活：找一个回归原因，读两份日志，改一个函数，再根据测试输出继续修。量化格式能不能被现有后端加载、每轮需要读多少文件，比先选一个最大的上下文数字更直接。等记录真装不下了，再把缓存和上下文预算往上调。

本地编程模型的两条路径由此分开：Glimmer 1.5 先把权重和长会话压进可用内存，Cascade-3 则让每个 token 少动用一部分模型；「同为 30B」没有替任何一方回答跑得多快。

## 来源

- [Meta AI Research 发布与部署图表](https://research.meta.ai/blog/muse-glimmer-1-5)
- [Meta 官方模型卡](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [Artificial Analysis 独立评测](https://artificialanalysis.ai/models/muse-glimmer-1-5)
- [英伟达研究文章](https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/)
- [英伟达模型卡与研究图](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B)
- [英伟达首个权重提交](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B/commit/6598d93a669a652e2bf48e651adb8e2e45bd227c)
