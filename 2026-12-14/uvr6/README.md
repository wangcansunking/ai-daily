---
title: "UVR6 登上 Python 日榜：一首歌，本地拆出 4 条音轨"
date: "2026-12-14"
weekday: "星期一"
slug: "uvr6"
category: "github-trending"
description: "从人声伴奏到四轨试听，拆解 UVR6 的模型选择、结果窗口和加权混合。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261214-uvr6.png"
batch: "noon"
cover_style: "data-visual"
---

# UVR6 登上 Python 日榜：一首歌，本地拆出 4 条音轨

一段鼓点被人声盖住，练琴时想单听贝斯，家里却只有一份混好的立体声文件。Ultimate Vocal Remover 6（UVR6）把这类需求做成了桌面软件：选模型、拆轨、逐轨听，满意了再保存。12 月 14 日午班抓取的 GitHub Python 日榜中，它排第 12，累计 27,762 星，GitHub 显示今天新增 50 星。

## 要点速览

- UVR6 可在本机把混音拆成人声、伴奏，或用相应模型拆成人声、鼓、贝斯和其他四轨。
- 新版加了独立的结果窗口、模型下载中心，以及可调权重的 Ensemble。
- Windows 先行。安装包按显卡路线划分，无受支持显卡可从标准包的 CPU 路径入手。
- 应用代码按 MIT 开源，下载中心各模型沿用各自的许可。

## 从混音里找回能单独听的声部

录音软件里，各乐器往往各有一轨。导出的立体声混音已经把它们叠在一起，分离模型要从这个结果倒推每个声部的近似音频。两轨适合做伴奏或听清人声，四轨适合把节奏组单独拎出来。模型决定输出哪些声部，选择音频文件后还要选对任务。

![UVR6 主窗口的分离设置](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-uvr-ui.png)

*图片来源：Ultimate Vocal Remover 官方 GitHub README 主窗口截图，2026-12-14 查阅。*

这个工具省下的是来回导出的工夫。UVR6 的 Finished Results 窗口允许试听、静音、独奏和调整混合。比如你在练贝斯，先把贝斯独奏，听八小节再把鼓加回来。两轨与四轨生成了不同的中间文件，保存前试听也方便决定哪些文件值得留。

![分轨结果的波形与试听控制](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-uvr-results.jpg)

*图片来源：Ultimate Vocal Remover 官网 UVR6 导览视频约 32 秒，2026-12-14 查阅。*

## 第一次只拿一小段熟歌

1. 打开官方 Releases，对照 README 选择 64 位 Windows 10 或 11 的安装包。标准包面向指定 NVIDIA 系列，也提供 CPU 回退。RTX 50 系列有专用包，AMD Radeon 和 DirectML 也各有对应范围。
2. 用自己持有或获授权的音频起步，挑 20–40 秒里同时有主唱和重鼓的段落。先跑安装包随附的模型，试听你最在意的一轨。
3. 要拆成四轨，去 Download Center 找明确标注相应输出的模型。用同一个片段再跑一次，保持播放音量接近，依次听主歌、合唱和收尾处的残留。
4. 要给后续剪辑留素材，保存无损音频，并把源文件、模型名和输出轨道放在同一个工程目录。以后更换模型时，仍可对着同一段素材比较。

| 手头的任务 | 从哪条路线开始 |
| --- | --- |
| 做一条练唱伴奏 | 选人声／伴奏两轨，在合唱处听是否还漏出人声 |
| 扒鼓点或贝斯线 | 用四轨模型，分别独奏鼓和贝斯 |
| 想减少某一段里的串音 | 保留单模型结果，再决定要不要混合两个模型 |

![下载中心按模型列出可选条目](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-uvr-models.jpg)

*图片来源：Ultimate Vocal Remover 官网 UVR6 导览视频中的模型下载中心约 60 秒，2026-12-14 查阅。*

## 模型越多，越值得保留单跑结果

下载中心集合了多种网络和社区模型。README 列出的架构有 BS-Roformer、Mel-Band Roformer、SCNet、Demucs 和 MDX-Net 等。真正的选择要回到音源。密集和声、拖得很久的混响、鼓和人声在同一拍起音，都容易让单独试听的一轨出现串音或发虚。

UVR6 的 Ensemble 能让几个模型处理同一素材，再按权重混合分离结果。可以想象两版伴奏：一版去人声更干净，但镲片尾音破碎，另一版保住镲片，却带出少量主唱。如果混合算法选 Average，可以在模型列表里右键打开 Model Weights，权重范围为 1–10。先留着两份单跑结果，混合后再循环听那一拍，才知道改善的是哪一处。

![Ensemble 选择模型的界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-uvr-ensemble.jpg)

*图片来源：Ultimate Vocal Remover 官网 UVR6 导览视频约 45 秒，2026-12-14 查阅。*

在整张专辑上跑多模型，时间和中间文件会跟着增加。先截取代表片段，能把精力放回真正听得出来的区别。做伴奏时听原本最拥挤的副歌，想抠鼓时听镲片衰减，做采样时听剪切边界，别只挑模型表现最好的一句。

Windows 版本还提供命令行入口 UVR_CLI.exe。对偶尔处理几首歌的人，桌面的试听窗口更直接。等你找到合适的模型、输出格式和目录组织方式，再把重复处理交给脚本，批量导出的文件也更容易回到同一套剪辑流程。

分出来的轨道适合做草稿、练习和素材整理。它们是模型从混音估出的声部，原工程里的录音细节有时已经埋在重叠的声音里。用分离后的人声当作定稿之前，可以用耳机听辅音起始处、呼吸声和句尾混响，这些位置往往比响亮的主句更容易听出破损。

输出用途也会改变你对结果的要求。练唱时，一点轻微的人声残留可能无关紧要。拿去重新混音时，残留声可能在压缩或均衡之后被放大。用最终要听的音量做一次试听比只盯波形更直接。拿成品对外发布还要分别考虑原曲使用权和模型许可。

如果同一首歌要用于练唱和剪辑，可以保留两个导出目录。练唱版保留稍厚的伴奏，剪辑版则把需要重排的鼓与低音单独导出。把源文件截点、模型和参数写在一个小文本里，隔一周再换架构，仍能听见变化来自哪里。

UVR6 最值得试的一步，是把一段熟悉的混音拆开，在保存前真正听一遍每条轨道。

## 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python?since=daily)
- [Ultimate Vocal Remover 官方仓库及功能说明](https://github.com/Anjok07/ultimatevocalremovergui)
- [UVR6 功能手册与权重说明](https://github.com/Anjok07/ultimatevocalremovergui/blob/master/docs/FEATURES.md)
- [UVR 官方发行页](https://github.com/Anjok07/ultimatevocalremovergui/releases)
- [Ultimate Vocal Remover 官网与导览](https://ultimatevocalremover.com/)
