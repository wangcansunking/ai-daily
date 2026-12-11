---
title: "sf-skills 日榜第 4，教 AI 写 Salesforce 客户页"
date: "2026-12-11"
weekday: "星期五"
slug: "github-sf-skills-2026-12-11"
category: "github-trending"
description: "从六条虚构客户记录起步，用技能和插件把 Salesforce 的平台知识交给编码助手。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261211-noon-sf.png"
batch: "noon"
cover_style: "editorial-still-life"
---

# sf-skills 日榜第 4，教 AI 写 Salesforce 客户页

给 Claude Code 一句「做个客户搜索页」，它很快就能写出界面。进了 Salesforce，真正磨人的部分却在后面：对象叫什么、字段能不能读、代码该往哪个组织发？登上 GitHub 全站日榜第 4 的 sf-skills，把这些平台规矩打包给了编码助手。

## 要点速览

- Salesforce 的 sf-skills 在 12 月 11 日午班快照中有 1,357 星、456 个 Fork，榜单显示当日新增 6 星。
- 技能库覆盖 Apex、SOQL、Flow、对象字段和 Lightning Web Components，插件按客户端清单加载命令、钩子和 MCP 配置。
- 官方三段演示都部署到了同一个专用 Developer Edition 组织，起步可以只做一个只读的客户列表。
- Claude Code 和 Codex 都能走这条路，客户端加载的插件组件有差异。

## 一个客户列表为什么能卡住编码助手

通用模型知道列表该有搜索框，也会写一个漂亮的表格。但当它把演示里的字段名当成你们公司实际的字段名，页面就可能编译通过、打开却没有数据。到了 Salesforce，组件、查询和运行时权限得同时对上，才轮得到设计稿上的按钮。

sf-skills 把这些知识拆成一组可调用的技能。有的负责找已有元数据，有的引导写 Apex 或 Flow，有的给出 Lightning Web Components 的实现路径。技能目录内可以放说明、参考资料和脚本，助手碰到具体任务时就有一条工作路线。

![Claude Code 制作的 Lightning 客户工作台](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-salesforce-lightning.png)

*图片来源：Salesforce sf-skills 官方演示截帧，2026-10-22。*

最值得关注的是，仓库同时给了两种粒度。要让 Cursor 等客户端学会几项常用的平台操作，可以装独立技能。需要组织上下文、命令、部署提示和额外工具，就沿 Salesforce Development 插件的安装路径走。

| 入口 | 拿到什么 | 第一件事 |
| --- | --- | --- |
| 独立技能 | 技能说明与相应资源 | 让助手先解释项目里的对象和组件 |
| Claude Code 插件 | 技能加该客户端支持的命令与钩子 | 在开发组织里做只读 Lightning 页 |
| Codex 插件 Beta | 对应 Codex 的清单与生命周期入口 | 先确认版本，再打开同一个 DX 项目 |

## 30 秒视频里，值得暂停的画面在后半段

Salesforce 用版本 2.5.0 录了三条演示。Claude Code 的 Lightning 版是 35 秒，Codex CLI 的 Lightning 版 30 秒，Claude Code 的 React 版 32 秒。短片由终端录制片段和部署后的应用截图剪辑而成，变速处有标注，片长与部署耗时是两回事。

打开 Lightning 版时，停在应用真正打开的位置：用名称搜出记录，选中记录后，详情与列表匹配。这三个动作把「能生成代码」推进到了「页面能连上数据」。两段 Lightning 演示都使用六条虚构客户记录。

![Codex CLI 制作的 Lightning 客户工作台](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-salesforce-codex-cli.png)

*图片来源：Salesforce sf-skills 官方演示截帧，2026-10-22。*

React 版多走了一小步：选行业、按名称搜、进入详情，再回到保留筛选条件的列表。这个来回是内部工具的真需求。销售在几十条线索里翻看某个客户，回来以后从头找一次，页面再漂亮也会被嫌弃。

项目方说明，三次都手动浏览了部署后的应用，录制时未运行测试套件，组织上下文 MCP 服务也不可用。演示覆盖的是已安装技能配合 Salesforce CLI 的路线。Codex Lightning 和 Claude React 两段还分别用到了 Experience LWC 和 Experience React 插件。

![Claude Code 制作的 React 客户工作台](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/content/20261211-salesforce-react.png)

*图片来源：Salesforce sf-skills 官方演示截帧，2026-10-22。*

## 把自己的第一单缩到一张只读卡片

**第一步，拿一个干净的环境。** 准备 Salesforce CLI 和有权限的 Developer Edition 或测试组织。用 `sf org login web --alias sf-demo` 登录，再打开 Salesforce DX 项目。电脑上若连着多个组织，和助手约定每次部署都显式使用 `sf-demo` 作为目标。

**第二步，只装手边客户端要用的一套。** Claude Code 可按项目文档从官方市场安装 Salesforce Development，前提包括 Claude Code 2.1.222 或以上以及 Node.js LTS、Python 3.8+ 和 Salesforce CLI。Codex 安装文档要求 CLI 0.145.0 起、POSIX 环境、Bash 和 Python 3.8+，支持仍标为 Beta。Claude Code 的插件有斜杠命令，Codex 安装或更新插件时会把这些工作流迁移为技能。

**第三步，给明白的产品要求。** 可以直接用这段提示词：「在当前 DX 项目加一个只读 Lightning 组件，从测试组织的 Account 里显示名称和行业。按名称搜索，点一条打开详情。先列出拟新增文件和字段来源，使用虚构数据；等我确认后再部署到 sf-demo。」

先留着搜索提示、空结果和权限不足三个界面状态。剩下的交互等最小页面跑起来再添。若助手一上来就建议自定义字段，先问它标准字段缺了哪一项。多造一个字段，后续每次部署和维护都会跟着多一份工。

## 插件好用的地方，也是需要交接的地方

把技能和脚本装进团队环境之后，最好在项目里留下当前版本、安装来源和开发组织别名。两个人用同一句任务描述，却分别调用了不同版本的组件，排查起来很容易误以为是模型在随机发挥。

只读原型能让许多问题早一点露面。页面看得到名称却看不到行业，可能是字段权限；只在开发者自己账号可见，可能是应用配置或目标用户权限。把页面行为分别写清，后续同事接过的是能讨论的改动。

午间快照的「全站第 4」是 GitHub 排序，日增 6 星是页面上的另一项指标。这个仓库的看点是把 Salesforce 开发的门槛搬到了助手能读取和调用的地方，适合已有 DX 项目的团队先试一条短链路。

一句话总结：用 sf-skills 从一个只读客户列表起步，让编码助手先学会在你的 Salesforce 项目里找东西，再动手写页面。

## 🔗 来源

- [GitHub Trending 全站日榜](https://github.com/trending?since=daily)
- [sf-skills 官方 README 与三段演示](https://github.com/forcedotcom/sf-skills)
- [Salesforce Development 插件安装与客户端差异](https://github.com/forcedotcom/sf-skills/tree/main/plugins/builder/salesforce-development)
- [Salesforce 官方演示录制说明](https://github.com/forcedotcom/sf-skills/tree/main/docs/media/development-demos)
