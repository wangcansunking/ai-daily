---
title: "Google GNM 周涨 3,589 星：单图怎么变头模？"
date: "2026-12-31"
weekday: "星期四"
slug: "google-gnm-head-model-2026-12-31"
category: "github-trending"
description: "单张照片只给出可见线索。拆开 Google GNM 的三维拟合、眼口控制和上手门槛。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261231-noon-gnm.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Google GNM 周涨 3,589 星：单图怎么变头模？

把一张正脸照转成侧脸，鼻尖背后是什么，原图没说。再让照片里的人张嘴，一排没拍到的牙、半截看不见的舌头，都得由模型补上。Google 的 GNM 把这些细节做进了同一颗能动的三维头模；它有多好用，得从「补上」这两个字说起。

**要点速览**

- `google/GNM` 在 12 月 31 日的快照里有 11,623 星，GitHub Trending Python 周榜第 11，本周新增 3,589 星。
- GNM Head 把头颈、脸皮、眼球、牙龈牙齿和舌头放进一个模型；Head Prediction 能用单张照片或单目视频反推参数。
- 12 月 30 日的主分支提交只处理测试中的 NumPy 2.6 类型检查报错。想试项目，可以先调头模，再决定要不要下载预测权重。

## GNM Head：脸能转不够，张嘴还得带动牙和舌

给三维角色摆一个闭嘴微笑的姿势，脸颊、眼皮和嘴唇是观众最先看到的东西。可镜头一拉近，角色说起话来，牙齿该跟哪块骨头走、眼球转动时眼皮怎么贴合，就不能临时贴一张纹理了事。

GNM Head 的做法是先造一颗有结构的头。作者用多视角高分辨率扫描和专门制作的解剖素材建立形状模型，把脸型、表情、关节姿态和整体位置拆开。同一颗头能先偏头、再眨眼、最后张嘴，网格始终是同一套。

![中性头模和眼球、头颈的关节权重](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-gnm-gnm-template-and-joints.png)

*图片来源：GNM Head 研究论文，2026-07-26。*

第一张图的颜色表示网格顶点受不同关节影响的程度：转动头部时，颈部附近的点不必全都跟着头一起硬转。表情也有自己的活动区域，例如左眼眨动没必要牵着右眼一起变形。

![左眼周、右眼周与下半脸表情区域](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-gnm-gnm-expression-regions.png)

*图片来源：GNM Head 研究论文，2026-07-26。*

眼球还分内外层，论文图里外层划出角膜等区域，内层列出虹膜和瞳孔。对动画师来说，这些几何比一张正脸图占用更多制作环节，却也留下了可单独控制的部件：转动的是眼球，变形的是它周围的皮肤。

![眼球内外层网格与各结构区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-gnm-eye-geometry.png)

*图片来源：GNM Head 作者项目站。*

## GNM Head 能拟合照片，但看不见的只能猜

Head Prediction 先在画面上找嘴角、眼角和可见的口内地标，用这些二维点约束三维形状。网格回归给出起点，拟合器再调整参数，让模型投影尽量贴近画面，同时用解剖约束和碰撞惩罚减少不合理的形变。

一张图只有一个视角。即使投影都贴住嘴角，两颗网格的下颌深度也可能不同；若嘴闭着，照片不会突然提供一份牙列记录。模糊和遮挡会进一步减少线索，背面和口腔里没拍到的部分，主要由模型的形状先验补齐。

视频能多给几帧证据：正脸帧看嘴角，偏头帧可能补到侧面轮廓。流程可让多个画面共享脸型，再让表情和姿态逐帧变化，加上时间平滑减少跳动。若视频始终是同一个角度，帧数再多也不会凭空长出另一个视角。

![GNM 流程示意：合成轮廓、二维地标、灰色头模与原创 XR 角色](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261231-gnm-prediction-diagram.png)

*图片：Codex 生成的示意图。*

如果目标是驱动角色，官方还提供 OpenXR Mapper，可把表情映射为 68 个标准混合形状参数。可以把它理解成一套角色控制指令：输出能交给兼容角色，不必把照片里的皮肤、发型等外观也搬过去。

## GNM Head 对比 FLAME、DECA：眼口控制和表面细节怎么选

| 方案 | 擅长的事 | 选它的理由 |
| --- | --- | --- |
| FLAME | 可拟合的参数化脸部与头部底模 | 已有 FLAME 拓扑的角色和绑定可继续用，换底模会增加适配工作 |
| DECA | 从单图重建面部，做随表情变化的表面细节 | 镜头里的皱纹、皮肤起伏很重要时，这条路线更贴题 |
| GNM Head | 控制眼口等部位，或从画面拟合参数 | 想给角色做张嘴、伸舌、局部眨眼，或接兼容 XR 表情时值得试 |

GNM 作者在论文表 2 用 15,000 个留出扫描做形状拟合，在双方共同可对齐的脸部区域，比出平均扫描到网格距离 0.748 毫米和 0.971 毫米，后者是论文里的 FLAME 基线。那场实验排除了口腔内部等区域，也没拿日常手机视频作输入。

所以，表里的数字能说明这次扫描拟合的结果，不能拿来给手机自拍视频标上亚毫米精度。它也没有独立比较 FLAME 2023 Open 或 DECA。对已有动画项目，底模兼容和改绑成本，可能比这张表更能决定选型。

## Google GNM 周涨 3,589 星，最新提交却没动模型

北京时间 12 月 31 日 07:07 的快照里，仓库有 11,623 星和 1,073 个 fork，仅在此次取到的 Python 周榜上列第 11；全站日榜、周榜、Python 日榜和 TypeScript 日榜、周榜均未列出它。HN 12 月 22 日发出的讨论帖在同轮采样里是 175 分、22 条评论。

README 记载，12 月 17 日公开了单目头部预测，21 日开放的是另一条产品线的 Body 预览。12 月 30 日 00:34:47 的 `aa3c115` 只给两处测试断言加类型检查忽略注释，没改推理或权重。

GitHub 上能看到的两个 Release 是网页素材和 OpenXR 角色资产的预发行，没查到 Latest 正式版。想自己试，应从 README 指向的头部预测文档开始；网页素材不含那套预测工具。

## 先让 GNM Head 眨眼，再决定要不要下载预测权重

不妨先打开官方 Head 页面或 XR 示例，认一认脸型、姿态和表情三组控制。若只想做动画原型，用合成角色调模板，比一上来喂照片更容易看出网格哪里变了；等目标是从画面驱动角色，再装 Prediction。

官方要求 Python 3.12 及以上，预测示例走 `.[predict-all]`，还要下检查点。轻量地标模型约 33 MB，网格回归模型另约 1.9 GB；视频示例还需 `ffmpeg`。文档写了默认 CPU 渲染和可选 CUDA 渲染，没有说一律得上独显。

编辑部未安装、未运行，不报帧率或成功率。请用合成或获明确授权的人像；参数不是唯一识别标记，也不代表原图和输出已匿名，开源模型许可更不代替肖像授权。

一张照片能给 GNM 一个起点；真正值得拿去做动画的，是那颗可以继续调眼、口和姿态的头。

## 来源

- [Google GNM 仓库、安装与更新记录](https://github.com/google/GNM)；[官方 Head 页面](https://google.github.io/GNM/head/)；[Head Prediction 文档](https://github.com/google/GNM/tree/main/gnm/prediction)；[XR Blocks 示例](https://xrblocks.github.io/docs/samples/GNM-Head/)
- [GitHub Trending Python 周榜](https://github.com/trending/python?since=weekly)；[主分支维护提交](https://github.com/google/GNM/commit/aa3c1150a8b0ab75304cd8784a840accb5a47f0c)；[GitHub Releases](https://github.com/google/GNM/releases)；[Hacker News 讨论](https://news.ycombinator.com/item?id=50997015)
- Stylianos Ploumpis 等，[GNM Head 研究论文](https://arxiv.org/abs/2607.23687v1)与[作者项目站](https://syntec-research.github.io/GNMHead/)；图 7、8 取自论文；眼球图取自作者项目站，对应论文图 9，采用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)，图面未改动。
- [FLAME 项目页](https://flame.is.tue.mpg.de/)；[DECA 项目页](https://deca.is.tue.mpg.de/)
