---
title: "Rust 日榜第 1，Monty 隔离 AI 代码"
date: "2026-12-26"
weekday: "星期六"
slug: "github-monty-2026-12-26"
category: "github-trending"
description: "1 万星的 Monty 用 Rust 运行受限的 Python，让宿主决定给模型生成的代码哪些数据和工具。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261226-noon-monty.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Rust 日榜第 1，Monty 隔离 AI 代码

让 AI 写一段 Python 算订单折扣，为什么要让这段代码有机会翻你的磁盘？`pydantic/monty` 把两件事分开：模型写计算逻辑，应用决定它能接触哪些数据和工具。

12 月 26 日早盘，这个用 Rust 写的解释器冲到 GitHub Rust 日榜第 1。

## 要点速览

- 北京时间 06:55 左右，Monty 累计 **10,193 星、602 个 fork**，全站日榜第 10、Rust 日榜第 1，两个榜上的当日新增都是 **281 星**。
- 它运行的是 Python 子集，默认不开放宿主文件、环境变量和网络；宿主接入函数或挂载后，能做的事会变多。它不是操作系统沙箱，也不能照搬依赖第三方包的项目。
- `39a02a1` 只是主分支修复；`v1.8.0-beta.4` 是预发布，GitHub 标注的最新正式版仍是 `v1.7.0`。
- 编辑部未安装实测。项目 README 称，从已运行的池里取用一个新的开源 Monty 沙箱低于 1 毫秒；这不是冷启动或代码执行的成绩，也不是独立安全背书。

## 万星仓库上榜，热度和版本要分开看

Python 往往是模型写计算逻辑时顺手的选择；难的是接住它写出来的程序。求和、筛选、调用一次查价函数，比装上一整套运行环境简单得多。Monty 盯的就是这类短任务。

![Monty 仓库页面，含 main 分支、项目文件列表和发布入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-monty-repository.png)

*图片来源：pydantic/monty 仓库，2026-12-25。*

| GitHub 榜单 | 排名 | 榜单新增 |
| --- | ---: | ---: |
| 全站日榜 | 第 10 | +281 |
| Rust 日榜 | 第 1 | +281 |
| Rust 周榜 | 第 6 | +666 |

日榜两处是同一个数字，不能算成 562 星，更不能和周增相加。全站周榜该页没有 Monty，不能由此说全站周增是零。累计星标也不是用户数或下载量。榜单说明这个项目受到关注，解释不了每个人为什么点星。

## 代码可以查糖分，不必给它整个浏览器

项目的 README 用了个直观的例子：要算一块巧克力的热量理论上能给一盏灯泡供电多久，宿主先把灯泡功率交给代码，再提供一个 `nutrition` 函数，返回模拟营养数据。

函数在宿主那边运行。Monty 拿到函数交回的数据，再把后续计算做完。代码没因此获得联网权限，也没获得浏览宿主目录的入口。这个例子演示的是怎么分工，不是实时查询营养数据库。

![隔离机制示意：输入交给 Monty，宿主函数有单独的调用通道](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-monty-diagram.png)

*图片：Codex 生成的示意图。*

换成你的商品助手，可以只交给它一组商品编号，再提供一个按编号读取公开价格的函数。返回价格就够了，不必顺道交给它通用网址抓取能力，更不必把内部接口的访问凭证放进输入。

反过来，如果宿主把一个能读任意文件的函数交进去，那扇门就是应用自己开的。挂载目录也一样：默认不开放与主动授权是两回事。部署时仍要限制应用给出的能力，并按任务设置资源上限。

## 容器能装完整 Python，Monty 故意不给

容器适合带着完整 Python 生态一起跑：比如脚本依赖 pandas、系统命令和一批文件。Monty 省掉了这套通用运行环境，也就没有常规 `site-packages`，不支持第三方包，连 `async with`、`async for` 也不支持。

它的优势是把运行面缩到脚本真正需要的东西。相比只能照固定顺序调工具的流程，脚本能根据中间结果循环或分支；相比完整解释器，它又不必把整个操作系统环境交给脚本。代价是要接受那份语法和库的边界。

如果任务一直是「收到订单就按同一张规则表打折」，普通应用代码往往更省事，连让模型临时写脚本都可以省掉。等规则确实会随用户的问题变化，再考虑让模型写一段短代码。解释器能控制它从哪拿数据，不能保证它把折扣算对。

项目方给出的低于 **1 毫秒**，说的是已有运行池取用一个新的开源 Monty 沙箱，不是导入库、启动进程、执行任意脚本或请求宿主函数的总耗时。编辑部没安装运行，也不把 README 的安全定位当独立保障。

## 从一次有固定答案的计算开始

![固定提交的 Monty README，展示 Python、JavaScript 和 Rust 安装入口](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-monty-readme.png)

*图片来源：pydantic/monty 仓库 README，2026-12-25。*

1. 用 **Python 3.11 或更新版本**的宿主新建练习项目。官方安装入口是 `uv add pydantic-monty` 或 `pip install pydantic-monty`。
2. 照 README，用 `with Monty() as pool` 启动运行池，在其内部用 `with pool.checkout() as session` 取得会话。给 `session.feed_run` 一小段加总或筛选的代码，数据由 `inputs` 传入，先别给函数和挂载。用三条虚构订单就能看出折扣逻辑是不是如你预期。
3. 要接工具时，再通过 `external_lookup` 提供只查模拟数据的函数。让脚本先筛订单再查价格，能很直观地看到哪些事留在解释器里，哪一步回到宿主。第一次不用碰生产接口。

不用 Python 写宿主也有入口：JavaScript / TypeScript 用 `npm install @pydantic/monty`，Rust 用 `cargo add monty`。宿主语言变了，里面接住的仍是 Python 子集。

选文档前先看版本。宿主 Python 3.11 是安装要求，不是沙箱里的语言语义。`v1.7.0` 的固定 README 写的是以 Python **3.14** 为目标，默认分支的 README 写的是 **3.15**；两者都不是对完整 Python 的兼容承诺。

![GitHub 正式发布页展示 v1.7.0 标签和 Latest 标记](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/noon/20261226-noon-monty-release.png)

*图片来源：pydantic/monty GitHub Releases，2026-11-24。*

`v1.7.0` 在北京时间 11 月 24 日发布，12 月 18 日的 `v1.8.0-beta.4` 是预发布。12 月 25 日的 `39a02a1` 只修 Clippy 和堆读取器快照，没另发版本。

跟着示例做时，最好固定包版本和文档版本。否则，在主分支示例里看到的写法，装了一个月前的正式版未必能用。

如果你的 AI 只需要在少量已知数据上做计算或串几个明确授权的工具，Monty 值得从一段短脚本试起；需要完整 Python 环境的活，仍留给适合它的运行环境。

## 来源

- [pydantic/monty 仓库与固定提交 README](https://github.com/pydantic/monty/blob/39a02a1feb657ce151dd52afa4f00441f44164ac/README.md)
- [GitHub 全站日榜](https://github.com/trending?since=daily)、[Rust 日榜](https://github.com/trending/rust?since=daily)、[Rust 周榜](https://github.com/trending/rust?since=weekly)
- [Monty Python 快速上手](https://github.com/pydantic/monty/blob/39a02a1feb657ce151dd52afa4f00441f44164ac/docs/quickstart/python.md)、[语言限制](https://github.com/pydantic/monty/blob/39a02a1feb657ce151dd52afa4f00441f44164ac/docs/limitations/index.md)
- [修复提交 39a02a1](https://github.com/pydantic/monty/commit/39a02a1feb657ce151dd52afa4f00441f44164ac)、[v1.8.0-beta.4](https://github.com/pydantic/monty/releases/tag/v1.8.0-beta.4)、[v1.7.0](https://github.com/pydantic/monty/releases/tag/v1.7.0)
