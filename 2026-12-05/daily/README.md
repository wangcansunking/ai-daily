---
title: "微软6秒内转写1小时，Anthropic进纳指100 | AI 日报 | 2026-12-05"
date: "2026-12-05"
weekday: "星期六"
slug: "ai-daily-2026-12-05"
category: "ai-daily"
description: "微软新转写模型、Anthropic 进纳指 100、MiniMax M4 的国产算力部署，以及五个 GitHub 热榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-05.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 微软6秒内转写1小时，Anthropic进纳指100 | AI 日报 | 2026-12-05

一小时录音，微软说 6 秒内交出逐字稿。Anthropic 刚上市不久就拿到了纳斯达克 100 的入场日期，MiniMax 则用一份技术报告，解释了它怎样让国产加速器跑起万亿参数旗舰。

## 要点速览

- 微软新转写模型支持 65 种语言，批量处理一小时录音的标称时间不到 6 秒。
- Anthropic 将于 12 月 21 日开盘前进入纳斯达克 100。
- MiniMax M4 已接入 API，官方披露了昇腾 950DT 的推理吞吐。
- FLUX 3.1 的官方图表给快档 1K 文生图标出 2.7 秒，Ai2 则让开放视觉模型回答物体离镜头多远。
- GitHub 日榜入选的 5 个项目，覆盖生成式界面、桌面助手、Linux 容器、密钥管理和计算机课程。

## 大厂头条

### 微软：一小时录音，6 秒内出稿

MAI-Transcribe-2.5 面向已经录完的音频，支持自动识别语言、区分说话人和提供逐词时间戳。微软称，这一版转写速度较上一代翻倍，每小时音频优惠价 0.10 美元（至年底），并能接收最多 10,000 个关键词提示。

拿客服录音来说，模型听出产品名之后，运营才搜得到那类投诉；区分谁在说话，后面的统计才知道是客户抱怨还是坐席复述。微软称复杂会议的词级说话人归属错误率较上一代下降 66%。上传、排队和回写的耗时仍由产品链路决定，Vercel 的直播字幕入口另用 MAI-Transcribe-2 Streaming。

![MAI 多语言说话人归属错误率](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/mai-speakers.png)

*图片来源：Microsoft AI 模型卡，第 4 页，2026-12-01。*

### Anthropic：上市一个多月就进纳指 100

纳斯达克公告称，Anthropic 将于 12 月 21 日美股开盘前纳入纳斯达克 100。它在 11 月 19 日开始交易，这次走新上市公司快速纳入规则，生效日与指数的 12 月年度调整重合。

长期以来，普通投资者买到的 AI 指数敞口，主要来自芯片、云和互联网平台。Anthropic 进指数之后，跟踪该指数的产品也会在组合里直接纳入一家以模型为核心业务的公司。具体权重和交易反应是另一回事，公告给确定的是日期。

## 模型现场

### FLUX 3.1：快档生图 2.7 秒，改图还能画遮罩

Black Forest Labs 的发布图表把 1K 文生图快档标为 2.7 秒、质量档 3.2 秒，并给出 4K 在内的不同分辨率速度。新版本支持用遮罩指定修改范围，例如只换商品背景，保留包装和前景。团队引用的 Elo 来自图像偏好评测，和文字拼写准确率是两回事。

![FLUX 3.1 文生图速度与质量比较](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/flux-speed.png)

*图片来源：Black Forest Labs 发布文章，2026-12-03。*

### Ai2 Molmo 3：40 亿参数，开始回答“离镜头多远”

Ai2 的开放视觉语言模型有 4B、8B 两个规格，能定位某个点的深度，也能跨不同镜头追踪同一点。Ai2 的距离评测中，4B 有 77.3% 的估计介于参考距离除以 1.25 和乘以 1.25 之间，Gemini 4 Argon 为 58.3%。数字来自项目方这项具体任务，对机械臂来说，它能看出离目标多远只是抓取的第一步。

![Molmo 3 与其他模型的距离判断对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/molmo-distance.png)

*图片来源：Ai2 Molmo 3 发布文章，Distance-Eval 图，2026-12-03。*

### Claude Code 用量 44.69 万亿 token，统计边界是 OpenRouter

OpenRouter 公布了 10 月 4 日到 11 月 2 日的真实流量。Claude Code 在专用命令行编程工具中排首位，占平台 CLI Agent token 的 22.3%；通用工具 Hermes Agent 用量是 52.54 万亿 token。这个横截面能看到第三方路由用户的选择。它和全球装机量、用户人数是不同指标。

## 🇨🇳 国内 AI 观察

### MiniMax M4：2.74 万亿参数，SSD 接走部分长对话缓存

M4 每个 token 约激活 660 亿参数，上下文窗口为 100 万 token。技术报告给出昇腾 950DT 的一个工作点：用户侧生成速度为每秒 100 token 时，汇总吞吐达到每芯片每秒 1,589 token。这个数字属于作者报告中的整套部署，不能直接当作芯片通用跑分。

模型会先挑出注意力要回看的历史块，再让 MFlashKV 提前从 SSD 读进高速显存。这样长历史可以留在容量更大的介质上，热数据继续留在芯片旁。OpenRouter 和 Vercel 已提供 API 入口，官方仓库仍标注权重待发布。

![M4 官方能力与服务吞吐对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/m4-chart.png)

*图片来源：MiniMax M4 技术报告，图 1，2026-12-03。*

## 📦 GitHub Trending

以下总星数与今日新增均来自北京时间 12 月 5 日早班抓取的 GitHub 全语言日榜，榜位按原页保留。

| 仓库 | 当时热度 | 值得点开的理由 |
| --- | --- | --- |
| [thesysdev/openui](https://github.com/thesysdev/openui) | 第 3 · 17,111 星 · +222 | 让模型输出紧凑的界面描述，再由 React、Vue 等渲染为表单或卡片，适合让聊天应用直接给出可操作界面。 |
| [andrewyng/openworker](https://github.com/andrewyng/openworker) | 第 4 · 20,363 星 · +291 | 一套桌面工作助手加开发 SDK，可接云端或本地模型。比较适合从调研、写作这类日常任务试起。 |
| [Universidade-Livre/ciencia-da-computacao](https://github.com/Universidade-Livre/ciencia-da-computacao) | 第 5 · 21,288 星 · +58 | 用巴西葡萄牙语串起计算机科学的在线课程，适合想系统补基础、偏好葡语材料的人。 |
| [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) | 第 6 · 3,043 星 · +134 | 在已 root 的 Android 或 Linux 上用宿主内核运行完整 Linux 容器，在手机上体验 systemd 和发行版工具链。 |
| [Infisical/infisical](https://github.com/Infisical/infisical) | 第 7 · 31,291 星 · +102 | 把密钥、证书和特权访问集中管理，适合多个环境和自动化任务共用一套凭据管理平台。 |

一句话，今天出彩的进展，都让模型离可用的结果更近了一步：转写能回到原声，视觉能落到空间，长对话也有了放得下的地方。

## 来源

- [Microsoft Foundry 转写模型发布](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/mai-transcribe-2-5-1-on-multilingual-accuracy-and-speed-at-0-10-per-hour-of-audi/4578746)
- [Nasdaq 纳指 100 成分股公告](https://www.globenewswire.com/news-release/2026/12/04/3415341/6948/en/anthropic-pbc-to-join-the-nasdaq-100-index-inclusion-to-coincide-with-annual-december-reconstitution.html)
- [Bloomberg Index Services 上市日期资料](https://assets.bbhub.io/professional/sites/27/Treatment-of-IPO-of-Anthropic-PBC-US.pdf)
- [Black Forest Labs FLUX 3.1 发布](https://bfl.ai/blog/flux-3-1)
- [Ai2 Molmo 3 发布与评测](https://allenai.org/blog/molmo3)
- [OpenRouter CLI Agent 统计](https://openrouter.ai/blog/insights/ai-coding-agents/)
- [MiniMax M4 技术报告与官方仓库](https://github.com/MiniMax-AI/MiniMax-M4)
- [OpenRouter M4 模型页](https://openrouter.ai/minimax/minimax-m4)
- [Vercel M4 上线公告](https://vercel.com/changelog/minimax-m4-now-available-on-ai-gateway)
- [GitHub Trending 全语言日榜](https://github.com/trending?since=daily)
