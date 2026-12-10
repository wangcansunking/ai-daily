---
title: "Claude Explore 公测，3 步把同事的工具改成自己的"
date: "2026-12-10"
weekday: "星期四"
slug: "claude-explore-workflow-2026-12-10"
category: "ai-tools-practice"
description: "用工时报价器走一遍发现、复制和团队分享，把复用写进日常工作流。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/explore.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# Claude Explore 公测，3 步把同事的工具改成自己的

同事已经用 Claude 做好了一个报价计算器，下次有人要做类似表格，还得去群里翻链接。Anthropic 12 月 9 日推出的 Claude Explore 测试版，把团队分享的可交互作品放在同一个入口，还能用一句话做出自己的版本。

## 要点速览

- 网页和 Claude Desktop 上可用。Team 默认开启，Enterprise 需要所有者在组织设置里启用。
- 团队 Explore 用来发现组织内已经能打开的作品，Everyone 面向公开示例。
- 点 Make your own 会创建可继续修改的副本，保留原作品。
- 公开副本不带保存数据，团队副本可能包含你有权查看的文件和保存数据。

![Claude Explore 团队推荐页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/explore-team.png)

*图片来源：Anthropic Explore 公告的团队推荐界面，2026-12-09。*

## 第一步：找一个输入输出都能说清的作品

第一次试可以找报价表、排班器、会议容量估算器这类小工具。看一眼就知道应该输入什么，也能手算一个样例。用同事的作品，优先挑一份团队已经在用、你知道找谁确认含义的版本。

在侧栏点 Explore，切换到组织标签。没有团队入口时，可以在支持的地区打开公开 Explore 逛 Everyone。公开页面可在未登录时浏览。公开页制作副本需要 Claude 账号，各计划都可用。团队空间内还需要创建 Artifacts 的权限。

![Claude Explore 公开探索页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/explore-public.png)

*图片来源：Anthropic Explore 公告的公开浏览界面，2026-12-09。*

| 入口 | 从哪里找 | 最适合拿来做什么 |
| --- | --- | --- |
| Your org | 组织内已分享的作品 | 快速接手同事已经用过的工具 |
| Everyone | Anthropic 甄选的公开作品 | 用样例找交互和版式灵感 |
| Make your own | 作品预览或使用界面 | 单独改一份，再用样例走一遍 |

## 第二步：给副本三条业务规则

想做内部工时报价器，可以从一个有数量、单价和占比图的公开计算器起步。在卡片三点菜单选 Make your own，或在团队作品页点 Duplicate。把你想留下的界面、必须换掉的计算和缺字段时的动作一起交代。先用虚构数据，方便同事也能直接试。

> 保留左侧输入、右侧结果的布局。用工时乘小时单价计算基础金额，再乘以 1 加预留比例。预留比例默认 10%，可以编辑。工时和单价缺失时显示「待补」，结果保留两位小数。先用 12 小时、每小时 300 元演示。

这条指令给了模型一个可手算的结果：基础金额 3,600 元，加 10% 预留后是 3,960 元。拿结果页与预期对上，再把预留改成 0%，接着清空工时。三次输入就能说明这个工具有没有照你的规则工作。

如果输出错了，只改那条规则。比如「清空工时显示待补，保留单价和预留比例」，比让 Claude「优化一下计算器」更容易得到可控的修改。自己另做一份也给了团队试错空间，原作者手上的作品不会跟着改变。

![Claude Explore 公开个人主页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/explore-profile.png)

*图片来源：Anthropic Explore 公告的公开个人主页示例，2026-12-09。*

公开个人主页里的计算器、排班表和追踪器，展示了同一个入口可以承载多种小工具。看中的是交互方式时，直接保留布局和操作逻辑，再换成团队业务定义，通常比从空白聊天描述整个页面快。

## 第三步：同事拿到链接，打开就能试

在 Team 或 Enterprise 中，先从 Share 把作品分享给组织，再保留 Show on Explore。可以邀请一位同事拿虚构样例打开它，问一句「你认为这个金额已经含了什么」。如果两个人对同一个字段理解不同，马上把单位和口径写到控件旁边。

登录的账号如果能看到组织原件里的文件或保存数据，做出的团队副本可能也会带上这些内容。反过来，公开页面制作副本时，官方说明不会带上保存数据。做团队样板时，可先准备只含虚构值的版本，再决定会开放哪些数据。

对于有连接器或实时数据的作品，把首次试用做成纯手工输入更好判断。先把计算和交互跑明白，然后再接公司数据。切到在线数据源时，可以用输出旁边的一行短注释写清更新时间与单位，减少把旧数字当现状的误读。

还有一种常见情况：你的同事只需要用计算器一次。可以直接把原件链接发给他，保留同一个口径。确实需要改字段、换数据或另设规则时，再点 Make your own。团队内部的原版和改版可以用直白的名称，例如「标准工时报价」「仅内部排期估算」。

## 小工具要能重复用，才值得进 Explore

定一次会、临时算一笔账，聊天里的答案足够高效。假如每周都要问同一串问题，就可以把稳定部分做成可共享的作品。计算、显示和输入限制留在作品里，每个人只填自己的这一组数据。

如果 Enterprise 用户找不到入口，所有者可从 Organization settings → Artifacts 查看 Organization artifacts in Explore。帮助中心列出的前置条件包括开启 Artifacts 和组织内共享。Explore 测试版覆盖网页与桌面，公开页在欧盟和英国不可用，移动端也暂时没有这个入口。

公开作品可以帮你找交互的灵感，团队作品则适合沉淀已经跑熟的流程。等计算器用起来，可以请业务同事留下一组允许共享的示例值，并在作品开头写一句「适合用在哪一步」。回头找它的人几秒钟就能判断是否值得打开。

**一句话总结**：先找到一件已经好用的作品，再改成自己的业务版本，把一组算得清的示例随链接交给同事。

## 来源

- [Anthropic 12 月 9 日 Explore 产品公告](https://claude.com/resources/articles/explore-artifacts)
- [Claude Explore 测试版更新日志](https://claude.com/changelog/explore-is-now-in-beta)
- [Claude 帮助中心的浏览、制作和分享指南](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts)
- [Claude Team 与 Enterprise 的 Explore 管理说明](https://support.claude.com/en/articles/18944548-manage-explore-on-team-and-enterprise-plans)
