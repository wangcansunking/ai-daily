---
title: "PhysicsNeMo 预测车身压力场，全站日榜第 13"
date: "2026-12-19"
weekday: "星期六"
slug: "github-physicsnemo-2026-12-19"
category: "github-trending"
description: "从一辆 SUV 的表面压力图讲起，带你用单张显卡入门二维渗流训练。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-physics.png"
batch: "noon"
cover_style: "data-visual"
---

# PhysicsNeMo 预测车身压力场，全站日榜第 13

给一辆 SUV 换个车尾，车身各处的压力会怎么变？登上 GitHub 全站日榜第 13 的 PhysicsNeMo 能预测车身表面的压力分布。换车尾只是假设。英伟达在项目首页用同一份留出样本对照参考场和预测场，没做改尾前后对比，也没测量整车总阻力。

## 要点速览

- 12 月 19 日早，PhysicsNeMo 登上 GitHub 全站日榜第 13、Python 日榜第 4，两榜的今日 +37 星是同一读数，不能相加。全站和 Python 周榜均未上榜，本周新增未取到。
- main 最新提交 36d3601 并非发版，最近正式版为 v2.3.0。主分支的安装命令和 Python 要求不能套用到旧标签。仓库的 Apache 2.0 许可不涵盖所有外部数据和检查点。
- 汽车、天气和机房的图均为官方演示。本文未在本机安装或跑训练，不属于独立复现，也不能据此认定模型可替代传统 CFD。
- 有一张合适的 GPU 就能从二维达西流示例入手，训练数据随用随生成。

## 车身上这两排颜色，得分开读

下图两列对照的是参考场和 GeoTransolver 的预测场。上排画压力，下排画壁面剪切应力，取自留作测试的 ShiftSUV 样本。

![ShiftSUV 表面压力和壁面剪切应力的参考场与预测场](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-shiftsuv-car.png)

*图片来源：NVIDIA/physicsnemo 仓库，2026-05-22。*

想象手掌伸进风里。手心正对来风，能感到一股推力。把手掌转到与风向平行，气流贴着皮肤掠过，沿表面的摩擦仍在。两排图对应的正是这两种不同方向的作用。

即便两辆车最后算出的总阻力接近，气流给车头和车尾的力也可能分布得很不一样。只报一个数字，很难告诉设计师下一刀该改在哪里。

假设设计组已经用计算流体力学（CFD）软件算过一批车型，就能拿几何形状和对应的计算结果训练一个代理模型，给下一批相似方案先排个顺序。

不妨把颜色突变的小块区域放大。假如工程师只改了后视镜，整幅图大致相像，镜座周围却算偏了，这次预测对他就没多大用。

这组留出样本的对照图来自英伟达官方演示。本文未在本机安装或跑训练，没有独立复现，演示也不能证明模型可替代传统 CFD。要判断能否据此淘汰某个设计，还得拿新车形的局部误差和传统求解结果做比较。想估算能省多少时间，还要把准备训练数据的开销算进去。

## 一个仓库，装得下三种完全不同的数据

截至北京时间 12 月 19 日 07:03，NVIDIA/physicsnemo 有 3,799 颗星和 892 个分叉。两个日榜上的 37 星来自同一份增量。两张周榜都没出现它，本周新增未取到。

![PhysicsNeMo 仓库首页与代码目录](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-physicsnemo-repo.png)

*图片来源：GitHub。*

PhysicsNeMo 是一套基于 PyTorch 的物理机器学习框架。模型沿用开发者熟悉的 torch.nn.Module，数据却未必能像照片那样排成整齐的方格。

| 任务 | 数据长什么样 | 预测时关心的细节 |
| --- | --- | --- |
| 汽车外流场 | 贴着车身的曲面网格 | 局部压力分布 |
| 区域天气 | 按地理位置排列的格点 | 强回波往哪走 |
| 数据中心 | 机柜之间的三维空间 | 热空气聚在哪一排 |

天气图很适合解释规则网格。把同一片区域切成格子，每个时刻都能往格子里填一组观测或分析值。StormCast 示例把区域预报和高分辨率分析放在一起，方便沿时间追踪。

![StormCast 区域预报与高分辨率分析并列展示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-stormcast-storm.gif)

*图片来源：NVIDIA/physicsnemo 仓库，2024-11-26。*

假设雨带形状预测得很像，却整体向东偏了一段距离。对看整张图的人，差别可能很小。对刚好在雨带边缘的机场，落点偏差就会改变判断。

车身曲面又是另一回事。要沿着轮拱描出一条弧线，拐弯处可能需要更多点，平整处可以稀一些。框架支持非结构网格、点云和图，开发者可以保留点与点之间的连接关系。

到了机房，英伟达用 3D U-Net 做代理模型。图里一排排机柜之间，热通道的温度随位置变化。如果只取整间屋子的平均温度，最需要处理的那一小团热空气反而容易被漏掉。

![3D U-Net 模拟的数据中心热通道中的温度分布](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-net-hot.gif)

*图片来源：NVIDIA/physicsnemo 仓库，2025-02-12。*

三个项目共用训练工具，各有自己的输入、模型和参考数据。要改用自家机房的布局，还得准备对应的工况和温度场。

## 第一趟先跑二维渗流

手边有支持相应 CUDA 环境的显卡，可以先试 examples/cfd/darcy_fno。达西流描述流体在多孔介质里的渗流。想象一块疏密不均的滤材，水在不同位置通过的难易程度不同。

这个例子用傅里叶神经算子（FNO）学习场与场之间的关系。可以把它理解成给模型一幅材料渗透性分布图，再让它估计各处的压力。每换一幅输入，输出也跟着变。

先在独立环境里选好安装路线。下列命令和依赖以 12 月 19 日 main 分支的 36d3601 提交为准。下面以 CUDA 13 为例，示例文件要从仓库取，建议下载文末链接对应的同一份源码。

- 安装框架，执行 `pip install "nvidia-physicsnemo[cu13]"`。
- 在源码根目录执行 `cd examples/cfd/darcy_fno`，再运行 `pip install -r requirements.txt`。
- 执行 `python train_fno_darcy.py`。示例会即时生成训练数据，省去提前准备大型数据集这一步。

如果打算从源码同步依赖，仓库给出的命令是 `uv sync --extra cu13`。还在用 CUDA 12 的读者要留意，当前文档这条路线限 Linux，使用 PyTorch 2.13 和 CUDA 12.9 安装包。

## 单张显卡装不下一份样本时

把批量从八份降到一份，显存依然不够，这时再加一张卡、让两张卡各读一份完整样本，问题还在。高分辨率天气图就可能碰上这种情况。

PhysicsNeMo 提供的 ShardTensor 支持域并行。可以把一份样本按空间切开，让不同 GPU 各管一块。它还能配合分布式数据并行和 FSDP2，分别处理样本分配和模型分片。

准备长期跟进项目，还得分清两个日期。11 月 21 日发布的 v2.3.0 是最近正式版。12 月 19 日清晨的 36d3601 是移除旧实验性 FLARE 导入路径的提交，这次提交没有发版。使用 main 时，安装命令、依赖和 Python 要求要按对应提交核对。使用 v2.3.0 时，请查该标签的文档。

仓库采用 Apache 2.0。第三方代码、外部数据和检查点各有条款，实验目录下的接口也可能跨版本调整。

第一次把它用到自己的项目上，不妨把一组新设计留到训练结束后，用它们比较预测与参考结果，再决定哪些方案值得送回求解器细算。

## 来源

- [NVIDIA/physicsnemo 仓库](https://github.com/NVIDIA/physicsnemo)
- [GitHub 全站日榜](https://github.com/trending)
- [Python 日榜](https://github.com/trending/python?since=daily)
- [12 月 19 日源码与安装说明](https://github.com/NVIDIA/physicsnemo/tree/36d3601230ac23aee5b9fa7f233b7b3c47bb48d2)
- [单卡达西流示例](https://github.com/NVIDIA/physicsnemo/tree/36d3601230ac23aee5b9fa7f233b7b3c47bb48d2/examples/cfd/darcy_fno)
- [训练脚本](https://github.com/NVIDIA/physicsnemo/blob/36d3601230ac23aee5b9fa7f233b7b3c47bb48d2/examples/cfd/darcy_fno/train_fno_darcy.py)
- [FLARE 路径变更](https://github.com/NVIDIA/physicsnemo/commit/36d3601230ac23aee5b9fa7f233b7b3c47bb48d2)
- [v2.3.0 发布说明](https://github.com/NVIDIA/physicsnemo/releases/tag/v2.3.0)
- [第三方许可](https://github.com/NVIDIA/physicsnemo/blob/36d3601230ac23aee5b9fa7f233b7b3c47bb48d2/THIRD_PARTY_NOTICES.md)
