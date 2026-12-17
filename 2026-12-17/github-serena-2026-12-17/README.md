---
title: "Serena 3.2 万星，让 AI 按符号改代码"
date: "2026-12-17"
weekday: "星期四"
slug: "github-serena-2026-12-17"
category: "github-trending"
description: "从订单取消切入，演示如何让编码助手按符号查定义和跨文件引用。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261217-serena.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Serena 3.2 万星，让 AI 按符号改代码

订单能取消，订阅能取消，连定时任务也有个叫 cancel 的方法。让 AI 把订单的 cancel 改成 cancelOrder，你可能担心它顺手把另外两处也改了。

开源项目 Serena 给编码助手接上了编辑器里那套“跳到定义”和“查找引用”的本事。动手之前，你可以先问它一句，哪些调用真的指向订单类？

## 要点速览

- 截至北京时间 12-17 07:00，32,302 星、2,236 fork。Serena 可接入 Claude Code、Codex 和 Cursor。
- 默认语言服务器后端支持查符号、找引用和重命名。移动符号、查类型层级和交互式调试要用付费的 JetBrains 插件后端。
- 下文命令来自官方文档，未在本机试跑。项目方对编辑出错率和模型用量的评价属于自评，缺少独立跑分佐证。

![Serena 仓库的源码目录与项目简介](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-serena-repo.png)

*图片来源：oraios/serena GitHub 仓库。*

## 搜到同一个词，可能是三件事

拿一个虚构的订单系统举例。结算页有个“取消订单”按钮，售后后台也能代客取消。它们走不同的入口，最后都调用订单服务的 cancel 方法。

同一套代码里，支付模块还要取消订阅。另有一份英文翻译文件，用 cancel 表示弹窗底部的“取消”。搜索框里敲进这六个字母，这些结果都会冒出来。

人读代码时，会顺着变量的类型往上翻，看看眼前的 service 到底指哪一个类。换个文件，变量名可能变了，指向的方法倒是同一个。

Serena 把这层关系交给编码助手。程序里的类、函数、方法都有各自的定义，开发工具把这些有名字的对象叫作符号。指定其中一个，就能请工具列出它能识别的引用。

假设售后代码把订单服务起了个别名，光搜完整的“订单服务.cancel”就可能漏掉它。语言服务器若能解析这个别名，查引用仍能把这处调用带回来。

反过来，翻译文件里的 cancel 和订单方法拼写完全一样，却没有调用关系。想改按钮文案，全文搜索反而更顺手。

## 把编辑器里的右键菜单交给助手

按项目的架构图，用户和编码助手对话，助手通过模型上下文协议（MCP）调用 Serena，再由后端解析代码。选哪套后端，直接影响助手能接手哪些活。

![编码助手通过 Serena 调用语言服务器或 JetBrains 插件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-serena-map.png)

*图片来源：oraios/serena 仓库 README，2026-04-05。*

默认方案使用语言服务器协议（LSP）。平时在编辑器里点一个方法跳到它的定义，背后就可能有语言服务器在工作。Serena 把类似操作做成模型能调用的工具。

|想做的改动|默认语言服务器|JetBrains 插件|
|---|---|---|
|找定义、列引用|支持|支持|
|重命名|限符号|也能改文件和目录名|
|移动符号、查询类型层级|不支持|支持|
|交互式调试|不支持|支持|

还有一类任务连改名都用不着。比如只想给取消订单加一道状态判断，可以先让助手列出文件大纲，读目标方法的实现，再替换这个方法的函数体。

若退款逻辑藏在上层调用者里，只读这个方法，助手就不知道谁在处理退款。此时先查引用，能帮你决定还得打开哪些文件。

项目方认为按符号编辑更省模型用量，也较少出错。这是团队自己的评价，不能当成独立跑分，更不能据此推算一个仓库每月能省多少钱。

## 接入 Claude Code 或 Codex，先做一次只读查询

以下是官方文档给出的命令，未在本机试跑。准备好 uv 后，打开终端，按自己用的客户端选择最后一步。

1. 安装工具，运行 `uv tool install -p 3.13 serena-agent`。
2. 运行 `serena init` 完成初始化。沿用默认设置即可使用语言服务器后端。
3. 用 Claude Code 就运行 `serena setup claude-code`，用 Codex 则运行 `serena setup codex`。

![Serena 官方客户端连接指南与启动参数](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261217-serena-client.png)

*图片来源：Serena 客户端文档。*

在客户端里用 `/mcp` 查看连接状态。用 Cursor 的话，可在 MCP 配置里添加本地服务，启动命令为 `serena start-mcp-server --context ide`。

接下来打开练习仓库，确认 Serena 激活的项目就是当前目录。第一次可以挑一个自己熟悉、调用点不多的方法，把下面这段发给助手。

“只读代码。找到订单服务里的 cancel，给出所属类和定义路径。列出引用它的文件，分开写业务调用和测试。遇到同名方法，解释为什么排除它。”

先挑一个你知道答案的入口，比如售后后台。假如清单只列出结算页，追问助手从售后按钮一路往下找，指出在哪一步跟丢了调用。

可能是售后走了另一套接口，也可能是语言服务器没解析出类型。前者要重新划定改名范围，后者得先补齐项目依赖。

确认范围后再开一个分支，让助手只重命名订单方法，保留原来的参数和返回值。读一遍改动，分别跑订单取消和订阅取消的测试。

还有一处值得再搜一遍旧名字。假如配置文件里存的是字符串，程序运行时才按名字挑选方法，静态引用列表未必能找到它。这里就轮到全文搜索补漏了。

## 哪些项目值得装付费插件

官方列出语言服务器后端支持超过 40 种编程语言。具体到某门语言，有的要另装工具链，查找实现、跳到外部声明等能力也会因语言服务器而异。

大型仓库首次查询要等索引，可以先在项目目录运行 `serena project index`。JetBrains 后端使用 IDE 自己的索引。

如果日常工作主要是读陌生模块、找调用方和改名，默认后端已覆盖这些操作。经常跨文件移动符号，或想让助手停在断点上查变量，再考虑有试用期的付费插件。

Rider 和 CLion 不在支持范围内。

团队准备把它打包分发时还得留意许可证。Serena 应用采用 GPL-3.0-or-later，SolidLSP 部分采用 MIT，组合分发整体遵循 GPL-3.0-or-later。

下次再碰到满屏的 cancel，先让助手说清楚售后按钮调的是哪一个，再把改名交给它。

## 来源

- [Serena 源码与功能对照表](https://github.com/oraios/serena)
- [Serena 客户端配置](https://oraios.github.io/serena/02-usage/030_clients.html)
- [项目激活与索引](https://oraios.github.io/serena/02-usage/040_workflow.html)
- [语言支持](https://oraios.github.io/serena/01-about/020_programming-languages.html)
- [分组件许可证](https://github.com/oraios/serena/blob/main/LICENSE)
