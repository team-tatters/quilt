# Changelog

What is new, what changed and what was fixed in each release of Quilt, newest first.

## 1.0.0-beta.31

### What is new

- Antigravity as a default agent: a hub can start Antigravity where it starts Claude or Codex. It gets the hub's tools and guidance, its commands go through the node's approval rules, and it can be stopped from the console. Sending input to a command that is still running asks first (an Antigravity before 1.6.4 cannot do it at all), and a rule that blocks the web also blocks a request with no address.
- Board and terminal: the terminal under the board starts as one folded line, and the terminal and the drawer move only when you press them. Changing the lead terminal is in the board's menu.
- Mocks and artifact previews can be zoomed in and out, from 10% to 400%, and a pin stays where you pressed at any zoom.

### What changed

- An agent that raises a decision on a board gives the problem it solves and, for each answer, what it brings and what it costs. The hub orders what waits for you by goal with the urgent first; the screen that shows it comes in a later release.
- A command of several lines is checked against the approval rules as a whole.
- A lead terminal's changes to a block that waits for a person, or to a decision that waits for an answer, now go through the person's approval.
- A flow's command step on a node takes the earlier step's value on standard input, and the value is no longer placed inside the command text.
- A flow cannot be made with a name that exists already, also when only the capitals differ, and an unsaved flow has Discard in place of Delete.

### What was fixed

- Approval rules: a command hidden after multi-byte characters inside quotes, after a backslash or in flags written together was allowed without asking; it now waits for you. Wrapped commands and a pager given after the command are asked about too.
- Flows: making an empty flow with an existing name and pressing Delete draft removed the existing flow; a large value was lost without notice; a flow or pipe whose name differed only in capitals was overwritten.
- Nodes: a shell session did not start on a node with no bash where sh is dash. A Windows node without Git Bash now refuses a command step and says why, and a command line sent to Git Bash is always quoted.
- Board: the Flow tab and the board list now give the same count of work in progress.
- Handoff text with a Korean path written in decomposed letters is sent to the end.
- Console: an approval in the Inbox shows the icon of the agent that asked, a saved flow is visible on a phone, Accept is off for a mock that cannot be shown here, and a pin lands where you pressed on a scrolled picture mock.
- The hub finds a permission question by reading the terminal's text as it is.

### After updating

- Antigravity started by the hub keeps its settings in the hub's folder: other MCP servers, skills and GEMINI.md from your own Antigravity settings are not in those sessions, and more of its commands wait in the Inbox than before. (optional)
- A Windows node needs Git Bash for a flow's command steps; without it the step is refused and says why. (optional)
- Update your other hubs too, so every hub checks commands against the approval rules the same way. (optional)

## 1.0.0-beta.30

### What is new

- Board: five tabs with Your turn, a Flow with a card drawer, Mocks and History tabs, one picker with search, a board summary beside the terminal, and reconnecting a lead terminal that dropped. The goal and its end conditions can be edited, and evidence shows a one-line summary with its source.
- Nodes: one table compares the computers of every hub, each node screen has five tabs, and adding a node takes five steps. A node can be tried before it is saved, an install says at which step it stopped, and connection and permissions are edited in place.
- Security: a four-step first setup, a daily check on a schedule and a check on demand, a list of what to do first, views by computer and repository with search and filters, raising a finding as an order or accepting the risk, and a way back after opening a node.
- Hubs: linking hubs takes four steps (find, check who it is, permissions, test). The hub screen has five tabs, your own hubs carry a two-letter badge, and another person's hub shows whether it is reachable and when it was last seen.
- Documents: setup takes a hub with no documents to the first open one in four steps, the folder can be changed, and documents open in a drawer.
- Artifacts: the chosen one shows live in place or says why it cannot, sharing sits above the preview, and there is a tab for the ways to open it. From your own linked hub you can change which of your devices reach an artifact.
- A board card that waits for you says what it asks in one sentence and has the button that does it.
- Cover does not publish an order that runs on a node where a person always waits, and learns that work is finished from the report of the session that did it.

### What changed

- The console has one shared frame of drawers, tabs, step lines and ways back. Picking an area on the rail opens its list and its screen together, and the light theme has stronger backgrounds and lines.
- The Inbox panel holds approvals only, and says who asks for what, where and why.
- Settings show only what can be changed for the chosen hub. The hub is chosen from a menu button, and Nodes, Artifacts, Documents and Security are lines that open their screens.
- A node with SSH that only agents may not command is now called view-only for agents, and your own shell on it stays.
- The same message is taken only once.

### What was fixed

- The hub no longer types into a terminal whose agent waits for a permission or an answer: mail notices, carried-over work and received file paths wait until the agent rests at an empty input box, and nothing is added to text you have not sent. The terminal says why mail is waiting.
- Keeping what you wrote: the console now asks before leaving an unsaved flow, a node's edited files or a half-filled add-node window, and keeps text in Settings when the hub's connection details change. Edited files and node settings stay when you switch hubs or the connection drops, and the console asks before a node with edits is closed or put to sleep. Settings that did not save are saved, and a newer flow draft is no longer overwritten without notice.
- The desktop app passed nine confirmations without asking; they are now asked inside the window.
- Telling the truth about what was read: node, Inbox, artifact and document lists, on the desktop and the phone, no longer say there is nothing when they could not be read. Documents no longer show as ready when the index is unknown, and saved artifacts or flows are no longer reported as failed.
- Security: the daily check no longer counts a locked, failed or unanswered run as done, and the first setup can be left when the result of the first check is unknown.
- Hubs and flows: linking a hub by another address or with a slow answer no longer misleads, and the screen no longer jumps or keeps another hub's flows.
- Board and terminal: the choice and the evidence mark you made stay when you switch terminals, and a disconnected board says when it was read.
- Phone: the update notice no longer returns at every start, and the waiting band and the usage button have the right height.
- Without Claude Code: setting up a hub, adding a node, a new account and HighFive no longer point a person who has only Codex or Antigravity to Claude, and the guide says what works with each.
- A held relay that was allowed at once is no longer lost, the indexing mark stays while indexing runs, and the status line no longer takes a git lock.

### After updating

- If you turned off 'Tell terminal agents about new mail' because of permission prompts, you can turn it on again in Settings, Notifications. Grok Build, Muse Code, OpenCode, GitHub Copilot CLI and pi do not get the notice for now; their mail stays in the mailbox. (optional)
- Before turning on the daily security check, update strata-kit on the computer that runs the hub. (optional)
- Update your other hubs too; an older hub cannot say why waking a node failed, and some of the new screens read less from it. (optional)

## 1.0.0-beta.29

### What is new

- The console has an icon rail with a panel for each hub, a Summary with tidy cards, and an empty first screen with search, pins, recent items and what waits for you. Each lead agent has its own tab.
- The phone works as a remote control of the desktop: a top line, a band, dropdowns, a menu and sheets. It says on the first run that it is Quilt's remote, and the board shows the leading terminal first.
- The board has a Flow (what you must do, the way to the goal, what came before and after a card, the record so far) and a Board of five columns, each showing five cards and "more". A split window shows the turn, estimate and account of one order, and a drawer sits beside the terminal. Mock-ups have their own list; pins are gathered and sent at once.
- Cover answers flow questions and can take a flow step you hand to it, and publishes an order only when a folder that a person always waits on has been set. A person sees, handles and undoes all of this in the Inbox, on the phone and in Settings.
- A node is a computer. A screen for this computer shows what is on it, adding a node asks three things (where, how, how far), and model servers and the built-in features have one list. A flow step picks where it runs: on this computer, in a container or in a virtual machine.
- Each computer reports its CPU, free memory, pressure, power and heat. Node screens show busy, free memory and stale, with a switch per node to turn the report off. Containers that were already on a computer can be listed and read.
- A new terminal window lets you pick the account and shows the line it will run.
- Windows tests run on the PC, and LM Studio is found through its lms.exe.

### What changed

- Screen words follow the screen language: about 850 sentences that showed in English, the handoff line, the phone's topic sheet, the rail and security names, and node screens now come from the dictionary in each language. Dates and times follow the app's language. The board keeps its English words.
- Terminal handoff is offered at 65% of the whole conversation window (1M), the 400k-token line is off by default, and the screen shows "66% of 1M". An old offer is withdrawn, and the size is measured again at the moment of approval.
- When the same board is read from two hubs, only the one of the home hub counts, and a copy is marked when home cannot be reached.
- Replacing the operator token gives the old token its grace period on every connection together. The help no longer prints the token.
- The hub does not start when it cannot read the operator token.
- Node commands that only read, such as a loop of read commands, are no longer asked about, and some commands that were wrongly taken for reading are now caught.
- Long answers of agent tools are shortened, and the full text is fetched again by a key. A new terminal starts with a short guide: its name now, unanswered mail, the board it leads and the hub's state.
- Start guidance also reaches Antigravity, the Codex page tells when its hooks wait for trust, and a forked conversation learns its new name.
- Manuals in six languages follow the new screens: console layout, board, Cover, nodes and models.

### What was fixed

- A switch of account was reported as failed although it had worked.
- A late verdict of Cover was used after it was too late.
- Commands with an option value that looked like a sub-command were not asked about.
- Stopping and removing a container, and dangerous commands inside one, now wait for a person on a node that sends directly.
- Seven problems found on a Windows PC, and Go tests that failed there, were fixed.
- Two unclosed style blocks, tests that touched a person's home folder and tests that failed on main were fixed.
- The helper model could not pick a model address that was added.

### After updating

- To let Cover publish orders by itself, add the folder a person always waits on in Settings > Away > HighFive. (optional)
- Terminal handoff now follows 65% of the whole conversation window (1M); a value you put in hub.json yourself is kept as it is. (optional)
- Before going back to an older version: a model address that has a key, or a setting that turns resource reading off, cannot be read by the older hub (hub rollback keeps it aside). (optional)

## 1.0.0-beta.28

### What is new

- The Inbox line that says an agent's folder is missing Quilt's connection, guidance or hooks has "Put it in every folder": it fills that folder and checks again, and the line closes when nothing is missing.
- Pressing a menu bar notice opens the window at the item it is about, on the Mac and on Windows as on Linux (on Windows while the notice is still on screen).

### What changed

- Send directly asks only about commands a rule names: the stock rules end with one that asks about every command, and that one now counts as the default. Deny rules, rules that name commands, and sensitive commands still wait.
- A node with several agents checks the model server of the agent that is asked for. Another agent whose model server is not ready is left out, said once in the Inbox, and starts on its next turn once the server is ready.
- The menu bar's settings, notices, usage line and send box are in your language, and its Chinese uses the same word for a hub as the app.
- The manual has a section on the menu bar, and its settings section follows the settings as they are now.
- The connecting guide says that full trust given to someone else's computer starts without reading boards.

### What was fixed

- Settings › Received files did not save a folder you picked.
- Send directly asked about every command under the stock approval rules.
- A node could not wake when one of its agents' model server was off, even for another agent.
- The menu bar's Korean quit line was not in the app's formal style.

## 1.0.0-beta.27

### What is new

- Agents in your terminals are told to use the hub from the start: the first line they read says which terminal they are, to read the mailbox and the project's board, and to put work of several steps on the board. Codex reads only that first line, so it carries what matters.
- A node can send an agent's commands at once ("Send directly — ask only for sensitive ones"). Deleting, a forced push, disk writes and commands the hub cannot read still wait for your yes, and the deny rules still refuse. Commands that come through another hub still ask. It is there to catch mistakes, not a security boundary.
- Settings › Harness shows a table of each agent and folder: the Quilt connection, the guidance block, the session hook, and for the last seven days how often each terminal used the hub and how soon.
- The hub checks at start and once a day that your agents' folders still have Quilt's connection, guidance and hooks, and tells you once in Needs you when something is missing.
- "Add to all folders" puts Quilt's connection (and the guidance you chose) into every config folder of an agent at once.

### What changed

- Setup recommends Quilt's guidance and session hooks: they are chosen by default, and skipping is a choice you make.
- Session hooks go into every config folder Quilt knows, and adding an account puts the guidance and hooks in its folder too. Links an account folder was missing are filled in; a file you wrote yourself is never replaced.
- The install guide shows the harness wizard whenever that step is not done, and the step is done once your agents have the guidance and hooks. Home opens the harness wizard for it.
- Connections between your own Macs read each other's boards. When a hub's boards are not shown, HighFive says why: not allowed, an older Quilt, or not connected.
- A terminal's alias (term.…) no longer looks like a button.

### What was fixed

- The harness step of the install guide could stay waiting after the wizard was done.
- The guidance agents read in a terminal could run past its size limit and be cut.

### After updating

- Open Settings › Harness and add Quilt's guidance and session hooks for your agents, so they use the hub and the board on every Mac. (optional)

## 1.0.0-beta.26

### What is new

- A first-run guide: a control board walks through the steps (the hub, uv, signing in to an agent, the harness), says which step failed and why, and a guide agent answers questions on the way. Agents that are not signed in yet are skipped and come back after you sign in.
- uv is installed for you from its official release, with its checksum checked, into Quilt's own tools folder.
- The harness wizard reads what your agents already have before touching anything. Its first choice keeps your own setup and adds Quilt's guidance beside it; you can also set up without a harness.
- The update notice: a popup and an update page show three lines of what is new, in your language, before you update.
- Boards of a connected hub: when a connection grants reading boards, that hub's boards appear in HighFive with the hub's name. They are read only; you write on them on their own hub. When the hub is not reached you see what was last read and when.
- A split terminal tab has one board drawer that follows the pane you last used, with a picker for the boards the tab's panes lead.
- The default agent has its own tab on the hub screen.
- HighFive is used more actively: agents are told to put work on a board, and a large request is offered as a board.

### What changed

- Korean text throughout the app, the hub's messages, the manual and the site is written in one formal style.
- Choice buttons are small rounded rectangles instead of capsules.
- The terminal lists the fonts installed on your Mac and uses the one you pick. ⌘W closes the tab; ⌃⌘W ends the terminal.
- The Security screen shows a source you skipped on purpose as a grey line; only a failure is red.
- Words around switching accounts say what actually happens, in six languages.
- Codex config folders you use are connected to Quilt as well, and adding, installing and removing cover every folder.
- The manual's HighFive Drive section matches how driving works now.

### What was fixed

- After an update, the app could open an empty start window while the hub restarted; it now waits for the hub and shows onboarding only when there is no hub.
- The status line could show a work account in a personal session; it shows the account the session uses.
- On a tailnet without Funnel allowed, the share link button did nothing; it opens the page to allow it.
- Publishing an order on a hub in English left its "Publish the order" card open; it closes in any language.
- Keychain dialogs no longer pop up when Quilt runs with a home folder that has no keychain.
- The Security screen on a phone: filter chips and links in a line have their proper shape and height.

## 1.0.0-beta.25

### What is new

- Codex picks its model from the account it is signed in with. The hub no longer carries Codex model names: a model you chose is used when your account lists it, otherwise the account's default. This holds for the lead Codex session and for Codex sessions in nodes.
- When Codex refuses a model for your account ("not supported when using Codex with a ChatGPT account"), the turn goes on with another model from your account's list on the same thread, and the conversation and the Inbox say in a sentence which model was refused, which one is used now and that another account can use it. Quilt never switches to another Codex account by itself.
- A privacy policy page: quilt.tatters.io/docs/privacy/ (Korean and English).
- Add an account from a folder you already sign in with (for example `~/.company-codex`): the hub records the folder only and never reads or copies the sign-in. The lead agents' Advanced settings take a config folder (CODEX_HOME, CLAUDE_CONFIG_DIR) beside the command, with a link to edit the settings file directly — write a shell alias such as `CODEX_HOME=~/.company-codex codex` there as a folder and a command.

### What changed

- The notice for a refused Codex model has buttons: Switch account, Keep the model it went on with, and Model settings. After switching accounts by hand, an account can be turned off (kept, with who turned it off and when, and turned on again). Codex accounts have Sign out…, which shows `CODEX_HOME=<folder> codex logout` to run yourself — Quilt never deletes Codex sign-in files.
- `hubctl config models codex` and the lead agent screen show the account's own model list and say "the account's default" where they said "light default". Codex models no longer show a price tier.
- The lead terminal panel under a board starts at 45% of the board's height (at least 280px), can be dragged up until only a 160px strip of the board is left, and a double click on its handle makes it tall or puts it back.
- A board names the person who answers as "person" (not the Mac's login name), and the hub writes board notices and decision evidence in the hub's language.

### What was fixed

- A one-shot agent run started inside a terminal window (`codex exec`, `claude -p`, `agy -p`) no longer takes that window's name, mail or the board it leads: it attaches as a background session (`.bg-n`), so the board's lead panel keeps showing the lead.
- The model list on codex-cli 0.178 and later: the hub's request was refused ("missing field params"), so the hub fell back to its own list.
- Install and update no longer keeps saying the hub could not be updated after it came up on the new version a moment later: the app waits up to 90 seconds for the hub, and Try again clears a failure that no longer holds.

## 1.0.0-beta.24

### What is new

- A terminal opens in a window of its own from its head row, the lead terminal panel under a board or the sidebar. One window a terminal; the original place says it is open in a window. The menu bar lists the terminal windows, they reopen where they were when Quilt starts again, and they stay open when the work window closes.
- One terminal window has one name on the hub. When several agent processes attach from the same window, the one that last used a tool owns the name, the mail and any board it leads; the others wait on standby. Sessions with no terminal window get their own name ending in `.bg-n`.
- Terminals shows one row per window, with standby processes in small text and windowless sessions in a Background group. A board's lead is picked from open windows only, and the board says when its lead's window has closed.
- When a new window would take over the name of a closed window that leads a board, the inbox asks first, with Yes and No.
- On a desktop, a board's three lists (waiting on your decision, waiting for Publish, in progress) fold and open, remembered for each board; a head chip opens its list.
- A terminal that leads a board opens that board's drawer by default, with the board on top. The Boards chip is always in the terminal head.

### What changed

- A board's columns scroll sideways and each column scrolls down; the board keeps room for its columns when the lists above are open or the terminal below is tall.
- `hub_here` lists the open windows and the background sessions.
- A board also reads an order whose file names the board, and says so when the board's own order list leaves it out.

### What was fixed

- Right after an update, the setup wizard no longer stays on "stopped" while the hub restarts: it says the hub is restarting, checks again every few seconds and when the window comes to the front, and has Check again.
- Board notices for a lead (Publish, answers, comments) reach the process you are talking to, not another process of the same window.
- Publish in a list no longer does nothing when the board cannot read that order: it says why.
- A card's drawer no longer draws over the terminal under the board.

## 1.0.0-beta.23

### What is new

- A board's head lists what waits on your decision, which orders wait for Publish and what is in progress — who works on it, where, since when and its last note — three rows each, with See all. The same lists sit in the sidebar's board row and, on a phone, as three folding lines.
- The terminal head shows a Waiting for Publish chip when an order waits: it lists the orders of every board and publishes one without opening the board.
- The app's menu and the menu bar or tray menu follow the screen's language.
- The desktop app can ask for sponsorship from Settings › Help and, at most every 14 days, when the app starts; nothing is locked and nothing shows until a sponsor page is set.

### What changed

- `hub_board_read` lists what waits on a decision, then what waits for Publish, then what is in progress, before what is held.

### What was fixed

- The setup wizard no longer says the hub is stopped when Quilt could not read the hub's token: it says the token could not be read, that the hub is running, and offers Read again. A window opened later keeps using the token of the connection that already works.
- The Security screen no longer goes blank when a hand-kept target list names its source in one sentence.
- On a phone, the sidebar's top row sits below the status bar.
- On a phone, a board's cards no longer overlap or lose their titles in a short column.
- On a phone, a terminal left through the drawer and opened again no longer jumps.

## 1.0.0-beta.22

### What is new

- Boards are led by a terminal you pick: the board's head shows which terminal leads and what it is doing, its terminal sits under the board (on a phone, a tall sheet from the lead's chip), and what you write on a card reaches the lead's inbox with a seen mark.
- A board list screen shows every board with its lead, what waits on you and its progress; Drive moved off the sidebar into it.
- A held card says what frees it: the cards it waits for by their titles, and the task's own words for what unblocks it.
- Publishing an order folds the cards it grew from into it and keeps the plan's estimate; a finished order shows the estimate, the actual days and the difference.
- Pins on a mock stay on the element they point at, open on a press, and can be edited, removed, closed and opened again.
- Switching a terminal's account is also in the terminal's ⋯ menu.

### What changed

- The Board tab draws only the lines that still hold a card; lines that were freed stay in the card's drawer and on the Map.
- Buttons, tabs and wizard steps are in the screen's language; only an agent's own setting names stay in English.
- The phone's push line says when Apple or Google refuses this phone's pushes, and a push waits at most a day for a phone that is off.
- The manual's board chapter is rewritten for boards you can write on, in six languages.

### What was fixed

- On a phone, the decision chip in the terminal head keeps its small size.
- A board recognises its home hub by the hub's alias or old name too, and reads every task's status from its order.
- A flow line without text is reported instead of showing as an empty entry.
- The help's table of contents has space between its rows.

## 1.0.0-beta.21

### What is new

- HighFive boards: a goal's research, decisions, mocks and orders as cards on one board. In the app you answer decisions, comment, move and end cards, pin notes on a mock's version, and see how cards block or relate on the Board and Map tabs. A decision waiting for you comes to the Inbox and the phone.
- Drive: pick a terminal to drive a board. Its agent adds evidence, cards and draft orders on its own, while the hub keeps for you what only you decide (answers, publishing an order, merging, closing). The Plan tab shows an estimate and a split of each order into tasks, accounts and worktrees, and Publish turns a draft order into a planned one.
- Accounts: each Claude or Codex account is the agent's own settings folder, signed in with the agent's own login. Switching a terminal's account checks that the agent really came back on the new account, carries the folders you trusted, and waits for you when the agent asks first. You may turn on handing work to another agent at a limit, and hand it back later.
- A node's Claude subscription token goes into the node once, from its card; it is not kept on the hub.
- Settings by what you want to do: one window of 14 pages with search, the hub to set, and what applies to this device only. Network, Devices and other hubs, Safety (approval rules in plain sentences, with a try-it box) and Help (the hub's documents) are new pages.
- Artifacts: one list across your hubs with previews, Share with three ways to open, Revoke of a public copy, uploads to another hub, and Recent artifacts in the menu bar.
- First run: the agent's sign-in happens in a terminal panel in the same window, and a hub check screen says what is wrong and retries by itself.
- Security: the Security screen reads an overview, vulnerabilities, patches and the registered repositories.
- Phones: a pairing link shows the hub's alias, and This device lets the phone rename itself and the hub.
- iPad and Android tablets: the console no longer breaks at tablet widths; on a touchscreen, buttons are larger and a press shows a tooltip or a board's lines.

### What changed

- Work never moves by itself to another account of the same agent: at a limit, a session or terminal waits on its account and the Inbox asks once whether to wait or hand it to another agent.
- Tokens the hub keeps (the operator token, a connected hub's token, node tokens) are in the system's secret store; the plain files beside them go to the trash after the next update confirms the store.
- Screen actions are gone: the `screen_*` tools, the Screen actions tab, Screen desktop in Add a piece and the screen pack's download. A saved flow with a screen step still shows but no longer runs, and gate rules with a `screen` field are still read but match nothing.
- The terminal's head keeps only usage, a decision badge, the account, the topic and its appliqué; the rest is in the ⋯ menu. The sidebar groups each machine's rows into Agents, Terminals and Apps.
- Words across the app, the manual and the site: hub, node, step, default agent, approval rules, Drive and Cover.

### What was fixed

- Switching a terminal's account no longer ends the agent on Claude's folder-trust question.
- The phone no longer jumps when you come back to a terminal.
- Security updates: the console's Vite, Tauri 2.13 (glib, proc-macro-error, chrono) and the SBOM runner's dependencies.

### After updating

- Sign in again to each Claude or Codex account that says sign in in its folder: accounts now live in the agent's own settings folder, and Quilt keeps no token of them.
- If a container, VM or remote node ran Claude with a token file, put its subscription token in on the node's card once: the token file is no longer read. (optional)

## 1.0.0-beta.20

### What is new

- When an account reaches its limit, is stopped or expires, its session moves to the next account of the same pool at once, without asking; one line in the Inbox says it moved. To move one by hand, `hubctl accounts switch` shows what would happen first and moves only after you confirm.
- A flow can run each time on a fresh copy of a template piece: the copies show under the template in the sidebar, and a copy still in use is not discarded.
- Screen actions have their way in: a lead asks through `screen_*`, the hub finds the target itself and judges it before anything is pressed, approvals carry a picture with the target boxed, and a finished screen task can be saved as a flow. They act on a screen once the screen helper ships; on your Mac that is a later release.
- Pieces report their container changes (start, stop, image swap) to the hub, kept for 90 days and shown on the piece's Containers side.

### What changed

- The hub's code has started moving out of one large package into smaller ones; nothing it does has changed.

### What was fixed

- A flow step that had already failed no longer asks its question twice when a late result comes back.

## 1.0.0-beta.19

### What is new

- A Mac with no hub yet opens on its own first-run window, the same four Setup stations, and a phone never connected opens on a first screen with three steps, a code field and a look around made-up data.
- The app stays in the menu bar when its window is closed: what waits for you, Approve and Deny, Attention and Send… without opening the window.
- When you are away, Claude Code in your terminals asks its permissions and questions through the Inbox and then HighFive; at the console it still asks in the terminal. The hooks go in only after you look at them and press Install.
- Hubs reach each other again after the network changes, or without Tailscale, without pairing again; a Reach wizard chooses how a hub is reached.
- An artifact can be shared outside the tailnet: a copy to S3, R2, MinIO or GitHub Pages with a link that expires, or a signed public link through a tunnel that opens only after you say yes. The list shows stills, never live pages.
- Each task of a work split shows its tier and model, and Usage shows each model's share.
- The first part of screen actions: the gate policy can name what is on a piece's screen, and the hub checks the target and decides before anything is pressed. The screen pack that drives a desktop comes later.

### What changed

- The Inbox tells what waits for you from what is only a notice, and every count (sidebar, tabs, Overview, phone badge, menu bar, hubctl inbox) is the hub's one number.
- One thing done is one notification on the phone, however many hubs it is paired with; with the app in front only the app tells.
- The app, the hub and its programs are smaller (the desktop app 22 to 10 MB, the pieces' programs 288 to 80 MB), and other systems' piece programs are fetched when needed.
- Artifact keys and passwords are kept in the system's credential store, not in plain files.
- Settings links in sentences go to the place they name, and the sidebar's foot button is Settings.

### What was fixed

- The sidebar no longer scrolls sideways with three accounts at their limit.
- An artifact host no longer sends its token back in a redirect or leaves it in the address bar.
- Dependencies with security fixes are updated; building from source needs Go 1.26.

### After updating

- To have the Inbox take the permission and question prompts of Claude Code in your terminals while you are away, look at the hooks and install them. (optional)
- If an artifact host shares outside the tailnet, its keys moved into the credential store: forget the old plain files when its share wizard asks. (optional)

## 1.0.0-beta.18

### What is new

- Agents can look up Quilt itself: the hub carries its own documents and indexes them, agents search and read them with hub_docs, and you with hubctl docs.
- After an update the Inbox has one notice saying what changed in each release since the one you ran, with what to do and a button to the place.
- A phone or a connected hub on an older release says so in one line, on the phone and in Settings › Connections.

### What changed

- Install and update shows a newer release's summary and what to do after updating, above its folded notes.
- Agents that attach after an update are told once which tools and commands changed.

### What was fixed

- The guide's list of hub-mcp tools now includes hub_docs.
