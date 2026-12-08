---
title: "英伟达183页证词翻出70亿美元旧案，AI工厂为什么离不开网卡"
date: "2026-12-09"
weekday: "星期三"
slug: "nvidia-mellanox-teter-network-2026-12-09"
category: "big-tech-models"
description: "Mellanox 收购条件重新进入视野，拆解网卡和交换机怎样决定集群能用到多少算力。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/nvidia.png"
batch: "morning"
cover_style: "photorealistic-editorial"
---

# 英伟达183页证词翻出70亿美元旧案，AI工厂为什么离不开网卡

英伟达 2020 年花了 70 亿美元买下一家网络设备公司。六年后，美国众议院公布的 183 页访谈重新把这笔交易翻到台前：总法律顾问 Tim Teter 说，英伟达为拿到中国监管机构的交割批准，对 Mellanox 在以色列的工程业务作过承诺。这笔旧交易今天仍然重要，因为建一座 AI 工厂，光有 GPU 根本开不了工。

## 要点速览

- 美国众议院两个委员会公布了 12 月 2 日对 Teter 的闭门访谈，公开记录共 183 页。
- NVIDIA 2019 年公布的拟议企业价值约为 69 亿美元；2020 年公布的最终交易金额为 70 亿美元。
- Mellanox 的网卡、交换机和互连技术连接多台服务器，影响 GPU 花多少时间计算、多少时间等数据。
- 证词描述了当年的交割条件。它给理解收购提供了新材料，也让 GPU 之外的供应链受到关注。

## 一句问答，把时间拨回 2020 年

访谈第 102 页，议员问到 2025 年中国对 NVIDIA 的反垄断调查，Teter 反问，是否指的是 Mellanox 的交割条件。接下来的问答谈到，为完成收购，英伟达接受了中国监管方的若干条件。Axios 12 月 8 日报道，其中有当年未公开、涉及将 Mellanox 工程团队留在以色列的条款。

访谈第 164 页又补了一层细节：按 Teter 的回忆，监管方担心团队搬到美国之后，原本可以获得的产品可能受影响。英伟达承诺维持以色列的工程业务，并提交人员数据说明团队没有搬走。Teter 同时说，具体条文需要回去查，这与公开发布协议全文仍有距离。

这里有两个时间点。交易在 2019 年宣布，2020 年 4 月交割；众议院访谈发生在 2026 年 12 月。后来公开的是高管如何描述当年条件。具体约束应以可查的监管文件和公开证词为准。单凭这份访谈，无法确定任何一家模型公司的采购细节，更无法从网卡的供应推导出模型成绩。

| 时间 | 事件 | 数字或动作 |
| --- | --- | --- |
| 2019 年 3 月 | NVIDIA 宣布拟收购 Mellanox | 企业价值约 69 亿美元 |
| 2020 年 4 月 | NVIDIA 公告完成收购 | 成交 70 亿美元 |
| 2026 年 12 月 | 众议院委员会公布 Teter 访谈 | 183 页 |

![带双端口的 Mellanox ConnectX-6 Dx 网卡](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/nv-connectx6.jpg)

*图片来源：NVIDIA 官方 ConnectX-6 Dx 产品页（取图日期），2026-12-09。*

## 卡插在服务器里，性能还得跨过下一台机柜

Mellanox 做的是把数据从一个地方送到另一个地方。英伟达当年的并购公告把两条产品线都点了名：InfiniBand 和高速以太网。网卡装在服务器上，交换机把多台服务器连起来。分布式训练把模型或数据拆给不同设备，训练中途还得反复交换结果。

想象同一轮训练里有几台机器，每台先做自己的计算，再把结果汇总。下一轮能多快开始，取决于这些结果何时送到。如果网络路径拥挤，部分 GPU 即便早就算完，也会等最后一部分数据到齐。单卡指标更高，这段等待时间仍在那里。

前期小实验常在一台机器上搞定，卡间通信可能交给机器内部互连。扩成几十台服务器，此时网卡、交换机、线缆和拓扑一起决定数据能否顺畅抵达。网络设备既要能把数据发出去，也要让许多机器同时发时少堵车。

![Quantum-2 InfiniBand 数据中心组网图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/nv-quantum2.jpg)

*图片来源：NVIDIA 官方 Quantum-2 InfiniBand 产品页（取图日期），2026-12-09。*

## 为什么买下一条网络产品线

对 NVIDIA 来说，买下 Mellanox 让公司能把算力和组网放进同一套工程设计里。裸芯片快是一回事，整座机房里可用的计算吞吐是另一回事。切换一代服务器，如果跨机数据传输拖慢所有同步步，昂贵的新 GPU 会有一部分时间闲着。

这也解释了为何厂商越来越愿意讲整柜、整集群。采用同一厂商的软硬件可以减少集成工作，团队更容易拿到一套现成布线方案。采购方也更难仅凭芯片型号比较方案，必须理解网络设备的供货、既有机房的兼容性，以及维护团队熟悉哪条技术路线。

在更大规模的集群里，网络还要照顾故障影响。单条链路掉线，会不会让训练继续跑？高负载时共享交换机的其他任务会不会受到牵连？这些问题都影响买回来的算力能用多久。网卡和交换机在部署里占的位置，经常比采购单上的两行产品名更重要。

![NVIDIA ConnectX-8 SuperNIC 实物产品图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/nv-connectx8.jpg)

*图片来源：NVIDIA 官方 ConnectX-8 SuperNIC 产品页（取图日期），2026-12-09。*

## 70 亿美元的交易，暴露了供应链的另一半

经常出现在新闻标题里的是 GPU 型号。可在完整集群里，网卡要与服务器配合，交换机和线缆要按拓扑一起到货，软件栈还要认识整条通信路径。某一环短缺，别的部件就得在仓库或机柜里等它。

网络也存在替代路线。以太网有广泛的设备和运维生态，InfiniBand 则长期用于高性能计算。选哪条路线，取决于工作负载、已经建好的机房和软硬件整合成本。并购的影响在于 NVIDIA 获得了两条路线的产品组合，也能把网络纳入整套 GPU 系统的销售和设计。

同样的 GPU 可以用在网络条件很不同的集群里。模型训练要频繁让大量卡在同一节奏下工作，跨节点的等待自然更显眼；在线推理有时用一台服务器就能处理请求，有时又要把模型拆到多卡乃至多机。设备相同，网络问题的权重也会随任务变。

这次访谈之所以值得从一串新闻里拎出来，是因为它让一项常被 GPU 报价掩盖的资产重新可见。当年签字买的是 Mellanox，后来获得的是把大量计算节点装进同一个系统的能力。它的价值会随集群扩大而反复出现。

一句话说，英伟达这笔 70 亿美元的并购，让它在卖 GPU 之外，也能决定这些 GPU 之间的数据怎样走。

## 🔗 引用链接

- [美国众议院委员会：Tim Teter 访谈记录发布页](https://chinaselectcommittee.house.gov/media/press-releases/chairmen-moolenaar-and-mast-release-complete-transcript-of-nvidia-general-counsel-tim-teter-s-transcribed-interview)
- [美国众议院委员会：访谈第 102 页](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/teter-ti_r.pdf#page=102)
- [美国众议院委员会：访谈第 164 页](https://chinaselectcommittee.house.gov/sites/evo-subsites/selectcommitteeontheccp.house.gov/files/evo-media-document/teter-ti_r.pdf#page=164)
- [Axios：英伟达与 Mellanox 收购条件报道](https://www.axios.com/2026/12/08/nvidia-china-mellanox-deepseek-jensen)
- [NVIDIA：2019 年拟收购 Mellanox 公告](https://nvidianews.nvidia.com/news/nvidia-to-acquire-mellanox-for-6-9-billion)
- [NVIDIA：2020 年收购完成公告](https://nvidianews.nvidia.com/news/nvidia-completes-acquisition-of-mellanox-creating-major-force-driving-next-gen-data-centers)
- [NVIDIA：ConnectX 以太网适配器](https://www.nvidia.com/en-us/networking/ethernet-adapters/)
- [NVIDIA：Quantum-2 InfiniBand](https://www.nvidia.com/en-us/networking/quantum2/)
