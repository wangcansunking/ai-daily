---
title: "双击右侧 ⌘，Raycast Agents 照稿改按钮"
date: "2026-12-19"
weekday: "星期六"
slug: "raycast-agents-screen-to-diff-2026-12-19"
category: "ai-tools-practice"
description: "用一张价格卡练习窗口抓取、限定样式范围和阅读代码差异，避开 30 秒后另开会话的坑。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261219-raycast.png"
batch: "noon"
cover_style: "magazine-collage"
---

# 双击右侧 ⌘，Raycast Agents 照稿改按钮

假设设计师发来一张价格卡片，只想把「选择专业版」的按钮底色换成深紫色，再把按钮四角收一点。你把整张图交给 AI，结果它连旁边免费版的按钮也一起改了。

## 要点速览

- Raycast Agents 是独立的 Mac 应用。双击右侧 ⌘ 只把当前窗口附到对话里，检查后还要另行发送。
- 应用已在前台或离开不足 30 秒，抓取仍沿用当前会话。在后台满 30 秒就会新开会话，记得选好目录。想留在指定会话，可用该会话内的 Add。
- Ask 会对未预批的修改询问。已获批的修改和只读操作（含应用判定安全的命令）可不弹窗。按 ⇧⌘D 打开 Changes。只改一张卡片，也要留意共用样式牵连了谁。
- 本次在 Linux 环境查阅官方资料，未在 Mac 上安装或实测。练习由编辑设计。请用脱敏示例和本地练习仓库。

## 先留一张不该变的卡片

Raycast 在 12 月 17 日的公告里展示了一个价格卡片的例子。左边是设计参考，右边是代码改动。

![Raycast Agents 设计参考与代码差异并排显示](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-raycast-chat.png)

*图片来源：Raycast 官方博客，2026-12-17。*

本次在 Linux 环境查阅官方资料，未在 Mac 上安装或实测。下文的色号、圆角和免费版保持不变的要求，都是编辑为练习设定的。

试这个功能，挑一个有两档套餐的演示页就够了。让「免费版」和「专业版」并排放，按钮一开始都用灰色。练习结束时，免费版应该和原来一模一样。

如果两个按钮共用同一条样式，AI 可能只动两行，就把两个按钮一起染成紫色。只给它看专业版那一张卡片，连你自己都容易漏掉这个问题。

先按仓库说明启动本地预览，记下页面地址。把浏览器调到两张卡片能并排显示的宽度，留一张改前截图，最好连卡片边缘和旁边的按钮也一起截进去。

再准备一份没有客户信息的设计稿。为了方便练习，假设设计师已标明专业版主按钮底色为 `#5B21B6`，圆角为 `8px`。这两个数值是你交给模型的要求，别让它隔着截图猜。

## 把会话开在正确的文件夹里

Raycast Agents 首版单独下载，和原有的 Launcher 分开。按 Quickstart 的要求，需要一台搭载苹果芯片、运行 macOS 26 或更高版本的 Mac。

![Raycast Agents 官网介绍已有订阅接入和工具选项](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-raycast-plans.png)

*图片来源：Raycast Agents 官网。*

应用本身不要求订阅 Raycast。先登录 Raycast 账号，再用已有的 Claude 或 ChatGPT 订阅账号登录 Claude Code 或 Codex CLI，Raycast Agents 会接上对应服务。模型用量仍受上游套餐约束。

- 在演示仓库里运行 `git status --short`。如果还有上次练习留下的修改，先另找干净副本，别把几轮改动混在一起。
- 按 ⌘N 新建会话，在输入框上方点 Choose Folder…，选中刚才启动预览的那份仓库。
- 打开输入框里的权限选择器，切到 Ask。也可以输入 `/permissions` 找到它。

Ask 会在尚未获批的修改前询问。已获批的修改和只读操作（包括应用认定安全的命令）都可能不弹窗就直接运行。碰到符合预期的写入请求，点 Allow 批准这一次就够了。

![Raycast Agents 官网价格卡演示中的设计附件与样式改动](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-raycast-screen.png)

*图片来源：Raycast Agents 官网。*

官网这张图只展示设计附件和代码差异。官方配图还展示了部分协作界面，没展示本练习的权限选择、只改专业版按钮的过程或页面渲染后的验收结果。

## 双击右侧 ⌘，先别急着发

切回设计窗口，点一下要参考的画板，让它成为当前窗口。默认连按两下键盘右边的 ⌘，Raycast Agents 会回到前台，输入框里多出一张附件卡。此时只附上了窗口，消息还得另行发送。

有个容易忽略的 30 秒规则。按手册说明，Raycast Agents 已在前台，或你离开它还不到 30 秒，抓取会回到原会话。如果应用仍在后台，满 30 秒再按就会另开会话。别忘了重新选目录。

如果你花了几分钟才找到设计稿，可以先让它留在最前面，切回已经选好目录的会话，在 Add 菜单里点 Screen Awareness。它会抓取切换前的那个应用。

点开附件卡，先认窗口标题，再读 Capture Type 和 Included。抓取范围取决于系统授权和当前应用。

| 卡片显示 | 意味着什么 | 这次练习怎么做 |
| --- | --- | --- |
| Screenshot + App Content | 有截图和可读内容 | 展开确认没有私密信息 |
| App Content | 有内容，缺少画面 | 到设置检查屏幕录制权限 |
| Window Metadata | 只拿到窗口信息 | 回到设计窗口重新抓取 |

这里的「内容」可能包括可访问文本、你选中的文字，甚至正停着光标的输入框里的值。别开着含密钥的终端试快捷键，也别把真实客户稿和生产仓库拿来练手。

到 Settings → Screen Awareness 可以检查辅助功能和屏幕录制授权。若双击后跳出来的是原来的 Raycast 命令，给其中一个应用换个快捷键，避免冲突。

## 给 AI 的两段话

把示例里的组件名换成项目实际名称。若设计稿没有明确色值，先向设计师要标注，或让模型找出仓库已有的近似颜色供你选。

「参照附件，只改 PricingCard 里专业版主按钮的默认底色和圆角，分别用 #5B21B6 和 8px。免费版保持原样。优先沿用组件现有的套餐区分方式。」

「不要改全局按钮、文案、点击逻辑或依赖，不提交、不推送。如果只能改共享样式，先停下来告诉我哪些页面会受影响。」

收到写入请求，先读文件路径。如果对方要动全站主题文件，拒绝这一次，再补一句「请先找专业版已经在用的局部选择器」。项目里可能根本没有这样的选择器，允许它回来提问。

## 在 Changes 里找到那条共享样式

按 ⇧⌘D 打开 Changes，顶部切到 Uncommitted。Last Turn 只包括最近一轮。中途如果补过一句要求，切到全部未提交改动，才能把前一次动过的文件也带上。

先扫文件名，再读红绿行上面的选择器。假如变的是通用的 `.button`，就往回找哪些组件用了它。即使只改了一处文件，也可能影响结账页。

回到预览地址，在原来宽度刷新页面。让两张卡片同屏，比较免费版有没有变色。再把窗口收窄，用 Tab 移动焦点，确认键盘用户还能分辨当前选中的按钮。

若代码里明明写着 8px，页面上仍像胶囊，选中按钮，去浏览器开发者工具的 Computed 里搜 `border-radius`。展开生效的规则，往往比再发一句「还不够像」更有用。

![Raycast Agents 早期试用的共享项目界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261219-raycast-team.png)

*图片来源：Raycast 官方博客，2026-12-17。*

官方还展示了共享项目，发布公告称这部分仍在早期试用。个人练习在本地就能完成，不需要把仓库交给团队。

下一次给 AI 递设计稿，记得把那张不能变的免费版也留在画面里。

## 来源

- [Raycast 发布公告](https://www.raycast.com/blog/introducing-raycast-agents)
- [Raycast Agents 官网演示](https://www.raycast.com/agents)
- [Quickstart 安装与登录](https://manual.raycast.com/agents/quickstart)
- [Screen Awareness 抓取范围与权限](https://manual.raycast.com/agents/screen-awareness)
- [权限模式](https://manual.raycast.com/agents/permissions)
- [Coding 与 Changes 视图](https://manual.raycast.com/agents/coding)
