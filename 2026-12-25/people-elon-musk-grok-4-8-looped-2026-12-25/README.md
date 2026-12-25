---
title: "马斯克：Grok 4.8 将改用 1.8T 循环模型"
date: "2026-12-25"
weekday: "星期五"
slug: "people-elon-musk-grok-4-8-looped-2026-12-25"
category: "people"
description: "马斯克自报循环模型胜出，旧帖还留下了训练数据变化这条线索。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261225-grok.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# 马斯克：Grok 4.8 将改用 1.8T 循环模型

七天前，埃隆·马斯克给 Grok 排了一张时间表，连着两代模型都有了名字。到了北京时间 12 月 25 日早上，排在后面的那一个，拿走了前一个的版本号。

## 要点速览

- 据马斯克，Grok 4.8 改用原定给 4.9 的 1.8T 循环模型。1.7T 的后续安排和 4.9 的新底模都没说。
- “远好于”、强化学习中仍在提升、3.6T 已开训均属自报。优势幅度、任务指标和训练进度暂未证实，旧帖还提到数据大有改进。旧帖附图是内部代码评估的 NLL 损失曲线，不是 4.8 的公开基准或独立实测。
- 截至截稿，尚未核到 Grok 4.8 正式上线。官方目录仍推荐 Grok 4.7。圣诞节后不久推出测试版只是马斯克的预告，实际开测时间暂未证实。

## 一周前，1.7T 原拟作为 4.8 发布

12 月 25 日 6 点 08 分，马斯克在 X 上写道，“We decided to go with the 1.8T looped model for Grok 4.8, as it far outperformed the 1.7T unlooped.”

按他的说法，团队决定给 Grok 4.8 用上 1.8T 循环模型，原因是它的表现远好于 1.7T 非循环模型。

12 月 18 日上午 9 点 57 分，马斯克还说，已进入强化学习的 1.7T 会在下一周以 4.8 的名字推出。他当时就留了一句，虽然比 4.7 进步很大，还算不上领先。

按马斯克 12 月 18 日旧帖给出的旧路线图，1.8T 要在下一周结束当时阶段的训练，再转入强化学习，约三到四周后以 4.9 的名义推出。如今旧帖开头的一句插话值得重读。

他写的是 “which is looped and has much improved data”，既提了循环，也强调数据有很大改进。

| 马斯克的标记 | 12 月 18 日安排 | 12 月 25 日说法 |
| --- | --- | --- |
| 1.7T | 下周做 4.8 | 新帖用来比较，后续未说明 |
| 1.8T | 约三到四周后做 4.9 | 改做 4.8，已进入强化学习 |
| 3.6T | 平安夜开训 | 自报已经开训 |

新帖里那句 “The 1.8T is now in RL and climbing.” 只说它已经进入强化学习阶段，表现还在往上走。马斯克没有说，正在上升的究竟是哪项分数。

## 橙线只跑到半途

马斯克给旧帖配了一张拍自屏幕的图。白线一直伸向最右侧，橙线只走到半途左右，末段已经落到白色虚线下方。那条虚线标的是 1.7T 的最终值。

![旧帖附图中的内部训练 NLL 损失曲线，横轴为训练进度](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-grok-musk.jpg)

*图片来源：Elon Musk 在 X 的原帖，2026-12-18。*

这张内部代码评估图的横轴是训练进度，纵轴是负对数似然，简称 NLL。在同一批评估数据上，损失越低，说明模型给实际出现的内容分配的概率总体越高。

如果把它想成补全代码，模型给正确的下一个词元更高概率，就能在这项指标上得到好处。可要把一整个程序改对，它还得找对文件、理解调用关系，让修改通过测试。

后一件事，图里没有考。它也没有告诉读者，橙线走到这里用了多少张卡、跑了多少小时。两次训练各走一半，消耗的计算量完全可能不同。

所以，哪怕能从照片里读出两个点之间的距离，也不能把差值换成代码通过率，更推不出用户等一次回答要多久，或者解决一道题要花多少钱。

## 循环多跑一趟，哪类题会受益

约翰内斯·盖平（Jonas Geiping）等人在 2025 年 2 月公开了一项实验。团队让模型反复调用同一组网络层，上一轮算出的内部状态，交给下一轮继续加工。

这样做可以加深一次推理实际经过的计算路径。即使屏幕上没多出一行解释，模型内部也可能多算了几轮。复用权重省下了另存一套参数的空间，每多跑一轮仍要付出计算代价。

论文第一张图里，两类任务的曲线就很不一样。OpenBookQA 科学问答较早趋于平缓，GSM8K 数学应用题在更多轮计算后仍有显著提升。再往后，数学题曲线也逐渐走平。

这是研究团队用自己的模型做的实验。马斯克只给了一个 looped 的描述，外界还不知道 Grok 在哪些层循环，每道题跑几次，遇到容易的问题能否提前停下。

同样，1.7T、1.8T、3.6T 沿用他本人的标记。官方没交代这些数字如何计算独立参数、每次激活的参数和循环复用的部分。拿两个数字相除，得不出推理成本的涨幅。

这次比较连数据都变了。要把收益单独归给循环，至少得让两边用相同的数据，控制参数和计算预算，再比较多项任务。马斯克没有公开这样的实验。

## 他口中的模型生产线

12 月 18 日，马斯克用一句话概括团队的节奏。“Our C++ stack is driving the model production line well.” 他认为，C++ 技术栈正很好地支撑这条模型生产线。

同一条线上，一款模型在强化学习，另一款准备接上，更大的一款等着开训。七天之后，按照马斯克的新说法，第二款已经接过第一款的名字。

至于第三款，他先预告平安夜动工，随后写道 “The 3.6T looped model has started training”。两次消息都来自他本人，不能相互印证，也没给出可供比较的生产速度。

据马斯克，1.8T 表现远好于对照、强化学习中还在提高，3.6T 已开训。这些自报结果的优势幅度、任务指标和训练进度暂未证实。

## 用户还得等一张新图

9 月 21 日发布 Grok 4.7 时，官方给过一张 CursorBench 4.0 散点图。横向是每项任务的平均费用，纵向是成绩。图上的蓝点代表上一代 4.7。

![上一代 Grok 4.7 官方 CursorBench 成本与成绩图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-grok-13.png)

*图片来源：SpaceX Super Intelligence，2026-09-21。*

同日，独立评测机构 Artificial Analysis 还公布了自己的测试设置。它把 4.7 的推理强度调到 xhigh，测得智能指数 46 分，比 4.6 高 2 分。这两次评测都只提供了旧版的成绩。

马斯克这次给出的时间是 “Will release at least a beta version of it shortly after Christmas.” 也就是圣诞节后不久，至少推出一个测试版。

![开发者模型目录仍推荐 Grok 4.7](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-grok-models.png)

*图片来源：Grok 开发者文档，2026-12-07。*

截至截稿，尚未核到 Grok 4.8 正式上线。12 月 25 日晚班查阅时，Grok 官方新闻页未见 4.8 发布公告，开发者模型目录仍推荐 4.7。测试版也仅是预告，实际开测时间暂未证实，谁能先用、如何收费也未明确。

每天用 Grok 修代码的人还得等一场同题较量，看看换过底模的 4.8 能多修几个问题、每个要花多少钱。

## 来源

- [马斯克 12 月 25 日原帖（北京时间）](https://x.com/elonmusk/status/2136222634945790377)
- [马斯克 12 月 18 日原帖（北京时间）](https://x.com/elonmusk/status/2133743338071212488)
- [旧帖训练曲线原图](https://pbs.twimg.com/media/HZyUQc_XcAAIKno.jpg)
- [Advance Intelligence 旧帖转录](https://www.advanceintelligence.ai/story/2026-12-17-08)
- [Geiping 等人的循环深度实验及图一](https://arxiv.org/html/2502.05171v2)
- [Grok 4.7 发布说明](https://spacexsi.com/news/grok-4-7)
- [Artificial Analysis 独立评测](https://artificialanalysis.ai/articles/benchmarking-grok-4-7)
- [Grok 新闻归档](https://spacexsi.com/news)
- [开发者模型目录](https://docs.grok.com/developers/models)
