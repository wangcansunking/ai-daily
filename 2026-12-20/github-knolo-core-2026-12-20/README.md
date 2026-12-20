---
title: "knolo-core：JS 日榜第 1，共用知识文件"
date: "2026-12-20"
weekday: "星期日"
slug: "github-knolo-core-2026-12-20"
category: "github-trending"
description: "把退款政策打成一个可挂载的 V5 文件，交给另一台机器；查询还能留下回执。"
cover_style: "concept-3d"
batch: "noon"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261220-github-knolo-core.png"
---

# knolo-core：JS 日榜第 1，共用知识文件

客服 Agent 说七天内能退款，后台 Agent 却说只有三天。先别换模型：两边拿到的可能根本不是同一版退款政策。冲到 GitHub JavaScript 日榜第 1 的 knolo-core，给这类问题提供了一个朴素解法：把资料做成一个文件，交接时连版本一起交。

## 要点速览

- 北京时间 12 月 20 日早间，仓库有 437 星、269 个 fork，位列 GitHub 全站日榜第 4、JavaScript 日榜第 1。
- V5 Knowledge Image 把资料封装为可移交的知识文件；接收方拿到同一份文件后，可以在本地校验、挂载和查询。
- 只读 MCP 查询可返回命中、回执 ID 和状态根；回执文件留在执行查询的机器上。
- 上手步骤来自项目文档，未安装实测；通过校验不意味着资料或答案为真。

![仓库主页与 knolo-core 文件列表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/20261220-knolo-repository.png)

*图片来源：GitHub 仓库。*

## 今日多了 12 星，两张榜不是两拨人

`HiveForensics-AI/knolo-core` 的主语言是 JavaScript。北京时间 12 月 20 日 07:02 至 07:03，GitHub 全站日榜和 JavaScript 日榜都显示今日新增 12 星，是同一个读数，不能相加。

| 榜单 | 名次 | 榜单新增 |
| --- | --- | --- |
| 全站日榜 | 第 4 | 今日 +12 |
| JavaScript 日榜 | 第 1 | 今日 +12 |
| JavaScript 周榜 | 第 9 | 本周 +66 |
| 全站周榜 | 未取到 | 未取到 |

437 星的仓库能站上语言日榜首位，榜位却不是用户数。值得点开的是项目解决的那个小麻烦：助手读错版本时，光看回答，往往很难发现差错出在哪里。

## 和退款条款一起交出去的，还有版本

用共享目录也能让两台机器读政策。但如果上午覆盖了旧文档，下午有人来问为什么拒绝退款，一句「按共享目录里的政策办」就少了关键信息：当时读到的是哪个版本？

Knolo 的做法是把资料编成 V5 Knowledge Image，用文件摘要锁定要挂载的版本。同名文件不等于同一版；接收方要先取得镜像，再依据预期摘要校验。修订政策后，交接的是新版镜像及其摘要，不是在另一端等待同名文件悄悄变样。

![knolo-core README 架构图：知识文件、运行时、查询](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/20261220-knolo-architecture.png)

*图片来源：knolo-core 仓库 README，2026-12-14。*

三样东西别混在一起。镜像摘要用来固定文件；状态根指向相应的知识状态；回执 ID 则供你追到一次查询。接收方能自己挂载同一文件，并不意味着第一台机器上的查询回执也会自动出现在第二台机器上。

Knolo 的检索层不要求向量数据库。只想让另一台机器查同一批资料时，可以先交文件、把查询跑在接收端。至于团队怎样发新版、旧版留多久、谁可以拿到镜像，这些仍得自己定；复制一份镜像和搭一套同步服务是两回事。

![Knolo Hub 公共目录：V5 筛选和退款政策知识包](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/20/knolo-hub-v5.png)

*图片来源：Knolo Hub。*

项目另有公开的 Knolo Hub，可浏览 V5 内容。上图是目录页，不是本机挂载画面，更不代表本地 MCP 会替你从 Hub 下载；项目的安装指南明确要求先准备本地 V5 文件。

## 用一份退款政策走过两台机器

官方的双 Agent 指南从一份 Markdown 政策开始。以下按仓库文档整理，未安装实测。先挑一份允许传给另一端的资料，比如一页测试用的退款条款，不必一上来就装进整个知识库。

1. 在满足 Node.js 20 或以上的环境，按 README 用 `npm install -g @knolo/cli` 安装 CLI。在素材准备端运行 `knolo skill init refund-policy`，把退款政策放进 `refund-policy/knowledge/`。
2. 运行 `knolo skill check refund-policy`，再用 `knolo skill pack refund-policy --out dist/refund-policy.knolo-skill` 打包。把包里的 `knowledge.v5`、`manifest.json` 和 `policy.json` 一起交给第二台机器。
3. 把镜像绝对路径、清单里的摘要与状态根填进 `knolo-mcp.json`；`policyPath` 指向对应的策略文件，`auditDir` 指向可写目录。将 `agentId` 列入镜像挂载的 `agents`，并确认 `principal` 获策略允许。在 MCP 客户端登记启动命令 `npx -y @knolo/mcp@0.2.5 --config /absolute/knolo-mcp.json`，换成自己的配置路径。

MCP 通过标准输入输出通信，不监听端口。如果照着官方指南用英文样例，可以先查原文关键词 `annual enterprise refunds`，再对照命中的条款。留存查询回执时，要去执行查询的机器找。

如果想先看一个应用骨架，README 还给了 `npx create-knolo-app my-knowledge-app` 的模板入口；模板默认走 V4 兼容检索，别把模板里跑起来的搜索当成已经接通了上面的 V5 交接。

## npm、GitHub Release、主分支是三个入口

主分支 README 把当前产品线写作 6.2.0；早间快照里，npm 的 `@knolo/cli` latest 是 6.2.12，`@knolo/mcp` 是 0.2.5，两者均要求 Node.js 20 或以上。装 Node 工具时看 npm，别拿 GitHub 页面上的 Latest 当包版本。

按时间最近的 GitHub Release 是 11 月 18 日 21:59 发布的 `knolo-python-5.6.0`，仅发到 PyPI；GitHub 标为 Latest 的是 10 月 10 日 15:46 发布的 `v5.5.1`。12 月 20 日 03:53 的 `cda32d9` 是实验性 KAR 校验器加固提交，不是当天发版。以上均为北京时间。

## 回执能让你追到原文，不能替你读懂原文

项目的 README 说得很清楚：校验通过不意味着答案正确。两台机器挂上同一份过期政策，照样可能一起答错；即便命中的是有效条款，模型漏掉例外情况，回执也不会替它补全。

还要分清本地检索与模型请求。挂载和检索可以放在本地，`knolo ask` 却可以调用用户选的本地或云端模型。不要因为镜像在硬盘上，就假定整个工作流离线；也没必要拿这个工具去替换所有向量检索或 RAG。

仓库用的是 Apache-2.0，但导进镜像的客户文档、所用模型、第三方包和 Hub 上的素材各有自己的权利边界。开始试用时，最省事的是拿一份可以分享的样例，先把从移交到追到条款的链路走清楚。

Knolo 最适合回答一个具体的问题：两台机器谈论同一份政策时，用的到底是不是同一版？

## 来源

- [GitHub 仓库与固定版本 README](https://github.com/HiveForensics-AI/knolo-core/blob/cda32d907bec0c2aeff241d3acb77141915fbc38/README.md)
- [全站日榜](https://github.com/trending?since=daily) · [JavaScript 日榜](https://github.com/trending/javascript?since=daily) · [JavaScript 周榜](https://github.com/trending/javascript?since=weekly)
- [双 Agent 指南](https://github.com/HiveForensics-AI/knolo-core/blob/cda32d907bec0c2aeff241d3acb77141915fbc38/docs/guides/agents-sharing-knowledge.md) · [MCP 安装指南](https://github.com/HiveForensics-AI/knolo-core/blob/cda32d907bec0c2aeff241d3acb77141915fbc38/packages/mcp/llms-install.md) · [Knolo Hub V5 目录](https://hub.knolo.dev/explore?format=V5)
- [GitHub Releases](https://github.com/HiveForensics-AI/knolo-core/releases) · [npm CLI](https://registry.npmjs.org/@knolo%2Fcli/latest) · [npm MCP](https://registry.npmjs.org/@knolo%2Fmcp/0.2.5)
