---
title: "Qwen Code 给 CSV 画图，选 2 格问 AI"
date: "2026-12-28"
weekday: "星期一"
slug: "qwen-code-0320-table-chart-2026-12-28"
category: "ai-tools-practice"
description: "用 7 条模拟记录画柱状图，从 54 单定位到原表的 A4 和 B4。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261228-qwen.png"
batch: "noon"
cover_style: "data-visualization"
---

# Qwen Code 给 CSV 画图，选 2 格问 AI

同一张订单表里，北区出现了两次，一行 132 单，另一行只有 54 单。你想问 AI 的是后面那行，可把表格按销量一排，连它原来在哪儿都得重新找。

## 要点速览

- Qwen Code 0.32.0 能给本地 CSV、TSV 和增强 Markdown 表格画图。两条同名记录会分开画，点柱子就能找回原来的单元格。
- 图表按当前顺序最多取前 100 行、前 20 列。空白留空，低值也可能有合理解释。
- 作图不增加模型调用。把图点加入草稿后还得手动发送，届时引用会交给配置的模型，费用随服务而定。
- 下文用 7 条虚构订单记录演示，操作依据官方文档和项目截图，编辑部未安装实测。

![同名的两条 North 在柱状图上各占一根柱子](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-qwen-1.png)

*图片来源：Qwen Code PR #22167，2026-12-24。*

## 比较几个数，何必先开一场对话

刚改完一段导出程序，项目目录里多了一个 CSV 文件。打开预览，列名都对，行数也差不多。可某个地区的订单是不是少得离谱，盯着数字看半天还没把握。

过去可以另开表格软件，选两列插入图表。也可以让编程助手写段程序跑一遍。但如果只是想知道哪几行值得细看，光是给模型解释列名、分组方式和空值处理，就要费一番工夫。

阿里千问团队的开源编程助手 Qwen Code 原本主要在命令行里用。团队 11 月已经介绍过浏览器工作区 Web Shell 和桌面版，能把项目文件和对话放在同一屏上。

12 月 24 日，团队先后合入表格画图、从图上选点加入草稿两项改动。26 日发布的 0.32.0 收进了这两项功能，同日也提供桌面安装包。下面走浏览器这条路。

![0.32.0 发布说明列出表格相关变化](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-qwen-2.png)

*图片来源：Qwen Code v0.32.0 发布页，2026-12-26。*

## 第一步，把两条北区记录放进同一张表

准备 Node.js 22 或更高版本。以下命令适用于已经装好 npm 的环境，若电脑已有其他版本的 Qwen Code，第一条会改动全局安装的版本。

1. 在终端运行 npm install -g @qwen-code/qwen-code@0.32.0。
2. 输入 qwen --version，确认显示 0.32.0。
3. 建一个空文件夹。用纯文本编辑器把下面八行存为 orders.csv，包括第一行表头。别把客户资料和密钥放进练习目录。

Region,Orders,Margin,Batch  
North,132,8,June  
East,315,24,June  
North,54,-3,June  
South,185,,June  
Central,96,8,June  
West,227,n/a,June  
East,201,10,July

留意 Margin 这一列。South 那行连续两个逗号，中间少了一个值，West 则写着 n/a。最后一行 East 属于七月，正好可以用来判断筛选有没有生效。

终端进入这个文件夹，运行 qwen serve --open。

浏览器默认打开 本机 4170 端口的页面（127.0.0.1:4170）。

如果提示认证，按引导设置服务商，也可以启动 qwen 后输入 /auth。

![Web Shell 浏览器工作区和对话入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-qwen-3.png)

*图片来源：Qwen Team 官方博客，2026-11-02。*

## 第二步，画出两根叫 North 的柱子

1. 在右侧项目文件区打开 orders.csv，切到 Table 表格视图。Source 显示的是文件原文。
2. 筛选 June，应该剩下六条数据。清掉手动选区，直接用筛选结果。想只画一小块时，也可以拖出至少两行两列的矩形。
3. 按 Orders 从小到大排列，点 Chart。维度选 Region，决定每根柱子叫什么。度量选 Orders，决定柱子有多高。

默认柱状图里，最矮的柱子应该是 North 的 54 单。

往右隔着 Central 的 96 单，才是另一根 North，132 单。

工具保留了两条记录，没有擅自把它们加成 186 单。

如果只想知道北区总量，186 恰好是你要的答案。换成排查导出结果，合并反倒会藏起关键线索。两行究竟来自不同门店，还是一次导出写了两遍？这张表连门店编号都没有。

接着把度量改成 Margin，切换到折线图。负数 -3 有明确的数值，空白和 n/a 会留下缺口。这里的横轴仍是地区，连线的上下起伏也不能当成按天变化的趋势。

找不到 Chart 时，先点回 Table，确认筛选还有结果。一个很容易忽略的细节是，手动选中的单格也会优先于筛选范围。这时哪怕屏幕上有六行数据，选区依然只有一格。

## 第三步，点中 54，别急着发送

切回 Orders 柱状图，点 54 那根柱子。原始记录号应该是 #4，因为文件第一行是表头。即使排序后它排在最前面，原文件里的位置也没变。

![点击 54 后定位第 4 条记录，草稿只带入两格](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-qwen-4.png)

*图片来源：Qwen Code PR #22172，2026-12-24。*

点 Add point to draft，草稿会引用 A4 和 B4，分别对应 North 和 54。

你在本地能展开那一整行，加入草稿的却只有画这个点用到的两格。

C4 的 -3 和 D4 的 June 没有跟着进去。

可以把这句话粘到草稿里。

「只根据当前引用，说出地区和订单量。要判断这个数字为什么偏低，还缺哪些信息？请不要读取其他文件，也不要猜原因。」

如果想比较两次记录，再补上 A2 和 B2。两者相差 78 单，但表里没有先后日期，不能说订单下跌了 78 单。发送前读一遍草稿，确认愿意交给模型的内容，再手动发送。

## 文件有几万行时，先别下结论

图表只读当前视图顺序的前 100 行和所选前 20 列。把几万行订单升序排列，图上可能全是小单。改成降序，画面里又可能只剩大单。注意弹窗里的省略数量和预览截断提示。

|手头的任务|顺手的选择|
|---|---|
|在代码目录里追一条记录|Qwen Code 画选区，再回到源文件|
|合并几份获准上传的数据做统计|ChatGPT 数据分析可用 Python 处理|
|团队已在共享表里工作|Google Sheets 里的 Gemini 可生成图表并插回表格|

这份对照依据各家公开资料，编辑部未安装实测。Qwen Code 的客户端开源，本地出图不额外调用模型，真正发问时引用会传给所选服务，费用取决于订阅或 API 计费方式。

下次发现一根特别矮的柱子，先点回它来自的那两格，再决定要不要把问题交给 AI。

## 来源

- [正式版说明](https://github.com/QwenLM/qwen-code/releases/tag/v0.32.0)
- [桌面版安装包](https://github.com/QwenLM/qwen-code/releases/tag/desktop-v0.32.0)
- [快速入门](https://qwenlm.github.io/qwen-code-docs/zh/users/quickstart/)
- [Web Shell 教程](https://qwenlm.github.io/qwen-code-docs/en/blog/quickstart/web-shell-and-desktop/)
- [表格图表设计](https://github.com/QwenLM/qwen-code/blob/v0.32.0/docs/design/web-shell-table-chart.zh-CN.md)
- [选区作图](https://github.com/QwenLM/qwen-code/pull/22167)
- [图点引用](https://github.com/QwenLM/qwen-code/pull/22172)
- [认证方式](https://qwenlm.github.io/qwen-code-docs/zh/users/configuration/auth/)
- [ChatGPT 数据分析](https://openai.com/index/improvements-to-data-analysis-in-chatgpt/)
- [Gemini 表格制图](https://workspaceupdates.googleblog.com/2025/01/generate-charts-and-insights-with-gemini-google-sheets.html)
