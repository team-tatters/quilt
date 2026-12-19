---
title: Hubs and the default agent
description: The console's sidebar and hub screen, the two places settings live, and how to choose, name and restart the default agent.
---

# Hubs and the default agent

A hub is the Quilt server together with its nodes and its default agent. One runs on each device, and you can also keep several on one machine. The console starts on the hub screen, and in the sidebar only the hub you are looking at opens out as a box. The default agent is the hub's own session rather than a node's; it is always up and receives work.

## The sidebar

From the top, it is laid out like this.

- **Inbox.** What is waiting for you. The number beside it is the count of things waiting for your decision ([Inbox](inbox.md)).
- **Terminals.** Terminals on the machine this console is on. When an agent started in a terminal is attached to the hub, a **Terminal bridges** row appears under it ([Terminals](terminals.md)).
- **Hubs.** The hubs this console knows. Only the one you are looking at opens out as a box; the rest are one line each with name and state. Pressing a line switches to that hub. The `+` beside the title (`Connect a hub`) opens the fourth station of `This device › Setup`, `Other devices & hubs`, at that branch. Bringing in another device or a hub on another machine all happens at this station ([The phone and devices](phone.md), [Handing off work and connecting hubs](handoffs.md)). `New hub here`, which puts one more hub on this machine, is in `This device › Hubs here`, the command palette, and a line inside that station.
- **App rows.** Pressing a row marked `app`, such as Claude, Codex or LM Studio, opens a small menu. In the desktop app, `Open <app>` brings that app to the front when it is on this machine. For LM Studio, `Models and Helper Model…` goes to `<appliqué> settings › Helper model`; for an agent's app, `Connect Agents…` goes to Connect agents with that agent chosen. Quilt cannot see the conversations inside the app.
- At the very bottom, **Settings** (**This device** on the phone and in the browser), the question mark (**Guide**), and the usage number (for example `5h 59%`). Settings opens the Setup page while any of Setup's four stations is left, and once all are done, the page you last looked at in the settings window. Guide shows what works and what is missing on the hub you are looking at. The usage number is the limit of the agent account in use now, and pressing it opens `<appliqué> settings › Account limits`.

Inside the open hub box are Activity, the default agent (a row such as `claude-1 · lead agent`), **Nodes** (one row and state per node), **HighFive**, **Flows** (Beta), and **Documents** with the document collections. You can fold Nodes with ▾; nodes that are waiting for a person or failed to start stay visible when folded.

The thin strip at the bottom of the screen says how this console is attached to the hub. On the left are the hub's name and credentials; on the right are reload (↻), the interval at which it reloads by itself (auto refresh, 10 seconds by default), and **connection**. The command palette (⌘K) finds screens, settings and sessions by name from anywhere. The number keys pick the tabs at the top: ⌘1 to ⌘9 (Ctrl+1 to Ctrl+9 on Windows · Linux) bring the first to the ninth tab after the hub's tab to the front, and ⌘0 (Ctrl+0) opens this machine's hub Overview, switching to this machine's hub if another one is shown. They work with the keyboard in a terminal too, and the shell does not receive them; the phone layout has no such keys.

## The hub screen

Press a hub's name in the sidebar to open it. It has three tabs; the desktop app has no Settings tab, so there it has two, Overview and Activity (settings are in the separate settings window).

- **Overview.** What is waiting for you and the counts, sessions (the default agent and the nodes' sessions), one line per node, jobs, and what happened. The head has `New terminal`, `Send file…` (when there is a connected hub, [Sending files](files.md)) and `Hand off work`. When there is something to do, a row leading to it appears at the top. For example: this machine has no hub (This machine has no hub yet), a newer hub is available (`update the hub`), the default agent could not start, an instructions file was found. When there is nothing to do, there is no row.
- **Activity.** The record of what happened in this hub. You can follow who handed what to whom all the way through.
- **Settings.** All of this hub's settings (`<appliqué> settings`). Only on the phone and in the browser.

![A hub's Overview: what is waiting for you, the default agents claude-1 and codex-1, the nodes and their states, recent work shown with open work, and jobs.](/captures/guide/applique.webp)

## Settings live in two places

Settings have two owners and two places. The screen title tells you the owner.

**In the desktop app, it is one settings window.** In the Mac · Windows · Linux app, the two places come together not in the work window but in one separate **settings window**. `Settings…` in the app menu (⌘,; Ctrl+, on Windows · Linux) and `Settings` at the bottom of the sidebar open this window at Setup while Setup is left, and once it is done, at the page you last looked at. The command palette and the place links around the screens open it at their section. A link in a sentence on screen carries that section's real title (for example `alpha settings › Default agent` or `This device › Setup`). Opening settings leaves the work window's tabs · sidebar · terminals as they are, and if the window is already open, it comes to the front. From the top, the window's sidebar has Search Settings, **Setup**, the five pages of **This device** (Appearance · Copy and links · Notifications · Hubs · Install and update), and the pages of the hub chosen with the picker at the **Hub** head. When you save in the settings window, the work window rereads the new value right away. On the phone and in the browser, it is This device and the hub screen's Settings tab, as below.

**This device** — belongs to this console and this machine. In the desktop app it is the settings window's This device pages; on the phone the gear in the bottom bar opens it, and in the browser This device at the bottom of the sidebar.

| Page | What it does |
|---|---|
| Setup | The four stops to first use and their state ([Getting started](getting-started.md)), and Skills and plugins ([Skills and plugins](skills.md)) |
| Console | Appearance (theme, conversation font, the screen's text size: 90 to 150%, the whole screen scales by that ratio and the terminal does not follow), Copy and paste (copy · paste keys, copy on select, and a terminal text size for this device only — left empty, it is `the appliqué's`, that is, the size that hub's Terminal look chose), Terminal links (its last line leads to the hub's Terminal look, where font, theme and cursor are chosen), Notifications. Kept in this console only. In the desktop settings window it splits into three pages: Appearance · Copy and links (Copy and paste and Terminal links) · Notifications |
| Hubs | Hubs here (the hubs this console knows, adding a hub to this machine with `New hub here` and removing one, and `Connect a hub` · `Add a device`, which open the fourth stop on that branch), Connect to a hub (where you paste a connection code you received) |
| Install and update | Set up, check, update, restart or stop this machine's hub ([Install, update and roll back](install.md)) |

**`<appliqué> settings`** — belongs to that hub. In the desktop app it is the settings window's Hub pages; on the phone and in the browser, the Settings tab of the hub screen. It reads and writes the hub's settings file (`hub.json`).

| Page | Sections |
|---|---|
| General | This hub (its name and version; costs everywhere are in dollars only), Terminal look (the terminal's theme · font · size · padding, kept on the hub and the same on every device; a text size for one device only, and copying, pasting and links, are each device's own, and the section's last line leads to `This device › Copy and paste`), Built-in HUD (the status line under an agent in a terminal: mode, layout, items and a preview), Storage (the room this hub takes on its machine, and `Clear cache…`) |
| Agents and roles | Roles and instructions, Default agent |
| Accounts and models | Account limits (each agent account's limit windows and reset times, for the whole account including use outside Quilt), This hub's sessions (the tokens · turns · cost that Quilt sessions on this hub used — the cost is an estimate at API prices, in dollars, not a bill), Accounts (account pools, the order accounts take over in, node overrides, local models to fall back to, and adding an account found on this machine), Helper model (the model that writes drafts: flows, HighFive guidance, Explain) |
| Continuity | Sessions (a full conversation goes on in a fresh one; turns pause near a usage limit), Terminal continuity (continuity and mail nudges for terminal agents — [Terminals](terminals.md)), Account switches (every time one account took over from another) |
| While you're away | Jobs, HighFive ([HighFive and Jobs](highfive.md)), Flows (how many run at once) |
| Nodes | Nodes, Node kinds, Node templates |
| Safety | Sends and approval rules, Approval rules ([Approval rules](gate-policy.md)) |
| Connections | Incoming: connected here, Received files ([Sending files](files.md)), Outgoing: other hubs, Incoming: reach this one, Hub key |
| Backup | Backup and moving (previous versions of the settings, moving to another hub) |
| Advanced | Settings file (edit the whole file with `raw json`) |

**Storage and Clear cache….** Storage, the last section of General, shows in three rows the room this hub takes on its machine. `Database` is `quilt.db`, which holds the records, terminal mail and hub state; `Archives` are older records moved out once the records passed 200 MB (`quilt-archive-<date>.db`); `Cache` is what may be deleted (`show` opens its items and why some stay this time). `Clear cache…` first shows what it will delete, what it will move to the trash and where, and what stays this time and why; only `Clear cache` does it. It deletes update backups beyond the newest three, received attachments past their time, and the HUD's and model probes' caches. Archive files are not deleted: they go to the system's trash, so you can bring them back (where there is no trash the hub can use, such as Windows, to `trash/<date>/` in the hub's home folder). In this release the old record files (`transcript.jsonl`, `terminals.json`, `state.json`) stay, so you can still roll back to the release before. `quilt.db`, the settings, keys and tokens are never touched. When it is done, one line says how much was freed and the sizes are read again. The button is there only in a console opened on that hub's machine (the operator token); the phone and other machines' consoles see the sizes only. From a terminal it is `hubctl storage` and `hubctl cache clear` (without `--yes` it only lists).

**Whose settings these are.** The head of a hub's settings says its owner and where it runs: `<appliqué> settings · this machine`, or `· on another machine` for a hub you reach from elsewhere. There, what only that machine's person may change is off, with the reason beside it. This device's head says its owner with a chip, `this machine`.

You save each section with the `save` right below its fields. There is no button at the top of the screen that saves everything at once. Each save keeps the previous version on the hub, and you can restore it in Backup and moving. If you change a field the hub reads only when it starts, the button changes to `save and restart the hub`. Search settings at the top left and the command palette find sections by name.

**Usage.** The number at the bottom of the sidebar (for example `5h 59%`) is the same reading as Account limits on the Accounts and models page. When you switch accounts (for example, from your personal account to your work account for a work project), only the account in use now stays at the bottom, and Account limits shows, for each account, the sessions using it and the recent switch rows. An account no longer in use stays in the folded `Other accounts seen on this hub` below with the last numbers read, so you can see when that account's limit frees up. The bottom stays as it is; how full each session's own conversation is shows as a ring on its row ([Terminals](terminals.md)).

**Adding an account.** Accounts begins with `Found on this Mac` (`Found on this computer` on other systems): the agents signed in on the hub's machine, one row each with the agent, the account and where its sign-in is kept, and `Add` on the row. No token or other secret is read or shown, and a console on another machine sees the agent and its state without the account's email. Claude Code's own sign-in renews itself on that machine and cannot be lent, so `Add` shows two steps: 1. run `claude setup-token` in a terminal on the hub's machine and sign in in the browser, 2. paste the token it prints into `Token`; the hub writes it to its keys folder, only you may read it, and it is not shown again. For Codex, give the new account a name: the hub makes a folder of its own for it, you sign in once in that folder with the line it shows (`CODEX_HOME=… codex login`, with a copy button), then press `Look again`; your own Codex sign-in stays as it is. A Codex session on a local node then opens with the pool's first ready account. When that account reaches its limit or its sign-in expires, the Inbox (or HighFive) asks whether to wait (or sign in again) or to hand the work to another agent; Quilt does not move it to another Codex account by itself. A Claude Code session on a local node works the same way with the pool's Claude accounts; an account whose token is refused is marked expired. Moving work to another account of the same agent is yours to choose ([Nodes](pieces.md)). `claude.main` and your own terminals always stay on your own sign-in. Antigravity is found but `used as it is`: its sign-in is a single keychain entry that cannot be split into accounts. When nothing is found, one line says why (not signed in, or only in the keychain). The JSON and the token file are folded under `Other ways`.

A connected hub's settings open only when that connection is Full trust. Otherwise, choosing that hub shows one line with the reason instead of its pages, and you change that hub's settings on its own machine.

## The default agent

The default agent is one of `claude.main`, `codex.main` and `antigravity.main`. It does not start when the hub starts; the first message to that session starts it. Messages from the console, `hubctl send`, relays from other sessions, jobs and HighFive all start it, so there is no need to press start. A session that has not started shows as an empty ring, with "not started yet — the first message starts it" above the input. This is the normal state and nothing needs fixing.

Press the default agent's row to open its screen. The tabs are Conversation (the conversation), Terminal (the hub's shell and taking over the conversation), Handed out (work this session handed off) and What it is told (the instructions this session reads).

What it is told is a read-only preview. It shows what each layer reads, but nothing is edited there: the link on the `Edited in one place, with Changes and Undo:` line under its head (`<appliqué> settings › Roles and instructions`) goes to the one place instructions are edited, which shows what would change first and takes it back with Undo.

### Writing to the default agent directly: Type to default agent

The default agent relays messages between this hub's sessions and other hubs, so giving it work straight from its screen does not go well. That is why the input field on the default agent's screen is locked at first, and work goes to an agent in a terminal.

- **When locked.** In place of the input field there is one line, "Typing to the default agent is off — give work through a terminal", and a `Terminals` link. The conversation history, approvals and state still show.
- **Unlocking.** Turn on the `Type to default agent` switch at the right end of the head row. When on, typing and `@` work as before; turn it off and it locks again.
- **This device only.** The switch stays on on this device until you turn it off. Other devices (a phone, another Mac) start locked.
- **Only a person's typing is locked.** Another session's `hub_send`, jobs, flows, answers to questions and the Inbox's `Send…` still reach the default agent when it is locked. Node sessions and terminals have no such switch and are never locked.

### Choosing and restarting the default agent

Choose one of Claude Code, Codex and Antigravity in `<appliqué> settings › Default agent`. Each row shows whether it was found on that machine (if not, it is disabled with `not found on <machine>`), its login state, and what is running now (`current`, `running now as <session>`). Only the chosen agent's fields appear below: for Claude Code, model and effort, working folder, permission mode and launch arguments; for Codex, model and effort and MCP tool approval; for Antigravity, model and hub tools.

The hub reads which default agent to run only when it starts. So when you choose a different one, an `Applies after restart.` strip appears and the button is `save and restart the hub`. Until then, the current default agent keeps working. `undo` goes back to the one in use now. A hub on another machine is restarted on that machine.

### The name

On screen the default agent shows by a name rather than its session id. If you do not set one, it is the kind and a number, such as `claude-1` or `codex-1`; Claude on a second hub becomes `claude-2`.

- **Changing it.** Press the name at the head of the default agent's screen and it becomes an input field. Enter saves, Esc cancels. Saving it empty goes back to the automatic name.
- **Names that are refused.** Longer than 64 characters, containing a line break or `/`, or already used by another default agent on this machine. Letters of any language, such as Korean, and spaces are allowed.
- **Calling it.** The name also works as an address. In the input on a session's screen, `@claude-1` asks that default agent, and a default agent on another hub is `<appliqué>/<name>`.

### When the default agent could not start

If the default agent's program is not on that machine or could not start, a card appears on the Overview. Copy the install command with `copy the install command`, install it, and start it again with `restart`. To make another agent on that machine the default agent instead, go to `Default agent`.

### When Codex or Antigravity is the default agent

A hub with Codex as its default agent still does handing off, asking, nodes, jobs, the Inbox and HighFive. What only Claude has is Ask in Documents, reading PDFs page by page, the Terminal tab on the default agent's screen, and reading the account's usage. Antigravity reads MCP servers only from `agy`'s own settings, so to give it the hub's tools, add the quilt server to `agy`'s settings.

## Adding and removing hubs

In `This device › Hubs here` you add hubs to this machine (`New hub here`, which the command palette and a line inside the fourth station also open) and remove them. This is not a step you need in order to use Quilt, so it is outside Setup. Hubs on one machine are different hubs, so their settings, nodes and Inboxes are separate.

- `remove`: stops the service and takes it off the list. The folder stays.
- `delete`: also deletes the folder. Settings, approval rules, sessions, Inbox, paired devices and conversation history are gone and cannot be brought back. The panel first suggests exporting the settings with `export its settings`.
