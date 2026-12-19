---
title: 技能与插件
description: 在一个画面中查看这台机器上的代理已安装的插件、市场和技能，并逐行安装、更新和删除的方法。代理的提议，以及在手机上应用。
---

# 技能与插件

**Skills and plugins** 显示这台机器上每个代理安装了什么，并让你逐行进行修改。它从代理自己的文件和列表命令中读取插件、市场、技能和命令，修改时也使用代理自己的命令（`claude plugin …`、`codex plugin …`）。Quilt 不另设目录，也不判定什么是安全的，只显示它从哪里来、哪些会自行运行。

## 在哪里打开

在 `This device › Setup` 下方、四个环节之下的 **Skills and plugins** 一行中点击 `Open`。这一行不是使用 Quilt 必须完成的环节，因此不计入 Setup 的进度。步骤为 Find → Choose → Changes → Check。

## Find：安装了什么

每个代理一张卡片，按 Claude Code → Codex → Antigravity 的顺序显示。

- **插件。** 名称、来自哪个市场和仓库（或本地文件夹）、版本和提交、是否启用、会自行运行的内容（钩子和 MCP 服务器）。会自行运行的内容不会以工具调用的形式出现在审批规则的判定中，因此其数量会以警示色单独统计。
- **市场。** 类型（github、git、url、文件夹）和来源，以及当前所持副本的提交。
- **技能和命令。** 插件之外的技能和命令及其位置。

Antigravity 会显示在这个版本中无法读取（`Not readable in this version`）。有节点时，在标题旁选择这台机器或节点。虚拟机、容器、远程节点的列表只能读取，要修改需在该节点那一侧修改。

## Choose · Changes · Check：修改

1. 在 **Choose** 中为每个已安装的插件选择 `Update` 或 `Remove`，用 `Install from a marketplace…`（仅限这台机器上已注册的市场）和 `Add a marketplace…` 添加。每个 git 市场还有一行 `Refresh marketplace <名称>`。它只是重新获取该副本，已安装的插件保持不变。
2. **Changes** 为每项修改完整展开显示当前 → 新的版本和提交、新出现的钩子和 MCP 服务器，以及实际要运行的命令行。在运行之前查看。点击 `Apply 1 change`（或 `Apply N changes`）。
3. **Check** 是应用之后重新读取的结果。中枢能够撤销的，每一行都有 `Undo`。

中枢不会向代理传递 `-y`、`--yes`、`--prune`。市场规定的命令，只有与你看到的完全一致时才会接受。

## 谁可以修改

- **只有人能应用。** 在这台机器的控制台上，或在与这个中枢配对的手机上。在手机上，会改变的栏位全部展开并上下排列，拇指位置是 Apply，其下方是 Later。
- **代理只能提议。** 代理用 `hub_skill_propose` 请求安装、更新、删除或添加市场时，Inbox 中会出现一行 `skill`。不会安装任何东西。这一行中有代理写的原因（Why）和请求的变更，按钮是 `Open in Changes`、`Decline`、`Later`。没有 `Approve`。`Open in Changes` 会把该变更放到 Changes 中显示所有行，在那里 Apply 后，Inbox 中的那一行也会结束。
- **HighFive 和 Explain 的 Task scopes 不回答。** 技能变更即使在你离开期间也会等待人处理。
- **已连接的中枢只能读取。** `<中枢> settings › Incoming: connected here` 中连接卡片上的 `Skills and plugins` 会以只读方式打开那个中枢的列表（在该连接允许 settings 时）。修改要在那台机器的控制台或与那台机器配对的手机上进行。

在终端中，`hubctl skills inventory` 显示同样的列表，`hubctl skills plan` 显示修改时将运行的命令。应用要在画面上进行。
