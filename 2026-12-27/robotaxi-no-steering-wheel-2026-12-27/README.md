---
title: "没有方向盘的 Robotaxi，凭什么上路？"
date: "2026-12-27"
weekday: "星期日"
slug: "robotaxi-no-steering-wheel-2026-12-27"
category: "hardware-tech"
description: "日本给符合条件的无人车豁免部分驾驶员装置；对照 Cybercab 和 Ojai，看懂有车到能叫车的距离。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261227-noon-robotaxi.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# 没有方向盘的 Robotaxi，凭什么上路？

车里没有方向盘，乘客还敢不敢坐？日本 12 月 27 日开始适用一项新规，允许符合条件的无人车少装几样原本留给司机的东西。拆掉方向盘只是造车的第一步，真正难的是车开不下去时，谁来把它停到安全的地方。

## 要点速览

- 日本国土交通省 12 月 25 日公布修订：无驾驶席且只能在不超过 6 km/h 时手动驾驶的自动驾驶车辆，自 12 月 27 日起可免部分驾驶员装置；这个数字不是自动驾驶限速。
- 碰撞试验、车窗玻璃强度等部分乘员保护例外仅适用于符合条件的卡车。公告网页写反了概要小项编号，适用日期以正式 PDF 为准。
- 日本改的是通用规则，没点名或批准 Cybercab；截至核查，未查到该车在日本的车型批准、运营许可或公众上线时间。
- 无方向盘的 Cybercab 已在奥斯汀局部载客；保留方向盘的 Waymo Ojai 也在美国车队中服役。Waymo 东京还是带监管前提的 2027 年目标。

![日本国土交通省 MLIT 示意无驾驶席车辆的装置豁免](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-robotaxi-mlit.png)

*图片来源：日本国土交通省，2026-12-25。*

## 6 km/h 卡住的是人工挪车，不是载客速度

方向盘、踏板、后视镜和车道偏离提示，过去都有一个默认对象：坐在驾驶席上的人。现在车辆可能压根没驾驶席，为这个不存在的人保留同一套装置，就不一定合理。日本这轮调整处理的是这类设计上的冲突。

条件写得很窄：没有驾驶席，且只能在不超过 6 km/h 时手动驾驶。符合条件的车可以不装方向盘、油门和刹车踏板，也可免去后视镜等驾驶员视野要求和部分警示要求。6 km/h 说的是手动驾驶上限，不是它自动开时只能走这么快。

不用装给脚踩的刹车踏板，车仍要能刹停。文件里还列了碰撞试验、车窗玻璃强度等部分乘员保护例外，但那些只给符合条件的卡车，不适用于 Cybercab 这类载客车。

官方网页末行把概要小项编号写反。正式新闻稿 PDF 和附页相互印证：12 月 27 日适用的是无驾驶席车辆的部分豁免；L3、L4 系统国际基准是另一项，新车型从 2027 年 1 月 30 日起适用，继续生产的车型从 2028 年 9 月 1 日起适用。

![日本国土交通省 MLIT 图示 Robotaxi 相关自动驾驶系统安全框架和适用日期](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-robotaxi-framework.png)

*图片来源：日本国土交通省，2026-12-25。*

## 方向盘拆不拆，和谁负责兜底是两回事

理解 L3 和 L4，可以想想车遇上无法继续通过的一段路。在 L3 的设计运行范围内，系统负责驾驶，但人要能响应接管请求。L4 在其设计运行范围内由系统负责驾驶和故障兜底；不能继续时要能达成最小风险状态，例如安全停车，而不是把任务交给乘客。

所谓设计运行范围，可以包括道路、时段和天气。一个系统能在划定区域内靠自己处理状况，不代表它在暴雪或陌生道路上也能载客。日本引入的系统基准要求车能避撞、在故障时安全停车并留存运行记录；企业还要解释系统为什么安全，并在投放之后监测、改进。

这也解释了为什么远程客服和方向盘不能相互替代。乘客请求靠边停车，表达的是「我想停」，不是接管车辆；往哪边停、什么时候安全，仍得由具体的车辆和运营方案解决。

![奥斯汀主题页的 Cybercab 街头外观，非日本投放](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-robotaxi-tesla.jpg)

*图片来源：特斯拉投资者关系，2026-10-21。*

|  | Tesla Cybercab | Waymo Ojai |
| --- | --- | --- |
| 座舱选择 | 双座，去掉方向盘和人工驾驶踏板 | 保留传统驾驶装置，载客时驾驶席不供乘客坐 |
| 工程取舍 | 空间和交互可围绕乘客布置，挪车或救援得有另一套办法 | 测试、维护等环节可保留合格人员熟悉的接口，也得为驾驶位留空间 |
| 乘客体验 | 派到指定车型，才能坐到这台无方向盘的车 | 乘客不用握方向盘，实际派车型号取决于车队 |

这是从设计出发的取舍，不是两家的故障处置全流程，更不能用来断言哪家更安全。车里有方向盘，不意味着乘客有权操作；没有方向盘，也不能仅凭内饰便判断车辆达到 L4，更不等于能在任何地方无人运行。

![Waymo Ojai 后排望向前排座椅和屏幕](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261227-noon-robotaxi-waymo.jpg)

*图片来源：Waymo 官方博客，2026-05-28。*

## 能造、能跑、能叫到，中间差几步

日本这份文件没有点名或批准 Cybercab。车型或车辆需满足适用标准，运营方还要拿到相应的自动运行和道路运输许可或注册，最后才是把服务真正向乘客开放。这些是不同层面的要求，不是说所有申请都得照同一个顺序排队。

福井县永平寺有个现成例子：国土交通省 2023 年公布的限定路线 L4 接驳，先后有车辆认定、有偿运输注册和公安委员会运行许可，随后才启动。它不是东京随叫随到的出租车，也不能证明 Cybercab 已获准。截至核查，未查到 Cybercab 的日本车型批准、运营许可或公众上线时间。

在美国，特斯拉 10 月 21 日的三季度更新称，奥斯汀从 9 月 3 日起已用 Cybercab 提供 Robotaxi 行程。想坐到它，要在应用支持的区域内，还要恰好派到这款双座车。不是每单都能指定车型，更不是整个都会区都可上车。

Waymo 12 月 22 日的年度回顾称，美国已有 15 个都会区提供商业服务。这里的「都会区」不等于全城覆盖，也不是这 15 处都派 Ojai。奥斯汀和亚特兰大可从 Uber 查匹配机会，其他开放区可按各地入口输入上下车点，价格和车辆看当次订单。

去东京则不能照搬美国的经验。Waymo 与日本交通、GO 的目标，是 2027 年让东京公众有机会乘坐，仍要取得监管批准并完成验证。那是服务计划，还不是已开放的叫车入口，也没确认东京会派 Ojai。

日本这次给无方向盘的车留出了设计空间；乘客哪天能坐进去，还得等具体的车、具体的运营方和具体的道路都准备好。

## 来源

- [日本国土交通省公告](https://www.mlit.go.jp/report/press/jidosha10_hh_000367.html)
- [正式新闻稿 PDF](https://www.mlit.go.jp/report/press/content/002052292.pdf)
- [日本国土交通省法规附页](https://www.mlit.go.jp/report/press/content/002052293.pdf)
- [日本国土交通省永平寺 L4 接驳公告](https://www.mlit.go.jp/report/press/jidosha07_hh_000448.html)
- [SAE J3016 驾驶自动化等级](https://saemobilus.sae.org/standards/j3016_202104-taxonomy-definitions-terms-related-driving-automation-systems-road-motor-vehicles)
- [特斯拉三季度更新](https://assets-ir.tesla.com/tesla-contents/IR/TSLA-Q3-2026-Update.pdf)
- [Waymo Ojai 车型介绍](https://waymo.com/blog/2026/05/welcoming-riders-in-the-ojai/)
- [Waymo 2026 年度回顾](https://waymo.com/blog/2026/12/2026-year-in-review/)
- [Waymo 叫车常见问题](https://waymo.com/faq/)
- [Waymo 东京计划](https://waymo.com/blog/2026/09/opening-tokyo-in-2027-with-nihon-kotsu-go/)
