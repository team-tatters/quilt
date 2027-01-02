---
title: 安装、更新与回滚
description: 在 Mac、Linux 桌面、Windows 和 Linux 服务器上搭建中枢、升级到新版本、回退到旧版本的方法，以及各操作系统支持的功能。
---

# 安装、更新与回滚

无论在哪个操作系统上，搭建中枢用的都是同一个 `hub init`。在 Mac 和 Linux 桌面上，应用在 `设置 › 安装、更新与备份` 中以画面形式呈现它。在 Windows 上由一行 `install.ps1` 运行它。在无画面的 Linux 服务器上，在 shell 中运行。在已搭建的中枢上再次运行即为更新。更新会先说明哪些会变，并备份设置和之前的二进制文件。`hub rollback` 可以撤销这次更新。

## 准备工作

| 机器 | 需要的东西 |
|---|---|
| Mac | Apple silicon。安装并登录一个用作默认代理的代理（Claude Code、Codex 或 Antigravity）。要与其他设备相连需要 Tailscale。容器节点需要 Docker Desktop，虚拟机节点需要 QEMU，shell 会话需要 tmux |
| Linux 桌面 | 应用尚未在真实机器上验证过（见下文）。一个代理和 Tailscale。要往终端里粘贴图片需要 `wl-clipboard` 或 `xclip`。虚拟机节点需要 KVM 和 QEMU，容器节点需要 Docker |
| Windows 电脑 | Claude Code、Tailscale。装有 Git for Windows 时，shell 会话以 bash 运行 |
| Linux 服务器 | 一个代理和 Tailscale。虚拟机节点需要 KVM 和 QEMU |
| 作为仅查看电脑接入的服务器 | 能到达中枢的途径（Tailscale 等）和 `curl`。不需要代理 |

## Mac

1. [下载 Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)（Apple silicon），打开后把 Quilt 移到“应用程序”文件夹。
2. 打开 Quilt。Mac 应用使用 Developer ID 签名并已通过 Apple 公证，macOS 只会询问一次是否打开从互联网下载的应用。
3. 没有中枢时，会出现 `设置 › 安装、更新与备份` 中的首次安装确认画面。确认默认代理、其他设备、后台服务以及默认代理可以做的事，然后点击 `设置 hub`。详细步骤请参阅[入门](getting-started.md)。

需要虚拟机或容器节点时，同一页面上的“虚拟机节点”和“容器节点”分组会显示缺少什么，镜像也在那里获取。

同一页面上的**权限**分组显示 macOS 授予 Quilt 的权限：Files and folders（完全磁盘访问权限）、Screen recording（截取屏幕的代理）、Automation（操作其他应用的代理）、Local network。每一行的 `打开系统设置` 会打开系统设置中的相应位置。

用应用搭建的 Mac 中枢是内置于应用中的程序，由应用注册为自己的登录项（launchd 代理）。因此中枢在系统设置的登录项和权限列表中显示为 Quilt。更新或移动应用后，应用会在下次启动时重新注册中枢。

## Linux 桌面

与 Mac 相同的应用、相同的画面。发布版有两种形式。

- **AppImage**：赋予执行权限（`chmod +x`）后打开。应用会自行发现新版本，在“安装与更新”的应用行中用 `下载并重启` 升级。
- **.deb**：用 `sudo apt install ./Quilt_….deb` 安装。新版本需要手动下载并重新安装。

中枢以 systemd 用户服务运行。要让它在注销后仍然运行，需由管理员运行 `sudo loginctl enable-linger <用户>`。应用不会自行安装系统软件包，缺少时会显示一行 `sudo apt install …`。Linux 桌面应用的代码已经完备，但在真实机器上的构建和运行验证尚未完成。

## Windows

解压发布的 zip（`quilt-windows-amd64.zip`），在该文件夹的 PowerShell 中运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

它会解除文件锁定、检查 Claude Code 和 Tailscale，并运行 `hub init`。`hub init` 把中枢搭建为登录时以你的账号启动的计划任务，无需管理员权限。然后脚本会打印出给 `-Device` 所命名机器的连接码。Windows 中枢是没有应用的中枢，因此要把这个代码粘贴到 Mac 控制台的 `无应用的中枢` 中。这一栏位于 `设置 › 开始` 第四个环节中 `连接其他中枢` 的连接画面最下方的 `高级 — 未列出的地址 · 无应用的中枢 · 连接代码` 折叠区内（[传递工作与连接中枢](handoffs.md)）。

## Linux 服务器

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

中枢以 systemd 用户服务运行。第一个节点用 `hubctl piece add <名称> --folder <文件夹>` 创建。应用确认画面所做的事，在 shell 中用参数完成。

```bash
hub init --plan          # 要改什么、保留什么，默认代理候选及其登录状态。不做任何修改
hub init --lead codex    # 指定默认代理并搭建：auto（默认）、claude、codex、antigravity、none
hub init --listen none   # 不接受其他设备
```

## 把服务器作为仅查看的电脑

对于不搭建中枢、只需发送环境信息的 Linux 服务器，只安装 `quilt-piece`。在中枢的“添加节点”中选择 `另一台电脑` › `由对方发起连接`，并勾选 `只发送 — 只发送状态和列表，不运行任何东西`。随后中枢会给出一行要粘贴到服务器上的命令（[节点](pieces.md)）。

## 各操作系统支持的功能

| 功能 | Mac | Linux | Windows |
|---|---|---|---|
| 首次安装 | 应用，或 `hub init` | 桌面用应用，服务器用 `hub init` | `install.ps1` |
| 中枢作为服务 | 应用的登录项（launchd）。用 `hub init` 搭建时为 launchd 服务 | systemd 用户服务 | 计划任务（无需管理员权限） |
| shell 会话 | tmux | tmux | 有 Git Bash 时为 bash，否则为 PowerShell |
| 应用内终端（关闭后仍运行） | 支持 | 已包含在构建中，尚未验证 | 不支持 |
| 容器节点 | Docker Desktop | Docker | Docker Desktop（WSL2），尚未验证 |
| 虚拟机节点 | QEMU + HVF | QEMU + KVM | 不支持 |
| 仅查看的电脑（服务器端） | 不支持 | 支持 | 不支持 |
| 控制台应用 | 支持（已公证） | AppImage、.deb，尚未验证 | 仅代码完备，尚未验证 |

使用不支持的功能时，会报出“此平台尚不支持”的错误。

在 Windows 节点上执行流程的命令步骤需要 Git Bash：没有 Git Bash，或设置了 `QUILT_WINDOWS_SHELL=powershell` 时，该步骤会停止并说明原因。

## 更新

重新执行同样的安装即为更新。当中枢比应用自带的版本旧时，已安装的 Mac 或 Linux 应用会在启动时自行更新中枢，Summary 会显示结果。如果失败，Summary 会说明原因，并提供 `重试`。在应用无法代劳的情况下（例如你手动运行的中枢），Summary 改为显示一行 `更新 hub`。点击后，`设置 › 安装、更新与备份` 最上方的“更新 hub”框会在你点击任何按钮之前显示：

- **会改变的内容**：二进制版本、审批规则 mod、镜像素材、重启。
- **会保留的内容**：设置、审批规则、令牌、中枢密钥、设备、状态、记录和节点。

更新在替换二进制文件之前，会把设置、令牌、密钥、状态以及之前的二进制文件复制到 `~/.quilt/backups/<时间>-<旧版本>`，并保留最近三份。完成后，它会核对设置、策略、令牌和密钥是否保持不变并告诉你结果。在 shell 中，`hub init --plan` 也会说明哪些会变、哪些保持不变。这台机器上其他正在运行的中枢也会用同一个二进制文件重新启动。已打开的终端不会因更新而断开。

### 有哪些变化，要做什么

每个版本都有变更记录：新增了什么、改变了什么、修复了什么，以及更新后要做什么。更新之前，`设置 › 安装、更新与备份` 中新版本的卡片会显示变更记录中的三行、要做的事（你必须先做的）和 `完整变更记录`。有变更记录之前的版本只显示说明。

更新之后，中枢第一次以新版本运行时，会在 Inbox 中留下一条通知：`Quilt 已更新：有哪些变化，要做什么`。如果跳过了几个版本（从 1.0.0-beta.14 到 17），它们会合在一条通知里，每个版本一部分（[Inbox](inbox.md)）。控制台也会显示一次：右上角的一个小窗口（手机上从底部弹出）。如果有你必须做的事，或者你跳过了版本，则改为打开更新页面。

当手机应用比中枢旧时，手机顶栏下方会有一行说明（`中枢 1.0.0-beta.17：要使用新功能，请更新此应用`）。Mac 上 `设置 › 设备与其他中枢 › 我的设备` 中那部手机的行也显示同样的内容。版本较旧的已连接中枢，其卡片上也有同样一行。更新后第一次接入的代理会被告知一次哪些工具变了，并用 `hub_docs` 阅读变更记录。

## 回滚

```bash
hub rollback            # 回到最近一次备份的二进制文件
hub rollback --files    # 连同设置、令牌、密钥、状态一起回到该备份
hub rollback --list     # 备份列表
```

不带 `--files` 回滚时，更新后修改的设置会保留。只想把某一项设置恢复到之前的版本，请在 `设置 › 安装、更新与备份 › 备份与迁移` 中恢复那个版本。

更新备份中也包含 `quilt.db` 的副本。`hub rollback --files` 不会删除当前的 `quilt.db`，而是把它移到 `replaced/<时间>/` 后再恢复备份中的那份。把记录移入 `quilt.db` 的版本（2026-12-15）在首次启动时会把旧文件（`transcript.jsonl`、`terminals.json`、`state.json`）导入一次，并在该版本期间继续写入旧文件。因此即使回滚到上一个版本，期间的记录、邮件和状态仍然可见。再次升级到这个版本时，上一个版本在此期间写入的记录、邮件和状态也会导入 `quilt.db`。

## 中枢的主目录

中枢使用的一切都在 `~/.quilt`（Windows 上为 `%USERPROFILE%\.quilt`）中。同一台机器上的其他中枢以相同的结构位于 `~/.quilt/appliques/<名称>/`。这个文件夹中的文件不要手动修改，而应通过应用的“设置”或 `hubctl` 修改。

| 位置 | 内容 |
|---|---|
| `hub.json` | 中枢、代理、节点、计划任务的设置 |
| `policy.json` | 审批规则 |
| `operator.token` | 人（操作者）的令牌。不会离开这台机器 |
| `quilt.db` | 记录、终端邮件和中枢状态（从 2026-12-15 版本起）。记录超过 200 MB 时，最旧的会移到旁边的 `quilt-archive-<日期>.db`，不会被删除。大小可在 `设置 › 安装、更新与备份 › 存储空间` 查看 |
| `history/`、`backups/` | 设置的旧版本、更新前的备份 |
| `lead/work/` | 默认代理工作的文件夹 |
