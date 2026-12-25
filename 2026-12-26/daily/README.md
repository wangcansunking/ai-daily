---
title: "AI 早报：腾讯云单日建超千万沙箱，美国拟管云端算力"
date: "2026-12-26"
weekday: "星期六"
slug: "ai-daily-2026-12-26"
category: "ai-daily"
description: "腾讯云披露 MiniMax 训练沙箱峰值，美国芯片法案拟覆盖远程访问，海目星发布无接触晶圆检测设备。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-daily.png"
batch: "morning"
cover_style: "conceptual-3d"
---

# AI 早报：腾讯云单日建超千万沙箱，美国拟管云端算力

腾讯云称，MiniMax 后训练曾单日创建超千万个沙箱。美国国会送签的芯片法案拟管远程租用算力。

## 要点速览

- 特朗普重申会签芯片出口法案，截至发稿未核实签署。云端访问的对象与合计算力门槛都要匹配，尚非已实施的通用禁令。
- Cerebras 投资者质疑设备寿命，相关指控尚无法院认定。
- 单日峰值超千万是创建次数，不是同时在线；性能为腾讯云披露，未见 MiniMax 独立复核。
- 海目星按面积折算，4 英寸晶圆全检约需 11 分钟。马斯克对 2027 年的判断仍是个人预测。

## 海外大厂

### 芯片留在机房，远程访问也可能要许可

12 月 25 日早，NBC 播出特朗普答问。他重申会签芯片出口管制法案，希望保护最先进的芯片，同时继续卖其他芯片。

送签稿 S.6088 按芯片和收货方分档，未要求英伟达全线停售。截至发稿未核实签署。

若成法，商务部须在 60 天内公布最终规则，划定经互联网或云服务远程访问芯片的合计算力门槛。对象与合计算力门槛都要匹配，尚非已实施的通用禁令。

### Cerebras 一块晶圆能用几年？

OpenAI 推理算力供应商 Cerebras 遭投资者起诉。诉状于美国当地时间 12 月 22 日提交，25 日律所发布公告，Tom’s Hardware 跟进报道。

原告质疑设备按 3 至 5 年折旧的依据。晶圆级芯片寿命可能仅 1.5 至 2.5 年，系诉状转引 10 月做空报告的估计，非独立实测。该说法尚无法院认定，未核实双方合作有变。

![Cerebras 晶圆产品照，非寿命检测图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-daily-cerebras-wafer-toms-hardware.jpg)

*图片来源：Tom’s Hardware，2026-12-25。*

### vLLM 接上 Anthropic 消息接口

vLLM 0.36.0 通过 FlashAttention 4 支持英伟达 Hopper 原生 FP8-KV 注意力计算。

Rust 前端新增 /v1/messages 和 /v1/messages/render，兼容 Anthropic 消息格式。Claude 权重并未因此开放。

### Meta 爬虫六天向一家网站发出 7,660 次请求

NewsCompass 称，12 月 20 日至 25 日，Meta 爬虫访问了 3,885 个网址，6,305 次请求拿到了页面。

Facebook 自己却对多款外部 AI 爬虫关闭了大部分路径。单站日志未经独立复核，无法证明页面进了训练集。

## 国内 AI

### 腾讯云称 MiniMax 后训练单日创建超千万沙箱

腾讯云举例，2,000 道题各同时试 32 种解法，一轮需 6.4 万个独立环境。

双方打磨了超 20 项沙箱功能。模型可中途保存快照，从快照分头试不同解法，省去重复安装软件的时间。

腾讯云称，Agent Runtime 启动约需 60 毫秒。该数据与下表创建量均未见 MiniMax 独立复核。

| 镜像组合 | 每分钟可创建沙箱 |
| --- | --- |
| 不同镜像 | 16 万个 |
| 相同镜像 | 60 万个 |

### 大晓展示零售和洗衣机器人

大晓机器人在上海展示晓满、晓新和晓途，分别面向即时零售、酒店洗衣和开放环境自主作业。以上据中国青年报记者王烨捷现场报道，未见厂商完整公告。

通用模型拆解任务、安排工具，开悟世界模型 Kairos 3.2 预测动作结果，再由设备执行。现场展示不能说明量产规模。

![大晓机器人 Daxiao 机械臂取放演示现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-daily-daxiao-robot-launch.jpg)

*图片来源：中国青年报，2026-12-25。*

### 腾讯开放 DeepSeek 草稿权重

腾讯开放了适配 DeepSeek V4.1 Flash 1214 的 DSpine2 草稿权重。小模型先写几个词元，主模型批量检查，采纳越多，下一轮起点越靠后。

腾讯用 SpecDiag 测试，每步给 5 个候选，DSpark 加权平均接受长度为 3.44，DSpine2 为 3.88。给 8 个时后者达 4.42。接受长度不等于加速倍数。

![DSpine2 官方架构图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-daily-tencent-dspine2-architecture.png)

*图片来源：腾讯 DSpine2 模型卡，2026-12-25。*

## 硬件科技

### 海目星隔空点亮微米级芯片

海目星发布 Micro LED 晶圆无接触电致发光检测设备，用外部电场点亮芯片，在巨量转移前筛出坏点，无需探针逐一接触。设备发布不等于批量交付。

按厂商折算，4 英寸晶圆全检约需 11 分钟。对 15×25 微米芯片，单个视场能测超 3,500 颗。据厂商转述的客户测试，漏检率低于 0.1%，未见独立复测。

![Hymson 海目星无接触检测设备产品图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-daily-hymson-microled-ncel.png)

*图片来源：快科技，2026-12-25。*

### 酷派预告第二代阔直板手机

据快科技刊载的酷派账号截图，酷派旗下方块数码预热海报只写了「7.* 英寸」，未公布具体对角线长度、屏幕比例和真机外观。

### 七彩虹千元主板配双 PCIe 5.0 M.2 插槽

据 IT 之家和快科技，七彩虹战斧 B850M 超级黑刃 V15 开售，两个 M.2 插槽均升级到 PCIe 5.0 ×4，DrMOS 从 55A 升到 60A，还加了显卡快拆。

据快科技，京东自营首单价为 998.52 元。双盘能否同时跑满还取决于处理器和通道分配，未获 V15 独立官方规格页或双盘满速实测。

![七彩虹战斧 B850M 主板商品宣传图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261226-daily-colorful-b850m-v15.png)

*图片来源：快科技，2026-12-25。*

## 🗣️ 大佬说

12 月 25 日 13 时 17 分，马斯克在 [X](https://x.com/elonmusk/status/2136330436267622853) 转引 Max Tegmark 旧访谈时预测，2027 年数字超级智能将在所有事情上超越几乎所有人，也许是所有人。

「所有事情」没有明确的衡量方法。这是马斯克个人预测，不能归给受访者，也不代表 Grok 发布计划。

## 🧩 热门 Skill

以下两款 Skill 和三个项目均未安装实测，星数取自 GitHub 整仓快照。

- 花叔（alchaincyf）的 [huashu-design](https://github.com/alchaincyf/huashu-design/tree/v4.1.0)（32,838 星）在 12 月 24 日推荐的 v3.6.0 后迎来大改，v4.0 加入可编辑 PPTX，v4.1 要求网页、App 和演示稿先取图再排版，另给了三套以图为主的网页模板。
- 花叔的 [darwin-skill](https://github.com/alchaincyf/darwin-skill/tree/v3.1.0)（7,449 星）用成品盲评决定是否保留修改，v3.1 把快照、配对、计票和回滚交给脚本，收紧「略好」票的采信条件。作者仅对单个 Skill 各跑一次，最终版未完整复测耗时，不能据此推算普遍提速。

## 📦 GitHub Trending

- [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 居全站日榜第一，新增 2,386 星，累计 77,430 星。手机本机能跑 DeepSeek Harness，也能切到 Claude Code、Codex，或用 SSH 连回电脑。
- [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) 全站日榜第 13、Python 日榜第 5，两个榜单均报日增 127 星，只计一次，累计 7,335 星。它把角色动作和地图拼成浏览器可玩的 2D 游戏原型，v1.0.1 修复部分图片粉底残留问题。
- [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) 居 TypeScript 日榜第 12，新增 473 星；TypeScript 周榜第 4、本周 +993，日周不合计。累计 8,577 星。Anthropic 这款研究预览工具用系统沙箱和网络代理限制本地 Agent 或 MCP 服务的读写和联网权限，无需容器。

## 来源

- [NBC 新闻答问](https://www.nbcnews.com/nightly-news/video/trump-says-he-will-sign-chips-export-control-bill-275871813800)
- [美国政府出版局送签稿](https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm)
- [白宫总统行动](https://www.whitehouse.gov/presidential-actions/)
- [Cerebras 投资者诉状](https://storage.courtlistener.com/recap/gov.uscourts.cand.487718/gov.uscourts.cand.487718.1.0.pdf)
- [律所公告](https://www.compuserve.com/pf/story/0022/20261225/9902081.htm)
- [Tom’s Hardware 晶圆报道](https://www.tomshardware.com/tech-industry/artificial-intelligence/worlds-largest-chip-is-wearing-out-far-faster-than-cerebras-told-investors-lawsuit-alleges-short-seller-pegs-real-lifespan-at-1-5-to-2-5-years-wafer-scale-system-measured-idling-at-80-percent-of-its-rated-power-versus-20-percent-for-nvidia-gpus)
- [vLLM 发布说明](https://github.com/vllm-project/vllm/releases/tag/v0.36.0)
- [NewsCompass 日志](https://newscompass.live/metas-ai-bot-came-to-us-7660-times-in-six-days-facebook-tells-such-bots-to-keep-out/)
- [Facebook 爬虫规则](https://www.facebook.com/robots.txt)
- [腾讯云与 MiniMax](https://news.qq.com/rain/a/20261225A09QW800)
- [中国青年报现场报道](https://news.qq.com/rain/a/20261225A0HZSN00)
- [腾讯代码提交](https://github.com/Tencent/DSpine/commit/3408a47989c9e4d9b2c7bc714e6d149f3c7b5d3f)
- [DSpine2 模型卡](https://huggingface.co/tencent/DeepSeek-V4.1-Flash-1214-DSpine2-b8/blob/2cb6d68d0533f9c227490f6c9a4f9cbe1023f364/README.md)
- [快科技海目星报道](https://news.mydrivers.com/1/1176/1176093.htm)
- [酷派预热海报](https://news.mydrivers.com/1/1176/1176123.htm)
- [IT 之家主板规格](https://www.ithome.com/1/047/660.htm)
- [快科技渠道价格](https://news.mydrivers.com/1/1176/1176168.htm)
- [马斯克原帖](https://x.com/elonmusk/status/2136330436267622853)
- [Elon Explained 引文](https://elonexplained.com/news/2026/12/elon-musk-digital-superintelligence-2027/)
- [访谈原节目](https://crooked.com/podcast/how-democracy-can-save-itself-from-runaway-ai/)
- [huashu-design v4.1](https://github.com/alchaincyf/huashu-design/releases/tag/v4.1.0)
- [huashu-design v4.0](https://github.com/alchaincyf/huashu-design/releases/tag/v4.0.0)
- [darwin-skill v3.1](https://github.com/alchaincyf/darwin-skill/releases/tag/v3.1.0)
- [GitHub 全站日榜](https://github.com/trending)（各榜均为北京时间 12-26 03:51 左右快照）
- [Python 日榜](https://github.com/trending/python?since=daily)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [TypeScript 周榜](https://github.com/trending/typescript?since=weekly)
- [dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)
- [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge)
- [sandbox-runtime](https://github.com/anthropics/sandbox-runtime)
