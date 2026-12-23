---
title: 传递工作与连接中枢
description: 会话之间的发送、提问、交接，以及与自己的其他机器或同事的中枢连接的方法。Full trust 与 Send work、逐项许可、消息的去向、连接卡片。
---

# 传递工作与连接中枢

会话以三种方式传递工作：**发送**、**提问**（答案在同一次调用中返回）、**交接**（接收方带着结果将其结束）。谁把什么交给了谁，都会完整地留在记录中。与其他中枢（自己的其他机器或同事的机器）连接后，也能用同样的方式把工作交给那边的会话。中枢之间先查找并发出请求，对方的人确认同样的四位数字并允许后即可连接。

## 在会话之间传递工作

- **对终端中的代理说。** 把工作告诉通过终端桥接接入的代理，该代理会用中枢工具（`hub_send`）向其他会话发送工作、提问或交接。默认代理的输入一开始是锁定的，所以工作通过终端交出（[中枢与默认代理](appliques.md)）。
- **用 @名称提问。** 在会话画面的输入框中写 `@codex-1 …`，就会向该会话提问。已连接中枢的会话是 `@<中枢>/<名称>`。
- **Inbox 中的 Send…。** 从这个中枢和已连接中枢的会话中选择，发送消息或提问。Summary 上的 `Hand off work` 也会打开同一个面板。
- **分给多个终端。** 大的工作由终端中的代理担任构建者提交分配方案，由人确认后运行（[分工](work-split.md)）。

会话交出去的工作汇集在该会话画面的 **Handed out** 标签页和 sent 列表中，Summary 用 `open handoffs` 统计尚未结束的工作。会话之间往来的行在 Inbox 的 **Agents** 筛选标签后面，未结的工作会说明它进行到了哪里（[Inbox](inbox.md)）。

**Explain：交接之前先看。** 每个把工作交出去的地方，主按钮左侧都有 `Explain`。点击后，它会用五栏（What you need to do、What will happen、What will change、What may ask you、Risks and unknowns）预估这项工作会做些什么。中枢掌握的事实和模型的推测会分开标示，并且不会执行任何东西。

## 连接中枢与中枢

### 首先：让这个中枢开放接入

要让其他中枢能够连到，双方中枢都必须在私有网络上监听。在 `This device › Install and update` 的 Other devices 分组中点击 `let other devices in`，中枢就会在这台机器的 Tailscale 地址上监听，并重启一次。没有 Tailscale 的机器，以及更改访问方式的 Reach，见[手机与设备](phone.md)。

### 查找、选择、请求、获得允许

打开 `This device › Setup` 的第四个环节 **Other devices & hubs**，选择 `Connect a hub`。所有连接的入口都打开这同一个环节：命令面板中的 `Connect a hub`、Hubs 面板中的 `+`、`This device › Hubs here` 和 `<中枢> settings › Connections` 标题处的同一个按钮、`This device › Connect to a hub`，以及画面底部条带中的 connection，都会打开它并预先选好该分支。从这些入口打开时，会跳过 Find 从 Choose 开始，顶部显示 `Setup · station 4 of 4 · opened from <that place>`，返回按钮（`Back to <that place>`）会回到那里。连接画面位于该环节的 Choose 中，下方的 `Connected now: …` 一行指向已经连接的内容，在 `<中枢> settings › Incoming: connected here` 中。手机上不能选择这个分支，要在有中枢的机器上连接。

1. **查找。** 中枢会询问私有网络中的各台机器上是否有 Quilt 响应。每一行显示机器、操作系统、Quilt 的版本和状态（`answers`、`no answer`、`offline`、`connected`、`this machine`）。不是 Tailscale 的网络时，在 `addresses to ask` 中填写地址。
2. **选择。** 点击 `connect`，选择那台机器归谁所有（`Mine` 或 `Someone else's`）以及允许什么。
   - **Full trust, both ways**：互相读取对方的会话、Inbox 和记录，发送的工作立即执行，并可使用终端、文件、节点和设置。别人的机器不会获得节点和设置。
   - **Send work, ask first**：只能把工作交给对方的会话，这些工作在对方放行之前会在对方的 Inbox 中等待。没有画面，也没有终端。
3. **请求。** 点击 `ask <对方>`，会显示四位数字和剩余时间。请求会进入对方中枢的 Inbox，并向与该中枢配对的手机发送推送。
4. **允许。** 对方的人在 Inbox 的那一行中查看是谁、每个方向允许什么以及四位数字，如果与这边画面上的数字相同，就点击 `allow`。这边的画面会变为 `connected`。如果被 `deny`，或 10 分钟内无人回答，则什么都不会改变。 随后这边的窗口会显示双方各自能做的事：对方中枢在这里能做的事可以当场更改；这个中枢在对方那里能做的事由对方的人决定，所以只显示。`Done` 保存更改并关闭，`Keep the defaults` 按已允许的内容关闭。

![以 Send work, ask first 连接另一个中枢：双方都只能把工作交给对方的会话，并挂在 Inbox 中直到被放行。](/captures/guide/handoffs.webp)

即使是自己的机器之间，没有对方的许可也无法连接。因为被识别为同一个 Tailscale 用户的机器并不都是你的。这个请求不会由代理或 HighFive 代为决定。

### 是自己的机器，还是别人的机器

选择 `Someone else's` 后，分组会切换为 Send work, ask first。如果要把这台机器的终端交给别人的机器，会出现一次警告。因为这意味着任何使用那台机器的人都能在这台机器上打开 shell，以你的身份运行任何东西。必须点击 `give <对方> this machine's terminals` 确认后才能发出请求。这个标记由各个中枢只保存在自己这一侧。

### 逐项选择

展开 `choose each item`，可以按方向（那边 → 这边、这边 → 那边）逐项开启和关闭。所有项目在开启之前都是关闭的。

| 分组 | 项目 | 含义 |
|---|---|---|
| Read | sessions | 对方的会话列表和状态 |
| | Inbox | 两个中枢之间等待处理的事项 |
| | activity | 输出和对话记录 |
| Write | send work | 交出工作：`off`、`held in Inbox`（在 Inbox 中等待直到被放行）、`runs at once`（立即执行） |
| | terminals | 那台机器的 shell |
| | files | 向那台机器发送文件。别人发来的文件在 Inbox 中等待（[发送文件](files.md)） |
| | nodes | 创建、修改和运行节点，包括 Inbox 中的决定 |
| | settings | 设置 |

别人的机器无法获得这台机器的 nodes 和 settings，这两栏会附上原因并被锁定。扩大对方在这边能做的事是这边的人的事，因此在对方的画面上只能缩减。

## 连接之后

已连接的中枢在 Hubs 面板中占一行，并以**连接卡片**显示在 `<中枢> settings › Incoming: connected here` 的最上方。卡片上有何时、经由什么途径（同一台机器、Tailscale 直连或中继）连接，以及“这边 → 那边”“那边 → 这边”两句说明。

- `change` 修改许可。这边在对方那里能做的事只能缩减，扩大则由对方的人来做。
- `cut off` 询问一次后，在两个中枢上都删除对方的令牌和 Hubs 面板中的位置。

**地址变化时。** 已连接的中枢靠密钥互相认出，每次打招呼时交换各自可访问的地址。一方在 Reach 中更换网络配置时，会立即把新地址告诉已连接的中枢。哪里都找不到的连接会带着旧地址留在卡片上。在那张卡片上填入新地址并点击 `use this address`，中枢就会向连上的那个中枢询问其他已连接中枢的当前地址，把断开的也一起修好。有两个以上断开时，卡片上方会有一行提示：只需修好一个。用另一把密钥应答的地址不会被采用。

**以 Send work 连接的中枢。** 由于画面无法打开，Hubs 面板中的行上会标有 `sends work only`，点击也不会打开。工作从 Inbox `Send…` 列表的末尾（`<中枢>/<会话> · sends work only`）发送。对方的人放行后才会执行，答案回来后出现在这边的 For you 中。如果被拒绝，会连同那个人的备注一起结束；如果一天内没有送达，则以取消结束。

## 消息到达的路径

发往已连接中枢终端的工作会去哪里，取决于那个终端是否对其他中枢开放。

- **开放的终端与关闭的终端。** 终端顶部的主题（topic）编辑中有 `Show in other hubs' Inbox` 开关。打开后，其他中枢会以项目和主题看到这个终端，发送的内容会送达这个终端。关闭时（默认），其他中枢只能看到名称并显示为 `closed`，发来的工作在这边的 Inbox 中等待人处理（`held`）。人可以用 `Let in` 把它放进该终端或其他会话，或用 `Refuse…` 拒绝。
- **自己的机器之间直接送达。** 来自以 Full trust 连接的自己其他机器的内容，即使是关闭的终端也会直接进入。
- **发给人。** `Send…` 中的 `<中枢> — its person`，或代理的 `hub_send`（对象为 `<中枢>/person`），不是发给会话，而是发给那个中枢的人。它在接收方的 Inbox 中作为 `message` 行出现，在那个人从 `Done`（已读，发送方的工作随之结束）、`Reply…`（回复发回发送方）、`Hand to a terminal…`（交给那边的终端）中选择之前，不会进入任何会话。
- **进行到了哪里。** 在发送方 Inbox 的 Agents 筛选标签中，未结的工作会用 `on its way to <中枢>`、`waits for the person on <中枢>`、`delivered, not answered yet` 这样的话说明当前所处的位置（[Inbox](inbox.md)）。对方中枢拒绝时，会连同原因通过 Inbox 和通知告知。

## 没有应用的中枢用代码连接

无画面的 Linux 服务器或用 `install.ps1` 搭建的 Windows 中枢，没有用来接收请求的画面。这类中枢通过把代码粘贴到 Connect 画面最下方折叠的 `a hub without the app (a server, a Windows hub)` 一栏来连接。

| 中枢 | 在那一侧 | 代码 |
|---|---|---|
| Linux 服务器 | `bin/hub init` 之后运行 `bin/hubctl pair code <这个中枢>` | 把打印出的代码粘贴到这边的栏中 |
| Windows 中枢 | `install.ps1 -Device <这个中枢>` | 把脚本打印出的代码粘贴到这边的栏中 |

连接码在 10 分钟内只能使用一次。设备与中枢之间使用 TLS 1.3，密钥交换采用叠加了抗量子方式的 X25519MLKEM768。
