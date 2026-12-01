---
title: 亚马逊开放 1.1 万亿参数，Meta 开卖 299 美元口袋 AI | AI 日报 | 2026-12-02
date: '2026-12-02'
weekday: 星期三
slug: ai-daily-2026-12-02
category: ai-daily
description: 亚马逊 Ergo 开放权重，AWS 双芯片冲到每秒 2,200 个 token，Meta 开卖口袋 AI，另有国内动态与五个 GitHub 热榜项目。
cover: https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-02.png
batch: morning
cover_style: magazine-collage
---

# 亚马逊开放 1.1 万亿参数，Meta 开卖 299 美元口袋 AI | AI 日报 | 2026-12-02

亚马逊一口气亮出 1.1 万亿参数的开放权重模型和双芯片推理系统。Meta 则把个人 Agent 塞进一台 299 美元的小设备。云端在争每秒能吐出多少 token，消费端已经在争用户愿不愿意多带一块屏幕。

## 要点速览

- 亚马逊发布 Ergo，正式托管版超过每秒 400 个输出 token，权重也可下载。
- Trainium3SR 让 Ergo 在限量预览配置中达到每秒 2,200 个输出 token。
- Meta 的 Muse Charm 开始接受订购，谷歌给网站方开放 AI 搜索点击数据。
- 国内两条新进展：千问音频决策模型提议接入 Transformers，星辰 4.1 预览版增加在线调用入口。

## 头条

### 亚马逊把 1.1 万亿参数的 Ergo 放上 Hugging Face

12 月 1 日，亚马逊发布面向软件工程的混合专家模型 Ergo。它处理每个 token 时激活约 550 亿参数，上下文窗口达到 100 万 token。Bedrock 常规版已经上线，美国及全球跨区域推理可用，中国区未上线。

发布页上的 DeepSWE 对比里，Ergo 拿到 74.2，同表的 Kimi K3.1 Pro 以 77.9 居首。到了科学终端题，Ergo 的 21.3 与 GPT-6 Astra 的 67.9 相差甚远。一个模型能接过日常改代码的活，仍要看它面对的是哪类任务。

### AWS 让两颗芯片分工，Ergo 一秒最多吐出 2,200 个 token

Trainium3 先处理输入，新款 SRAM 芯片加速生成。亚马逊称 Ergo 在这套系统中峰值接近常规版速度的 5 倍，现阶段仅限量预览。读代码几秒、跑测试几分钟，两种耗时都会留在日常工作里。

同时，AWS 计划在 2027 至 2028 年新增 200 万颗英伟达 GPU。自研芯片能深度优化托管服务，现有 CUDA 项目则仍有扩容路线。两支队伍会在同一个云里争工作负载。

![亚马逊发布的 Trainium3SR 推理系统机柜](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/02/trainium3sr.jpg)

*图片来源：About Amazon 自研芯片发布页，2026-12-01。*

### OpenAI 与 AWS 拉起联合工程团队

两家公司在 re:Invent 宣布扩展合作，由双方共同派工程师进入客户环境，帮助企业把 AI 项目部署起来。Bedrock 上的 OpenAI 托管 Agent 处于公测，可为较长任务保留上下文。Codex 和 Astra 也已能通过 AWS 的相关入口使用。

对已有 AWS 基础设施的公司，采购、调用和落地支持可以走同一条路径。合作的看点从模型有没有上架，转到了试验项目出了问题时，谁能直接进现场一起解决。

### Meta 给口袋 AI 定价 299 美元

据 The Verge，用户 12 月 1 日起可以让 Muse 帮自己订购 Muse Charm。设备带屏幕和前后摄像头，在美国随附 12 个月 Verizon 5G 数据服务，完成设置后可通过 Wi‑Fi 或移动数据独立联网。它把开口提问这件事做成一件单独的硬件生意。

手机已经能用 Muse，所以这 299 美元买的是把 Agent 随手叫出来的便利。常给它递视野、查预约或处理收件箱的人更可能感到差别。蜂窝套餐只供数据，打电话仍得用手机之类的设备。

![Meta Muse Charm 设备实拍](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/02/meta-muse-charm.jpg)

*图片来源：The Verge 发售报道，Sean Hollister 摄，2026-12-01。*

### 谷歌开放 AI 搜索点击和点击率

从 12 月 1 日起，网站可在 Search Console 分别看到来自 AI 搜索功能的点击量、点击率和曝光数据，涉及 AI Overviews 与 AI Mode。查询分组报告则会在未来几周逐步推出。谷歌也把 Search 的优先来源与 Discover 的关注合并为 Favorites。

对出版方来说，最直接的变化是终于能把 AI 功能带来的访问量放进日常报表。高曝光、少点击和流量真正在增长，现在能用不同指标描述。

![Search Console 的搜索结果洞察界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/02/google-search-insights.jpg)

*图片来源：Google Search 官方更新，2026-12-01。*

## 🇨🇳 国内 AI 观察

### 千问把音频识别结果变成一个可调用的判断

Qwen-Audio-Jev 接收一段声音、一个问题和明确的答案范围。一轮前向就能给出类别概率或评分，适合问“这段录音有音乐吗”，也适合给录音质量分档。Tiny 版还支持流式推理。12 月 1 日，Transformers 收到两款模型的原生支持提案，仍是 PR。

最容易联想到的是录音质检：系统听完直接往表格里填标签，后续流程可按置信度分流。相比把语音完整转写再请模型解释，中间少了一道把长文本整理回结构化字段的工作。

### 2850 亿参数的星辰 4.1 多了在线入口

12 月 1 日，硅基流动上线中国电信 Xing4.1-Preview。该模型权重此前已开放，总参数 2850 亿，每 token 激活 170 亿，支持 100 万 token 上下文。平台公告称模型在国产算力和框架上训练。

权重开放后，部署一套千亿级模型仍要机房和工程时间。在线入口把首次试用缩短到一次调用。想让它消化长代码和会议材料的团队，可以先用结构相近的公开数据摸清表现，再决定值不值得为它单独准备硬件。

## 📦 GitHub Trending

榜单来自北京时间 12 月 2 日早间的 GitHub 官方语言日榜快照。新增星标沿用 GitHub 的滚动展示口径。

| 项目与榜位 | 总星标 | 日增 |
| --- | ---: | ---: |
| oxc-project/tsrs · Rust 第 2 | 3,512 | +16 |
| CoplayDev/unity-mcp · C# 第 6 | 16,339 | +27 |
| SaladDay/cc-switch-cli · Rust 第 8 | 5,636 | +17 |
| iOfficeAI/OfficeCLI · C# 第 11 | 33,716 | +21 |
| chrisryugj/kordoc · TypeScript 第 17 | 3,198 | +15 |

- **tsrs** 用 Rust 移植 TypeScript 7 类型检查器，适合关注大型前端仓库检查耗时的人。
- **unity-mcp** 给助手接上 Unity 编辑器，可以建场景对象、改组件和跑测试，空白测试场景就能示范一轮。
- **cc-switch-cli** 把 Claude Code、Codex 和 Gemini CLI 的服务商、提示词与 MCP 配置收拢到一个终端界面。
- **OfficeCLI** 让终端或 Agent 直接处理 Word、Excel 和 PowerPoint，适合从已有模板批量产出文件。
- **kordoc** 把韩国常见 HWP、HWPX 公文整理成 Markdown，也能从 Markdown 输出 HWPX，适合多语种文档流水线。

今天几家大厂把 AI 从模型继续往两头推，一头是更快的解码硬件，一头是离手边更近的入口。

## 来源

- [Amazon Ergo 发布页](https://www.aboutamazon.com/amazon-ergo)
- [AWS Ergo Bedrock 上线公告](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [About Amazon 芯片发布](https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip)
- [AWS News Blog 推理硬件与 GPU](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/)
- [OpenAI 与 AWS 合作公告](https://openai.com/index/openai-aws-reinvent-2026/)
- [The Verge 的 Muse Charm 发售报道](https://www.theverge.com/tech/1037317/meta-muse-charm-ai-agent-gadget-price-release-date)
- [Meta 的 Muse Charm 联网说明](https://www.meta.com/help/muse-charm/2935302140186700/)
- [Google Search 官方更新](https://blog.google/products-and-platforms/products/search/discovery-updates-insights/)
- [QwenAudio 官方项目](https://github.com/QwenAudio/Qwen-Audio-Jev)
- [Transformers 原生支持提案](https://github.com/huggingface/transformers/pull/51546)
- [硅基流动上线公告](https://www.siliconflow.cn/news/aa52fbe4-3577-4929-8934-b4f3d4981e91)
- [GitHub Trending Rust](https://github.com/trending/rust?since=daily)
- [GitHub Trending C#](https://github.com/trending/c%23?since=daily)
- [GitHub Trending TypeScript](https://github.com/trending/typescript?since=daily)
- [tsrs](https://github.com/oxc-project/tsrs)
- [unity-mcp](https://github.com/CoplayDev/unity-mcp)
- [cc-switch-cli](https://github.com/SaladDay/cc-switch-cli)
- [OfficeCLI](https://github.com/iOfficeAI/OfficeCLI)
- [kordoc](https://github.com/chrisryugj/kordoc)
