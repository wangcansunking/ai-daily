---
title: "DeepSeek 搜图 API：只用照片一角找网页图片"
date: "2026-12-26"
weekday: "星期六"
slug: "deepseek-search-api-image-search-2026-12-26"
category: "china-ai"
description: "DeepSeek Search API 新增以文搜图、以图搜图与指定区域；它找的是网页图片，不是用模型生成或描述图片。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-noon-deepseek.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# DeepSeek 搜图 API：只用照片一角找网页图片

给 AI 一张雨夜街景，它能告诉你画面里有一家店。可如果你想找的是这家店的旧照片，或者想知道这块招牌在哪个网页出现过，识图就不够了。

12 月 25 日，DeepSeek 给 Search API 加上搜图，还能指定只搜照片里的一角。

## 要点速览

- 新增 **以文搜图**和**以图搜图**：前者拿关键词去找已有图片，后者用一张图搜索，还可以加文字线索、限定一个矩形区域。
- 响应带图片信息和来源网页，可以接到自己的应用里。图片相似不等于出处可信，网页链接也不是版权授权。
- 这是已有搜索接口的更新，不是新模型发布，也不代表网页端或 App 已全量开放同一个操作入口。
- 下面参数来自官方文档，编辑部没有实调，也没有测覆盖率、召回质量、延迟或账单。没有依据判断它比 Google Lens 或其他方案更准。

![DeepSeek 更新日志标示 12 月 25 日上线 Search API 图片搜索](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-deepseek-update.png)

*图片来源：DeepSeek 更新日志，2026-12-25。*

## 识图是问这张图，搜图是问外面的网页

模型看图时，回答主要围绕你给的画面：招牌是什么颜色、字像不像某个品牌，有没有可辨认的地标。但它只靠这张图，不会凭空知道原照片最早被谁发在哪。如果需要网页上的另一张图和它所在的页面，就要在外部资料里找。

DeepSeek 在 10 月 17 日宣布开放自研搜索 API。12 月这次更新让开发者可以直接用图提出检索请求，不必总是先让模型把画面翻译成关键词。比如一张旧海报上的字体、配色和构图都能当线索，其中有些细节很难用一句话写出来。

搜到的也不一定是原图。查一处建筑时，网页可能给你相似立面；查海报时，可能找到裁剪版或转载页。返回结果更像一组值得点开的线索，不能直接当作身份、时间或归属的结论。

## 这 3 种搜法，各有一个用武之地

| 手头有什么 | 搜法 | 适合找什么 |
| --- | --- | --- |
| 记得展名和年份 | 文字搜图 | 某一届展览的已有海报 |
| 有一张完整海报 | 整图反搜 | 相似构图、转载页面或其他版本 |
| 只有街景一角有线索 | 指定局部反搜 | 招牌、图案或带有辨识度的部件 |

比如找「某馆 2024 年夏季展览海报」，用 `text_to_image`，把展名、场馆和年份写进 `query`。这叫以文搜图，服务器去找网上已存在的内容；文生图则是按描述生成新图，不会顺手给你一张原始海报的来源。

![DeepSeek 网页搜索文档展示以文搜图请求的 JSON 代码示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-deepseek-text.png)

*图片来源：DeepSeek 网页搜索文档。*

一整张街景里可能还有公交车、大楼和行人。如果你只想搜右下角那块招牌，可以给图像请求附一个矩形。反过来，门牌和临街路口恰好能说明是哪家分店时，裁得太紧就可能丢线索。整图和局部提供的是两种不同信息，并排看比预设哪种一定更好更有用。

## 从一张你有权提交的图片试起

1. 用 DeepSeek API Key 以 Bearer 方式鉴权，向 `POST https://api.deepseek.com/v1/tools/search` 送 JSON。选一张公开且有权使用的图片；证件、公司截图和私人相册不是合适的练习材料。
2. 将 `type` 写成 `image_to_image`。`image.url` 和 `image.base64` 只选一个；需要缩小范围就加 `image.region`。可用文字 `query` 补充你已知的街区。`count` 设为 5，即请求至多 5 条结果，不保证一定有匹配。
3. 用每条结果的 `image.thumbnail_url` 做预览；缺失时可用 `image.url`，两者都不可用就留空。结果项外层 `url` 指向来源网页。想找出处就点回网页读上下文，不要拿短期缩略图链接当长期存档。

![DeepSeek 网页搜索文档展示以图搜图及区域坐标的请求示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-deepseek-crop.png)

*图片来源：DeepSeek 网页搜索文档。*

坐标用 **0 到 1** 的相对值，不是像素。假设招牌从画面左缘量起在 60% 到 90%、从顶缘量起在 30% 到 55%，四个值就是 `x_min=0.60`、`x_max=0.90`、`y_min=0.30`、`y_max=0.55`。

最大值要分别大于最小值；不传区域就按整图搜。要注意，指定区域限制的是参与检索的内容，不等于只把那一角发给服务。若其余部分含有不该共享的信息，应先在本地裁掉，再上传裁好的图。

![DeepSeek 文档链接的示例查询图片，展示聊天界面中的响应样式](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-deepseek-guide-input.webp)

*图片来源：DeepSeek 网页搜索文档。*

这张界面图只是官方请求示例里的**输入图片**，不是搜索结果。正因为输入是网页截图，裁掉界面边框后只搜内容区，和把整套聊天界面作为搜图线索，是两个不同的问题。

## 个人随手查图，和开发者接入，是两件事

像 Google Lens 这样的交互式工具适合在手机上点选后立即浏览。偶尔找一次同款，没必要为此专门集成接口。

DeepSeek 的优势在于，同一个 Search API 可以接文本或图片，并把来源、摘要、图片地址作为字段交还给你，方便在现有工作流里保留网页线索。这是接口形态的差别，不是准确率对比。

比如做图库工具，可以先展示少量候选和来源，再让用户自己选值得保留的网页。官方说搜索价格与文本搜索标准一致，按符合条件的成功请求计费。用于预览的临时图片链接有效期为 **7 天**，长期留档应优先记录来源页和取得的授权。

遇到两个网页用同一张图，目录里可以先把它们并排放着：一个可能是展方的活动页，另一个只是转贴。搜索缩短的是找候选的时间；若要给照片署名，仍得回到页内看标题、署名和转载说明。

现在有 API Key 的开发者可以照文档接入；普通用户不应据此推断网页端或 App 已经全量出现同样的按钮。覆盖率、召回、延迟和账单没有实测，结果页是谁转载的、能不能使用图片，也都要和搜到了什么分开判断。

想问画面里有什么，找识图模型；想带着一小块画面去网页上找候选及来源，这才是 DeepSeek 这次新增的工具。

## 来源

- [DeepSeek 中文更新日志](https://api-docs.deepseek.com/zh-cn/updates/)
- [DeepSeek 网页搜索指南：图片搜索](https://api-docs.deepseek.com/zh-cn/guides/search/#image-search)
- [Search API 参考](https://api-docs.deepseek.com/api/search/)
- [Google 搜索帮助：使用图片搜索](https://support.google.com/websearch/answer/1325808)
