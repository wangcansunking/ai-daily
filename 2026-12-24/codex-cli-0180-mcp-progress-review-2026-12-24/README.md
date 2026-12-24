---
title: "Codex CLI 新招，3 步追踪 MCP 任务再审代码"
date: "2026-12-24"
weekday: "星期四"
slug: "codex-cli-0180-mcp-progress-review-2026-12-24"
category: "ai-tools-practice"
description: "用只读工单示例提取 JSONL 进度，改完代码再单独审查未提交的差异。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261224-codex.png"
batch: "noon"
cover_style: "conceptual-3d"
---

# Codex CLI 新招，3 步追踪 MCP 任务再审代码

让 Codex 去工单系统翻一份旧归档，终端安静了好一阵。再发一次，怕后台多跑一份任务。继续等，又不知道工具有没有接到请求。

12 月 23 日发布的 Codex CLI 0.180.0 能跟踪部分 MCP 长任务。服务端交回任务编号后，终端可以显示状态，脚本也有机会读到进度消息。

## 要点速览

- 只有双方协商支持 MCP Tasks、工具又返回任务 ID，才有这条跟踪路径。进度消息未必有百分比或预计结束时间。
- 本地 exec 和 review 可以分别指定推理强度、回答详略和推理摘要。调高强度不保证更准或更省。
- 本地只读沙箱和内置搜索开关都不能隔离远端服务。自动审批也代替不了人工复核。
- 本文未安装或运行 0.180.0。以下是按官方文档设计的练习，配图均为官方背景资料，没有本版实测数据。

## 给归档工具一张虚构的工单

假设客服报了一个问题，导出订单时少了最后一天的数据。开发者想知道以前有没有人报过同样的错，先用测试工单 DEMO-123 走一遍流程。

![CLI 旧版界面](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-codex-cli-splash.png)

*图片来源：OpenAI Codex 仓库。*

这是官方 CLI 旧版界面，画面里是 v0.172.0，计时数字不能用来比较新版速度。准备一个独立的测试 Git 仓库，在终端依次运行下面两行。

    codex --version
    codex mcp list

第一行确认当前调用的版本，第二行列出已配置的 MCP 服务。再进交互界面输入 /mcp，找出团队授权的只读归档工具，记下它的实际名称。

MCP 让客户端能调用外部工具。下图用查询工单举例，客户端把请求交给 MCP 服务，后者再向业务系统取数据。能读哪些项目、能不能改状态，取决于后两层给的权限。

![MCP 工单请求示意](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-codex-mcp-request.webp)

*图片来源：OpenAI MCP 文档。*

先让管理员给测试账号开只读权限，只连接需要的服务。把下面提示里的“只读归档工具”换成真实工具名。准备好 jq，并确认主目录允许保存这份测试日志且位于仓库之外。

## 第一步，只读工单，日志存在仓库外

在 Bash 里先执行第一行，成功后再跑下一条。mktemp 每次新建一个文件，免得第二次练习把第一次的记录冲掉。

    log=$(mktemp "$HOME/codex-demo.XXXXXX") || echo "创建失败，请停止"
    codex exec --sandbox read-only --effort medium \
      --verbosity low --reasoning-summary concise \
      --web-search disabled --json \
      '仅用只读归档工具汇总合成工单 DEMO-123，列出编号、状态和缺失信息。不要修改文件或工单。' > "$log"

这里由外层 Shell 写日志。read-only 约束本地沙箱，disabled 关掉内置网页搜索。MCP 连接仍在，远端服务照样可能联网，提示里写一句“不要修改”也收不回写权限。

| 本次参数 | 控制对象 | 示例取值 |
| --- | --- | --- |
| --effort | 推理强度 | medium |
| --verbosity | 回答详略 | low |
| --reasoning-summary | 推理摘要 | concise |

归档时只想读几行结论，可以把回答调短。摘要选项控制的是推理摘要，拿不到完整思维链。等到审查代码时，再单独改那一次调用的强度。

这几项开关对应的上游改动在 12 月 16 日合并，进度显示相关改动在 18 日合并。正式版发布于北京时间 23 日 09:47。

## 第二步，抽出工具发回的消息

交互模式下可以留意当前工具行。上面的脚本把标准输出重定向到了文件，屏幕上安静很正常。等命令返回后，在同一个终端运行这一行。

    jq -c 'select(.type == "item.updated" and .item.progress != null) | {id: .item.id, progress: .item.progress}' "$log"

JSONL 每行是一条事件。这里挑出带 progress 的更新，保留条目 ID，方便把同一次调用的消息放在一起读。别把条目 ID 直接当作工单号或服务端任务 ID。

假如一条消息只说“正在读取归档”，你还不知道一共有多少页，也没法算出还要等多久。筛选后一个字都没有，可以沿着下面几条线索往回找。

- 先用 less "$log" 读原始事件。普通工具可能直接交回结果，根本没走 Tasks。
- 问服务维护者，双方是否协商了 Tasks，这次调用有没有拿到任务 ID。服务列表里有名字，只能证明做过配置。
- 若工具在等输入，先补齐必要信息。遇到鉴权失败或超时，先查权限和后台任务记录，避免重复提交。

日志可能包含提示、回复和工单正文。只在获准的位置阅读，按团队规则清理，别把整份文件贴到公开 issue。

![Codex 桌面版背景图](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-codex-app-parallel-threads.webp)

*图片来源：OpenAI Changelog，2026-02-02。*

上图是 Codex 桌面版背景图。CLI 的交互界面也能在当前轮运行时用 /new 开新会话，按名称或 ID 恢复线程，或打开设置。单输 /resume 想从列表里挑，还得等这一轮结束。

## 第三步，把改动交给另一条命令

回到那张少了一天数据的工单。假设归档只写“月底导出缺记录”，没交代时区。此时最有用的输出恰恰是“缺时区”，直接把结束日期加一天可能又多算一批订单。

请同事补一个带时区的样例，分别放入月底最后一分钟和次月零点的订单。明确哪一条该出现在报表里，再由开发者写回归测试、改查询条件。

    git status --short
    codex --sandbox read-only review --effort high --uncommitted

先扫一眼文件清单。--uncommitted 会把暂存、未暂存和未跟踪的改动都算进去，不能再搭配 --base、--commit 或自定义审查提示。

![GitHub 集成示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261224-codex-github-review.png)

*图片来源：OpenAI Changelog，2025-10-22。*

图中是 GitHub 上的 @Codex 集成，和刚才本地运行的 review 入口不同。high 只对这次审查生效，不保证找全问题或降低成本。

即便某些会话可以自动处理工具调用的审批请求，负责人仍要回到具体文件，跑一遍那两笔订单的测试，再决定是否合并。

进度消息能告诉你归档查到了哪一步，月底那笔订单该不该出现，得由业务规则和测试来回答。

## 来源

- [OpenAI 0.180.0 发行说明及完整变更列表](https://learn.chatgpt.com/docs/changelog#github-release-493867928)
- [0.180.0 审查参数源码](https://raw.githubusercontent.com/openai/codex/rust-v0.180.0/codex-rs/exec/src/cli.rs)
- [命令参考](https://learn.chatgpt.com/docs/developer-commands?surface=cli)
- [MCP 文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
