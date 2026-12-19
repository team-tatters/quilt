# Changelog

What is new, what changed and what was fixed in each release of Quilt, newest first.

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
