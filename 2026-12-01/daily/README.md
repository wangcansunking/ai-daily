---
title: "英伟达再建 20 万卡算力网，Anthropic 将预训练推迟至少 6 周 | AI 日报 | 2026-12-01"
date: "2026-12-01"
weekday: "星期二"
slug: "ai-daily-2026-12-01"
category: "ai-daily"
description: "英伟达联手四家运营商扩建算力，Anthropic 推迟下一代预训练，另有国内新品和五个 GitHub 日榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-01.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 英伟达再建 20 万卡算力网，Anthropic 将预训练推迟至少 6 周 | AI 日报 | 2026-12-01

英伟达公布了一项横跨四家运营商、超过 20 万张 GPU 的建设计划。另一边，Anthropic 把下一代模型的预训练至少推迟六周。算力工厂抢着施工，模型实验室主动挪动日程，同一个早晨，两条消息都在讲时间。

## 要点速览

- 英伟达披露以色列算力建设计划，Blackwell 与 Rubin 将分批上线至 2030 年。
- Anthropic 将下一代模型预训练从 11 月推迟到最早次年 1 月。
- Mistral 开放 12.4 亿参数检索模型，一句描述可以搜图，也可以找视频。
- 腾讯把语音助手带到桌面，优必选让人形机器人瞄准工厂工位。

## 英伟达联手四家伙伴，建设逾 20 万卡算力网

11 月 30 日，英伟达公布 Crusoe、Highrise AI、Nebius 和 SDS AI 在以色列的扩建计划。四家运营商合计部署逾 20 万张 Blackwell 和 Rubin GPU，按阶段上线至 2030 年。

最具体的里程碑来自 SDS AI。它计划在 2027 年新增 30,240 张 Rubin，预计到 2029 年分阶段扩至 10 万张。Nebius 则披露逾 200 兆瓦签约容量。两家的跨机柜网络也走了不同路线，前者选以太网，后者选 InfiniBand。真正拿到一批能同时跑大模型的机器，还要等供电、冷却和网络一起就绪。

![英伟达以色列生态活动（NVIDIA ecosystem event）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/nv-event.jpg)

*图片来源：NVIDIA Newsroom 以色列生态活动现场照片，2026-11-30。*

## Anthropic 把下一代模型预训练至少推迟六周

Anthropic CEO Dario Amodei 在 11 月 30 日公开的文章中说，公司把下一代模型的预训练从 11 月移到最早次年 1 月，主要给模型权重保护和对齐工作多留一些时间。小规模内部研发仍在继续。这是训练排期的变化，文章没有给出下一代模型公开上市的时间。

公司还打算试行 14 天等待期。每次完成推进能力前沿的模型训练后，等待 14 天才把它用于提升后续模型能力的研究。这个安排针对模型参与下一代研发的节奏，和日常使用 Claude 的产品更新是两条时间线。

## Mistral 新模型让一句话搜到视频

Clipstral 于 11 月 30 日发布，有 12.4 亿参数。它把图片、视频片段和多语言文字变成能互相比对的向量。图库里文件名乱成一团时，仍然可以敲入“逆光下骑过桥的人”，从画面里找候选镜头。权重和推理代码按 Apache 2.0 开放。

Mistral 自测里，Clipstral 的图像和视频检索在 40 亿参数以内开权重对照组表现领先，较大的 Qwen3-VL-Embedding 在部分项目仍领跑。真要用在媒体库里，索引里保留时间码很重要，搜出片段之后才能直接跳回素材。

![Clipstral 共享向量空间（shared embedding space）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/clip-space.jpg)

*图片来源：Mistral 官方公告，多模态嵌入空间示意图，2026-11-30。*

## Apple 前芯片团队再创业，Arm 拟入局

主攻 AI 数据中心 CPU 的 Nuvacore 说，正敲定逾 2 亿美元 A 轮，目标估值超 22 亿美元，Coatue 领投，Arm 拟参与。创始团队有 Apple 和 Nuvia 背景。这轮钱瞄准的是下一代 CPU 的研发。

生成模型的大量矩阵计算在加速器上跑，但代理还会调用工具、执行程序、处理并发请求。这些环节也需要主机 CPU，数据中心里的竞争因此延伸到了 GPU 周围。融资公告给出了方向，实际芯片的性能和交付进度仍需等待。

## 🇨🇳 国内 AI 观察

### 腾讯 Chatterfly 上线，从口述速记走到写作指令

11 月 30 日，腾讯发布 Chatterfly。它能整理口头语、按语境转写专业术语，也能处理查询、写稿和改写指令。桌面端的有趣之处在全局快捷键，用户留在当前窗口里，就可以把临时想到的内容说出来。

口述原话和口述意图是两种不同需求。要快速发一段项目更新，整理成书面语往往更有用。要保留采访对象的原意，逐字稿和编辑稿就值得分开保存。发布后这个产品能走多远，要看它在两种工作流之间切换得有多顺。

![Chatterfly 语音转写界面示例（Tencent Chatterfly）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/tencent-extra.jpg)

*图片来源：快科技 Chatterfly 上线报道，语音识别产品示例，2026-11-30。*

### 优必选 Walker S3 亮相，30 秒热换电瞄准工厂

优必选于 11 月 29 日推出工业人形机器人 Walker S3，11 月 30 日有进一步报道。按公司披露，整机重 59.3 公斤，拥有 51 个自由度，行走最高每秒 2 米，作业最长可达 8 小时，双电池支持约 30 秒热插拔。

它面向分拣、搬运、上下料和质检。热换电对应的是工厂很具体的需求，电用完时尽量少打断工位节拍。这里的速度和续航是厂商公布的规格，进入具体产线后的稳定产出，还得看现场任务和持续运行数据。

## 📦 GitHub Trending｜5 个值得点开的真实上榜项目

以下是北京时间 12 月 1 日早间抓取的 GitHub 官方语言日榜。新增为页面显示的 stars today，各语言榜独立排名。

| 项目 | 语言榜 · 星标（今日新增） | 值得打开的理由 |
| --- | --- | --- |
| AnyPS5 | C++ 第 2 · 63,417（+158） | 研究把 PS5 可执行程序移植到 Linux 和 Windows 的工具。 |
| awesome-mac | Swift 第 6 · 119,918（+93） | 分门别类收录 Mac 软件，适合一次性找齐日常开发工具。 |
| LiberNT | C 第 4 · 2,453（+67） | 从系统层探索 Windows 兼容性的开源操作系统。 |
| CLI Agent Orchestrator | Python 第 14 · 1,782（+34） | 让 Claude Code、Kiro 和 Codex 等编码 CLI 在独立 tmux 会话中协同工作。 |
| Apache Airflow | Python 第 10 · 47,764（+23） | 把数据工作流写成可调度的依赖图，保留每次任务运行记录。 |

**一句话总结**　今天从机柜到桌面都有新动作，最抢眼的两只时钟，一只走到 2030 年，一只把下一代模型推到了 1 月。

## 来源

- [英伟达：以色列 AI 基础设施公告](https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout)
- [Dario Amodei：下一代模型的训练安排](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)
- [Axios：Anthropic 调整训练日程](https://www.axios.com/2026/11/30/amodei-new-essay-pacing-ai-delay)
- [Mistral：Clipstral 发布](https://mistral.ai/news/mistral-multimodal-embed/)
- [Nuvacore：A 轮融资公告](https://nuvacore.ai/news/nuvacore-to-raise-over-200-million-to-redefine-cpu-performance-for-the-ai-era)
- [腾讯 Chatterfly 官网](https://chatterfly.tencent.com/)
- [快科技：Chatterfly 上线与产品图](https://news.mydrivers.com/1/1169/1169591.htm)
- [东方财富：优必选 Walker S3 披露规格](https://finance.eastmoney.com/a/202611303942625865.html)
- [GitHub C++ 日榜](https://github.com/trending/cpp) · [AnyPS5](https://github.com/boykopovar/AnyPS5)
- [GitHub Swift 日榜](https://github.com/trending/swift) · [awesome-mac](https://github.com/jaywcjlove/awesome-mac)
- [GitHub C 日榜](https://github.com/trending/c) · [LiberNT](https://github.com/LiberNT/LiberNT)
- [GitHub Python 日榜](https://github.com/trending/python) · [CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator) · [Apache Airflow](https://github.com/apache/airflow)
