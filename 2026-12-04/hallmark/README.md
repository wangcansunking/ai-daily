---
title: "Hallmark 日增 1,039 星，50 套网页主题"
date: "2026-12-04"
weekday: "星期五"
slug: "hallmark"
category: "github-trending"
description: "从 50 套主题、首屏单独试做和八种宽度检查入手，用一个预约页上手 Hallmark。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/hallmark.png"
batch: "noon"
cover_style: "realistic-editorial-photo"
---

# Hallmark 日增 1,039 星，50 套网页主题

让 Claude Code 做三个行业的首页，最后却收到了三版同款大标题、圆角卡片和蓝紫渐变。开源设计技能 Hallmark 把这件事倒过来做：先问访客来网站干什么，再定用什么视觉材料。12 月 4 日，它在 GitHub CSS 日榜排第 3，累计 66,254 颗星，榜面显示今日新增 1,039 颗。

## 要点速览

- Hallmark v2 有 50 套视觉主题，每次先给出三套候选，也可以从头做定制方向。
- 同一主题可以做出不同版式。主题管字体、颜色、材质和组件，访客的任务决定页面结构。
- 项目用真实浏览器在八种宽度检查页面，并安排一轮使用独立上下文的复看。
- Claude Code、Codex CLI 和 Cursor 都能用，适合拿一个功能明确的页面先试。

## 做银行对账与做香水官网，从第一屏就该分道走

项目 README 展示了一组很直观的样板。Dusk 的 Closewise 做的是银行对账，Cobalt 的 Relay 面向要接入 webhook 的开发者。两组产品访问者的来意不同：一个要知道月底对账能省下什么工作，一个要尽快理解 API 能接收什么。页面的第一行字、最抢眼的组件和主要按钮自然也不同。

![Dusk 主题下的银行对账产品页面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/hallmark-dusk.jpg)

*图片来源：Hallmark 官方 GitHub 仓库 Dusk 示例截图，2026-12-04 获取。*

Hallmark 的做法是先读已有项目的字体、配色、框架和设计文档，再问你要照片、截图和真实数字。接下来从主题库给出三个方向。README 说，每套主题有一份不超过 8 KB 的说明和一张示例图，生成时只读选中的那一份。此前锁定的品牌信息仍然可以进入开工前的上下文。

![Cobalt 主题下的 Webhook API 页面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/hallmark-cobalt.jpg)

*图片来源：Hallmark 官方 GitHub 仓库 Cobalt 示例截图，2026-12-04 获取。*

这解释了为什么它值得用一个真实项目试试。写「做一个高级感的 SaaS 首页」，模型很容易按自己见过最多的版本填空。改成「访客刚收到 webhook 文档，首屏要能复制最短示例」，可用版式一下子就少了，选择也更有依据。热门的设计技能把这类约束写进了流程，因而能在不同会话里重复使用。榜单星标反映关注度，README 的样板可以看出方向，交付质量仍取决于具体页面。

## 先让首屏成立，再把页面做长

仓库写得很细。页面先只做首屏，单独渲染、复看，再补后面的内容。整页完成后，项目脚本用真实浏览器在八种宽度下跑一遍，再交给拿到新上下文的子代理复看。手机首屏看不见主按钮、表单点完只弹一句感谢、滚动时动效无处可关，这些都得在交付前处理。

| 规则层 | 处理方式 | 典型例子 |
| --- | --- | --- |
| Floor | 硬底线 | 对比度、键盘焦点、减弱动效、手机布局 |
| Reflex | 有理由可以保留 | 默认给每个标题配小标签 |
| Finish | 作为收尾优化 | 进一步打磨细节 |

Reflex 这层尤其适合现有品牌。字距放得很开的全大写标签，用在所有小标题上会显得机械，用在确有这套排印语言的香水网站上则可能成立。规则给设计师留了说清理由的空间。类似的取舍也适用于满屏图片：时装专题可以靠画面推进，订阅设置页首先要让人找到操作。

![Atelier 主题下的香水品牌页面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/hallmark-atelier.jpg)

*图片来源：Hallmark 官方 GitHub 仓库 Atelier 示例截图，2026-12-04 获取。*

## 拿一个预约页，给它两条真实约束

1. 进入一个可随时丢弃的练习项目。按 README 的安装方式运行 `npx skills add nutlope/hallmark`，省略 `-g` 把范围留在当前项目。项目要求 Node.js 18 或以上；完整浏览器检查另需 Chrome 和 Puppeteer Core。
2. 在 Claude Code 输入 `/hallmark`，在 Codex CLI 输入 `$hallmark`，然后描述具体任务。也可以直接要求使用 Hallmark 来做这个页面。
3. 把业务动作写在最前面。例如「访客选服务和时段后预约。已有日期接口和提交逻辑，移动端点进来先看到最近可约时段。没有现成照片，保留产品原有字体。」
4. 先在窄屏走一遍预约流程，再到桌面检查信息密度。把日期无库存、提交失败和成功后的反馈也走一次。这样看到的是有响应的页面，而不只是一张好看的首屏。

写需求时还可以直接给反例。比如「别把每项服务摆进一样大的卡片，普通访客会按价格和时段挑选」。带上现成服务清单与价目表，模型就能分清该做对比表还是预约选择器，也不用虚构客户数字来撑版面。

已有产品也可以按仓库文档用 redesign 模式指定目录，明确哪些链接、字段和处理逻辑要留下。改版先在分支里做，跑团队原有的交互测试。静态标记还在，并不能保证日期格式、接口错误或登录跳转按旧流程工作。

![Furrow 主题下的农场记录产品页面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/hallmark-furrow.jpg)

*图片来源：Hallmark 官方 GitHub 仓库 Furrow 示例截图，2026-12-04 获取。*

也可以给模型同一份短需求，分别做普通生成和 Hallmark 生成，固定素材与框架，只比较三件事：主操作露出来没有、手机上能不能走完、内容是否都来自你给的资料。先把产品的一个动作交付好，下一页自然知道怎么延续。

**想用 Hallmark 做出跟产品有关的页面，第一句就告诉它访客来这里办哪件事。**

## 来源

- [GitHub Trending · CSS 日榜](https://github.com/trending/css?since=daily)
- [Hallmark 仓库、v2 说明与示例](https://github.com/Nutlope/hallmark)
- [Hallmark 主题展示](https://usehallmark.com/)
