---
title: "GPT-Live-1.2 支持实时视频，Google 演示 25 个 AI 找游戏漏洞 | AI 日报 | 2026-12-19"
date: "2026-12-19"
weekday: "星期六"
slug: "ai-daily-2026-12-19"
category: "ai-daily"
description: "ChatGPT 适用付费套餐支持视频共享，Google 演示 Gemini Helium 并行试玩，B 站披露昇腾训练数据。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-daily.png"
batch: "morning"
cover_style: "news-photo"
---

# GPT-Live-1.2 支持实时视频，Google 演示 25 个 AI 找游戏漏洞 | AI 日报 | 2026-12-19

修相机时，可开摄像头问 ChatGPT 怎么装。Google 演示了 25 个 Gemini 同时找游戏漏洞。

## 要点速览

- ChatGPT 适用付费套餐支持摄像头和屏幕共享，Free 和 Go 默认用不带视频的 Quip。
- Gemini Helium 在 GitHub Copilot 仅适用按量套餐、分批上线。
- B 站团队自测：IndexTTS 2.5 的 T2S 自监督训练指定环节吞吐提升 64.61%，不是整模型训练或生成提速。
- 据第一财经报道，巨日禄拟降低对 Seedance 的依赖，切换进度未独立证实。
- 中石油 12 月 18 日披露近日在无人实验室完成模型应用验证，未公布具体日。
- 地平线发布征程 7P，计划明年推向市场。vivo S70 系列开售，3399 元起。
- 星数为仓库总星数。已有 Skill /autoplan 随正式版更新，anarlog 新版未正式发布。

## 海外大厂

### ChatGPT 支持实时视频

OpenAI 发布 GPT-Live-1.2。ChatGPT Plus、Pro、Business 和 Enterprise 默认用这款语音模型，iOS 和 Android 可开摄像头或共享屏幕。

Free 和 Go 默认使用 GPT-Live-1.2 Quip，不含视频功能。

API 支持全双工对话。视频只作输入，模型可用语音回答。共享视频每分钟 0.07 美元，后台模型和工具另计。

### Google 演示并行试玩

Gemini Neon 派出 25 个 Helium 实例并行试玩 3D 网页游戏，汇总报告、修复 4 处问题并回放验证。

Gemini Helium 每百万输入、输出 token 分别为 1.50、7.50 美元，输入、思考和输出合计上限为 1,048,576 个 token。GitHub Copilot 分批上线，仅限适用的按量计费套餐。

### 英伟达董事会回函内容见报

据 Tom’s Hardware 转述《纽约时报》，英伟达董事会在给美国参议员的回函中称，黄仁勋离任时没有明确接班人，董事会代表在他离任后与特朗普政府官员沟通。回函原件未直接核对。

### Inkling 可以边聊边派活

Thinking Machines 有限开放实时模型 Inkling Interaction。它能边聊边给后台派任务。譬如你问出门穿什么，它可以先查天气，再请你打开镜头给它看衣服。

网页试玩限美国年满 18 岁且验证过支付方式的用户，每天最多 15 场，每场最长 6 分钟。摄像头默认关闭。API 仅少数设计伙伴可试，其余排队。

## 国内 AI

### B 站 T2S 单步训练从 4.53 秒降至 2.75 秒

B 站 Index SpeechTeam 披露 IndexTTS 2.5 自回归基座的昇腾训练过程。同批语音中，短样本得等长样本。

团队固定样本顺序、全局批量等，分五步减少等待和重复计算。T2S 自监督训练吞吐从每秒 56.49 个样本升至 92.99 个，提升 64.61%。

自测不含 S2M、声码器和 GRPO，不能推算生成速度。

![IndexTTS 的语音生成模块及训练分工](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-indextts.png)

*图片来源：鲲鹏昇腾开发者社区，2026-12-18。*

### 巨日禄拟降低对 Seedance 的依赖

据第一财经报道，巨日禄创始人杰夫称，深度绑定 Seedance 使平台在模型和流量上承压，拟接入多种模型，专注制作流程和服务。

火山引擎相关负责人向第一财经回应，客户可自由比较、切换模型，Seedance 将保持开放合作。凤凰网科技仅核对了杰夫的发文，切换进度未独立证实。

### 中石油让机器人接手移液和送检

中国石油网 12 月 18 日披露，数智研究院与晨昏线科技近日在无人实验室完成模型应用验证，未公布具体日。

机器人识别样品、抓取容器、定量移液并送往下一工位。生产线部署情况未披露。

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
- Garry Tan 已有的 [/autoplan](https://github.com/garrytan/gstack/tree/v1.113.0.0/autoplan) 随 gstack v1.113.0.0 正式发版更新。小改动默认一个独立评审席位，不可逆的高风险改动由三个不同模型家族评审。仓库 144,836 星。

## 📦 GitHub Trending

- [fastrepl/anarlog](https://github.com/fastrepl/anarlog) 全站日榜第 10，今日增 16 星，共 10,456 星。直接从设备录音，可在本机转写，笔记存入 SQLite。最近提交在准备桌面版 2.0.20，非正式发布。
- [unitycatalog/unitycatalog](https://github.com/unitycatalog/unitycatalog) 全站日榜第 9，今日增 112 星，共 3,904 星。不同计算引擎可以共用一份目录，查找表、文件、函数和 AI 模型。
- [experientiallabs/experiential](https://github.com/experientiallabs/experiential) 排 Python 周榜第 18，本周增 2,317 星，共 24,296 星。用兼容 OpenAI 的网关接托管和本地模型，按用户或智能体分配预算。

ChatGPT 适用付费套餐用户可共享手机屏幕求助。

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
