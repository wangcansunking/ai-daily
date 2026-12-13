---
title: "VS Code 1.150：1个AI会话改2个仓库"
date: "2026-12-13"
weekday: "星期日"
slug: "vscode-1150-multi-root-agents-2026-12-13"
category: "ai-tools-practice"
description: "从多根会话到分仓查看差异，用一个接口迁移串起 VS Code 1.150 的本地工作流。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261213-vscode.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# VS Code 1.150：1个AI会话改2个仓库

后端把 total 改成 totalCents，前端还在读旧字段。让 AI 分别坐在两个仓库里写补丁，它可能给每边一套看似合理的解释，合在一起却连不上。

微软 12 月 9 日发布的 VS Code 1.150，让同一个 Agents 窗口会话可以带上多个本地 Git 仓库。用一次小型接口迁移，就能体会这项实验功能少掉了哪几次来回切换。

## 要点速览

- 一次性任务可以用 Add Context → Folder 加目录，常见组合可以保存成 .code-workspace。
- Agents 窗口的多根会话目前只适用于本机会话，远程主机、Dev Containers 和云会话暂未支持。
- Changes 能按仓库筛选，两个仓库仍有各自的分支、提交和发布节奏。
- 编辑器 Chat 还能附上调试上下文，字段类型不符时可以直接提供断点现场。

## 第一步，把前端和后端放进同一个本地会话

先选一对本地 Git 仓库，例如 shop-api 和 shop-web。临时任务打开 Agents 窗口后，直接在聊天里通过 **Add Context → Folder** 加第二个目录。官方说明，这个临时加目录的入口无需开启设置。

![VS Code Agents 创建可重复使用的多根工作区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/vscode-1150-multi-root-agents-2026-12-13-vs-workspace.png)

*图片来源：Microsoft VS Code 1.150 官方发布说明演示视频（Microsoft VS Code Agents 多根工作区演示），2026-12-09。*

如果经常一起维护，则看实验设置 **sessions.workspaces.enabled**，通过 **New → New Workspace** 保存组合，并指定默认目录。微软文档指出，AGENTS.md 和 .github/copilot-instructions.md 等自定义指令只从默认目录载入。

这会影响你怎么布置任务。比如后端约定用整数分，前端的格式化规则却放在另一份仓库指令中。把前端规则的文件路径和要求写进首条提示，让助手主动打开并阅读它，省去一轮靠猜测来回返工。

| 当下要做什么 | 从哪里进 | 用途 |
| --- | --- | --- |
| 临时补上另一个仓库 | Add Context → Folder | 现有会话加目录 |
| 复用固定前后端组合 | New → New Workspace | 保存默认目录和工作区 |
| 隔开手头工作 | New Worktree for All Folders | 为会话中的每个 Git 仓库创建工作树 |

## 第二步，给两边一份共同的接口约定

这个练习用的是示例接口。把迁移拆成两轮，第一轮收集定义与消费点，第二轮才让 Agent 改代码。这样你能在改动前锁定金额单位和兼容策略。

> 在 shop-api 找订单响应类型，在 shop-web 找所有 total 消费点。目标是新增整数分字段 totalCents，过渡期保留 total。先列出两边文件、转换规则和测试入口，等我确认再改。购物车 UI 优先读 totalCents，缺失时继续走旧逻辑，保留零金额的正确显示。

特别留意零值。假如前端把数字 0 当作假值直接回退，就会把合法的零金额送进旧逻辑。把「新字段为 0」和「新字段实际缺失」各写成一个示例，助手才有完整的行为边界。

如果团队想把后端、客户端和清理兼容字段分三次发，可以把顺序放进同一个任务描述。后端先加字段，客户端再兼容读取，最后才考虑删旧字段。有了两边完整上下文，助手也更容易发现旧报表或二次消费还没切换。

## 第三步，按仓库收补丁，卡住就带上断点

![Agents 的 Changes 按 Git 仓库筛选](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/vscode-1150-multi-root-agents-2026-12-13-vs-repos.png)

*图片来源：Microsoft VS Code 1.150 官方发布说明演示视频（Microsoft VS Code Agents 仓库筛选演示），2026-12-09。*

一轮改完后，先在 **Changes** 筛到后端仓库，查看新增字段与序列化测试，再切到前端仓库，看读取逻辑和金额显示。对两个仓库分别运行项目自己的测试和类型检查，各自提交，便于后续独立回滚。

![VS Code 1.150 多文件差异卡片](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/vscode-1150-multi-root-agents-2026-12-13-vs-diff.png)

*图片来源：Microsoft VS Code 1.150 官方发布说明（Microsoft VS Code 多文件差异卡片），2026-12-09。*

如果习惯在编辑器里放大差异，可通过 **Open in Editor** 交接工作区。1.150 的多文件 diff 同时改成每个文件一张卡片，切换文件时更容易把测试改动和业务改动对到同一处。

编辑器 Chat 支持附上运行中或暂停的调试会话快照，也支持远程工作区和远程 Agent Host。快照提供运行时上下文，调试器仍由你控制。

还在出错的话，在前端断点停住，到编辑器 Chat 里点 **Add Context → Debug Session**。也可以右键调用栈、Variables 或 Watch 中的相关项，选 **Add to Chat**，只带当前问题需要的那一部分。

![VS Code 官方演示使用调试会话上下文诊断问题](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/2026/12/13/vscode-1150-multi-root-agents-2026-12-13-vs-debug.png)

*图片来源：Microsoft VS Code 1.150 官方发布说明演示视频（Microsoft VS Code 调试会话演示），2026-12-09。*

可以先问一句「旧字段已经回退，为什么金额展示仍然偏大 100 倍？」让 Agent 结合暂停时的数值和类型找重复转换。业务测试用模拟订单，调试变量里有真实请求头或客户数据时，优先用同结构的本地样本复现。

如果切换默认目录，把新会话的仓库名和各自运行命令也放进提示。一次覆盖两个仓库的会话容易长起来，让每轮交付分开列出后端和前端各改了什么、各跑了哪条命令，下一轮就能直接从剩下的问题开始。

例如后端测试锁定响应值是 1234，前端测试则锁定它按原有币种格式显示为 12.34。两个断言围绕同一笔订单，各自落在所属的仓库里，团队以后升级 SDK 时也能用来保护这份约定。

这个工作流尤其适合接口、共享类型和 SDK 升级等跨仓库工作。如果只在一个仓库里修样式，直接在原编辑器聊天更省事。需要的仓库、规则和运行现场都明确后，再扩大会话范围。

让两个仓库共享同一份接口约定，再按各自的节奏提交和发布，一场小迁移就能省下许多来回复述。

## 来源

- [Microsoft VS Code 1.150 发布说明及演示](https://code.visualstudio.com/updates/v1_150)
- [VS Code Agents 窗口的多文件夹工作区指南](https://code.visualstudio.com/docs/agents/run/agents-window#_work-across-multiple-folders-and-workspaces)
- [VS Code Chat 调试上下文文档](https://code.visualstudio.com/docs/chat/copilot-chat-context#_add-debug-session-context)
