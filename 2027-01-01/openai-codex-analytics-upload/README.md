---
title: "OpenAI 承认：Codex 关闭分析后仍上传代码改动"
date: "2027-01-01"
weekday: "星期五"
slug: "openai-codex-analytics-upload"
category: "big-tech-models"
description: "一个开关没挡住两条数据路径。OpenAI 承认误传与存储，并说正在删除。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20270101-openai-codex-analytics-upload.png"
batch: "morning"
cover_style: "conceptual-3d"
---

# OpenAI 承认：Codex 关闭分析后仍上传代码改动

OpenAI 承认，Codex 桌面端在关闭分析后，仍可能把本地代码改动传给服务器。上传发生在一轮交互结束后：同一个应用里，涉事上传路径没有像其他分析代码一样检查这个开关。

## 要点速览

- OpenAI 说，缺陷于 2026 年 6 月引入，处理 Git 改动的代码漏过了关闭分析的检查。
- 公司称训练退出设置仍在服务器执行；误传的数据曾存储，但未处理。
- 涉事功能已停用，公司说正在删历史数据。

## Codex 的代码改动为何绕过分析开关

12 月 31 日，Mooth 发布调查：关闭训练和分析后，测试仍观察到 ChatGPT 桌面应用里的 Codex 发出了本地 Git 改动。

Mooth 用的是合成文件，只能看到测试数据发出并获服务器接受，看不到服务器之后如何处理。OpenAI 另行确认服务器收到了这类数据。

![Mooth 原始调查的页面标题](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-codex-mooth.png)

*图片来源：Mooth，2026-12-31。*

消息上了 Hacker News，早班选题时已逾千分。用 Git 写代码的人常把尚未提交的改动留在电脑上，等弄明白了才推到远端。主动关了分析，自然不会预期改动还会沿另一条分析路径离开电脑。

![Hacker News 关于 Codex 误传的讨论标题和互动快照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-codex-hn.png)

*图片来源：Hacker News，2026-12-31。*

北京时间 1 月 1 日 02:33，OpenAI 产品负责人蒂博·索蒂奥确认，缺陷于 2026 年 6 月引入。处理一轮交互后 Git 改动的代码走了另一条路径，漏掉了其他分析代码会做的检查。即使关了分析，改动仍发到了服务器。

Git 改动通常让人想到一页修订记录：哪几行新增、哪几行删去。但这次测试还涉及未纳入 Git 跟踪的文件内容，并不只限于修订行，也不等于打包上传整个代码库。有时一行尚未提交的内部地址、定价规则或客户字段，就比一百行公开代码更敏感。

## OpenAI 确认误传，关训练为何没拦住上传

分析开关控制为产品分析收集数据，不是所有网络传输的总开关；模型完成任务所需的通信另算。训练开关管的是服务商会不会拿已有数据训练模型，不负责拦住上传。

| 你关心的事 | 这件事里发生了什么 |
| --- | --- |
| 修复前，关闭分析后还会发吗？ | 涉事路径仍会发送。OpenAI 承认这条路径漏做了检查。 |
| 关闭训练后还会用于训练吗？ | 公司称服务器执行训练退出设置，确认这次也遵守了。 |
| 到了服务器就等于被用了吗？ | 不等于。公司说这类数据曾存储，但没有处理。 |
| 公司怎么处理历史数据？ | 公司说正在删除，预计发帖当天完成。 |

![蒂博·索蒂奥谈 Codex 服务器侧训练设置的公开原帖节选](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-codex-response.png)

*图片来源：X @thsottiaux，2027-01-01。*

02:48，索蒂奥补了一条回应，把「未使用」说得更清楚：数据曾经存储，但没有处理。他说 OpenAI 正在删除误传数据，预计发帖当天完成；删除后不再保留数据本身及其相关信息，公司也不会提供一份逐用户的采集明细。

官方称已经关闭涉事功能，并调整了后端，由服务器丢弃这类事件。这两项措施都不会自动清除之前存过的数据。

公司还说计划重做设置的处理方式，公布分析开启时原本打算收集什么。对使用者而言，这份清单如果公布，至少能用来分辨哪些数据是代理工作离不开的，哪些是为了做产品分析额外收的。

## Codex 能读工作区，哪些数据该出电脑

聊天框的基本输入，是你发出去的那句话。桌面编程代理还可能读取项目目录、理解改动、运行命令，再把结果交给你审阅。你明明只想问一句「测试过了吗」，工具背后却不止在处理这一句话。

![Codex 工作台的任务进度和文件变更面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20270101-codex-workbench.png)

*图片来源：OpenAI Codex 官网。*

拿修复一个失败的测试来说，Codex 桌面端能在同一个工作台显示任务进度、文件变更和审阅入口。习惯在图形界面里跟进任务、检查改动的人，可以先看任务跑到哪一步，再打开审阅入口，确认它改的是业务代码还是测试本身，不用在几个窗口之间来回切换。

做同一个修测试的任务，Claude Code 主要走终端工作流，适合本来就在命令行跑测试、看改动的人。它的数据使用文档把遥测、反馈和模型使用分开说明，也注明了服务商和部署方式不同时的差异。这是工作方式和文档的比较，不是隐私实测。

对于编程代理，改文件的权限、模型要用的上下文、产品额外收的诊断数据，本来就各有用途。你同意它改某个文件，是为了把任务做完；这项授权不应自动扩大成允许用同一份差异做产品分析。越习惯把复杂任务一口气交给代理，这种区别越重要。

## 现在用 Codex，哪些项目先别交给它

如果只是想试这种工具，从公开仓库或去掉敏感信息的副本开始，先试定位测试失败或修改一个小函数。只让助手处理这项任务需要的工作区，不要顺手把凭据和客户样本也放进去。这样做的收益不取决于你选哪一家工具。

如果你在公司的私有仓库里使用过相关桌面应用，不妨把两件事分开：今后哪些项目能用这款工具，由团队按源码能否发给外部服务来定；过去是否要处理潜在暴露，则看实际使用范围和项目里有什么，不要因为看到新闻就认定所有凭据都已经泄露。

也别把「本地运行」听成「全程离线」。桌面程序可以在本机修改文件，同时连到远程模型。若工作内容根本不允许出网，需要的是能在受控环境内完成推理的工作方式，不是只在云端助手里关掉训练。

写代码的人最需要的一句承诺很具体：你关掉某类收集之后，工具就不该换一条路把那份数据发出去。

涉及多少用户、实际误传的数据中是否有敏感内容，仍未核实。历史数据是否已删完，也没有独立确认。

## 来源

- [Mooth 原始调查](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) · [Hacker News 讨论](https://news.ycombinator.com/item?id=51133672)
- [蒂博·索蒂奥首次回应](https://x.com/thsottiaux/status/2138705110570336332) · [关于存储和删除的后续回应](https://x.com/thsottiaux/status/2138708920264990785)
- [Unite.AI 跟进](https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/) · [OpenAI Codex 产品页](https://openai.com/codex/) · [Claude Code 数据使用说明](https://docs.anthropic.com/en/docs/claude-code/data-usage)
