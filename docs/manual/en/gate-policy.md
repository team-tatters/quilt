---
title: Approval rules
description: The approval rules, which decide what agents may do without asking and what waits for a person. The rule table, starting points, trying calls, and the rules for the default agent.
---

# Approval rules

When an agent in a node tries to do something beyond reading (changing files, running commands, web requests), it goes through the **approval rules**. The result is one of three: it is allowed (allow) and runs at once, it is refused (deny), or it waits in the Inbox until a person answers (ask). This is where you make agents ask a person about things that are hard to undo, such as a push or a deploy. You edit the rules in the table in `<appliqué> settings › Node approval rules`, try them, and save them.

![The approval rules as a table with allow, ask or deny on each rule. It is saved through the hub.](/captures/guide/gate.webp)

## How the rules decide

Quilt looks at the rules **from the top**. The first rule that matches the call decides.

- **allow** — it runs as is.
- **ask** — it waits for a person (or for [HighFive](highfive.md), if turned on). It waits in the Inbox as an approval.
- **deny** — it is refused. A refused call does not even reach HighFive.

If no rule matches, **default** decides. An approved command runs exactly once. If the same command comes again, it asks again.

## The rule table

Open `<appliqué> settings › Node approval rules`. From the top, it has the following.

- **start from** — three starting points. Pressing one replaces the rules below with it, but nothing changes until you save.
  - **Read-only**: only reading, searching and looking around. Everything that changes something is refused.
  - **Ask before changes**: reading and harmless commands run; edits and other commands wait for you (or HighFive).
  - **Development**: editing files, building and testing on its own. Destructive commands are refused; the rest ask.
- **asks before**, **refuses** — the rules that currently ask and the rules that refuse, shown at a glance as pills.
- **default** — the decision when no rule matches.
- **The rule table** — each row is one rule. From the left: what (the tool: `run commands (Bash)`, `change files (Edit, Write)`, `read files (Read)`, `WebFetch`, `hub and extension tools (MCP)` and so on), the text to match (a regular expression; empty means all of that tool), the decision (allow · ask · deny), ↑ ↓ to change the order, and `remove`.

For example, if you set `^git (status|diff|log)( |$)` on `run commands (Bash)` to allow, those commands run without asking, and if you put `run commands (Bash)` below it, left empty, set to ask, the other commands wait for a person. Order matters. If you put a broad rule on top, the narrow rules below it are never reached.

## Trying it before you save

Write a tool and a call (for example Bash, `git status`) in **try a call** below the table, and before you save you see at once which rule decides (such as `allow · rule 10`). After editing, press `save policy` and the hub writes the policy and pushes it to running nodes. The result stays in one line beside the button (`policy saved: default deny, 13 rules`). `reload` reads the hub's current policy again. Each save keeps the previous version on the hub.

## The default agent goes through the approval rules too

New hubs check not only nodes but also the default agent's (`claude.main`, `codex.main`) own tool calls against the approval rules. This is the **gate the host session** switch in `<appliqué> settings › Sends and approval rules`. Turn it off and the default agent works without the approval rules; nodes always go through them. A change takes effect after the hub restarts. The rules file field in the same section shows where the file the default agent reads is. Antigravity (`antigravity.main`) asks before it runs a command, changes a file or uses a tool: with the switch on the approval rules answer, with it off you do. It also asks before it types into a command that is already running, such as a `bash` or `python3` you allowed. With an `agy` older than 1.6.4 it cannot type there at all. It does not ask before a web search.

What the default agent does without asking depends on the agent chosen. Claude Code works without asking at each step (`bypassPermissions`), and the approval rules judge on top of that. Codex writes inside its own workspace and asks if it needs more.

## Deciding in the Inbox

A call set to ask waits in the Inbox's Needs you. The row says who (`terminal · notes`, `piece dev`, `claude-1`), where (the node) and what (the command), and you decide with `Approve`, `Deny` (with a note) or `Later`. Decide on the Mac, or on the phone that got the notification. What you decide stays in Decided. See [Inbox](inbox.md) for details.

When you are away, you can have [HighFive](highfive.md) answer for you within the range you set. Even so, deny is always refused, and ask is decided by HighFive's freedom.

## Good to know

- Each hub has its own approval rules. Edit another hub's rules in that hub's Settings.
- Even when shell sessions on a Windows hub run in PowerShell, the approval rules match them against the Bash rules. Commands that do not match rules written in bash syntax get the default.
- In a terminal, see what is waiting with `hubctl approvals`. In a terminal outside Quilt, decide with `hubctl approve <id>` and `hubctl deny <id>`. Inside a Quilt terminal, a hub on macOS or Linux refuses these two, so decide in the Inbox or on your phone.
