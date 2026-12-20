---
title: "苏姿丰在橡树岭：科研不靠一台 AI 超算包办"
date: "2026-12-19"
weekday: "星期六"
slug: "people-lisa-su-lux-frontier-2026-12-19"
category: "people"
description: "从 Lux 启用仪式的现场问答看 AI 快筛和高精度计算如何分工，以及每年约 350 万节点小时留给谁。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-lux-frontier-cover.png"
batch: "evening"
cover_style: "news-photo"
---

# 苏姿丰在橡树岭：科研不靠一台 AI 超算包办

到橡树岭看新电脑，可能是苏姿丰最喜欢的首席执行官工作之一。12 月 18 日美国东部时间，在 Lux 启用仪式上，她用这个意思开场。到了记者问答，她拿材料研究举例：让 AI 先找出值得细看的候选，再把高精度计算花在这些候选上。

## 要点速览

- 按官方回放自动字幕，苏姿丰用材料筛选解释 Lux 与 Frontier 背后的分工；字幕未经人工审校，本文采用转述。
- Lux 是面向 AI 与高性能计算的科研超算。仪式前它已对科研用户开放，11 月已有正式公开记录。
- Lux 每年约有 350 万节点小时，约半数留给美国能源部牵头的 Genesis Mission；其余留作按费率计价的专有用途。
- 苏姿丰把国家实验室的难题视作 AMD 提早接触工程挑战的机会；她举的是研发价值，未披露财务回报，也没有承诺科研提速。

![苏姿丰在橡树岭 Lux 启用仪式台上发言](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-lux-stage.jpg)

*图片来源：ORNL／AMD Newsroom。*

## 回到 Frontier 做到的那一步

美国当地 12 月 18 日下午的活动，对应北京时间 12 月 19 日凌晨至清晨。口头发言据回放的自动字幕转述，字幕未经人工审校；括号里标的是录像位置。书面直引来自 AMD 的现场报道。

苏姿丰在麻省理工学院取得电气工程博士学位，曾在 IBM 做半导体研发，后来加入 AMD，于 2014 年出任总裁兼首席执行官，如今兼任董事长。对她来说，橡树岭有一台机器可以说明芯片厂商为什么要参与科研设施的长期建设。

她在台上回顾，Frontier 成为全球首台达到百亿亿次量级的超算，是她担任 AMD 首席执行官以来最自豪的时刻之一（回放 23:11）。那是 AMD、美国能源部、实验室和系统合作伙伴的共同成果；她说的也不是眼前的 Lux 剪彩。

Frontier 把传统高性能计算推到新的规模。到了 Lux，实验室想把人工智能也放进科研流程，让同一团队能在建模仿真与训练推理之间切换。至于哪种方法放在哪一步，苏姿丰在回答记者时给出了比榜单成绩更具体的说法。

## 先筛材料，再花力气算细

AMD 现场报道引述苏姿丰的话说：“The ability to combine AI compute together with traditional compute is so powerful in terms of what we want to discover next.” 她讲的是把两种算力用在同一项探索里，没有说 AI 可以替代仿真。

按回放字幕，她随后在问答中举例：面对很大的搜索空间，可以先用 AI 做一轮计算，准确度未必有那么高，但可以快得多；有希望的材料候选再交给高精度计算（49:50 起）。她紧接着说，没有哪一种算力适用于所有问题（50:35）。

粗筛是为研究人员缩小范围，精算是为弄清留下的候选有什么性质。若粗筛遗漏了好材料，再精细的计算也找不回来；若每个候选一开始都精算，能看过的范围又会受限。具体如何取舍，得看科学问题本身。

比如研究团队希望找一种能在高温下保持稳定的材料，可以先让模型从大量可能的组合中提出一批候选，然后对其中较有希望的组合做更细的模拟。这个假设情景解释的是两步各自回答什么，并不是橡树岭已经完成的实验结果。

![Lux 实体机柜在 2026 年 7 月安装和集成](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-lux-install.jpg)

*图片来源：ORNL／AMD Newsroom，2026-12-18。*

这是一种工作流举例，不是 Lux 的固定提速承诺，也不意味着每个项目都要串行使用两台机器。实验室公布的 Lux 配置包括 AMD EPYC CPU、Instinct MI355X GPU、Pensando 网络和 ROCm 软件；整机由 HPE 提供，由橡树岭领导级计算设施代表美国能源部运营。

Lux 在 2026 年 11 月的 TOP500 位列第 14，HPL 实测为 220.79 PFLOP/s。这个数交代的是榜单上的线性方程组基准表现，不能拿来当 AI 训练吞吐，更不能据此比较它和 Frontier 在某项材料工作流上的快慢。

## 实验室有难题，AMD 能早点碰到它们

苏姿丰回忆和美国能源部长克里斯·赖特初谈合作时，关心的是能否把业界创新的速度带到政府合作项目里（24:29）。赖特在现场回忆，苏姿丰曾提出在十二个月内交付有规模的系统（36:16）。这是他对洽谈的回忆，不等同于合同或验收记录。

记者问到先进芯片供不应求时为何还要参加，按回放字幕，苏姿丰说，国家实验室解决的具体难题往往反过来推动技术；她以 Frontier 为例，解释 AMD 如何提早遇到技术挑战（53:53）。芯片、网络和软件得一起支撑科研负载，单看芯片参数回答不了所有系统问题。

HPE 高管特里什·达姆克罗格则把 Lux 放在能源部、橡树岭、HPE 与 AMD 长期合作的路径上，谈的是研究能力和整机交付（20:42）。她代表设备合作方，和苏姿丰解释各自为何参与一样，都不能当成独立性能评估。

![橡树岭 Lux 启用仪式五位出席者同框](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-lux-group.jpg)

*图片来源：ORNL／AMD Newsroom。*

## 每年约 350 万节点小时，怎么分

节点小时是占用一个计算节点一小时的计量，不等于 GPU 小时，也不是资金分成。橡树岭的运营方把机时大致分成两半。一半留给 Genesis Mission；这个项目由美国能源部牵头，把科研算力、科学数据和实验设施接起来。

| 机时安排 | 公开说明 |
|---|---|
| 约一半 | 留给 Genesis Mission |
| 约一半 | 按能源部用户设施费率计价的专有用途；AMD 可开发测试，并拿出部分机时给新合作方 |

TechTimes 报道，付费伙伴最少承诺六个月 17.5 万节点小时，设施访问说明也列出了这项要求。这是特定入口的门槛，不是所有公共科研用户的收费条件。AMD 会拿出部分机时给合作方，但公开资料没有交代各方到底用了多少。

同样一段机时，可以分在较小规模的任务上，也可以集中给一个大任务。对只需要偶尔运行短作业的小团队来说，累计承诺的规模，可能比一次作业能占用多少节点更能左右准入选择。

把机时单列出来，也能看清政策与机器的先后。AMD 在 2025 年 10 月就公布了 Lux 和 Discovery 两台系统的公私合作；白宫随后在 11 月正式设立 Genesis Mission。两台系统合计约十亿美元的投资不能全算到 Lux 一台，任务本身也不限于 Lux。

## 剪彩结束，科研才是下一步

2026 年夏天，设备已进入安装集成阶段；12 月的仪式并非首次开机。实验室 11 月已经公开宣布向科研用户开放。首批方向包括田纳西河谷的水资源研究，目标涉及水量、流量和水温预测，公开资料并未表明项目已经提高了预报准确率。

在这样的项目里，可以把模型生成的候选交给更精细的计算，再用独立观测判断结果；也可以比较在同样的研究预算下，组合工作流是否找到了原先没来得及考虑的方案。这里只是价值如何显现的例子，不是 Lux 项目已经交出的结果。

苏姿丰在橡树岭讲的分工很具体：用 AI 多找一些方向，再让高精度计算花在最值得追的地方。

## 来源

- [AMD Newsroom：官方回放页](https://newsroom.amd.com/news/lux-supercomputer-opens-livestream-replay/)；[Vimeo：完整录像](https://vimeo.com/1256507800/d4f39f11d1)
- [AMD Newsroom：现场报道与苏姿丰书面引语](https://newsroom.amd.com/news/powered-by-amd-the-lux-supercomputer-accelerates-us-science-and-sovereign-ai/)
- [橡树岭领导级计算设施：Lux 公开公告](https://www.olcf.ornl.gov/2026/11/16/lux-genesis-mission/)；[Lux 系统与访问说明](https://www.olcf.ornl.gov/olcf-resources/compute-systems/lux/)
- [AMD 投资者关系：苏姿丰](https://ir.amd.com/governance/board-of-directors/person-details/default.aspx)；[TOP500：2026 年 11 月榜单](https://beta.top500.org/lists/top500/list/2026/11/)
- [TechTimes：付费伙伴机时门槛](https://www.techtimes.com/articles/330885/20261117/lux-supercomputer-opens-oak-ridge-175000-node-hour-minimum-caps-paying-projects-five.htm)
- [白宫：Genesis Mission 行政令](https://www.whitehouse.gov/presidential-actions/2025/11/launching-the-genesis-mission/)
- [AMD Newsroom：Lux 与 Discovery 合作公告](https://newsroom.amd.com/news/amd-powers-u-s-sovereign-ai-factory-supercomputer/)
