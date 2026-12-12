---
title: "英伟达拟向区域云交付Vera Rubin整机，72卡机柜产权留手里"
date: "2026-12-13"
weekday: "星期日"
slug: "vera-rubin-regional-cloud-2026-12-13"
category: "big-tech-models"
description: "英伟达计划在区域云服务商采用 Vera Rubin 时供给整机并保持产权，改变与云厂商的分工。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261213-rubin.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 英伟达拟向区域云交付Vera Rubin整机，72卡机柜产权留手里

Vera Rubin 已经进入量产，但有一类云厂商拿到整机后，设备可能仍归英伟达。黄仁勋 12 月 10 日提交美国众议院情报委员会的书面陈述，把这套供货框架摆上台面。一个装下 72 颗 GPU 的机柜，正把芯片厂商和云厂商的分工重新划一遍。

## 要点速览

- 英伟达计划向区域云服务商交付完整系统，并在设备使用寿命内保留所有权。
- 书面陈述把新一代 Vera Rubin 列为起点，提出部署位置核实和终端客户披露。
- NVL72 把 72 颗 Rubin GPU、36 颗 Vera CPU 和高速互联做到机柜级。
- 商业影响取决于付款、融资和维护条款，公开陈述没有披露这些细节。

## 装进机房的机柜，产权留在英伟达

过去，一家区域云公司可以采购服务器、装进自己的机房，再把计算能力卖给做模型训练或推理的客户。黄仁勋提出的安排保留了后半段生意，但改写了前半段。英伟达提供完整的集成系统，并打算在整个使用寿命内持有设备。

这会直接改变区域云能拿硬件做什么。拥有设备的一方通常可以决定何时卖出旧设备、如何置换，或者在合同允许时拿资产做融资。只持有使用权的一方，则要围绕合同约定安排扩容、搬迁和退出。

书面陈述解释了这项变化的起因。英伟达希望压缩先进系统在多层流通过程中被转售或转移的空间，计划通过现场检查和 Fleet Intelligence 确认 GPU 身份及位置，并要求区域云披露终端用户、按要求取得许可。

陈述给出的范围是区域云服务商的新一代 Vera Rubin 供应。它没有逐一列出哪些公司落在范围内，也没公布首批协议。把这一安排套到所有英伟达 GPU、既有 Blackwell 合同或每一家大型公有云，都会比公开文本走得更远。

![英伟达 Vera Rubin NVL72 整机](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-rubin-rack.jpg)

*图片来源：NVIDIA Vera Rubin AI Factory 参考架构（查阅），2026-12-13。*

## 为什么这次交付整套系统

NVL72 是英伟达机柜级路线的代表。它将 72 颗 Rubin GPU 与 36 颗 Vera CPU 配对，使用 NVLink 6 做机柜内高速互联。训练和推理需要多颗 GPU 交换数据时，系统内部的连接方式会直接影响这些 GPU 能有多少时间做有效计算。

单看 GPU 数量，容易漏掉部署的另一半。计算托盘怎么装、交换设备放在哪里、冷却与供电如何接入，都会决定现场是否能按期把货变成可用算力。即使两家供应商都承诺同样数目的芯片，交付的工程边界也可能很不一样。

![Vera Rubin NVL72 计算托盘](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-rubin-tray.jpg)

*图片来源：NVIDIA Vera Rubin AI Factory 参考架构（查阅），2026-12-13。*

把产权和整机一起绑定，也比按单卡解释设备流向更贴合这代产品的形态。一家云厂商接入的是可联动的整柜计算设施，供应商可以按系统持续提供支持。区域云原先掌握的资产处置空间，则可能随合同收窄。

| 环节 | 区域云买断设备时 | 英伟达拟议框架 |
| --- | --- | --- |
| 硬件产权 | 通常归采购方 | 英伟达保留至使用寿命结束 |
| 交付对象 | 可随采购方式变化 | 完整集成系统 |
| 设备与客户 | 按各方合同及适用要求处理 | 计划持续确认位置并要求披露终端用户 |

![Vera Rubin NVL72 托盘逻辑架构](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-rubin-logical.jpg)

*图片来源：NVIDIA Vera Rubin AI Factory 参考架构（查阅），2026-12-13。*

## 区域云从硬件买家变成算力经营者

对小一些的云厂商，少付一笔硬件首款当然有吸引力。但这取决于实际条款。预付款、长期最低采购承诺、容量使用率和退场成本，任何一项都可能抵消初期少占用的现金。保留产权本身也没有回答服务器故障由谁承担。

相比之下，机房、电力和网络部署仍会对区域云形成约束。云厂商在当地拿到电力、运维人员和客户，在整机供货时代依然有价值。假如原厂将服务直接延伸到客户和机器之间，区域云的差异化更可能落在这些本地资源上。

对服务器厂商，同样有两面。集成系统仍需要制造、装配、运输和现场服务，这些工作不会凭空消失。但如果设备由英伟达持有、客户合同也更靠近英伟达，整机伙伴能赚到多少，可能更取决于自己能交付的制造和服务。

![Vera Rubin NVL72 的 NVLink 交换设备](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261213-rubin-switch.jpg)

*图片来源：NVIDIA Vera Rubin AI Factory 参考架构（查阅），2026-12-13。*

## 对租算力的人，合同会比型号更重要

模型团队真正买到的是可用的 GPU 时间。两家都写着 Vera Rubin 的服务，可能承诺不同的容量、故障替换和扩容窗口。训到一半更换资源会牵涉检查点和数据搬迁，设备交付得早，也得看客户何时能开始稳定使用它。

这项安排也把二手流转和换代放到同一个问题里。自有设备到了下一代问世时，可以继续接低成本推理订单，也可以卖掉旧机来回笼资金。由上游持有设备时，继续使用、提前退出、在本地转给其他客户，都会更依赖合同赋予的空间。

另一个变化落在规模小的客户身上。区域云的长处有时是愿意为小批量需求临时加机器，客户直接找当地客服就能协调。如果供货方同时要掌握谁在使用设备，短单能否像以往一样灵活，还得看产品上线之后的具体做法。

持有产权的英伟达也可能承担不同的资金压力和剩余价值风险。如果系统用得不够满，付款安排将决定这部分压力留给谁。反过来，较长的供货约定也可能为原厂带来更持续的合作关系。眼下这两种结果都取决于还未公开的商业合同。

最直接的变化是，英伟达希望在 Vera Rubin 整机进了区域云机房之后，依然掌握设备的去向与使用关系。

## 来源

- [黄仁勋提交美国众议院情报委员会的书面陈述](https://punchbowl.news/wp-content/uploads/2026.12.10-Statement-of-Jensen-Huang.pdf)
- [NVIDIA Vera Rubin NVL72 AI Factory 参考架构](https://docs.nvidia.com/reference-architectures/vera-rubin-nvl72-ai-factory/system-hardware)
- [NVIDIA Vera Rubin NVL72 产品页](https://www.nvidia.com/en-us/data-center/vera-rubin-nvl72/)
- [DatacenterDynamics 对区域云供货调整的报道](https://www.datacenterdynamics.com/en/news/nvidia-to-stop-selling-gpus-to-some-regional-cloud-providers-will-instead-supply-integrated-computer-systems/)
