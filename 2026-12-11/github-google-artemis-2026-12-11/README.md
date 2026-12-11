---
title: "Artemis 冲上 Python 日榜第 6，给编码助手一台真安卓"
date: "2026-12-11"
weekday: "星期五"
slug: "github-google-artemis-2026-12-11"
category: "github-trending"
description: "用 MCP 串起代码助手与安卓设备，从一条购物车流程开始看操作轨迹。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261211-noon-art.png"
batch: "noon"
cover_style: "cinematic-scifi"
---

# Artemis 冲上 Python 日榜第 6，给编码助手一台真安卓

「把商品加进购物车，再按返回，告诉我商品还在不在。」你可以把这句话发给编码助手，让它去点一台连着电脑的安卓手机。Google 的开源项目 Artemis 干的就是这件事，还能把跑过的页面、操作和日志带回来。

## 要点速览

- 12 月 11 日午班快照，Artemis 位于 GitHub Python 日榜第 6，总星数 18,905，榜单显示当日新增 109 星。
- 手机或模拟器负责真正点按，MCP 能让 Codex、Claude Code 等客户端发任务、拿结果。
- 元素定位会用界面层级，也能借助 OCR 和视觉定位。自绘界面也有一条找按钮的路径。
- Artemis 项目方在 AndroidWorld 的 116 项任务上披露了 99.1% 的首次尝试成功率。

## 为什么一句话能落到屏幕上的一个点

以前写移动端脚本，通常先给控件找固定标识。碰到控件库更新、列表里多了一个新项目，或者按钮用画布自己画，原先的定位写法就可能失灵。Artemis 给助手的是一条更像人操作手机的路线：先找界面里的元素，必要时再看画面和文字。

首轮任务默认会给设备装一个无障碍辅助服务，用来读页面布局。项目也支持 UIAutomator2，可关闭自动装辅助服务。真机上还会看到常驻通知，方便知道辅助服务是否仍在运行。另一个有用的细节是，任务途中可能发生回退，运行时间线会记录后端的变化。

![Artemis 架构图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-artemis-architecture.png)

*图片来源：Google Artemis README 架构图（访问日期），2026-12-11。*

Artemis 拆成了两层。编码助手通过 MCP 下发任务、查询状态或取诊断信息；接设备的一端执行点按、滑动并收集证据。在评估功能时，这种分工尤其有用。原来的代码助手还在同一个对话里，可以拿到手机发生的事情，顺手定位到项目里的页面文件。

| 入口 | 适合的用法 |
| --- | --- |
| Web 控制台 | 第一次接设备，看实时画面和回放 |
| MCP | 改完 UI 后从编码助手直接跑上一轮 |
| CLI / Python SDK | 把收敛后的典型流程放进脚本或测试框架 |

## 第一趟只走购物车

**先让手机进入一个可预测的状态。** 连接启用 USB 调试的测试机或启动 Android 模拟器。用自己的样例应用，准备两个虚构商品，把账户和付款从首轮场景里拿掉。这样从结果回看，知道每个动作落到了哪个页面。

**用官方入口把工作台跑起来。** 克隆 `google/artemis` 后，macOS 和 Linux 从仓库运行 `./start.sh`，Windows PowerShell 用 `.\start.bat`。启动脚本可以配置 ADB、scrcpy、FFmpeg 和 Python 依赖，并询问是否给检测到的客户端安装全局 MCP 和规则。先在 `http://localhost:8000` 跟设备向导走一遍就够了。

![Artemis 控制台的任务流、回放与输入区](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-artemis-console.png)

*图片来源：Google Artemis README Web 控制台截图（访问日期），2026-12-11。*

**把目标、停点和证据交代清楚。** 例如：「打开测试商店，把蓝色水杯加入购物车；按返回回到列表，再打开购物车。记录加入前后数量和商品名，保留最后一屏截图，到购物车后停止。」下一次只改变一个条件，比如从空车改为已有一件同款。

如果只是想先确认手机和模型接上线，README 还给了一个很轻的 CLI 示例 `uv run artemis run "Open Settings, find Battery and tell me current level" --profile flash`。它只打开设置并读电量，适合观察截图、定位、点按和文本输出这条链怎么走。

## Flash 跑短回合，Pro 对付会变的页面

Flash 用反应式的观察和动作循环推进，旧轨迹会被压缩。适合电量、设置或少量固定页面这类短流程。Pro 派发单个动作前优先靠界面树找目标，必要时再看像素。动作卡住时，由工作流里的 Operator 智能体尝试恢复。

这两种模式的差别在切屏时很容易理解。任务点击「加入」后，弹窗可能出现，也可能直接在角落里冒出一个数量。遇到这种分叉，先让任务在画面变化处停一下，再决定下一回合是什么。遇到按钮快速消失的情形，则可以从回放里看到发生了什么。

![Antigravity 驱动移动任务](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-artemis-antigravity.png)

*图片来源：Google Artemis README Antigravity 设备执行截图（访问日期），2026-12-11。*

官方 README 给出的 AndroidWorld 成绩是 99% 以上，覆盖该基准的多应用、多步骤任务。它提供了一条能力线索。把自己的 Compose 页面、弹窗或本地化布局纳入之前，还是得在自家设备和版本上走一遍才能判断稳不稳。

![Artemis 项目披露的 AndroidWorld 对比结果](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-artemis-androidworld.png)

*图片来源：Google Artemis README AndroidWorld 项目自报对比图（访问日期），2026-12-11。*

## 把成功的探索变成可复用动作

三种证据值得收集：最终页面、动作轨迹和设备日志。Flash 提供过程记录，检查点与最终报告要用 Pro。页面说明用户会看到什么，轨迹说明怎么到了那儿，日志给开发者一个定位问题的入口。三样放在一起，比「助手说跑通了」更容易让下一位开发者接手。

对团队来说，智能体适合先探索路径。等路径和期望结果固定，再把关键断言落进现有测试框架。保留「商品名正确、数量为 1、返回后仍存在」三条明确的条件，后续 UI 小改动也能读懂这条用例要守住什么。

一句话总结：Artemis 让编码助手真正点得到安卓屏幕，最好的起点是一条用自己的测试设备就能反复跑的短路径。

## 🔗 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python?since=daily)
- [Google Artemis 官方 README、控制台、架构与上手说明](https://github.com/google/artemis)
- [Google Research AndroidWorld 基准仓库](https://github.com/google-research/android_world)
