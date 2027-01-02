# Quilt

语言：[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文** · [Español](README.es.md) · [Français](README.fr.md)

Quilt 是一个 Mac 应用，把你用自己的订阅使用的 AI 代理（Claude Code、Codex、Antigravity）在每台设备上汇集到一个中枢中运行。
中枢启动代理会话并在会话之间传递工作，代理不该做的事由审批规则拦下或先询问你。
所有需要人亲手处理的事都汇集到一个 Inbox，你在那里做决定。

![中枢的 Overview：等待你处理的事项、默认代理 claude-1 和 codex-1、各节点及其状态、近期工作，以及任务。](captures/guide/applique.webp)

**[下载 Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)**（Apple silicon）· [手册](https://quilt.tatters.io/zh/docs/) · [入门](docs/manual/zh/getting-started.md) · [发布](https://github.com/team-tatters/quilt/releases)

本仓库存放已签名并经过公证的应用版本、手册和代理指南。源代码不公开。

## 安装

1. 从[最新发布](https://github.com/team-tatters/quilt/releases/latest)下载 `Quilt.dmg`。
2. 打开它，把 Quilt 移到 Applications 文件夹。
3. 首次打开时，在 This device › Install and update 中搭建这台 Mac 的中枢。

每个版本都用 Developer ID Application: Tatters Lab INC. 签名，并经过 Apple 公证。

## 准备工作

- 一台 Apple silicon 的 Mac。
- 安装一个用作默认代理的代理（Claude Code、Codex 或 Antigravity），并用你自己的订阅登录。
- 要与手机或其他机器相连，需要 Tailscale。
- 按需：容器节点需要 Docker Desktop，虚拟机节点需要 QEMU，shell 会话需要 tmux。

详细内容以及其他操作系统需要的东西，见[安装、更新与回滚](docs/manual/zh/install.md)。

## 看看界面

| | |
|---|---|
| ![Inbox 中的审批：终端里的代理想在 srv 节点上运行一条命令，有 Approve、Deny 和 Later。](captures/guide/inbox.webp) | ![审批规则：每条规则带 allow、ask 或 deny 的表格，以及保存前试一次调用的栏。](captures/guide/gate.webp) |
| **Inbox。** 审批、提问和交给你的工作，在一处决定。 | **审批规则。** 决定代理不问就能做的事，以及要等人的事。 |
| ![本地助手模型在 Flows 画布上起草的新流程：ask、http、respond 步骤，没说到而留空的栏标着待审。](captures/value/flows.webp) | ![连接另一个中枢：选择是谁的机器、双方各能做什么；在对方的人允许之前什么都不会改变。](captures/guide/handoffs.webp) |
| **流程。** 把重复的工作变成中枢运行的图。 | **连接中枢。** 把工作交给你的其他机器或同事的中枢。 |

## 文档

- quilt.tatters.io 上的[手册](https://quilt.tatters.io/zh/docs/)，共六种语言。同样的页面也在本仓库的 [docs/manual](docs/manual/zh/index.md) 中。
- [入门](docs/manual/zh/getting-started.md)：从搭建中枢到审批第一项工作。
- [故障排除与常见问题](docs/manual/zh/troubleshooting.md)。
- [Quilt for agents](docs/agent/index.md)（英文）：代理在 Quilt 中做什么，以及它使用的中枢工具。

## 更新

应用会自己检查新版本。有新版本时，侧边栏下方的 This device 会出现标记；在 This device › Install and update 中按 `download and restart`，应用就会下载并重新启动。如果应用带有更新的中枢，已安装的应用会在启动时自己更新这台机器的中枢，并在 Summary 中说明结果。应用无法代为更新时（例如你手动运行的中枢），Summary 会出现一行 `update the hub`，在那里更新后中枢才会更换。

## 每个发布中的文件

| 文件 | 用途 |
|---|---|
| `Quilt.dmg` | 首次安装 |
| `Quilt.app.tar.gz`、`Quilt.app.tar.gz.sig` | 按下 `download and restart` 时应用下载的更新及其签名 |
| `latest.json` | 应用查询的最新版本信息 |
| `quilt-pieces-<platform>.tar.gz`、`.minisig` | 应用不自带的、用于 Linux 和 Windows 机器的节点程序及其签名 |

## 反馈与安全

报告错误或提出功能请求，请提交 [issue](https://github.com/team-tatters/quilt/issues/new/choose)。漏洞请按 [SECURITY.md](SECURITY.md) 中的说明私下报告。

## 使用条款

© Tatters Lab INC. All rights reserved.

Quilt 在各公司条款下运行 Claude Code、Codex 和 Antigravity。Quilt 遵守什么、责任到哪里为止：[各公司条款与免责声明](https://quilt.tatters.io/zh/docs/vendor-terms/)。
