---
title: "OpenAI反诉苹果，AI硬件打到供应商门口 | AI 日报 | 2026-11-29"
date: "2026-11-29"
weekday: "星期日"
slug: "ai-daily-2026-11-29"
category: "ai-daily"
description: "OpenAI反诉苹果，台积电展示A14设计套件，微信开放5款电商视觉模型，另有5个GitHub语言日榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/11/ai-daily-2026-11-29.png"
batch: "morning"
cover_style: "magazine-collage"
---

# OpenAI反诉苹果，AI硬件打到供应商门口 | AI 日报 | 2026-11-29

OpenAI 把苹果告回去了。过去两年，ChatGPT 已经走进苹果的 Siri 和写作工具；如今，两家公司在法庭上争论谁拿走了谁的硬件机密、谁又在向供应商施压。同一个周末，台积电把 AI 带进下一代芯片的设计流程，微信则拿出五款专门理解商品和直播画面的模型。

## 要点速览

- OpenAI 在苹果提起的商业秘密案中反诉，争议扩大到人员流动、设备路线图和共同供应商。
- 台积电为 A14 展示 AI Design Kit，打算把厂内工艺经验交给芯片设计代理。
- 微信 WeMM-Ecom 的 35B-A3B 在自建电商评测拿到 74.35 分，还开源了 0.8B 至 9B 的四款密集模型。
- GitHub 日榜挑出五个新面孔，从 DaVinci 剪辑控制到 Python 数据处理。

## 大厂头条

### OpenAI 反诉苹果，战线从工程师打到供应商

路透社报道，OpenAI 美国当地时间 11 月 27 日在加州联邦法院提出反诉。它指称苹果重新雇用一名曾在 OpenAI 工作半年的员工并获得机密，还指称苹果阻碍硬件供应商与 OpenAI 合作。苹果否认相关指控。

案件起于苹果今年 7 月的起诉，诉状点名 OpenAI 和两名前苹果员工，认为涉案资料会帮助 OpenAI 切入消费硬件。两边目前各执一词。

硬件团队的难处已经摆到台面上。连样机都还在保密，打样伙伴就得接触结构和工艺；谁能拿到试产产线、谁能把失败的样机迅速重做，直接影响产品从演示走到货架的速度。

![苹果 Pages 的写作工具调用 ChatGPT](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/apple-chatgpt.jpg)

*图片来源：Apple Newsroom，2024-12-11。*

### 台积电让 AI 代理参与 A14 布局布线

据 Tom’s Hardware，台积电在慕尼黑展示 AI Design Kit。A14 是首个目标工艺，设计规则数量据现场资料达到 N5/N4P 的约 3.6 倍。新套件把工艺经验和设计方法交给 EDA 工具里的代理，用于自动布局布线等环节。

芯片方案在图纸上画得通，换一套工艺约束之后，时序、功耗和面积可能就不再好看。代理能帮工程师遍历更多组合，价值最终要体现在可交付、可复现的设计上。台积电此前公布的 A14 投产目标为 2028 年。

![台积电在慕尼黑展示的 AI Design Kit 工作流](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/tsmc-adk.jpg)

*图片来源：台积电现场演示资料，经 Tom’s Hardware 刊发，2026-11-27。*

### 前沿模型攻进数学研究，P 与 NP 仍是公开悬题

Axios 11 月 28 日梳理了 OpenAI、Anthropic 和 Google 的数学进展，以及围绕 P 与 NP 的传闻。已公开的成果里，OpenAI 曾发布 Navier–Stokes 相关论文与 Lean 形式化材料；Anthropic 参与的是费马大定理的形式化工程，两类成果解决的是不同问题。

这波变化最值得跟进的是证明的公开程度。自然语言论文能让同行追踪推理，形式化代码则能在明确的定义和假设下交给程序检查。P 与 NP 截至截稿仍无公开获公认的解答。

## 🇨🇳 国内 AI 观察

### 微信开源 5 款电商视觉模型，35B 版得 74.35 分

微信视觉团队的 WeMM-Ecom 从 Qwen3.5 底座继续训练，覆盖商品多图、搜索匹配以及直播画面等场景。论文 11 月 23 日提交，IT之家 27 日报道这次公开。35B-A3B 在团队划定的 28 项电商基准中平均 74.35，千问 Qwen3.8-Flash-Next 为 73.15。

这 1.20 分来自产品团队的评测，28 项中有 23 项为内部题集。对零售团队更实际的变化是模型有五档，能把批量商品标签和多图款式判断分流，分别使用小模型与大模型。

![微信团队发布的 28 项电商基准排名](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/wemm-commerce.png)

*图片来源：腾讯 WeMM-Ecom 官方仓库，2026-11-24。*

## 海外模型与应用

### 印度公开 7B 文档模型，专攻有盖章和手写字的扫描件

BharatGen 11 月 26 日发布 Patram 1.5，开放 7B 权重，支持对照片、表格、手写内容和混合语言文档提问。它让模型直接读整页图片，可以只抽取指定字段，保留传统纯文本 OCR 容易丢掉的版式关系。

团队称模型训练时也练习在字段空白或图像模糊时表达不确定。对混合语言票据，读错一行和把金额挂到错误商品上是两类麻烦，后一类尤其考验对页面空间关系的理解。

### 欧洲央行调查中，44% 的受雇受访者每周在工作中用 AI

欧洲央行 11 月 27 日公布消费预期调查分析。8 月样本中，欧元区 18 至 64 岁受雇受访者约 44% 至少每周工作用 AI，约 18% 每天使用。这个使用频率来自个人自报，已经能说明工具在工作中的覆盖面。

一周用几次只讲频率。把 AI 写进每周计划后，文档、项目和协作流程怎样跟着变，才决定采用率能否变成可持续的实际产出。

![欧元区和美国的职场 AI 采用率调查走势，问卷口径有差异](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/11/29/ecb-ai-usage.png)

*图片来源：欧洲央行消费预期调查分析，2026-11-27。*

## 📦 GitHub Trending

11 月 28 日 GitHub Trending 语言日榜存档（Ageshio）。星标及当日增量取自同一快照，榜位对应各自语言。

| 项目与榜位 | 星标 / 当日新增 | 值得打开的理由 |
| --- | --- | --- |
| [SignuDoc](https://github.com/NYLLON-SOFTWARE/SignuDoc) · TypeScript 第 15 | 3,570 / +197 | 自托管文档签署，让签署流程留在自己的服务上。 |
| [nats-server](https://github.com/nats-io/nats-server) · Go 第 8 | 21,193 / +27 | 给分布式服务发消息，JetStream 还能做持久化与重放。 |
| [davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) · Python 第 19 | 4,464 / +57 | 把 Resolve Studio 的媒体池和剪辑时间线接给助手。 |
| [DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP) · JavaScript 第 3 | 10,445 / +15 | 让支持 MCP 的客户端直接读取和编辑本地文件、运行终端任务。 |
| [Polars](https://github.com/pola-rs/polars) · Rust 第 3 | 40,552 / +17 | 用惰性 DataFrame 查询处理大表，让引擎先优化整条计算流水线。 |

今天从法庭、晶圆厂到直播间，抢先一步的机会都落在同一件事上：把已经能跑的模型接进真实产品。

## 来源

- [路透社经 CNA 刊发的 OpenAI 反诉报道](https://www.channelnewsasia.com/business/openai-countersues-apple-stealing-trade-secrets-6588456)
- [苹果 Newsroom 的 ChatGPT 集成发布](https://www.apple.com/newsroom/2024/12/apple-intelligence-now-features-image-playground-genmoji-and-more/)
- [Tom’s Hardware 对台积电 AI Design Kit 的报道](https://www.tomshardware.com/tech-industry/semiconductors/tsmc-gives-a-sneap-peak-at-ai-design-kit-agentic-ai-with-foundry-expertise)
- [台积电 A14 官方发布](https://pr.tsmc.com/english/news/3228)
- [Axios 的数学进展报道](https://www.axios.com/2026/11/28/ai-math-breakthroughs-encryption-p-vs-np)
- [Clay 数学研究所未解问题清单](https://www.claymath.org/millennium-problems/)
- [OpenAI 研究材料](https://openai.com/index/navier-stokes-solution/)
- [Anthropic 的费马大定理形式化研究](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
- [微信模型仓库](https://github.com/Tencent/WeMM-Ecom)
- [微信团队技术报告](https://arxiv.org/abs/2611.30662)
- [IT之家 11 月 27 日报道](https://www.ithome.com/1/033/649.htm)
- [BharatGen 官方模型卡](https://huggingface.co/bharatgenai/Patram1.5-7B)
- [BharatGen 发布公告](https://bharatgen.com/assets/media-kit/files/press/patram-1-5-press-release.pdf)
- [欧洲央行消费预期调查](https://www.ecb.europa.eu/press/blog/date/2026/html/ecb.blog20261127~81118f8ec0.en.html)
- [GitHub Trending 11 月 28 日语言榜存档](https://ageshio.dev/archive/2026-11-28/)
