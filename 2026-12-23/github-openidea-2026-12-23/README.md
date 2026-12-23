---
title: "OpenIDEA 破 1.6 万星，接入 Codex 写测试"
date: "2026-12-23"
weekday: "星期三"
slug: "github-openidea-2026-12-23"
category: "github-trending"
description: "这款 Rust 核心的开源 IDE 沿用 IDEA 操作习惯，能让外部编码助手在独立 Git 工作目录里写测试。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261223-openidea.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# OpenIDEA 破 1.6 万星，接入 Codex 写测试

双击 Shift，搜出报错的函数，打个断点，再让 Claude Code 补一条测试。这套操作可以在同一扇窗口里完成，哪怕你想把 AI 写的代码留在另一个目录里。

把这些功能装在一起的 OpenIDEA，今天同时登上了 GitHub Trending 的 TypeScript 日榜和周榜。

## 要点速览

- 北京时间 12 月 23 日早上 7 点 01 分，OpenIDEA 有 16,395 颗星，TypeScript 日榜第 11、周榜第 13。
- 这款开源桌面 IDE 用 Rust 写核心，沿用 IntelliJ IDEA 的快捷键和工具窗口布局。
- OpenIDEA 不自带模型或账号；Claude Code 和 Codex 需另行安装、登录。本文依据官方文档，未在本机安装、测试 AI 接入或复跑性能基准。

## Rust 核心，为什么上的是 TypeScript 榜？

打开 l0ng-ai/openidea 仓库，GitHub 给出的主语言是 TypeScript。点开 README，项目却把 Rust 核心放在了显眼的位置。

GitHub 给整个仓库标主语言，项目作者介绍的是 IDE 底层。日常写程序的人更关心自己的项目能用上哪些编辑和调试功能。

![OpenIDEA 仓库首页与文件列表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-openidea-github-repository.png)

*图片来源：l0ng-ai/openidea GitHub 仓库。*

项目按 Apache-2.0 协议开源。早上抓取榜单时，仓库已有 1,626 个 fork。两张榜上的增量各有自己的统计周期。

| GitHub Trending | 名次 | 新增星数 |
| --- | --- | --- |
| TypeScript 日榜 | 第 11 | 当日 227 |
| TypeScript 周榜 | 第 13 | 当周 1,487 |

这两个数字不能相加。同一时间的全站日榜、周榜和 Rust 日榜、周榜上，都没出现 OpenIDEA。

准备下载的人容易混淆下面几条更新记录。12 月 23 日早上 6 点 51 分，主分支刚有一笔提交，短编号是 3f096a7。

桌面版下载认准标有 Latest 的 v0.1.62，发布时间是北京时间 12 月 21 日 8 点 14 分。

再过 24 分钟发出的 mobile-v0.1.62 则是手机预发布版。

## 换编辑器，先试双击 Shift

想知道自己能不能顺手用下去，可以挑一个上周刚修过的 bug。你还记得出问题的函数名，知道在哪一行停下来，也知道修好后变量应该是多少。

以下步骤依据官方指南整理，未在本机安装、测试 AI 接入或复跑性能基准。先从官网选对应的安装包。

- macOS 可以下载 DMG，或运行 `brew install --cask l0ng-ai/tap/openidea`。
- Windows 提供安装程序、MSI 和 ZIP，需要 WebView2。
- Linux 有 DEB、RPM 和 AppImage，留意 glibc 2.35 以上版本和 WebKitGTK 4.1 的要求。

在欢迎页选 Open，打开项目目录。对刚从网上下载的陌生仓库，可以先选受限模式浏览和搜索。构建脚本能执行代码，别顺手把整个下载目录都设为可信。

![双击 Shift 弹出的全局搜索窗口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-openidea-readme-search.png)

*图片来源：l0ng-ai/openidea 仓库 README。*

回到自己维护的可信项目，等状态栏里的索引任务完成，再双击 Shift。先搜文件名，然后换成函数名。前者找到文件，后者能帮你判断符号索引有没有覆盖这段代码。

README 称代码分析覆盖 60 多种语言。对一个具体项目，能跳到函数定义、能找到跨文件调用、能启动调试，分别需要对应的语言和工具支持。

试着在出错的分支上打断点，用熟悉的输入跑一次。比如购物车里同一件商品加了两次，数量却一直是 1。先在调试面板里弄清楚，第二次点击有没有把旧数量传进来。

![断点暂停时的变量面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-openidea-readme-debugger.png)

*图片来源：l0ng-ai/openidea 仓库 README。*

如果旧值已经丢了，让 AI 盯着最后那行加法改，可能白忙一场。把断点前后观察到的值带给它，任务就能缩到读取购物车的那条路径上。

## 让 Codex 写测试，自己的代码留在原地

OpenIDEA 把一次 Agent 会话当作一项任务。它提供聊天窗口、权限请求和差异视图，也有内置 MCP 服务。模型和账号要由你接入的工具提供。

在可信项目里打开 Agents 工具窗口。已经用惯 Codex 的人，可以先在项目所在的机器上用 `codex login` 登录。

Claude Code 用户也要先装好对应的命令行工具并完成登录。

新建任务时，先选好让 AI 在哪里改代码。假设你刚改了一半结算页面，又想请 AI 把购物车的 bug 写成一条能复现的测试。

- 选 Local checkout，Agent 直接动当前目录。它能读到你先前保存的修改。任务里的 Show changes 只列出 Agent 工作期间有变化的文件。
- 选独立 Git worktree，指定起始分支，OpenIDEA 会在项目旁边建工作目录。仓库至少得有一次提交。

第二种办法正适合把两件事分开。代价是当前目录里还没提交的修复不会自动跟过去。如果复现问题恰好需要那几行新代码，就得重新考虑从哪里开始。

不妨把第一条消息限定在写测试上。

“同一商品连续加入两次，购物车数量仍为 1。请沿用现有测试框架，补一个期望数量为 2 的用例。只改测试文件，跑完告诉我实际值。”

![官方演示中的 Git 并排差异视图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261223-openidea-readme-diff.png)

*图片来源：l0ng-ai/openidea 仓库 README。*

打开任务差异，留心它有没有顺手改掉业务逻辑。还可以从任务里选 Open in Terminal，在对应目录重跑那条测试，免得在原目录找半天也找不到新文件。

确认用例确实能复现问题，再把需要的提交拣回开发分支。独立目录方便分开改动，不能充当安全沙箱，命令要访问哪些文件和服务，仍得由你决定。

## 哪些人值得搬过来？

如果你习惯一边开着 IDEA，一边在几个终端里来回找 AI 刚改的文件，OpenIDEA 最吸引人的地方就是点开任务便能顺着差异回到代码。

重度依赖特定框架插件的团队，最好先拿真实项目试一轮。

OpenIDEA 是独立项目，WebAssembly 插件 API 仍在预览阶段，原有 IDEA 插件能否继续用，不能凭相似的界面判断。

决定要不要换主力 IDE，拿那条熟悉的 bug 从断点走到测试提交，最容易找到答案。

## 来源

- [OpenIDEA 项目仓库](https://github.com/l0ng-ai/openidea)
- [TypeScript 日榜（动态）](https://github.com/trending/typescript?since=daily)
- [TypeScript 周榜（动态）](https://github.com/trending/typescript?since=weekly)
- [对应源码](https://github.com/l0ng-ai/openidea/tree/3f096a7)
- [桌面版发布记录](https://github.com/l0ng-ai/openidea/releases/tag/v0.1.62)
- [手机预发布版](https://github.com/l0ng-ai/openidea/releases/tag/mobile-v0.1.62)
- [安装文档](https://openidea.sh/en/guide/install)
- [快速上手](https://openidea.sh/en/guide/quickstart)
- [项目简介](https://openidea.sh/en/introduction)
- [Agents 使用指南](https://openidea.sh/en/guide/agents)
