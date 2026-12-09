---
title: "LangBot 冲上 Python 日榜第 9，一个机器人接进多个群"
date: "2026-12-09"
weekday: "星期三"
slug: "github-langbot-2026-12-09"
category: "github-trending"
description: "用一套聊天逻辑接网页、Slack 或飞书，拆解 LangBot 的适配层和工作流。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/langbot.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# LangBot 冲上 Python 日榜第 9，一个机器人接进多个群

一个内部知识库机器人，先给 Slack 写一遍，再给飞书接一次，第三次还要给测试同事加网页入口。真正反复搬的，常常是同一套模型、提示词和回答规则。

LangBot 把这套逻辑安在一个后台，再让多个聊天入口指向它。12 月 9 日午班截稿时，它在 GitHub Trending 的 Python 日榜排第 9，累计 20,104 星，当天新增 282 星。前一天发布的 v4.12.1 增加了工作区侧栏搜索和附件读取。

## 要点速览

- 聊天平台接入和回答逻辑分开，同一套后端可以服务多个机器人。
- 第一次可用 Docker Compose 在本地搭后台，先用网页入口跑通问答。
- 已有 Dify 或 n8n 流程可以接进来，团队可以保留现成的业务逻辑。
- 工作流画布能把群消息、命令和定时任务画出来，方便定位每一步的数据。

![LangBot 网页机器人的路由和 Chat 绑定](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/langbot-web-bot.png)

*图片来源：LangBot 官方功能文档的网页机器人配置截图，2026-12-09。*

## 群里谁来接，后台谁来答

在 LangBot 里，Bot 负责接平台消息，Chat 或 Workflow 负责处理对话。你可以让网页机器人和另一个平台的机器人指向同一个处理逻辑，同时给不同群设置自己的触发方式。

比如办公用品问答，先写一份共用提示词，再给两个入口分别配置群聊规则。网页入口面向新员工，适合接连续提问；内部群只在有人点名机器人时回应。改请领流程时，维护一处业务逻辑就能覆盖两个入口。

项目用 LiteLLM 统一调用模型。功能文档列了 OpenAI、Anthropic、DeepSeek、Ollama 等选项，也列出了 Dify、n8n 等现有流程的接入方式。已经有服务的团队可以把它留在原处，先补一层聊天入口，再决定要不要动后端。

| 你手头已有的东西 | 从哪里接起 | 先跑的任务 |
| --- | --- | --- |
| 一个模型 API | 模型设置和 Chat | 回答三条常见问题 |
| 已上线的 Dify 或 n8n | 现有流程接入 | 复用同一套知识库问答 |
| 多个群的重复操作 | Workflow 和平台适配 | 点名后返回固定格式的答复 |

## 从本地后台发出第一条回复

先准备 Git 和 Docker Compose。按照官方文档，把代码克隆到可写目录，从 `LangBot/docker` 启动。第一次会拉取容器镜像，桌面系统记得先启动 Docker Desktop。

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

1. 打开 `http://localhost:5300` 完成初始化。在模型页添加一个已有账号的服务，确认填的是该服务商对应的模型名和地址。
2. 建一个新的 Chat，写一条窄一点的规则，例如「只根据办公用品流程回答，缺少信息时指出要问哪个团队」。先在调试入口连续问两三次。
3. 增加一个网页机器人，把收到的消息路由到这个 Chat。准备加群时再为 Slack 或飞书配置对应适配器和凭据，并挑一个测试群先接。

网页端可选择 Web Page Bot，保存后复制 Embed Code 提供的脚本。也可以打开仓库的 `examples/web-page-bot/index.html`，填本机地址和机器人的 UUID，先在浏览器试问一句。

![LangBot Chat 的模型切换窗口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/langbot-model.png)

*图片来源：LangBot 官方功能文档的模型配置截图，2026-12-09。*

可以拿三条真实问法试一轮。「怎么申请显示器」「审批人休假怎么办」「能不能绕过流程」。用这三条分别练习常规说明、流程例外和越界请求。

网页入口答得顺，再加第二个平台。平台的应用配置、消息权限和回调方式仍各自独立。如果机器人能在私聊答、在群里装聋，第一站应是该平台的群聊触发条件和授权，模型暂时不用换。

## 一张画布也能接三种入口

工作流文档展示的画布支持平台事件、命令、定时和 Webhook 等起点。对于内部答疑，先用「收到消息」开头，传消息文本给模型，再把输出回到原会话。需要把人引向正式流程时，可以加一步判断，将指定主题交给固定回复。

![LangBot 带三个入口的工作流画布](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/langbot-workflow.png)

*图片来源：LangBot 官方工作流文档的多入口画布截图，2026-12-09。*

也可以把查询和通知放在同一张画布。例如在收到 `/signup` 时把群消息交给登记逻辑，而定时触发只生成截止提醒。两者复用相同数据时，谁写、谁只读，最好在画布上保留清楚的路径。

官方文档还展示了试跑后执行过的步骤变绿、回复出现在旁边的界面。这个视图在首次搭建时很省事。如果回复缺半截，沿着节点找输入值，往往能分辨是变量传丢了，还是平台最后一步的消息格式不对。

![LangBot 工作流试跑和回复窗口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/langbot-workflow-run.png)

*图片来源：LangBot 官方工作流文档的试跑截图，2026-12-09。*

## 第二个群比第一个群更能说明问题

多平台的差异会在实际消息里露出来。富文本、附件、流式输出各有支持范围。一个入口能逐字输出，另一个可能只适合发完整回复。先用短文本跑通，涉及截图和长回复时，再查对应平台的能力表。

另一个容易漏掉的是数据路径。把后台部署在自己电脑上，模型请求仍可能发往配置的云服务。想在本地处理输入，模型和相关插件也要一并考虑。第一次只拿非敏感材料试跑，排查时更容易限定问题范围。

LangBot 最有说服力的时刻，就是你把已经能回答的机器人接入第二个入口，只改平台配置，就能把相同的服务带进另一个群。

## 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python?since=daily)
- [LangBot 官方仓库](https://github.com/langbot-app/LangBot)
- [LangBot 官方 Docker 部署指南](https://langbot.app/docs/en/deploy/langbot/docker)
- [LangBot 官方功能与平台列表](https://langbot.app/docs/en/insight/features)
- [LangBot 官方工作流文档](https://langbot.app/docs/en/usage/workflows)
- [LangBot v4.12.1 发布说明](https://github.com/langbot-app/LangBot/releases/tag/v4.12.1)
- [LangBot 官方网页机器人说明](https://langbot.app/docs/en/usage/platforms/webpage/)
