---
title: Approval rules
description: The approval rules, which decide what agents may do without asking and what waits for a person. The rule table, starting points, trying calls, and the rules for the default agent.
---

# Approval rules

When an agent in a node tries to do something beyond reading (changing files, running commands, web requests), it goes through the **approval rules**. The result is one of three: it is allowed (allow) and runs at once, it is refused (deny), or it waits in the Inbox until a person answers (ask). This is where you make agents ask a person about things that are hard to undo, such as a push or a deploy. You edit the rules in the table in `Settings › Approvals and safety › Node approval rules`, try them, and save them.

![The approval rules as a table with allow, ask or deny on each rule. The hub saves the rules.](/captures/guide/gate.webp)

## How the rules decide

Quilt looks at the rules **from the top**. The first rule that matches the call decides.

- **allow** — it runs as is.
- **ask** — it waits for a person (or for [HighFive](highfive.md), if turned on). It waits in the Inbox as an approval.
- **deny** — it is refused. A refused call does not even reach HighFive.

If no rule matches, **default** decides. An approved command runs exactly once. If the same command comes again, Quilt asks again.

## The rule table

Open `Settings › Approvals and safety › Node approval rules`. From the top, it has the following.

- **Start from** — four starting points. Pressing one replaces the rules below with it, but nothing changes until you save.
  - **Read-only**: only reading, searching and looking around. Everything that changes something is refused.
  - **Ask before changes**: reading and harmless commands run; edits and other commands wait for you (or HighFive).
  - **Development**: editing files, building and testing on its own. Destructive commands are refused; the rest ask.
  - **Development, ask before the irreversible**: like Development, but pushing, merging, deploying, changing a database and making a second checkout wait for you.
- **When no sentence fits:** — the decision when no rule matches.
- **Refuse**, **Ask**, **Allow** — how many rules refuse, ask and allow, as pills.
- **The rules** — each row is one rule, written as a sentence, with its decision (Allow, Ask or Refuse), ↑ ↓ to change the order, and `Change`. `Change` opens the rule: what it is about, the decision, `Advanced — write it as a pattern` (the tool, and a regular expression to match) and `Take this sentence out`. `+ Add a sentence` under the rules adds one.

For example, if you set the tool `Bash` with the pattern `^git (status|diff|log)( |$)` to Allow, those commands run without asking. If you put `Bash` below it with no pattern and set it to Ask, the other commands wait for a person. Order matters. If you put a broad rule on top, the narrow rules below it are never reached.

## Trying it before you save

Choose what to try and write a call (for example `Run a command`, `git status`) in **Try it** below the rules. Before you save, you see at once which rule decides (such as `Allow — “…” (rule 10) decides.`). After editing, press `Save` and the hub writes the approval rules and pushes them to running nodes. The result stays in one line (`policy saved: default deny, 13 rules`). `Undo` goes back to the saved rules. Each save keeps the previous version on the hub.

## The default agent goes through the approval rules too

New hubs check tool calls against the approval rules, both from nodes and from the default agent (`claude.main`, `codex.main`). This is the **The approval rules judge the default agents too** switch in the first card of `Settings › Approvals and safety`. Turn it off and the default agent works without the approval rules; nodes always go through them. A change takes effect after the hub restarts. The `approval rules file` field in `Settings › Approvals and safety › Sends and approval rules`, under `Advanced — real sends · the rules file`, shows where the file the default agent reads is. Antigravity (`antigravity.main`) asks before it runs a command, changes a file or uses a tool. With the switch on, the approval rules answer. With it off, you do. Antigravity also asks before it types into a command that is already running, such as a `bash` or `python3` you allowed. With an `agy` older than 1.6.4, Antigravity cannot type into a running command at all. It does not ask before a web search.

What the default agent does without asking depends on the agent chosen. Claude Code works without asking at each step (`bypassPermissions`), and with the switch above on, the approval rules judge on top of that. Codex writes inside its own workspace and asks if it needs more.

## Deciding in the Inbox

A call set to ask waits in the Inbox's Needs you. The row says who (`notes terminal`, `node dev`, `claude-1`), where (the node) and what (the command). You decide with `Approve`, `Deny` (with a note) or `Later`. Decide on the Mac, or on the phone that got the notification. What you decide stays in Decided. See [Inbox](inbox.md) for details.

When you are away, you can have [HighFive](highfive.md) answer for you within the range you set. Even so, deny is always refused. What is set to ask goes by HighFive's freedom. Whatever the freedom, HighFive leaves deleting by force, forced pushes, deploys and releases, spending money, keys and logins, and changes to HighFive or these rules to you. An ordinary `git push` or merge is not among them, so `high` approves it. If a command must never run, set it to deny instead of relying on HighFive to leave it.

## Good to know

- HighFive's reading of a command, and the check on a node set to `Run at once` ([Nodes](pieces.md)), guard against mistakes. They are not a security boundary. What must never run, block with a deny rule.
- Each hub has its own approval rules. Edit another hub's rules in that hub's Settings.
- Even when shell sessions on a Windows hub run in PowerShell, Quilt checks their commands against the Bash rules. Commands that do not match rules written in bash syntax get the default.
- In a terminal, see what is waiting with `hubctl approvals`. In a terminal outside Quilt, decide with `hubctl approve <id>` and `hubctl deny <id>`. Inside a Quilt terminal, a hub on macOS or Linux refuses these two, so decide in the Inbox or on your phone.
