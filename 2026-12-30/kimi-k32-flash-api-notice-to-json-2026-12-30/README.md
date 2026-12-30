---
title: "Kimi Flash 开放 API：1 份通知变 3 列"
date: "2026-12-30"
weekday: "星期三"
slug: "kimi-k32-flash-api-notice-to-json-2026-12-30"
category: "ai-tools-practice"
description: "用虚构活动通知在 Playground 练手，再用同一段提示发一次 API 请求。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261230-noon-kimi.png"
batch: "noon"
cover_style: "data-visual"
---

# Kimi Flash 开放 API：1 份通知变 3 列

一份活动通知可以有五段，真正塞进日历的往往只有三项：活动、日期、地点。月之暗面现在把 Kimi K3.2 Flash 开放给 API 用户，可以先在浏览器里试着抽这三项，再让同一套提示处理下一份通知。

## 要点速览

- 北京时间 12 月 29 日，Kimi 官方宣布 **K3.2 Flash API 已上线**。这是开放程序调用，模型早已在网页和 App 等入口亮相。
- **报告缺什么，就让结果空一格。** 用 Playground 试一份虚构通知，再把 `event`、`date`、`room` 三个字段交给脚本。
- 国内常规输入每百万 token **2 元**，输出 **8 元**；API 兼容 OpenAI 的 Chat Completions 接口。

![Kimi K3.2 Flash 官方发布主视觉](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-noon-kimi-flash.webp)

*图片来源：Kimi 技术博客，2026-12-22。*

## 一封通知，别再让 AI 写一封回信

假设你帮图书馆维护活动表：每周会收到培训、讲座和招募公告，有人把日期写在标题里，也有人把地点丢到最后一行。让聊天机器人总结，每回都要从回答里找回那三个值。固定字段之后，程序可以把日期送进日历，把待定教室留在表格里。

Flash 先在网页、App、Work 和 Code 等入口推出。API 开了以后，不需要同事逐条粘贴再抄结果。只要脚本接好，换的是通知原文，字段约定、模型名和调用方式都能沿用。这才是这次上线对文档工作的变化。

三列也足够接起两个日常动作。活动先按日期排进日历草稿；缺教室的条目则留在待补表里，等场地确定后再更新。先把字段读准，比让模型顺手给参与者群发通知更容易落地。

## 第一步：在 Playground 写清楚哪一格该空着

1. 登录 [Kimi 国内 Playground](https://platform.kimi.com/console/projects/playground)，在项目里选择 `kimi-k3.2-flash`。用国际账户则走[国际工作台](https://platform.kimi.ai/console/projects/playground)，不要混用两边的余额和密钥。
2. 输入这句要求：从下面的通知提取活动名 `event`、活动日期 `date`、教室 `room`。日期用 `YYYY-MM-DD`，缺项填 `null`，只返回 JSON 对象。
3. 接在提示后贴一条虚构通知：图书馆志愿者培训将于 2027-01-08 举行；教室待定。这个例子的目标是活动名原样保留、日期为 `2027-01-08`、教室为 `null`。这是预期，不是已取得的返回。

![官方工作台的提示输入和用量统计界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-noon-kimi-playground.png)

*图片来源：Kimi 工作台文档。*

空值值得专门约定。`null` 表示「原文没给」，引号里的「待定」是一段字符串。写进表格后，前者可以用筛选功能找出来，留给同事补录。两者混用，脚本就得猜什么时候「待定」算地点。

接着换两条虚构通知：一条写全三个字段；另一条同时写报名截止日和活动当天。第二条若抽错，就把「只取活动当天，不取报名截止日」写进提示。别光在同一份材料上反复润色；换份通知才看得出这个规则能不能复用。

如果原文只写「周五」，也别让模型随手挑一个日期。可以把「只能用原文明确给出的年月日，无法确定则填空」加进提示。等你确认有可靠的通知发布日期，再另写一条规则处理相对日期。

## 第二步：同一段提示，改成 API 请求

在 [API Keys 页面](https://platform.kimi.com/console/api-keys)建项目密钥，放进本机的 `MOONSHOT_API_KEY` 环境变量，不写进代码或共享文档。国内地址是 `https://api.moonshot.cn/v1`；国际地址换成 `https://api.moonshot.ai/v1`，并用对应项目的密钥。

curl -fsS https://api.moonshot.cn/v1/chat/completions -H "Authorization: Bearer $MOONSHOT_API_KEY" -H "Content-Type: application/json" --data '{"model":"kimi-k3.2-flash","reasoning_effort":"low","messages":[{"role":"user","content":"从通知提取活动名 event、活动日期 date、教室 room。日期用 YYYY-MM-DD，缺项填 null，只返回 JSON 对象。通知：图书馆志愿者培训将于 2027-01-08 举行；教室待定。"}]}'

应用拿到完整响应后，读取 `choices` 第一项里的 `message.content`，再把它解析成 JSON。上面是提示约束，不能单靠「只返回 JSON」就保证格式合法。要批量处理，按[官方结构化输出文档](https://platform.kimi.com/docs/guide/response_format)给三个字段定类型，并让无法解析或日期有歧义的通知单独留给人。

工作台跑过的三份样例，可以放在脚本旁边重复使用。每次换模型或改提示，就把三个结果排成一张小表。如果输出的文字看似通顺，日历里却填进报名截止日，先改字段规则，而不是把推理档位一口气拉满。

Flash 的推理常开，可以把 `reasoning_effort` 从 `low` 调到 `high` 重发同一份难例；不填时官方默认是 `max`。对照两个返回时，除了看是否把报名时间抄错，还可记录用量和耗时。账单统计里 `completion_tokens` 已包含推理 token，别把 `reasoning_tokens` 再加一遍。

## 不止 Kimi 能抽字段，区别在接法和价格

| API | 公开功能 | 每百万 token 牌价 |
| --- | --- | --- |
| Kimi K3.2 Flash | 100 万上下文，原生图片、视频输入，五档推理 | 国内 ¥2／¥0.04／¥8；国际 $0.30／$0.006／$1.20 |
| DeepSeek V4.1 Flash | 100 万上下文，视觉输入，支持 JSON，可关闭思考 | 国际峰时 $0.30／$0.006／$1.20，离峰 $0.15／$0.003／$0.60 |
| Gemini Helium | 100 万上下文，支持视频输入和调节思考等级 | 有免费档；付费输入 $1.50、输出 $7.50 |

三项牌价依次为常规输入、缓存命中输入、输出；Helium 行只列输入和输出。Kimi 国内最低充值 10 元、国际最低充值 1 美元，这是账户充值门槛，不是一份通知的费用。缓存写入另有费率，命中输入的便宜单价也不能套到整张账单。

![Kimi API 上线公告随帖附带的厂商基准图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261230-noon-kimi-benchmark.jpg)

*图片来源：Kimi 官方原帖，2026-12-29。*

已经在用 OpenAI SDK 的团队，Kimi 这一套容易接上旧代码；只抽简短文本，也可试试 DeepSeek 的非思考模式。手头多是活动录像，则可比较 Kimi 和 Helium 的视频输入。100 万是上下文容量，不是可输出的字数，视频也是输入而非生成能力。

编辑部未登录工作台、充值或调用 API。公告配图是厂商基准，不能拿来推断这份通知的速度、准确率或单次费用。

先跑好三种虚构通知，再拿脚本去接表格：第一件值得自动化的事，是让缺失的地点真的空着。

## 来源

- [Kimi API 上线公告](https://x.com/Kimi_Moonshot/status/2137580165806903682)、[Kimi 技术博客](https://www.kimi.ai/blog/kimi-k3-2-flash)、[平台更新](https://platform.kimi.ai/docs/platform-changelog#-kimi-k3-2-flash-launched)
- [国内快速入门及价格](https://platform.kimi.com/docs/guide/kimi-k3-2-flash-quickstart)、[国际快速入门及价格](https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart)、[工作台指南](https://platform.kimi.ai/docs/guide/use-playground-to-debug-the-model)、[Chat API 字段](https://platform.kimi.com/docs/api/chat)
- [DeepSeek V4.1 Flash 说明](https://api-docs.deepseek.com/news/news261214/)、[DeepSeek 牌价](https://api-docs.deepseek.com/quick_start/pricing/)、[Gemini Helium 官方文档](https://aistudio.google.com/docs/whats-new-gemini-helium)
