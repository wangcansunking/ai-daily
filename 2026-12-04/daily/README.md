---
title: "ChatGPT 开口就能改商机，AWS 把两家模型搬进机房 | AI 日报 | 2026-12-04"
date: "2026-12-04"
weekday: "星期五"
slug: "ai-daily-2026-12-04"
category: "ai-daily"
description: "OpenAI 把业务操作接入语音，AWS 将前沿模型推理装进客户机房，另有国内模型动态和五个 GitHub 日榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-04.png"
batch: "morning"
cover_style: "magazine-collage"
---

# ChatGPT 开口就能改商机，AWS 把两家模型搬进机房 | AI 日报 | 2026-12-04

以前，销售在聊天框里问完客户近况，还得回 CRM 改商机。OpenAI 和 Salesforce 现在让员工开口就能更新记录。另一头，AWS 把 Claude 与 OpenAI 的推理搬进客户机房，两条新闻都在回答一个问题：当 AI 真要动手时，它离业务数据有多近？

## 要点速览

- ChatGPTforce 进入增强测试，销售可在对话里查线索、准备会议、更新记录。
- AWS 把两家模型接入客户机房，Meta 则被曝洽谈约 375 兆瓦 Google TPU 算力。
- 百度开源 Unlimited-SVG，以每个词元约 5 亿活跃参数生成可编辑矢量图。
- GitHub 日榜上，开源计算机科学课表一天增加 346 星，压缩库与本地模型工具也在上榜。

## 大厂头条

### 1. OpenAI 联手 Salesforce，聊完客户就能改商机

Salesforce 12 月 3 日在亚太区公告 ChatGPTforce。员工可在 ChatGPT 中查销售管线、准备客户会、起草营销活动，还能用语音触发记录更新。Salesforce in ChatGPT 处于增强测试阶段，原有权限和审批继续生效。

对常在路上的销售，最直观的变化是把通话后的整理和录入放在一次对话里。双方还把 ChatGPT 的主动任务与 Slack 串起来，跨工具跟进才是这次合作值得留意的部分。


### 2. AWS 把两家模型送进客户机房

AWS 12 月 2 日宣布，客户可在自有数据中心的 AI Factories 内，通过 Amazon Bedrock 运行 Anthropic Claude 和 OpenAI 模型。AWS 交付和管理专用算力、网络与存储，具体模型因地理位置而异。

这给长期受数据驻留约束的团队多了一条路：文档可以在本地交给前沿模型处理，应用仍可沿用熟悉的接口。机房、电力和设备部署使它更接近长期基础设施项目。

![About Amazon 拍摄的 AWS 机房与机架（资料图）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/aws-openai.jpg)

*图片来源：About Amazon 拍摄的 AWS 机房与机架（资料图），2025-06-11。*

### 3. Meta 被曝拟租约 375 兆瓦 Google TPU 算力

彭博报道，Meta 接近与 Alphabet 和黑石支持的 Crux AI 达成算力租赁，拟租容量约 375 兆瓦，讨论中的租期为五年。彭博还报道，Meta 在谈一笔独立的 Google Cloud 算力协议。两项交易目前均按洽谈处理。

Google 若能把 TPU 卖到自家云平台之外，竞争就从卖芯片延伸到交付整片可用产能。375 兆瓦描述的是容量规模，单凭它无法换算训练速度。

### 4. 黄仁勋出席公开听证，芯片流向成为焦点

美国参议院银行委员会 12 月 3 日举行 AI 芯片出口管制公开听证，英伟达 CEO 黄仁勋出席。据美联社报道，他在会上承认高性能芯片曾被违规转运至中国。

对算力行业，后续争议会落到服务器最终部署地与渠道责任。相同芯片经不同交付路径进入机房，采购方承担的时间和供货不确定性也会变化。

### 5. Google 前首席科学家的新公司拿下 12 亿美元种子轮

Jeff Dean 宣布，Discovery Loop 完成由 Radical Ventures 与 Khosla Ventures 领投的 12 亿美元种子融资，Alphabet 参投。公司称创始团队有 43 人，已运行超过 5000 轮自动改进实验。

它想让智能体在代码、模型和基础设施上提出修改、运行实验、再根据结果迭代。5000 轮是公司披露的内部实验规模，外界目前能看到的主要是研发方向和团队配置。

![TechCrunch 刊载的 Jeff Dean 照片](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/discovery.jpg)

*图片来源：TechCrunch 刊载的 Jeff Dean 照片，2026-12-02。*

### 6. Anthropic 问了约 2000 名 Claude 用户，使用时长没给出明显答案

Anthropic 公布调查，主动为了具体目标使用 AI 的参与者，在四类福祉指标上报告更高得分；在 Claude.ai 上，单靠使用量几乎看不到一致关系。主动使用与自我认知的相关系数为 0.36。

这份调查区分了“用得多”和“用得有目的”。参与者自行报告的相关性仍可能受到年龄等因素影响，读数无法说明改变使用习惯必然改变个人状态。

![Anthropic Wellbeing 研究的相关系数图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/wellbeing.jpg)

*图片来源：Anthropic Wellbeing 研究的相关系数图，2026-12-02。*

## 🇨🇳 国内 AI 观察

### 7. 百度用 5 亿活跃参数重绘 SVG

百度文心多模态团队近日开放 Unlimited-SVG。它把位图重新绘制成可修改的 SVG 路径、形状和图层，官方项目页称可把 2048 × 2048 图像压成 1024 个视觉词元。

对手里只剩截图的设计师，最实在的用途是捞回一份能继续编辑的底稿：先把技术图或图标矢量化，再在编辑器里改线条、位置和颜色。复杂照片的保真度仍要看具体样张。

![百度文心 Unlimited-SVG 官方案例，城市夜景原图（左）与 SVG 渲染（右）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/baidu-city.jpg)

*图片来源：百度文心 Unlimited-SVG 官方案例，城市夜景原图（左）与 SVG 渲染（右），取图于 2026-12-04。*

## 📦 GitHub Trending

以下来自 12 月 4 日早班抓取的 GitHub 官方语言日榜。日增为榜单页面即时显示值。

| 项目 / 日榜位 | 总星 / 日增 | 为什么值得点开 |
| --- | ---: | --- |
| [ossu/computer-science](https://github.com/ossu/computer-science) · HTML 第 6 | 212,130 / +346 | 按计算机科学本科课程顺序串起免费资源，解决自学时课程一堆却没有路线的问题。 |
| [meta/zstd](https://github.com/meta/zstd) · C 第 6 | 28,453 / +28 | 高速无损压缩，从日志归档到构建产物，适合在同一份数据上比较压缩率和耗时。 |
| [tigerbeetle/tigerbeetle](https://github.com/tigerbeetle/tigerbeetle) · Zig 第 6 | 17,588 / +28 | 专门处理转账与余额的数据库，适合研究高并发记账和通用数据库的取舍。 |
| [beamivalice/sushi](https://github.com/beamivalice/sushi) · Zig 第 14 | 592 / +26 | 面向 Apple Silicon 的本地推理引擎，支持 STQ 与 EXL3 量化格式。 |
| [patchy631/ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) · Jupyter Notebook 第 3 | 42,244 / +20 | 用 Notebook 拆解 RAG、模型和智能体，适合沿着完整例子读懂数据流。 |

今天各家给出的答案很具体：让 AI 改一条商机、在机房里读一份文档，或者把一张旧截图变回可以编辑的文件。

## 来源

- [About Amazon｜AWS 机房资料图](https://www.aboutamazon.com/news/aws/aws-liquid-cooling-data-centers)
- [TechCrunch｜Discovery Loop 报道与人物照片](https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed/)

- [Salesforce｜ChatGPTforce 官方公告](https://www.salesforce.com/ap/news/press-releases/2026/12/03/ph-salesforce-openai-introduce-chatgptforce-bringing-the-power-of-the-1-ai-crm-to-chatgpt/)
- [AWS｜AI Factories 模型公告](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)
- [彭博｜Meta 洽谈租赁 TPU](https://news.bloomberglaw.com/ip-law/meta-nears-deal-to-lease-ai-chips-from-google-blackstone-venture)
- [The Information｜375 兆瓦交易与五年租期](https://www.theinformation.com/briefings/meta-said-near-deal-lease-tpus-google-blackstone-venture)
- [美国参议院银行委员会｜公开听证](https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls)
- [美联社｜英伟达听证现场](https://apnews.com/article/da122cf25a7d0532bc2c5c2cf8b04634)
- [Discovery Loop｜种子轮公告](https://www.discoveryloop.com/blog/our-seed-round/)
- [Anthropic｜Claude 用户研究](https://www.anthropic.com/research/wellbeing-ai-use)
- [百度文心｜Unlimited SVG Works](https://unlimited-svg.github.io/)
- [GitHub Trending｜HTML](https://github.com/trending/html?since=daily) · [C](https://github.com/trending/c?since=daily) · [Zig](https://github.com/trending/zig?since=daily) · [Jupyter Notebook](https://github.com/trending/jupyter-notebook?since=daily)
