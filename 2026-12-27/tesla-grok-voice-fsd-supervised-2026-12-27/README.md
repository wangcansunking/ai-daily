---
title: "Grok 能一句话启动特斯拉辅助驾驶，谁来盯路？"
date: "2026-12-27"
weekday: "星期日"
slug: "tesla-grok-voice-fsd-supervised-2026-12-27"
category: "big-tech-models"
description: "美加部分早期测试车可以用语音启动监督版 FSD，驾驶员仍须全程监督、随时准备接管。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261227-grok.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# Grok 能一句话启动特斯拉辅助驾驶，谁来盯路？

车还停在自家车道上，车主开口说想去杂货店。按特斯拉车主 Devin Olsen 的描述，接下来车启动了监督版 FSD，倒出车道，到店后停好。

一年前，车载 Grok 听到这样的要求，能做的是帮忙设置导航。现在，特斯拉让它多做了一件事，替驾驶员发出启动辅助驾驶的请求。

## 要点速览

- 特斯拉软件 2026.44.25.15 的监督版 FSD v15.2 分支支持语音启动、切换速度档和修改路线。
- Drive Tesla 记录到美国、加拿大部分 AI4 早期测试车辆收到更新，目前没有中国上线的消息。
- 去杂货店的过程来自车主自述。本文未做实车测试，驾驶员仍须全程观察道路，随时准备接管。

## 一句话里藏着两个请求

“去杂货店”听上去很简单。坐在驾驶座上说这句话，你可能只想知道最近一家店有多远，也可能想把它加在回家路上，或者现在就要出发。

问店有多远，只是查信息。要让车带你去店里，一句话里就可能有两个请求。一个是设置导航，另一个是启动辅助驾驶。后一个请求是 Grok 这次才支持的。

Grok 是 xAI 开发的 AI 助手，特斯拉把它接进了自家车机。FSD 是特斯拉的辅助驾驶系统，英文名后面还跟着一个常常被省掉的词，Supervised，意思是需要人监督。

Tessie 和 Teslascope 收录的同一份随车说明，把这项功能列为“Start Self-Driving with Grok”。说明里给出了明确请求启动的说法，也列了好几种开到半路才会用上的指令。

![随车说明中列出的 Grok 语音指令](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-grok-02-tessie-version-notes.png)

*图片来源：Tessie，2026-12-26。*

假设你正沿着主街回家，导航建议从下一个出口绕路，但你要去街尾接人。现在可以告诉 Grok 继续沿主街走，也可以指定某个出口，或把接人的地点加成经停点。

| 你想做的事 | 车机要改变的内容 |
| --- | --- |
| 接完人再回家 | 在原终点前插入一站 |
| 临时决定不回家 | 换掉原来的目的地 |
| 换个速度档 | 调用辅助驾驶已有的速度配置 |
| 启动监督版 FSD | 请求启用辅助驾驶功能 |

加一站和换终点，在触屏菜单里往往是两个选项。用嘴说的时候，可能只差一个“先”字。能把那个字听明白，才省得驾驶员再去地图上把“家”找回来。

## 从能聊天到能出发，用了近一年半

2025 年 7 月，特斯拉通过 2025.26 系列软件把测试版 Grok 带进部分汽车。据 Electrek 当时的报道，它能陪你聊天，却还不能给车辆下指令。原先的车机语音功能另有入口。

到了当年 12 月，软件 2025.44.25.5 的更新说明里出现了新增和编辑导航目的地的功能。对话终于能改变屏幕上的路线，车主要去哪儿，不用再听完建议自己输入一遍。

2026 年 12 月，语音能触及的范围又往前走了一步。驾驶员现在可以直接要求开启监督版 FSD，行程中还可以调整速度档。选档有预设范围，不能随口报个数字就让车照着开。

据 Olsen 自述，这趟行程从一句话开始。本文未做实车测试；按随车说明，这句话会调用车上不同的功能。

Grok 接收请求，导航规划路线，启用后的 FSD 执行转向、加减速等辅助驾驶任务。即使助手把店名听得一字不差，也不能由此推断车辆更会应对突然横穿马路的行人。

![车主 @SeaC 拍摄的街景与车机视图，非官方演示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-grok-03-drive-tesla-reality-view.jpg)

*图片来源：Drive Tesla，2026-12-26。*

上图来自车主 @SeaC，经 Drive Tesla 刊载。屏幕上的路面和蓝色路线是车机生成的行驶视图，单凭画面无法判断驾驶员刚才用了语音还是触屏。

## 什么时候说话更方便，什么时候点一下更准

到了商场停车场，语言反而可能显得笨拙。“停在左边第二排那辆白车旁边”，同行的人也许要问一句，从哪头数？

特斯拉在同一版软件里给了另一种办法。官方展示的 Tap to Park 允许用户在 Reality View 视图里点选停车位置。下图演示的是触屏选位，与语音启动分属两项功能。

![特斯拉 Tap to Park 触屏选位演示，非语音启动画面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-grok-01-tesla-official-tap-to-go.jpg)

*图片来源：特斯拉官方 X，2026-12-24。*

远处的目的地有名字，直接报出来就行。眼前一排长得差不多的车位，手指在画面上点一下更容易指准。两种操作各有合适的时机，前提都是驾驶员能安全地操作。

国内车主对用一句话调动车内几项功能并不陌生。理想同学能联动座椅、空调和导航。华为鸿蒙座舱也展示过从模糊的目的地描述中理解需求，再配合乾崑智驾出行。

对已经习惯用 Grok 改路线的特斯拉车主，这次最直接的便利是沿用同一个对话入口，接着要求启动辅助驾驶。各家公开演示的车型和条件不同，无法据此排出谁识别得最准。

而且，少点几次屏幕究竟能省多少注意力，还要算上说错后纠正的时间。后排乘客插话、车里开着音乐，或附近有两家同名门店时，系统什么时候会追问？随车说明还没给出完整答案。

## 助手答应了，车到底动不动？

助手说“好的”，地图也画出了新路线，驾驶员仍要看车辆状态提示，确认辅助驾驶是否启用。车主那次去杂货店的经历，不能保证每一句报地名的话都会让车动起来。

这和坐进一辆无人出租车的区别很直观。Waymo 在凤凰城指定区域开放过车内没有驾驶员的公众叫车服务。乘客报出地址后，可以把注意力放到别处。

特斯拉对监督版 FSD 的要求恰好落在这里。即便车辆能沿路线行驶、转弯、停车，坐在驾驶座上的人也得持续留意周围情况，发现问题随时接手。

![中国辅助驾驶支持页，不代表这次更新已在国内上线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-grok-04-tesla-china-official.png)

*图片来源：特斯拉中国。*

上图是特斯拉中国的辅助驾驶说明页。此次语音功能的公开实例仍在北美，Drive Tesla 提到的两辆车分别是加拿大的 Model Y Performance 和美国佛罗里达州的 Cybertruck。

两辆车都属于使用 AI4 硬件的早期测试样本。同一车机软件号下还有不同的 FSD 分支，只看到版本号，或者确认自己装了同代硬件，还不能断定车里已经多了这条指令。

有相应使用权限的车主，可以在停车时先读本车更新说明，找一找语音启动条目。国内车主目前无法据这次推送用上新功能，目前也未见在中国开放的时间表。

已收到对应分支且有权限的车主，说完店名后可以接着请 Grok 启动辅助驾驶。驾驶员仍须全程留意路况，随时准备接管。

## 来源

- [Tessie 随车说明](https://stats.tessie.com/versions/2026.44.25.15)
- [Teslascope 版本记录](https://teslascope.com/software/2026.44.25.15)
- [Drive Tesla 美加早期车辆](https://driveteslacanada.ca/news/tesla-fsd-v15-2-grok-voice-control-rollout/)
- [Devin Olsen 车主自述](https://x.com/DevinOlsenn/status/2136713710513381383)
- [Tesla 车载 Grok](https://www.tesla.com/support/grok)
- [Electrek 回顾初版功能](https://electrek.co/2025/07/12/tesla-launches-software-update-with-grok-but-doesnt-interface-car/)
- [Tessie 导航更新](https://stats.tessie.com/versions/2025.44.25.5)
- [特斯拉触屏演示](https://x.com/Tesla/status/2136175152350286205)
- [Drive Tesla 演示静帧](https://driveteslacanada.ca/news/tesla-fsd-v15-2-reality-view-tap-to-park/)
- [理想智能空间](https://www.lixiang.com/tech/smartspace)
- [华为鸿蒙座舱](https://auto.huawei.com/cn/harmonyspace/)
- [Waymo 凤凰城服务](https://waymo.com/blog/2020/10/waymo-is-opening-its-fully-driverless-service-in-phoenix/)
- [Tesla 监督版 FSD 说明](https://www.tesla.com/support/fsd)
- [特斯拉中国辅助驾驶说明](https://www.tesla.cn/support/tesla-assisted-driving)
