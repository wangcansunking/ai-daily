---
title: "DeepMind近2.8万篇论文上Lean，台积电美国第五厂动土 | AI 日报 | 2026-12-07"
date: "2026-12-07"
weekday: "星期一"
slug: "ai-daily-2026-12-07"
category: "ai-daily"
description: "六条要闻与五个 GitHub 日榜项目，覆盖前沿数学、晶圆制造和内容平台。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ai-daily-2026-12-07.png"
batch: "morning"
cover_style: "magazine-collage"
---

# DeepMind近2.8万篇论文上Lean，台积电美国第五厂动土 | AI 日报 | 2026-12-07

谷歌 DeepMind 把成千上万篇论文的证明变成 Lean 4 代码，OpenAI 则把四维拓扑的六份手稿一起摆上桌。另一边，台积电在美国亚利桑那州敲下第五座厂的开工锤，YouTube 开始把纯 AI 歌曲移出订阅分成。这个周末的消息，从数学论文一路写到了芯片和音乐的生产现场。

## 要点速览

- DeepMind 公开 Formal Papers，外部快照数到 27,939 个论文形式化项目。
- OpenAI 的六份预印本提出两条构造奇异四维球面的路线，结论仍待学界独立检验。
- 台积电第五座美国亚利桑那州晶圆厂动土，南园区同步揭幕。
- 腾讯用 140 道开放数学题拉开模型差距，并公开一批成功和失败的轨迹。

## 大厂与前沿

### DeepMind 把论文变成可编译的证明

Formal Papers 将数学和计算机科学论文按发表时期放进 GitHub 仓库。i10X 12 月 5 日按元数据文件统计到 27,939 项，其中 27,286 项注明使用 Gemini 4。每篇独立绑定共享库 PaperLib，为研究者省掉一部分重复搭证明的工夫。

真正容易被忽略的是翻译这一步。Lean 内核能查出代码里的推导断点，却无法替你发现 AI 把原文的定义读窄了。DeepMind 也提醒，部分支撑定理暂以明确列出的公理接入。源码公开，让这些前提跟着证明一起可见。

![Formal Papers 条目按发表年份分布](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/lean-chart.png)

*图片来源：i10X 对 Google DeepMind 仓库的统计，2026-12-05。*

### OpenAI 连放六篇手稿，瞄准光滑四维庞加莱猜想

12 月 4 日更新的 OpenAI 数学仓库，给出两条构造奇异四维球面的路线，分别借助 Khovanov 同调和非阿贝尔单极子。打个比方，这些对象在拓扑意义上仍像同一个球，但进入微分几何的语言后，作者主张它们无法被光滑地变成标准球面。

若相关构造和论证成立，就会改写一个著名的四维拓扑问题。六份预印本把主张摊开到了足以讨论的程度，接下来需要专业同行逐段验证两条路线。

### 台积电美国第五座先进厂破土

台积电 12 月 4 日在凤凰城宣布第五座先进晶圆厂动土，同时为南园区揭幕。公司把这两件事装进同一个高产量制造集群计划。对 AI 芯片客户，厂房开工只开启了长跑，设备搬入、工艺认证和良率爬坡才会逐步把厂房变成能下单的产能。

园区的价值还在相邻环节。高端加速器需要先进制程晶圆，也需要封装、存储和测试配合。多座工厂能否把这套协作拉近，比典礼当天的投资口号更能说明交货能力。

![台积电（TSMC）第五座亚利桑那州晶圆厂动土现场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/tsmc.png)

*图片来源：TSMC 动土现场，美联社 Julia Demaree Nikhinson，经 Arizona’s Family 刊载，2026-12-04。*

### 英伟达季报延期，受管制产品出货进入复查

英伟达向美国证交会申报，无法按期提交截至 10 月 25 日的季度报告，并披露财务报告内部控制存在重大缺陷。公司同时重新评估在中国台湾的部分受管制产品出货及相关财务影响，表示计划在延期窗口内提交报告。

这份文件的分量在于，AI 芯片的跨境交付路线也成了需要重新说明的事实。公司称已确定的控制缺陷并未导致此前已出具的历史合并报表出现错报。出货复查的结论仍要等后续披露。

### YouTube 把纯 AI 歌曲移出订阅分账

YouTube 12 月 4 日宣布逐步把完全由 AI 生成的曲目排除在音乐订阅分成之外，并为自愿参加的艺人及其代表推出演唱声音识别工具。发现疑似仿声后，艺人可以决定是否申请移除。平台还会标注 AI 深度参与制作的歌曲。

可以播放、能否拿到订阅分账、声音权利人能否提出移除，今后是三件不同的事。批量生成的歌曲即便拿到播放量，也不会自动享有订阅分成。

## 🇨🇳 国内 AI 观察

### 腾讯混元公开 Hy4 数学轨迹，连做错的也放出来

腾讯混元本周公开 HYM140 实验，12 月 6 日这批素材引发讨论。团队报告，Hy4 在 140 道开放题上的单次通过率为 26.4%，同一横评中的 GPT-6.1 Sol 为 59.3%。换到多次尝试，腾讯报告 Hy4 解出 52 道，HyProver 工作流另给出 13 道的结果或研究材料。

![HyProver 的猜想、证明与评审流程](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/hy-flow.png)

*图片来源：腾讯混元 HyProver 官方工作流，2026-11-26。*

公开的 416 条轨迹经脱敏，属于 52 道题的八轮尝试，里面既有走通的，也有半途卡住的。失败路径让研究人员能看到，模型在哪一步丢失了假设，或者为何最后选择不提交证明。

![HYM140 单次通过率与平均 API 成本](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/hy-bars.png)

*图片来源：i10X 根据腾讯混元 HYM140 数据绘制，2026-12-06。*

## 📦 GitHub Trending

12 月 7 日北京时间早班取样，来自 GitHub 全语言日榜及语言日榜。增量采用榜页的「stars today」口径。

| 项目 | 日榜位置 | 总星 / 日增 |
| --- | --- | --- |
| RinDig/icm-architect | 全语言第 8 | 7,169 / +2,810 |
| Hao0321/Editkin | TypeScript 第 11 | 1,226 / +284 |
| LadybirdBrowser/ladybird | Rust 第 3 | 70,759 / +174 |
| GopeedLab/gopeed | Go 第 1 | 29,019 / +133 |
| krillinai/OpenCreator | TypeScript 第 12 | 14,898 / +99 |

- **icm-architect** 把跨文件项目拆成有目录、有顺序的智能体工作区。把一个来回传背景的任务拆开后，每步只需要加载相关材料。
- **Editkin** 把 AI 编辑指令落到本地视频时间线。自动剪完还能拉动剪辑点，适合已有素材、需要继续手工精修的创作者。
- **Ladybird** 自己做浏览器引擎，为习惯 Chromium 的前端团队提供另一套网页兼容环境。现阶段更适合跟踪引擎演进。
- **Gopeed** 用同一个界面管理 HTTP、磁力链等下载。对一台长期运行的家庭服务器，少装几个单用途下载器很实在。
- **OpenCreator** 把视频翻译、配音和剪辑接进同一个创作空间。已有长视频想试做多语言版本，可以从一段短素材开始。

**今天最值得记住的变化，是 AI 写出的东西开始连同依据和过程一起交到读者手里。**

## 来源

- [DeepMind Formal Papers 与 PaperLib](https://github.com/google-deepmind/formal-papers)
- [i10X 对 Formal Papers 元数据的统计](https://i10x.ai/news/deepmind-formal-papers-lean-4-gemini-4-27939-papers-refuted-results)
- [OpenAI 数学仓库 12 月 4 日更新记录](https://github.com/openai/math/blob/main/history.md)
- [台积电第五厂动土公告](https://pr.tsmc.com/japanese/news/3358)
- [英伟达向美国证交会提交的延期通知](https://www.sec.gov/Archives/edgar/data/1045810/000104581026000095/q3fy27nt10-q.htm)
- [YouTube 官方艺术家保护公告](https://blog.youtube/news-and-events/youtube-ai-music-artist-protections/)
- [腾讯混元 Hyra-results 与 HYM140 公开结果](https://github.com/Tencent-Hunyuan/Hyra-results)
- [腾讯混元数据与 i10X 横评图](https://i10x.ai/news/tencent-hy4-open-math-problems-hym140-gpt-6-1-sol-cost-checked)
- [GitHub Trending 全语言日榜](https://github.com/trending?since=daily) · [TypeScript 日榜](https://github.com/trending/typescript?since=daily) · [Rust 日榜](https://github.com/trending/rust?since=daily) · [Go 日榜](https://github.com/trending/go?since=daily)
- [icm-architect](https://github.com/RinDig/icm-architect) · [Editkin](https://github.com/Hao0321/Editkin) · [Ladybird](https://github.com/LadybirdBrowser/ladybird) · [Gopeed](https://github.com/GopeedLab/gopeed) · [OpenCreator](https://github.com/krillinai/OpenCreator)
