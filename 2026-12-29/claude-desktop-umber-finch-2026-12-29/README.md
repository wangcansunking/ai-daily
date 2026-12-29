---
title: "Anthropic 急撤 Claude 桌面隐蔽扫描器：反欺诈为何引爆隐私争议？"
date: "2026-12-29"
weekday: "星期二"
slug: "claude-desktop-umber-finch-2026-12-29"
category: "big-tech-models"
description: "Anthropic 承认设备检查代码超出试验所需，停测后还需更新桌面版才能移除代码。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261229-finch.png"
batch: "evening"
cover_style: "magazine-collage"
---

# Anthropic 急撤 Claude 桌面隐蔽扫描器：反欺诈为何引爆隐私争议？

让 Claude 帮忙改一份文档，它还需要知道你的硬盘型号、电脑有没有开 VPN、是不是由公司管理吗？

12 月 29 日，Anthropic 在事后说明里确认，桌面版的一次反欺诈试验收集了这类信息。研究者披露这项检查后，Anthropic 在服务器端叫停了试验。用户更新桌面版后，电脑上的检查代码才会被移除。

## 要点速览

- 藏在 Claude 桌面版里的设备检查组件叫 Umber Finch。据 12 月 29 日下午的快照，Hacker News 上的讨论主帖获得近 3,000 分，Anthropic 员工的回应在 X 上获得约 662 万次浏览。
- Anthropic 承认，写进应用的代码超出了试验所需的范围。公司称这次检查没有读取聊天、文档或键入内容。
- 服务器端已停测。要把残留代码从电脑上移走，还需要更新客户端。

## Claude 桌面版里的 136 个字段从哪来

12 月 27 日，X 用户「野生变量」把一份中文技术调查带到更多人面前。

两天前，研究者 LiteLoaderCC 已在 GitHub 贴出对 Windows 版 Claude 的分析。

研究者发现，桌面应用随包带着一段加密的设备检查程序，是否运行还要问服务器。即使两个人装了同一版 Claude，两台电脑也可能有完全不同的遭遇。

![LiteLoaderCC 在 GitHub 展示的 Windows 设备检查研究](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-liteloadercc-1.png)

*图片来源：LiteLoaderCC。*

最让人吃惊的数字出自一次离线实验。研究者在本地运行从 Windows 版 20.3155.1 找到的组件，观察到 153 次系统查询，生成的报告有 136 个字段。

其中有的输入用的是占位值。实验展示了程序能向电脑查询什么。

至于你的电脑回答了哪几个问题、哪些答案传回了公司，得有那次运行的记录才知道。

比如，研究者还找到了短时间内统计键鼠活动次数的代码。「五秒里按了几次键」和「五秒里敲了哪几个字」，两者对隐私的影响相差很远。

## Anthropic 说没读聊天，为什么没能平息争议

12 月 28 日凌晨，Anthropic 员工 Addy Osmani 回复说，公司要抓批量养号和倒卖 Claude 使用权的人，试验没读聊天，已经关闭。

据记者 12 月 29 日下午记录的 X 浏览量快照，野生变量的帖子约有 456 万次浏览，Osmani 的回应约有 662 万次。

同一天下午的 Hacker News 快照显示，转发回应的主帖拿到 2,983 分，留下 784 条评论。

![Hacker News 转发员工回应的讨论界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-hacker-2.png)

*图片来源：Hacker News，2026-12-28。*

投稿人直接在标题里用了「木马」一词。这是他的判断。讨论里有人自述已经退订，也有人追问，用户怎么才能知道一段加密的程序什么时候在自己的电脑上启动？

抵制 Claude 的标签 #DeClaude 至少在 12 月 21 日就已出现。这一回，想搬走工作资料、取消订阅的人又多了一个隐私方面的理由。

从 Digital Trends 到 Tom’s Hardware、The Register，至少五家科技媒体跟进，Techmeme 把多方回应汇到了一起。

29 日凌晨，Osmani 再次发帖，说自己没有参与上线，知情后就敦促撤下。他也觉得收集得过头了。

## Anthropic 想抓倒卖账号的人，查到了多深

按公司的说法，近期有人批量注册假账号，再把使用权卖给已经被封禁或身处不支持地区的人。

只盯着用户名，卖家换个邮箱就能再来。设备信息可以帮平台找出一批账号之间的联系。

麻烦在于，学校机房的电脑也会有相同的配置，同一家公司的员工也会用同一个网络出口。一条对查找账号农场有用的线索，往往也能透露普通人在哪里、用什么设备办公。

![Claude 帮助中心的反欺诈试验说明](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-claude-3.png)

*图片来源：Claude 帮助中心。*

Anthropic 在 29 日的说明里列出了七类信息。具体采集内容因设备而异。

| 类别 | 公司列出的例子 |
| --- | --- |
| 设备标识和硬件 | 机器 ID、硬件序列号、安全芯片公钥、内存及磁盘型号 |
| 系统和网络 | 磁盘加密、杀毒软件状态、是否使用代理或 VPN |
| 地区与设备管理 | 时区、语言、国家、是否被远程访问或由学校、雇主管理 |
| 特定工具 | 是否装有用于伪装设备的工具 |

公司说，设备标识通常先在本机做哈希，也就是把原值转换成一串代码。例外是应用生成的一个公钥，公司说会在存储前处理。

为什么处理过仍有隐私问题？假如同一台机器每次都算出同一串代码，服务商即使不知道原序列号，也能把几次登录联系起来。

OpenAI 和 Cursor 的隐私政策也都列出设备信息以及防欺诈用途。

两份政策都不足以证明它们使用了相同的扫描器。读这类政策，最容易漏掉的是用户能控制哪一项。

以 Mac 版 ChatGPT 为例，关掉 Work with Apps 就能停止应用联动。要撤销辅助功能权限，还得去系统设置。

至于后台为了防滥用还会记录哪些设备信息，得另找说明。下图展示的是用户主动调用的编辑功能。

![Mac 版 ChatGPT 与 Xcode 联动预览修改](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261229-chatgpt-4.png)

*图片来源：OpenAI 帮助中心。*

## 用 Claude 的人，现在该做什么

据 Anthropic，试验在 12 月 15 日至 27 日运行，覆盖使用桌面版的 Free、Pro、Max 和 Ultra 账号中的不到 10%。

在单位电脑上登录个人账号也可能被纳入。

Team、Enterprise、API 账号和终端里的 Claude Code 均不在此次试验内。

公司说，申请运行许可时就会创建同名文件，所以在硬盘里找到它也不能断定自己被查过。

1. 在设置的 Desktop app 里确认更新渠道。Mac 点 Claude 菜单里的 Check for Updates，Windows 从 Help 菜单进去。单位统一管更新的，联系 IT。
2. 默认稳定渠道从 20.3155.2 起移除相关代码。另两个渠道 latest 和 staggered 对应的版本分别是 20.9373.0 和 19.39161.8，直接升到所在渠道最新版即可。
3. 在系统隐私设置里收回用不到的权限。Claude 里允许改进模型的选项管的是训练偏好，关掉它不能代替更新。

Anthropic 称正在删除试验数据，用户无需申请，法律强制保留的少数情形除外。公司没有公布确切账号数、每台电脑实际上报的字段、原定保留期限或删除完成日期。

下一次桌面助手想给电脑做检查，用户有理由在它启动之前就知道，哪些信息会离开这台电脑。

## 来源

- [Anthropic 事后说明](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)
- [LiteLoaderCC 离线研究](https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md)
- [新版复核记录](https://raw.githubusercontent.com/LiteLoaderCC/claude-risk-control-report/main/evidence/umber-finch/20.3155.2/verification.json)
- [野生变量原帖](https://x.com/WildVariable01/status/2137028909870858703)
- [Addy 首次回应](https://x.com/addyosmani/status/2137276318526148657)
- [Addy 后续回应](https://x.com/addyosmani/status/2137628884996886744)
- [Hacker News 讨论](https://news.ycombinator.com/item?id=51080837)
- [早期抵制标签](https://x.com/arthurmensch/status/2134902728568774739)
- [DeClaude 社区](https://de-claude.net/)
- [Techmeme 报道汇总](https://www.techmeme.com/261228/h2100)
- [Tom’s Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse)
- [The Register](https://www.theregister.com/security/2026/12/28/anthropic-under-fire-for-hoovering-up-metadata-on-claude-users/5318502)
- [OpenAI 隐私政策](https://openai.com/policies/privacy-policy/)
- [Mac 应用联动](https://help.openai.com/en/articles/10119604-work-with-apps-on-macos)
- [Cursor 隐私政策](https://cursor.com/privacy)
- [Claude 更新指南](https://support.claude.com/en/articles/10065433-install-claude-desktop)
- [模型改进设置](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings)
