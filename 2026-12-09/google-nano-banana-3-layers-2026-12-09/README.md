---
title: "Nano Banana 3 把一张图拆开改"
date: "2026-12-09"
weekday: "星期三"
slug: "google-nano-banana-3-layers-2026-12-09"
category: "big-tech-models"
description: "Nano Banana 3 把平面图拆成可继续编辑的素材，支持局部修改、透明 PNG 和带活字的 SVG。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/nano-banana-3.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# Nano Banana 3 把一张图拆开改

一张海报已经出完，客户临时想换标题、把主角挪到左边。以前最怕点下「重新生成」：标题改好了，手里的杯子和背景灯光也跟着换了。北京时间 12 月 9 日凌晨，谷歌发布 Nano Banana 3，给这张已经压平的图重新拆出图层。

## 要点速览

- 点一下、画个圈或用文字指定对象，就能单独改图。有明确边界时，API 也支持传入蒙版。
- 一张平面图可以拆成背景、主体和文字等图层。API 和 Google Flow 还支持可编辑文字的 SVG 输出。
- 原生生成支持 1K、2K，最高可放大到 8K。Google Cloud 公布的企业 API 价格约为每张 1K 图 0.034 美元，与 2.1 持平。

## 从一张成图里，把东西一件件拿出来

谷歌的发布演示选了一张山野图。展开以后，天空、山脊、近处的岩石和人物各有一层，连近景里手拿的牛仔帽也能单独拿出来。原先被挡住的画面由模型补绘，挪开前景以后，后面的图层还能接着用。

![山野图中的天空、山脊、人物与帽子分层展开](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/google-layers.png)

*图片来源：Google 发布页嵌入的分层交互演示截图，2026-12-08。*

拆图层和抠图解决的是两件事。抠图带走主体，拆图层还要留下能继续编辑的场景。手里只有一张旧海报时，取出主角就能做新尺寸，抽走旧文案留下的空白则能重新排版。

补绘依然是生成。拿掉杯子之后补出来的桌面，是模型推测的纹理。对活动海报，这块补绘可以派上用场。对需要还原现场的图片，原始文件才记录了当时拍到了什么。

局部编辑则直接在成图上动手。在 Gemini 里可点选画面对象，在 API 里可以用蒙版限定范围。比如把蓝杯改成指定色号时，交给模型的是杯子表面那一块。需要整张图沿用同一套品牌色时，也可以把 HEX 色值直接写进提示词。

![Google Flow 中用选区框圈出画面人物](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/google-flow.png)

*图片来源：Google Flow 发布公告所载官方演示视频预览，2026-12-08。*

## SVG 里保留活字，下一版可以接着改

这次最实用的交付物之一，是带活字的分层 SVG。以活动海报为例，第一次生成背景和构图，第二天场地变了，可以在支持的编辑流程里直接改场地名称、字体与位置，省下一轮模型调用。

Google Cloud 的说明也提到，SVG 可以同时包含图像层和文字。交到设计师手里时，文字能继续排版，图像素材仍可作为独立元素处理。需要把主体放进现成稿件时，带透明通道的 PNG 则更直接。

| 交付格式 | 适合的下一步 |
| --- | --- |
| 透明 PNG | 把商品或贴纸放到别的底图上 |
| 分离的图层 | 重排主体、背景和文字，做另一种版式 |
| 带活字的分层 SVG | 在支持的编辑器中改字、换字体和挪位置 |

![六种贴纸的透明底输出示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/google-stickers.png)

*图片来源：Google 模型发布公告的透明 PNG 功能演示，2026-12-08。*

这三个入口可以用在同一张新品图上。详情页用透明 PNG 套进固定模板，横幅用分层图把主体移到右边，门店海报留一份带活字的 SVG，让同事自行替换营业时间。

若活动标题要从中文换成更长的德文，活字让排版人员能先调字号、再调行距。若交付的是嵌入网页的 SVG，也值得先试一次实际导入，检查字体替换和不同终端上的显示效果。

## 曲线拉开了多少？

DeepMind 模型卡给了一组内部对照。在带思考的版本里，蒙版和涂画编辑的 Elo 中心值从 2.1 的 972 升到 3 的 1072，商品一致性从 979 升到 1053。这个 Elo 来自同题样图两两比较，反映评审偏好。

![谷歌内部图像编辑评测对比柱状图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/google-benchmark.png)

*图片来源：Google Cloud 模型发布公告的编辑评测图，2026-12-09。*

分层项目里，Nano Banana 3 的中心值为 1109，GPT-Image-2.5 Sunburst 为 997，表中没有 2.1 的分层分数。风格化项目则由 2.1 以 1098 对 1040 领先。这组数字更适合用来挑试用场景：同一件商品反复换景，比单纯换画风更贴近新版的长处。

品牌色同样值得单看。模型卡的配色控制项目里，新版比 2.1 的分数明显抬升，GPT-Image-2.5 Sunburst 仍然更高。如果成品必须使用精确色值，把关键色块留成可编辑元素，后续就能直接填入品牌色。

![同一副眼镜在多种场景中的一致性示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/google-glasses.png)

*图片来源：Google 模型发布公告的眼镜一致性演示，2026-12-08。*

谷歌还公布了 1K、2K 原生生成和最高 8K 放大。8K 说的是放大后的交付尺寸。做大幅物料可以先在较小尺寸定构图，等细字、边缘与材料纹理都满意，再生成或放大最终版本。

## 想试一张图，从哪里开始？

在新版已开放的地区，手头有旧海报的读者可以先在 Gemini 应用传一张图，点选主体，只要求替换一个颜色。第二轮再调整主体位置，看看连续两次修改后，背景和主体还剩多少可以拿去做下一版。

想做拆层和后续排版，可以进 Google Flow 网页版。谷歌为它加了图像编辑器和 8 项 Flow Tools，覆盖分层、SVG 提取和文字编辑。新版模型在 Flow 网页和移动端陆续上线，新编辑器和工具在网页端，高级功能随 AI Pro、Ultra 等权限开放。

要把这能力接到自家工具里，Google Cloud 的企业 API 已公布每张 1K 约 0.034 美元的价格。按这个近似单价，300 张各生成一次约 10.2 美元。实际支出还取决于调用次数、输出尺寸和计费方式，每张做三轮就要把重做次数算进去。

最容易上手的小项目，是拿一张已经定稿的商品海报做两个尺寸。先把背景和商品拆开，再分别做横版和竖版。若只需要一张干净的商品图，就从主体层导出透明 PNG，把海报里的背景留给下一次活动。

**Nano Banana 3 最有意思的变化，是生成结束后还能把图拆开，让下一版从已有的画面接着做。**

## 来源

- [谷歌 Nano Banana 3 发布公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- [Google DeepMind Nano Banana 3 模型卡](https://deepmind.google/models/model-cards/nano-banana-3/)
- [谷歌 Gemini 应用更新](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- [Google Flow 发布公告](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/)
- [Google Cloud 企业 API 发布与价格](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)
