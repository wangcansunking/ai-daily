---
title: "i-have-adhd 日增 337 星，10 条规则让代码助手先说下一步"
date: "2026-12-08"
weekday: "星期二"
slug: "github-i-have-adhd"
category: "github-trending"
description: "用两轮小任务试出代码助手把动作、文件路径和进度前置后的区别。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/adhd.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# i-have-adhd 日增 337 星，10 条规则让代码助手先说下一步

你问编码助手「接下来改哪儿」，它先给你两屏背景，真正能执行的一行藏在最后。i-have-adhd 把顺序倒过来：第一句先给动作，后面才是步骤和进度。12 月 8 日，项目登上 GitHub Python 日榜第 5，趋势页显示 65,299 星、今日新增 337 星。

## 要点速览

- 10 条输出规则，把命令、路径或结论往前放，多步操作按顺序编号。
- 一组列表最多 5 项；内容多时可以分组，把相关信息都留下。
- Claude Code 可装插件并在会话里主动启用，适合中断后要迅速接回来的工作。
- 同一个任务试两轮，记下第一次读到可执行动作时所在的位置。

![Python 日榜中 i-have-adhd 条目](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/adhd/github-i-have-adhd-trend.png)

*图片来源：GitHub Trending Python 日榜截图，2026-12-08。*

## 把「能做什么」提到第一行

想象你正在切三个窗口：终端里跑着测试，编辑器里有刚才改到一半的文件，同事又来问回归的结果。回来点开聊天时，你最缺的是一句能接上动作的话，比如「先打开 docs/setup.md，补上本地启动命令」。

项目把这种需求写成十条明确规则。它要求开头给动作，多步任务用编号，结尾只留一件可以立刻做的小事。它还要求跨轮复述进度、给出具体耗时估计，做完时说清哪些东西现在可以用。

这些动作针对的是编码助手的表达格式。相同的模型和代码上下文仍然决定它能找到什么。把动作提到开头之后，一条错误的建议会更快抵达你手里，所以路径、命令和状态仍然要对应实际工作。

![i-have-adhd 仓库与各客户端插件目录](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/adhd/github-i-have-adhd-repo.png)

*图片来源：GitHub 项目仓库界面截图，2026-12-08。*

## 每一步给读者一个落脚点

仓库 README 给了一对回答示例。旧回答绕过多个背景因素才提到应该动的函数；新回答第一行就落到文件位置，后面依次写打开文件、替换代码和运行测试。这个演示的重点是顺序，把例子里的函数名换成你自己仓库的文件，格式仍然成立。

![项目 README 的回答前后示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/adhd/github-i-have-adhd-example.png)

*图片来源：i-have-adhd README 前后示例截图，2026-12-08。*

| 原来要花时间做的事 | 开启后回答的写法 | 更顺手的场景 |
| --- | --- | --- |
| 从长段落里捞出命令 | 第一行放动作和位置 | 终端报错后的下一步 |
| 在聊天记录里找上一轮 | 当前回复重复关键进度 | 被打断后回到原任务 |
| 读完还得想先做哪件 | 末尾只留一个小动作 | 手边同时有多件事 |

「只留一个」尤其适合交接。与其同屏丢给你安装依赖、查日志、调整配置三个方向，先说明哪个步骤能最快缩小问题，完成后再继续。反过来，如果你问的是两套设计的取舍，复杂度本来就来自比较，主动请它展开会更省沟通。

## 用一个小任务试两轮

1. 选一个能很快恢复的编辑任务。比如对着公开示例仓库的 README，让助手只读两段安装说明，指出新读者最先卡住的地方。
2. 在普通会话里先跑一遍，记下建议的文件位置、要补的命令以及是否给了动手顺序。保留同一段输入给下一轮。
3. 在 Claude Code 中按项目说明运行下面两条插件命令。按客户端提示完成加载，在一个新会话里输入 `/i-have-adhd`，再给出相同任务。

    claude plugin marketplace add ayghri/i-have-adhd
    claude plugin install i-have-adhd@i-have-adhd

4. 再补一句「安装步骤更新了，接下来我先做什么」，看助手有没有沿着上一步继续。想恢复平常语气时，在该会话里说 `stop adhd mode`。

项目给多种编码助手分别写了安装说明。用 Codex 或 Cursor 时，从自己客户端对应的章节走，插件市场命令只用于 Claude Code。首次装第三方技能前，可以打开它的安装说明与技能文件，先读清启用后会改变哪些回复行为。

想让对比更接近真实工作，可以把示例换成一条失败的只读命令：给助手终端输出和 README 位置，让它先指出出错的一行，再把重试动作列出来。实际时间看你是否需要翻回上文，结果看列出的命令与项目文档是否吻合。

## 短回答也需要留下证据

「报错原因」和「动手动作」可以同屏。比如先给「打开 `package.json`，确认脚本名叫 dev 还是 start」，接着贴出所依据的一行，再说应该跑哪条命令。项目还允许在用户要求详细解释时展开，也允许在任务需要完整选项时保留全部相关项。

遇到多文件改动，我会把回话固定成三块：改了哪些文件、运行过哪些命令、下一步是哪一件。要求它区分已经执行和可以尝试，把输出留在手上。「预计 10 分钟」最多是估计，测试结果仍然以你所在分支和机器的输出为准。

团队也可以只借走这套表达习惯，在单个会话里给助手一条短指令：先给我能动手的第一步，附路径或命令，再交代背景。这样改到一半被电话打断，回来看消息时，视线能很快落到文件和下一步。

这个提示也可以临时加在一个查文档的会话里。比如让它只回答当前版本在哪里声明支持的运行时，再给一个可点开的出处。问题越窄，第一行越容易写成可以马上执行的动作。

i-have-adhd 最直接的价值，是把编码助手的回答变成一眼就能接上的工作进度。

## 来源

- [GitHub Trending · Python 日榜](https://github.com/trending/python)
- [i-have-adhd 仓库与前后对照](https://github.com/ayghri/i-have-adhd)
- [各客户端安装说明](https://github.com/ayghri/i-have-adhd/blob/main/INSTALL.md)
- [完整技能规则与例外](https://github.com/ayghri/i-have-adhd/blob/main/skills/i-have-adhd/SKILL.md)
