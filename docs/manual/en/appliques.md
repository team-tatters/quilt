---
title: Hubs and the default agent
description: The console's rail, panel, first screen and hub screen, one set of settings laid out by what you come to do, the menu bar, and how to choose, name and restart the default agent.
---

# Hubs and the default agent

A hub is the Quilt server together with its nodes and its default agent. One runs on each computer, and you can also keep several on one machine. The default agent is the hub's own session rather than a node's; it receives work and starts on the first message.

The work window has three parts from the left: the **rail**, a narrow column of icons that is always there; the **panel** beside it, which lists one area at a time; and the screen, with its tabs at the top. The console starts on the hub screen of this machine's hub.

## The rail and the panel

The rail holds one button per area. From the top they are Inbox, Terminals, Boards, Nodes, Flows, Artifacts, Documents, Security and Hubs; Settings and the question mark (**Guide**) are at its foot. The names are shown in the console's language, and this page writes them in English; hold the pointer on a button to see its name. Press an area to open its list in the panel, together with the screen of that area you looked at last. Press the same button again to fold the panel away so the screen gets wider. The `‹` in the panel's corner, the handle at the window's edge and `⌘B` also fold the panel and bring it back. On Windows and Linux the key is `Ctrl+B`; in a terminal that key goes to the terminal. When you choose another tab, the panel shows the list for that tab's area. The console remembers the area you chose and whether the panel was folded.

The Quilt mark at the very top of the rail opens the first screen (below). The tabs you had open stay where they are.

The rail shows a number only for what waits for a person: on Inbox, the things waiting for your decision ([Inbox](inbox.md)); on Boards, the decisions boards wait for and the blocked cards ([HighFive and Jobs](highfive.md)). Security shows a dot when there is something to look at, and Settings shows one when a newer release is out.

**What each area's panel lists.** When the console knows more than one hub, the panel groups its list by hub, under a head with the hub's name and where it runs (`this machine` or `on another machine`). With one hub there is no head.

- **Inbox.** Everything that waits for your decision, or `Nothing waits for you.` Below it are `Open the Inbox` and the notices you have not read (`See {n} notices`), which open the Inbox.
- **Terminals.** The terminals on this machine, with `+` for a new terminal and the Terminals row that opens all of them. Agents, terminals and apps are grouped when there is more than one kind. A terminal whose program ended and that has been quiet for more than seven days folds under `Past`. Agents started in a terminal are on the hub's screen, in the **Terminal bridges** tab ([Terminals](terminals.md)). Terminals of other machines and those `Shared with you` follow.
- **App rows.** In the apps group of Terminals, pressing a row such as Claude, Codex or LM Studio opens a small menu. In the desktop app, `Open <app>` brings that app to the front when it is on this machine. For LM Studio, `Models and Helper Model…` goes to `Settings › Agents and models › Helper model`; for an agent's app, `Connect Agents…` goes to Connect agents with that agent chosen. Quilt cannot see the conversations inside the app.
- **Boards.** `Boards` at the top opens the list of all boards, and the `+` beside it is `Start a new goal`. The `Projects` row opens the project list, where you make a project with `New project` and a milestone with `New milestone`. Once the hub in front has projects, its boards are listed under their project, with the project's milestones and how much of each is done; press a milestone to open its screen. Ended projects and closed boards are folded. The Cover row is at the bottom ([HighFive and Jobs](highfive.md)).
- **Nodes.** Each hub's computers: this computer on top; below it, the folders, containers and virtual machines inside this computer; then the other computers with `connected` or `not connected`, and `Add a node`. Documents, artifacts and model servers are not here ([Nodes](pieces.md)). Nodes that are off fold into one line.
- **Flows, Artifacts, Documents, Security.** Each hub's row for that screen; Documents also lists the document collections ([Documents](documents.md)).
- **Hubs.** The hubs this console knows, each with its state. Pressing one switches to that hub. Pressing someone else's hub opens its Connection and Send work. If that hub only takes work, or does not answer, they open without switching to it. The `+` (`Connect a hub`) opens the fourth station of `Settings › Setup`, `Other devices & hubs`, at the branch for connecting a hub. Bringing in another device or a hub on another machine starts there, or at the two buttons at the head of `Settings › Devices and other hubs` ([The phone and devices](phone.md), [Handing off work and connecting hubs](handoffs.md)). `New hub here`, which puts one more hub on this machine, is in `Settings › Devices and other hubs › Hubs this app opens`, the command palette, and a line inside that station.

At the foot of the panel are the language and the usage number (for example `5h 59%`), the limit of the agent account in use now. Pressing the usage number opens `Settings › Agents and models › Account limits`. Settings at the foot of the rail opens the Setup page while any of Setup's four stations is left, and once all are done, the page you last looked at. Guide shows what works and what is missing on the hub you are looking at.

**Changing the rail.** `Rail and order`, in `Settings › Appearance`, lists the areas in the rail's order. Drag a row, or move it with Alt+↑/↓, and turn off the areas you do not use. Inbox is always shown, and Settings stays at the foot. `Reset rail` puts back the first order. The hub keeps this, so every console of yours shows the same rail.

**Narrower windows.** Between 721 and 1023 pixels wide, the rail stays and the panel opens over the screen; choosing a row closes the panel. At 720 pixels and below the console takes the phone layout ([The phone and devices](phone.md)).

The thin strip at the bottom of the screen says how this console is attached to the hub. On the left are the hub's name and credentials; on the right are reload (↻), the interval at which it reloads by itself (auto refresh, 10 seconds by default), and **connection**. The command palette (⌘K) finds screens, settings and sessions by name from anywhere. The number keys pick the tabs at the top. ⌘1 to ⌘9 (Ctrl+1 to Ctrl+9 on Windows and Linux) bring the first to the ninth tab after the hub's tab to the front, and ⌘0 (Ctrl+0) opens this machine's hub Summary, switching to this machine's hub if another hub is shown. They also work while you are typing in a terminal, and the shell does not receive them. The phone layout has no such keys.

## The first screen

When no tab is in front (all tabs are closed, or you pressed the Quilt mark), the first screen shows.

- **The search line.** "Where to?" opens the command palette (⌘K), which finds a screen, a terminal, a board or a command.
- **Pinned.** The hubs, boards, terminals and nodes you open often. `Add pin` finds one to pin, and the pin on a Recent row pins that row; × takes a pin off. The hub keeps the pins, so they are the same on each of your consoles. A hub too old to keep them says so, and the pins then stay on this device only.
- **Recent.** What you opened last on this device, newest first, six at most.
- **Inbox.** At the bottom, how many things wait for you, leading to the Inbox.

A pin or recent row whose hub is gone, not connected or not answering stays with one line saying why.

## The hub screen

Press a hub in the Hubs panel (or ⌘0 for this machine's hub) to open it. Its tabs are **Summary**, **Agents**, **Terminal bridges**, **Activity** and **Connection**; the head stays over all of them. Someone else's hub has two tabs, **Connection** and **Send work**.

- **Summary.** The head shows the hub's name, where it runs, and one line on how many sessions are working and how many nodes are awake. It also has `New terminal`, `Send file…` (when there is a connected hub, [Sending files](files.md)) and `Hand off work`. Below the head, these come in order. First is **Needs you**: what waits for you, with `Open Inbox`, and the notice lines. Examples of notices are that this machine has no hub yet, that a newer hub is available (`update the hub`), and that an instructions file was found. Then come **Try these first**, until all three are done ([Getting started](getting-started.md)); a card when the default agent could not start; the Setup card, until its four stations are done; **Recent work** with the open handoffs; the **Nodes** card; and the jobs. The Summary has no card for the agents: they are on the Agents tab.
- **Agents.** The hub's default agents and its nodes' sessions, each with its state. Press one to open it there; `‹ Agents` goes back to the list (a node's agent opens its node).
- **Terminal bridges.** The agents started in a terminal and attached to this hub ([Terminals](terminals.md)). The number on the tab is how many are here now, and unread messages are counted beside it.
- **Activity.** The record of what happened in this hub. You can follow who handed what to whom all the way through.
- **Connection.** How the hub is reached (network, address, last seen) and what each of the two hubs may do on the other. It also shows what to try when the hub is not reached (with `Check the connection again`), and the ways to connect a hub or add a device. When someone else's hub lets this console look inside, its agents and activity are listed here.
- **Send work** (someone else's hub). The sessions on that hub that take work, each opening the Inbox's `Send…` for that session, and `Send file…` where the connection allows sending files.

On a desktop-width screen there is no Settings tab on the hub screen; Settings is at the foot of the rail. On a phone the tabs are Summary, Activity, one per default agent, and Settings.

![A hub's Summary: what is waiting for you, the nodes and their states, recent work shown with open work, and jobs.](/captures/guide/applique.webp)

## Settings

There is one set of settings, laid out by what you come to do. It is the same on every platform: the desktop app's settings window, a browser and a phone show the same pages in the same order. Choose a hub at the head, and its settings are on the same pages as this device's own. A section that is kept only on this device has `This device only` beside its name. Every other section belongs to the chosen hub and reads and writes that hub's settings file (`hub.json`).

**In the desktop app, it is one settings window.** In the Mac, Windows and Linux app the settings are not in the work window but in one separate **settings window**. `Settings…` in the app menu (⌘,; Ctrl+, on Windows and Linux) and Settings at the foot of the rail open the settings window at Setup while Setup is left, and at the page you last looked at once Setup is done. The command palette and the place links around the screens open the settings window at the section each one points to. A link in a sentence on screen carries that section's real name (for example `Settings › Agents and models › Default agent`). Opening settings leaves the work window's tabs, panel and terminals as they are, and if the settings window is already open, it comes to the front. When you save in the settings window, the work window rereads the new value right away. On the phone, `Settings` at the end of the ≡ menu opens the same pages as a list. In a browser, Settings at the foot of the rail opens them as a screen, and the panel becomes the list of settings pages; press Settings again to fold it.

Setup comes first, then four groups: Every day, Connections, Workspace and Manage. Each page says in one sentence what it is for. A page that has a state to show (Approvals and safety, Network, Devices and other hubs) begins with a card that shows the current state. What you change is below that card.

| Page | Sections and what they do |
|---|---|
| Setup | The four stations of Setup and their state ([Getting started](getting-started.md)), and Skills and plugins ([Skills and plugins](skills.md)) |
| Agents and models | Default agent (which agent, its model and its effort), Model servers (the addresses of models), Roles and instructions (the hub instructions, written in place), Harness, Account limits (each agent account's limit windows and reset times, for the whole account including use outside Quilt), Accounts (your accounts, the order they take over in, node overrides, local models to fall back to), This hub's sessions (the tokens, turns and cost that Quilt sessions on this hub used; the cost is an estimate at API prices, in dollars, not a bill), Helper model (the model that writes drafts: flows, HighFive guidance, Explain), Sessions (a full conversation goes on in a fresh one; turns pause near a usage limit), Account switches (every time one account took over from another) |
| Approvals and safety | First, one table that covers the default agent, node agents, terminal agents, work other hubs send, and while you are away. It shows what each one does without asking you and when it asks. Then Sends and approval rules, and Node approval rules: each rule reads as a sentence, `Add a sentence` adds one, and a pattern is written only under the rule's Advanced ([Approval rules](gate-policy.md)) |
| While you're away | Jobs, HighFive ([HighFive and Jobs](highfive.md)), Flows (how many run at once) |
| Notifications | Notifications (This device only: what reaches this device, and when), My phones (whether each phone paired with this hub is notified while its app is closed) |
| Network | Now (Tailscale, the network profile in use, who reaches this hub), Doors this Mac opens (apps and phones, remote servers, web preview, shared pages: who reaches each), Reaching other hubs (the address each connected hub is reached at, and its last contact), Network profiles (`Change network…` opens the wizard that changes the network profile) |
| Devices and other hubs | Now, with `Add a device` and `Connect another hub` at the head; Phones and computers (one card per device; what it may do is under `Rights`), Other hubs (both directions on one card), Hubs this app opens (This device only: the hubs this console knows, `New hub here`, and removing one), Connect to a hub (This device only: where you paste a link you received) |
| Received files | Where the files other devices and hubs send land, and when you are asked ([Sending files](files.md)) |
| Basic features (on a phone; elsewhere they are in the rail) | Documents, Artifacts |
| Environments (`Node sets and kinds` on a computer) | Nodes (on a phone), Node sets (on a computer), Node kinds, Node jobs ([Nodes](pieces.md)). A node's own settings are also on its screen's Settings tab |
| Terminal | Terminal look (theme, font, size and padding, kept on the hub and the same on every device), Copy and paste (This device only: copy and paste keys, copy on select, and a terminal text size for this device ; if left empty, the size Terminal look chose is used), Terminal links (This device only), Built-in HUD (the status line under an agent in a terminal: mode, layout, items and a preview) |
| Long conversations | Terminal continuity (going on in a fresh conversation, and mail nudges, for terminal agents — [Terminals](terminals.md)) |
| Appearance | Appearance (This device only: color scheme, app theme, conversation font, the screen's text size from 90 to 150% — the terminal does not follow it; in the desktop app also Menu bar and Dock, see The menu bar below), This hub (its name and version; costs everywhere are in dollars only) |
| Keyboard shortcuts (on a device with a keyboard) | The keys for commands (This device only) |
| Install, update and backup | Install and update (This device only: set up, check, update, restart or stop this machine's hub — [Install, update and roll back](install.md)), Storage (the room this hub takes on its machine, and `Clear cache…`), Backup and moving (earlier versions of the settings, moving to another hub) |
| Help | The documents this hub carries: the manual, the guide its agents read, and what changed in each version |
| Advanced | Settings file (edit the whole file with `raw json`), Connection details (the hub's key, the socket and the token file), Developer (This device only) |

**Storage and Clear cache….** `Settings › Install, update and backup › Storage` shows in three rows the room this hub takes on its machine. `Database` is `quilt.db`, which holds the records, terminal mail and hub state. `Archives` are older records moved out once the records passed 200 MB (`quilt-archive-<date>.db`). `Cache` is what may be deleted; `show` opens its items and why some stay this time. `Clear cache…` first shows what it will delete, what it will move to the trash and where, and what stays this time and why. Nothing is deleted or moved until you press `Clear cache`. It deletes update backups beyond the newest three, received attachments past their time, and the HUD's and model probes' caches. Archive files are not deleted: they go to the system's trash, so you can bring them back. Where there is no trash the hub can use, such as Windows, they go to `trash/<date>/` in the hub's home folder. In this release the old record files (`transcript.jsonl`, `terminals.json`, `state.json`) stay, so you can still roll back to the release before. `quilt.db`, the settings, keys and tokens are never touched. When it is done, one line says how much was freed and the sizes are read again. The button is there only in a console opened on that hub's machine (the operator token); the phone and other machines' consoles see the sizes only. From a terminal, use `hubctl storage` and `hubctl cache clear`; without `--yes`, `hubctl cache clear` only lists.

**Whose settings these are.** The head of the settings names the chosen hub and where it runs: `this machine`, or `on another machine` for a hub you reach from elsewhere. For a hub on another machine, what only that machine's person may change is off, with the reason beside it.

You save each section with the `save` right below its fields; a switch that says it saves at once does so when pressed. There is no button that saves everything at once. Each save keeps the previous version on the hub, and you can restore it in Backup and moving. If you change a field the hub reads only when it starts, the button changes to `save and restart the hub`. Search settings at the top left and the command palette find pages and sections by their names and words, in the screen's language and in English (for example `network` or `phone`).

**Usage.** The number at the foot of the panel (for example `5h 59%`) is the same reading as `Settings › Agents and models › Account limits`. When you switch accounts (for example, from your personal account to your work account for a work project), only the account in use now stays at the foot of the panel. Account limits shows, for each account, the sessions using it and the recent switch rows. An account no longer in use stays in the folded `Other accounts seen on this hub` below with the last numbers read, so you can see when that account's limit frees up. The foot of the panel stays as it is. A ring on each session's row shows how full that session's own conversation is ([Terminals](terminals.md)).

**Adding an account.** `Settings › Agents and models › Accounts` holds your own subscription accounts. Each is in a folder of its own on the hub's machine, where you sign in with the agent's own login. Quilt keeps no token of them. `Add an account` begins with `Found on this Mac` (`Found on this computer` on other systems), listing the agents signed in on the hub's machine. Each row shows the agent, the account, where its sign-in is kept, and `Add`. No token or other secret is read or shown, and a console on another machine sees the agent and its state without the account's email. `A new account by name` adds one that is not signed in yet: choose the agent, give it a name, tick that the account is yours, and press `Add`. The hub makes a folder of its own for the new account. Sign in once in that folder with `Sign in here` (which opens a terminal in that folder with the agent's own login), or copy the line shown (for example `CODEX_HOME=… codex login`) into a terminal on the hub's machine. Then press `Look again`. You can add a folder you already use, such as `~/.company-codex`, as it is under `A folder already signed in`. Your own sign-in stays as it is. A session on a local node then opens with the first ready account of its agent. When that account reaches its limit or its sign-in expires, the Inbox (or HighFive) asks whether to wait (or sign in again) or to hand the work to another agent. Quilt does not move the work to another account of the same agent by itself, and moving it is yours to choose ([Nodes](pieces.md)). `claude.main` and your own terminals always stay on your own sign-in. Antigravity is found but `used as it is`: its sign-in is a single keychain entry that cannot be split into accounts. When nothing is found, one line says why (not signed in, or only in the keychain).

A connected hub's settings open only when that connection is Full trust. Otherwise, choosing that hub shows one line with the reason instead of its pages, and you change that hub's settings on its own machine.

## The menu bar

The desktop app stays in the Mac's menu bar (the notification area tray on Windows and Linux) even with its window closed. Its icon shows what is waiting for you, and pressing it opens a short menu. The menu is a plain system menu, not a screen, and the hub keeps running on its own whether the app is open or not. The menu's words follow the console's screen language.

**Turning it on and off.** In the desktop app, `Settings › Appearance › Appearance` has a `Menu bar and Dock` group (This device only). `Keep Quilt in the menu bar` is on by default: closing the window leaves Quilt in the menu bar, and only `Quit Quilt` in the menu ends it. With this switch off, closing the last window ends Quilt. On a Mac there is a second switch, `Show in the Dock when no window is open`, off by default. With that switch off, Quilt leaves the Dock while no window is open and comes back as soon as a window opens. You can change the second switch only while the first switch is on. Both switches save the moment you press them. A browser and a phone have no menu bar and do not show the group.

**What the menu holds.** The menu asks the hub every 15 seconds and again when the pointer reaches the icon, so the numbers are the hub's own. From the top:

- **Waiting.** How many things wait for you, then the first five. An ordinary tool approval opens a small submenu of `Approve`, `Deny` and `Open in Quilt`; every other kind opens the window at that item. When there are unread notices, one line says how many.
- **Attention.** Accounts past their usage limit, sessions whose conversation is nearly full, work another hub handed here, and updates you must do: three lines at most, and one more line for the rest. A line about a usage limit opens `Settings › Agents and models › Account limits`; the other lines open that session or the Inbox.
- **Send….** The five sessions this device sent to last. On a Mac a small box asks what to send and a notification says how it went; on Windows and Linux, and before you have sent anything, the window's `Send…` opens ([Inbox](inbox.md)).
- **Recent artifacts.** The five latest artifacts (below).
- **Usage.** One line that shows how much of the current session limit the default agent's account has used, as at the foot of the panel.
- **Terminal windows.** Terminals you opened in their own window, by title. They stay open when the work window closes, and this is where you find them.
- `Open Quilt`, `Settings…` and `Quit Quilt (the hub keeps running)`. When the hub does not answer, the menu says `Hub not connected` and keeps only Send…, Recent artifacts and these three.

**When you close the window.** Closing the work window removes the window and its web page entirely rather than hiding it, so the memory the screen used is given back. The settings window closes with it. Terminal windows stay; apart from them, only the icon remains. `Open Quilt`, any line that opens an item, or (on a Mac) the Dock icon makes the window again, at that item when there is one. The hub, its sessions and terminals are not touched.

**Notifications.** While no Quilt window is open, an item that newly starts waiting shows once as a system notification. It reads `Quilt — waiting for you`, with the item's title, in the console's screen language like the menu. What was already waiting when the app started is not announced, and the same item is never announced twice. While a window is open, the window's own notifications do this instead ([Inbox](inbox.md)). Pressing the notification opens the window at that item. On Windows this works while the notification is on screen; one pressed later in the Action Center does not lead there.

**Recent artifacts.** The five latest artifacts of this hub and of the connected hubs whose artifacts this hub's list includes. This hub's rows carry a small still picture of the page. Choosing one opens its address in the default browser. On a Mac, holding ⌥ while choosing one of this hub's artifacts opens it in Quick Look instead; a row from a connected hub has no picture and no Quick Look. `All artifacts in Quilt` opens the full list in the window. When there is no list, one line says why: no artifact node on this hub, artifacts not reached, or no artifacts yet.

**Windows and Linux.** The same menu is in the tray. Only a Mac shows the waiting count beside the icon; on Windows the count is in the icon's tooltip, and on both Windows and Linux it is the menu's first line. The Dock switch, the small Send box and Quick Look are a Mac's. On Linux the icon is drawn with AppIndicator: the .deb installs `libayatana-appindicator3-1` and the AppImage carries it. GNOME shows no tray icons by itself, so you need the AppIndicator extension (Ubuntu has it on by default).

## The default agent

The default agent is one of `claude.main`, `codex.main` and `antigravity.main`. It does not start when the hub starts; the first message to that session starts it. Messages from the console, `hubctl send`, relays from other sessions, jobs and HighFive all start it, so there is no need to press start. A session that has not started shows as an empty ring, with "not started yet — the first message starts it" above the input. This is the normal state and nothing needs fixing.

Press the default agent's row on the hub screen's Agents tab to open its screen (on a phone, its tab or its row in Agents). The tabs are Conversation, Terminal (`claude.main` only: the hub's shell and taking over the conversation), Handed out (work this session handed off) and What it is told (the instructions this session reads).

What it is told is a read-only preview. It shows what each layer reads, but nothing is edited there. Under its head is the line `Edited in one place, with Changes and Undo:`. Its link (`Settings › Agents and models › Roles and instructions`) goes to the one place instructions are edited. That place shows what would change first, and you can take a change back with Undo.

### Writing to the default agent directly: Type to default agent

The default agent relays messages between this hub's sessions and other hubs, so giving it work straight from its screen does not go well. That is why the input field on the default agent's screen is locked at first, and work goes to an agent in a terminal.

- **When locked.** In place of the input field there is one line, "Typing to the default agent is off — give work through a terminal", and a `Terminals` link. The conversation history, approvals and state still show.
- **Unlocking.** Turn on the `Type to default agent` switch at the right end of the head row. When the switch is on, typing and `@` work as before; turn the switch off and the input field locks again.
- **This device only.** On this device, the switch stays on until you turn it off. Other devices (a phone, another Mac) start locked.
- **Only a person's typing is locked.** Another session's `hub_send`, jobs, flows, answers to questions and the Inbox's `Send…` still reach the default agent when it is locked. Node sessions and terminals have no such switch and are never locked.

### Choosing and restarting the default agent

Choose one of Claude Code, Codex and Antigravity in `Settings › Agents and models › Default agent`. Each row shows whether the agent was found on that machine, its login state, and what is running now (`current`, `running now as <session>`). If the agent was not found, the row is disabled with `not found on <machine>`. Only the chosen agent's fields appear below: for Claude Code, model and effort, working folder, permission mode and launch arguments; for Codex, model and effort and MCP tool approval; for Antigravity, model and effort.

The hub reads which default agent to run only when it starts. So when you choose a different one, an `Applies after restart.` strip appears and the button is `save and restart the hub`. Until then, the current default agent keeps working. `undo` goes back to the one in use now. If the hub is on another machine, restart it on that machine.

### The name

On screen the default agent shows by a name rather than its session id. If you do not set one, it is the kind and a number, such as `claude-1` or `codex-1`; Claude on a second hub becomes `claude-2`.

- **Changing it.** Press the name at the head of the default agent's screen and it becomes an input field. Enter saves, Esc cancels. Saving it empty goes back to the automatic name.
- **Names that are refused.** Longer than 64 characters, containing a line break or `/`, or already used by another default agent on this machine. Letters of any language, such as Korean, and spaces are allowed.
- **Calling it.** The name also works as an address. In the input on a session's screen, `@claude-1` asks that default agent, and a default agent on another hub is `<hub>/<name>`.

### When the default agent could not start

If the default agent's program is not on that machine or could not start, a card appears on the Summary. Press `copy the install command` to copy the command, install the program, and start the default agent again with `restart`. To make another agent on that machine the default agent instead, go to `Default agent`.

### When Codex or Antigravity is the default agent

On a hub with Codex as its default agent, handing off, asking, nodes, jobs, the Inbox and HighFive still work. What only Claude has is Ask in Documents, reading PDFs page by page, the Terminal tab on the default agent's screen, and reading the account's usage. Antigravity also gets the hub's tools and instructions from the hub, with nothing to add to `agy`'s settings. Other MCP servers and skills you keep in `~/.gemini`, and its `GEMINI.md`, are not in this session.

**A hub with Antigravity alone.** What works: the default agent the hub starts (`antigravity.main`), with the hub's tools, instructions and approval rules. You can also attach `agy` started in a terminal to the hub, send and receive messages there, use the hub's tools in it, and ask and answer other agents ([Terminals](terminals.md)). Two things do not work in this version. A node cannot run Antigravity on a subscription account, because a node's Antigravity is Gemini CLI, which needs a model provider's address. And there is no model for judging (HighFive's medium): judging needs Claude Code or Codex. Drafts can also use a local model.

## Adding and removing hubs

In `Settings › Devices and other hubs › Hubs this app opens` you add hubs to this machine (`New hub here`, which the command palette and a line inside the fourth station also open) and remove them. This is not a step you need in order to use Quilt, so it is outside Setup. Hubs on one machine are different hubs, so their settings, nodes and Inboxes are separate.

- `remove`: stops the service and takes it off the list. The folder stays.
- `delete`: also deletes the folder. Settings, approval rules, sessions, Inbox, paired devices and conversation history are gone and cannot be brought back. The panel first suggests exporting the settings with `export its settings`.
