---
title: Skills and plugins
description: Seeing on one screen the plugins, marketplaces and skills this machine's agents have installed, and installing, updating and removing them one row at a time. Agents' proposals and applying from the phone.
---

# Skills and plugins

**Skills and plugins** shows what is installed for each agent on this machine, and lets you make changes one row at a time. It reads plugins, marketplaces, skills and commands from the agent's own files and list commands, and makes changes with the agent's own commands too (`claude plugin …`, `codex plugin …`). Quilt keeps no catalogue of its own and does not judge what is safe. It only shows where things came from and what runs by itself.

## Where to open it

In `Settings › Setup`, press `Open` on the **Skills and plugins** row below the four stations. This row is not a station you need to use Quilt, so it does not count toward Setup's progress. The steps are Find → Choose → Changes → Check.

## Find: what is installed

There is one card per agent, in the order Claude Code, Codex and Antigravity.

- **Plugins.** The name, which marketplace and repository it came from (or a local folder), the version and commit, whether it is on, and what runs by itself (hooks and MCP servers). What runs by itself does not reach the approval rules as tool calls, so its count is shown separately in the warning colour.
- **Marketplaces.** The kind (github, git, url, folder) and source, and the commit of the copy you have now.
- **Skills and commands.** Those outside plugins, and where they are.

Antigravity shows as `Not readable in this version`. If you have nodes, choose this machine or a node beside the title. The lists of virtual machine, container and remote nodes are read only. To change what the pack brings, change the pack, not the node.

## Choose, Changes and Check: making changes

1. In **Choose**, pick `Update` or `Remove` for each installed plugin (not for one that came from the pack). Add plugins with `Install from a marketplace…` (only from marketplaces registered on this machine), and add marketplaces with `Add a marketplace…`. Each git marketplace also has a `Refresh marketplace <name>` row. `Refresh marketplace <name>` only fetches that marketplace's copy again; installed plugins stay as they are.
2. **Changes** lays out each change: the current and new version and commit, the hooks and MCP servers that will newly appear, and the exact command lines that will run. You see them before anything runs. Press `Apply 1 change` (or `Apply N changes`).
3. **Check** is the result read again after applying. Where the hub can undo something, the row has `Undo`.

The hub does not pass `-y`, `--yes` or `--prune` to agents. A command a marketplace has set is accepted only if it is exactly what you saw.

## Who can make changes

- **Only a person applies.** From this machine's console, or from a phone paired with this hub. On the phone, every field that changes is laid out from top to bottom, with Apply where your thumb rests and Later below it.
- **Agents only propose.** When an agent asks with `hub_skill_propose` to install, update or remove, or to add a marketplace, one `skill` row appears in the Inbox. Nothing is installed. The row has the reason the agent wrote (Why) and the change it asked for, and the buttons are `Explain`, `Open in Changes`, `Decline` and `Later`. There is no `Approve`. `Open in Changes` puts that change in Changes and shows every line, and applying it there also closes the Inbox row.
- **While you are away.** Cover can decide on installing, updating and removing skills and plugins for you ([HighFive and Jobs](highfive.md)). It leaves to you adding a marketplace and installing into a project's own settings. Explain's Task scopes do not answer skill changes.
- **Connected hubs only read.** `Skills and plugins` on a connection card in `Settings › Devices and other hubs › Other hubs` opens that hub's list read only (when that connection allows settings). Changes are made from that machine's console or from a phone paired with that machine.

In a terminal, `hubctl skills inventory` shows the same list, and `hubctl skills plan` shows the commands that would run for a change. You apply changes on screen.
