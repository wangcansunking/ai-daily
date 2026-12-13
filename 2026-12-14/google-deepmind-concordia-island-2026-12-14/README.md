---
title: "谷歌让100个AI住进小镇，5个模型谁会忘掉失业？"
date: "2026-12-14"
weekday: "星期一"
slug: "google-deepmind-concordia-island-2026-12-14"
category: "big-tech-models"
description: "Google DeepMind 等用同一座虚拟小镇，比较五个基座与三种决策流程下的长期行为。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261214-island.png"
batch: "morning"
cover_style: "cinematic-scifi"
---

# 谷歌让100个AI住进小镇，5个模型谁会忘掉失业？

如果一个 AI 居民第 6 天丢了工作，第 11 天出门买咖啡时，还会被这件事影响吗？Google DeepMind 等研究人员把 100 个模型角色放进一座虚拟小镇，让它们上班、聊天、回家，再比较 5 个模型和 3 种决策方式。意外之处在于，同一个模型换一套决策流程，能从迅速忘掉失业，变成几天都走不出来。

## 要点速览

- Concordia Island 的主实验把 5 个模型与 3 种决策逻辑交叉组合，共 15 种条件。
- 每个条件模拟 100 个角色，运行约 12.5 个虚拟日，研究者在第 6 天引入事件。
- Gemma 4 使用 ESA 决策逻辑时，失业组生活满意度从 4.3 降至 1.25，第 11 天仍低于 2.1。
- 论文用同一套沙盒记录了另一类现象：有的角色反复盯着邻居，或执着于梳理每天的家务。

## 小镇用文字运转

Concordia Island 有住宅、工作地点和公共空间。居民带着各自的人设进场，设定包括职业、文化身份、性格、旧事与人际关系。

谁会在一天结束时聊上几句，谈话题目会不会绕回房租或工作，取决于角色所处的情境和模拟过程中生成的行动。

![Concordia Island 小镇地图与 100 个角色的实验流程](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-island-1.jpg)

*图片来源：Google DeepMind 等《Concordia Island》论文图 1，2026-12-10。*

论文里的地图把活动地点和居民画出来。底层环境通过文本表示空间、时间和社会状态。研究者还能沿着每个角色的日志往回读，追踪它听到了什么，下一次碰面时是否提起，那件事又有没有改变后来几天的选择。

这种布置捕捉了单轮聊天题很难观察的部分。给聊天机器人一句“我失业了”，它通常能给出通顺回应。小镇实验把这句消息放入一串日常事件里，隔几天再看同一个角色是否依然有不同的作息、行为或自我评价。

## 同一个模型跑出三条曲线

参与比较的基座是 Gemma 3、Gemma 4、Gemini 2.5 Flash、Gemini 3.8 Flash 和 Qwen3-30B-A3B。每个基座都搭配三种决策逻辑运行。

控制组为研究者提供同一时间跨度内的对照，主实验在第 6 天引入失业或遭抢事件。

| 决策逻辑 | 角色怎样选择行动 |
| --- | --- |
| Minimal | 依据眼前情境和上下文直接决定 |
| Rational | 通过更明确的推理选择行动 |
| ESA | 把记忆、情绪评估和情境角色纳入持续决策 |

ESA 的英文名是 Enacted Self Agent。可以把它想成给角色多留了几张会反复翻看的便签：之前出了什么事，此刻有什么感受，自己在这段关系里该怎么行动。

每次重新决策都有机会把旧事件拉回当前，而事件通常会在不断变长的上下文里越埋越深。

![三种决策逻辑下 Gemma 4 的失业和遭抢生活满意度曲线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-island-2.jpg)

*图片来源：Google DeepMind 等《Concordia Island》论文图 2，2026-12-10。*

在 Gemma 4 的实例里，ESA 配置下的失业组生活满意度从 4.3 降到 1.25，到第 11 天仍在 2.1 以下。

换成 Minimal，分数虽然也在失业后下滑，却更容易回到起点附近。Rational 在论文中整体呈现居中的情况。

研究还把遭抢作为另一种事件。手机被抢会给日常生活带来突发冲击，失业则可能同时改变收入、身份和每一天的安排。研究者用这两种情境比较恢复轨迹，测试同一套角色机制是否会对持续压力和急性压力产生不同反应。

## 角色越能记事，也越容易钻进死胡同

研究者用量表比较角色的稳定性、情绪结构和对事件的反应，再翻读模拟行为与对话。这个组合很重要。一个角色连续几天给自己打相近的分，可能意味着性格设定稳定。

光看分数，读者很难知道它这几天是不是反复做着同一件小事。

![Concordia Island 角色事件前稳定性与事件后敏感性数据](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-island-3.jpg)

*图片来源：Google DeepMind 等《Concordia Island》论文图 3，2026-12-10。*

论文展示的偏差就出现在这儿。有的配置让居民反复追踪邻居的行踪，有的让房屋整理变得异常频繁。研究者称这类模式为吸引子。

一个念头在日志里留下痕迹，随后被情绪和记忆环节不断捞出来，角色就更可能沿着同一条路走下去。

在由 Claude Opus 4.6 担任评分者的定性评估里，15 个组合里抽样的角色没有一个进入最高等级。

这个结果有赖于论文的评分设计，读起来却很好理解：角色能做出短时间内像样的反应，也会在十多天里露出机械重复的痕迹。

![Concordia Island 五个模型的心理量表构念效度对照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261214-island-4.jpg)

*图片来源：Google DeepMind 等《Concordia Island》论文图 4，2026-12-10。*

可以把它和玩家在不同地图遇到的固定台词相比。小镇里的重复常常出现在不同的句子里，直到把几天的行动合在一起，才看出角色始终追着同一件事打转。

## 同样聊得像人，为什么几天后差距这么大

换一个基座，模型赋予角色的性格稳定性会变。保留同一个基座、换一套决策机制，角色遇上挫折后的行为轨迹也会变。

对制作长期 NPC、演练复杂情境或研究多智能体交互的人，这提供了比一次对话排名更扎实的比较起点。

人类量表给了研究者对比模拟角色的参照。论文里的“生活满意度”来自模型按设定生成的回答。要用这类沙盒推断真实社区会如何应对裁员或政策变化，仍需要独立的现实数据支持。

研究代码已经公开，后续实验可以换地图、角色和事件，也能沿着完整记录追溯行为变化。

虚拟小镇最有意思的地方，是它让人看到一段流畅对话结束之后，AI 居民接下来十几天究竟会怎么过。

## 来源

- [Concordia Island 原始预印本](https://arxiv.org/abs/2612.16981)
- [论文全文及实验图表](https://arxiv.org/html/2612.16981v1)
- [Google DeepMind Concordia Island 源码](https://github.com/google-deepmind/concordia/tree/main/examples/concordia_island)
