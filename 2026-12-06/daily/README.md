---
title: "OpenAI与Anthropic确认密码弱点，谷歌医疗模型上手机 | AI 日报 | 2026-12-06"
date: "2026-12-06"
weekday: "星期日"
slug: "ai-daily-2026-12-06"
category: "ai-daily"
description: "六条要闻与五款 GitHub 日榜项目，涵盖两家实验室的密码学披露与 ARC 赛事新纪录。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-06.png"
batch: "morning"
cover_style: "magazine-collage"
---

# OpenAI与Anthropic确认密码弱点，谷歌医疗模型上手机 | AI 日报 | 2026-12-06

OpenAI 和 Anthropic 同一天确认，两家研究人员都在测试未发布模型时，发现了保护互联网的部分密码技术的弱点。另一头，Google 把医疗模型做出了约 4–5 GB 内存的移动版，国内的 MiniCPM5 则把 150 亿参数模型跑进了手机。

## 要点速览

- OpenAI 与 Anthropic 把自家系统的后量子密码迁移提前到 2027 年上半年。
- Anthropic 公开 Claude 训练曲线。三款 Sonnet 的预训练损失几乎相同，能力指数却相差 10 分。
- ARC-AGI-2 私有赛题四队超过 85%，冠军达到 91.25%。
- Google MedGemma 2 和 OpenBMB MiniCPM5 各自给出了移动端路线。

## 大厂与前沿

### 1. 两家 AI 实验室各自发现密码弱点

OpenAI 和 Anthropic 在美国时间 12 月 5 日联合披露，两家在测试未发布模型时，分别发现了现有密码技术中原本就存在的数学弱点。两家公司将内部系统迁移到后量子标准的计划提前到 2027 年上半年，关键系统再往前赶。

两家公司表示这批发现不影响 NIST 现行后量子标准。NIST 此前也表示仍对现行标准有信心。AI 参与的研究已经改变了迁移节奏。对做基础设施的人来说，最具体的变化是原本按年算的迁移窗口开始缩短。

### 2. Claude 把训练曲线摊开，三代 Sonnet 拉开 10 分

Anthropic 联合创始人 Jared Kaplan 公开了从 Claude 1 延伸到未发布内部模型的预训练损失曲线。Claude 3.5、3.6 和 3.7 Sonnet 的预训练损失接近，自家综合能力指数却从 130 到 133，再到 140。

预训练损失能告诉研究者模型预测文本有多准，后续强化学习带来的能力跃升则可能从这根线上溜过去。两家各自用不同代码库度量，图中曲线的绝对高度也不能直接拿来给 Claude 和 GPT 排位。

### 3. Google 医疗模型换打法，约 4–5 GB 就能做移动原型

Google 于 12 月 3 日发布基于 Gemma 4 的 MedGemma 2，自带工具调用和证据引用能力，能为下游应用生成病历查询、整理返回内容。E4B 混合精度版本推理约占 4–5 GB 内存，26B MoE 的 16 位版约占 58 GB。

Google 在虚拟病历基准上报告，E4B 相较同规格 Gemma 4 的任务成功率相对提高 9%。低内存数字是部署规格，准确率是基准结果。Google 把权重定位为开发起点，输出不能直接用于诊断或治疗决策。

![MedGemma 2 多模态与工具能力](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/medgemma-overview.png)

*图片来源：Google Research MedGemma 2 发布图，2026-12-03。*

### 4. 给 Dot 订了个提醒，它把已知下界推到 633

一位研究者原本只让 OpenAI Dot 追踪感兴趣的数学问题。按他的记录，Dot 12 月 4 日主动回报，在已知的 630 个码字基础上构造出 633 个，给出常重量码问题 A(32,12,15) 的下界，作者重建后复现了这一结果。这是一个可复现的下界实例，纪录可能继续变化。

这个故事给常驻助理提供了一个具体例子：跟踪一条新结果，顺手做出一次计算，再把证据带回来。作者也说，持久聊天里很难排除早期提示对这次行为的影响。

![Dot 主动发送数学构造结果](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/dot-ui.png)

*图片来源：William Echols 的 Dot 对话，2026-12-04。*

### 5. ARC-AGI-2 从 24.03% 到 91.25%，一年换了张榜

ARC Prize 官方公布，四队在 ARC-AGI-2 私有评测中越过 85% 门槛。Yi-Chia Chen @ Fields Model 拿到 91.25%，上届私有榜冠军为 24.03%。这届参赛方案受 Kaggle 算力限制，且不能联网。

交互式的 ARC-AGI-3 赛道则由 Tufa Labs 以 72.56% 拿下第一。团队让系统先写出游戏模拟器，在模拟环境试动作，再决定实际走哪一步。冠军方案已开放，榜单背后多了一套可研究的实现。

![ARC 历代评测得分变化](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/arc-saturation.png)

*图片来源：ARC Prize 赛事结果，2026-12-04。*

## 🇨🇳 国内 AI 观察

### 6. MiniCPM5：150 亿参数上手机，约 3 GB 时解码 30 token/s

OpenBMB 的 MiniCPM5-15B-A2.5B 每 token 激活 25 亿参数。团队报告在 iPhone 18 Pro Max 上，不限制内存时解码可达 52 token/s，约 3 GB 运行内存时达到 30 token/s。

这些数字统计生成阶段，长材料进入模型的等待还要另算。对想把读取本地文件、压缩笔记之类任务留在设备上的开发者来说，新的权重和运行时选择比单一最高速度更值得关注。

![MiniCPM5 官方能力雷达](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/minicpm5-bench.png)

*图片来源：OpenBMB 模型卡能力雷达图（PNG 转制），2026-12-04。*

## 📦 GitHub Trending 五款项目

榜位和星标来自北京时间 12 月 6 日早间 GitHub 全语言日榜快照。增量沿用榜页的 stars today 口径。

| 日榜位次 | 仓库 | 总星标 / 榜面新增 |
| --- | --- | --- |
| 3 | [unslothai/unsloth](https://github.com/unslothai/unsloth) | 81,161 / +175 |
| 5 | [bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) | 91,278 / +309 |
| 6 | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 51,908 / +787 |
| 11 | [figma/mcp-server-guide](https://github.com/figma/mcp-server-guide) | 2,369 / +36 |
| 14 | [ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) | 3,234 / +156 |

**Unsloth** 把本地跑模型和微调放进同一套入口，兼顾 GGUF、MLX 等生态。适合先把模型跑起来，再决定是否收集数据做微调。

**Bitcoin Core** 是比特币节点实现的集成仓库。做协议、节点或钱包软件的开发者，可以把它当作阅读实现与测试的入口。

**Strata** 把消费级设备上的模型部署包成一个安装入口，覆盖 Windows、Linux 和 macOS。它在这五个项目里榜面新增最高，项目宣称的硬件覆盖与具体模型的运行速度要分开理解。

**Figma MCP Server Guide** 面向想把设计上下文带进开发工具的人。它是一份官方接入指南，适合已经有设计稿、正在评估 MCP 接入方式的团队。

**wacrm** 把 WhatsApp 的共享收件箱、联系人和销售流程放在一个可自托管模板里，适合想给现有消息渠道做团队协作台的开发者。

今天的新进展横跨两端：前沿实验室把模型发现带到行业基础设施，端侧团队则开始让手机承担更重的推理工作。

## 来源

- [OpenAI 与 Anthropic 联合披露](https://openai.com/index/joint-statement-recent-advances-cryptography/)
- [NIST 对后量子标准的说明](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
- [Anthropic 预训练损失和能力曲线](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)
- [Google Research MedGemma 2 发布](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)
- [Dot 用户的第一手记录](https://echo.ls/dots-cwc/)
- [ARC Prize 2026 官方结果](https://arcprize.org/blog/arc-prize-2026-results-analysis)
- [OpenBMB 模型卡](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B)
- [GitHub Trending 全语言日榜](https://github.com/trending)
