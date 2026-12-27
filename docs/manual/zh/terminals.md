---
title: 终端
description: 在应用内打开、关闭后仍运行的终端。图标和状态标记、手机上的按键栏，以及把终端中的代理接入中枢的终端桥接。
---

# 终端

图标栏中的 **Terminals** 会在控制台内打开中枢运行的机器上的终端。这个终端由一个独立于中枢运行的保管进程（`quilt-term`）持有，因此关闭标签页、退出应用，甚至重启中枢，其中的程序都会继续运行。重新打开时，期间的画面会恢复。只有重启机器时它才会消失。在终端中启动的代理通过**终端桥接**接入中枢，与其他会话互相传递工作。

## 打开

1. 点击 Terminals 面板的 `+`，会打开 new terminal 面板。
2. 选择**文件夹**。可以从中枢运行的机器的文件夹树中选择，也可以在路径行中输入 `~/…`。最近的文件夹和这台机器的文件夹节点会作为快捷方式显示在上方。
3. 在 **what to run** 中选择要启动的内容：Shell、Claude Code、Codex、Antigravity。那台机器上没有的代理会显示 `not found on <中枢名称>` 并被停用。可以在下方一行修改运行参数（例如 `claude --resume`）。
4. 如果代理（Claude Code、Codex）有两个或更多账号，下方会出现 **account**。每个账号显示登录的邮箱以及 5 小时和 7 天的用量；最后一行是代理自己的文件夹（`~/.claude`、`~/.codex`），与 Quilt 之外使用相同的登录。选择后，要运行的命令行会变成 `hubctl account exec <账号> -- claude`，可以先看到将运行什么，按下按钮之前不会运行任何内容。上次在此面板或通过切换终端账号选择的账号会预先选中。需要登录或已关闭的账号会停用并说明原因。
5. 点击 `open terminal`，终端会出现在标签页中。

即使指定了命令行打开，它也在登录 shell 中运行，所以 PATH 与平时的终端相同，代理结束后 shell 会保留。命令面板（⌘K）中的 `new terminal` 也会打开同样的面板，`new shell in home` 则不经询问在主目录中打开一个 shell。

所选账号只用于当时启动的代理。结束代理后，在该 shell 中只输入 `claude` 重新启动时，会使用代理自己的文件夹。如果该账号第一次打开某个文件夹，Claude Code 可能会在终端中询问是否信任该文件夹。

![打开新终端：选择中枢运行的机器上的文件夹，并决定在其中运行什么（shell、Claude Code、Codex、Antigravity）。](/captures/topic-new-checked.webp)

## 关闭后仍运行

关闭标签页只是把画面分离开。终端会保留在 Terminals 面板的列表中，点击重新连接后，当前画面和过去的输出（默认 5,000 行）都会回来。多个画面（Mac 和手机）可以同时连接到一个终端，一边输入的内容会立即出现在另一边。

结束终端有两种方式。其中的程序结束时（在 shell 中 `exit`），它会自动从列表中消失。或者在该行的 `…` 打开的 Name and icon 面板中点击 `close terminal`，结束其中的程序并关闭（会询问一次）。

## 图标和状态标记

开着多个终端时，用它来找出轮到你的那个。标签页和面板中的行显示相同的内容。名称前的**图标**表示运行的是什么（Claude Code、Codex、Antigravity 的标志，其他则是终端图标），名称后的**标记**表示发生了什么。

| 标记 | 名称 | 含义 |
|---|---|---|
| 旋转的圆环 | working | 正在工作 |
| 实心圆点 | needs you | 轮到你了。正在进行的工作停了下来而你之后还没看过，或者该终端的桥接中有未读内容 |
| 空心圆环（强调色） | new output | 你看过之后出现了简短的输出或响铃 |
| 空心圆环（淡色） | ended | 程序正常结束 |
| 空心圆环（错误色） | ended with an error | 以非 0 的代码结束。工具提示中附有代码 |

变为 needs you 和 new output 的标签页会变成强调色，把该标签页切到前面后就恢复正常。看过什么由每个控制台各自记住。

**对话用了多少。** 运行 Claude Code、Codex、Antigravity 的终端，会在标记前用数字和短条显示对话用了多少（标签页、窗格顶部）。从 80% 起显示为警示色。在面板的行上则改为一个小圆环：弧表示对话满了多少，低于 60% 为绿色，从 60% 起为警示色，从 80% 起为错误色，数字在工具提示中。主代理的行显示它的会话，节点的行显示其中最满的会话，没有读到值的行不显示圆环。工具提示说明是在哪里、何时读取的；没有读到的值或值已过时 5 分钟以上时，会显示破折号和原因，而不是 0%。下文的续接就是根据这个比例提议的。

**修改名称和图标。** 右键点击标签页或行，或点击行的 `…`，会打开 **Name and icon** 面板。输入名称，从网格中选择图标，或在 Or type 中输入一个字符（也可以是表情符号），然后点击 `Save`。在同一文件夹中开了多个终端时用来区分。两者都清空后保存，就会恢复为自动确定的样子。修改保存在中枢上，在其他设备上也一样。

**更换图标图片。** 网格中的图标是仓库中 `console/src/assets/terminal-icons/` 里的 SVG 文件。用同名文件覆盖或放入新文件，然后重新构建控制台即可更换。规格有三条：必须是 SVG；必须是 `viewBox="0 0 24 24"`；文件名由英文小写字母、数字和连字符组成，长 2～32 个字符。用 `currentColor` 绘制时会跟随周围的文字颜色。这是自己构建应用的人要做的事，其他人只需在 Name and icon 中选择。

## 终端的外观

主题、字体、字号（8～32）、边距（0～40）在 `<中枢> settings › Terminal look`（General 部分）中选择。它们保存在中枢上，因此连接到该中枢的 Mac 和手机看到的外观相同。有六个内置主题（Quilt、Catppuccin Frappe · Mocha · Latte、TokyoNight、GitHub Light Default），也可以在 add a theme 中粘贴 Ghostty 主题格式的文本来添加自己的主题。字体必须安装在该设备上才会显示。这里选的字号是该中枢所有设备看到的默认值；只想在某一台设备上使用不同字号，就在那台设备的 `This device › Copy and paste` 中选择 text size（留空则跟随这个字号）。复制、粘贴和链接属于各台设备自己，所以 Terminal look 的最后一行通往那里，Terminal links 的最后一行再通回 Terminal look。

## 点击路径和 URL

终端中打印的 URL 以及文件、文件夹路径会加下划线，可以点击。URL 可以在浏览器中打开或复制；文件可以用默认程序打开、在访达中显示或复制路径；文件夹可以在访达中打开，或在该文件夹中打开新终端。按住 ⌘ 点击，会不经面板直接执行默认操作。默认操作在 `This device › Terminal links` 中选择。可执行文件无论选了什么都不会打开，只会在访达中显示。

![由中枢守着的终端。点击输出中的路径，可以打开文件夹、在原地打开新终端，或复制路径。](/captures/terminal-link-folder.webp)

**以路径的形式放入文件（桌面应用）。** 把访达中的文件拖放到终端，或用 Cmd+V 粘贴复制的文件，就会输入该文件的路径。剪贴板中只有截图之类的图片时，会把它保存为 PNG 并输入其路径。用于给代理看画面。放到其他机器的终端上时，会把文件发送到那台机器，并输入收到的路径（[发送文件](files.md)）。

**复制。** 在 Mac 上，Cmd+C 复制选中的文字；在 Linux、Windows 上是 Ctrl+Shift+C。Ctrl+C 始终属于终端。右键菜单中有 Copy、Copy as shown、Paste、Select All、Clear。终端内的程序自行复制的内容（OSC 52，例如在 Claude Code 画面中用鼠标选中的文字、ssh 另一端的 tmux 和 vim），只要是你刚刚点击或输入过的终端，也会进入剪贴板。选中即复制在 `This device › Copy and paste` 中开启（一开始是关闭的）。

## 保存的命令行

把常用的命令行保存在中枢上，连接到该中枢的所有画面都能使用。在新终端面板中把它选为要启动的内容；在已连接的终端中从 commands 中点击插入。每一行可以决定是否连 Enter 一起按下，在 edit saved lines… 中修改。最多 50 行。

## 在手机上

在手机宽度下，终端下方会出现**按键栏**。上面有铅笔（输入框）、回形针（附加文件）、Esc、Tab、⇧Tab、Ctrl 和方向键，向旁边滑动会出现 `/ - | ~`。最右端的按钮会展开保存的命令行、代理（斜杠命令列表）、shell、vim、F 键分组。

- **铅笔**在按键栏上方打开一个普通的文字输入框。像中文这样需要输入法组字的文字或较长的文字在这里写，然后点击 `insert`（只插入）或 `send ↵`（插入并按 Enter）。
- **回形针**把照片或文件上传到中枢所在的机器，并把其路径放入输入行。单个文件最大 25 MB，一天后删除。
- 长按选择文字后点击 Copy。Copy 会把因画面宽度而断开的行重新接上；需要按显示的原样复制时，使用 Copy as shown。

![在手机上向终端输入。手机键盘上没有的键在下方的按键栏中。](/captures/android-phone-terminal-write-412.webp)

其他设备（手机、其他电脑上的控制台）必须获得许可才能使用这台机器的终端。在中枢所在的机器上，为 `<中枢> settings › Incoming: connected here` 中的该设备开启 machine terminals。这个终端是节点之外的 shell，也就是那台机器本身，因此只授予信任的设备。详情请参阅[手机与设备](phone.md)。

## 把终端中的代理接入中枢

在终端中像平常一样启动的 Claude Code、Codex 和 Antigravity（`agy`）可以接入中枢。只需设置一次。可以用 `Connect agents` 向导（[入门](getting-started.md)）或终端中的命令完成。

```bash
hubctl mcp install          # 这台机器上的 Claude Code、Codex、Antigravity 全部（用 claude、codex 或 antigravity 只指定一个）
hubctl mcp remove           # 撤销
```

之后在终端中启动代理，该终端就会作为 `term.<文件夹名称>` 会话接入中枢。这就是**终端桥接**。发往桥接的内容会在该会话的邮箱中一直等待，直到该终端中的代理来读取。代理不看邮件而处于空闲时，中枢会向终端输入一行来提醒（见下文的邮件提醒）。

- **接收。** 从应用发送的话、其他会话的提问和任务都在桥接中等待。代理用 `hub_inbox` 读取，用 `hub_reply` 回答。
- **提问。** 代理以 ask 和 wait 调用 `hub_send` 时，答案会在同一次调用中返回。
- **宽松的名称。** 也可以说“在 Quilt 应用的 dev 节点里找一下 hello.txt”。中枢会把节点、文档集和已连接的中枢告诉代理，名称只匹配一个时就能识别。
- **立即唤醒（仅限 Claude Code）。** 用 `claude --dangerously-load-development-channels server:quilt` 启动，发送的内容一到就会开始一个轮次。否则会一直等到代理查看邮箱，或中枢的邮件提醒输入提醒为止。

### Terminal bridges 画面

中枢画面有一个 **Terminal bridges** 标签页（命令面板也能打开），显示你正在查看的中枢的桥接。在手机上它仍在 `Terminals › Bridges`。左边是每个桥接一行的表格（文件夹、代理、是哪个终端、状态 here · away · left、未读数），右边是经过所选桥接往来内容的记录。记录中进入的行用 `waiting · not read`、`read 14:02`、`answered` 表示状态。

- 用 **Send a message** 向该桥接发送消息。
- **Go to terminal** 在它是 Quilt 打开的终端时，会跳转到该终端。
- **Forget** 把已离开的桥接从中枢中移除。已离开且没有未读内容的桥接会在 7 天后自动消失。

![Terminal bridges 画面：每个在终端中启动的代理占一行（状态和未读数），以及经过所选桥接往来内容的记录。文件夹路径已遮盖。](/captures/guide/terminals.webp)

接入的终端遵循与中枢其他会话相同的规则。非只读的命令（`hub_exec`）要经过审批规则和人的同意。

## 续接：Terminal continuity

你启动的终端中的 Claude Code、Codex、Antigravity，在对话已满时也可以转入新对话继续。中枢提出提议，由人（或 HighFive）选择。中枢启动的会话的续接（70%）与此分开（[HighFive 与 Jobs](highfive.md)）。

1. **提议。** 对话达到 80% 以上且该终端处于空闲（20 秒没有输出和按键）时，Inbox 的 Needs you 中会出现一行 "<名称> is at N% and idle"（标签 `handoff`），并发送通知。每个对话只出现一次，比例上升时只更新数字。
2. **决定。** `Hand off now` 继续进行，`Not now` 在该对话达到 90% 之前不再询问，`Later` 只是先放到一边。10 分钟内没有回答且 HighFive 处于开启状态时，由 HighFive 决定。你在控制台前的期间，这个计时会暂停。
3. **转入。** 中枢在终端每次空闲时推进一步：让它写交接文件，文件生成后输入新对话的命令（Claude Code、Antigravity 是 `/clear`，Codex 是 `/new`），再让它读取该文件并继续。窗格顶部下方的横条显示这三步和 `Stop`。
4. **停止时。** 在此期间你一输入就会停止（`Resume`、`Cancel handoff`）；文件 3 分钟内没有生成时，不更换对话并停止。一次只处理一个终端，用量限额导致自动轮次暂停期间不会进行。

**设置。** 在 `<中枢> settings › Terminal continuity` 中设定 `Propose at`（默认 80%，可以关闭）、`Wait for an answer`（默认 10 分钟，之后若 HighFive 开启则交给 HighFive）、`While you type`（有人输入就停止，不能关闭）、`New hub mail`（下文的邮件提醒）。**Signals** 是从哪里读取比例：终端里的每个代理都会告诉 Quilt 它的对话满了多少，正是这个数字触发上文的提议。如果某个终端对话已满却一直没有提议，请看这里。Claude Code 和 Antigravity 通过状态行报告，因此在这里 `Install`。修改之前会显示设置文件中 statusLine 修改前后的内容，原状态行的输出照常显示，`Remove` 后原命令会原样恢复。Codex 不需要安装任何东西，中枢会读取该终端的记录。

### 权限和问题

终端里的 Claude Code 请求权限或向你提问时，如果你在控制台前（5 分钟内用过）或刚在那个终端里打过字（2 分钟内），它照常在终端里询问。没有人在时，它在 Inbox 中等待，你从控制台或手机回答后，答案会回到代理。权限有 `Allow` 和 `Deny`；问题有选项和一个写自己答案的框，多个问题在一个条目里一起回答。5 分钟内没有回答时，如果 HighFive 开着就由它判断；否则等到 10 分钟，再由终端重新询问。Codex 只交出权限，Antigravity 什么也不交出。在 `<中枢> settings › Terminal continuity › Permissions & questions` 中按代理 `Install`。会先显示设置文件中 hooks 的前后，你自己的钩子保留，`Remove` 只移除 Quilt 加入的部分。中枢关着时，钩子什么也不做，由终端询问。

### 邮件提醒

桥接的邮箱中有尚未提醒过的邮件且终端处于空闲（20 秒没有输出和按键）时，中枢会向该终端输入一行并按 Enter：`[Quilt] New mail waits in your hub mailbox. Read it with hub_inbox and handle it (answer each with hub_reply).` 对于像以立即唤醒方式启动的 Claude Code 那样、邮件一到就自行开始轮次的代理，不会输入。同一封邮件不会提醒两次，你正在那个终端中输入时会跳过。终端正在等待你回答权限或问题时，中枢不会输入任何内容：终端上方会显示邮件尚未提醒，等你回答且终端空闲后再提醒。无法读取屏幕，或看不到空闲的输入栏时，也不会输入。目前只能识别 Claude Code、Codex、Antigravity 的输入栏，因此不会向其他代理输入这一行。用 `<中枢> settings › Terminal continuity` 中的 `New hub mail` 关闭。

## 切换账号

当终端里的代理（Claude Code 或 Codex）有账号池且其中有两个以上账号时，终端头部会出现账号标签。点击它会列出池中的账号及其 5 小时和 7 天的用量；当前账号和已达上限的账号不能选择。选中一个后，会先显示将要改变的内容（终端、切换后的账号、对话），只有点击 `Switch` 才会切换。`Cancel` 不会改变任何东西。

- 如果代理是在 shell 中运行的，Quilt 会输入 `/exit`，在同一个终端中用该账号重新启动代理，提示符出现后再输入一句请它继续的话。没有 shell、直接打开代理的终端，会在同一文件夹的新终端中继续。
- 切换过程中如果你按键，切换会在那里停下。
- 只有 Claude Code 或 Codex 在前台运行并已连接到中枢的终端才能切换。只开着 shell 或正在运行其他程序的终端，会用一行说明原因。
- 即使达到上限，Quilt 也不会自动切换到同一代理的其他账号。Inbox 会通知你，并提示是等待还是交给其他代理（见 [节点](pieces.md) 中的多个账号一节）。切换记录保存在设置 Continuity 页面的 Account switches 中。

## 做不到的事

- 重启机器后，终端及其中的程序都会消失。
- 节点（远程服务器、容器）的终端不会被保管。
- Windows 上的中枢没有这项功能。Linux 版已包含在构建中，但没有实际运行过的记录。
- 整个命令行都会出现在那台机器的 `ps` 中，因此不要在命令行中放入机密信息。


## 内置 HUD: Built-in HUD

`hub-mcp --statusline` 内置零依赖 Go 状态栏渲染器。Claude Code 与 Antigravity 的底部状态栏通过单次 `terminal_context` 往返与控制台 `TerminalHead` 同步模型、上下文占比、当前账号、5h/7d 额度、未读邮件、待审批、HighFive 和交接状态。

- **三种模式**：`Built-in`（默认由 Go 直接渲染，并保留原命令以便 `Remove` 逐字节恢复）、`Fallback`（先以 1.5s 超时运行原命令，失败或输出为空时回退内置 HUD）、`Wrap existing`（原样透传外部命令输出）。
- **布局与开关**：在 `<中枢> settings › Built-in HUD` 或 `hubctl hud status|preview|set` 中配置 `Two lines` / `Compact` / `Auto`（宽度小于 96 列自动折叠为单行）和各段开关（费用与修改行数默认关闭）；hub 200ms、Git 80ms 非阻塞预算配合 `~/.quilt/hud-cache.json` 离线缓存，绝不卡住 TUI。
- **MCP 工具 (`hub_hud_status`)**：Codex 等 MCP 客户端可通过 `hub_hud_status` 按需获取同样的内置 HUD。
