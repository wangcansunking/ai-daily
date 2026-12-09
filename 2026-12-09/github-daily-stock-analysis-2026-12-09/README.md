---
title: "daily_stock_analysis 7.69万星，AI读行情"
date: "2026-12-09"
weekday: "星期三"
slug: "github-daily-stock-analysis-2026-12-09"
category: "github-trending"
description: "从单个公开代码起步，把行情数据、新闻和模型报告整理成可回看的研究记录。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/stock.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# daily_stock_analysis 7.69万星，AI读行情

一份像样的市场笔记，常常要在行情页、新闻页和自己的历史记录之间反复切换。daily_stock_analysis 把行情、消息和模型生成的摘要装进一个开源工作台，昨天的报告也能留在原处。

12 月 9 日午班截稿时，它在 GitHub Trending 的 Python 日榜排第 11，累计 76,901 星，当天新增 249 星。12 月 6 日发布的 v3.36.0 新增澳股支持，市场覆盖扩到七个。最值得动手的，是把「今天出了什么消息」变成一份隔天还能对照的研究记录。

## 要点速览

- 项目将行情和新闻线索送给大模型，输出可阅读的报告，并支持保存历史。
- 先用 `--dry-run` 只取数据，再打开 Web 工作台生成报告，排错更省时间。
- 不同市场的行情、财务和新闻覆盖有差异，从一个代码起步更容易掌握。
- 研究记录可保存在本地，配置模型和搜索服务时要考虑实际请求走向。

![DSA 工作台中的报告和历史栏](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/dsa-workspace.png)

*图片来源：DSA 官方仓库工作台演示取帧，2026-12-09。*

## 行情、消息、分析，各走一段

项目把三段活串了起来。行情段按市场读取数据，新闻段可接搜索服务，模型再组织摘要和分析。前两段决定这份报告手里有多少材料，第三段决定材料怎样呈现。

区别在跨市场时格外明显。相同名字可能对应多地上市，价格和交易日历各有口径。仓库专门维护了市场能力表，逐项标出不同市场对日线、现价、财务指标等功能的支持情况。填一个代码前，先从对应市场那一行找数据范围。

如果模型结论很完整，而报告所用的数据只到上一交易日，就把它当成那个时间点的研究记录。若只需要梳理一个事件，人工打开新闻原文，再将日期和来源与报告并排放，后面回头看也知道两份材料是怎样接上的。

| 路径 | 当次产物 | 适合拿来做什么 |
| --- | --- | --- |
| 只跑数据 | 行情拉取结果 | 确认标的和交易日期 |
| 手动跑一次分析 | 一份历史报告 | 把行情与消息放到同一页 |
| 配置定时任务 | 相同流程的多期报告 | 对照模型如何转述新事件 |

## 本地先拉一次行情，再请模型写

按仓库说明准备 Python 3.10+。用虚拟环境装依赖，将 `.env.example` 复制成 `.env`，按模型配置指南选择服务。先把自选代码缩到一个，保留其他渠道的默认设置，通知也先关着。

```bash
git clone https://github.com/ZhuLinsen/daily_stock_analysis.git
cd daily_stock_analysis
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python main.py --stocks AAPL --dry-run --no-notify --no-market-review
```

这是用公开代码演示数据管线。Windows 用对应的虚拟环境激活命令。项目文档将 `--dry-run` 定义为仅获取数据、跳过 AI 分析，而 `--no-market-review` 关闭独立的大盘复盘，这一轮可以专心看行情路径。在换市场时，也可以用相同的命令换一个代码。

第一段走通后，按指南配好模型，再运行 `python main.py --serve-only --host 127.0.0.1 --port 8000`。这条命令启动服务，启动那一刻不会额外触发一次分析，已经启用的计划任务可能被恢复。打开浏览器进入本地地址，源码部署若缺前端资源，按官方指南完成前端构建。

![DSA 工作台设置与配置备份界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/dsa-config.png)

*图片来源：DSA 官方仓库设置与配置备份截图，2026-12-09。*

回到首页手动运行一次，把生成时间、标的和行情日期一起记下来。下次继续用同一个标的，改动一个变量就够了，例如换搜索源或缩短新闻时间窗口。两份报告并排放，才容易区分是材料变了，还是模型改了表达。

## 报告能回看，消息才留得住

工作台把历史、自选和今日放在首页同一处。第一次生成后，可以到历史记录打开完整 Markdown，挑两条影响判断的消息回到原始出处。网页里的分数，和报告里附的事实依据，值得分别留存。

大盘复盘还提供单独的历史入口。想记录同一天的市场背景时，可以将复盘结果和个股报告分开保存。这样隔一周再打开，不会把指数表现、板块动向和单一标的事件揉成一团。

要把它接进每天的研究流程，可以先固定三个字段：行情截止时间、资料链接和报告生成时间。出现交易日缺口时，先从数据来源和该市场的日期解释入手。新闻搜不到时也留空，比让模型拿更早的消息补齐更容易回顾。

## 先把报告留下，再决定哪些事值得提醒

工作台也有告警规则、触发记录和通知配置。先连续攒几期报告，找出团队确实会回看的变化，再为这些时间点加提醒。按周看研究笔记的人，通常用不上每条事件的即时推送。

![DSA 告警中心的规则与触发历史](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/dsa-alerts.png)

*图片来源：DSA 官方仓库告警中心截图，2026-12-09。*

自部署可以把历史文件放在自己管理的环境，使用外部行情、搜索或模型服务时仍会发起网络请求。若只想演示报告工作流，用公开标的和虚构备注即可。通知范围也建议从一个测试入口起步。

这套项目最有用的一次运行，是把当天的公开资料和模型的转述一起留下，让下一次研究有材料可以接着读。

## 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python?since=daily)
- [daily_stock_analysis 官方仓库](https://github.com/ZhuLinsen/daily_stock_analysis)
- [项目部署和 WebUI 指南](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/full-guide.md)
- [模型配置指南](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/LLM_CONFIG_GUIDE.md)
- [各市场的数据支持说明](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/market-support.md)
- [告警中心官方文档](https://github.com/ZhuLinsen/daily_stock_analysis/blob/main/docs/alerts.md)
- [v3.36.0 发布说明](https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.36.0)
