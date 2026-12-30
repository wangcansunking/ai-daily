---
title: "蚂蚁灵波 60 亿 A 轮，换家店还能取药吗？"
date: "2026-12-30"
weekday: "星期三"
slug: "robbyant-series-a-6bn-2026-12-30"
category: "china-ai"
description: "蚂蚁灵波要让不同机器人共享操作经验；冰箱整理自测和药房试点显示，从完成演示到在下一家门店稳定使用，还差几步。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261230-robbyant.png"
batch: "morning"
cover_style: "magazine-collage"
---

# 蚂蚁灵波 60 亿 A 轮，换家店还能取药吗？

12 月 29 日，蚂蚁旗下灵波宣布完成 60 亿元人民币 A 轮融资，逾 20 家战略和财务投资机构参与，钱主要投向具身原生基础模型研发和商业化。对一家想把机器人送进门店的公司，难题是：在一家药房学会取药，换一排货架、一只夹爪，学过的东西还剩多少能用？

## 要点速览

- 灵波想让不同机器人通过同一个基础模型共享操作经验，减少每换一种机器就从头采数据的成本。
- LingBot-VLA 2.0 的预训练用了约 6 万小时数据，覆盖 20 种机器人构型。
- 团队自测里，冰箱整理换到训练时没覆盖的条件后，成功率从 60.0% 降到 13.3%。
- 现阶段能看到公开权重、展台演示和门店应用报道，大规模持续交付还是另一回事。

## 同样取一盒药，为什么不能直接换手？

接到「取这盒药」的指令，机器人要靠近货架，分辨长得很像的包装，把夹爪伸到合适的地方，最后把盒子送到指定位置。换一台机器，摄像头可能装得更低，手臂可能短一截，夹爪的开合方式也不一样。人觉得是同一个动作，控制系统看到的却是另一组坐标和关节指令。

灵波成立于 2024 年 12 月，既做机器人，也做让不同机器人共享经验的基础模型。LingBot-VLA 2.0 里的 VLA 是「视觉—语言—动作」：输入画面和任务，模型预测接下来该做的动作。它试图让机器学到「怎么拿起一盒东西」的共性，而不只记住某台机器的关节怎么转。

灵波自己的 R2 就是一台带轮式底盘的双臂机器人。底盘决定它能停在哪儿，手臂决定它能伸到哪儿。把任务交给模型，并不会把这些机械限制变没。做共用模型的好处，是新机器人遇到一种已学过的任务时，有现成经验可借，不必从一张白纸开始录动作。

按团队 7 月公开的论文与仓库，约 6 万小时预训练材料里，约 5 万小时是机器人动作轨迹，另约 1 万小时是人戴相机拍下的第一视角操作视频。机器人轨迹覆盖 20 种构型；这个数字说的是训练材料的来源，不是已经支持的商用产品清单。

![LingBot-VLA 收集机器人轨迹和人类第一视角操作的方式](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-lingbot-robot-data.png)

*图片来源：蚂蚁灵波 GitHub。*

人的视频能提供丰富的任务和画面，但人的手腕动作不能直接发给机器。灵波在训练中让不同机器的数据共享一套动作表示，接到具体机型时，再由相应接口去执行。下图与上图都是 7 月技术材料。新机器仍需要对齐相机与机械臂，检查它够不够得着货架，以及夹爪能不能在不挤坏包装的力度下拿稳。

![LingBot-VLA 2.0 训练与共享动作表示架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-robot-vla.png)

*图片来源：蚂蚁灵波 GitHub。*

## 伸手到位之后，还得知道东西有没有滑

相机看到药盒的边角，可以帮模型摆好手腕。可夹住一袋软包装后，袋子是否正从指尖往下滑，或者两边有没有受力不均，光凭画面不一定来得及判断。对机器人，触觉可以补上接触开始之后的反馈。

灵波在 11 月公开 LingBot-Touch，研究怎么把不同触觉传感器读到的内容变成下游模型能利用的表示。触觉和动作数据面临相似的问题：换一套传感器，信号的形式也会变。这张图展示的是研究里的传感和抓取，不是 12 月融资现场，也不能据此说药房已装上这套触觉模型。

![LingBot-Touch 的传感器和抓取示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-robot-touch.png)

*图片来源：蚂蚁灵波 GitHub。*

## 同一台机器：60.0% 对 46.7%，换环境后呢？

银河通用把具身模型、自研本体和应用一起做，并用仿真合成与真机数据训练；美国的 Physical Intelligence 提供可下载的 π0.5 和微调示例，Skild AI 也在做跨本体的机器人模型。灵波并不独占这个思路。它给开发者的现成材料是覆盖多构型的训练方案、开放权重，以及能与同任务基线直接比较的结果。

团队让同一台 Astribot S1 做冰箱物品整理，表里列了进度分和任务成功率。这里只取完整做完的成功率，且只对比 π0.5。

| 冰箱整理条件 | LingBot-VLA 2.0 | π0.5 |
| --- | ---: | ---: |
| 与训练时相近的条件 | 60.0% | 46.7% |
| 训练时没覆盖的条件 | 13.3% | 6.7% |

这张团队自测表里灵波领先，但最大的变化来自换环境。灵波自己的成功率也跌了 46.7 个百分点。对准备把机器搬到下一家店的人，这比两款模型的排名更实在：新条件下仍有许多任务需要人来收尾。这组数不代表门店表现，也没和 Physical Intelligence 更新的 π1 比过。

## 展台做完一单，门店却要天天接单

7 月世界人工智能大会上，不同构型的三台机器人展示了接单、取货和交付；新华社还报道了与国大药房合作的上海门店应用。展台演示说明流程可以串起来，门店应用说明它迈出了场馆，但两种报道都不能告诉读者同一个方案已经复制了多少家店、每天稳定跑几个小时。

12 月 29 日，上证报报道灵波与本体厂商和系统集成商合作，涉及工业上下料、线束整理与物流分拣。据《经济参考报》报道，灵波负责人朱兴把小范围试点视为行业仍处早期的表现。融资能给团队留下更多做研发和搭交付体系的时间；投资机构参与，也不等于它们已经下了机器人采购单。

试点和持续交付的差别，往往出现在不好演示的时候：盒子放反了，临时换了货架，同一条过道有人走过。尤其是遇到两盒包装几乎一样的药，系统最好能停下来请人判断，而不是按模型猜的继续走。开业时段里如何补货、处理停机，也得和门店员工排好。

## 今天能用到哪一步？

普通读者可以看官方演示；有适配硬件和训练资源的团队，可以下载权重、按仓库示例先做一个受控任务，再决定值不值得接进现有产线。比如先在固定货架上抓取几类包装，再改变摆放方式；一旦动作失败，要给现场人员留出可接管的办法。

公开材料还没有给出家用版售价、零售渠道或上市日期，也没有披露可持续付费交付的规模。在展台看一台机器人把药盒放下来很容易，下一个值得等的消息，是它换一家店后要花多久才能重新干活、每天还要麻烦人几次。

## 来源

- [路透社／CNA：A 轮融资](https://www.channelnewsasia.com/business/ant-group-founded-ai-firm-robbyant-raises-840-million-in-funding-round-6740536)；[上证报](https://www.cnstock.com/commonDetail/848936)；[澎湃新闻](https://www.thepaper.cn/newsDetail_forward_34806506)；[经济参考报](http://jjckb.xinhuanet.com/20261229/7908d832d4174b2cbac23532ff4de745/c.html)
- [新华社：上海门店与 WAIC 展示](https://app.xinhuanet.com/news/article.html?articleId=202607171b0f027e70f342f7ad1a912a51136a9c)
- [LingBot-VLA 2.0 论文](https://arxiv.org/abs/2607.06403)；[官方模型、示例和自测](https://github.com/Robbyant/lingbot-vla-v2/tree/99370ae113efe4632fd7361ed32c0b45864731f5#long-horizon-mobile-manipulation)；[任务演示](https://technology.robbyant.com/lingbot-vla-v2)；[R2 官方产品页](https://www.robbyant.com/product/R2)
- [LingBot-Touch 论文](https://arxiv.org/abs/2611.12806)；[官方仓库](https://github.com/Robbyant/lingbot-touch/tree/e0abfc933ddca0e07b7dc30dbb2ec0f7cec3c9c3)
- [银河通用路线](https://www.cnstock.com/commonDetail/643334)；[Physical Intelligence／openpi](https://github.com/Physical-Intelligence/openpi)；[Skild AI](https://www.skild.ai/blogs/series-c)
- 正文三图来自蚂蚁灵波，保留署名，适用仓库的 Apache-2.0 许可：[LingBot-VLA 许可](https://github.com/Robbyant/lingbot-vla-v2/blob/main/LICENSE)、[LingBot-Touch 许可](https://github.com/Robbyant/lingbot-touch/blob/main/LICENSE)。
