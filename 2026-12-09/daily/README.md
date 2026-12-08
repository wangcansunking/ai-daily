---
title: "英伟达183页证词翻出70亿美元旧案，Claude Code让研究多开14% | AI 日报 | 2026-12-09"
date: "2026-12-09"
weekday: "星期三"
slug: "ai-daily-2026-12-09"
category: "ai-daily"
description: "英伟达组网生意、Claude Code 随机试验、两条国产模型进展和 GitHub 全球日榜精选。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261209-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 英伟达183页证词翻出70亿美元旧案，Claude Code让研究多开14% | AI 日报 | 2026-12-09

一份 183 页的国会访谈，把英伟达七年前出价收购的 Mellanox 拉回聚光灯下。Anthropic 则给 400 名研究者发了两个月 Claude Code 权限，半年后项目开得更多，论文却没有显著增多。国内两条模型线也有新进展：蚂蚁刷新代码任务成绩，生数把实时视频权重放了出来。

## 要点速览

- 英伟达总法律顾问的证词，把 GPU 之外的网络设备和收购交割条件放到了台前。
- Claude Code 试验组多开 14% 的实证项目，论文投稿或公开量尚未显著拉开。
- 蚂蚁 Ling-3.2-flash 报出 DeepSWE 72.1%，生数 Vidu S3 开放数字人和视频编辑两类权重。
- GitHub 今日榜领跑本栏的是 Magnitude，页面标注日增 1,416 星。

## 1. 英伟达的 183 页证词，讲到 GPU 背后的光纤

美国众议院两个委员会公布了英伟达总法律顾问 Tim Teter 的访谈记录。问答回到 2020 年完成的 Mellanox 收购：Teter 表示，为获中国监管批准，英伟达曾对 Mellanox 在以色列的工程业务作出承诺。Axios 于 12 月 8 日报道了这部分证词。

英伟达当年公布的交割金额为 70 亿美元。收购带来的高速互连可以把分散在多台服务器里的 GPU 连起来。对于频繁交换数据的训练任务，卡买到了，交换机和网卡跟不上，集群仍会在同步时等数据。

![Quantum-2 InfiniBand 数据中心组网图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/nv-quantum2.jpg)

*图片来源：NVIDIA 官方 Quantum-2 InfiniBand 产品页（取图日期），2026-12-09。*

## 2. 给 400 名研究者 Claude Code，半年后项目多开 14%

Anthropic 公布一项预注册随机试验：400 名原先未采用代码智能体的研究者拿到两个月免费 Claude Max，560 人进入对照组。半年后，试验组自报的新开实证项目多 14%，投稿或公开论文数却没有显著更多。

变化发生在实验台上。对受访者提交的一篇近期论文，试验组有 34% 报告用了 AI 清洗数据，对照组为 25%；稳健性检验的比例是 39% 对 28%。代码能帮人更快尝试一条路线，从结果到可发表论文还要走完后面的路。

![新开项目和投稿或公开工作论文的估计差异](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/rct-projects.jpg)

*图片来源：Anthropic Claude Code 随机对照试验（RCT）原图，2026-12-07。*

## 3. Claude 收紧针对通用加密的攻击性研究用途

据美联社 12 月 8 日报道，Anthropic 收紧了 Claude 用于寻找广泛使用加密方案弱点的用途。此前 Anthropic 和 OpenAI 称，两家公司各自在测试未发布模型时发现了一些现有密码学弱点，已向美国政府报告。

联合声明说，相关发现不影响 NIST 的后量子密码标准，两家公司计划把自身系统的迁移提前到 2027 年上半年，关键系统更早。这条新闻的变化在于，模型厂商开始同时改变模型给用户的能力边界和自己系统的升级时间表。

## 4. Grok Build 把云端 Agent 的方向盘交给整个线程

Cursor 更新日志宣布，团队成员现在可以在 Slack 或 Teams 线程里用 `@Build` 补需求、改方向，并继续跟进正在运行的云端任务。GitHub PR 里仍用 `@cursor`，Linear 和 Jira 等共享入口也在此次更新范围。

过去接手一个任务，常得先让发起人把本地对话转过来。现在同事可以在同一线程补一条复现路径，代码评审者也能在 PR 下直接纠偏。官方称共享入口以团队服务账户运行，并保留各用户自身的身份与权限。接手者须在同一团队且有仓库权限，团队也须开启共享跟进。

## 🇨🇳 国内 AI 观察

### 5. 蚂蚁 Ling-3.2-flash 把 DeepSWE 从 59.7% 拉到 72.1%

蚂蚁 inclusionAI 上传 Ling-3.2-flash 权重和模型卡。团队给出的 DeepSWE 成绩是 72.1%，上一版 Ling-3.1-flash-1019 为 59.7%，相差 12.4 个百分点。这个评测针对在既有代码库里完成多步工程任务，适合看版本间的代码能力变化。

一次得分背后还有推理配置、工具和运行环境。同一个模型接上团队自己的代码工具后，能否把改动控制在合适范围，仍要看它在真实仓库里的表现。

### 6. Vidu S3 放出两类权重，数字人和视频编辑走实时路线

生数科技与清华团队公开了 Vidu S3 的代码和模型权重，当前仓库给出 Avatar 和 Editing 两条路线。前者根据输入音频驱动人物，后者在视频流上按指令修改画面。技术报告里的游戏路线展示了第三种用法，当前放出的权重集中在前两项。

实时生成把等待时间变成了产品能力：视频会议里的数字人要跟上对方说话，直播画面改动也得跟得上播放。官方部署涉及多张 GPU，权重能下载和普通电脑能流畅运行，中间还有硬件门槛。

![Vidu S3 官方样片中的数字人口播和实时换装效果](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/vidu-demo.png)

*图片来源：生数科技 Vidu S3 官方仓库样片画面，2026-12-07。*

## 📦 GitHub Trending

北京时间 12 月 9 日早班截稿时抓取 GitHub 全球日榜。下列增量采用页面的“stars today”，总星标同次快照。

| 仓库 | 总星标 / 日增 | 值得点开的理由 |
| --- | --- | --- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 12,953 / +1,416 | 在 GPU、内存和 SSD 之间分配模型，给显存有限的本地机器多一条路。 |
| [rohitg00/ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 82,344 / +219 | 用实践教程串起 AI 工程的基本组件，适合从会调 API 走向会搭应用。 |
| [nodejs/node](https://github.com/nodejs/node) | 123,730 / +79 | JavaScript 运行时主仓；想追发布、运行时改动或跨平台行为可以从这里进。 |
| [helm/helm](https://github.com/helm/helm) | 30,707 / +60 | 把一组 Kubernetes 资源打进 Helm chart，让部署和升级有统一入口。 |
| [fluxcd/flux2](https://github.com/fluxcd/flux2) | 8,672 / +58 | 一套 Kubernetes GitOps 控制器，让集群持续跟随 Git 中的部署配置。 |

今天最有意思的变化都出现在交接处：让 GPU 等到彼此的数据、让团队接过运行中的任务、让初步分析真正走到论文。

## 🔗 引用链接

- [美国众议院委员会：Tim Teter 访谈记录发布页](https://chinaselectcommittee.house.gov/media/press-releases/chairmen-moolenaar-and-mast-release-complete-transcript-of-nvidia-general-counsel-tim-teter-s-transcribed-interview)
- [Axios：Mellanox 并购条件报道](https://www.axios.com/2026/12/08/nvidia-china-mellanox-deepseek-jensen)
- [NVIDIA：Mellanox 收购完成公告](https://nvidianews.nvidia.com/news/nvidia-completes-acquisition-of-mellanox-creating-major-force-driving-next-gen-data-centers)
- [Anthropic：代码智能体与社会科学随机试验](https://www.anthropic.com/research/social-science-rct)
- [美联社：Anthropic 收紧 Claude 密码学用途](https://apnews.com/article/d5b36b40e9086d99e62387ff016e37dc)
- [TechCrunch：Claude 的加密研究用途更新](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
- [Anthropic 与 OpenAI：密码学研究联合声明](https://www.anthropic.com/news/joint-statement-cryptography)
- [Cursor：Multiplayer Agents Everywhere you Work](https://prod.cursor.com/en-US/changelog)
- [蚂蚁 inclusionAI：Ling-3.2-flash 模型卡](https://huggingface.co/inclusionAI/Ling-3.2-flash)
- [生数科技：Vidu S3 官方仓库](https://github.com/shengshu-ai/Vidu-S3)
- [GitHub Trending 全球日榜](https://github.com/trending?since=daily)
