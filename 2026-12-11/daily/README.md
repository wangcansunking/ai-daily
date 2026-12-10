---
title: "OpenAI派16个智能体改车，Gemini 4进7款编程工具 | AI 日报 | 2026-12-11"
date: "2026-12-11"
weekday: "星期五"
slug: "ai-daily-2026-12-11"
category: "ai-daily"
description: "从马自达整车仿真到谷歌编程试点，七条 AI 新闻加五个 GitHub 热榜项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261211-daily.png"
batch: "morning"
cover_style: "magazine-collage"
---

# OpenAI派16个智能体改车，Gemini 4进7款编程工具 | AI 日报 | 2026-12-11

AI 把马自达车头改得更顺风，整车阻力却先涨了。OpenAI 等到四组智能体一起改车尾、车轮和车头，才在仿真里把 CX-5 的整车阻力压低 9.3%。同一轮消息里，谷歌把 Gemini 4 送进七款第三方编程工具，小米把眼动追踪和 4K 相机装进了 2799 元的眼镜。

## 要点速览

- OpenAI 与马自达公布汽车工程实验，16 个智能体在整车气动仿真里做设计接力。
- Anthropic CEO 当选《时代》年度人物，谷歌开放个人 Ultra 的第三方编程试点。
- 国内两条小米新消息分别来自眼镜发布会和模型实验室，宇树也公开了 G1 遥操作代码。
- GitHub 官方全站日榜上，Zed 的 Rust 图形框架新增 918 星。

## 大厂头条

### 1. OpenAI 给 CX-5 派了 16 个智能体

Astra 用 Codex 调用工程软件。车头一块连接格栅和引擎盖的板件，在约 24 小时内试了几十种改法，局部总压亏损比量产件低 12.8%。马自达改用更高保真的整车仿真，发现流过车头的气流反而让车尾多出了阻力。

团队随后把 16 个内部模型智能体分成四组，让它们共享设计发现。把尾翼、车尾边角、车头和车轮附近的改动合到一起后，较长时间的 OpenFOAM 仿真估算整车阻力低了 9.3%。这两个百分比分别来自局部和整车任务，衡量的是不同指标。

![DrivAer geometry 参考车形状及风洞模型](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-drivaer-geometry.png)

*图片来源：Ashton 等 DrivAerML 论文图 1（参考车），2025-04-17。*

### 2. 《时代》把年度人物给了 Anthropic CEO

《时代》12 月 10 日公布，Anthropic 联合创始人兼 CEO Dario Amodei 当选 2026 年度人物。长篇报道把焦点放在一家模型公司怎样用自己的模型做下一代模型，并援引 METR 在 Anthropic 驻场 11 周的独立观察。

METR 说，访谈与问卷结果支持能力研发速度可能翻倍的估计。研究团队同时指出，内部评测偏向容易判分的任务，招聘、算力与研究组织等因素也可能贡献增长。这个数字的观察对象是 Anthropic 的能力研发。

### 3. Gemini 4 进七款第三方编程工具

谷歌让个人 Google AI Ultra 订阅者在 OpenCode、OpenClaw、Amp 等七个指定入口接入 Gemini 4。试点到 2027 年 1 月 9 日，第三方工具有独立用量额度，谷歌自家的 Antigravity 用量另算。

用户在工具的模型供应商设置里连接订阅账户，再返回原来的工具选模型。对已经把快捷键、插件和项目配置磨顺手的开发者，这次变化最直接的好处是模型能换，工作环境可以照用。

### 4. Exa 融资 5 亿美元，给智能体找资料

Exa 宣布完成 Menlo Ventures 领投的 D 轮，融资 5 亿美元、估值 70 亿美元。它做的是给软件调用的搜索，把网页和其他资料变成智能体能检索、引用并继续处理的结果。

搜索对智能体的意义在于中途还能再查。一份行业简报可能先找公告，再按时间补上下文，最后逐条追到原文。这类循环给检索服务带来了需求，也把资料覆盖和来源质量变成了产品差异。

## 🇨🇳 国内 AI 观察

### 5. 小米 2799 元眼镜，把「你正在看哪」交给 AI

小米发布 AI 眼镜 Pro，商城标价 2799 元，支持 4K 第一人称录像、眼动追踪和实时 AI 问答。官方展示的场景包括看菜单时识别和翻译。小米给出的 16 小时是综合续航，和连续 4K 录像属于不同使用条件。

![Xiaomi glasses 小米 AI 眼镜 Pro 双尺寸产品图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-xiaomi-glasses.png)

*图片来源：小米发布会物料，IT之家刊载，2026-12-10。*

### 6. 小米把 22 层走两遍，7000 亿参数只多 0.74%

小米与上海交大的 MiMiMo 让模型第二次经过同一个 22 层模块，两遍共享专家权重。三项智能体测试的成绩接近新增 38% 参数的独立复制方案，比较是在相同计算量下做的。论文先公开，团队在 12 月 10 日披露技术细节。

![MiMiMo architecture 循环架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-mimimo-architecture.png)

*图片来源：小米 MiMo 与上海交大 MiMiMo 预印本图 2，2026-12-08。*

### 7. 宇树把 G1 的 29 自由度全身遥操作放出来

宇树公开了 Apache 2.0 的 UnifoLM Decoupled WBT 仓库，面向 G1 的 29 自由度全身遥操作。README 展示了行走转向、下蹲和行走时伸手取放物体的模拟。对做人形机器人模仿学习的团队，示范的稳定性会直接影响下游训练。

![Unitree locomotion G1 遥操作行走演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-unitree-locomotion.png)

*图片来源：宇树 UnifoLM Decoupled WBT README 行走演示截帧，2026-12-10。*

## 📦 GitHub Trending

北京时间 12 月 11 日早间抓取 GitHub 官方全站与 Rust 分类日榜。新增数使用榜面当时标注的「stars today」。

| 日榜项目 | 总星标 / 榜面新增 | 值得点开的理由 |
| --- | ---: | --- |
| 全站 #8 zed-industries/gpui | 4,441 / +918 | Zed 团队的 Rust 界面框架，走 GPU 加速路线，适合研究编辑器这类高交互桌面软件。 |
| 全站 #9 koala73/worldmonitor | 92,219 / +357 | 把航运、市场和地缘数据放在同一张地图上，也提供 REST API 和 MCP 入口。 |
| 全站 #10 MiniMax-AI/minimax-code | 2,953 / +200 | MiniMax 的编程智能体项目，可从仓库了解它怎样分配上下文与工具调用。 |
| 全站 #11 elastic/elasticsearch | 79,411 / +233 | 老牌开源搜索引擎重回全站热榜，全文、向量和过滤可以放进同一套检索系统。 |
| Rust #3 juspay/hyperswitch | 46,471 / +233 | 把多个支付渠道、路由和对账接在同一平台，可用来理解支付编排如何避免把业务锁死在单一渠道。 |

榜上星数体现的是关注度。GPUI 值得从交互组件读起，World Monitor 的价值在数据入口，Elasticsearch 则适合用自己手头一批文档看混合检索的实际表现。

今天最值得记住的是马自达的车头反转：AI 能试的方案越多，团队越需要选对衡量整套系统的指标。

## 🔗 来源

- [OpenAI 与马自达工程实验](https://openai.com/index/mazda-openai-automotive-design-astra/)
- [DrivAerML 研究论文](https://arxiv.org/abs/2408.11969)
- [TIME 年度人物](https://time.com/article/2026/12/10/person-of-the-year-2026-dario-amodei/)
- [METR 对 Anthropic 的独立评估](https://metr.org/blog/2026-11-05-anthropic-ai-rd-acceleration-assessment/)
- [Google AI Ultra 试点公告](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
- [Exa 融资公告](https://exa.ai/blog/announcing-series-d)
- [小米商城产品页](https://www.mi.com/shop/buy/detail?product_id=25988)
- [IT之家发布会现场](https://www.ithome.com/1/040/115.htm)
- [MiMiMo 论文](https://arxiv.org/abs/2612.13385) · [12 月 10 日报道](https://cn.technode.com/post/2026-12-10/xiaomi-mimimo-looped-language-model/)
- [宇树 G1 全身遥操作仓库](https://github.com/unitreerobotics/unifolm-decoupled-wbt)
- [GitHub 官方全站日榜](https://github.com/trending?since=daily)
- [Rust 官方日榜](https://github.com/trending/rust?since=daily) · [Hyperswitch](https://github.com/juspay/hyperswitch) · [GPUI](https://github.com/zed-industries/gpui) · [World Monitor](https://github.com/koala73/worldmonitor) · [MiniMax Code](https://github.com/MiniMax-AI/minimax-code) · [Elasticsearch](https://github.com/elastic/elasticsearch)
