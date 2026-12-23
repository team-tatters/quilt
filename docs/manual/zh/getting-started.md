---
title: 入门
description: 在 Mac 上安装 Quilt、搭建中枢、连接代理，直到交出第一项工作并在 Inbox 中审批。
---

# 入门

本章以 Mac 为例，从头一直走到交出第一项工作。Linux 桌面应用的画面相同。Windows 电脑和无画面的 Linux 服务器请参阅[安装、更新与回滚](install.md)。共四步：搭建中枢 → 连接代理 → 添加节点 → 交出第一项工作。

## 准备工作

- 一台 Apple silicon Mac。
- 安装并登录一个用作默认代理的代理：Claude Code、Codex、Antigravity 之一。
  - Claude Code：用 `curl -fsSL https://claude.ai/install.sh | bash` 安装，用 `claude auth login` 登录。
  - Codex：用 `npm install -g @openai/codex` 安装，用 `codex login` 登录。
  - Antigravity：第一次运行 `agy` 时用 Google 账号登录。
- 要与手机或其他机器相连，需要 Tailscale。
- 要使用 shell 会话需要 tmux，要使用容器节点需要 Docker Desktop。

代理也可以之后再安装。那样的话先不设默认代理搭建中枢，之后再选择。

## 1. 打开应用并搭建中枢

1. [下载 Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)，打开后把 Quilt 移到“应用程序”文件夹。CBT 期间公开下载的是 Mac 应用。
2. 打开 Quilt。Mac 应用使用 Developer ID 签名并已通过 Apple 公证，macOS 只会询问一次是否打开从互联网下载的应用。
3. 如果这台机器上没有中枢，打开的不是工作窗口，而是**引导窗口**。左侧导轨上依次是 Welcome、Setup 的四个环节（Set up the hub、Connect agents，以及标有 `optional` 的 Add a node 和 Other devices）和 Done，所选的那一项显示在右侧。在 Welcome 中点击 `Start` 会进入 Set up the hub，并显示首次安装的确认画面。手机和浏览器中的控制台没有这个窗口，会先打开 `This device › Install and update`。

确认画面在你点击之前展示四项内容并让你选择。正如最上面一行所说，在你点击 `set up the hub` 之前，什么都不会改变。

| 分组 | 选择的内容 |
|---|---|
| **Default agent** | 在这个中枢上始终在线并接收工作的一个代理。每一行显示版本、路径和登录状态（`logged in`、`not logged in`、`login expired`、`login not known`），已登录的代理中按 Claude Code → Codex → Antigravity 的顺序，第一个被选为 `recommended`。未登录行上的 `log in` 会在该行正下方打开 Quilt 的终端面板，并在其中运行该代理的登录命令。用 `hide terminal` 折叠后登录仍会继续，结束后会自动重新检查。Antigravity 的首次运行就是登录，要退出后才算结束，这时再点击 `check again` |
| **Other devices** | `Let other devices in`。开启后，中枢会在这台机器的 Tailscale 地址上接受手机和其他中枢。没有 Tailscale 时，会连同警告一起提议这台机器的私有网络地址（[手机与设备](phone.md)） |
| **Runs in the background** | `Keep the hub running`。即使关闭 Quilt 窗口，代理和连接也会继续。在 Mac 上，应用会把内置于应用中的中枢注册为自己的登录项，因此它在系统设置的登录项中显示为 Quilt。当前版本中始终开启 |
| **What the default agent may do** | 所选默认代理可以不经询问做什么，以及最初使用的审批规则。新中枢也会用审批规则判定默认代理自己的工具调用（[审批规则](gate-policy.md)） |

选好后点击 `set up the hub`。各个步骤依次显示（检查这台机器、安装中枢、写入审批规则、启动默认代理、接受其他设备、注册后台服务、确认中枢有响应。如果选择不接受其他设备，就少了那一步，共六步），完成后出现“The hub is running on …”画面。离开这个画面，搭建也会继续进行。

**直到中枢应答：Hub on this Mac。** 在 Mac 上，如果本机的中枢没有应答，Set up the hub 站点会变成 `Hub on this Mac` 卡片，后面的三个站点和窗口下方的 `Next` 都会被锁定（旁边用一句话说明原因）。在问你之前，Quilt 会先自己修复，最多两次，并逐行显示正在做的事：重新读取服务状态，清理残留的旧中枢和旧服务文件（文件只是移到 `~/.quilt/service-backup/`，不会删除），重新注册并等待，从中枢日志末尾查找已知故障（端口被占用、主文件夹权限、版本不一致）并修复。中枢应答后，无需点击即可进入 Connect agents。仍然不行时，才会给出一件需要你做的事：

- Quilt 在登录项中被关闭：显示在哪里打开的示意图和 `Open System Settings。打开后回来，Quilt 会察觉并继续。
- macOS 拒绝了注册：一行 macOS 给出的原因和 `Try again`。macOS 的原文折叠在 `the hub's words` 下。
- 中枢没有应答：一行诊断、`Try again` 和 `Copy diagnostics`。复制之前会先显示要复制的内容（版本、macOS 版本、服务状态、自动重试记录、日志最后 50 行，主文件夹显示为 `~`）。

卡片下方的权限分为两栏。**Needed now** 只有 Run in the background（登录项）一项；**When you turn a feature on** 中的通知、本地网络等权限，会在你打开相应功能时再询问。

![首次安装的最后一步：中枢正在运行，默认代理、其他设备、后台服务和审批规则各占一行，下方是 Connect agents。机器名已遮盖。](/captures/guide/install.webp)

如果没有任何已登录的代理，`set up the hub` 会被停用，并出现 `set up without a default agent`。用它进行搭建，之后在 `<中枢> settings › Default agent` 中选择默认代理。结束画面中默认代理那一行也会在 `no default agent — choose one in` 后面放一个通往该部分的链接。某个步骤失败时，该行会显示原因以及 `try again`、`show the log`。

**没有默认代理就搭建的中枢还没有完成。** Setup 的第一个环节 Set up the hub 会显示 `needs attention`，它那一行会为每个代理写出要做的事：未登录的代理是 `Log in`，已登录的代理是 `Make it the default agent`（会转到 Default agent 部分）。Summary 的最初几步中也会出现同样的一行。引导窗口会为这个中枢再打开一次（直到你为该中枢点击 `Later` 或 Done），没有默认代理就来到 Done 时，会转回这个第一个环节。

**引导窗口中的 Later 和 Done。** 左下角的 `Later` 会关闭窗口，并保留你停下的环节和步骤；工作窗口 Summary 上的 Setup 卡片和 `This device › Setup` 会用 `Continue` 从那里接着进行。右侧的 `Back` 和 `Next: <next station>`（尚未开始的 optional 环节是 `Skip`）沿着导轨前后移动，Done 中的 `Open Quilt` 会打开工作窗口的 Summary。环节页面只在窗口顶部显示一次标题，下面那一行是它的状态（`done`、`needs attention`、`not yet`）、原因，以及 `Start` 或 `Open`。这台机器上没有中枢期间，每次打开应用都会打开引导窗口；Summary 上 This machine has no hub yet 那一行中的 `Set up the hub` 也会再次打开它。

## 2. 连接终端中的代理：Connect agents

最后一步画面下方的 `Connect agents` 会打开一个向导。它把你平时在终端中使用的 Claude Code 和 Codex 接入这个中枢，并为默认代理和每个节点指定角色和指令。步骤为 Find → Choose → Changes → Check。

- 在 **Find** 中选择要接入的代理。Claude Desktop 也会出现在列表中。
- 在 **Choose** 中选择角色后，旁边的 Instructions 卡片中会写出指令草稿。修改后的文字会原样使用。
- **Changes** 以 diff 显示将被修改的文件，并以 `Setting · Now · After` 表格显示将被修改的设置。
- 在 **Check** 中查看应用的结果，不满意就用 `Undo` 撤销。

点击 `later` 会进入中枢的 Summary。同一个向导保留在 `<中枢> settings › Roles and instructions` 和命令面板（⌘K）中。在终端中，`hubctl mcp install` 完成同样的连接（[终端](terminals.md)）。

## 3. 添加节点

添加代理工作的地方。一开始有一个项目文件夹就够了。

1. 在图标栏选择 Nodes，点击其面板中的 `+`（`Add a node`）。命令面板（⌘K）中的 `Add a node` 和 `This device › Setup` 中的 Add a node 环节也会打开同一个面板。
2. 在类型中选择 **Local folder**。
3. 用文件夹栏前面的 `choose…`，在中枢显示的文件夹树中选择项目文件夹。
4. 在 agents 栏中选择在这个节点中工作的代理，然后创建。

如果文件夹中有 `CLAUDE.md` 或 `AGENTS.md`，Summary 上会出现一行，询问是否把该文件作为中枢指令采用（`accept`、`Edit instructions`、`dismiss`）。其他类型的节点请参阅 [节点](pieces.md)。

## 4. 交出第一项工作并审批

工作交给终端中的代理。默认代理负责在这个中枢的会话与其他中枢之间转发消息，因此默认代理画面的输入一开始是锁定的（见下文）。

1. 用图标栏 Terminals 面板中的 `+` 打开新终端面板，选择项目文件夹和 Claude Code（或 Codex），点击 `open terminal`。如果完成了第 2 步的 Connect agents，这个代理会通过终端桥接接入中枢（[终端](terminals.md)）。
2. 对终端中的代理说出想做的事。例如“在 dev 节点中运行测试并告诉我结果”。代理会用中枢工具把工作交给节点的会话，或在节点中运行命令。
3. 当要在节点中做超出读取的事（写文件、运行命令）时，由审批规则判定。设为 `ask` 的事会作为审批出现在 **Inbox** 中。图标栏的 Inbox 上会出现数字，并弹出通知。
4. 在 Inbox 中选择该行，会显示做什么（命令）、在哪里（节点）以及为什么。点击 `Approve` 或 `Deny`（可以附上备注），或用 `Later` 推迟。用键盘的话，A 是批准，D 是拒绝。不过也有一些行只能用该行的按钮决定，例如连接请求、流程提议、其他中枢发来的工作（[Inbox](inbox.md)）。

![Inbox 中的一条审批：某个终端的代理想要在 srv 这个节点上运行命令，附有 Approve、Deny 和 Later。](/captures/guide/inbox.webp)

获批的命令只会执行一次，结果连同由谁决定、发生了什么，一起保留在 Inbox 的 **Decided** 中。详情请参阅 [Inbox](inbox.md)。

**要直接写给默认代理。** 中枢画面中默认代理的标签页（例如 `claude-1`）上，输入框的位置是一行 "Typing to the default agent is off — give work through a terminal" 和 `Terminals` 链接。如果仍想直接写给默认代理，就打开该画面顶部一行最右端的 `Type to default agent`。打开的状态只保留在这台设备上（[中枢与默认代理](appliques.md)）。

## 第一次看到的引导：引导卡片和 Try these first

第一次进入 Summary、Terminals 和 Inbox 时，画面上方会显示一次简短的引导卡片：用两句话说明它是什么、用来做什么，一个试试看的按钮、`Close`，以及本手册对应页面的链接。在 Summary 上先显示中枢卡片，关闭后显示节点卡片。节点卡片上的 `Make a KB folder` 会打开 Documents 的新建集合表单，`Make an artifact folder` 会打开已选好 Artifact host 的 Add a node；两者都会先询问名称和位置，按下时不会立即创建任何东西。关闭的卡片在这台设备上不会再出现，可以在设置的外观（Appearance）页面 `guide cards` 一行用 `Show them again` 恢复。

在 Summary 的 Needs you 下方，**Try these first** 卡片推荐三件事：打开一个终端，创建一个 KB 或产物节点，向 Inbox 发送一个测试问题（默认代理会发来一个简短的问题）。每个按钮只在按下时执行一次，中枢上已有的项会自动打勾。三件都完成或点击 `Hide` 后，卡片会消失。仍为空的节点、Terminals 和 Inbox 画面会用一句话说明该画面的用途，并附上手册链接。

## 查看进展到哪一步：This device › Setup

**This device › Setup** 在一个画面中显示上面的四个环节（Set up the hub、Connect agents、Add a node、Other devices & hubs）。每个环节标有 `done`、`needs attention`（附一行原因）或 `not yet`，用 `Open` 或 `Start` 从中断的地方继续。中枢 Summary 上的 Setup 卡片也用一行显示同样的内容，四个环节全部完成后就会消失。

在桌面应用中，图标栏最下方的 `设置` 按钮在四个环节中还有任何一个未完成时打开这个 Setup 页面，全部完成后则打开你在设置窗口中最后查看的页面。应用菜单中的 `Settings…`（⌘,，Windows、Linux 上为 Ctrl+,）也一样。

四个环节下方另有一行 **Skills and plugins**。它不是使用 Quilt 必须做的事，所以不算作环节；`Open` 会打开这台机器上代理已安装的插件和技能（[技能与插件](skills.md)）。

## 接下来读什么

- 要在手机上审批，请读[手机与设备](phone.md)。
- 要放宽或收紧代理可以不经询问做的事，请读[审批规则](gate-policy.md)。
- 要在应用内打开终端并启动代理，请读[终端](terminals.md)。
- 要把大的工作分给多个终端，请读[分工](work-split.md)。
