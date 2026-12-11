---
title: "Anthropic算力园区停工，千问把声画写进1个文件 | AI 日报 | 2026-12-12"
date: "2026-12-12"
weekday: "星期六"
slug: "ai-daily-2026-12-12"
category: "ai-daily"
description: "六条 AI 要闻和五个 GitHub 日榜项目，从算力园区到冷冻电镜与可编辑的多模态代码。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261212-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# Anthropic算力园区停工，千问把声画写进1个文件 | AI 日报 | 2026-12-12

一份最高 446 亿美元的算力协议，也没能让 Monarch 工地继续全速开工。另一边，OpenAI 把 GPT-6.2 Astra 拉进 100 项冷冻电镜任务，千问则把一段有声动画塞进一个可编辑文件。这个早晨，最值得看的数字分别出现在工地、实验室和设计台上。

## 要点速览

- 英伟达支持的 Nscale 暂缓 Monarch 施工，一期设计容量为 1.38 吉瓦。
- OpenAI 和 Ligo 发布冷冻电镜分析基准，Astra 在部分样本上接近专家结果。
- FLUX 背后的 Black Forest Labs 买下机器人团队，千问发布可编辑的多模态原型。
- GitHub 日榜里，从跨平台 iOS 构建到检索型推理都有新面孔。

## 大厂头条

### 1. 1.38 吉瓦园区暂停施工，Anthropic 等交付

Nscale 宣布分阶段暂停西弗吉尼亚州 Monarch 的施工，待项目融资落实。E24 报道，Nscale 随后公开否认了出售园区的传闻。园区一期设计承载 1.38 吉瓦 AI 算力，远期 8 吉瓦以上仍是分期扩建规划。

Anthropic 招股书列出的 GPU 服务协议最高约 446 亿美元，费用随算力交付并获接受后开始累积。运营商必须先筹钱建楼、供电和装机。这个项目把订单金额和实际可用算力之间的距离摆到了台面上。

![Monarch 数据中心工地航拍](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261212-site-afp.jpg)

*图片来源：Jim Watson／AFP／NTB，经 E24 刊登，2026-12-11。*

### 2. OpenAI 让 Astra 对上 100 项冷冻电镜任务

OpenAI 和 Ligo Biosciences 发布 CryoAnalysisBench，用实验数据衡量密度图重建、原子模型构建与局部分辨率改善。GPT-6.2 Astra 在部分样本上交出了接近专家的结果，小型、不对称结构上的表现则明显下滑。

论文的价值在于把成功与失利都摊开。几张可辨认的重建图只是开头，结果还要接受分辨率与结构吻合度等指标比较。对科研团队，这比一个合并后的模型排行榜更容易对照实际工作。

![Astra 与专家的冷冻电镜图（cryo-EM）对比](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261212-cryo-maps.png)

*图片来源：Ligo Biosciences 与 OpenAI 的 CryoAnalysisBench 论文图 1，2026-12-10。*

### 3. FLUX 背后的团队用九位数交易买下机器人公司

Black Forest Labs 宣布收购苏黎世团队 mimic robotics，并成立机器人部门。具体价格未披露，官方称交易金额为九位数。公司计划把生成模型与 mimic 的工业机器人结合，瞄准装配、包装等工作。

生成模型能给出下一帧画面，产线则需要把预测转换成恰当的抓取、力道和轨迹。收购让 FLUX 团队同时拿到机器人、真实操作数据和部署场景。两家公司原有的技术合作，也由此进入同一个组织。

![mimic 机器人进行物件操作](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261212-bfl-mimic.jpg)

*图片来源：Black Forest Labs，经 WIRED 刊登，2026-12-10。*

## 🇨🇳 国内 AI 观察

### 4. 千问把四种输出写进一个文件

Qwen-SVG 的 4.4 秒演示，把图形路径、动画关键帧、字幕和音频数据写进同一份代码。调整茶杯抬起来的时间，只要去找对应的动画节点。声音用一组量化系数表达，由脚本重新合成。

这条路线很适合频繁迭代的短动画和界面素材。团队当前提供论文和示例说明，权重与推理程序尚未公开。生成源码能不能接进日常制作，还得看更长、更复杂的项目能否保持清晰的结构。

![Qwen-SVG 单份文档生成有声场景](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261212-qwen-scene.png)

*图片来源：Qwen-SVG 技术报告图 2，2026-12-09。*

### 5. DeepSeek 被曝考虑以约 2500 亿美元估值赴沪上市

路透援引两名知情人士报道称，DeepSeek 考虑以约 2500 亿美元估值上市，目标在 2027 年 2 月初前提交上海上市文件。报道发出时，DeepSeek 未回应置评请求。估值与时间表均来自知情人士。

这对行业的意义是，公开市场可能要给一家以开放权重模型打出声量的中国公司定价。模型研发、大规模推理和算力采购需要的长期资金，届时会从外界猜测变成投资者希望读到的经营指标。

## 创作工具

### 6. Midjourney V9 成为默认，提示词上限增至 4 倍

Midjourney 官方文档记载，V9 于 12 月 9 日成为默认版本，提示词长度上限达到 V8.2 的四倍，并提供 4096 像素放大及 Thinking 模式。官方也称，长文字、小物体和细密纹理的生成有所改善。

这次最直接受益的是要同时交代文字、布局和物件关系的图。更长的提示词能放下详细要求，图里一处文字排错或局部变形，依然可能让整张图返工。官方样例提供了观察变化的入口。

## 📦 GitHub Trending 五个热门项目

星数取自北京时间 12 月 12 日早班保存的 GitHub 官方日榜。今日新增沿用榜单的统计口径。

| 仓库与榜位 | 总星 | 今日新增 |
| --- | ---: | ---: |
| khazix-skills · 全站第 5 | 23,434 | +175 |
| PraisonAI · 全站第 9 | 10,021 | +24 |
| weave-os/router · 全站第 11 | 5,987 | +93 |
| xtool · 全站第 15 | 17,411 | +531 |
| usemoss/moss · Python 第 12 | 4,560 | +516 |

- **khazix-skills** 把选题分析、存储分析和多模型协作等任务装成技能包，供 Claude Code、Codex 等工具复用。想试时可以先挑一项重复频率最高的任务。
- **PraisonAI** 是面向本地运行的 Python 智能体框架。适合手头已有本地模型、又想把一段重复流程串起来的开发者。
- **weave-os/router** 在代理和模型端点之间做请求路由。不同难度的任务可以交给不同模型，省下多少得用自己的请求分布来衡量。
- **xtool** 用 SwiftPM 在 Linux、Windows 或 macOS 上构建和部署 iOS 应用，适合想把现有 Swift 项目带进跨平台开发环境的人。
- **moss** 把检索和模型推理放在同一套服务里，面向语音和长时间运行的智能体，项目提供 Python、TypeScript 与 OpenAI 兼容接口。

今天从 GPU 园区到生成模型，最清楚的进展都落在具体的交付物上：可用的机柜、可对照的实验结果，以及能接着改的源文件。

## 来源

- [E24｜Nscale 确认暂停施工并否认出售园区](https://e24.no/naeringsliv/i/Xo8rVW/nscale-avviser-planer-om-salg)
- [Nscale｜Monarch 园区](https://www.nscale.com/ai-infrastructure/monarch)
- [Anthropic｜GPU 服务协议](https://ipo.anthropic.com/documents/us/prospectus.pdf#page=193)
- [OpenAI｜CryoAnalysisBench 发布](https://openai.com/index/reconstructing-molecular-structures-with-ai/)
- [OpenAI 与 Ligo｜CryoAnalysisBench 论文](https://cdn.openai.com/pdf/cryoanalysisbench.pdf)
- [Black Forest Labs｜收购公告](https://via.ritzau.dk/pressemeddelelse/15341187/black-forest-labs?lang=en&publisherId=90446)
- [WIRED｜mimic 机器人与工厂应用](https://www.wired.com/story/black-forest-labs-acquires-mimic-robotics/)
- [Qwen 团队｜Qwen-SVG 论文及演示](https://arxiv.org/abs/2612.15631)
- [路透社｜DeepSeek 潜在上市，MarketScreener 转发](https://www.marketscreener.com/news/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-ce7850dbde81ff24)
- [Midjourney｜V9 与 4K 放大说明](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)
- [GitHub｜全站日榜](https://github.com/trending?since=daily) · [Python 日榜](https://github.com/trending/python?since=daily)
- [khazix-skills](https://github.com/KKKKhazix/khazix-skills) · [PraisonAI](https://github.com/MervinPraison/PraisonAI) · [router](https://github.com/weave-os/router) · [xtool](https://github.com/xtool-org/xtool) · [moss](https://github.com/usemoss/moss)
