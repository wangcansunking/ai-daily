---
title: "英伟达联手四家伙伴建 AI 工厂，20 万张 GPU 要分几年上架"
date: "2026-12-01"
weekday: "星期二"
slug: "nvidia-israel-200k-gpus"
category: "big-tech-models"
description: "四家运营商计划部署逾 20 万张 Blackwell 与 Rubin GPU，机房和网络将随各期工程逐步上线。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/nvidia-israel-200k-gpus.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 英伟达联手四家伙伴建 AI 工厂，20 万张 GPU 要分几年上架

20 万张 GPU 装进机柜，才是工程的开始。英伟达在 11 月 30 日宣布，Crusoe、Highrise AI、Nebius 和 SDS AI 将在以色列部署逾 20 万张 Blackwell 和 Rubin GPU，分批上线至 2030 年。这个数字背后，是四条进度不同、配套设施各异的建设时间表。

## 要点速览

- 四家合作伙伴负责建设和运营，英伟达提供 GPU、CPU、网络和软件平台。
- SDS AI 计划在 2027 年增加 30,240 张 Rubin，并在 2029 年前后分阶段扩到 10 万张。
- Nebius 披露当地已签约容量逾 200 兆瓦，并计划部署数万张 Blackwell 和 Rubin。
- 从机柜内的 NVLink 到机柜间的以太网和 InfiniBand，网络决定这批卡能怎样组合使用。

![英伟达以色列生态活动现场（NVIDIA ecosystem event）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/nv-event.jpg)

*图片来源：NVIDIA Newsroom 以色列生态活动现场照片，2026-11-30。*

## 20 万张卡背后，有四张施工表

英伟达的公告把四家运营商的计划合计起来。公开程度最高的是 SDS AI，它给出了近期批次、扩容目标和网络选型。Crusoe 也给出数量级，但没有公布各批次的交付时间。Highrise AI 则披露了合作方向和拟引入的芯片平台。

| 合作方 | 公告披露的规模或时间 | 和谁一起建、怎么连 |
| --- | --- | --- |
| Crusoe | 数万张 Rubin，分阶段上线 | 与当地数据中心伙伴合作 |
| Highrise AI | 未披露数量和分批时间 | 拟与 Kardan 合作，引入 Blackwell 与 Vera Rubin |
| Nebius | 签约容量逾 200 MW，部署数万张 GPU | 采用 Quantum-X800 InfiniBand |
| SDS AI | 2027 年计划新增 30,240 张 Rubin，预计 2029 年分阶段扩到 10 万张 | 采用 Spectrum-X 以太网 |

这里的两组数字尤其容易读串。SDS AI 的 30,240 张是其扩建计划中的一批，10 万张是该公司的阶段性总目标。Nebius 的 200 多兆瓦是签约容量，报道里也没有每一期的 GPU 负载、机型比例或可售容量。把时间和口径摆在一起，才能看清这些数字各自代表的进展。

这也解释了为什么英伟达把终点放在 2030 年。出货是一件事，机房还要接上电、装好冷却和网络，完成集群调试，然后才到客户实际能排队用卡。已经动工、签了容量和可用机器交付，对想租卡的团队分别意味着三个不同的日期。

## 一台机柜里是 NVLink，出了机柜还得接另一张网

Rubin 的硬件单位很容易被误读成一张张可随意拼起来的卡。拿英伟达自己的 DGX Vera Rubin NVL72 作参照，一套机柜装 72 张 Rubin GPU、36 颗 Vera CPU。机柜内，GPU 通过 NVLink 组成高速互联域，多个计算托盘一起工作。图片是参考系统，公告并未披露各运营商的逐柜配置。

![Vera Rubin NVL72 机柜与规格（NVL72 system）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/nv-system.jpg)

*图片来源：NVIDIA Technical Blog Rubin 机柜与规格产品图，2026-01-05。*

模型训练跨过单柜后，机柜之间还要不断搬运数据。并行任务每一步都依赖其他节点的计算结果，链路上有一批卡慢下来，其他卡也可能跟着等。分布式推理同样有通信成本，尤其在模型被拆到不同设备、每次请求要跨节点路由时。

![NVL72 机柜内互联拓扑（NVLink topology）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/nv-topology.jpg)

*图片来源：NVIDIA Technical Blog NVLink 机柜内互联拓扑图，2026-01-05。*

公告给了一个有意思的对照。Nebius 选 InfiniBand，SDS AI 选 Spectrum-X 以太网，后者宣布使用 102.4 Tb/s 的 Spectrum-6 交换机。这个速率是交换机的产品规格。一个跨柜作业的实际吞吐还取决于网络拓扑、链路拥塞和任务拆分。两家都采购英伟达平台，建出来的集群却会有各自的网络设计。

![Spectrum-6 交换芯片产品图（Spectrum-6 switch）](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/01/nv-switch.jpg)

*图片来源：NVIDIA Technical Blog Spectrum-6 交换芯片产品图，2026-01-05。*

## 为什么云厂商也开始比拼供电和散热

英伟达把这套组合称作 DSX，将计算、网络、存储、软件、供电和冷却放进同一套设计。计算密度一上来，机柜能装多少卡，往往要跟机房能送进多少电、能带走多少热一起算。

举个场景。一批 GPU 被安排给白天集中到来的推理请求，另一批长时间跑训练，两类业务对延迟、调度和容错的要求不同。机房即便有宽裕的总卡数，某一类工作负载也可能缺少连成一组的资源。运营商交付的是一批能一起工作的算力，而每次扩容都要把这套条件再凑齐一遍。

对本地客户而言，这次建设的意义在于多了几个同地区的算力供给方。训练团队可能更关心一次能拿到多大的连续集群、训练期间出现故障后多久补上。做实时推理的团队，更关心从应用服务器到模型的端到端延迟、流量骤增时有没有余量。不同运营商的上线节奏和产品形态，会直接影响哪些客户最先用上这批卡。

对英伟达而言，GPU 只是其中一项。公告还交代了 Grace 与 Vera CPU、交换设备、DPU 和 SuperNIC 等组件。厂商把机柜和机房之间的接口做得越顺，下一次扩建就越容易沿用同一套网络与运维体系。芯片卖出去之后，真正持续发生的是在运营中的机柜里产出模型、处理推理请求。

**一句话总结**　20 万张 GPU 给了这次建设一个规模坐标，接下来几年真正决定算力供给的是四家运营商什么时候把机房、网络和卡接成客户能用的集群。

## 来源

- [NVIDIA Newsroom：以色列 AI 基础设施公告](https://nvidianews.nvidia.com/news/nvidia-and-partners-power-israels-ai-infrastructure-buildout)
- [NVIDIA Technical Blog：Vera Rubin 平台技术详解](https://developer.nvidia.com/blog/inside-the-nvidia-rubin-platform-six-new-chips-one-ai-supercomputer/)
- [NVIDIA：DGX Vera Rubin NVL72 系统规格](https://www.nvidia.com/en-us/data-center/dgx-vera-rubin-nvl72/)
- [美联社：以色列 AI 工厂部署计划](https://apnews.com/article/eb8da43ddb57206f53777f53a6b877fe)
