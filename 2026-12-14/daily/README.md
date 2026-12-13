---
title: "昇腾解码冲到8倍，谷歌让100个AI住进小镇 | AI 日报 | 2026-12-14"
date: "2026-12-14"
weekday: "星期一"
slug: "ai-daily-2026-12-14"
category: "ai-daily"
description: "六条 AI 要闻和五个 GitHub 日榜项目，覆盖昇腾算力、模型角色、实时语音与机器人。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261214-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 昇腾解码冲到8倍，谷歌让100个AI住进小镇 | AI 日报 | 2026-12-14

MiniMax 把昇腾长上下文实验中的解码吞吐推到对照的 8 倍，谷歌则把 100 个 AI 角色放进同一座虚拟小镇。这个周末，两条线都走到了比演示更有意思的地方：模型能跑多久、同时接多少活，以及遇到意外后还记不记得之前发生的事。

## 要点速览

- 华为大会上，MiniMax、Kimi 和中国电信分别晒出推理、适配和训练进展。
- Google DeepMind 比较 5 个模型在约 12.5 个虚拟日里的表现，决策流程会改变角色受挫后的轨迹。
- Gemini Live 开始让键盘和语音共处，宇树把机器人动作接进通用模型的技能框架。
- GitHub 日榜里，HyperFrames 单日收下 2142 星，用 HTML 做能逐帧改的视频。

## 大厂要闻

### 1. 华为昇腾给 MiniMax M4 提速，解码吞吐冲到 8 倍

12 月 12 日的昇腾开源软件大会上，MiniMax 介绍了与昇腾合做的两项推理优化。

据会后现场报道，M4 的单 token KV 缓存容量压到对照的约四分之一，预填充吞吐达到 4.48 倍，解码达到 8 倍。实验数值对应联合优化方案，实际对话还有排队、网络和工具耗时。

![昇腾大会 MiniMax M4 长上下文与算子联合优化演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-ascend-5.jpg)

*图片来源：IT之家昇腾大会 MiniMax 演示现场，2026-12-13。*

同场的 Kimi K3.1 Pro 已在昇腾超节点完成首日适配及 LoRA 微调验证。

中国电信则介绍 Xing4.1-Preview 的训练经验，模型卡列出 8192 张昇腾 910C 和 2850 亿总参数。

三组结果分别在回答长文本能接多少、模型能否跟上发布节奏、集群能否撑起大规模预训练。

### 2. DeepMind 用 5 个模型演一座小镇，居民失业后走出 3 种轨迹

Concordia Island 让 100 个角色在虚拟社区生活约 12.5 天。

研究者用 5 个基座搭配 3 种决策逻辑，在第 6 天安排裁员等事件，再追踪居民后面的行为和量表回答。

Gemma 4 在带情绪评估与记忆回路的 ESA 配置下，失业组满意度从 4.3 降至 1.25，到第 11 天仍低于 2.1。

![三种决策逻辑下 Gemma 4 的失业和遭抢生活满意度曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-island-2.jpg)

*图片来源：Google DeepMind 等《Concordia Island》论文图 2，2026-12-10。*

同一个模型换成直接作答的决策流程，曲线更容易弹回原位。复杂流程也会让角色反复沉浸在某件事里，比如持续盯着邻居。研究记录的是模型扮演角色的行为。

写长程 NPC 或做多智能体模拟时，值得关注的是第十天模拟出来的性格与第一天还有多少联系。

### 3. Gemini Live 语音开着，也能打字插一句

9to5Google 在 12 月 12 日报道了 Gemini Live 新界面的推送。

按照这次展示，用户可以在语音对话中敲下问题，Gemini 会把回复读出来，也可以继续用语音打断它。Google 在 I/O 已介绍过把 Live 融进聊天，这次有了可见的新版界面。

![Gemini Live 新版语音对话和键盘同屏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-gemini-live.jpg)

*图片来源：9to5Google Gemini Live 新版界面截图，2026-12-12。*

最实际的使用场景是说话说到一半，需要补个机票编号、地址或者外文人名。键盘能把这些信息打准，接下来仍可用语音追问。报道记录的是逐步推送，账号和设备上的到达时间可能不同。

### 4. Claude 聊了 49 万人，拿到一份大样本的用户心声

Anthropic Institute 发布的访谈覆盖 180 个国家的 490,074 名参与者，每次约 15 分钟。

Claude 扮演采访者，围绕人们希望 AI 帮什么、哪些决定想继续自己做，以及使用时曾遇到哪些问题展开。规模的价值在于能听见许多较难用固定选项表达的经历。

这些受访者来自自愿参加的 Claude 用户群，不能据此推断整个人口的态度。产品团队可以从中看到用户怎样描述自己的顾虑。

涉及家庭关系或重要决定时，期待得到的支持方式可能和让 AI 起草一封邮件大不相同。

### 5. 剑桥画出 1950 条供应关系，头部模型背后撞上同一批供应商

一项在周末获得关注的剑桥预印本，用公开材料整理出 1386 个实体之间的 1950 条供应关系。

OpenAI、Google 和 Anthropic 等头部开发商重叠使用数据与劳务供应商的程度，高于研究模型按各家连接数量估计的基线。

![剑桥商业数据供应网（Data Supply Network）中头部模型的供应商重叠热力图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-supply-3.jpg)

*图片来源：剑桥大学团队训练数据供应网络论文图 10，2026-12-09。*

研究把 Scale AI、Mercor 等放到供应网络的位置上分析。共享供应商多，一个节点变化就可能波及多家开发商。

论文绘出的是可从公开资料追踪的关系，合同金额、数据独家条款和未公开供应商仍然是图上的空白。

## 🇨🇳 国内 AI 观察

### 6. 宇树开源 RobotSkills，通用模型也能接上真机动作

12 月 11 日，宇树公开 RobotSkills，项目支持把通用模型和实体机器人接到同一套技能框架里。官方演示里，机器人能下棋、画画，也有整理鞋子的例子。

README 把模型、技能库和机器人动作工具分成几层。

技术上的变化是，理解图像与决定下一步可以交给模型，执行具体动作则交给已有机器人接口。新任务可以通过技能描述和工具衔接起来。

演示跑过的任务仍依赖对应硬件和现场条件，桌椅换位置后能不能照常完成，要由实际感知和控制能力决定。

![宇树 Unitree RobotSkills 真机下棋和整理物品演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-unitree-demo.jpg)

*图片来源：宇树 Robotics RobotSkills 官方真机演示，2026-12-11。*

## 📦 GitHub Trending

GitHub Trending 日榜数据截至 12 月 14 日 05:46（北京时间）。

| 仓库 | 日榜位置 | 累计 / 日增 |
| --- | --- | --- |
| HyperFrames | TypeScript 第 6 | 101,915 / +2,142 |
| LibreDesk | 全站第 12 | 4,119 / +247 |
| Awesome LLM Apps | Python 第 8 | 147,984 / +232 |
| llmfit | 全站第 7 | 40,137 / +193 |
| Wan2.2 | Python 第 10 | 19,758 / +117 |

- **HyperFrames** 用 HTML 写画面再渲染视频。想试它，可先从一段带字幕和切镜的短片动手，改文案时保留逐帧调整的空间。
- **LibreDesk** 把邮件、网页聊天和 WhatsApp 工单收进共享收件箱。它用单二进制分发，适合先拿一个客服邮箱跑一遍值班流程。
- **Awesome LLM Apps** 集中放了 100 多个智能体、技能和 RAG 示例。想快速理解一种框架怎样接模型和文档，可挑一个小样例沿着代码读下去。
- **llmfit** 读取本机硬件并筛选可运行模型与量化规格。手里有一张旧显卡时，它能先帮你把明显超出显存的组合划掉。
- **Wan2.2** 是开源视频生成模型系列，仓库给出了文生视频与图生视频入口。有参考图时，可从图生短片起步，先感受运动和主体一致性。

从国产超节点到一张闲置显卡，模型开始进入真实工作流之后，吞吐、记忆、硬件占用这样的细节才会决定它能派上多大用场。

## 来源

- [IT之家昇腾大会现场报道](https://www.ithome.com/1/041/126.htm)
- [星辰 Xing4.1-Preview 模型卡](https://huggingface.co/XingChen-AGI/Xing4.1-Preview)
- [宇树 RobotSkills 官方仓库](https://github.com/unitreerobotics/unitree_robotskills) · [官方真机演示](https://www.youtube.com/watch?v=-fgTYV2K5ZQ)
- [Concordia Island 原始论文](https://arxiv.org/html/2612.16981v1)
- [9to5Google Gemini Live 界面实测](https://9to5google.com/2026/12/12/gemini-live-redesign-type-talk/)
- [Anthropic Institute 用户访谈报告](https://institute.anthropic.com/your-thoughts-on-ai/analysis/what-half-a-million-people-want-from-ai.pdf)
- [剑桥团队训练数据供应网络预印本](https://arxiv.org/abs/2612.15301)
- [GitHub Trending 全站](https://github.com/trending) · [Python 日榜](https://github.com/trending/python) · [TypeScript 日榜](https://github.com/trending/typescript)
- [HyperFrames](https://github.com/heygen-com/hyperframes) · [LibreDesk](https://github.com/abhinavxd/libredesk) · [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps)
- [llmfit](https://github.com/AlexsJones/llmfit) · [Wan2.2](https://github.com/Wan-Video/Wan2.2)
