---
title: "GPT-Live-1.2 支持实时视频，Google 派 25 个 AI 试玩找漏洞 | AI 日报 | 2026-12-19"
date: "2026-12-19"
weekday: "星期六"
slug: "ai-daily-2026-12-19"
category: "ai-daily"
description: "ChatGPT 能边看屏幕边聊，Gemini Helium 并行试玩，B 站披露昇腾训练数据。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-daily.png"
batch: "morning"
cover_style: "news-photo"
---

# GPT-Live-1.2 支持实时视频，Google 派 25 个 AI 试玩找漏洞 | AI 日报 | 2026-12-19

手机镜头对准拆开的相机，你可以一边拧螺丝，一边问 ChatGPT 下一步装哪块零件。OpenAI 把实时视频接进新语音模型，Google 则让 25 个 Gemini 同时进一款游戏找漏洞。

## 要点速览

- GPT-Live-1.2 支持手机摄像头和屏幕共享，Free 和 Go 默认用不带视频的 Quip。
- Google 推出 Gemini Helium，GitHub Copilot 按套餐分批开放。
- B 站团队自测中，指定训练环节吞吐提升 64.61%。巨日禄拟减少对 Seedance 的依赖，切换进度未独立证实。
- 地平线发布征程 7P，计划明年推向市场。vivo S70 系列开售，3399 元起。

## 海外大厂

### ChatGPT 能跟着你的屏幕一步步讲

OpenAI 发布 GPT-Live-1.2。ChatGPT 的 Plus、Pro、Business 和 Enterprise 用户默认用上新语音模型，在 iOS 和 Android 上可以打开摄像头，或直接共享屏幕。

Free 和 Go 默认使用 GPT-Live-1.2 Quip，不含视频功能。

开发者可通过 API 接入全双工对话。视频只作输入，模型用语音回答。共享视频期间每分钟 0.07 美元，后台模型和工具另计。

### Google 派 25 个助手试玩

演示中，Gemini Neon 派出 25 个 Helium 实例，并行试玩一款 3D 网页游戏，再由 Neon 汇总报告、修掉 4 个问题并回放验证。

Gemini Helium 每百万输入、输出 token 分别收 1.50 和 7.50 美元，输入、思考与输出合计可用 1,048,576 个 token。GitHub Copilot 正分批上线，仅限适用的按量计费套餐。

### 英伟达董事会披露黄仁勋复职前的沟通

据 Tom’s Hardware 转述《纽约时报》，英伟达董事会在给美国参议员的回信中称，黄仁勋离任时没有明确接班人，还披露了他与特朗普政府官员的沟通。回信原件未独立核对。

### Inkling 可以边聊边派活

Thinking Machines 有限开放实时模型 Inkling Interaction。它能边聊边给后台派任务。譬如你问出门穿什么，它可以先查天气，再请你打开镜头给它看衣服。

网页试玩限美国年满 18 岁且验证过支付方式的用户，每天最多 15 场，每场最长 6 分钟。摄像头默认关闭。API 仅少数设计伙伴可试，其余排队。

## 国内 AI

### B 站把一步训练从 4.53 秒压到 2.75 秒

B 站 Index SpeechTeam 公开了 IndexTTS 2.5 自回归基座在昇腾上的训练过程。长短不一的语音凑成一批，短样本处理完还得等长样本。

团队固定样本顺序、全局批量等条件，分五步减少等待和重复计算。T2S 自监督训练吞吐从每秒 56.49 个样本升至 92.99 个，提升 64.61%。

这组自测没包含 S2M、声码器和 GRPO，也推不出用户生成一段配音能快多少。

![IndexTTS 的语音生成模块及训练分工](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-indextts.png)

*图片来源：鲲鹏昇腾开发者社区，2026-12-18。*

### 巨日禄想把视频订单分给更多模型

据第一财经报道，巨日禄创始人杰夫称，深度绑定 Seedance 会让平台在模型和流量上承压，拟接入多个模型，把精力放在自己的制作流程和服务上。

火山引擎相关负责人对第一财经回应，客户可以自由比较、切换模型，Seedance 将保持开放合作。凤凰网科技也报道了杰夫的表态，实际切换进度未获独立证实。

### 中石油让机器人接手移液和送检

中国石油网 12 月 18 日披露，数智研究院与晨昏线科技合作，让机器人认出样品、抓住容器、按量移液，再把样品送往下一工位。

团队近日在无人实验室完成了模型应用验证，尚未披露生产线部署情况。

![中国石油 CNPC 无人实验室机器人作业现场，李春阳摄](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-cnpc.png)

*图片来源：中国石油报，2026-12-18。*

## 硬件科技

### 地平线发布征程 7P

据 IT之家现场报道，地平线在技术生态大会上公布征程 7P，采用 BPU 黎曼架构，配备面向机器视觉的 CV ISP，负责处理车载摄像头采集的图像。

公司把它定位为面向 L4 自动驾驶的计算平台，计划 2027 年推向市场。

![地平线征程 7P 的 BPU 架构与规格](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-bpu.png)

*图片来源：IT之家，2026-12-18。*

### vivo S70 系列开售，两款都配 8000mAh 电池

12 月 14 日发布的两款手机于 18 日开售。8000mAh 是典型容量，额定容量均为 7800mAh。

| 机型 | 处理器 | 官方起售价 |
| --- | --- | --- |
| S70 标准版 | 天玑 8450 满血版 | 3399 元 |
| S70 旗舰版 | 第四代骁龙 8s | 3999 元 |

![vivo S70 系列的机身与相机模组](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-vivo.jpg)

*图片来源：IT之家，2026-12-18。*

## 🗣️ 大佬说

以下为 12 月 19 日本人 X 发言，均用北京时间。

- **00:33，皮查伊**称，Helium 默认思考档追平 Hydrogen 最高智能分，输出 token 少逾 40%。批量跑任务时，少生成的部分能直接省下输出费。
- **01:03，纳德拉**宣布加快抗量子密码迁移。微软把关键产品和服务的目标从 2029 年提前到 2027 年底，届时计划混用传统和后量子算法。
- **01:29，pstack 作者 Lauren Tan（Poteto）**介绍，独立的 Grok Bot iPhone 应用支持通过 CarPlay 用语音叫出机器人。
- **02:43，苏姿丰**说她在橡树岭见证了科研超算 Lux 的启用仪式。这台机器在 11 月已开放并登上 TOP500 榜单。

## 🧩 热门 Skill

以下星数均为整个仓库的总星数。

- [taste-copywriting](https://github.com/Leonxlnx/taste-skill/tree/v2.6.0/skills/taste-copywriting) 是 Leonxlnx 在 taste-skill v2.6.0 新增的界面文案工具，帮你把含糊的按钮名换成具体动作，在报错时告诉用户下一步怎么做。仓库 130,963 星。
- Garry Tan 的 [/autoplan](https://github.com/garrytan/gstack/tree/v1.113.0.0/autoplan) 随 gstack v1.113.0.0 更新，按风险安排方案评审，小改动默认只用一个模型，不可逆的高风险操作交给三个不同模型家族。仓库 144,836 星。

## 📦 GitHub Trending

- [fastrepl/anarlog](https://github.com/fastrepl/anarlog) 全站日榜第 10，今日增 16 星，共 10,456 星。直接从设备录音，可在本机转写，笔记存入 SQLite。桌面版 2.0.20 还在准备中。
- [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) 全站日榜第 9，今日增 112 星，共 3,904 星。不同计算引擎可以共用一份目录，查找表、文件、函数和 AI 模型。
- [experientiallabs/experiential](https://github.com/experientiallabs/experiential) 排 Python 周榜第 18，本周增 2,317 星，共 24,296 星。用兼容 OpenAI 的网关接托管和本地模型，按用户或智能体分配预算。

想让 AI 帮忙排查手机操作问题，现在可以直接把卡住的那一屏共享给它。

## 来源

- [OpenAI 语音公告](https://openai.com/index/introducing-gpt-live-1-2/)
- [GPT-Live API](https://developers.openai.com/api/docs/models/gpt-live-1.2)
- [Google Helium 演示](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [GitHub Copilot](https://github.blog/changelog/2026-12-18-gemini-helium-in-github-copilot/)
- [Tom’s Hardware 董事会回函报道](https://www.tomshardware.com/tech-industry/big-tech/nvidia-reinstated-jensen-huang-because-it-was-worried-about-the-companys-future-a-letter-to-congress-shows-it-had-no-other-replacement)
- [Thinking Machines 试玩说明](https://thinkingmachines.ai/news/inkling-interaction/)
- [Index SpeechTeam 训练复盘](https://hwcomputing.csdn.net/6b24afc640858c2d8822e8e4.html)
- [第一财经采访](https://www.yicai.com/news/103497356.html)
- [凤凰网科技报道](https://tech.ifeng.com/c/8yxaG9MiyCT)
- [中国石油网](https://www.cnpc.com.cn/cnpc/trqxgdt/202612/df8dd41b2aa84bf3b492849d4984b2b1.shtml)
- [中国石油报现场照片](https://finance.sina.com.cn/wm/2026-12-18/doc-inkepten6034152.shtml)
- [IT之家征程 7P](https://www.ithome.com/1/043/934.htm)
- [vivo 发布稿](https://www.vivo.com.cn/brand/news/detail?id=1413&type=0)
- [IT之家开售报道](https://www.ithome.com/1/043/832.htm)
- [标准版参数](https://www.vivo.com.cn/vivo/param/s70)
- [旗舰版参数](https://www.vivo.com.cn/vivo/param/S70Pro)
- [皮查伊原帖](https://x.com/sundarpichai/status/2133963942745776573)
- [纳德拉原帖](https://x.com/satyanadella/status/2133971370824650921)
- [微软安全博客](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/)
- [Poteto 原帖](https://x.com/poteto/status/2133977929516569068)
- [CarPlay 应用报道](https://www.iphoneincanada.ca/2026/12/18/grok-bot-apple-carplay/)
- [苏姿丰原帖](https://x.com/LisaSu/status/2133996669989441597)
- [AMD 启用仪式](https://newsroom.amd.com/news/powered-by-amd-the-lux-supercomputer-accelerates-us-science-and-sovereign-ai/)
- [橡树岭实验室](https://www.olcf.ornl.gov/2026/11/16/lux-genesis-mission/)
- [GitHub 日榜](https://github.com/trending)
- [Python 周榜](https://github.com/trending/python?since=weekly)
