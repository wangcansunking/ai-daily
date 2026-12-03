---
title: "Zephyr 登上 GitHub C 榜第 2，两条命令点亮开发板"
date: "2026-12-03"
weekday: "星期四"
slug: "zephyr-blinky"
category: "github-trending"
description: "用 nRF52840 DK 跑闪灯样例，从板级设备树走到线程调度。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/zephyr-cover.png"
batch: "noon"
cover_style: "magazine-collage"
repos: ["zephyrproject-rtos/zephyr"]
---

# Zephyr 登上 GitHub C 榜第 2，两条命令点亮开发板

嵌入式开发的第一次胜利，往往是一颗小灯开始闪。Zephyr 把它做成可迁移的样例：保留应用里的 GPIO 调用，换个支持相同设备树别名的板级目标，就能让另一块板跑同一份代码。12 月 3 日午班抓取时，Zephyr 登上 GitHub Trending C 日榜第 2，累计 17,243 星，榜单显示今日新增 11 星。

## 要点速览

- Zephyr 是嵌入式实时操作系统，Blinky 是一条很短的上手路线。
- 应用用设备树别名 `led0` 找到板载 LED，板级描述提供引脚和有效电平。
- 工具链准备好以后，两条 `west` 命令可以编译并烧录样例。
- 想写带采样和通信的设备程序，可以从闪灯继续走到线程调度。

## 同一段 C，怎么点亮不同的板

在裸机练手代码里，开发者常常直接写寄存器号或 GPIO 编号。换到另一块板，LED 可能挂到了另一个控制器上，也可能从高电平点亮改成低电平点亮。代码里要是散落了多个这样的常量，换硬件就得把它们一处处掏出来。

Zephyr 的 Blinky 从设备树读取 `led0`，再用 GPIO API 配置和翻转它。应用关心的是「用户灯」这个角色，板级文件告诉构建系统它对应哪个引脚。样例文档还展示了低电平有效的描述，让同一个应用动作在不同接线下保留亮灭的含义。

![Zephyr 官方文档中的 Nordic nRF52840 DK](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/zephyr-board.jpg)

*图片来源：Zephyr 官方 nRF52840 DK 板卡文档，2026-12-03 查阅。*

这也是实时操作系统值得动手的地方。可以从会亮的一块板开始，再把固件迁到另一块板，亲手看到哪些代码跟着硬件走，哪些仍然留在应用里。后续加外接传感器时，驱动、设备树和应用之间的分工更容易看懂。

## 两条命令，把样例烧到手边的板上

先按官方入门指南装好 Zephyr 工作区和 SDK，再按板卡指南装好默认烧录工具 nrfutil。在含 `samples/basic/blinky` 的 Zephyr 源码目录执行下面的命令。这里用 nRF52840 DK 作示范，借助板载调试接口把开发板连上电脑。

- 编译用 `west build -b nrf52840dk/nrf52840 samples/basic/blinky`。
- 烧录用 `west flash`。

1. 等构建和烧录都返回成功，板上的用户灯会循环亮灭。打开开发板控制台，还能看到样例输出的 LED 状态。
2. 改一下样例的休眠时长，再编译和烧录。你改的是应用节奏，这一步仍然用同一份板级引脚描述。
3. 手头有第二块支持 `led0` 的板，就把它的目标名填进构建命令，为它用一个新的构建目录。观察同一段闪灯代码搬过去后，亮起来的是哪颗灯。

| 遇到的现象 | 可以从哪里入手 |
| --- | --- |
| 编译提示缺少 `led0` | 在目标板的设备树找 LED 别名，并确认板上有 GPIO 用户灯 |
| 构建成功，烧录报错 | 查看板卡文档支持的烧录方式和调试连接 |
| 想同时加串口或传感器 | 留住能运行的闪灯版本，再单独增加采样任务 |

第一轮选文档里支持、带用户灯和调试接口的板，遇到问题就能顺着构建、烧录、控制台三个环节往前找。要是灯已经闪了、控制台却没有文字，先回到板卡指南确认串口和终端设置，免得把显示问题混进应用里。换目标板时保留原先的构建目录，也方便随手烧回手边那块已跑通的板。

## 灯还在闪，采样和通信也能各忙各的

当程序只有闪灯循环，休眠、唤醒，再翻转 GPIO 就够了。加进一个定时采样任务、一个数据上报任务之后，调度就有了实际意义。想象串口正输出一批日志，此时采样线程已准备好，谁先跑会影响数据什么时候进缓冲区。

Zephyr 文档用两幅图展示协作式和抢占式场景。协作线程通常继续执行，直到主动交出 CPU 或进入等待状态，高优先级线程就绪也可能要等它。协作适合让一段短工作连续完成，遇到长循环就得安排让出的机会。

![Zephyr 官方协作式调度时间线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/zephyr-cooperative.png)

*图片来源：Zephyr 官方 Scheduling 文档协作式调度图，2026-12-03 查阅。*

在抢占式场景中，更高优先级的就绪线程可以抢占正在运行的抢占线程。把采样和日志都放进程序后，可以让它们在控制台各自打印时间戳，再调整任务拆分，观察忙时哪条日志会先出现。闪灯依然是个直接的观察点，精确测延迟可以用板上计时器或外部仪器。

![Zephyr 官方抢占式调度时间线](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/zephyr-preemptive.png)

*图片来源：Zephyr 官方 Scheduling 文档抢占式调度图，2026-12-03 查阅。*

闪灯也可以当作调试搭档。在采样线程拿到新值时翻转另一颗灯，串口只在缓冲区累积到一定数量时输出。这样你可以先用肉眼看任务是否还在前进，再用仪器测信号间隔，避免把串口打印本身的耗时误当成采样周期。

如果手边暂时没有第二块板，先在同一块板上练一次改周期，再对照板级文件找出 led0 的 GPIO 节点。从应用一路追到控制器，比拿着一份板卡引脚图猜宏的含义简单。

真要迁移产品，还得处理驱动支持、功耗和板级配置。设备树可以固定硬件连接的表达方式，调度器能帮任务分配执行机会，整机时序仍要在目标板和真实工作负载下量。先用这颗灯把开发链路走通，再把第一只传感器接进来，改动少，反馈也快。

Zephyr 最好玩的入门方式，是先让第一颗灯闪起来，再把同一份应用带到第二块板上。

## 🔗 引用链接

- [GitHub Trending C 日榜](https://github.com/trending/c?since=daily)
- [Zephyr 官方仓库](https://github.com/zephyrproject-rtos/zephyr)
- [Zephyr 官方入门指南](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- [Blinky 官方样例](https://docs.zephyrproject.org/latest/samples/basic/blinky/README.html)
- [nRF52840 DK 板卡文档](https://docs.zephyrproject.org/latest/boards/nordic/nrf52840dk/doc/index.html)
- [Zephyr 调度文档](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html)
