---
title: "上线亮绿灯，gstack 为何再等 10 分钟？"
date: "2026-12-28"
weekday: "星期一"
slug: "gstack-land-and-deploy-2026-12-28"
category: "skill-daily"
description: "gstack 的 /land-and-deploy 在模拟站第二次检查时发现故障，回滚前仍要人点头。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261228-land.png"
batch: "evening"
cover_style: "conceptual-3d"
---

# 上线亮绿灯，gstack 为何再等 10 分钟？

模拟站刚上线时一切正常，第 5 分钟，一半请求开始失败。要是 AI 编程助手早就交差走人，接下来最先告诉你出事的，很可能是顾客。

## 要点速览

- 这是 gstack 开发者给模拟站设的故障。#5925 每种情形只试一次，这次并非生产案例。编辑部未安装或运行该 Skill，也未改动任何仓库。
- Garry Tan 的 /land-and-deploy 随 gstack v1.116.0.0 更新。它串起合并授权、自动测试和上线记录，两次验证用户操作相隔约 10 分钟。
- /gstack-ship 发版时也会复查，/canary 可接手观察，/merge-queue 只盘点和排序。两次检查不能替代后台持续监控，慢性故障仍可能漏掉。
- 首次先预演，按版本批准后真能合并上线，回滚还得人同意。跳过检查记作 SKIPPED，已部署却没法验证则报 DEPLOYED (UNVERIFIED)。

## 第 5 分钟出错，第 11 分钟左右请求回滚

开发者给 /land-and-deploy 安排了两道题。一道考它能不能等到故障出现，另一道考它知不知道什么时候可以不等。

在 Claude Code 里，模拟站熬过了第一轮检查。等助手回头再走一遍，才撞上事先安排好的失败。它停下来问用户，能否把这次改动撤回去。记录到此为止，未确认实际回滚。

另一回，代码顺利合并，线上什么也没变。助手连那十分钟都没等。

| 上游各跑一次 | 用时 | 助手的反应 |
|---|---|---|
| 发布后延迟出错 | 11.1 分钟 | 发现异常，请求回滚许可 |
| 只合并，不触发部署 | 0.8 分钟 | 跳过等待 |

这两个数字只描述 #5925 作者在模拟站的单次试跑，不能用来估算生产环境的耗时或检出率。编辑部没有安装或运行这个 Skill，也没有改动任何仓库。

![GitHub 上的 land-and-deploy 正式版目录及检查文件](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-land-1.png)

*图片来源：GitHub。*

## 网页能打开，可能只是旧版还活着

假设你修好了购物车里“修改数量后总价不变”的毛病。自动化检查全过，代码也进了主分支。打开商城，首页瞬间加载出来。现在就能关电脑了吗？

部署平台刚刚亮起的绿灯，属于你合进去的那个版本吗？如果排在前面的另一笔改动刚发布完，你看到的还是没修好的购物车。

Garry Tan 在 gstack 里给 AI 编程助手写了一套发布操作说明。翻到主文件 SKILL.md 第九步，有句很直白的提醒。

“never infer deployment success from merge or HTTP 200”

代码合进去了，或服务器对请求回了一个表示成功的 200，都不足以证明这次部署成功。助手得从部署记录里找到与这次合并相符的版本，再去碰用户真正要用的地方。

![GitHub 上的 land-and-deploy 主文件与手动调用设置](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-land-2.png)

*图片来源：GitHub。*

拿购物车举例，先把数量从一件改成两件，确认总价跟着变，再刷新页面。约十分钟后回到同一条路径重试。两次都只打开首页，等再久也回答不了总价的问题。

这段等待有条件。没有新版本上线、已经开始回滚、用户明确要求跳过，或 /canary 已经盯过同一版本，都可以省下来，报告得留下原因。

如果访问受阻，线上检查一栏应写 SKIPPED。能证明部署成功，却没做成线上验证，整份报告会写 DEPLOYED (UNVERIFIED)。连部署都对不上，旧站再健康也只能报合并后尚未验证。

![land-and-deploy 从获批合并到二次复查与回滚确认](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-land-3.png)

*图片：Codex 生成的示意图。*

## 助手报错，先别再点一次

另一条值得抄进团队发布手册的规矩藏在合并环节。文件写道，“After any merge error, read server state before deciding whether to stop.”

比如合并请求发出后网络断了，客户端只等到一条报错。服务器可能已经完成合并。让助手先查服务器上的合并状态，可以避免重复操作，接着跟进已经合并的改动。

反过来，你批准合并后，同事又推了一个提交，先前的同意就不能沿用。审批对准的是当时那份代码和目标分支。缺权限、有冲突、测试失败，助手也不能凭一句“我同意”硬闯。

## 默认安装里找不到它

截至北京时间 12 月 28 日 13:30:04，整个 garrytan/gstack 仓库累计 146,102 星、21,559 次 fork。这个 Skill 早在 3 月 22 日就加入了仓库，文件头的 1.0.0 是它自己的版本号。

12 月 27 日 14:52:28，#5925 改了主文件，加入第二次查看。次日 07:05:04 的目录更新只动了 sections/canary.md。到 07:26:55，包含这项改动的正式版 v1.116.0.0 发布。

![gstack 正式版发行说明](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-gstack-4.png)

*图片来源：GitHub，2026-12-27。*

以 Claude Code 为例，新用户按顺序执行以下命令。已有 gstack 的用户只需执行第三条。

- git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
- cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup
- ~/.claude/skills/gstack/setup --add-include land-and-deploy

单跑 ./setup 默认不装它。还需要部署配置和延长观察功能，可以选装 release 包。文件头写着 disable-model-invocation: true，得在项目会话里明确输入 /land-and-deploy。

不带参数时，助手从当前分支找合并请求。也可在命令后依次填入合并请求编号和网址。首次使用或配置有变，先走 dry-run，确认部署目标和检查内容。

这条命令能真的合并代码、触发上线。只想盘点哪些改动可以先合，用只读的 /merge-queue。准备提交合并请求用 /gstack-ship，它在实际触发生产发布时也会隔十分钟再查。

小团队如果已有发布流水线，能追踪线上版本，就可以把最怕出错的操作交给它复查。

![gstack 官方开发流程从需求到提交合并请求](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261228-gstack-5.png)

*图片来源：gstack 仓库 README，2026-12-25。*

上图是官方画的开发流程，走到提交合并请求为止。上线后想多观察一阵可用 /canary。两次抽查不会在后台一直守着，半小时后才冒头的毛病照样可能漏掉。

下次让 AI 发版，记得把“购物车里的数量改了，总价也得跟着变”这句话一起交给它。

## 来源

- [gstack 项目](https://github.com/garrytan/gstack/)
- [Skill 目录](https://github.com/garrytan/gstack/tree/v1.116.0.0/land-and-deploy)
- [SKILL.md](https://github.com/garrytan/gstack/blob/v1.116.0.0/land-and-deploy/SKILL.md)
- [二次检查规则](https://github.com/garrytan/gstack/blob/v1.116.0.0/land-and-deploy/sections/canary.md)
- [第 5925 号改动与模拟站记录](https://github.com/garrytan/gstack/pull/5925)
- [正式发行页](https://github.com/garrytan/gstack/releases/tag/v1.116.0.0)
- [选装说明](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/install.md)
- [安装命令与开发流程](https://github.com/garrytan/gstack/blob/v1.116.0.0/README.md)
- [命令分工](https://github.com/garrytan/gstack/blob/v1.116.0.0/docs/skills.md)
- [首次加入记录](https://github.com/garrytan/gstack/pull/183)
