---
title: "nvm 冲上 Shell 日榜第 3，Node 22/24 随项目切"
date: "2026-12-01"
weekday: "星期二"
slug: "nvm-node-22-24"
category: "github-trending"
description: "用 .nvmrc 和 nvm exec 在同一台机器上维护使用两套 Node.js 版本的项目。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/nvm-cover.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# nvm 冲上 Shell 日榜第 3，Node 22/24 随项目切

两个前端仓库，一个停在 Node.js 22，另一个已经切到 24。你在新项目里升级了全局 Node，转身回旧项目，安装脚本就开始报错。12 月 1 日午班抓取时，nvm 位列 GitHub Trending Shell 日榜第 3，累计 96,308 星，榜单显示今日新增 32 星。这把老工具靠一份小文件就能让两个项目各用各的版本。

## 要点速览

- nvm 把多个 Node.js 版本分别装进用户目录，切换时改变当前 shell 的命令搜索路径。
- 版本写进仓库里的 `.nvmrc` 后，首次用 `nvm install` 安装，之后进项目敲 `nvm use` 就能跟上。
- `nvm exec` 可以临时用另一套已安装的 Node 跑一条命令，执行完回到原来的版本。
- 本次在 Linux 分别装了 Node.js 22 和 24，用同一套 nvm 在两个演示目录中跑通切换。

![nvm 在旧项目目录切换 Node.js 22 的实跑终端](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/nvm-legacy.png)

*图片来源：nvm 官方仓库脚本，编辑部 Linux 终端实跑，2026-12-01。*

## 一条 PATH，让两套 Node 各跑各的

在终端输入 `node`，shell 会沿着 PATH 找可执行文件。nvm 切版本，就是把对应版本的 Node 路径放到当前 shell 能优先找到的位置。它主要以 shell 函数的形式载入，因此安装完应当用 `command -v nvm` 确认是否加载。

这个做法的好处是隔离。一个窗口正在用 22 跑旧项目的开发服务器，另一个窗口可以用 24 启动新项目，两边互不抢版本。切换也只影响当前 shell 和它接下来启动的子进程，已经在跑的开发服务器会继续用启动时的 Node。

这也解释了它为什么适合接手历史仓库。项目失败时，你可以沿着 CI 的版本先复现原来的环境，再用另一个版本跑相同的命令比较。团队保留一段迁移窗口，就能在同一台开发机上继续维护老分支，同时完成新版本的升级。

## 两个目录，把版本约定写进 Git

先按官方 README 在 macOS、Linux 或 Windows 的 WSL 中安装 nvm，再重新打开 shell。进入旧项目，用 `printf '%s\n' 22.23.5 > .nvmrc` 写入本次演示固定的补丁版本；如果仓库已经有这个文件，应先沿用原有约定。然后运行 `nvm install`，再用 `node --version` 看当前终端版本。

另一个目录可以用 `printf '%s\n' 24 > .nvmrc` 指定主版本。运行 `nvm install` 后，下次回到该目录用 `nvm use` 即可。示例故意对两个仓库用了不同的约束。前者固定到同一补丁，后者给 24 系列的补丁更新留空间。

![nvm 在新项目目录切换 Node.js 24 的实跑终端](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/nvm-modern.png)

*图片来源：nvm 官方仓库脚本，编辑部 Linux 终端实跑，2026-12-01。*

| 写法 | 实际效果 | 适合 |
| --- | --- | --- |
| `22.23.5` | 指向确切补丁版本 | 复现环境，与 CI 精确对齐 |
| `24` | 匹配 24 系列，切换时从本地已装版本解析 | 接受同一主版本内更新 |
| `lts/*` | 跟随 nvm 的最新 LTS 别名 | 需要随 LTS 流动的实验目录 |

把 `.nvmrc` 和升级说明随代码提交。改 CI 时也让流水线读取同一文件，或至少用同一版本值。这样看到“我电脑上能跑”，第一步就可以比对 Node，余下再查依赖锁文件和构建参数。锁文件约束项目依赖，`.nvmrc` 约束解释这些依赖的 Node 环境，两者一起留更省事。

## 想试一下 22，当前终端不用切回去

假设你已经在新项目里运行 `nvm use`，终端显示 24。要确认一个脚本还兼容旧版，可以先敲 `nvm exec 22 node --version` 看临时运行的版本，再把末尾改为仓库已有的测试命令，例如 `nvm exec 22 npm test`。命令跑完，直接输入 `node --version`，当前 shell 仍会显示 24。

![nvm exec 临时运行另一版本后的终端对照](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/nvm-exec.png)

*图片来源：nvm 官方仓库脚本，编辑部 Linux 终端实跑，2026-12-01。*

有另一种更隐蔽的情况。你在项目里看到 24，编辑器的测试面板却还在用系统 Node。终端、图形界面和 CI 的启动方式经常不同。先分别运行 `command -v node`，哪个进程读到系统路径，就回到那个启动入口补上环境设置。CI 的非交互式 shell 通常要显式加载 nvm，或用 CI 平台自己的 Node 设置步骤。

还有两处容易让迁移翻车。切换后，全局 npm 工具可能需要在新版本下重新安装。团队频繁用到的工具适合写进项目依赖，再让 npm 脚本调用。旧版本留下的 `node_modules` 如果带了原生扩展，也应按新版本重新安装依赖，以免把编译产物混着用。

团队还可以把 `node --version` 写进故障反馈模板。报错截图常常只有包管理器最后一行，有了运行版本，同事就能直接切到相同环境复现。若只有某个补丁版触发问题，也可以单独开一个演示目录限制变量。

最后，`.nvmrc` 自己不会监听目录切换。喜欢自动切换，可以参考官方 README 中对应 shell 的目录钩子；只想把流程看得明白，进项目后运行一次 `nvm use` 就够了。若它提示该版本未安装，再运行 `nvm install`。

把 Node 版本留在仓库里，旧项目和新项目就能分开升级，需要精确复现时，队友和 CI 还能对齐到同一个补丁版本。

## 来源

- [GitHub Trending Shell 日榜](https://github.com/trending/shell?since=daily)
- [nvm 官方安装、版本文件与运行说明](https://github.com/nvm-sh/nvm)
- [Node.js 官方发行列表](https://nodejs.org/en/download/releases/)
