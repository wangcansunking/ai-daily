---
title: "LocalSend 冲上 Dart 榜第3，一行命令传文件"
date: "2026-12-16"
weekday: "星期三"
slug: "localsend-2026-12-16"
category: "github-trending"
description: "从终端把文件夹和 Git 提交号发给手机，电脑和手机之间无需云端中转。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261216-localsend.png"
batch: "noon"
cover_style: "minimalist-still-life"
---

# LocalSend 冲上 Dart 榜第3，一行命令传文件

刚在电脑上导出一份演示稿，想拿手机翻两页，顺便把配套视频也带走。最绕的一条路，是把它们传到几百公里外的服务器，再下载到离键盘十厘米的手机上。

## 要点速览

- LocalSend 登上 12 月 16 日 GitHub Trending 的 Dart 日榜第 3，今日新增 231 星，累计 104,149 星。
- 手机、电脑连上能相互访问的局域网，就能直接传文件和文字，外网断了也能用。
- 命令行客户端能一次发送多个文件和目录，还能接住上一条命令输出的文字。
- 收件人可以只接需要的文件。设备互相找不到，先分清是发现失败，还是网络不允许直连。

## 机场候机厅里，把三份材料送进手机

假设你要去客户现场，电脑里有一份讲稿、一张座位图和一段演示录像。候机厅的公共网络不一定允许设备互访，这时可以先在自己信任的局域网里把资料备好。

两台设备分别装好 LocalSend。手机打开接收页，记下屏幕中间的设备名。电脑切到发送页，选好文件，再从附近设备里点这个名字，手机上就会出现传输请求。

![LocalSend 手机接收页的设备别名](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-localsend-4.jpg)

*图片来源：LocalSend 官网 · LocalSend 手机接收页的设备别名（访问），2026-12-16。*

第一次用，建议只传一张无关紧要的截图。确认落到了自己手里的手机，再把大文件加进来。碰上办公室里同时开着十几台设备，认名字比猜哪台才是自己的手机省事得多。

LocalSend 的下载列表横跨 Windows、macOS、Linux、Android、iOS 和 Fire OS。搭档用安卓、自己用 Mac，或者剪辑机跑 Windows、审片用 iPhone，都能沿用这条路线。

![LocalSend iPhone 接收文件进度](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-localsend-1.jpg)

*图片来源：localsend/localsend · LocalSend iPhone 接收文件进度（访问），2026-12-16。*

最实用的一点藏在接收端。假如演示录像已经提前拷过，手机只缺讲稿文件，接收端可以按协议只收选中的文件。发送端也就不用白白把大视频再推一遍。

## 传输开始前，双方先交换一张菜单

LocalSend 把找人和送文件拆开了。设备启动时，默认会在局域网里发出组播消息，告诉附近设备自己的别名、设备类型、端口和通信协议。

其他设备收到后可以回应，附近设备列表就这样长出来。组播像在房间里喊一声，能听到的人会答话。有些网络会挡住这声招呼，两台机器却仍然能直接对话。

| 阶段 | 两台设备在做的事 | 你能看到的变化 |
| --- | --- | --- |
| 发现 | 交换别名和地址信息 | 列表里出现手机 |
| 准备 | 先发文件名、大小等信息 | 手机询问是否接收 |
| 上传 | 发送获准接收的文件内容 | 各文件分别显示进度 |

项目公开的 v2.2 协议里，默认上传流程由接收端临时扮演服务器，发送端是客户端。启用加密时走 HTTPS，证书由设备生成，文件传输无需第三方中转。

![LocalSend 桌面端多文件接收进度](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-localsend-3.jpg)

*图片来源：LocalSend 官网 · LocalSend 桌面端多文件接收进度（访问），2026-12-16。*

这里有个隐私细节。对方在点接收之前就可能看到文件名。哪怕最终取消，叫作“某客户未公开报价”的表格也已经暴露了一部分信息。所以先认准设备，再按发送。

## 把交付动作接到构建命令后面

如果每周都要给测试手机发一个安装包，手动打开输出目录、按日期排序、拖进窗口，迟早会拿错一次。项目提供的独立终端客户端，正好可以把文件路径固定下来。

在装有 Homebrew 的 macOS 或 Linux 上，先运行 `brew update`，然后运行 `brew install localsend-cli`。装好后用 `localsend-cli --help` 调出本机支持的选项。

下面用一份报告和一个素材目录做例子。先切到两者所在的文件夹，把文件名换成你自己的，再运行这一行。

`localsend-cli send report.pdf ./demo`

终端会列出发现的设备。选中手机，按回车，手机端照常接收。这一步保留了临发前选收件人的机会，适合经常换测试机的团队。

如果手机就叫 Cute Tomato，而且附近只有一台设备叫这个名字，可以把目标也写好。

`localsend-cli send --to "Cute Tomato" report.pdf`

发送目录时，工具会递归收集文件，保留选中的根目录名和内部路径。空文件夹不会跟过去。如果交付包靠一个空目录提醒同事往里放照片，记得加一份说明文件。

![LocalSend Windows 桌面传输列表](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261216-localsend-2.jpg)

*图片来源：localsend/localsend · LocalSend Windows 桌面传输列表（访问），2026-12-16。*

## 顺手把版本号也发过去

测试员装好包，常常会追问一句，刚才发的是哪次提交？在对应的 Git 仓库里，先确认构建用的是当前提交，再用一条管道把短版本号发到手机。

`git rev-parse --short HEAD | localsend-cli send --to "Cute Tomato" --text -`

最后那个短横线告诉工具从标准输入读文字。它会去掉末尾的一个换行。超过 64 KB 的文本会转成文本文件，标准输入要求 UTF-8，最大 16 MB。

这招很适合发一个提交号或测试链接。工作区还有没提交的改动时，提交号描述不了那些变化。大段日志也别整份塞过去，先去掉令牌和个人信息，留下相关几行。

## 同一个 Wi-Fi，为什么名单里没有它

1. 打开手机上的接收页。苹果设备先确认本地网络权限，电脑上使用 VPN 时留意是否允许访问局域网。
2. 已知对方局域网地址时，可以手动输入地址试发。直连成功，说明传输通路还在，日常可把这台设备加入收藏。
3. 如果直连也失败，留意访客网络的设备隔离，以及本机防火墙对默认端口 53317 的限制。公共网络上优先换回可信网络。

LocalSend 最值得留下的那条命令，就是让刚刚生成的文件从输出目录直达手边那台设备。

## 来源

- [GitHub Trending Dart 日榜](https://github.com/trending/dart?since=daily)
- [localsend/localsend](https://github.com/localsend/localsend)
- [LocalSend 官网](https://localsend.org/)
- [LocalSend 传输协议 v2.2](https://github.com/localsend/protocol)
- [Git 官方文档 · rev-parse](https://git-scm.com/docs/git-rev-parse)
