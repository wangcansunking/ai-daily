---
title: "SK 海力士向 ASML 订 65.3 亿欧元 DUV，为何不只买 EUV？"
date: "2027-01-01"
weekday: "星期五"
slug: "sk-hynix-asml-duv"
category: "hardware-tech"
description: "SK 海力士披露将向 ASML 采购 DUV；从晶圆的不同层看两种光刻设备的分工。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20270101-sk-hynix-asml-duv.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# SK 海力士向 ASML 订 65.3 亿欧元 DUV，为何不只买 EUV？

12 月 30 日，SK 海力士披露，将向 ASML 采购总额 65.3 亿欧元的深紫外光刻扫描设备（DUV）。先进内存已经用上极紫外光刻（EUV），为什么还要给 DUV 下这么大一笔订单？

按韩国 DART 披露的安排，这批设备预计约两年分批交付、分期支付，最后一台预计在 2028 年 12 月 31 日交付。要理解这笔采购的用处，得先把一颗芯片拆开看：同一片晶圆上，不是每一层都需要同一种光。

## 要点速览

- 采购合同额为 65.3 亿欧元，折算约 9.31 万亿韩元，约为海力士 2025 年末合并总资产的 5.3%。
- 设备将分批取得、分期支付，最后一台预计在 2028 年 12 月 31 日交付。
- 买家是韩国的 SK 海力士，卖家是荷兰的 ASML。两种光刻设备在先进产线各有分工，订单不等于今天的 HBM 供货。

![ASML 总部历史外景](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-duv-asml.jpg)

*图片来源：维基共享资源，2008-05-22。*

## SK 海力士为何先订设备，洁净室却不是开机信号？

这笔交易的卖方是 ASML Netherlands B.V.。DART 的韩元折算金额含引进和运行所需的新设备、安装与改造，不是单台报价。海力士计划逐台取得时分期支付，交付安排也可以协商调整。

据路透转述的公司说法，提前下单是为了匹配中长期内存需求，也给设备制造和运输留时间。设备到厂，还要装进洁净室，接入产线，校准后跟其他工序配合，再逐步做到稳定生产。

同一批采购里，决定买、机器到厂、产线开始出货，是三个时间点。公告给到的是最后一台设备的预计交付日期；它既不说明第一台几时到，也不是某款内存开始量产的日子。

上机前先有洁净室。下图是伦敦纳米技术中心的光刻实验室，展示的是光刻工作的环境，并非海力士的量产厂。

![伦敦纳米技术中心光刻实验室](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-duv-cleanroom.jpg)

*图片来源：维基共享资源，2013-08-22。*

提前订设备和提前建厂房，解决的是两种等待。只把楼盖起来，里面没有对的机器；只把机器运到厂门口，也得等有地方安装、调试。把制造、运输和装机排进计划，才有机会让两边在需要的时候碰头。

## ASML 的 DUV 给晶圆做什么，为什么不全用 EUV？

光刻有点像用投影仪把一张精密图纸投到晶圆上。光穿过或经由掩模成像，在涂了光刻胶的晶圆上留下某一层的图案；显影后，再配合刻蚀等工序，把这层图形做进材料里。

![带有密集图形的铬光掩模细节](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-duv-mask.jpg)

*图片来源：维基共享资源，2014-11-25。*

一颗芯片要反复处理很多层。有些层上图形细、挤得紧，需要 EUV 帮忙；另一些层的图案可以交给 DUV。就像印书时不会每种图都用同一台专用机器，最难印的那一页用上新设备，并不意味着其他页面可以不印。

把光的波长当成制程节点，容易把账算错。193 纳米可以是某款液浸 DUV 的光源波长，不能直接读成这台机器只能做「193 纳米芯片」。镜头、工艺和曝光方式都会影响可得到的图形。

前后层还得对得准。即使某层没有最细的图形，对不准前一层，后面也很难把它补回来。这就是为什么看一台光刻机，除了能把线做多细，还要关心图案能否一层层正确叠在一起。

可以想象一张印了两遍的地图：先印街道，再印地铁站。第二遍偏了，即使站名印得再清楚，位置也会跑到街对面。晶圆上的「套刻」操心的就是这类相对位置，只不过尺度小得多。

海力士 2026 年 3 月已经披露过向 ASML 韩国实体采购 EUV 扫描设备。两笔订单并存，足以说明它为内存生产订购的不止一类光刻设备，但不能据此断定这两批机器会装进同一条产线。

![历史资料中的 i-line 步进式光刻机](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-duv-stepper.jpg)

*图片来源：维基共享资源，2012-09-13。*

上图是历史上的 i-line 步进式光刻机，用来展示光刻设备的另一种形态；它不是本次采购的 DUV 扫描机。

## ASML 对比尼康：液浸机为什么还要比对得准？

| 公开机型 | 厂商公布的重点 | 能解释什么 |
| --- | --- | --- |
| ASML TWINSCAN NXT:2100i | 双工件台液浸设计，强调 DUV 与 EUV 之间的套刻改进 | 不同设备做的层也要精确对到一起 |
| 尼康 NSR-S636E | 193 纳米 ArF 液浸，强调对准；标称分辨率不高于 38 纳米 | 先进 DUV 并不是一家独有的技术路线 |

这些是两家公开展示的同类机型，不是从采购金额反推出的订单型号。两家的参数和测试条件不尽相同；公开卖点能说明工厂在意什么，不足以排出性能名次或解释海力士的全部采购理由。

对买机器的内存厂来说，得先把工序接起来，再把产出做稳。海力士这次给了设备合同和末台交付节点；另一家内存厂美光公布的是爱达荷州首座厂计划 2027 年开始产出 DRAM。一个讲机器，一个讲工厂产出，不能拿年份直接排谁供货更早。

这也让订单金额有了更清楚的用法：它能说明海力士愿意把多少投入放在这批设备上，却不能替代产线进度。不同机型承担的工序不一样，即使知道总价，也不能拿一个网上流传的单价倒推出机器数量。

## SK 海力士订的设备，离 AI 用上新增内存有多远？

以高带宽内存 HBM 为例：厂商先要有合格的 DRAM 裸片，再把它们堆叠、测试，最后与加速器一起封装和验证。前段多一批可用设备，并不会自动让后段多出同样比例的供货。

对等着买显卡或用 AI 服务的人，离自己更近的是整张加速卡或整机何时出货。就算内存前段有了新增空间，后续还得等合格内存与计算芯片配套。把设备单直接当成消费端的降价信号，中间跳过了不止一步。

更有意义的后续消息，是设备交付、装机和产线爬坡有没有进展。等到哪条产线开始稳定产出、设备具体用在哪些产品上明朗，才有可能进一步谈内存供应。路透及多家韩国媒体跟进这笔交易，关注的是这样的长期投入，而不是一批现货突然进了市场。

采购计划落到具体产线上，还有一个容易忽略的节点：机器可以曝光，不代表整条线已经跑顺。每层要跟前一层对准，过了这道工序还要接上后面的制造步骤。产出的芯片够不够多、够不够稳定，要等整条线运转起来才知道。

披露没有给出台数、型号、厂区分配或不同内存产品的用途明细，也没有公布首台到场时间。这笔钱不能换算成新增 HBM 套数，更不能推导出今天的显卡价格、AI 订阅费或模型速度。

这笔 65.3 亿欧元的订单是为未来内存产线准备设备，不是已经装进服务器的一批成品。

## 来源

- [韩国 DART：SK 海力士 12 月 30 日披露正文](https://dart.fss.or.kr/report/viewer.do?rcpNo=20261230801171&dcmNo=11730071&eleId=0&offset=0&length=0&dtd=HTML)；[3 月 EUV 采购披露](https://englishdart.fss.or.kr/dsbh001/main.do?rcpNo=20260324800457)
- [路透（CNA 刊载）](https://www.channelnewsasia.com/business/sk-hynix-buy-69-billion-worth-duv-chipmaking-tools-asml-6742796)；[Edaily](https://en.edaily.co.kr/news/eda202612305556/)；[《朝鲜日报》](https://www.chosun.com/english/industry-en/2026/12/30/VIQHUKD4RBENFBZE6KV5PQP6CY/)；[Financial News](https://en.fnnews.com/news/202612301732302903)
- [ASML 光刻原理](https://www.asml.com/en/technology/lithography-principles)；[ASML NXT:2100i](https://www.asml.com/en/products/duv-lithography-systems/twinscan-nxt2100i)；[尼康 NSR-S636E](https://www.nikon.com/company/news/2023/1206_01/)；[美光爱达荷州项目页](https://www.micron.com/us-expansion/idaho)
- [ASML 总部](https://commons.wikimedia.org/wiki/File:ASML_headquarters_Veldhoven.jpg)：A ansems，公有领域；[铬光掩模](https://commons.wikimedia.org/wiki/File:Chromium_photomask_%28details%29.JPG)：Sei，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- [i-line 步进机](https://commons.wikimedia.org/wiki/File:Autostep_i-line_stepper.jpg)：a13ean，[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)；[伦敦纳米技术中心光刻实验室](https://commons.wikimedia.org/wiki/File:Photolithography_lab_in_the_LCN_cleanroom.jpg)：University College London Faculty of Mathematical & Physical Sciences，[CC BY 2.0](https://creativecommons.org/licenses/by/2.0/)。四张为资料图，非本单设备或现场。
