---
title: Skills and plugins
description: Seeing on one screen the plugins · marketplaces · skills this machine's agents have installed, and installing, updating and removing them one row at a time. Agents' proposals and applying from the phone.
---

# Skills and plugins

**Skills and plugins** shows what is installed for each agent on this machine, and lets you make changes one row at a time. It reads plugins, marketplaces, skills and commands from the agent's own files and list commands, and makes changes with the agent's own commands too (`claude plugin …`, `codex plugin …`). Quilt keeps no catalogue of its own and does not judge what is safe. It only shows where things came from and what runs by itself.

## Where to open it

In `This device › Setup`, press `Open` on the **Skills and plugins** row below the four stops. This row is not a stop you need to use Quilt, so it does not count toward Setup's progress. The steps are Find → Choose → Changes → Check.

## Find: what is installed

There is one card per agent, in the order Claude Code → Codex → Antigravity.

- **Plugins.** The name, which marketplace and repository it came from (or a local folder), the version and commit, whether it is on, and what runs by itself (hooks and MCP servers). What runs by itself does not reach the approval rules as tool calls, so its count is shown separately in the warning colour.
- **Marketplaces.** The kind (github, git, url, folder) and source, and the commit of the copy you have now.
- **Skills and commands.** Those outside plugins, and where they are.

Antigravity shows as not readable in this version (`Not readable in this version`). If you have nodes, choose this machine or a node beside the title. The lists of virtual machine · container · remote nodes are read only; to change them, change them on that node's side.

## Choose · Changes · Check: making changes

1. In **Choose**, pick `Update` or `Remove` for each installed plugin, and add with `Install from a marketplace…` (only from marketplaces registered on this machine) and `Add a marketplace…`. Each git marketplace also has a `Refresh marketplace <name>` row. It only fetches that copy again; installed plugins stay as they are.
2. **Changes** lays out, for each change, current → new version and commit, the hooks and MCP servers that will newly appear, and the exact command lines that will run. You see them before anything runs. Press `Apply 1 change` (or `Apply N changes`).
3. **Check** is the result read again after applying. Where the hub can undo something, the row has `Undo`.

The hub does not pass `-y`, `--yes` or `--prune` to agents. A command a marketplace has set is accepted only if it is exactly what you saw.

## Who can make changes

- **Only a person applies.** From this machine's console, or from a phone paired with this hub. On the phone, every field that changes is laid out from top to bottom, with Apply where your thumb rests and Later below it.
- **Agents only propose.** When an agent asks with `hub_skill_propose` to install · update · remove, or to add a marketplace, one `skill` row stands in the Inbox. Nothing is installed. The row has the reason the agent wrote (Why) and the change it asked for, and the buttons are `Open in Changes`, `Decline` and `Later`. There is no `Approve`. `Open in Changes` puts that change in Changes and shows every line, and applying it there also closes the Inbox row.
- **HighFive and Explain's Task scopes do not answer.** Skill changes wait for a person even while you are away.
- **Connected hubs only read.** `Skills and plugins` on a connection card in `<appliqué> settings › Incoming: connected here` opens that hub's list read only (when that connection allows settings). Changes are made from that machine's console or from a phone paired with that machine.

In a terminal, `hubctl skills inventory` shows the same list, and `hubctl skills plan` shows the commands that would run for a change. Applying is done on screen.
