---
title: 术语
description: Quilt 中使用的词语的含义，例如中枢、节点、默认代理、终端桥接、HighFive 等。
---

# 术语

Quilt 在每台设备上把代理工作的各个地方（节点）汇集到一个中枢上，并把中枢彼此相连。画面名称在所有语言中都保持英文，只有设置和安装向导以画面语言显示。本表第二栏写出画面上的英文名称，在设置的搜索中也能用它查找。

| 词语 | 画面 | 含义 |
|---|---|---|
| 中枢 | hub | 每台设备运行一个的后台服务。启动代理会话、传递工作、留下记录，并与其他中枢相连 |
| 节点 | node | 代理与其他部分隔离开来工作的地方。本机上的文件夹、容器、虚拟机、其他机器、文档文件夹、只读服务器。画面中节点的集合称为 Nodes |
| 默认代理 | default agent | 不属于节点的中枢自己的会话（`claude.main`、`codex.main`、`antigravity.main`）。始终在线并接收工作，由第一条消息启动。画面中以 `claude-1` 这样的名称显示 |
| 会话 | session | 代理会话（中枢运行的 Claude Code、Codex、Antigravity）、shell 会话（一个轮次就是一条命令，输出就是答复），以及人在终端中使用的对话 |
| 控制台 | console | 查看和操作中枢的应用。Mac 和 Linux 应用、手机应用、浏览器使用相同的画面 |
| 设备 | device | 从别处查看和操作中枢的画面。手机，以及不装中枢、只运行应用的电脑。用连接码接入 |
| Inbox | Inbox | 汇集需要人亲手处理事项的地方：审批、提问、提议、收到的工作、通知 |
| 审批 | approval | 由人允许或拒绝代理想做的事。出现在 Inbox 中 |
| 审批规则 | Node approval rules | 为代理的每次调用决定 allow、ask 或 deny 的规则表 |
| 交接 | handoff | 会话把工作托付给另一个会话。接收方带着结果将其结束。与发送（send）、提问（ask）一起，是传递工作的三种方式 |
| 终端桥接 | terminal bridge | 人在终端中启动的代理接入中枢的位置（`term.<文件夹>`）。请求从这里经过，读取并回答的是该终端中的代理 |
| 保管进程 | quilt-term | 持有应用内终端的进程。即使重启应用或中枢，也能让终端继续运行 |
| HighFive | HighFive | 中枢的一种模式，在你不在时，于设定的范围、自由度和时间内代为回答审批和提问 |
| 任务 | Jobs | 按设定的计划或 Webhook 发送提示词或运行流程 |
| 流程 | Flows | 用步骤把代理、人、代码和请求连接起来的图（Beta）。获批的版本可以共享给已连接的中枢 |
| 分工 | work split | 终端中的代理（构建者）把工作分给多个终端的分配方案。要由人确认并点击 Run 才会发出 |
| 构建者 | builder | 提交分工分配方案的终端代理 |
| 续接 | Terminal continuity | 把对话已满的代理连同交接文件一起转入新对话。在终端中，由人或 HighFive 决定是否采纳提议 |
| 邮件提醒 | New hub mail | 空闲终端的邮箱中有邮件时，中枢向终端输入一行来提醒 |
| 文档集 | collection | Documents 中文档的集合。是指定的文件夹，或上传的文件 |
| 辅助模型 | Helper model | 为流程、HighFive 指令和 Explain 写草稿的模型。不做任何决定 |
| 模型服务器节点 | model server | 放置一台 LM Studio、Ollama 或 SGLang 服务器的节点。代理节点和默认代理用它的模型代替账户工作（[本地模型](local-models.md)） |
| 技能与插件 | Skills and plugins | 代理已安装的插件、市场和技能。只有人能应用，代理只能提议 |
| 连接码 | connection code | 用于连接设备或中枢的一次性代码。在 10 分钟内只能使用一次 |
| 连接卡片 | connection card | 显示已连接中枢以及各方向许可的卡片。位于 `<中枢> settings › Incoming: connected here` |
| Full trust | Full trust, both ways | 互相打开对方的画面和终端、发送的工作立即执行的中枢连接 |
| Send work | Send work, ask first | 只互相交出工作，这些工作在对方放行之前一直等待的中枢连接 |
| 只读节点 | Read-only | 只发送自身环境的 Linux 服务器。中枢不会在那里打开任何东西 |
| hubctl | hubctl | 在终端中操作中枢的命令 |
| 中枢的主目录 | `~/.quilt` | 存放中枢使用的设置、令牌和记录的文件夹 |
