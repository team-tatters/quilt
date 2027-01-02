---
title: 手机与设备
description: 把 iPhone 和 Android 应用与中枢配对、通过推送审批、接入只装了应用的 Mac 和电脑的方法，以及每台设备的许可。
---

# 手机与设备

手机是显示已配对中枢的会话、Inbox 和终端的画面。即使关着应用，审批和提问也会通过推送送达，点击通知后用拇指就能决定。不装中枢、只运行应用的 Mac、Windows、Linux 电脑，也以同样的方式作为**设备**接入其他机器上的中枢。设备用一次性的 QR 码或链接接入，接入之后不需要密码，使用自己的令牌。

## 获取应用

- **iPhone。** 通过 TestFlight 获取。在 TestFlight 应用中接受邀请并安装，主屏幕上显示为 Quilt（App Store Connect 中的名称是 Quilt Agent Hub）。
- **Android。** 把已签名的 APK 文件传到手机上并打开（Android 10 及以上）。Android 询问是否允许“安装未知应用”时，请允许。新版本用同一密钥签名的 APK 覆盖安装，配对和设置会保留。
- 手机上也要安装 Tailscale 并登录。

## 第一次打开时

还没有连接到中枢的手机应用会打开它自己的首屏：首先说明这个应用是你电脑上 Quilt 的遥控器，单靠它什么也做不了：需要桌面电脑（Mac、Windows 或 Linux）上运行着 Quilt 应用，并把手机连接到它。然后是三个步骤。

1. 在运行智能体的桌面电脑上安装并打开 Quilt。
2. 在那台机器上打开 Add a device，会显示一个 QR 码。
3. 用手机的相机应用扫描 QR 码。Quilt 会打开，并在连接前询问是哪个中枢。在手机上打开从 Mac 发来的链接也可以。

应用内没有二维码扫描器。系统相机读取二维码后，会通过 `quilt://` 链接打开 Quilt，应用在连接前会先询问是哪个中枢（见下文“配对手机”）。通过链接打开时，不经过首屏，直接进入这个询问。

连接之前，≡ 菜单中有 Terminals、Inbox、`No hub yet` 和设置，Terminals 和 Inbox 画面各用一句话说明连接后会显示什么，并有一个 `Connect to a hub` 按钮返回首屏。顶部栏中间的 `no hub` 也会打开首屏。首屏还说明，要在外面连到 Mac，Mac 和手机都需要用同一账号登录 Tailscale，并提供 `Get Tailscale`，以及只在同一 Wi-Fi 下使用时的警告。无法扫描 QR 码时，展开 `Advanced — paste a link`，粘贴在中枢机器上复制的链接。设置中的 `This device › Connect to a hub` 也是同一个位置。

链接无法连接时，会用一句话说明要修正什么，中枢的原话折叠在下方的 `the hub's words` 中。

- 链接不完整：在中枢的机器上从头到尾重新复制。
- 已使用或已过期：QR 码和链接只能在 10 分钟内使用一次。请在中枢的机器上重新生成 QR 码。
- 中枢没有回应：确认那台机器处于唤醒状态，且手机在同一网络（或 Tailscale）中。

### 预览：没有中枢也能看看

首屏底部的 `Look around` 用应用自带的虚构数据展示 Inbox · Home · Terminals。每个画面顶部都有“预览 — 不是真实的 hub”横条，Approve 这类做决定的按钮处于关闭状态并说明原因。预览不会向中枢或网络发送任何内容。`Leave preview` 回到首屏。

### 重新连接

中枢不再接受一部曾经连接过的手机时（在中枢所在的机器上删除了该设备，或令牌已过期），手机显示的是 **Reconnect** 画面，而不是首屏：说明是哪个中枢，并用一句话说明哪里不行。在那个中枢上重新生成 QR 码（Add a device）并重新连接即可。`Connect to another hub` 会忘掉这个中枢并回到首屏。中枢只是暂时没有回应时（Mac 进入睡眠、网络变了），连接保持不变，顶部栏下方的提示和 `retry` 就是办法。

## 首先：让中枢接受其他设备

在中枢所在的机器上，于 `This device › Install and update` 的 Other devices 分组中点击 `let other devices in`。中枢会在这台机器的 Tailscale 地址上监听，并重启一次。如果首次安装时已经开启，就已经设置好了。

**没有 Tailscale 的机器。** `let other devices in` 会提议这台机器的私有网络地址（例如 `192.168.0.12:7788`）来代替 Tailscale 地址，并同时警告：该网络上的任何人都能访问这个端口。咖啡馆、酒店这样的公共 Wi-Fi 也一样。即便如此，设备仍需要这里生成的 QR 码或链接才能进入。如果连私有网络地址也没有，就无法开启，并会说明原因。最安全的做法是安装 Tailscale。

### 选择访问方式：Reach

`<中枢> settings › Incoming: reach this one` 中的 `Choose how it is reached…` 会打开 Reach 窗口。

1. **Find** 显示当前监听的地址和正在使用的网络配置。`Scan` 只读取这台机器的地址，不写入任何内容。
2. **Choose** 把 Tailscale 放在最前面作为推荐。IPv4 地址和 DNS 名称只有在开启 `Also offer IPv4 addresses and DNS names` 后才会出现，选中一个就会附上谁能访问该端口的警告。勾选 `I understand who can reach this port` 才能继续。之前保存的配置在 `Saved profiles` 中。
3. **Changes** 把会改变的设置按现在和之后并排显示。
4. 选中的方式会保存为网络配置并立即使用。中枢不重启就移动监听地址，并把新地址告诉已连接的中枢。**Check** 中的 `Undo` 会回到之前使用的配置。

把常来往的地方（例如家里的局域网、tailnet A、tailnet B）保存为配置，切换时在 Reach 中选择即可。配置只在有人选择时才会改变。也可以直接编辑设置文件中的 `hub.network_profiles`。

## 配对手机

1. 在中枢所在的机器上打开 **Add a device**。从 `This device › Hubs here`、`<中枢> settings › Connections` 的标题、命令面板或 `This device › Setup` 中的 Other devices & hubs 站点都能打开同一个站点。从某个入口打开时，标题会显示从哪里打开（`opened from …`），返回按钮会回到那里。如果中枢还不接受其他设备，会先出现 **网络** 步骤：在说明 Tailscale 是什么、为什么需要的三段文字下方选择方式。`Use Tailscale` 会按实际状态勾选三项——Mac 上已安装、已登录、手机在同一个 tailnet 中可见——回到应用时会重新读取；Mac 加入 tailnet 后 `Continue` 才会启用。`Same Wi-Fi only` 会说明在外面连不到 Mac，并给出公共 Wi-Fi 的警告，勾选警告后才能继续。已经接受设备的中枢，可以在 **什么** 步骤的 `How a phone reaches this Mac` 中看到同样的检查。
2. 在设备类型中选择手机，**连接** 步骤会显示 QR 码。上方是手机将用来称呼这个中枢的名称（别名）和 `Rename`，下方是 `Copy link`；无法使用相机时要粘贴的文本折叠在 `Advanced — paste on the phone instead` 下。
3. 用手机的相机应用（例如 iPhone 自带相机）扫描 QR 码，Quilt 就会打开。无法扫描时，把链接或文本粘贴到手机首屏或 `This device › Connect to a hub` 的 Advanced 中。那里会把生成 QR 码的位置写成 `On the hub's machine: Settings › Setup › Other devices & hubs.`。连接之前，手机无法知道中枢在哪台机器（Mac · Linux · Windows）上，所以只说“中枢的机器”。
4. 应用不会立即连接，而是先显示是哪个中枢：中枢的名称、地址和密钥指纹的开头部分。确认是你的中枢就点击 `connect`，否则点击 `cancel`。
5. 回到中枢的机器上，同一个窗口会等待 QR 码被使用，然后显示 `What <设备> may do`，上方是中枢和设备两个名称，各带 `Rename`。名称不是秘密，无论在哪一端修改，另一端的设备列表和通知中都会显示同样的名称。下方是这台机器的终端、它可以打开终端的节点，以及在哪里选择通知（手机上的 `This device › Notifications`）。一切从关闭开始；`Done` 保存你打开的内容并关闭，`Keep the defaults` 不保存直接关闭。如果 QR 码过期仍未被使用，它会提示之后可以在 `<中枢> settings › Connections` 中设置。

![扫描二维码后手机上的 Quilt：中枢的名称、地址和密钥指纹，以及 connect 和 cancel。](/captures/guide/phone.webp)

QR 码和链接只能在 10 分钟内使用一次。扫描已用过或已过期的码时，应用会说明原因并且不做任何操作，请重新生成。手机只持有一个中枢的令牌，该中枢连接的其他中枢会经由该中枢显示在 ≡ 菜单的 Hubs 下。

## 网络变化时

手机和只装了应用的电脑靠密钥而不是地址来认出中枢。它们会记住连接代码中的地址和中枢告知的地址；当持有的地址不再应答时，就用同一密钥向其他地址打招呼。如果那里也没有，就向这台设备能直接访问的其他中枢询问该密钥的地址。找到后会悄悄移到那个地址继续使用，因此不必重新配对。

如果某个地址用另一把密钥应答，就不会使用那个中枢，并在连接栏中用一行说明（`… answered with another key`）。这表示它不是你配对的中枢。如果你重新搭建了中枢，请用新的 QR 码重新配对。

## 在手机上使用

手机是遥控器：你正在操作的终端占满整个屏幕，其余一切一点即达。

**顶部栏**在每个画面上都一样。左边是 ≡，区域菜单。右边是 Inbox 图标和等待你处理的数量；它可以在任何画面上把 Inbox 作为弹层打开。中间是你正在看的内容：

- **在终端上**，显示终端的名称、中枢和状态，以及 ▾。点击它会打开按中枢分组的终端列表：每行有状态词和 ×，每个中枢有 `New terminal on <机器>`，已结束的终端收在 `Past terminals` 下。× 会结束终端，并且总是先确认；代理的终端可以写交接后结束，也可以不写。在名称上左右滑动，可切换到下一个或上一个运行中的终端。长按一行可使用 +30 min、`Change to watch only`、`Take back`、`Share with…` 和 `Reorder`。
- **在其他地方**，显示该区域的名称。在中枢画面以及 Flows、Artifacts、Documents、Security 上，有不止一个中枢时用 ▾ 选择中枢；在 Boards 和某个看板上，用 ▾ 选择看板。

**顶部栏下方的条带**只在终端上出现，依次是 主题 · 账号 · Boards · ⚙。

- **主题**打开 `Name, topic and icon`：名称、主题、项目、是否在其他中枢的 Inbox 中显示，以及图标。
- **账号**（Claude 和 Codex）打开代理的各个账号及其各自的用量、`Sign in or add an account…`，以及打开 Send… 的 `Hand work to another agent…`。
- **Boards** 从下方的面板打开桌面上终端旁的抽屉所显示的内容：一个看板，先是在等你的事，然后是这个终端的工作、通往目标的工作组和其他看板（[HighFive 与 Jobs](highfive.md)）。
- **⚙** 打开终端的设置：其中运行的内容及其模型、以什么身份接入、账号、用量、上下文和状态，然后是 `Name, topic and icon…`、`Switch account…`、Boards、`Show in other hubs`、`Terminal bridge`、`Copy folder` 和共享，最下方是 `End terminal…`。

**≡ 菜单**从左边滑出。自上而下是：Terminals（其下有最多四个可直接进入的最近终端和 `Show all · New terminal`）；Inbox；Boards；Hubs，每个中枢一行；以及 More 下的 Agents、Nodes、Flows、Artifacts、Documents、Security 和设置。当前所在位置会高亮。长按中枢行可调整中枢的顺序。

**选择一个区域**会关闭菜单，该区域占满整个屏幕。它的顶部有 `Back to <终端>`，可回到你最后看过的终端。Terminals 会转到最后一个终端；没有打开的终端时，则打开终端画面，其标签页是 Open、Past 和 Bridges。在 Past 下，`Clear past terminals` 只在这部手机上隐藏它们，不会删除任何东西。中枢会打开其画面，标签页与桌面相同（Summary、Activity，每个默认代理一个），另有 `Settings ↗`。Agents 和 Nodes 是按中枢分组的列表。

**Boards** 把每个未关闭的看板列为一行：带领它的终端及其正在做的事、下一步，以及等待决定或被阻塞的内容。没有终端带领的看板，或带领它的终端未连接的看板排在最前面。`按中枢分的看板` 和 `开始新目标` 在列表下方。打开看板时先显示 `Your turn`，可切换到顶部的 `Flow`、`Board` 标签页。`Board` 标签页的列按钮和 `View`、`?` 窗口见 [HighFive 与 Jobs](highfive.md)。

- **Inbox。** 点击图标打开的弹层中显示等待处理的事项；审批可以直接在那里用 Approve、Deny（附备注）、Later 决定，`Open Inbox` 则像 ≡ 菜单中的 Inbox 一样打开整个 Inbox。在 Inbox 中，需要你亲手处理的事项在前，只需阅读的事项在其下方。
- **终端。** 有按键栏、文字输入框，以及附加照片和文件的功能（[终端](terminals.md)）。长按文字可使用 Copy、Copy as shown、Paste 和 Select All。
- **设置。** 查看该中枢的设置。只能在中枢所在机器上进行的步骤会显示“Applies on <机器>”。例外的是，技能与插件的变更在已配对的手机上也可以应用（[技能与插件](skills.md)）。

**Android 上的返回**会先关闭最靠近的内容：先是弹层，然后是终端列表或 ≡ 菜单，然后是区域画面，它会回到最后一个终端。在终端上，返回会让应用转到后台。

![在手机上：codex-1 想要运行一条命令。可以批准、附备注拒绝，或推迟到以后。](/captures/android-phone-approval-412.webp)

## 推送

已配对的手机即使关着应用也会响铃。中枢直接发送推送：iPhone 通过 Apple 的推送服务（APNs），Android 通过 Firebase Cloud Messaging（FCM）。中间没有其他服务器。

- 要通知什么，在手机上的 `This device › Notifications` 中选择。这项选择由中枢为该手机保存。
- 这一节最上方的 `push` 行说明当前状况：`on (APNs production)`、`on (FCM)` 表示正在发送，`off` 则说明缺少什么。
- 推送的文字中只包含发生了什么事和是谁（例如 `claude.main asks to run a tool`）。工具的参数或输出会经过 Apple 或 Google 的服务器，因此不放进去。内容请打开应用查看。
- 有人在 Mac 的控制台前时，不发送推送而是先忍住。
- 已连接中枢的审批，也由已配对的中枢代为跟进读取并发到手机上。标题前会加上该中枢的名称。
- 同一条通知不会来两次。即使与多个中枢配对，一件事也只响一次；既等待输入又等待审批的请求只是一条通知。应用在前台时，手机不显示横幅，只在应用内显示一次。
- 在同一个看板上连续写入时，第一条立即通知，之后 2 分钟内的写入合并为一条写明条数的通知。决定、审批等等待人处理的事项不会合并，始终立即通知。
- 代理发给终端的邮件送达邮箱时不会通知。审批、向你提出的问题和真正结束的轮次照常通知。

开启推送靠的是运营中枢的人放在中枢主目录（`~/.quilt`）中的密钥文件。iPhone 用 Apple 的密钥（`apns/AuthKey_<Key ID>.p8` 以及 `hub.json` 中的 `push` 节），Android 用 Firebase 服务账号密钥（`fcm/service-account.json`）。通过 TestFlight 安装的 iPhone 应用需要生产用密钥（`production_key_id`）。部分 Android 手机为了省电，会延迟已关闭应用的通知。通知来得晚时，请在该手机上 Quilt 的电池设置中允许后台运行。

## 接入只装了应用的 Mac 和电脑

不装中枢、只运行应用的 Mac、Windows、Linux 电脑，是查看其他机器上中枢的画面。

1. 在那台电脑上登录 Tailscale，安装并打开 Quilt。因为没有中枢，会先打开引导窗口。如果不在这台电脑上搭建中枢，就用 `Later` 关闭它。
2. 在中枢所在的机器上，用 Add a device 选择该类型，会显示一段要粘贴的文本。
3. 把它粘贴到那台电脑上的 `This device › Connect to a hub`（Install and update 最下方的 A hub on another machine 行也是同一个位置）。

有自己中枢的机器不是设备，而是中枢。这类机器之间用[传递工作与连接中枢](handoffs.md)中的 Connect 连接。

## 每台设备的许可

已接入的设备显示在 `<中枢> settings › Incoming: connected here` 中，附有最后一次出现的时间和途径。

![中枢的 Connections 设置：已配对的控制台和手机、每台设备可以打开终端的节点，以及其他中枢发来的工作是立即运行还是在 Inbox 中等待。](/captures/devices.webp)

- **machine terminals。** 中枢运行的机器本身的终端。一开始是关闭的，只能在中枢所在的机器上开启。点击即发送到中枢，因此无需另外保存。关闭后，该设备上的终端画面会在 1 秒内断开，而终端及其中的程序会保留。
- **节点的终端和文件。** 按节点分别许可。权限为仅查看的电脑在任何设备上都无法打开。
- `cut off` 只断开这一台设备。手机的推送地址也会一起删除。
