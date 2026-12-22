---
title: 节点
description: 代理工作的地方节点的类型、添加方法、节点画面、把工作交给 shell 节点的方法，以及只读服务器。
---

# 节点

节点是代理与其他部分隔离开来工作的地方。本机上的文件夹、容器、虚拟机、通过 SSH 连接的其他机器、文档文件夹都可以成为节点，只发送数据的 Linux 服务器（只读节点）也是节点。节点中的代理做超出读取的事时，会按照[审批规则](gate-policy.md)被允许、被阻止，或在 Inbox 中等待人处理。

## 类型

| 类型 | 是什么 | 需要的东西 |
|---|---|---|
| Local folder | 本机上的文件夹。立即启动，与本机共用 | 无（shell 会话需要 tmux） |
| Container | 装有浏览器和桌面的隔离 Linux 环境 | Mac 上是 Docker Desktop，Linux 上是 Docker |
| Virtual machine | 一整台 Linux 机器。隔离最强，唤醒耗时最长 | Mac 上是 QEMU，Linux 上是 KVM 和 QEMU |
| Remote machine | 运行着 `quilt-piece` 的服务器或其他电脑。由对方主动连接到这个中枢，中枢不会在那里安装任何东西或登录 | 那台机器上的 `quilt-piece` |
| Knowledge base | 所有会话都会查找和读取的文档文件夹。不运行代理，想要做的修改会作为提议进入 Inbox。在侧边栏中显示在 Documents 下方（[Documents 与 KB 搜索](documents.md)） | 无 |
| Read-only | 只发送自身构成（系统、软件包、容器）的 Linux 服务器。中枢不会在那里打开终端、命令或文件 | 服务器上的 `curl` |
| Model server | 本机的 LM Studio、Ollama 或团队的 SGLang 服务器。没有会话也没有文件夹；代理节点、默认代理和流程使用它的模型（[本地模型](local-models.md)） | 该服务器 |

这台机器无法运行的类型，在选择时会显示原因和获取途径（`This device › Install and update` 或 `hub image`）并阻止选择。各操作系统支持的功能见[安装、更新与回滚](install.md)中的表格。

## 添加

1. 从侧边栏 Nodes 行的 `+`、命令面板（⌘K）中的 `Add a node`，或 `This device › Setup` 中的 Add a node 环节打开。
2. 在 **Find** 中选择类型。
3. 在 **Choose** 中确定名称、文件夹（或地址）和代理。文件夹栏从 `choose…` 打开的文件夹树中选择。这棵树属于中枢运行的机器，因此即使在手机或其他机器上，也能选择那台机器的文件夹。agents 栏按 Claude Code、Codex、Antigravity 的顺序排列，那台机器上没有的会显示 `not found on <机器>` 并被停用。
4. 在 **Changes** 中查看将被修改的设置并应用。
5. 在 **Check** 中查看唤醒的结果。远程和只读类型会给出一行要粘贴到那台机器上的命令。不满意就用 `Undo`。

休眠、模型、端口先保持默认值，之后在 `<中枢> settings › Nodes` 的节点卡片中修改。该节中的 `add node` 不经过向导，而是在设置中添加一张节点卡片，让你直接填写各栏。在终端中，`hubctl piece add <名称> --folder <文件夹>` 会创建文件夹节点。

## 节点职务：Node jobs

节点职务是放进节点的一组角色。它是一个包，里面有技能、连接器（MCP 服务器）、角色与指示和门控策略；默认列表是 Claude 公开的 22 个职务模板（engineering 等）。选择职务时，包从 Quilt 的发布中获取。

- **放入。** 添加 Local folder、Container 或 Virtual machine 时，**Choose** 中有 `job` 选择。选中后会立刻显示这个职务带来的东西（技能和 MCP 服务器的数量、会执行命令的东西），应用时先保存节点，在唤醒之前放入职务。Codex 和 Antigravity 只接收角色与指示。会执行命令的东西（钩子、可执行文件、以命令运行的 MCP 服务器）只有打开 `Put what runs commands too` 时才放入。Local folder 节点放在该文件夹的 `.claude` 中，不会动你自己的 `~/.claude` 和 `~/.codex`。
- **已有的节点。** `<中枢> settings › Nodes` 的节点卡片上有 job 一行，用 `Put a job…`、`Change…` 放入或更换，用 `Remove` 取出。下次唤醒时生效。
- **整理列表。** 同一页的 `Node jobs` 一节就是可选的列表。其中有 `Use another list…`（https 地址或文件）、`Check for a new version`、`Add a job…`、`Edit…`、`Remove`、`Polish with the helper…`（辅助模型给出的名称和说明建议中，只改勾选的）和 `Make a job…`（从这台 Mac 的 Claude 已安装的插件和技能中挑选，做成职务）。换成另一个列表或新版本时，会先显示要加入、去掉和变更的内容，按下 `Use this list` 才会改变。从列表中去掉职务，已经放入该职务的节点不受影响。

在终端中，`hubctl templates` 处理同一个列表（`use`、`update`、`add`、`edit`、`remove`、`polish`）。`use`、`update`、`polish` 只打印会改变什么，加上 `--yes` 才会改变。

## 每个代理的账户

节点中的每个代理可以用自己的方式连到账户。在 **Choose** 和 `<中枢> settings › Nodes` 的节点卡片上，`where the model runs` 下方有 `account of each agent`，每个代理一块：

| 选择 | 含义 |
|---|---|
| 跟随节点 | 节点使用的方式：代理自己的账户，或节点选的服务器或提供方（默认） |
| 令牌文件 | 放在中枢所在机器上的文件，内容是代理订阅令牌的一行。会话启动时由中枢读取，只记录路径 |
| 在 `<名称>` 上 | 只有这个代理使用该模型服务器节点或 hub.json 提供方 |

这样同一个节点里 Claude 用订阅、Codex 用 LM Studio 可以一起运行。

令牌文件只对从环境变量接收订阅令牌的代理开放，目前只有 Claude Code。在中枢所在机器上运行 `claude setup-token`，把令牌存成一行，例如 `~/.quilt/keys/<节点>.claude`。Codex 和 Gemini CLI 没有这种方式，在节点里登录（`codex login --device-auth` 不需要粘贴）。Quilt 不加入按 API 密钥计费的方式。

文件不存在或为空时，该代理的会话不启动并说明原因，例如 `token file ~/.quilt/keys/flowvm.claude for claude in piece flowvm is missing`。pack 和设置导出不带令牌文件。在终端中：`hubctl piece set <节点> accounts.claude.token_file=~/.quilt/keys/<节点>.claude`。

## 把订阅令牌放进节点

<!-- Maintainers: the piece-settings steps below come with order 2026.12.18-02 task-03 (writing the token into the piece) and task-04 (console). Until both merge, this section describes the intended flow; today a node takes its token from the token file described above. Button and field names may change with task-04. -->

有些节点无法为代理自己的登录打开浏览器：容器、microVM 和远程节点，以及流程每次运行时从模板节点新建的临时副本。对于这类节点中的 Claude Code，你自己生成订阅令牌，在创建节点时或在节点的设置中输入。中枢把它写入该节点内一次，自己这边不留任何东西。你不需要打开节点的控制台。

1. **在自己的机器上生成令牌。** 在能用浏览器登录的机器的终端里运行 `claude setup-token`，在 Anthropic 的登录页面用你自己的账号登录。它会打印一个大约一年有效的令牌。
2. **输入到节点。** 创建节点时，或之后在 `<中枢> settings › Nodes` 的节点卡片上，代理是 Claude 时会出现 `Subscription token` 栏。粘贴令牌并保存。中枢把令牌写入节点内（容器、microVM 或远程机器）一次，只能在那里读取，不会留在 `hub.json`、状态文件夹、日志或事件中。节点的 Claude 每次启动时读取节点内的值。令牌不会再显示。
3. **令牌缺失时。** 如果节点被重建或令牌过期，节点画面会提示缺少令牌。生成新的令牌，再输入到同一栏。

流程的临时副本是模板节点的克隆，令牌也会随之带过去，所以只需在模板中放一次。用旧方式（令牌文件）设置的节点仍可照常运行；要改用这种方式，把令牌在节点的栏中输入一次即可。中枢不会替你迁移。Codex 和 Antigravity 的节点不通过这种方式接收令牌，需要在节点内登录一次（`codex login --device-auth` 无需粘贴）。令牌属于你的账号，请不要交给别人。

## 节点画面

在侧边栏中点击节点那一行即可打开。顶部有状态以及 `wake`、`sleep`、`stop`，标签页有会话（Conversation 或 Console）、Terminal、Files、Desktop。节点在有工作到来时唤醒，一段时间不用就会休眠。

Terminal 标签页断开时（服务器重启、连接断开，或用 `exit` 结束了 shell），上方横条会保留 `Disconnected` 和 `reconnect`。点击它或在终端中按 Enter，就会在同一个标签页中重新连接。

## 把工作交给 shell 节点

即使是没有代理、只有 shell 的节点，也可以用自然语言交给它工作。

- **`@节点 想说的话`**：在会话画面中这样写，中枢会把这句话转换成一行命令展示出来，要点击执行才会运行。输出显示在该画面中，画面中的代理会读取并回答。
- **`#节点 命令`**：按原样执行，只返回输出。

会话画面右侧的 **sent** 列表中，会累积该会话发给其他会话的内容及其状态（queued、waiting、answered）。

## 智能体发送的命令：console commands

在 `<中枢> settings › Nodes` 的节点卡片中，**console commands** 用来选择由谁决定智能体发送到此节点的命令（`hub_exec`、发送到其 shell 会话的命令、流程的命令步骤）。你自己输入的命令无论选哪一项都不会等待。

- **始终询问**（默认）— 只要不是只读命令，就等待人工同意。
- **按审批规则** — [审批规则](gate-policy.md)为 allow 时执行，为 ask 时等待。
- **直接发送 — 仅敏感命令需询问** — 不询问直接执行。但删除（如 `rm -rf`）、强制 git（`push --force`、`reset --hard`）、磁盘与文件系统、批量修改权限、电源、批量结束进程、删除软件包 · 容器 · Kubernetes 资源，以及 `sh -c` · `eval` · `$(…)` · `curl … | sh` 这类中心无法解析的形式，仍会等待人工。匹配 ask 规则的命令也会等待，匹配 deny 规则的命令始终被拒绝。来自已连接的其他中心的请求与“始终询问”一样等待。直接执行的命令也会被记录。

“直接发送”是防止失误的机制，不是安全边界。必须阻止的命令请用审批规则中的 deny 规则阻止。只读节点没有此设置。

## 只读节点：只发送数据的服务器

只读节点是只向中枢发送操作系统、软件包、容器，以及网络连接、登录、权限提升等记录的 Linux 服务器。终端、命令或文件请求都不会到达这台服务器。中枢会附上理由（`read-only node: it only sends`）拒绝，服务器上的 `quilt-piece` 自身也不会接收。当你想让代理读取生产服务器的状态但不能动它时使用。

1. 中枢必须正在接受节点的连接（`<中枢> settings › Incoming: reach this one`）。
2. 在 Add a node 中选择 **Read-only** 并填写名称。
3. 最后一步会给出一行要粘贴到服务器上的命令。把它粘贴到服务器（Linux）的 shell 中。这行命令中的连接码在 10 分钟内只能使用一次。同时还有一行适用于已安装 `quilt-piece` 的服务器的命令。

![添加只读节点的最后一步：要粘贴到服务器上的一行命令，以及适用于已安装 quilt-piece 的服务器的同类命令。密钥指纹和一次性代码已遮盖。](/captures/guide/pieces.webp)

节点画面中有 Snapshot、Network、Audit、Containers 四个面板。Snapshot 显示服务器的组成（操作系统、软件包、镜像和容器），Network 和 Audit 显示收到的连接汇总以及登录、提权和软件包变更，Containers 按从新到旧显示容器的启动、停止和镜像替换。每个面板上的 **View in Security ›** 会在 Security 画面中打开安全核心认为该服务器需要打补丁的内容。要更改类型，需删除该节点，再以其他类型重新添加并获取新的连接码。

**添加 SSH shell。** 需要该服务器的 shell 时，在 `<中枢> settings › Nodes` 中该节点卡片的 Remote shell (SSH) 一节填写地址、用户和登录方式（密码或密钥文件）。之后会出现 Console 和 Terminal 标签页，每条命令都由审批规则判定，凡不是只读的都要等待人的许可。打开了 shell 的节点在画面中称为 Remote shell。去掉 SSH 后又回到 Read-only。

## 每次运行一台新机器：Template

容器、microVM、VM 节点可以作为流程的模板(Template)。在 `<中枢> settings › Nodes` 的节点卡片上打开 **Template**，之后每次运行步骤中打开了 `A fresh copy for each run` 的流程，都会复制这个节点，让这次运行使用自己的机器。副本由模板当时的磁盘制作，所以装好的工具、登录和职务都会带过去，不同运行的文件不会混在一起。

- 副本名为 `<模板>~<运行 id>`，在侧边栏中以缩进行显示在模板下方。点击会打开副本的画面，可用 Terminal 进去查看。
- 运行成功后，副本立即休眠并清除磁盘。失败、停止或超时则保持休眠保留 24 小时后再清除，期间显示 `kept` 和 `kept until <时间>`。想提前清除，在副本画面按 **Discard**。运行仍在使用的副本不能清除。
- **at most** 是这个模板同时最多使用几个副本(留空为 4)。所有模板合计的整个中枢上限在 `<中枢> settings › Flows` 的 Fresh machines 栏(留空为 8)。超过任何一个，步骤会显示 `waiting for a machine` 并等待空位。
- 模板不能是 ephemeral(由副本承担)。本地、远程和只读节点没有可复制的机器，不能作为模板。

**cpuset.** 容器节点可以在 `cpuset` 中写 Docker 的 CPU 编号(`0-1`、`2,3`)，只在这些 CPU 上运行。这些是 Docker Desktop 虚拟机的虚拟 CPU，不是 Mac 的物理核心；用来让不同容器不争用同一批 CPU。macOS 无法把虚拟机固定到特定核心，所以 microVM、VM 只设 `cpus`(数量)。

## 启用、停用和删除节点

在 `<中枢> settings › Nodes` 的节点卡片中启用、停用、修改设置和删除。删除后，该节点的连接会断开，令牌会被作废，即使以同样的名称重新添加，旧令牌也不再有效。


## 产物静态主机: Artifact host

**Artifact host** 是服务型节点（无会话、无需唤醒），任何代理或账号均可将 HTML 包、自动安全渲染的 Markdown、图片和 PDF 以不可变版本（`v1`、`v2`…）发布到独立源静态 HTTP 端口。

- **独立源隔离与访问认证**：外部 CDN 脚本运行在与控制台分离的端口，控制台内嵌预览严格使用 `<iframe sandbox="allow-scripts">`（禁止 `allow-same-origin`）；可选 `token` 或 `password` 认证：Network & sharing 标签页的 Credentials 把令牌原样、把密码以慢哈希存入 hub 的凭据库（见下），旧的 `0600` 密钥文件仍会读取并迁入凭据库。
- **在哪里打开**：`bind: tailnet` 只在这台机器的 Tailscale 地址上打开。没有 Tailscale 地址时，只在这台机器（`127.0.0.1`）上打开，绝不在所有网络上打开，并在画面上用一行说明原因。Tailscale 启动后，重新读取节点时会移到 Tailscale 地址。
- **不可变版本与软删除**：不同账号/代理向同一 `slug` 发布时按 `v1`、`v2`… 递增并记录 `created_by`；`Archive` 保留磁盘文件并返回 404，`Restore` 即刻恢复。
- **发布与外部导出**：支持控制台上传、`hubctl artifact` 和 MCP `hub_artifact_*`；导出到 MinIO（path-style S3）、AWS S3、Cloudflare R2 或 GitHub Pages 须经人工确认（`hubctl artifact export --approve`）并记录外部 URL。
- **缩略图**：列表显示静态图片，不显示实时页面。图片由 hub 生成缩小副本；HTML、Markdown、PDF 可在发布时附带自己的图片（`hubctl artifact publish … --thumbnail shot.png`，MCP `thumbnail_path`）；两者都没有时，按格式、标题和第一个标题绘制卡片。

### 从其他机器发布，以及同一个列表

产物的用途是：无论用了多少个账号和机器，都把会话做出的东西集中在一处。因此其他机器上的中枢也可以发布到这个节点。

- **许可。** 在拥有该节点的中枢上，打开[连接卡片](handoffs.md)中该方向的 Write 项目 `写入共享页面`（`write.artifacts`）。默认关闭。今后以 Full trust 新建的连接会包含它，但在这一项出现之前建立的连接仍是关闭的，请手动打开。打开后，那个中枢的会话在 `hub_artifact_publish` 中给出本中枢的名称（`hub`）即可发布到这里。版本会记录发布的中枢、代理和账号，并立即出现在列表中。对外公开仍由这台机器上的人来做。
- **接收方关闭时。** 发送方中枢会把这批内容保留 24 小时（Inbox 中显示 `Artifact to send`），对方恢复后再发送。超过 24 小时会以 `Artifact not sent` 提示，这批内容不会删除，而是归档保存。
- **没有产物节点的中枢。** 会话不带 `hub` 发布时，会送到收集地。还没有收集地时，Inbox 只在第一次询问：`<中枢> — from now on`、`This time only`（只有一个可送达处时）、`Don't publish`。会话等待 5 分钟后带着已保留的内容返回，你回答后，等待中的内容会一起送出。以后要更改收集地，请用 `hubctl artifact target set <中枢>` 或 `hubctl artifact target clear`。目前还没有对应的设置界面。
- **同一个列表。** 产物界面先显示本中枢的产物，然后按中枢分组显示那些向本中枢授予 Read 项目 `会话列表`（`read.sessions`）的已连接中枢的产物。无法连通的中枢分组会保留最后一次看到的列表及其时间；收回许可后该分组消失。其他中枢的版本用对方的地址预览，分享是对方的人的事，所以 Share 处于关闭状态。即使没有产物节点，只要存在这样的已连接中枢，侧边栏也会出现 Artifacts 一行。

### 分享：谁来打开

选择一个版本并按 **Share**，旁边会打开抽屉（手机上为从底部弹出的面板），第一个问题是谁来打开。无论哪条路，最后都是一行链接以及 `Copy link`、`QR`，可撤回的还有 `Revoke`。

1. **My devices** — 同一 tailnet 中你的 Mac、手机和其他电脑。直接使用主机地址，没有需要创建或撤回的链接。
2. **People outside — while this Mac is on** — 通过隧道的 Quilt 公开链接（见下文“通过隧道的公开链接”）。`1 hour`、`1 day` 或 `7 days`（默认 1 天）后失效，随时可以撤回。Funnel 关闭时，对公网暴露警告确认一次即可打开并生成链接。链接地址只在生成时显示一次，下方本产物的外部链接列表只保留状态：`Active`、`Expired` 或 `Revoked`（不会删除）。
3. **People outside — always** — 放在 GitHub Pages 或公开存储桶中的公开副本。hub 休眠时也能打开，不会失效；选择前会显示一次公开警告。`Revoke` 会从目标中真正删除该版本的文件（存储桶删除对象，Pages 提交删除），Quilt 的记录保留为 `Revoked`。已经打开或保存过的人手中仍会留有副本。

为存储桶（S3、R2、MinIO）生成会过期链接（presigned）的方式已经取消，因为这种链接会带上访问密钥 ID。没有公开地址（`public_url`）的存储桶目标会在上传任何内容之前被拒绝：请填写存储桶的公开地址，或改用 Quilt 公开链接分享。旧设置中的 `link_ttl` 只会被读取，不再使用。

### Network & sharing：可达范围、隧道、外部目标、凭据

在产物界面的 Network & sharing 标签页中更改。保存前，`Review changes` 会逐行列出变化，开放范围变大的行标有 `Opens wider`，公开副本标有 `Anyone`。新隧道或不同的主机名，必须勾选公网暴露警告才能保存。在 Share 中缺少隧道或目标时会来到这个标签页，保存后回到同一版本、同一条路。

- **Reach** — `local` 或 `tailnet`。
- **Public way** — 无、Funnel 或 Cloudflare（主机名和隧道令牌）。
- **外部目标** — 添加、修改或删除 S3、Cloudflare R2、MinIO 和 GitHub Pages。
- **Credentials** — 主机的令牌或密码、每个目标的访问密钥或 GitHub 令牌，以及测试上传（向 `.quilt-test/` 上传一个小文件；GitHub 则只做不写入的权限检查）。凭据进入 hub 的凭据库：macOS 钥匙串、Linux Secret Service；没有这些的环境（无界面 Linux，目前也包括 Windows）使用只有本人可读的设备密钥以 AES-256-GCM 封存的文件。凭据不会以明文写入设置、hub 状态、事件、日志或 MCP 回复，也不会再次显示。

GitHub 请使用只授权 **一个仓库**、只有 **contents: write**、有效期短（7–30 天）的 fine-grained 令牌，并填写到期日：hub 会提前三天提醒，并拒绝已过期的令牌。GitHub 的 API 仍使用经典（非抗量子）密钥交换，因此令牌应短期有效。

以前使用的凭据文件（`credentials_file`、`token_file`、`auth_secret_file`、`objstore.key`）会被读取一次并迁入凭据库，随后 Credentials 会询问是否删除该文件。

### 通过隧道的公开链接（高级）

公开链接在 tailnet 之外打开某个产物（或其某个版本）。链接由 hub 签名（HMAC-SHA256），在你设定的时间失效，可以逐个撤销，也可以一次全部撤销（同时更换签名密钥）。已撤销或已过期的链接在下一次请求时返回 403。

链接通过 Network & sharing 的 Public way（`artifact_host.public`）对外：

- **Tailscale Funnel**（`"tunnel": "funnel"`）— 需要在 tailnet 策略中允许本机使用 Funnel。hub 会把主机挂在本机 Funnel 地址的 `/<节点>` 下。
- **Cloudflare Named Tunnel**（`"tunnel": "cloudflared"`，`"hostname": "share.example.com"`）— 在 Cloudflare 创建隧道，把令牌填入 Public way 的 `Tunnel token` 栏，并把公开主机名路由到本机的本地地址（`http://127.0.0.1:<端口>`）。hub 在旁边运行 `cloudflared`，令牌只通过环境变量传递，不出现在命令行。

打开隧道时总会显示公网暴露警告并等待你的确认；hub 重启后不会自动重新打开，关闭后所有链接立即失效。隧道后面 hub 只提供链接所允许的内容，并附带严格的 Content-Security-Policy；不接受来自外部的主机整体令牌或密码。自建 DNS 与反向代理、frp、zrok 等方式，只要转发到该本地地址也同样可用。

## 多个账号，以及把工作交给其他代理

订阅账号优先于付费 API 密钥。这台 Mac 上的 Claude 和 Codex 会话，按账号在该代理自己的设置文件夹（`~/.quilt/accounts/<代理>/<名称>`——Claude 为 `CLAUDE_CONFIG_DIR`，Codex 为 `CODEX_HOME`）中运行，中枢会从环境中去掉付费密钥变量（`ANTHROPIC_API_KEY` 等），只用订阅运行。在这台 Mac 上，Quilt 不读取、不保存、也不传递订阅令牌，只传递文件夹。用量暂停按账号区分：一个账号达到上限，只会暂停使用该账号的会话。

只登记属于你自己的账号，例如个人订阅和公司分配给你的席位，并为每项工作选择用哪个账号运行。每个账号都照常受其提供方的条款和上限约束；Quilt 不会提高或绕过这些上限。账号达到上限时，Quilt 不会自行把工作换到同一代理的另一个账号，而是询问是等待，还是把工作交给其他代理（Codex、本地模型）。是否换到同一代理的另一个账号，由你亲手选择。另见[各公司条款与免责声明](vendor-terms.md)。

- **账号池与节点覆盖**：`<中枢> settings › Accounts`（Accounts and models 页面）按池列出其中的账号及登录状态，以及接手工作的本地模型（按本机内存选择大小）；在终端中 `hubctl accounts` 可以做同样的事。添加账号时中枢会创建该账号的文件夹，行上的 `Sign in here` 会在 Quilt 内的终端中，针对该文件夹运行代理自己的登录（`claude auth login`、`codex login`）。登录过期后，在同一位置重新登录。以前用令牌文件写入的 Claude 账号，文件保持不变，并显示需要在文件夹中重新登录。保存前会显示将写入 `hub.json` 的内容，只有点击时才保存。节点自己的覆盖（`token_files`、`pool`、`account_fallback`）随时可以读取并改回使用账号池；令牌文件用于无法在浏览器中登录的容器、VM 和远程节点。
- **达到上限时与 Account switches**：会话或终端达到上限或登录过期时，会停留在原处，Inbox 中的一行通知会提示等待（过期时为重新登录）还是交给其他代理。所有切换都记录在 `<中枢> settings › Account switches`（Continuity 页面）和 `hubctl accounts history` 中。
- **在 Quilt 终端中手动切换**：在终端头部的账号标签中选择你的另一个账号并确认即可切换（见 [终端](terminals.md) 中的切换账号一节）。在 shell 中运行的终端，会在同一个终端里 `/exit` 之后，用前面带空格的 ` hubctl account exec <账号> -- <代理>` 在该账号的文件夹中重新启动（令牌不会出现在屏幕、历史或 `ps` 中）；直接运行代理的终端会在新终端中继续。在 Quilt 之外打开的终端只会收到通知和要运行的命令说明。在终端中，`hubctl accounts switch` 会先显示将要改变的内容，确认后才会切换。
