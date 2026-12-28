---
title: 安装、更新与回滚
description: 在 Mac、Linux 桌面、Windows 和 Linux 服务器上搭建中枢、升级到新版本、回退到旧版本的方法，以及各操作系统支持的功能。
---

# 安装、更新与回滚

无论在哪个操作系统上，搭建中枢用的都是同一个 `hub init`。在 Mac 和 Linux 桌面上，应用的 `This device › Install and update` 以画面形式呈现它；在 Windows 上由一行 `install.ps1` 调用；在无画面的 Linux 服务器上由 shell 调用。在已搭建的中枢上再次运行即为更新。更新会先说明哪些会变，备份设置和之前的二进制文件，并可用 `hub rollback` 回退。

## 准备工作

| 机器 | 需要的东西 |
|---|---|
| Mac | Apple silicon。安装并登录一个用作默认代理的代理（Claude Code、Codex、Antigravity）。要与其他设备相连需要 Tailscale。容器节点需要 Docker Desktop，虚拟机节点需要 QEMU，shell 会话需要 tmux |
| Linux 桌面 | 已在 Ubuntu 24.04（GNOME）上验证。一个代理和 Tailscale。要往终端里粘贴图片需要 `wl-clipboard` 或 `xclip`。虚拟机节点需要 KVM 和 QEMU，容器节点需要 Docker |
| Windows 电脑 | Claude Code、Tailscale。装有 Git for Windows 时，shell 会话以 bash 运行 |
| Linux 服务器 | 一个代理和 Tailscale。虚拟机节点需要 KVM 和 QEMU |
| 作为仅查看电脑接入的服务器 | 能到达中枢的途径（Tailscale 等）和 `curl`。不需要代理 |

## Mac

1. [下载 Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)（Apple silicon），打开后把 Quilt 移到“应用程序”文件夹。
2. 打开 Quilt。Mac 应用使用 Developer ID 签名并已通过 Apple 公证，macOS 只会询问一次是否打开从互联网下载的应用。
3. 没有中枢时，会出现 `This device › Install and update` 的首次安装确认画面。确认默认代理、其他设备、后台服务以及默认代理可以做的事，然后点击 `set up the hub`。详细步骤请参阅[入门](getting-started.md)。

需要虚拟机或容器节点时，同一部分中的 Virtual machine nodes、Container nodes 分组会显示缺少什么，镜像也在那里获取。

同一部分中的 **Permissions** 分组显示 macOS 授予 Quilt 的权限：Files and folders（完全磁盘访问权限）、Screen recording（截取屏幕的代理）、Automation（操作其他应用的代理）、Local network。每一行的 `Open System Settings` 会打开系统设置中的相应位置。

用应用搭建的 Mac 中枢是内置于应用中的程序，由应用注册为自己的登录项（launchd 代理）。因此它在系统设置的登录项和权限列表中显示为 Quilt。更新或移动应用后，应用会在下次启动时重新注册。

## Linux 桌面

与 Mac 相同的应用、相同的画面。发布版有两种形式。

- **AppImage**：赋予执行权限（`chmod +x`）后打开。应用会自行发现新版本，在 Install and update 的应用行中用 `download and restart` 升级。
- **.deb**：用 `sudo apt install ./Quilt_….deb` 安装。新版本需要手动下载并重新安装。

中枢以 systemd 用户服务运行。要让它在注销后仍然运行，需由管理员运行 `sudo loginctl enable-linger <用户>`。应用不会自行安装系统软件包，缺少时会显示一行 `sudo apt install …`。Linux 桌面应用的代码已经完备，但在真实机器上的构建和运行验证尚未完成。

## Windows

解压发布的 zip（`quilt-windows-amd64.zip`），在该文件夹的 PowerShell 中运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

它会解除文件锁定、检查 Claude Code 和 Tailscale、运行 `hub init`（登录时以你的账户启动的计划任务，无需管理员权限），并打印出给 `-Device` 所命名一方的连接码。Windows 中枢是没有应用的中枢，因此要把这个代码粘贴到 Mac 控制台中 `Connect a hub`（`This device › Setup` 的第四个环节）连接画面最下方折叠的 `a hub without the app (a server, a Windows hub)` 一栏中（[传递工作与连接中枢](handoffs.md)）。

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

对于不搭建中枢、只让它发送环境信息的 Linux 服务器，只安装一个 `quilt-piece`。在中枢的添加节点中选择 `其他电脑` › `由对方发起连接` › `仅查看`，会给出一行要粘贴到服务器上的命令（[节点](pieces.md)）。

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

重新执行同样的安装即为更新。当中枢比应用自带的版本旧时，Mac 控制台会在 Summary 上显示一行 `update the hub`。点击后，`This device › Install and update` 最上方的 Update the hub 框会在你确认之前显示：

- **会变的**：二进制版本、审批规则 mod、镜像素材、重启。
- **保持不变的**：设置、审批规则、令牌和中枢密钥、设备、状态和记录、节点。

更新在替换二进制文件之前，会把设置、令牌、密钥、状态以及之前的二进制文件复制到 `~/.quilt/backups/<时间>-<旧版本>`（保留最近三份），完成后核对设置、策略、令牌和密钥是否保持不变并告诉你结果。在 shell 中，`hub init --plan` 会给出同样的说明。这台机器上其他正在运行的中枢也会用同一个二进制文件重新启动。已打开的终端在更新时不会断开。

### 有哪些变化，要做什么

每个版本都有变更记录：新增了什么、改变了什么、修复了什么，以及更新后要做什么。更新之前，`This device › Install and update` 中新版本的卡片会显示其中三行、要做的事（必须做的在前）和 `Full change record`；有变更记录之前的版本仍然只显示说明。

更新之后，中枢第一次以新版本运行时，会在 Inbox 中留下一条通知：`Quilt was updated: what changed and what to do`。如果跳过了几个版本（从 1.0.0-beta.14 到 17），它们会合在一条通知里，每个版本一节（[Inbox](inbox.md)）。

当手机应用比中枢旧时，手机顶栏下方会有一行（`Hub 1.0.0-beta.17: update this app to use what is new`），Mac 上 `<中枢> settings › Incoming: connected here` 中那部手机的行也会这样说。连接的中枢版本较旧时，它的卡片上也有同样一行。更新后第一次接入的代理会被告知一次哪些工具变了，并用 `hub_docs` 阅读记录。

## 回滚

```bash
hub rollback            # 回到最近一次备份的二进制文件
hub rollback --files    # 连同设置、令牌、密钥、状态一起回到该备份
hub rollback --list     # 备份列表
```

不带 `--files` 回滚时，更新后修改的设置会保留。只想把某一项设置恢复到之前的版本，请在 `<中枢> settings › Backup and moving` 中恢复那个版本。

更新备份中也包含 `quilt.db` 的副本。`hub rollback --files` 不会删除当前的 `quilt.db`，而是把它移到 `replaced/<时间>/` 后再恢复备份中的那份。把记录移入 `quilt.db` 的版本（2026-12-15）在首次启动时会把旧文件（`transcript.jsonl`、`terminals.json`、`state.json`）导入一次，并在该版本期间继续写入旧文件。因此即使回滚到上一个版本，期间的记录、邮件和状态仍然可见。再次升级到这个版本时，上一个版本在此期间写入的记录、邮件和状态也会导入 `quilt.db`。

## 中枢的主目录

中枢使用的一切都在 `~/.quilt`（Windows 上为 `%USERPROFILE%\.quilt`）中。在一台机器上额外创建的中枢以相同的结构位于 `~/.quilt/appliques/<名称>/`。这个文件夹中的文件不要手动修改，而应通过应用的 Settings 或 `hubctl` 修改。

| 位置 | 内容 |
|---|---|
| `hub.json` | 中枢、代理、节点、任务的设置 |
| `policy.json` | 审批规则 |
| `operator.token` | 人（操作者）的令牌。不会离开这台机器 |
| `quilt.db` | 记录、终端邮件和中枢状态（从 2026-12-15 版本起）。记录超过 200MB 时，最旧的会移到旁边的 `quilt-archive-<日期>.db`，不会被删除。大小可在 `<中枢> settings › Storage` 查看 |
| `history/`、`backups/` | 设置的旧版本、更新前的备份 |
| `lead/work/` | 默认代理工作的文件夹 |
