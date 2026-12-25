---
title: "Crush 接入 Zed，1 段配置同屏改代码看差异"
date: "2026-12-25"
weekday: "星期五"
slug: "crush-acp-zed-workflow-2026-12-25"
category: "ai-tools-practice"
description: "用两个相同的词练习单行修改，在编辑器里分清权限、模型配置与文件差异。"
cover: "https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/covers/20261225-crush.png"
batch: "noon"
cover_style: "photorealistic-editorial"
---

# Crush 接入 Zed，1 段配置同屏改代码看差异

在终端里让 Crush 改一行代码，切回 Zed 查差异，再回终端解释哪一处改错了。现在，这段来回切窗口的过程可以省掉了。

Crush 1.2.0 加入 ACP 支持。把它接进 Zed 后，你可以在编辑器里开一条 Crush 会话，附上文件，边聊边看改动。

## 要点速览

- 北京时间 12 月 24 日晚发布的 1.2.0 首次支持 ACP。25 日清晨的 1.2.1 是补丁版，新增 cyberpunk 终端主题。
- Zed 负责会话界面，模型账号和凭据仍归 Crush 管。能否读取未保存的内容，取决于客户端。
- 下文按官方文档设计了一次单行改稿练习，编辑部未安装运行。--normal 不提供沙箱，也不保证每次调用工具都弹窗。

## 把终端助手请进侧栏

先想象一个常见的小改动。登录页上有两个“继续”，产品经理只想把提交按钮改成“继续注册”。你已经在编辑器里找到了文件，最方便的办法就是把它直接附到对话里。

![编辑器中的 Crush 外部助手会话](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-crush-crush-acp-official.png)

*图片来源：Charmbracelet，2026-12-24。*

这是 Charmbracelet 在 1.2.0 发布页放出的官方演示。图里展示了编辑器如何承接会话，下面的练习另用一个虚构文件，方便读者自己试。

ACP 全称 Agent Client Protocol。选择 Crush 后，Zed 启动 crush acp，双方通过标准输入和标准输出交换消息。

编辑器里每条 Crush 线程都对应当前项目的一次 Crush 会话。

这也解释了为什么 Zed 自带的助手能聊天，刚接进来的 Crush 却可能还要你登录。它有自己的模型配置，不能指望 Zed 的订阅和密钥自动跟过去。

| 你想做的事 | 从哪里开始 |
| --- | --- |
| 新开对话、附文件或图片 | Zed 的外部 Agent 线程 |
| 配置供应商、登录模型服务 | Crush |
| 确认文件最终改了几行 | 编辑器差异视图和本地 Git |

## 先找到 Zed 要启动的程序

1. 到 Crush 1.2.1 发布页展开 Assets，按系统和处理器架构选安装包。下载后用发布方提供的校验和或签名检查文件，再按对应平台说明安装。
2. 打开终端，运行 crush --version 确认版本。macOS 或 Linux 用户接着运行 command -v crush，把返回的完整路径留着。
3. 按所选模型服务的要求配置账号。需要交互登录时先运行 crush login，别把密钥写进接下来要复制的编辑器配置。

在 Zed 里打开 Agent Settings，进入 External Agents。

点 Add Agent，再选 Add Custom Agent。Zed 会打开设置文件，定位到 agent_servers。

![Zed 自定义外部助手的通用配置示例](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-crush-crush-zed-docs-shot.png)

*图片来源：Zed 官方文档。*

Zed 文档图里的 node 是通用示例。要启动 Crush，把下面的 JSON 合并到 settings.json。

已有其他助手时，只把名为 Crush 的那一项并进原来的 agent_servers，保留相邻项目之间的逗号。

{  
  "agent_servers": {  
    "Crush": {  
      "type": "custom",  
      "command": "crush",  
      "args": ["acp", "--normal"]  
    }  
  }  
}  

如果从桌面图标打开 Zed 后找不到程序，把 command 的值换成刚才记下的绝对路径。别把 acp 拼进文件名，它和 --normal 都属于 args。

--normal 会覆盖配置中默认跳过询问的模式。之前放行过的工具和具体命令的判定仍然有效。它既不锁住磁盘写入，也不承诺每一步都请你点确认。

用 JetBrains 的读者可以把同一段配置放到 ~/.jetbrains/acp.json，去掉 type 那一行，command 用可执行文件的完整路径。

## 给它两个“继续”，只许改一个

找一个没有私有代码和密钥的本地练习仓库。在根目录新建 demo-copy.txt，写入下面两行，保存后先由自己提交一次，让 Git 记住原样。

按钮：继续  
提示：继续即表示同意条款

一个从未被 Git 跟踪过的新文件，即使内容被整个重写，普通 git diff 也可能什么都不显示。

在 Zed 打开这个目录，新建线程时选 Crush，附上刚才保存的文件。下面是两轮可以直接发送的指令，编辑部未在本地运行 Crush 或 Zed。

**第一轮只读。**

> 只读取 demo-copy.txt，按原顺序逐行复述文件内容。不要修改文件，不要执行终端命令。找不到文件就停下，告诉我缺什么。

如果回显少了一行，先确认打开的是哪个目录，文件有没有保存。编辑器对未保存缓冲区、内置终端和上下文的支持有差异，第一轮尽量让双方读到同一份磁盘文件。

**第二轮改一处。**

> 只把 demo-copy.txt 第一行的“按钮：继续”替换为“按钮：继续注册”。保留第二行、编码和行尾格式，不改其他文件，不提交。

遇到权限请求，展开看路径和动作，只批准与这次编辑相符的调用。如果它要遍历别的目录或安装依赖，拒绝即可，这道练习用不到那些步骤。

先看 Zed 的差异视图。如果“提示”那行也变成了“继续注册即表示同意条款”，就抓到了一次多余的全局替换。再由自己在仓库根目录跑两条命令。

1. git status --short 列出工作区里还有哪些文件发生变化，包括未跟踪文件。
2. git diff -- demo-copy.txt 单看目标文件未暂存的变化，预期只出现第一行的一删一增。

如果文件已经暂存，改用 git diff --cached -- demo-copy.txt。两种差异都看过，再决定要不要保留改动。

## 线程开不起来，先分清卡在哪儿

连线程都建不了，先查路径。进了线程却无法调用模型，回到 Crush 查登录和供应商配置。要是进程刚启动就断开，在 Zed 命令面板运行 dev: open acp logs。

标准输出要留给协议消息。用启动脚本包了一层 Crush 的话，检查脚本有没有往这里打印欢迎语。日志留在本地，分享前删掉凭据、文件路径和项目内容。

![Crush 终端使用 cyberpunk 配色](https://raw.githubusercontent.com/wangcansunking/daily-report-images/master/20261225-crush-crush-cyberpunk-official.png)

*图片来源：Charmbracelet，2026-12-25。*

这张图展示的是 1.2.1 新加的终端主题。换好主题不代表 ACP 已经连上，图里的余额和耗时也与练习无关。

等你能在同一扇窗口里指出第二个“继续”为何该留下，再把这套做法用到真正的登录页上。

## 来源

- [Crush 1.2.0 发布说明](https://github.com/charmbracelet/crush/releases/tag/v1.2.0)
- [Crush 1.2.1 发布说明及下载](https://github.com/charmbracelet/crush/releases/tag/v1.2.1)
- [固定版本 CLI 文档](https://github.com/charmbracelet/crush/blob/v1.2.1/docs/reference/03-cli-reference.md#crush-acp)
- [Zed 外部助手与配置](https://zed.dev/docs/ai/external-agents#configuration-boundaries)
- [Crush 模型服务](https://crush.charm.land/providers/index)
- [Crush 权限设置](https://crush.charm.land/configuration/permissions)
