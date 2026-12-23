---
title: Getting started
description: Install Quilt on a Mac, set up the hub, connect agents, and hand off a first node of work that you approve in the Inbox.
---

# Getting started

This chapter follows a Mac from the start to handing off your first node of work. The Linux desktop app has the same screens. For a Windows PC or a Linux server with no screen, see [Install, update and roll back](install.md). There are four steps: set up the hub → connect agents → add a node → hand off the first work.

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
3. If this machine has no hub, the **onboarding window** opens instead of the work window. Its rail on the left has Welcome, the four stations of Setup (Set up the hub, Connect agents, and Add a node and Other devices, marked `optional`) and Done; the one you choose is on the right. `Start` on Welcome goes to Set up the hub, which shows the first-install review. The console on the phone and in the browser has no such window: `This device › Install and update` opens first there.

Before you press anything, the review shows four groups and lets you choose. As its top line says, nothing changes until you press `set up the hub`.

| Group | What you choose |
|---|---|
| **Default agent** | The one agent on this hub that is always up and receives work. Each row shows the version, the path and the login state (`logged in`, `not logged in`, `login expired`, `login not known`). Among the logged-in ones, the first in the order Claude Code → Codex → Antigravity is selected as `recommended`. On a row that is not logged in, `log in` opens a Quilt terminal panel right under the row and runs that agent's login command there. Folding it with `hide terminal` does not stop the login, and when it ends Quilt checks again by itself. Antigravity's first run is its login, so it ends only when you leave it; press `check again` then |
| **Other devices** | `Let other devices in`. When on, the hub accepts phones and other hubs at this machine's Tailscale address. Without Tailscale, it offers this machine's private-network address with a warning ([The phone and devices](phone.md)) |
| **Runs in the background** | `Keep the hub running`. Agents and connections carry on after you close the Quilt window. On the Mac, the app registers the hub inside it as its own login item, so it shows as Quilt in Login Items in System Settings. In the current version it is always on |
| **What the default agent may do** | What the chosen default agent does without asking, and the approval rules used at first. New hubs also check the default agent's own tool calls against the approval rules ([Approval rules](gate-policy.md)) |

When you have chosen, press `set up the hub`. The steps show one after another (check this machine, install the hub, write the approval rules, start the default agent, accept other devices, register the background service, check that the hub answers; if you chose not to accept other devices, that step is left out and there are six), and when they finish you see the "The hub is running on …" screen. Setup carries on if you leave the screen.

**Until the hub answers: Hub on this Mac.** On a Mac, while this machine's hub does not answer, the Set up the hub station becomes the `Hub on this Mac` card, and the three stations after it and the window's `Next` are locked (with the reason in one sentence beside it). Before asking you anything, Quilt tries to fix it itself, twice at most, and shows what it does line by line: read the service's state again, put away an old hub and an old service file left behind (the file is moved to `~/.quilt/service-backup/`, never deleted), register again and wait, and look at the end of the hub's log for a known failure (port in use, home folder permissions, version mismatch) and fix it. When the hub answers, it goes on to Connect agents with nothing to press. If it still does not, you get one thing to do:

- Quilt is off in Login Items: a drawing of where to turn it on and `Open System Settings`. Turn it on and come back; Quilt notices and goes on.
- macOS refused the registration: macOS's reason in one line and `Try again`. macOS's own words are folded under `the hub's words`.
- The hub does not answer: the diagnosis in one line, `Try again` and `Copy diagnostics`. What is copied (the version, the macOS version, the service's state, the automatic tries, the last 50 lines of the log, with the home folder as `~`) is shown before you copy it.

Under the card the permissions come in two columns. **Needed now** is Run in the background (Login Items) alone; the ones under **When you turn a feature on**, such as notifications and local network, are asked when you turn that feature on.

![The end of the first install: the hub is running, with the default agent, other devices, the background service and the approval rules on one line each, and Connect agents below. The machine name is masked.](/captures/guide/install.webp)

If no agent is logged in, `set up the hub` is disabled and `set up without a default agent` appears. Set up with it, and choose a default agent later in `<appliqué> settings › Default agent`. The end screen's default agent row also says `no lead agent — choose one in` followed by a link to that section. If a step fails, its row shows the reason with `try again` and `show the log`.

**A hub set up without a default agent is not finished yet.** Setup's first station, Set up the hub, `needs attention`, and its row says what to do for each agent: `Log in` for one not logged in, `Make it the default agent` (which goes to the Default agent section) for one that is. The Summary's first steps show the same row. The onboarding window opens once more for this hub (until you press `Later` or Done for it), and reaching Done without a default agent takes you back to this first station instead.

**Later and Done in the onboarding window.** `Later`, at the bottom left, closes the window and keeps the station and step you stopped at; the Setup card on the work window's Summary and `This device › Setup` go on from there with `Continue`. `Back` and `Next: <next station>` on the right (`Skip` for an optional station not begun) move along the rail, and `Open Quilt` on Done opens the work window's Summary. A station's page shows its title once, at the window's head; the row below it is its state (`done`, `needs attention`, `not yet`), the reason, and `Start` or `Open`. While this machine has no hub, the onboarding window opens every time the app does, and `Set up the hub` on the Summary's This machine has no hub yet row opens it again.

## 2. Connect your terminal's agents: Connect agents

`Connect agents` at the bottom of the final screen opens a wizard. It attaches the Claude Code and Codex you normally use in a terminal to this hub, and gives the default agent and each node a role and instructions. The steps are Find → Choose → Changes → Check.

- In **Find**, choose the agents to attach. Claude Desktop also appears in the list.
- In **Choose**, pick a role, and a draft of the instructions is written in the Instructions card beside it. What you edit is used as is.
- **Changes** shows the diff of the files that will change and the settings that will change in a `Setting · Now · After` table.
- In **Check**, see the result of applying it, and if you do not like it, go back with `Undo`.

Pressing `later` takes you to the hub's Summary. The same wizard stays in `<appliqué> settings › Roles and instructions` and in the command palette (⌘K). In a terminal, `hubctl mcp install` makes the same connection ([Terminals](terminals.md)).

## 3. Add a node

Add a place for agents to work. At first, one project folder is enough.

1. Choose Nodes on the rail and press `+` (`Add a node`) in its panel. `Add a node` in the command palette (⌘K) and the Add a node stop of `This device › Setup` open the same panel.
2. Choose **Local folder** as the kind.
3. With `choose…` in front of the folder field, choose the project folder from the folder tree the hub shows.
4. In the agents field, choose the agents that will work in that node, and create it.

If the folder has a `CLAUDE.md` or `AGENTS.md`, a row appears on the Summary asking whether to take that file as the hub's instructions (`accept`, `Edit instructions`, `dismiss`). Other kinds of node are in [Nodes](pieces.md).

## 4. Hand off the first work and approve it

You give work to an agent in a terminal. The default agent's place is to relay messages between this hub's sessions and other hubs, so the input on the default agent's screen is locked at first (see below).

1. Open the new terminal panel with `+` in the Terminals panel of the rail, choose the project folder and Claude Code (or Codex), and press `open terminal`. If you went through Connect agents in step 2, this agent attaches to the hub through the terminal bridge ([Terminals](terminals.md)).
2. Tell the agent in the terminal what you want done. For example, "Run the tests in the dev node and tell me the result". The agent uses the hub's tools to hand the work to a session in the node or to run commands in the node.
3. When something beyond reading (writing a file, running a command) is about to happen in the node, the approval rules judge it. Anything set to `ask` waits in the **Inbox** as an approval. A count appears on Inbox in the rail, and a notification appears.
4. Select that row in the Inbox and it shows what (the command), where (the node) and why. Press `Approve` or `Deny` (you can attach a note), or put it off with `Later`. On the keyboard, A approves and D denies. Some rows, though, such as connection requests, flow offers and work sent from another hub, are decided only with that row's buttons ([Inbox](inbox.md)).

![An approval in the Inbox: a terminal's agent wants to run a command on the srv node, with Approve, Deny and Later.](/captures/guide/inbox.webp)

An approved command runs exactly once, and the result stays in the Inbox's **Decided** with who decided and what happened. See [Inbox](inbox.md) for details.

**To write to the default agent directly.** On the default agent's tab of the hub screen (for example `claude-1`), in place of the input field there is one line, "Typing to the default agent is off — give work through a terminal", and a `Terminals` link. If you still want to write to the default agent directly, turn on `Type to default agent` at the right end of that screen's head row. It stays on for this device only ([Hubs and the default agent](appliques.md)).

## What you see the first time: guide cards and Try these first

The first time you open the Summary, Terminals and the Inbox, a short guide card shows once at the top: what the screen is and what it is for in two sentences, a button to try it, `Close`, and a link to that page of this manual. On the Summary the hub card comes first and, once it is closed, the nodes card. The nodes card's `Make a KB folder` opens Documents' new collection form, and `Make an artifact folder` opens Add a node with Artifact host chosen; both ask for the name and the place first, and pressing them makes nothing yet. A closed card does not come back on this device; `Show them again` on the `guide cards` row of the settings' Appearance page brings them back.

Under Needs you on the Summary, the **Try these first** card offers three things: open a terminal, make a KB or artifact node, and send a test question to the Inbox (the default agent sends one short question). Each button does its thing once, only when you press it, and what the hub already has is ticked by itself. When all three are done, or you press `Hide`, the card goes away. The nodes, Terminals and Inbox screens, while still empty, say in one sentence what they are for, with a link to the manual.

## See how far you have come: This device › Setup

**This device › Setup** shows the four stops above (Set up the hub, Connect agents, Add a node, Other devices & hubs) on one screen. Each stop is marked `done`, `needs attention` (with one line of reason) or `not yet`, and `Open` or `Start` picks up where it stopped. The Setup card on the hub's Summary shows the same thing in one line, and disappears once all four are done.

In the desktop app, the `Settings` button at the foot of the rail opens this Setup page while any of the four stations is left, and once all are done, the page you last looked at in the settings window. `Settings…` in the app menu (⌘,; Ctrl+, on Windows · Linux) does the same.

Below the four stops is a separate **Skills and plugins** row. It is not something you must do to use Quilt, so it does not count as a stop; `Open` opens the plugins and skills that this machine's agents have installed ([Skills and plugins](skills.md)).

## What to read next

- To approve from your phone, see [The phone and devices](phone.md).
- To widen or narrow what agents do without asking, see [Approval rules](gate-policy.md).
- To open a terminal in the app and start an agent, see [Terminals](terminals.md).
- To split a large node of work across several terminals, see [Work split](work-split.md).
