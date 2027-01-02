---
title: Getting started
description: Install Quilt on a Mac, set up the hub, connect agents, and hand off a first piece of work that you approve in the Inbox.
---

# Getting started

This chapter follows a Mac from the start to handing off your first piece of work. The Linux desktop app has the same screens. For a Windows PC or a Linux server with no screen, see [Install, update and roll back](install.md). There are four steps: set up the hub, connect agents, add a node, and hand off the first piece of work.

## What you need

- A Mac with Apple silicon.
- One agent to use as the default agent, installed and logged in: one of Claude Code, Codex or Antigravity.
  - Claude Code: install it with `curl -fsSL https://claude.ai/install.sh | bash` and log in with `claude auth login`.
  - Codex: install it with `npm install -g @openai/codex` and log in with `codex login`.
  - Antigravity: log in with your Google account the first time you run `agy`.
- Tailscale, to connect a phone or another machine.
- tmux to use shell sessions, and Docker Desktop to use container nodes.

You can install an agent later. In that case, set up the hub without a default agent and choose one afterwards.

## 1. Open the app and set up the hub

1. [Download Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg), open it and move Quilt to the Applications folder. During the CBT the Mac app is the public download.
2. Open Quilt. The Mac app is signed with Developer ID and notarized by Apple, so macOS only asks once whether to open an app downloaded from the internet.
3. If this machine has no hub, the **onboarding window** opens instead of the work window. Its rail on the left lists Welcome, the four stations of Setup (Set up the hub, Connect agents, and two marked `optional`: Add a node and Other devices), and Done. Whichever you choose shows on the right. `Start` on Welcome goes to Set up the hub, which shows the first-install review. The console on the phone and in the browser has no such window: `Settings › Install, update and backup` opens first there.

Before you press anything, the review shows four groups and lets you choose. As its top line says, nothing changes until you press `set up the hub`.

| Group | What you choose |
|---|---|
| **Default agent** | The one agent on this hub that receives work. Each row shows the version, the path and the login state (`logged in`, `not logged in`, `login expired`, `login not known`). Among the logged-in ones, the first in the order Claude Code, Codex and Antigravity is selected as `recommended`. On a row that is not logged in, `log in` opens a Quilt terminal panel right under the row and runs that agent's login command there. Folding the terminal panel with `hide terminal` does not stop the login, and when the login ends Quilt checks again by itself. Antigravity's first run is its login, and that run ends only when you leave it. Press `check again` after you leave |
| **Other devices** | `Let other devices in`. When on, the hub accepts phones and other hubs at this machine's Tailscale address. Without Tailscale, it offers this machine's private-network address with a warning ([The phone and devices](phone.md)) |
| **Runs in the background** | `Keep the hub running`. Agents and connections carry on after you close the Quilt window. On the Mac, the app registers the hub inside it as its own login item, so that item shows as Quilt in Login Items in System Settings. In the current version it is always on |
| **What the default agent may do** | What the chosen default agent does without asking, and the approval rules used at first. New hubs also check the default agent's own tool calls against the approval rules ([Approval rules](gate-policy.md)) |

When you have chosen, press `set up the hub`. The steps show one after another: check this machine, install the hub, write the approval rules, start the default agent, accept other devices, register the background service, and check that the hub answers. If you chose not to accept other devices, that step is left out and there are six. When the steps finish, you see the "The hub is running on …" screen. Setup carries on if you leave the screen.

**Until the hub answers: Hub on this Mac.** On a Mac, while this machine's hub does not answer, the Set up the hub station becomes the `Hub on this Mac` card. The three stations after it and the window's `Next` are locked, with the reason in one sentence beside it. Before asking you anything, Quilt tries to fix the problem itself, twice at most, and shows what it does line by line:
  - read the service's state again
  - put away an old hub and an old service file left behind (the file is moved to `~/.quilt/service-backup/`, never deleted)
  - register again and wait
  - look at the end of the hub's log for a known failure (port in use, home folder permissions, version mismatch) and fix it. When the hub answers, Quilt goes on to Connect agents with nothing to press. If the hub still does not answer, you get one thing to do:

- Quilt is off in Login Items: a drawing of where to turn it on and `Open System Settings`. Turn it on and come back; Quilt notices and goes on.
- macOS refused the registration: macOS's reason in one line and `Try again`. macOS's own words are folded under `the hub's words`.
- The hub does not answer: the diagnosis in one line, `Try again` and `Copy diagnostics`. Before you copy, Quilt shows what will be copied: the version, the macOS version, the service's state, the automatic tries, and the last 50 lines of the log (with the home folder as `~`).

Under the card the permissions come in two columns. **Needed now** has only Run in the background (Login Items). You are asked for the ones under **When you turn a feature on**, such as notifications and local network, when you turn that feature on.

![The end of the first install: the hub is running, with the default agent, other devices, the background service and the approval rules on one line each, and Connect agents below. The machine name is masked.](/captures/guide/install.webp)

If no agent is logged in, `set up the hub` is disabled and `set up without a default agent` appears. Press `set up without a default agent`, and choose a default agent later in `Settings › Agents and models › Default agent`. The end screen's default agent row also says `no default agent — choose one in` followed by a link to that section. If a step fails, its row shows the reason with `try again` and `show the log`.

**A hub set up without a default agent is not finished yet.** Setup's first station, Set up the hub, shows `needs attention`. Its row says what to do for each agent: `Log in` for an agent that is not logged in, or `Make it the default agent` (which goes to the Default agent section) for one that is. The Summary's first steps show the same row. The onboarding window opens once more for this hub (until you press `Later` or Done for it), and reaching Done without a default agent takes you back to this first station instead.

**Later and Done in the onboarding window.** `Later`, at the bottom left, closes the window and keeps the station and step you stopped at. To go on from there, press `Continue` on the Setup card of the work window's Summary or in `Settings › Setup`. `Back` and `Next: <next station>` on the right (`Skip` for an optional station not begun) move along the rail, and `Open Quilt` on Done opens the work window's Summary. A station's page shows its title once, at the window's head; the row below it is its state (`done`, `needs attention`, `not yet`), the reason, and `Start` or `Open`. While this machine has no hub, the onboarding window opens every time the app does. You can also open it again with `Set up the hub`, on the Summary row that says "This machine has no hub yet".

## 2. Connect your terminal's agents: Connect agents

`Connect agents` at the bottom of the final screen opens a wizard. It attaches the Claude Code and Codex you normally use in a terminal to this hub, and gives the default agent and each node a role and instructions. The steps are Find → Choose → Changes → Check.

- In **Find**, choose the agents to attach. Claude Desktop also appears in the list.
- In **Choose**, pick a role, and a draft of the instructions is written in the Instructions card beside it. What you edit is used as is.
- **Changes** shows the diff of the files that will change and the settings that will change in a `Setting · Now · After` table.
- In **Check**, see the result of applying the changes, and if you do not like the result, go back with `Undo`.

Pressing `later` takes you to the hub's Summary. The same wizard stays in `Settings › Agents and models › Roles and instructions` and in the command palette (⌘K). In a terminal, `hubctl mcp install` makes the same connection ([Terminals](terminals.md)).

## 3. Add a node

Add a place for agents to work. At first, one project folder is enough.

1. Choose Nodes on the rail and press `+` (`Add a node`) in its panel. `Add a node` in the command palette (⌘K) and the Add a node station of `Settings › Setup` open the same panel.
2. In **Where it is**, keep `This computer` and write a name. The name field already holds one; click the field and what you type replaces it. Press `Next`.
3. In **How**, choose `Folder`. With `choose…` in front of the folder field, choose the project folder from the folder tree the hub shows, then choose the agents that will work in that node.
4. Press `Next` and go through **Install run shell** (there is nothing to install for a folder) and **How far**, where you choose `Run after approval` or `Run at once`.
5. **Check** lists the settings that will change. Press the `Apply` button (it also says how many changes), and the node is made.

If the folder has a `CLAUDE.md` or `AGENTS.md`, a row appears on the Summary asking whether to take that file as the hub's instructions (`accept`, `Edit instructions`, `dismiss`). Other kinds of node are in [Nodes](pieces.md).

## 4. Hand off the first work and approve it

You give work to an agent in a terminal. The default agent relays messages between this hub's sessions and other hubs, so the input on its screen is locked at first (see below).

1. Open the new terminal panel with `+` in the Terminals panel of the rail, choose the project folder and Claude Code (or Codex), and press `open terminal`. If you went through Connect agents in step 2, this agent attaches to the hub through the terminal bridge ([Terminals](terminals.md)).
2. Tell the agent in the terminal what you want done. For example, "Run the tests in the dev node and tell me the result". The agent uses the hub's tools to hand the work to a session in the node or to run commands in the node.
3. When something beyond reading (writing a file, running a command) is about to happen in the node, the approval rules judge it. Anything set to `ask` waits in the **Inbox** as an approval. A count appears on Inbox in the rail, and a notification appears.
4. Select that row in the Inbox and it shows what (the command), where (the node) and why. Press `Approve` or `Deny` (you can attach a note), or put it off with `Later`. On the keyboard, A approves and D denies. Some rows, though, such as connection requests, flow offers and work sent from another hub, are decided only with that row's buttons ([Inbox](inbox.md)).

![An approval in the Inbox: a terminal's agent wants to run a command on the srv node, with Approve, Deny and Later.](/captures/guide/inbox.webp)

An approved command runs exactly once, and the result stays in the Inbox's **Decided** with who decided and what happened. See [Inbox](inbox.md) for details.

**To write to the default agent directly.** Open the default agent (for example `claude-1`) from the **Agents** tab of the hub screen. In place of the input field there is one line, "Typing to the default agent is off — give work through a terminal", and a `Terminals` link. If you still want to write to the default agent directly, turn on `Type to default agent` at the right end of that screen's head row. It stays on for this device only ([Hubs and the default agent](appliques.md)).

## What you see the first time: guide cards and Try these first

The first time you open the Summary, Terminals and the Inbox, a short guide card appears once at the top. It gives two sentences on what the screen is and what it is for, a button to try it, `Close`, and a link to that page of this manual. On the Summary the hub card comes first and, once it is closed, the nodes card. On the nodes card, `Make a KB folder` opens Documents' new collection form, and `Make an artifact folder` opens Add a node with Artifact host chosen. Both buttons ask for the name and the place first, and pressing them makes nothing yet. A closed card does not come back on this device; `Show them again` on the `guide cards` row of the settings' Appearance page brings them back.

Under Needs you on the Summary, the **Try these first** card offers three things: open a terminal, make a KB or artifact node, and send a test question to the Inbox (the default agent sends one short question). Each button does its thing once, only when you press it, and what the hub already has is ticked by itself. When all three are done, or you press `Hide`, the card goes away. The nodes, Terminals and Inbox screens, while still empty, say in one sentence what they are for, with a link to the manual.

## See how far you have come: Settings › Setup

**Settings › Setup** shows the four stations above (Set up the hub, Connect agents, Add a node, Other devices & hubs) on one screen. Each station is marked `done`, `needs attention` (with one line of reason) or `not yet`, and `Open` or `Start` picks up where it stopped. The Setup card on the hub's Summary shows the same thing in one line, and disappears once all four are done.

In the desktop app, the `Settings` button at the foot of the rail opens this Setup page while any of the four stations is left. Once all are done, it opens the page you last looked at in the settings window. `Settings…` in the app menu (⌘,; Ctrl+, on Windows and Linux) does the same.

Below the four stations is a separate **Skills and plugins** row. You can use Quilt without it, so it does not count as a station. `Open` shows the plugins and skills that this machine's agents have installed ([Skills and plugins](skills.md)).

## What to read next

- To approve from your phone, see [The phone and devices](phone.md).
- To widen or narrow what agents do without asking, see [Approval rules](gate-policy.md).
- To open a terminal in the app and start an agent, see [Terminals](terminals.md).
- To split a large piece of work across several terminals, see [Work split](work-split.md).
