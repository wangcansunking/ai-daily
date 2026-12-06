---
title: "UI UX Pro Max 日涨 558 星，3 个文件管住 AI 画风"
date: "2026-12-06"
weekday: "星期日"
slug: "github-ui-ux-pro-max"
category: "github-trending"
description: "把设计约定变成全局规则、HTML 预览和 CSS 变量，再用一张工单页落地。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/2026/12/ui.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# UI UX Pro Max 日涨 558 星，3 个文件管住 AI 画风

让 AI 画一张漂亮页面，几句话就够。让它连续改三个页面，还能用同一种按钮、同一套间距和错误提示，难度就上来了。12 月 6 日，UI UX Pro Max 在 GitHub Trending Python 日榜第 14，榜面显示新增 558 星、累计 159,444 星，它把设计约定变成了编码助手可以反复读的文件。

## 要点速览

- 这套开源技能把风格、配色、字体和界面模式放进本地可搜索的数据里。
- 一次生成可以保存总规则、输出 CSS 变量，还能生成独立的 HTML 预览。同一目录也会写入 JSON 形式的令牌。
- 总规则管整站，页面规则只写例外。已有项目应沿用现有组件与语义变量。
- 第一次做可以只交给助手一张工单列表，先让筛选、空状态和移动端用上同一套规则。

## 一句「再好看点」，会养出几套按钮？

同一个项目，三个会话可能各做一版「主按钮」。第一版深蓝，第二版渐变，第三版又多了一种禁用灰。单看每张图都说得过去，拼起来就像三个产品。UI UX Pro Max 的价值在于，能把第一次选定的规则留成文件，之后改页面还能读回来。

![UI UX Pro Max Website 项目首页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/ui-website.png)

*图片来源：UI UX Pro Max GitHub 截图（取图日期），2026-12-06。*

项目的 Python 搜索脚本从其设计数据给出建议，能生成设计系统说明。编码助手负责结合现有代码，把文字变成实际布局与组件；想要结果稳定，要把真实任务和交互状态说在前头。「内部运维工单列表，值班员要用键盘筛出未处理项」比「做个高级感后台」更容易落地。

## 用一条命令拿到规则、预览和 CSS 变量

1. 在一个练习仓库里安装 CLI，或按项目 README 给 Claude Code 装插件。CLI 方案用 `npm install -g ui-ux-pro-max-cli`，进入练习仓库再执行 `uipro init --ai claude`。搜索脚本需要 Python 3。
2. 从仓库根目录运行下面的命令。样例取「内部运维工单」作产品描述，并用 Ops Desk 作项目名，方便产物独立存放。
3. 打开输出目录的 `preview.html`，先挑出背景、正文、主要动作和焦点四类语义角色。仓库已有对应变量时，把建议映射过去，保留组件原本的命名。

```bash
python3 .claude/skills/ui-ux-pro-max/scripts/search.py \
  "internal operations ticket dashboard" --design-system \
  --persist --preview --tokens css -p "Ops Desk"
```

| 产物 | 放什么 | 什么时候读 |
| --- | --- | --- |
| `MASTER.md` | 全局颜色、排版、间距和组件规则 | 新会话开始改界面时 |
| `preview.html` | 用浏览器直接打开的可视预览 | 选定视觉方案之前 |
| `tokens.css` | CSS 自定义属性 | 将语义角色接到项目主题时 |

加上 `--page` 可以写页面级规则。比如工单详情页容许更窄的正文区，工单列表仍沿用全局栅格。规则分层以后，表格页改动不会顺带把设置页的布局改掉。预览是方案展示，真正的状态联动还要在你的页面里跑起来。

![Northline Before 桌面运维面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/ui-before.png)

*图片来源：UI UX Pro Max 仓库链接的 Northline 原页（截图日期），2026-12-06。*

图中是项目 README 链接的演示原页。筛选和表格已经能工作，信息层级主要靠浏览器默认样式。下面的改版图保留同一批业务数据，用指标卡、状态颜色和更紧凑的间距重做视觉层次。

## 把第一张工单列表做完，再扩到第二页

先给助手一条窄任务。工单列表保留「未处理、处理中、完成」三个状态，桌面一行展示标题、状态和负责人；手机上优先显示标题与状态。沿用仓库现有 Badge、Button 和输入框，把新增样式约束在这个路由。

让助手用三条合成工单填满第一屏，其中一条标题故意很长，再加入一个空列表和一个加载中的场景。长标题会暴露中间列是否挤掉关键动作；空列表则能逼你决定，要把「清空筛选」还是「创建工单」摆到手边。两种空屏外观相似，用户眼下要做的事却不同。

![Northline After 应用设计系统后的桌面面板](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/ui-after.png)

*图片来源：UI UX Pro Max 仓库链接的 Northline 改版桌面视图（截图日期），2026-12-06。*

当页面变窄，优先消化表格里的次要信息。比如把负责人移进详情，给状态标签留出稳定的位置。平板宽度常是布局最尴尬的区间，侧栏已经吞掉一部分空间，列表仍有桌面版的列数。把宽度调到 768 像素，能更早看到拥挤从哪里开始。

![Northline After 改版后的移动界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/source/ui-after-mobile.png)

*图片来源：UI UX Pro Max 仓库链接的 Northline 改版窄视口（截图日期），2026-12-06。*

手机尺寸试着用较长的真实文案走完「筛选、打开、返回」三个动作。返回列表时筛选若丢了，视觉再统一也会让人来回点。焦点移动和状态切换跟组件行为有关，改配色只能处理其中一部分。可以让助手一次只交付这条工作流，再把能复用的约定写回总规则。

项目已有设计系统时，先允许助手挑选并引用现有变量，再列出缺的角色。这样新页面会继承当前主题的深浅模式，设计变更也有清楚的落点。默认生成文件存在时脚本会跳过，已有文件放着更稳；确有需要，再在独立分支里比较重生成的结果。

一句话，用 UI UX Pro Max 把选定的视觉规则落进仓库，下一个 AI 会话就能从团队的设计起跑线继续做。

## 来源

- [GitHub Trending Python 日榜](https://github.com/trending/python)
- [UI UX Pro Max 项目、安装与 CLI 用法](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
- [项目演示原页](https://skill-fixture-before.theroost.dev)
- [应用设计系统后的同一页面](https://ui-ux-pro-max-after.theroost.dev)
