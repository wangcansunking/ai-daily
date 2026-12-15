---
title: "YouTube Skill日增175星，定位流失点"
date: "2026-12-15"
weekday: "星期二"
slug: "yt-skill"
category: "github-trending"
description: "用 11 个模拟采样点和 3 条字幕跑两个脚本，找到留存骤降的区间和不该剪掉的空白。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261215-yt-skill.png"
batch: "noon"
cover_style: "magazine-collage"
---

# YouTube Skill日增175星，定位流失点

一条两分钟的教程，观众听到哪句话开始走？把留存表和字幕一起交给一个 Python 脚本，它在第 48 秒旁边贴出了这句台词，“我先介绍一下软件的历史。”

这是我们用模拟数据跑出的结果。12 月 15 日，YouTube Agent Skill 登上 GitHub Python 日榜第 11，累计 10,089 星，当天新增 175 星，仓库里有 11 个 Claude 技能和 6 个能单独跑的脚本。

## 要点速览

- 只想找剪辑点，有 Python 3、字幕和留存表就能动手，无需连接频道。
- 这组样例里，留存从 87% 跌到 69%，第 48 秒是下降区间的起点。
- 字幕脚本还找出两段空档，合计建议剪掉 8.10 秒。真剪之前，得先听声音。

## 一张曲线图上缺的那句台词

打开 YouTube Studio，进入内容列表，选一条视频。很多人会先去看平均观看时长，发现两分钟的视频大家只看了一半，回到剪辑软件，还是不知道从哪儿下刀。

![在频道内容列表选择视频](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-youtube-1.png)

*图片来源：YouTube 帮助中心 Studio 留存演示，在频道内容列表选择视频，2026-12-15 查阅。*

点进单条视频的分析页，找到观众留存的关键时刻。这里能看到开头有没有留住人，哪些地方出现突起，哪些地方突然下滑。选同一条片子的字幕和数据，别把发布前的粗剪字幕拿来配成片。

![单条视频的数据分析页面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-youtube-2.png)

*图片来源：YouTube 帮助中心 Studio 留存演示，单条视频的数据分析页面，2026-12-15 查阅。*

平常要把曲线拖到低谷，记一下时间，切回播放器，再把进度条往回挪几秒。片子长一点，来回跳五六次，前面几处说了什么就记混了。

这个仓库里最有用的一对工具，恰好接上了这两个窗口。retention.py 读留存曲线，deadair.py 能读带时间戳的台词。前者直接借用后者的字幕解析功能，把两份材料拼起来。

## 11 个采样点，跑出第一个剪辑点

在终端执行 `git clone https://github.com/Jakeschincariol/youtube-agent-skill.git`，然后 `cd youtube-agent-skill`。只跑下面两个脚本，可以先把 Claude 放在一边。

在仓库根目录新建 demo.csv。第一行写 `position,retention`，下面每行两个数，用英文逗号分隔。左列是视频进度百分比，右列是仍在观看的百分比。

- 左列从 0 写到 100，每行递增 10，一共 11 行数据。
- 右列依次填 100、94、91、89、87、69、67、64、62、61、60。
- 另存一份 UTF-8 编码的 demo.srt，写入下面三条字幕。每条按序号、时间范围、台词分三行，条目之间空一行。

| 序号 | 起止秒数 | 字幕 |
| --- | --- | --- |
| 1 | 42 到 46 | 先听导出的声音。 |
| 2 | 47 到 52 | 我先介绍一下软件的历史。 |
| 3 | 60 到 65 | 现在打开时间线。 |

第一条的时间行写作 `00:00:42,000 --> 00:00:46,000`。最后一条跨过了一分钟，起点要写成 `00:01:00,000`。剩下的画面故意不放字幕，方便观察脚本怎样处理空白。

运行 `python3 skills/yt-retention/retention.py demo.csv --duration 120 --transcript demo.srt`，这里的 120 是完整视频的秒数。

输出里先出现 HOOK LEAK，开头损失为 9 个百分点。往下找 CLIFFS，排在第一行的是 48 秒，下降 18 个百分点。两句字幕并排出现，先听结果，紧接着讲软件史。

![关键时刻报告中的开场留存区间](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-youtube-3.png)

*图片来源：YouTube 帮助中心 Studio 留存演示，关键时刻报告中的开场留存区间，2026-12-15 查阅。*

这时就能写出一个具体的改法。保留试听，把历史介绍挪到片尾，让观众听完效果马上看到时间线。至于改完能不能留住更多人，要等下一次真实数据。

## 第 48 秒，算法有多肯定

从 40% 到 50%，两分钟的片子走过了 12 秒。脚本把前一个采样点换算成时间，得到 48 秒，再抓取与它前后各 4 秒有交集的字幕，最多截取 140 个字符。

这意味着第 55 秒才出现的弹窗，也有可能是问题所在。因为它离起点太远，即便配了字幕，也可能没被这行输出带出来。

![低谷标记与视频时间轴](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/inline/20261215-youtube-4.png)

*图片来源：YouTube 帮助中心 Studio 留存演示，低谷标记与视频时间轴，2026-12-15 查阅。*

YouTube 对低谷的解释包括跳过和离开。教程里有一段漫长的安装过程，有人直接拖到结果页，很合理。回放时最好拉到第 60 秒，把整段画面和声音听完再决定。

还有个容易踩中的坑。脚本发现横轴最大值不超过 100.5，就按百分比处理。一条 60 秒的短片，如果左列直接写秒数，程序也会把它当成百分比。

对这种短片，先把秒数除以总时长再乘 100，传入真实的 `--duration`。省掉这个参数，百分比模式下开头只取前 10%，也无法把下降位置对到字幕。

## 字幕空了 8 秒，真的能全剪吗

接着运行 `python3 skills/yt-edit/deadair.py demo.srt`。程序找出两段字幕间隔，分别长 1 秒和 8 秒，按默认设置给出 0.55 秒和 7.55 秒的建议剪除量。

仔细看输出，它把输入长度写成了 65 秒。原因很简单，最后一条字幕就停在那里。脚本读不到后面还有 55 秒画面，也听不见第 52 秒起放的究竟是音乐、样音还是静音。

如果这 8 秒正好留给观众听降噪前后的差别，剪掉它，整条教程就失去了最有说服力的部分。更好的做法是加一行提示，让人知道下一段会切到处理后的声音。

想让 Claude 接着改稿，可以把需要的技能目录复制到项目的 `.claude/skills/`，再用 `/yt-edit` 整理剪辑建议。明确告诉它哪些是试听段、哪些是操作等待，保留原始时间码。

成片仍由创作者上传。这个项目最值得留下的产物，是一张附着原话、能让剪辑师直接跳回现场的时间表。

## 来源

- [GitHub Python 日榜](https://github.com/trending/python?since=daily)
- [项目说明与安装方法](https://github.com/Jakeschincariol/youtube-agent-skill)
- [留存分析脚本](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/skills/yt-retention/retention.py)
- [字幕剪辑脚本](https://github.com/Jakeschincariol/youtube-agent-skill/blob/main/skills/yt-edit/deadair.py)
- [YouTube 帮助中心的留存图解](https://support.google.com/youtube/answer/9314415?hl=en)
