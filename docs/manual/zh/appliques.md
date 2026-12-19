---
title: 中枢与默认代理
description: 控制台的侧边栏和中枢画面、设置所在的两个位置，以及选择、命名和重启默认代理的方法。
---

# 中枢与默认代理

中枢连同它的节点和默认代理，构成你在控制台中看到的一个单位。每台设备运行一个，一台机器上也可以有多个。控制台以中枢画面开始，侧边栏中只有你正在查看的那个中枢会展开成一个框。默认代理不是节点的会话，而是中枢自己的会话，它始终在线并接收工作。

## 侧边栏

自上而下排列如下。

- **Inbox。** 等待你处理的事项。旁边的数字是等待你决定的事项数（[Inbox](inbox.md)）。
- **Terminals。** 这个控制台所在机器的终端。在终端中启动的代理接入中枢后，其下方会出现一行 **Terminal bridges**（[终端](terminals.md)）。
- **Hubs。** 这个控制台知道的中枢。只有正在查看的那个展开成框，其余各占一行，显示名称和状态。点击一行即切换到该中枢。标题旁的 `+`（`Connect a hub`）会把 `This device › Setup` 的第四个环节 `Other devices & hubs` 打开到该分支。接入其他设备或其他机器上的中枢，都在这个环节中进行（[手机与设备](phone.md)、[传递工作与连接中枢](handoffs.md)）。在这台机器上再放一个中枢的 `New hub here` 位于 `This device › Hubs here`、命令面板以及这个环节中的一行里。
- **应用行。** 点击 Claude、Codex、LM Studio 这类带有 `app` 的行，会弹出一个小菜单。在桌面应用中，当该应用在这台机器上时，`Open <应用>` 会把它调到前台。LM Studio 的 `Models and Helper Model…` 前往 `<中枢> settings › Helper model`，代理的应用的 `Connect Agents…` 前往已选中该代理的 Connect agents。应用内的对话 Quilt 看不到。
- 最下方是 **Settings**（手机和浏览器中是 **This device**）、问号（**Guide**）以及用量数字（例如 `5h 59%`）。Settings 在 Setup 的四个环节中还有任何一个未完成时打开 Setup 页面，全部完成后则打开你在设置窗口中最后查看的页面。Guide 显示当前查看的中枢中哪些可用、缺少什么。用量数字是当前所用代理账号的限额，点击会打开 `<中枢> settings › Account limits`。

展开的中枢框中有 Activity、默认代理（像 `claude-1 · default agent` 这样的一行）、**Nodes**（每个节点一行及其状态）、**HighFive**、**Flows**（Beta）、**Documents** 和文档集。Nodes 可以用 ▾ 折叠，等待人处理或启动失败的节点在折叠后仍会保留。

画面底部的细条说明这个控制台如何连接到中枢。左边是中枢名称和权限，右边是重新读取（↻）、自动读取的间隔（auto refresh，默认 10 秒）和 **connection**。命令面板（⌘K）在画面任何位置都可以按名称查找画面、设置和会话。 数字键选择顶部的标签：⌘1 到 ⌘9（Windows · Linux 上是 Ctrl+1 到 Ctrl+9）把中枢标签之后的第 1 到第 9 个标签放到前面，⌘0（Ctrl+0）打开本机中枢的 Overview；如果正在看另一个中枢，会先切换到本机的中枢。键盘在终端里时也有效，这些键不会送到 shell。手机布局没有这些键。

## 中枢画面

在侧边栏中点击中枢名称即可打开。共有三个标签页；桌面应用中没有 Settings 标签页，只有 Overview 和 Activity 两个（设置在单独打开的设置窗口中）。

- **Overview。** 等待你处理的事项及其数量、会话（默认代理和节点的会话）、每个节点一行、任务，以及发生过的事。顶部有 `New terminal`、`Send file…`（有已连接的中枢时，[发送文件](files.md)）和 `Hand off work`。有需要处理的事时，通往该事的一行会出现在最上方。例如：这台机器上还没有中枢（This machine has no hub yet）、有更新的中枢（`update the hub`）、默认代理未能启动、发现了指令文件。没有需要处理的事时就没有这一行。
- **Activity。** 这个中枢中发生过的事的记录。可以一直追踪到底：谁把什么交给了谁。
- **Settings。** 这个中枢的全部设置（`<中枢> settings`）。只在手机和浏览器中才有。

![中枢的 Overview：等待你处理的事项、默认代理 claude-1 和 codex-1、各节点及其状态、带有未结工作的近期工作，以及任务。](/captures/guide/applique.webp)

## 设置在两个位置

设置有两个归属方，也就有两个位置。画面标题说明了归属方。

**桌面应用中是一个设置窗口。** 在 Mac、Windows、Linux 应用中，这两个位置不在工作窗口里，而是汇集到单独打开的一个**设置窗口**中。应用菜单中的 `Settings…`（⌘,，Windows、Linux 上为 Ctrl+,）和侧边栏底部的 `Settings`，在 Setup 未完成时把这个窗口打开到 Setup，完成后则打开到你最后查看的页面。命令面板和画面各处的位置链接会打开到对应的一节。画面上句子中的链接带有该节的实际标题（例如 `alpha settings › Default agent` 或 `This device › Setup`）。打开设置时，工作窗口的标签页、侧边栏、终端保持不变；窗口已经打开时则把它调到前台。窗口的侧边栏自上而下是 Search Settings、**Setup**、**This device** 的五个部分（Appearance · Copy and links · Notifications · Hubs · Install and update），以及用 **Hub** 标题处的选择按钮选中的中枢的各部分。在设置窗口中保存后，工作窗口会立即重新读取新值。在手机和浏览器中，则如下所述，是 This device 和中枢画面中的 Settings 标签页。

**This device**：属于这个控制台和这台机器。在桌面应用中是设置窗口里的 This device 各部分；手机上由底部栏中的齿轮打开，浏览器中由侧边栏最下方的 This device 打开。

| 部分 | 作用 |
|---|---|
| Setup | 开始使用前的四个环节及其状态（[入门](getting-started.md)），以及 Skills and plugins（[技能与插件](skills.md)） |
| Console | Appearance（主题、对话字体、画面字号 text size：90%～150%，整个画面按该比例放大，终端不跟随）、Copy and paste（复制、粘贴的按键，选中即复制，以及仅限这台设备的终端字号 text size —— 留空则为 `the hub's`，即该中枢的 Terminal look 所选的字号）、Terminal links（最后一行通往该中枢的 Terminal look，字体、主题和光标在那里选择）、Notifications。只保存在这个控制台中。在桌面设置窗口中分为 Appearance、Copy and links（Copy and paste 和 Terminal links）、Notifications 三个部分 |
| Hubs | Hubs here（这个控制台知道的中枢，用 `New hub here` 为这台机器添加中枢以及移除中枢，还有把第四个环节打开到对应分支的 `Connect a hub`、`Add a device`）、Connect to a hub（粘贴收到的连接码的地方） |
| Install and update | 搭建、检查、更新这台机器的中枢，以及重启或停止它（[安装、更新与回滚](install.md)） |

**`<中枢> settings`**：属于该中枢。在桌面应用中是设置窗口中的中枢各部分，在手机和浏览器中是中枢画面中的 Settings 标签页。它读写中枢的设置文件（`hub.json`）。

| 部分 | 节 |
|---|---|
| General | This hub（名称和版本；费用在各处都只以美元显示）、Terminal look（终端的主题、字体、字号、边距，保存在中枢上，所有设备都相同。仅限某一台设备的字号，以及复制、粘贴和链接，都属于各台设备自己，这一节的最后一行通往 `This device › Copy and paste`）、Built-in HUD（终端中代理下方的状态行：模式、布局、项目和预览）、Storage（这个中枢在自己机器上占用的空间，以及 `Clear cache…`） |
| Agents and roles | Roles and instructions、Default agent |
| Accounts and models | Account limits（每个代理账号的限额窗口和重置时间，范围是整个账号，包括在 Quilt 之外的使用）、This hub's sessions（这个中枢上 Quilt 会话使用的 token、轮次、费用 —— 费用是按 API 价格计算的美元估算，不是账单金额）、Accounts（账号池、账号接替的顺序、节点的覆盖设置、可退回使用的本地模型，以及添加在这台机器上找到的账号）、Helper model（帮你写草稿的模型：流程、HighFive 指令、Explain） |
| Continuity | Sessions（写满的对话在新对话中继续；接近用量限额时暂停轮次）、Terminal continuity（终端代理的续接和邮件提醒 —— [终端](terminals.md)）、Account switches（每一次由一个账号接替另一个账号的记录） |
| While you're away | Jobs、HighFive（[HighFive 与 Jobs](highfive.md)）、Flows（同时运行多少个） |
| Nodes | Nodes、Node kinds、Node jobs |
| Safety | Sends and approval rules、Node approval rules（[审批规则](gate-policy.md)） |
| Connections | Incoming: connected here、Received files（[发送文件](files.md)）、Outgoing: other hubs、Incoming: reach this one、Hub key |
| Backup | Backup and moving（设置的旧版本、迁移到其他中枢） |
| Advanced | Settings file（用 `raw json` 编辑整个文件） |

**Storage 与 Clear cache…。** General 的最后一节 Storage 用三行显示这个中枢在自己机器上占用的空间。`Database` 是存放记录、终端邮件和中枢状态的 `quilt.db`；`Archives` 是记录超过 200MB 后移出的较旧记录（`quilt-archive-<日期>.db`）；`Cache` 是可以删除的内容（用 `show` 展开各项，以及本次保留项的原因）。按下 `Clear cache…` 会先显示将要删除的、将移到废纸篓的及其位置、本次保留的及原因，只有按下 `Clear cache` 才会执行。删除的是超过最近 3 个的更新备份、过期的已接收附件，以及 HUD 和模型探测的缓存。归档文件不会被删除，而是移到系统的废纸篓，因此可以恢复（在中枢无法使用废纸篓的地方，如 Windows，移到中枢主目录的 `trash/<日期>/`）。在这个版本中，为了能回滚到上一个版本，旧的记录文件（`transcript.jsonl`、`terminals.json`、`state.json`）会保留。`quilt.db` 以及设置、密钥和令牌不会被触碰。完成后会显示一行释放的大小，并重新读取大小。这个按钮只出现在该中枢所在机器上打开的控制台中（操作者令牌）；手机和其他机器的控制台只能看到大小。在终端中是 `hubctl storage` 和 `hubctl cache clear`（不带 `--yes` 时只列出）。

**这些设置属于谁。** 中枢设置的标题会写明它的所有者和运行的地方：`<中枢> settings · this machine`，从别处访问的中枢则是 `· on another machine`。这时，只有那台机器上的人才能修改的项目会被关闭，旁边写明原因。This device 的标题用一个标签 `this machine` 标明所有者。

保存按节进行，用该栏正下方的 `save`。画面上方没有一次性全部保存的按钮。每次保存，旧版本都会保留在中枢上，可以在 Backup and moving 中恢复。修改只在中枢启动时读取的栏位时，按钮会变成 `save and restart the hub`。可以用左上角的 Search settings 和命令面板查找节名称。

**用量。** 侧边栏底部的数字（例如 `5h 59%`）与 Accounts and models 部分的 Account limits 读取的是同一数据。切换账号时（例如为了做工作上的事，从个人账号切换到工作账号），底部只留下当前使用的账号，Account limits 中则按账号显示使用该账号的会话和最近的切换记录。不再使用的账号会以最后读取的数字留在下方折叠的 `Other accounts seen on this hub` 中，可以从中看到该账号的限额何时解除。底部保持原样；每个会话自己的对话满了多少，由侧边栏中该行的圆环显示（[终端](terminals.md)）。

**添加账号。** Accounts 的最上方是 `Found on this Mac`（其他系统上是 `Found on this computer`）：中枢所在机器上已登录的代理，每个一行（代理、账号、登录保存的位置），每行有 `Add`。令牌等机密既不读取也不显示，其他机器上的控制台只能看到代理和状态，看不到账号的邮箱。Claude Code 的登录会在那台机器上自行续期，不能借出，因此 `Add` 显示两步：1. 在中枢所在机器的终端里运行 `claude setup-token` 并在浏览器中登录，2. 把它打印出的令牌粘贴到 `Token`。中枢把令牌写入它的密钥文件夹，只有你能读取，之后不再显示。Codex 只需给新账号起个名字，中枢就会为它建一个专属文件夹；用显示的那一行（`CODEX_HOME=… codex login`，带复制按钮）在该文件夹里登录一次，然后按 `Look again`。你自己的 Codex 登录保持不变。之后本地节点上的 Codex 会话会用池中第一个就绪的账号打开；该账号达到限额或登录过期时，Inbox（或 HighFive）会询问是等待（或重新登录），还是把工作交给其他代理，而不会自行换到另一个 Codex 账号。本地节点上的 Claude Code 会话也以同样方式使用池中的 Claude 账号；令牌被拒绝的账号会标为过期。是否把工作换到同一代理的另一个账号，由你自己选择（[节点](pieces.md)）。`claude.main` 和你自己的终端始终使用你自己的登录。Antigravity 只会被找到，`used as it is`：它的登录是钥匙串中的一个条目，无法按账号拆分。什么都没找到时，会用一行说明原因（未登录，或只在钥匙串中）。JSON 和令牌文件折叠在 `Other ways` 里。

已连接的中枢的设置只有在该连接为 Full trust 时才能打开。否则，选中该中枢时显示的不是各部分，而是一行原因，该中枢的设置要在那台机器上修改。

## 默认代理

默认代理是 `claude.main`、`codex.main`、`antigravity.main` 之一。它不会在中枢启动时一起启动，而是由发往该会话的第一条消息启动。从控制台发送的话、`hubctl send`、其他会话的转发、任务、HighFive 都会启动它，因此不需要另外点击启动。尚未启动的会话显示为空心圆环，输入框上方显示“not started yet — the first message starts it”。这是无需修复的正常状态。

点击默认代理那一行即可打开其画面。标签页有 Conversation（对话）、Terminal（中枢的 shell 以及接手对话）、Handed out（这个会话交出去的工作）、What it is told（这个会话读取的指令）。

What it is told 是只读的预览。它显示每一层读取的内容，但在这里不编辑任何东西：标题下方 `Edited in one place, with Changes and Undo:` 那一行中的链接（`<中枢> settings › Roles and instructions`）通往编辑指令的唯一位置，那里会先显示将要改变什么，并可以用 Undo 撤回。

### 直接写给默认代理：Type to default agent

默认代理是在这个中枢的会话与其他中枢之间转发消息的代理，因此直接在画面上给它派活往往不顺利。所以默认代理画面的输入框一开始是锁定的，工作交给终端中的代理。

- **锁定时。** 输入框的位置上有一行 "Typing to the default agent is off — give work through a terminal" 和 `Terminals` 链接。对话记录、审批和状态照常可见。
- **打开。** 打开顶部一行最右端的 `Type to default agent` 开关。打开后输入和 `@` 恢复如前，关闭则再次锁定。
- **仅限这台设备。** 打开的状态在这台设备上一直保留，直到你关闭。其他设备（手机、另一台 Mac）以锁定状态开始。
- **锁定的只是人的直接输入。** 其他会话的 `hub_send`、任务、流程、问题的回答、Inbox 的 `Send…` 即使在锁定时也照常送到默认代理。节点的会话和终端没有这个开关，也不会被锁定。

### 选择默认代理与重启

在 `<中枢> settings › Default agent` 中从 Claude Code、Codex、Antigravity 中选择一个。每一行显示是否在那台机器上找到（找不到时显示 `not found on <机器>` 并被停用）、登录状态，以及当前正在运行的是哪个（`current`、`running now as <会话>`）。下方只显示所选代理的栏位：Claude Code 是模型和 effort、working folder、permission mode、launch arguments；Codex 是模型和 effort、MCP tool approval；Antigravity 是模型和 hub tools。

中枢只在启动时读取要启用哪个默认代理。因此选了别的代理后，会出现 `Applies after restart.` 横条，按钮变为 `save and restart the hub`。在此之前，当前的默认代理会继续工作。`undo` 恢复为当前使用的那个。其他机器上的中枢要在那台机器上重启。

### 名称

默认代理在画面中显示的是名称，而不是会话 ID。不设定时就是 `claude-1`、`codex-1` 这样的类型加数字，第二个中枢中的 Claude 会是 `claude-2`。

- **修改。** 点击默认代理画面顶部的名称，它会变成输入框。按 Enter 保存，按 Esc 取消。清空后保存会恢复为自动名称。
- **不接受的名称。** 超过 64 个字符的、含换行或 `/` 的、这台机器上其他默认代理已在使用的。中文和空格都可以。
- **称呼。** 名称也可以当作地址使用。在会话画面的输入框中用 `@claude-1` 向该默认代理提问，其他中枢的默认代理则是 `<中枢>/<名称>`。

### 默认代理未能启动时

如果默认代理的程序不在那台机器上或未能启动，Overview 上会出现一张卡片。用 `copy the install command` 复制安装命令并安装，再用 `restart` 重新启动。若想让那台机器上的其他代理来担任默认代理，请前往 `Default agent`。

### Codex 或 Antigravity 担任默认代理时

以 Codex 为默认代理的中枢，交接、提问、节点、任务、Inbox、HighFive 都照常可用。只有 Claude 才有的是 Documents 的 Ask、PDF 的按页读取、默认代理画面中的 Terminal 标签页，以及读取账号用量。Antigravity 只从 `agy` 自己的设置中读取 MCP 服务器，因此要给它中枢工具，需在 `agy` 的设置中添加 quilt 服务器。

## 添加和移除中枢

在 `This device › Hubs here` 中为这台机器添加（`New hub here`，也可以用命令面板和第四个环节中的一行打开）和移除中枢。这不是使用 Quilt 的必需步骤，所以不在 Setup 中。同一台机器上的各个中枢是不同的中枢，因此设置、节点和 Inbox 各自独立。

- `remove`：停止服务并从列表中移除。文件夹保留。
- `delete`：连文件夹一起删除。设置、审批规则、会话、Inbox、已配对的设备和对话记录都会消失，且无法恢复。面板会先建议你用 `export its settings` 导出设置。
