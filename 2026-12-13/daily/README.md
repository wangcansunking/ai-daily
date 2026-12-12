---
title: "英伟达供整柜留产权，谷歌仿真压低31%线路过载 | AI 日报 | 2026-12-13"
date: "2026-12-13"
weekday: "星期日"
slug: "ai-daily-2026-12-13"
category: "ai-daily"
description: "六条 AI 要闻和五个 GitHub 日榜项目，覆盖区域云整机、输电调度和实时音视频。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261213-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 英伟达供整柜留产权，谷歌仿真压低31%线路过载 | AI 日报 | 2026-12-13

英伟达想把 Vera Rubin 整柜送进区域云机房，设备产权却继续握在自己手里。Google DeepMind 则把注意力移出机房，瞄准一张已经有电、却送不到负荷端的输电网。今天还有两条国内音视频更新，一家负责让模型边看边答，一家让数字人边说边动。

## 要点速览

- 英伟达拟调整区域云供货方式，Vera Rubin 将以集成整机交付。
- DeepMind 在两张合成电网上分别压低 31% 和 21% 的线路总过载。
- 智源与北大推出流式视频模型，商汤公开实时数字人的推理代码。
- GitHub 日榜选出 5 个项目，覆盖自托管 AI 工作台、Windows 任务管理和智能体运行框架。

## 大厂与前沿模型

### 英伟达要供 Vera Rubin 整机，并把产权留在手里

黄仁勋在 12 月 10 日的书面陈述中提出，向区域云服务商供应完整集成系统，并保留覆盖设备使用寿命的所有权。英伟达计划从 Vera Rubin 开始采用这套框架，还会要求相关云厂商披露终端用户。供货范围、租金和首批客户仍待具体合同揭晓。

Vera Rubin NVL72 把 72 颗 GPU 和 36 颗 CPU 组合成一个机柜级计算系统。整柜能否变成可租用的算力，还取决于机房接入、调试与故障替换。新供货模式下，区域云最值钱的资产可能会更偏向它在当地掌握的电力、机房和客户。

![Vera Rubin NVL72 机柜](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-rubin-rack.jpg)

*图片来源：NVIDIA Vera Rubin AI Factory 参考架构（查阅），2026-12-13。*

### DeepMind 给电网绕开堵点，仿真压低 31% 过载

两种 CANOS 模型都在找输电余量。CANOS-PST 调整移相变压器，在含 29 台这类设备的仿真中把线路总过载压低 31%。CANOS-Switch 找变电站的开关组合，在含 15 个开关的另一张网上做到了 21%，快速近似算法为 10%。

模型在仿真里用毫秒级时间生成方案。现实里更吸引人的用途是把大量风光出力、负荷和设备状态组合放进离线推演，帮调度和规划团队多看几条可选路径。DeepMind 仍把与现场运行的比较列为部署前的工作。

![电网仿真中不同规模网络的求解耗时](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-canos-speed.jpg)

*图片来源：Google DeepMind CANOS-PST 论文图 3，2026-12-11。*

### Anthropic 把下一款前沿模型的预训练推迟到 1 月

Anthropic 把内部新模型带来的自动化 AI 研发风险评级调为「不确定」，并披露下一款前沿模型预训练推迟到 1 月，小规模研发、实验性预训练和既有模型后训练继续。1 月是训练计划的节点，离公开发版还隔着后续开发。

真正改变节奏的是公司说部分模型已能独立完成足以投入生产的改进。自动化研发能让局部实验跑得更快，Anthropic 也因此把更强模型进入能力研究流程的速度当成一项需要主动决定的事。

### Zyphra 的 88 亿参数模型，一次前向既起草又确认

ZAYA1.5-8B-Diffusion 用扩散式草拟配合自回归确认。厂商在单张 B200 上报告单请求解码约 1,200 token/s，SWE-bench Verified 为 61.1%。前者是指定硬件的解码数字，后者来自厂商同一评测框架下的对比。

它让小模型的价值有了更具体的比较方式。同一套权重起草和确认，省下了单独挂一个草稿模型的负担。但拉长输入、接入工具或换硬件后，用户感受到的是整个工作流耗时，不能从解码速度直接推过去。

## 🇨🇳 国内 AI 观察

### 智源与北大让模型边看边答

StreamDLM 面向正在播放的视频流，收到新画面后判断什么时候该回应，再按块生成文字。项目页展示了中文和英文的流式实例，也列出 4B 和 8B 模型对多套流式基准的比较。

普通视频问答通常等片段传完才开始回答。直播字幕辅助或教学演示希望在事件发生时就提示，同时还得避免模型一见新画面便抢答。StreamDLM 把是否开口也作为需要学习的能力。

![StreamDLM 实时视频理解管线（Pipeline）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-stream-pipeline.jpg)

*图片来源：智源与北京大学 StreamDLM 项目页（查阅），2026-12-13。*

### 商汤开放实时数字人的推理代码

SenseNova-Realita V1.0 公开了推理代码和权重。项目报告 768p 使用 8 张 RTX 5090 达到约 25 帧/秒，544p 可用 4 张卡达到实时。这里是厂商离线性能数据，分辨率和显卡数量都影响结论。

这个模型把流式音频与画面生成接到一起，交互时还能更新动作指令。团队可以把现有对话逻辑与数字人渲染部分分开选型。想做直播的人还要把文本生成、传输和播放器缓冲算进整条链路。

## 📦 GitHub Trending

榜位与星数取自 12 月 13 日北京时间早班的 GitHub 当日榜快照。全站、Rust、TypeScript 和 Python 各自排名。

| 仓库 | 日榜 | 星标与今日新增 |
| --- | --- | --- |
| CopilotKit/OpenBot | 全站第 8 | 15,491 · +223 |
| Ray-lea/Argus | Rust 第 4 | 15,927 · +1,408 |
| harry0703/MangoDisk | Rust 第 3 | 6,990 · +51 |
| Prism-Shadow/penguin-harness | TypeScript 第 6 | 3,815 · +210 |
| anthropics/claude-quickstarts | Python 第 10 | 22,442 · +57 |

- **OpenBot** 提供可自托管的 AI 工作台，模型和智能体可以分别接入，适合已有内部服务又想加一个团队入口的开发组。
- **Argus** 把 Windows 的进程和资源信息放到一个任务管理界面，排查本地推理到底卡在进程还是资源占用时尤其顺手。
- **MangoDisk** 把空间分析和清理放进一个跨平台客户端，适合先找出工作目录里大块缓存占在哪里。
- **PenguinHarness** 提供智能体运行框架和桌面入口，想研究智能体怎样组织工具与工作流，可以从文档和示例入手。
- **Claude Quickstarts** 给 Claude API 准备了客服和财务分析等样例，适合从能运行的应用看请求和界面怎么接起来。

![Argus 窗口中的 Windows 进程和资源统计](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-argus.jpg)

*图片来源：Ray-lea/Argus 仓库 README（查阅），2026-12-13。*

从整柜交付到电网调度，再到直播里的毫秒与帧率，今天多条新闻的共同难题是把一项技术接进现有系统后，仍能稳定运转。

## 来源

- [黄仁勋书面陈述](https://punchbowl.news/wp-content/uploads/2026.12.10-Statement-of-Jensen-Huang.pdf) · [NVIDIA 参考架构](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)
- [Google DeepMind 电网公告](https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion/) · [CANOS-PST 论文](https://arxiv.org/html/2612.08029v1)
- [Anthropic 风险评估更新](https://www.anthropic.com/news/risk-report-updates) · [Zyphra 官方模型卡](https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion)
- [StreamDLM 项目页](https://streamdlm.github.io/) · [新京报发布报道](https://www.bjnews.com.cn/detail/1796981084129897.html) · [SenseNova-Realita 官方仓库](https://github.com/OpenSenseNova/SenseNova-Realita)
- [GitHub Trending 全站](https://github.com/trending) · [Rust](https://github.com/trending/rust) · [TypeScript](https://github.com/trending/typescript) · [Python](https://github.com/trending/python)
- [OpenBot](https://github.com/CopilotKit/OpenBot) · [Argus](https://github.com/Ray-lea/Argus) · [MangoDisk](https://github.com/harry0703/MangoDisk) · [PenguinHarness](https://github.com/Prism-Shadow/penguin-harness) · [Claude Quickstarts](https://github.com/anthropics/claude-quickstarts)
