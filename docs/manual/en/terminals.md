---
title: Terminals
description: Terminals you open in the app that keep running after you close them. Icons and status marks, the key bar on the phone, and the terminal bridge that attaches a terminal's agent to the hub.
---

# Terminals

**Terminals** in the rail opens a terminal on the machine the hub runs on, inside the console. A keeper process (`quilt-term`) that runs apart from the hub holds this terminal, so the program in it keeps running when you close the tab, quit the app or restart the hub. Open it again and the screen from the meantime comes back. It disappears only when you reboot the machine. An agent started in a terminal attaches to the hub as a **terminal bridge** and exchanges work with other sessions.

## Opening one

1. Press `+` in the Terminals panel to open the new terminal panel.
2. Choose a **folder**. Choose it from the folder tree of the machine the hub runs on, or type `~/…` in the path line. Recent folders and this machine's folder nodes appear at the top as shortcuts.
3. In **what to run**, choose what to start: Shell, Claude Code, Codex or Antigravity. An agent that is not on that machine is disabled with `not found on <hub name>`. You can change the launch arguments on the line below (for example `claude --resume`).
4. If the agent (Claude Code or Codex) has two or more accounts, **account** appears below it. Each account shows who is signed in and its 5-hour and 7-day usage; the last row is the agent's own folder (`~/.claude`, `~/.codex`), with the same sign-in as outside Quilt. Choosing one changes the line to run to `hubctl account exec <account> -- claude`, so you see what will run first, and nothing runs until you press the button. The account you chose last, here or by switching a terminal's account, is chosen beforehand. An account that needs signing in or is turned off is disabled, with the reason.
5. Press `open terminal` and the terminal opens in a tab.

Even when you open it with a command line, it runs inside a login shell, so PATH is the same as in your usual terminal, and the shell remains when the agent ends. `new terminal` in the command palette (⌘K) opens the same panel, and `new shell in home` opens a shell in your home folder without asking.

The account applies to the agent started then. If you end it and type just `claude` again in that shell, it starts on its own folder. In a folder that account has not opened before, Claude Code may ask in the terminal whether you trust the folder.

![Opening a new terminal: choose a folder on the machine the hub runs on, and what to run in it (shell, Claude Code, Codex, Antigravity).](/captures/topic-new-checked.webp)

## It keeps running when you close it

Closing a tab detaches the screen. The terminal stays in the Terminals panel's list, and when you press it to reattach, the current screen and past output (5,000 lines by default) come back. Several screens (a Mac and a phone) can attach to one terminal together, and what you type on one shows on the other at once.

There are two ways to end a terminal. When the program in it ends (`exit` in the shell), it leaves the list by itself. Or press `close terminal` in the Name and icon panel that the row's `…` opens; this ends the program in it and closes it (it asks once).

## Icons and status marks

This is where you find what has become your turn when you have several terminals open. The tab and the panel row show the same thing. The **icon** before the name says what is running (the symbol of Claude Code, Codex or Antigravity, otherwise a terminal icon), and the **mark** after the name says what has happened.

| Mark | Name | Meaning |
|---|---|---|
| Spinning ring | working | Working now |
| Filled dot | needs you | Your turn. What was working has stopped and you have not looked since, or that terminal's bridge has something unread |
| Empty ring (accent colour) | new output | There was short output or a bell after you looked |
| Empty ring (dim colour) | ended | The program ended normally |
| Empty ring (error colour) | ended with an error | It ended with a non-zero code. The tooltip shows the code |

A tab that is needs you or new output turns the accent colour, and goes back to normal when you bring that tab to the front. What you have seen is remembered separately by each console.

**How much of the conversation is used.** For a terminal running Claude Code · Codex · Antigravity, how much of the conversation has been used shows as a number and a short bar before the mark (on the tab and the pane head); from 80% it is in the warning colour. On the panel row it is a small ring instead: the arc is how full the conversation is, green below 60%, the warning colour from 60% and the error colour from 80%, and the numbers are in its tooltip. The default agent's row shows its session, a node's row its fullest session, and a row with no reading has no ring. The tooltip says where and when it was read; if there is no reading, or it is more than 5 minutes old, a dash and the reason appear instead of 0%. Continuity below is proposed from this percentage.

**Changing the name and icon.** Right-click a tab or row, or press the row's `…`, to open the **Name and icon** panel. Write a name, choose an icon from the grid or put one character (an emoji works too) in Or type, and press `Save`. Use it to tell terminals apart when you have opened several in the same folder. Save with both empty to go back to what is chosen automatically. Changes are saved on the hub, so they are the same on other devices.

**Changing the icon pictures.** The icons in the grid are SVG files in the repository's `console/src/assets/terminal-icons/`. Overwrite a file with one of the same name, or add a new file, and rebuild the console to change them. There are three requirements: it must be SVG, it must have `viewBox="0 0 24 24"`, and the file name must be 2 to 32 characters of lowercase English letters, digits and hyphens. If you draw with `currentColor`, it follows the surrounding text colour. This is for people who build the app themselves; everyone else just chooses in Name and icon.

## How the terminal looks

Choose the font, font size (8 to 32), padding, cursor and theme in `Settings › Terminal › Terminal look`. The preview at the top is drawn the way an open terminal is, and stays in view as you scroll. While you point at a choice such as a font or a cursor shape, the preview shows it first; once chosen, open terminals take it too. The choices are kept on the hub, so Macs and phones attached to that hub see the same look.

- **Font.** Each row is a sample in that font. A font shows only if it is installed on the device; a missing one is named so and the default font is shown.
- **Size and padding.** Change the size with `−` and `+`; padding is None, Normal or Wide. For another size on one device only, choose `Font size on this device` (left empty, it follows the hub's).
- **Cursor.** The shape is Block, Bar or Underline, and blinking can be turned off. A program in the terminal may change the cursor.

### Themes

![Terminal look: the preview on top, how to choose a theme and the theme cards below.](/captures/guide/terminal-look.webp)

Themes are cards that show their colours. Six come built in (Quilt, Catppuccin Frappe · Mocha · Latte, TokyoNight, GitHub Light Default). Set `How to choose` to `By light and dark` to pick one theme for light and one for dark; terminals then follow Color scheme (`Settings › Appearance`), and on System they follow the device. `One theme` uses the same theme in both.

`Make faint text easier to read` draws the current theme's faint colours so they stand out from the background. The line says how many colours change.

### Your own themes

`New theme` opens an editor that starts from the colours of the theme in use; `Copy and edit` on a built-in card opens the same editor. Change the name, the six terminal colours (background, text, cursor, text under cursor, selection, selected text) and the sixteen ANSI colours, with a colour picker or as `#rrggbb`, and check them in the editor's preview. Colours that are hard to read are pointed out, and you can still save. Open terminals do not change until `Save and apply`, and closing with unsaved changes asks first.

A card of a theme you made has `Edit` and a `…` menu (rename, duplicate, delete). Deleting takes it off the list only, the file stays on the hub, and if the theme is in use you are told which one you go back to. If you have text in Ghostty theme format, paste it under `Paste a theme · type it in` and press `Add theme`. A font name that is not listed and padding in pixels are typed there too.

Copying, pasting and links are each device's own, so the last line of Terminal look leads there, and the last line of Terminal links leads back to Terminal look.

## The app's colours: App theme

In `Settings › Appearance`, under `App theme`, choose Default, Linen, Wine or Highlight. It changes the background, accent and line colours; light and dark follow `Color scheme` (System, Light, Dark). The choice is kept on this device only.

With `Match terminals to the app theme` on, this device's terminals use the pair of the app theme (one theme for light, one for dark). The same switch is in Terminal look. While it is on you cannot pick a theme separately; turn it off to pick again. The hub's themes and other devices do not change. Saving a new theme while it is on turns matching off.

## Changing the keyboard shortcuts

`Settings › Keyboard shortcuts` lists the console's commands by group. Find one by name or by key (for example `cmd+k`). The phone apps do not have this page. Changed keys are kept on this device only, and tooltips and help show the new ones. `Settings…` in the Mac app menu follows your key too.

![Keyboard shortcuts: each command by group, with where it is heard, its keys and Change.](/captures/guide/shortcuts.webp)

1. Press `Change` on a row (`Set` for a command with no key), then press the keys. They are saved at once. Esc stops; Backspace clears the key.
2. For commands over the tab numbers (1–9) or the arrows, one combination applies to all of them.
3. `Undo` or `Reset` puts one row back, `Reset all` (it asks once) puts all of them back.

A clash is settled where you are.

- **A key another command uses.** Choose `Move to this command` or `Stop`. If the two are heard in different places and do not clash, you are only told.
- **A key programs in the terminal use.** You are told that the shell or agent will no longer receive it, and `Stop` is selected first. `Set it anyway` keeps it.
- **A key the operating system takes first**, or **one that typing presses**, cannot be set. For the latter, hold Ctrl, Alt or ⌘ with it.
- **A key of the Mac app menu** cannot be moved.

The top of the page counts overlapping keys and keys covering terminal keys, and `Show only these` shows just those rows. To send a covered key to the terminal once, give `Send the next key to the terminal` a key, press it in the terminal, then press the key to send. It has no key at first.

**Three keys changed on Windows and Linux.**

- Inside a terminal, Ctrl+3 to Ctrl+8 go to the program in the terminal. Ctrl+1, 2 and 9, and Ctrl+1 to 9 outside a terminal, still bring a tab to the front.
- A separate terminal window closes with Ctrl+F4.
- Ctrl+Shift+W in a separate terminal window ends the terminal, as in the work window.

## Clicking paths and URLs

URLs and file and folder paths printed in the terminal are underlined and can be clicked. A URL opens in the browser or is copied; a file opens in its default program, is shown in Finder, or has its path copied; a folder opens in Finder or opens a new terminal in that folder. Hold ⌘ while clicking to do the default action at once without the panel. Choose the default actions in `This device › Terminal links`. An executable file is never opened, whatever you chose; it is only shown in Finder.

![A terminal the hub keeps. Click a path in the output to open the folder, open a new terminal there, or copy the path.](/captures/terminal-link-folder.webp)

**Putting files in as paths (desktop app).** Drag a file from Finder onto the terminal, or paste a copied file with Cmd+V, and its path is typed in. If the clipboard holds only an image such as a screenshot, it is saved as PNG and that path is typed in. Use this to show an agent a screen. Drop it on a terminal on another machine and the file is sent to that machine and the received path is typed in ([Sending files](files.md)).

**Copying.** On the Mac, Cmd+C copies the selected text; on Linux · Windows it is Ctrl+Shift+C. Ctrl+C always belongs to the terminal. The right-click menu has Copy, Copy as shown, Paste, Select All and Clear. What a program in the terminal copies by itself (OSC 52, for example text selected with the mouse in Claude Code's screen, or tmux · vim over ssh) also goes to the clipboard, if it is the terminal you just clicked or typed in. Turn on copying as soon as you select in `This device › Copy and paste` (off at first).

## Saved lines

Save lines you type often on the hub and you can use them on every screen attached to that hub. In the new terminal panel, choose one as what to start; in an attached terminal, press one in commands to put it in. For each line, decide whether to also press Enter, and change them in edit saved lines…. Up to 50 lines.

## On the phone

At phone width, a **key bar** appears below the terminal. It has a pencil (input field), a paperclip (attach a file), Esc, Tab, ⇧Tab, Ctrl and the arrows, and swiping sideways brings up `/ - | ~`. The button at the right end opens groups of saved lines, agent (the list of slash commands), shell, vim and F keys.

- The **pencil** opens an ordinary text input field above the bar. Write text that needs composing, such as Korean, or long text here, then press `insert` (only puts it in) or `send ↵` (puts it in and presses Enter).
- The **paperclip** uploads a photo or file to the hub's machine and puts its path in the input line. Up to 25 MB per file, deleted after a day.
- Long-press to select text, then press Copy. Copy rejoins lines that were broken at the screen width; if you need it exactly as shown, use Copy as shown.

![Writing in the terminal on a phone. Keys that are not on the phone keyboard are in the key bar below.](/captures/android-phone-terminal-write-412.webp)

Other devices (a phone, the console on another PC) need permission to use this machine's terminals. On the hub's machine, turn on machine terminals for that device in `<appliqué> settings › Incoming: connected here`. These terminals are shells outside any node, that is, the machine itself, so give this only to devices you trust. See [The phone and devices](phone.md) for details.

## Attaching a terminal's agent to the hub

You can attach Claude Code, Codex and Antigravity (`agy`) that you start as usual in a terminal to the hub. You set it up only once, with the `Connect agents` wizard ([Getting started](getting-started.md)) or a command in the terminal.

```bash
hubctl mcp install          # every one of Claude Code, Codex and Antigravity on this machine (claude, codex or antigravity for just one)
hubctl mcp remove           # undo
```

After that, when you start an agent in a terminal, that terminal attaches to the hub as a `term.<folder name>` session. This is the **terminal bridge**. What you send to a bridge waits in that session's mailbox until the agent in the terminal reads it. If the agent is idle and not looking at its mail, the hub types one line into the terminal to let it know (the mail nudge, below).

- **Receiving.** Messages sent from the app, and questions and tasks from other sessions, wait at the bridge. The agent reads them with `hub_inbox` and answers with `hub_reply`.
- **Asking.** When the agent calls `hub_send` with ask and wait, the answer comes back in the same call.
- **Loose names.** You can say something like "find hello.txt in the dev node of the Quilt app". The hub tells the agent its nodes, document collections and connected hubs, and a name works if it matches only one.
- **Waking at once (Claude Code only).** Start it with `claude --dangerously-load-development-channels server:quilt` and a turn starts as soon as something is sent. Otherwise it waits until the agent looks at its mailbox, or until the hub's mail nudge types into it.

### The Terminal bridges screen

The hub's screen has a **Terminal bridges** tab (the command palette opens it too); it shows the bridges of the hub you are looking at. On a phone it stays under `Terminals › Bridges`. On the left is a table with one row per bridge (folder, agent, which terminal, state here · away · left, unread count), and on the right, the record of what passed through the chosen bridge. Incoming lines in the record give their state as `waiting · not read`, `read 14:02` or `answered`.

- **Send a message** sends a message to that bridge.
- **Go to terminal** goes to that terminal if Quilt opened it.
- **Forget** removes a bridge that has left from the hub. A bridge that has left and has nothing unread disappears by itself after 7 days.

![The Terminal bridges screen: one row per agent started in a terminal (with its state and unread count), and the record of what passed through the chosen bridge. Folder paths are masked.](/captures/guide/terminals.webp)

An attached terminal follows the same rules as the hub's other sessions. Commands that are not reads (`hub_exec`) go through the approval rules and a person's consent.

## Continuity: Terminal continuity

Claude Code · Codex · Antigravity in a terminal you started can also carry on in a new conversation when the conversation is full. The hub proposes, and a person (or HighFive) chooses. This is separate from continuity for sessions the hub starts (70%) ([HighFive and Jobs](highfive.md)).

1. **Proposal.** When the conversation is at 80% or more and the terminal is idle (no output and no key input for 20 seconds), a "<name> is at N% and idle" row (pill `handoff`) stands in the Inbox's Needs you, and a notification goes out. It stands only once per conversation; if the percentage rises, only the number changes.
2. **Deciding.** `Hand off now` goes ahead, `Not now` does not ask again until that conversation reaches 90%, and `Later` only sets it aside. If there is no answer within 10 minutes and HighFive is on, HighFive decides.
3. **Moving over.** The hub types one step each time the terminal is idle: it asks for a handoff file to be written, and once the file exists it types the new conversation command (`/clear` for Claude Code · Antigravity, `/new` for Codex) and asks the agent to read that file and carry on. A strip under the pane head shows the three steps and `Stop`.
4. **When it stops.** If you type in the meantime it stops (`Resume`, `Cancel handoff`), and if the file does not appear within 3 minutes it stops without changing the conversation. It does one terminal at a time, and not while automatic turns are paused by a usage limit.

**Settings.** In `<appliqué> settings › Terminal continuity`, set `Propose at` (80% by default, can be turned off), `Wait for an answer` (10 minutes by default, after which HighFive decides if it is on), `While you type` (stops when someone types, cannot be turned off) and `New hub mail` (the mail nudge, below). **Signals** is where the percentage is read from: each agent in a terminal tells Quilt how full its conversation is, and that number is what sets off the proposal above. Look here when a full terminal never gets a proposal. Claude Code and Antigravity report it through the status line, so you `Install` it here. Before changing anything it shows the statusLine of the settings file before and after, the original status line's output still shows, and `Remove` brings the original command back as it was. Codex has nothing to install; the hub reads that terminal's record.

### Permissions and questions

When Claude Code in a terminal asks for a permission or asks you a question, and you are at a console (used within the last 5 minutes) or just typed in that terminal (within 2 minutes), it asks in the terminal as before. While HighFive is on for that terminal, being at a console does not count: the ask goes to the Inbox and HighFive answers it at once (`hubctl highfive on --wait 5m` gives you the time first), except while you type there: then it waits until your keys stop, and a key pressed while a question waits brings the question to the terminal at once. When nobody is there, it waits in the Inbox, and your answer from a console or a phone goes back to the agent. A permission has `Allow` and `Deny`; a question has its choices and a box for your own words, and several questions are answered in one item. With HighFive off, it waits until 10 minutes and the terminal asks again. Codex hands over permissions only; Antigravity hands over nothing. `Install` it per agent in `<appliqué> settings › Terminal continuity › Permissions & questions`. The settings file's hooks are shown before and after first, your own hooks stay, and `Remove` takes out only what Quilt put in. With the hub off, the hook does nothing and the terminal asks.

### The mail nudge

When a bridge's mailbox has unread mail and the terminal is idle (no output and no key input for 20 seconds), the hub types one line into that terminal and presses Enter: `[Quilt] New mail waits in your hub mailbox. Read it with hub_inbox and handle it (answer each with hub_reply).` The mail counts as handled only when the agent reads it with `hub_inbox`. If it is still unread, the hub announces it again 5 minutes later, and once more 20 minutes after that. It announces the same mail three times at most. While mail it has announced in a terminal is unread, new mail there is announced together with it, no sooner than 5 minutes after the last announcement. To an agent that opens a turn by itself when mail arrives, such as Claude Code started with waking at once, it types nothing at first, and types the same line if the mail is still unread after 2 minutes. While you are typing in that terminal it puts the announcement off, and makes it once you have typed nothing for 1 minute and the terminal is idle.

While the terminal waits for your answer to a permission or a question, it types nothing: a line over the terminal says the mail was not announced, and the hub announces it once you have answered and the terminal is idle. It also types nothing when the screen cannot be read or shows no input line at rest. For now it knows those of Claude Code, Codex and Antigravity, so other agents get no such line. It also types nothing when it cannot confirm that an agent is in front in the terminal: when you use the agent inside tmux, when another program is in front, or on Windows. It may also fail to recognize an agent started through `npx` or your own shell script. Such a terminal gets no line, and mail still unread after 20 minutes is announced in the Inbox.

If the agent has left the terminal and is not back after 3 minutes, the Inbox tells you the terminal's name and who sent the mail. Mail more than a day old is left out of this. The Inbox also tells you about mail still unread 20 minutes after the third announcement, and about mail the hub could not announce for 20 minutes, for example because a permission prompt stays open. If the agent was still working, the notice says so, and the hub announces the mail in the terminal when the turn ends. That notice closes when the agent reads the mail or the session is removed. If you turn off `New hub mail` in `<appliqué> settings › Terminal continuity`, nothing is typed into the terminal. Even then, the Inbox still tells you about mail for a terminal its agent has left.

## Switching accounts

When the agent in a terminal (Claude Code or Codex) has an account pool with two or more accounts, an account chip stands in the terminal's head. Press it to see the pool's accounts with their 5-hour and 7-day usage; the current account and one at its limit cannot be chosen. Choose one and it first shows what will change (the terminal, the account after, the conversation); it changes only when you press `Switch`. `Cancel` changes nothing.

- If the agent ran inside a shell, Quilt types `/exit`, starts the agent again on that account in the same terminal, and once the prompt is up types a sentence to carry on. A terminal that opened the agent directly, without a shell, goes on in a new terminal in the same folder.
- If you type while it switches, it stops there.
- Only a terminal where Claude Code or Codex runs in front and that is joined to the hub can be switched. A terminal with only a shell, or running another program, says why in one line.
- At a limit, Quilt does not switch to another account of the same agent by itself. The Inbox tells you, and offers to wait or to hand the work to another agent (see the several-accounts section of [Nodes](pieces.md)). Switches are recorded in Account switches on the settings' Continuity page.

## What does not work

- When you reboot the machine, the terminals and the programs in them are gone.
- Terminals in nodes (remote servers, containers) are not kept.
- The hub on Windows does not have this feature. It is in the Linux build, but there is no record of it having been run.
- The whole command line is visible in that machine's `ps`, so do not put secrets in it.


## Built-in HUD

`hub-mcp --statusline` includes a zero-dependency Go status line renderer. Claude Code and Antigravity status lines stay synchronized with the console `TerminalHead` through a single `terminal_context` round-trip carrying model, context fill, active account, 5h/7d quota, unread mail, pending approvals, HighFive, and handoff state.

- **Three modes**: `Built-in` (default — renders directly in Go while keeping any prior command for byte-for-byte restore on `Remove`), `Fallback` (runs your prior command with a 1.5s timeout and falls back to Built-in on failure or empty output), and `Wrap existing` (passes through your prior command's stdout).
- **Layout & toggles**: Configure `Two lines`, `Compact`, or `Auto` (<96 columns collapses to one line) and per-item toggles (cost and diff lines OFF by default) in `<appliqué> settings › Built-in HUD` or via `hubctl hud status|preview|set`. Non-blocking budgets (200ms hub, 80ms Git) and `~/.quilt/hud-cache.json` ensure the TUI never stalls offline.
- **MCP tool (`hub_hud_status`)**: Codex and other MCP clients can query the same built-in HUD renderer on demand via `hub_hud_status`.
