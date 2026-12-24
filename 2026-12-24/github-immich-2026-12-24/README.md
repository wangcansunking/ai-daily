---
title: "Immich 12.37 万星：在家备份，用本地 AI 搜图"
date: "2026-12-24"
weekday: "星期四"
slug: "github-immich-2026-12-24"
category: "github-trending"
description: "从手机选相册到恢复原件，讲清本地搜图需要多少内存，数据库和照片该怎么备份。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261224-immich.png"
batch: "noon"
cover_style: "magazine-collage"
---

# Immich 12.37 万星：在家备份，用本地 AI 搜图

记得照片里有顶黄帐篷，忘了哪年、在哪座山拍的。把手机相册搬回家里的服务器后，能不能直接搜“湖边的黄帐篷”？

在 GitHub 上有 12.37 万颗星的 Immich 支持这样搜图，不过要把它当家庭相册用，还得给原件和数据库各留一份备份。

## 要点速览

- Immich 排 GitHub TypeScript 日榜第 6、周榜第 14，未进全站两榜。星标不代表用户数，也解释不了热度成因。
- 最新正式版 v4.0.1 于 12 月 22 日发布；24 日清晨的 a88c60d 只是搜索修复，不是新发版。本文 README 配图是旧版界面示意，不是 v4.0.1 实测。
- 本地 AI 用于检索和整理，不生成内容，也不做聊天助手或 Agent。后台上传未必即时，部署也未必全程离线。
- 本文未安装 Immich，未测备份速度、检索准确率、多语言和人脸聚类效果。顺畅运行至少需 6 GB 内存，4 GB 可关机器学习。
- 手机上传不能替代 3-2-1 备份；恢复相册要有照片、视频原件和数据库备份。修改版支持远程网络交互时，AGPLv3 第 13 节要求向所有这类用户显著提供免费获取对应源码的途径。

## 一张照片进了谁的硬盘

12 月 24 日北京时间 06:58，immich-app/immich 有 123,753 颗星、8,058 次派生。项目主要用 TypeScript 编写。

| GitHub 趋势榜 | 名次 | 新增星标 |
| --- | --- | --- |
| TypeScript 日榜 | 第 6 | 151 |
| TypeScript 周榜 | 第 14 | 2,114 |

同一时点的全站日榜和周榜都没有它。星标数不能当装机量，更无从判断有多少人冲着 AI 来。

![Immich 仓库首页](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-github-repository.png)

*图片来源：GitHub。*

Immich 的用法很像家里摆了一台专门收照片的电脑。手机端选好要上传的相册，服务器收下原件。电脑打开网页就能翻时间线，手机也能浏览。

例如全家出去露营，两个人各自拍了几百张。可以各用自己的账号上传，把想给家人看的照片放进共享相册，工作截图留在个人图库里。

下图来自项目 README，展示的是旧版界面，并非 v4.0.1 实测。

![旧版网页与手机相册界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-immich-readme-main.png)

*图片来源：Immich 仓库 README，2024-03-22。*

后台什么时候传完，还要看手机系统给应用多少运行时间。回家连上 Wi-Fi 之后，挑当天最后拍的长视频，在电脑上打开并拖到片尾，比只看手机里的缩略图更有用。

## 先用一个小相册跑通

家里有台闲置小主机，可以先查内存。官方给出的顺畅运行门槛是至少 6 GB。只有 4 GB 也可关闭机器学习来运行，代价是用不上下面那套智能检索。

按官方 Docker Compose 指南，新装实例可以这样开始。

- 建一个独立目录，从同一版 Release 下载 docker-compose.yml 和 example.env，把后者存成 .env。
- 在 .env 中将 UPLOAD_LOCATION 指向媒体目录，DB_DATA_LOCATION 指向本机数据库目录。
- 数据库别放网络共享盘，给 DB_PASSWORD 设独立强密码。
- 在该目录执行 docker compose up -d。需要新版 Compose 插件，旧的 docker-compose 命令不受支持。
- 在可信局域网打开 http://服务器地址:2283，换成实际地址。首位注册者是管理员，先自己注册，再邀请家人。

手机填好服务器地址，先挑一个小相册。可以故意选几张相似的照片，混进一段视频和一张带字的路牌，后面试搜索时手里就有了已知答案。

老用户先别照抄新装步骤。北京时间 12 月 22 日 02:21 发布的 v4.0.1 已不支持 VectorChord v0.3，最低要求 v0.4。升级前先读 v4 迁移指南。

北京时间 24 日 05:50，主分支提交 a88c60d 修复了网页搜索结果仍显示已删除素材的问题，这不是新发版。

## 搜帐篷和搜路牌，用的是两种办法

照片从来没起过名字，搜“黄帐篷”靠什么？Immich 用 CLIP 把画面和搜索词分别转成一串数字，让意思接近的文字和图片在同一个空间里靠得更近。

服务器可以预先算好图库里每张照片的位置。查询时，PostgreSQL 的 VectorChord 扩展帮忙找出离搜索词近的那些照片。结果按相似程度挑选，颜色相近的天幕也可能混进来。

如果记得营地大门上写的几个字，试试 OCR。它找的是画面里识别出来的文字。同行的朋友反复出镜，还可以用人脸识别和聚类缩小范围。

![Advanced Search 人物、Context 与 OCR 筛选示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-docs-advanced-search.webp)

*图片来源：Immich 搜索文档，2026-01-25。*

上图是官方筛选示例。可以先按人物筛，再用 Context 找帐篷。搜不到时去掉人物条件重试，免得漏掉朋友背对镜头的那一张。

这些模型在本地负责整理和检索，既不生成照片，也不充当聊天助手或 Agent。首次下载模型等环节仍可能联网，具体取决于部署方式。

本文未安装 Immich，备份速度、检索准确率、不同语言的效果和人脸分组表现都未经实测。

## 硬盘坏了，哪份备份能救回照片

想象一下，周日晚上备份数据库，周一早上才复制照片。中间新传的几张照片可能没有对应记录，但至少原件还在。

把顺序颠倒，数据库里可能多出一条记录，指向一段从未复制过去的视频。官方建议备份期间暂停写入。做不到时，先备数据库，再备文件系统。

- 手机上传解决的是把素材送回家。清空手机后，服务器可能成了唯一一份。
- 媒体备份保住原图和视频。把数据库导出文件解压，找不回孩子第一次骑车的录像。
- 数据库备份保住文件与账号、相册等信息之间的关系。只拷照片目录，也还原不了一家人整理好的相册。

按项目建议做 3-2-1 备份，保留三份数据，分放在两种介质上，至少一份放在异地。找个空环境恢复一次，试着从共享相册打开原视频。

还有一条留给改代码的人。AGPLv3 第 13 节要求，修改程序后，若该版本支持网络交互，须向所有通过网络远程交互的用户显著提供免费取得对应源码的途径。

等你能从另一块盘恢复出那张黄帐篷的原图，再考虑腾空手机。

## 来源

- [Immich 仓库](https://github.com/immich-app/immich)
- [TypeScript 日榜](https://github.com/trending/typescript?since=daily)
- [TypeScript 周榜](https://github.com/trending/typescript?since=weekly)
- [v4.0.1 发行说明](https://github.com/immich-app/immich/releases/tag/v4.0.1)
- [搜索修复提交](https://github.com/immich-app/immich/commit/a88c60d46e8140536407656fd89468d0e66c9266)
- [v4 迁移指南](https://immich.app/blog/v4-migration)
- [Docker Compose 安装](https://docs.immich.app/install/docker-compose)
- [快速开始](https://docs.immich.app/overview/quick-start)
- [系统要求](https://docs.immich.app/install/requirements)
- [搜索](https://docs.immich.app/features/searching/)
- [备份与恢复](https://docs.immich.app/administration/backup-and-restore/)
- [AGPLv3 第 13 节](https://github.com/immich-app/immich/blob/main/LICENSE)
