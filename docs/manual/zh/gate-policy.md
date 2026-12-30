---
title: 审批规则
description: 决定代理可以不经询问做哪些事、哪些事要等人的审批规则。规则表、起点、试用，以及默认代理是否也受审批规则约束。
---

# 审批规则

节点中的代理要做超出读取的事（修改文件、运行命令、Web 请求）时，要由**审批规则**判定。结果是三者之一：被允许（allow）并立即执行、被拒绝（deny），或在 Inbox 中等待直到有人回答（ask）。它的作用是让 push 或部署这类难以撤回的事先问人。规则在 `<中枢> settings › Node approval rules` 的表格中修改、试用和保存。

![以规则表呈现的审批规则，每条规则为 allow、ask 或 deny，通过中枢保存。](/captures/guide/gate.webp)

## 审批规则如何决定

审批规则**自上而下**查看。与调用匹配的第一条规则做出决定。

- **allow**：直接执行。
- **ask**：等待人（或已开启的 [HighFive](highfive.md)）。作为审批出现在 Inbox 中。
- **deny**：拒绝。被拒绝的调用连 HighFive 都不会到达。

一条匹配的规则都没有时，由 **default** 决定。获批的命令只会执行一次。同样的命令再来时，会再次询问。

## 规则表

打开 `<中枢> settings › Node approval rules`。自上而下排列如下。

- **start from**：三个起点。点击后会把下方规则替换为该起点，但在保存之前什么都不会改变。
  - **Read-only**：只读取、查找和浏览。任何修改的操作都被拒绝。
  - **Ask before changes**：读取和无害的命令直接执行，修改和其他命令等待你（或 HighFive）。
  - **Development**：修改文件、构建、测试自行完成。破坏性命令被拒绝，其余的询问。
- **asks before**、**refuses**：当前会询问的规则和会拒绝的规则以标签形式一目了然地显示。
- **default**：不匹配任何规则时的决定。
- **规则表**：一行即一条规则。从左到右依次是对象（工具：`run commands (Bash)`、`change files (Edit, Write)`、`read files (Read)`、`WebFetch`、`hub and extension tools (MCP)` 等）、要匹配的文本（正则表达式，留空则为该工具的全部调用）、决定（allow · ask · deny）、调整顺序的 ↑ ↓，以及 `remove`。

例如，把 `run commands (Bash)` 配上 `^git (status|diff|log)( |$)` 设为 allow，这类命令就会不经询问直接执行；在其下方把 `run commands (Bash)` 留空并设为 ask，其余命令就会等待人。顺序很重要。把宽泛的规则放在上面，下面较窄的规则就永远轮不到。

## 保存前先试用

在表格下方的 **try a call** 中填写工具和调用（例如 Bash、`git status`），保存之前就能立即看到由哪条规则决定（如 `allow · rule 10`）。修改后点击 `save policy`，中枢会写入策略并推送给正在运行的节点。结果保留在按钮旁的一行中（`policy saved: default deny, 13 rules`）。`reload` 重新读取中枢当前的策略。每次保存，旧版本都会保留在中枢上。

## 默认代理也受审批规则约束

新中枢不仅对节点，也会用审批规则判定默认代理（`claude.main`、`codex.main`）自己的工具调用。这就是 `<中枢> settings › Sends and approval rules` 中的 **approval rules for the host session** 开关。关闭后默认代理不受审批规则约束，而节点始终受审批规则约束。更改后需要重启中枢才会生效。同一节中的 **approval rules file** 是默认代理读取的策略文件的位置。Antigravity（`antigravity.main`）在运行命令、修改文件或使用工具之前会先询问：开关打开时由批准规则回答，关闭时由你回答。向已在运行的命令（例如你允许的 `bash` 或 `python3`）输入内容之前，也会询问。早于 1.6.4 的 `agy` 无法在那里输入。网页搜索之前不会询问。

默认代理可以不经询问做什么，取决于所选的代理。Claude Code 每一步都不询问（`bypassPermissions`）地工作，由审批规则在其之上判定。Codex 在自己的工作区内写入，需要更多权限时会询问。

## 在 Inbox 中决定

设为 ask 的调用会出现在 Inbox 的 Needs you 中。每一行说明谁（`terminal · notes`、`piece dev`、`claude-1`）、在哪里（节点）、做什么（命令），用 `Approve`、`Deny`（附备注）、`Later` 决定。可以在 Mac 上决定，也可以在收到通知的手机上决定。决定的结果保留在 Decided 中。详情请参阅 [Inbox](inbox.md)。

离开时，可以让 [HighFive](highfive.md) 在设定的范围内代为回答。即便如此，deny 始终会被拒绝，ask 则按 HighFive 的自由度来决定。

## 须知

- 策略按中枢各自独立。其他中枢的策略要在该中枢的 Settings 中修改。
- Windows 中枢的 shell 会话以 PowerShell 运行时，审批规则也按 Bash 规则进行匹配。不符合 bash 语法规则的命令适用 default。
- 在终端中，用 `hubctl approvals` 查看等待中的事项。在 Quilt 之外的终端中，用 `hubctl approve <id>`、`hubctl deny <id>` 做决定。在 Quilt 的终端中，macOS 和 Linux 上的中枢会拒绝这两个命令，请在 Inbox 或手机上做决定。
