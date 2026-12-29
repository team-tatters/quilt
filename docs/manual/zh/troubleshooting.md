---
title: 故障排除与常见问题
description: 连不上中枢、默认代理无法启动、手机收不到通知、终端打不开时要查看的地方。
---

# 故障排除与常见问题

首先要看的地方有两个。图标栏最下方的问号（**Guide**）显示当前查看的中枢中哪些可用、缺少什么，以及在哪里修复。**This device › Setup** 会用 `needs attention` 加一行原因，指出开始使用前四个环节中需要处理的地方。下面是常见的情况及处理办法。

## 连不上中枢

连不上前台打开的中枢时，顶部横条正下方会显示提示：连不上哪个中枢（名称和地址）、发生了什么（超时、被拒绝、找不到名称、密钥不匹配、这台机器的中枢已关闭），以及可以尝试的办法。

![连不上中枢时的提示：是哪个中枢、发生了什么、可以尝试的办法，以及 retry 和 connection。套接字路径已遮盖。](/captures/guide/hub-unreachable.webp)

- 确认是否在同一网络中，或双方是否都开着 Tailscale。
- 确认中枢所在的 Mac 是否处于唤醒状态。
- 如果刚换了网络，请稍等：应用会自己寻找中枢的其他地址（[手机与设备](phone.md)）。出现 `answered with another key` 表示该地址上的中枢不是你配对的中枢。
- 如果是这台机器的中枢，从 `This device › Install and update` 开始。
- `retry` 立即重新询问，`connection` 打开连接面板。展开 `original error` 可以看到错误的原文。

中枢恢复响应后，提示会自动消失。

## 默认代理无法启动

- **“not started yet — the first message starts it”** 不是错误。发送第一条消息它就会启动。
- 如果那台机器上没有该代理，Summary 上会出现一张卡片。用 `copy the install command` 安装后点击 `restart`。若想让其他代理担任默认代理，在 `<中枢> settings › Default agent` 中选择后点击 `save and restart the hub`。
- 如果登录已过期，在终端中重新登录（`claude auth login`、`codex login`、`agy`）。`<中枢> settings › Default agent` 中的 `check again` 会重新读取状态。
- 用 nvm、asdf、Homebrew 安装的代理，中枢也会从登录 shell 的 PATH 中查找。仍然找不到时，在 Default agent 的 Advanced › command 中填写路径。

## 手机收不到通知

1. 查看手机上 `This device › Notifications` 最上方的 `push` 行。如果是 `off`，会写明缺少什么。
2. 中枢主目录中必须有推送密钥。通过 TestFlight 安装的 iPhone 需要生产用密钥，Android 需要 `fcm/service-account.json`（[手机与设备](phone.md)）。
3. 你在 Mac 的控制台前时，会有意不发送推送。
4. 如果系统的通知权限是关闭的，在“设置”App 的 通知 › Quilt 中开启。用 `send a test notification` 确认能否送达。
5. Android 上通知来得晚时，在 Quilt 的电池设置中允许后台运行。

## 连接码无效

代码在 10 分钟内只能使用一次。超时或已经用过时，请重新生成。手机和控制台用的代码粘贴到 `This device › Connect to a hub`，其他中枢用的代码粘贴到 `Connect a hub`（第四个环节）连接画面最下方的折叠栏中。还要确认中枢是否正在接受其他设备（`let other devices in`）。

## 无法与其他中枢连接

- 查找列表中对方显示 `no answer` 时，说明那台机器上没有 Quilt、Quilt 已关闭，或监听未开启。在那台机器上开启 `let other devices in`。双方都必须开启监听。
- 对方的人必须在 10 分钟内点击 `allow`。请互相确认四位数字是否相同。

## 审批没有进入 Inbox

- 可能是审批规则把该调用定为了 allow 或 deny。用 `<中枢> settings › Node approval rules` 中的 try a call 查看由哪条规则决定。
- 如果 HighFive 开着，可能是它代为回答了。在 Inbox 的 Decided 中查看决定方是否为 `HighFive`。
- 会话之间往来的工作不在 For you 中，而在 Agents 筛选标签中。

## 终端打不开

- 如果 Terminals 显示无法使用，说明这个中枢没有保管进程（`quilt-term`）。请更新中枢。
- 如果更新应用后提示新版本与旧的保管进程不兼容，请先完成打开的终端中的工作，然后重启电脑。重启后，打开的终端和旧的保管进程会一起结束，之后打开的终端由新的保管进程负责。
- 在其他设备上，必须在中枢所在的机器上为该设备开启 machine terminals 才能打开。
- 重启机器后，终端会消失。

## Mac 不让打开应用

Mac 应用已通过 Apple 公证，出现这种情况通常是因为文件不是从发布页下载的。请从[最新发布](https://github.com/team-tatters/quilt/releases/latest)重新下载 Quilt.dmg。如果 macOS 仍然阻止，请在访达中按住 Control 键点按 › 打开，或在系统设置 › 隐私与安全性中点击“仍要打开”。

## 更新后出现异常

`hub rollback` 会回到最近一次备份的二进制文件。要连设置一起回退，请使用 `hub rollback --files`（[安装、更新与回滚](install.md)）。

## 常见问题

**Quilt 会把我的代码或对话发送到别处吗？** 不会。中枢运行在你的机器上，代理使用你自己的订阅运行。设备与中枢之间通过 Tailscale 这样的私有网络和 TLS 往来。推送的文字中只包含发生了什么事和是谁。

**需要 API 密钥吗？** 不需要。代理使用那台机器上用户的登录运行。

**一台机器上可以有多个中枢吗？** 可以。在 `This device › Hubs here` 中添加。每个中枢的设置、节点和策略各自独立。

**可以同时开启两个以上的默认代理吗？** 默认代理只能选一个。其他代理可以通过 Connect agents 作为终端中的代理接入，或在节点中运行。

**可以不要中枢只用手机吗？** 手机是查看中枢的画面，因此至少需要一台运行中枢的机器。
