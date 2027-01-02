# Changelog

What is new, what changed and what was fixed in each release of Quilt, newest first.

The day beside a version is the day that release was published, in Korea time. The entries before 1.0.0-beta.18 were written on 2026-12-28, from the changes merged for each release; they say what each release held when it went out.

## 1.0.0-beta.36 — 2027-01-02

### What is new

- Terminal fonts: Settings › Terminal has one list of fonts with a search field, and each name is drawn in its own font. Press a font to choose it, or look at it in the preview first. The list starts with monospaced fonts; turn off `monospaced only` to see the rest. On a Mac and on Linux the app lists every installed font, and `Refresh` finds one you have just installed. In a browser, on a phone and in the Windows app, the list holds common terminal fonts found on that device. The field for typing a font name is gone. A font you chose before stays, and the list says when this computer does not have it.
- Undo in the Inbox: when Cover applied a document or board change, open it under Decided and press `Undo`. Quilt asks once more, then puts back what was there before. If the file has changed since, nothing is put back and you are told so.
- Inbox notifications are now two choices. `for you` covers an answer to what you asked, something shared with you and work that did not arrive. `between agents` covers work that agents hand on or answer, and it is off until you turn it on. The same two are on the phone.
- On a phone, you see which version of Quilt the connected hub runs, beside the hub's name on its first screen and in Settings. It does not show for a hub that you reach over a connection between hubs.
- On a Mac, Quilt notices terminals left from an ended login, such as after a forced logout. A line above the terminal and a notice in the Inbox tell you to go on in a new terminal. Nothing is closed for you.
- `hubctl routes link <node> <port name>` prints a link that opens a node's web port once, for hubs without the app.

### What changed

- A terminal inside the app can no longer change the hub instructions, the programs and folders used to run agents, or the model Codex judges with, not even when you type the command yourself. They bear on what Cover and the approvals decide. Change them in the console or on your phone.
- `hubctl undo` is refused in a terminal inside the app. Undo in the console, on a paired phone or in a terminal outside Quilt.
- Cover leaves an agent's question to you when the question or any of its choices speaks of deleting, a force push, a release or deploy, money, keys and logins, or Cover's own settings. It did this for questions on a terminal's screen before; now it does so for the ones agents send through their hooks too. It looks at words, so a harmless question can wait for you as well. A question longer than 3,000 characters is also left to you.
- Cover's judge follows only your guidance and the hub instructions in Settings. The guidance file strata-kit keeps in a working folder still goes to the agents there, but the judge no longer uses it. See what to do after updating.
- If you set a judge program of your own (`highfive.judge_exec`), it has to print its one JSON answer and nothing else. A decision other than `approve` or `deny`, an unknown key, or text around the answer counts as no decision, and the request waits for you.
- Cover is more careful with a command that writes after moving to a folder it cannot tell, such as `cd "$REPO" && cp a b`. The record marks the command as one Cover could not read, and Cover leaves it to you when the file could be a protected one. Ordinary commands of this kind get the mark too.
- A node set to `Run at once` waits for you on more commands that delete or overwrite: ones inside parentheses, in a `case` or a function, after a redirect, wrapped in `sudo` or `env`, or given to `watch` or `trap`. Some ordinary lines now wait as well, such as `trap 'rm -f "$tmp"' EXIT` and `bash < run.sh`.
- Another person's hub can no longer see the files of a terminal opened in your home folder or a folder above it, nor the file names there when it chooses a folder for a new terminal. Your own computers connected with full trust, and phones you allowed, still can. A connection made before Quilt asked whose computer it is counts as another person's here. See what to do after updating.
- The hub's activity record now keeps which files a connected hub read from a terminal, without their contents.
- A file waiting to go to another computer goes only over the connection you sent it on. If that connection is cut or made again, the file fails with the reason, and you send it again.
- A file whose name holds characters that do not show, or that turn the direction of the text, can no longer be sent or received. Rename it first.
- Web preview addresses that hold a token (`?token=`) no longer open. Since 1.0.0-beta.34 the app makes links that open once, within 2 minutes. An app of 1.0.0-beta.33 or earlier on another computer still makes the old addresses, so update it.
- Of the notices you have seen, the Inbox lists the newest 500. `Show all` below the list brings in the older ones. Notices you have not seen all stay in the list.
- When you add a node or an account, the name Quilt filled in is selected as you enter the field, so what you type replaces it. Press once more to put the cursor inside the name.
- The manual matches the app's present screens and what Cover really decides, in all six languages.
- The privacy policy now says more exactly what leaves your hub, what a notification contains, and what may remain after you delete the phone app. The app collects nothing new. The new text takes effect on January 4, 2027.
- Going back to an earlier release while terminals from before a forced logout are still open: that release does not list them, and their names and sharing are removed, though the terminals go on running.

### What was fixed

- Text you have just put in a field, from the emoji picker or by dictation for example, is no longer overwritten with the older text when the screen redraws at that moment.
- Board: what you are writing on a card no longer disappears when you send the card's first comment, go to another tab, close the card or open another field. It stays until you send it, press `Cancel`, or close the board or the app.
- On a Mac, a terminal opened after a forced logout now starts in your new login. Terminals opened before it stay, marked as left from an ended login.
- Security: Cover could approve, without a mark, a command that changed a protected file in a roundabout way: moving to a folder the line does not tell, finding files with `find` or `grep` and editing them, naming them by a pattern such as `~/.zsh*`, or passing the path through `read` or `printf -v`. These are now left to you or marked.
- Security: when Claude runs under the hub, Cover now knows which folder a command runs in, so `cp n config` run inside `.ssh` is no longer read as a file of the project. A yes counts only for the same call in the same folder.
- Security: what an agent or another device wrote now reaches Cover's judge set apart as material to read, not as instructions, and an answer from the judge that is not in the exact form approves nothing.
- Security: a file waiting for another computer could go to a different computer that had since been connected under the same name. It cannot now.
- Security: invisible characters, and ones that turn the direction of text, in a sender's name, a message or a path from another hub are shown as `�`, so they cannot hide what it says.
- One very long command could hold up the whole hub, for minutes at worst, while Cover read it. It no longer does.
- Settings › Network: `In the browser` opens a node's web port without a sign-in error. It is not shown on paired devices, where it could not work.
- The list of notices no longer comes in full at every refresh, only what changed.
- The hub no longer writes its state to disk every second when nothing has changed.
- On a node set to `Run at once`, `uniq` with its input or errors redirected no longer waits for you needlessly.

### After updating

- If Cover relied on rules written only in the strata-kit guidance file of a working folder (`quilt-charter`), copy them into the hub instructions in Settings or into your guidance for Cover: Cover's judge no longer reads that file, and that includes what it forbids. (optional)
- If you bookmarked a web preview address with `?token=` in it, delete the bookmark and open the port from the node's screen in Quilt; if you gave such an address to someone, replace the operator token too (`hubctl token rotate --leaked`), because the address holds it. (optional)
- Look at the two Inbox choices in Settings › Notifications on each device: `between agents` is off until you turn it on, and `for you` stays off where you had turned the Inbox notification off. (optional)
- If another computer of your own no longer shows you the files of a terminal in its home folder, the connection may be from before Quilt asked whose computer it is: disconnect it on that computer, then connect again and choose Mine. (optional)

## 1.0.0-beta.35 — 2027-01-02

### What is new

- Projects and milestones from the screen: the project list has New project, New milestone, Edit project and a status menu, and a milestone's screen has Edit milestone. A change of a project's status can be undone, and marking one completed tells you how much work is left. It is the same on a phone. On a hub that is not yours the buttons are not shown.
- Projects from inside a board: a line at the top of the board shows its projects, and you can add the board to one, take it out or make a new one there. The milestone filter and a card's milestone choice can make a new milestone too; made from a card, it takes the card in at once.
- A file beside its terminal: open it with Open beside or Open below, or drag it from the tree to the right or bottom edge of the terminal. Each tab holds one file pane. When there is not enough room, the file opens below or in a tab.
- Files to a terminal on another computer: drag them from Files, from a file's pane or from Finder, or paste them. Quilt asks once before anything is sent, shows how far it is, and lets you stop, copy the rest or give up. The path goes into the input line once everything has arrived. One file's path is put in by the other computer, which may ask its person first. Several files' paths are put in together only on a computer of your own connected with full trust; elsewhere several files are only copied. Folders cannot be sent, and the files have to be on this computer.
- Go to Declaration and Find Usages in the file viewer: hold ⌘ (Ctrl on Windows and Linux) and press a name, or use the right-click or long-press menu. It works for files on this computer and on a node, and the back arrow returns you to the line you were reading. When not everything could be searched, the list says so.
- Guidance for one terminal, drafted for you: under a terminal's own Cover guidance, say what you want in a line and press Draft guidance. The helper model works from that terminal's records and offers sentences with what each is based on. Only the sentences you tick go in, and nothing is saved until you save it.
- Keyboard shortcuts tell you about clashes: when you pick a key that a program in the terminal uses, the page says what you would lose and asks. A count at the top shows the shortcuts that clash or hide a terminal's key. A new command, Send the next key to the terminal, passes one key straight through; it has no key until you set one.
- A node says why its agent is not starting: while the hub's files are not in place on it, the node's screen shows one line with the reason.
- Release notes and change records are now written in Korean as well, and what to do after updating is shown in Korean where the app is in Korean.

### What changed

- What you take back is saved before you are told it is done. Refusing or answering a request, turning Cover off or changing it, ending a work scope, stopping a flow, disconnecting a device or a hub, revoking a link, narrowing what a device may do and changing approval rules now answer only after the change is on disk, so a hub that stops right after does not bring the old state back. An agent hears your yes or no after that too. On Windows, a power cut at that very moment may still undo a change to devices or settings.
- When such a change could not be saved, the screen says so: a refused request stays in the Inbox marked not saved, a disconnected device keeps the same mark in the list, and Cover's switch does not show a plain off. Press the same button again to save it.
- A pairing code is used up even when its use could not be saved. The device is not paired then, and you make a new code.
- A published flow asks you again when the address of a node it uses has changed since you approved it, including the model server of a step that asks a model. The flow is marked address changed and does not run until you approve it. Cover leaves this to you, also when the flow is published again under another name. For flows approved before this update, the address the hub first sees counts as the approved one.
- Agents start on a node only once the hub's files, the approval rules among them, are fully in place there, also on SSH nodes and virtual machines, and the hub keeps trying until they are. A command that starts an agent waits as well, and if the files do not arrive in time nothing is run and you are told why. A shell you open on a node yourself does not wait.
- Cover leaves more to you: commands that stop or restart the hub; writing to, moving or removing the settings folder of an agent, also when you keep it in another place; and questions and approvals in a run that was called by another person's flow or holds its results.
- Flows received from your own other computer before this update count as another person's until you receive them again, because nothing in them says whose they are.
- A flow placed from the offer of one of your own machines is now marked so in its file (`mine: true`). If you go back to 1.0.0-beta.34 or earlier, that hub passes over such a flow file and says why in the flow list; take the line out of the file and it is read again.
- Fewer phone notifications. Mail between agents that is put in a terminal's mailbox is no longer announced as a finished turn. Of what is written on one board in a row, the first notification comes at once and the ones within two minutes after it come as one. Approvals, decisions, questions and turns that did finish or fail come at once as before. A connected hub's board is folded too once that hub runs this release.
- A `$NAME` written in a remote node's work folder is now kept as written. Before, it became the value from the hub's environment, not the node's. `~/` still becomes the home.
- Settings says when the Codex hooks wait for your trust in Codex, and when they need installing again.
- Ctrl+C, Ctrl+D and Ctrl+Z can now be given to a command after you confirm. Keys of the macOS app menu, such as ⌘X and ⌘Z, cannot be moved to another command.
- On a phone, a mock opens at phone width, so its text can be read without zooming. The wider sizes can still be chosen.
- On a phone, the two buttons of a question share the width, Files covers the whole screen, and the menu of a file has icons.
- A node's view of changes says when submodules, or files that go through a git filter, may be missing from it.
- When Cover's past decisions are judged again, requests that were not recorded in full are counted apart. Notes and answers kept in the approval record have passwords and keys hidden.
- A flow's command line is refused where a value from an earlier step would be read as code, when you publish it, try it, and just before the step runs — so a flow published before this update can stop at such a step and say which place to rewrite. Lines now refused include a value in the program's or script's name (`{{input.repo}}/run.sh`, `python3 {{out.dir}}/x.py`), in text that `sh -c`, `eval`, `ssh`, `awk`, `sed`, `sqlite3`, `osascript -e`, `watch` or `tmux send-keys` reads as code, inside backticks, a here-document or `$(( ))`, and in a pipe into a shell. Give the value as an argument instead: `sh -c 'echo "$1"' sh {{out.text}}`. See what to do after updating.
- A value written inside quotes on a flow's command line now arrives as it is: `"{{out.text}}"` no longer puts single quotes around the value, so a later step that stripped them needs changing. One value can be 128 KB on this computer, 64 KB on a node or in a container and 31 KB on Windows; a larger one is not cut, and the step fails saying why.
- Korean wording: one thing has one word in more places, such as 내 차례, 보드, 작업, 여는 방식 and 연결 시험.

### What was fixed

- Security: an approval that waits, or is not used yet, is withdrawn when the node's address changes, so the command does not run on another computer.
- Security: when Codex had moved to another folder and then named a patch's file alone, Cover read the file as one in the project and approved it. It now reads the folder Codex is in, so a patch to `config` made in `.ssh` is left to you. A patch a shell command applies (`patch`, `git apply`, `git am`) is read as the files it changes, a link inside the project is followed to where it leads, and a `cd` that may or may not have moved is read from both folders. A new Codex hook tells the hub the folder of each patch; see what to do after updating.
- Security: the git commands the hub and the status line run in your folders and on nodes are hardened further.
- Security: more shapes of passwords and keys are hidden, also in what a terminal asks you, and a password written in a model server's address no longer shows in a flow's error.
- Security: a value from an earlier step written inside double quotes on a flow's command line (`echo "{{out.text}}"`) could be run as a command; it cannot now. Values reach the shell as variables and are never read as part of the line, on this computer, nodes, ssh and containers alike. What cannot be refused is in the manual: a program that reads its own argument as code (`make NAME={{out.text}}`, a script that uses `eval`), `docker run image {{out.text}}`, and an ssh node whose login shell is csh or tcsh, where the text after a line break in a value runs as a command.
- Security: a file sent by another computer whose name held certain quote characters could have part of its name read as a command in a PowerShell terminal; it cannot now. A remote node's user name and a model provider's key value could be read as commands by the node's shell; they cannot now. On Windows a value put into a flow's command step, and a pack's repository folder name, had the same fault and are fixed with them.
- The iPhone app and the Mac app open mocks from another computer on your Tailscale network, which were blank before; the Mac app opens its artifacts too. When a mock's address does not answer, you see why, with buttons to open it in the browser or try again.
- When the hub you reach through another one is turned off, the phone no longer piles up the same hub in its list or jumps between screens. The message says which of the two does not answer, and a button brings the one that does to the front. On an iPhone this needs the new release of the iPhone app too.
- In a file, Escape pressed right as the list of a name's declaration and usages opened did not close it; it does now. On a phone, a back right after a write box or a menu closed is no longer lost.
- A handoff that was cancelled no longer goes on being typed into the terminal, and the cancel answers once the typing has stopped.
- An order that could not be read no longer vanishes from its board without a word: open the board's line "N files could not be read" to see which file and why. After updating, this number may grow as hidden ones come to light.
- Reading the Inbox again no longer gets slower the more you have removed from it.
- The list of a job's events and its queue no longer changes under a screen or an agent that has just read it.
- A node that reconnects right away no longer stays marked as stopped, and its published ports work again.
- One node that does not answer no longer holds up other nodes or saving settings, and large files over a slow SSH connection are no longer cut off.
- When an agent ends in the middle of a turn, that turn is recorded as failed and the ones behind it wait, instead of being lost or handed to an agent that is gone. A Codex conversation is kept when its node's connection changes while it starts.
- A turn waiting for a node starts as soon as the hub's files are in place, not up to a minute later.
- A line you stopped is no longer typed into a node's shell afterwards.
- A flow step that runs out of time while waiting for your approval says that this is what it was waiting for.
- Documents: the table and the Proposals tab keep updating when the hub answers slowly, and indexing no longer holds up other reading.
- Terminal appearance: the field to type a font name is back beside the list of fonts.
- In a narrow split, the ⋯ and close buttons of a terminal no longer slip out of its header, and Tab past the end of a menu closes it.
- Files: moving a file to a tab keeps the tree beside it, and the drag hint and the message after a drop are no longer covered.
- Settings: changing the key that opens Settings changes it in the Mac app's menu too, and long theme names are no longer cut off on a phone.
- Leaving the template manager stops what it was reading or updating.
- Board: when the hub could not keep its record of an undo, it now tells you.
- Saving a document that git sees as unchanged no longer fails.

### After updating

- If you want Cover to go on deciding for flows you received from another computer of your own before this update, receive them again from that computer and publish them; until then Cover leaves their questions and approvals to you. (optional)
- If you use Cover with Codex terminals, install the Codex hooks again in Settings and then trust the new hook in Codex: until both are done, a Codex patch that names its files by a relative path waits for you even while Cover is on. (optional)
- If you use flows whose command steps take a value from an earlier step, open each one and run its test once: a place where the value could be read as a command is now refused, and the flow says which place to rewrite and how. (optional)

## 1.0.0-beta.34 — 2026-12-31

### What is new

- Cover decides requests in your Inbox, not only a terminal's approvals: what agents propose (document edits and board writes), installing, updating and removing skills and plugins, flows offered, published or run, work one terminal hands to another, and what your own other computers send. What it lets in from agents' proposals and skills can be undone.
- While Cover is on and set to approve something, a terminal that asked a question in writing, or stopped without asking, is put in your Inbox. Cover can also type the answer to a written question, as one line marked as not typed by you; this is off in this release unless you set highfive.type_replies to true in hub.json.
- While on and set to approve something, Cover presses the yes of a confirmation window that asks to run one command, in Claude Code and Codex. This is on by default; set highfive.press_windows to false in hub.json to turn it off. It never presses an Antigravity window, and it leaves to you a command that cannot be undone, one it cannot read, and a sensitive one.
- Cover and other people's computers: what of theirs waits in your Inbox still waits for you, unless you choose to have Cover take it in when you turn it on, with the check box in the console or with hubctl highfive on --others. In such a run, a command Cover cannot read is left to you. When you do not take them in, a question that another person's flow asks in a step is left to you too, also for a step that was handed over.
- Separate Cover instructions for each terminal: when Cover approves only what you wrote down, Set up HighFive lists the open terminals of this hub's computer, and each can have its own text in place of the common one.
- One page when you come back: what Cover approved, what it left and why, what it approved without being able to read it, and what it took in from other people's computers. You can tell it there to leave a kind of command or file change to you from now on, and you can open the page again from Settings > HighFive.
- Projects and milestones: a project is one file in your vault, and orders and cards name a milestone. A project list, a screen for each milestone, the left list grouped by project and a board filtered by milestone show what is left, what waits for your answer and what is late. Only you create a project, or mark a milestone done or dropped; agents propose it. There is no screen yet to create or edit a project.
- Files beside a terminal: a Files tab shows the terminal's folder as a tree and opens code, Markdown and pictures read-only. A file can move from the drawer to a tab of its own and back, keeping your place.
- Put a file into a terminal: drag it onto the terminal, or use the file's menu or the Put in terminal button. The path goes into the input line and Enter is not pressed. From Files, a file goes only into a terminal on the same computer as the file for now.
- Files on a phone or a tablet too: the tree and the viewer cover the screen, with Put in terminal in the file's menu.
- Appearance: four app themes, a color scheme choice, and a terminal appearance page with a live preview for font, size, padding and cursor. Terminal themes are cards that show their colors, with one theme or one for light and one for dark; you can make, edit, copy, rename and delete your own, make faint text easier to read, or have terminals follow the app theme.
- Board: when a task has done conditions, a card shows each one, and you can check or uncheck it. A View button chooses what cards show, and a question mark button explains the marks.
- Board: the hub can now record a follow-up question on a decision card, put a decision off, answer a group at once and take an answer back. There are no buttons for these yet.
- Nodes: a container that was already on a computer can be where agents and flows work, and a computer can be reached through AWS SSM with your signed-in AWS CLI profile. Every command on an SSM node waits for your approval.
- Nodes: a remote shell node (view-only with an SSH shell) can be set to Run at once. Commands on the hub's list of risky commands still wait; others, such as stopping a service or deleting one file, run without asking.
- A template manager in one window to find, add, edit and remove node templates, make one, check for a new version, use another list (it shows the address of each new or changed pack before you take it) and have the helper tidy names and descriptions.
- Settings > Keyboard shortcuts: find a command by name or key, press the new keys to set them, and go back to the defaults. Commands heard in a terminal cannot take Ctrl+C, Ctrl+D or Ctrl+Z, except Copy, which can take Ctrl+C. The page is not on phones or tablets.
Known limits in this release: Cover's pressing of confirmation windows has not yet been measured in real terminals of Claude Code and Codex, and typing answers to written questions is off. Cover cannot yet judge some commands that run indirectly, or work that has moved on to another computer, and may approve them: keep your instructions narrow, and read what the page shown before turning Cover on says. The file views cannot yet go up above the terminal's folder, you cannot yet open a secret file from your phone, and the new Files view beside a terminal is not there for a node's terminal; a node's files are in the Files tab of the node's own screen, as before. In a folder that uses git-lfs or git-crypt, the status line and a handoff summary can show a file as changed when it is not; the files are not altered. A node's view of changes leaves out submodules and files that go through a git filter set in the folder's own git settings, so when only those changed it says nothing changed; on a node with git older than 2.26, or older than 2.31 when the folder sets such a filter, the view is refused, with the reason.

### What changed

- Cover leaves more to you: deleting, force-pushing, releasing and deploying, money, keys and device pairing, and Cover's own settings; writing to protected files such as shell start-up files, agent instructions and tool connection settings; widening an agent's permissions; deleting with a wildcard; and overwriting that throws changes away. It tells you why, once on the phone too, and the question waits instead of being refused. A command Cover cannot read is still approved and marked as unread.
- While Cover is on and not taking in other people's computers, a terminal that text or work from another person's trusted hub has reached keeps receiving it as before, but Cover leaves commands it cannot read there to you. This stays until you turn Cover off yourself. It also applies to what your own computer sends if you gave it only some of the rights.
- Cover refuses what your instructions clearly forbid; what they do not cover is left to you.
- Cover leaves a Codex patch of a file named like a protected one in your home (.npmrc, .zshrc and the like) to you, also when the file is in a project.
- Cover pauses for a terminal only while you have typed there in the last two minutes; using the console no longer pauses it.
- Turning Cover on shows first what you are handing over, and it stays marked while on.
- Turning Cover on, approving, answering and making a pairing code are refused on macOS and Linux when they come from inside a Quilt terminal, also when you type them there yourself. Use the console or the phone.
- A change you make by hand to the approval settings in the hub's settings file is not applied by a reload asked from a terminal.
- A view-only computer with an SSH shell can be set to Run at once or As the approval rules say, like any remote computer. Before going back to an older version, set it back to Run after approval: an older hub refuses the settings.
- A task marked done with an empty done condition goes back to In progress, and the hub refuses to mark it done until each condition is checked.
- Mail left unanswered for seven days expires and the sender is told; this includes older mail, shortly after you update. An answer you have read moves to Removed.
- Flow steps that ask an agent a question, and the hub's verdicts and drafts, no longer read your global instructions (~/.claude/CLAUDE.md) or use tools. Write what a step needs in its prompt.
- Codex called as a helper takes only the model, the model provider and where the sign-in is kept from your Codex settings. A provider that signs in by running a command is not called, and the reason is noted.
- A judge program set with judge_exec receives the @ sign in its prompt field as a different, full-width character.
- A document proposal can no longer change a project file; use a project proposal.
- tailscale's read subcommands, docker --version and git --version count as commands that only read.
- Board: cards show less by default (evidence, comments and a few more are in the opened card, and View brings them back), and folded order cards show up to two moving tasks. An open board reloads by itself when it changes.
- Board on a phone opens on Your turn, with the tabs at the top. The column buttons are one row you can swipe, empty columns write their names across instead of one letter under another, and the marks open in a sheet from the bottom.
- Shortcuts on Windows and Linux: Ctrl+3 to Ctrl+8 go to the terminal when you are in one; a popped-out terminal window closes with Ctrl+F4, and Ctrl+Shift+W there ends the terminal after asking.
- In a narrow pane, Files moves from the terminal's header into its ⋯ menu. That menu, and the same menu on tabs, the sidebar and flows, works from the keyboard: opening it puts the focus on the first item and the arrow keys move through it.
- Korean screens use Korean words in many places where English was left, and a repository folder is now called 저장소, not 프로젝트. Korean wording is also unified, so one thing has one word.
- Settings show each node kind in one line, with what to do in your language, and only the node templates in use; making and changing templates moved into the template manager.
- In a node's Files tab, a link written as a full path is no longer followed, even when it leads inside the folder, and a file marked read-only is not saved.

### What was fixed

- Security: a link that opens a node's web page carries a one-time code instead of your token.
- Security: agents the hub starts no longer receive API keys from the hub's environment.
- Security: the calls the helper and the verdicts make to Claude or Codex are hardened, and run in their own empty folder.
- Security: Cover reads a command in the folder it runs in, and leaves more writes to protected settings to you.
- Security: reading a node's files and their changes is hardened, and stays inside the node's folder.
- Security: the git commands the hub and the status line run in your folders are hardened.
- Security: more shapes of passwords and keys are hidden, and hashes and paths are no longer hidden by mistake.
- Inbox: a handoff that could not be delivered no longer stays open, the sending terminal is told why, and a failure on another computer is reported back at once.
- Hub link (experimental, off by default): work can be handed again to another terminal of the same computer, and a late reply to an earlier try no longer wakes an agent.
- Board: a decision can be answered in an order that has an empty list of decisions, and a long question to the board's terminal is no longer cut off.
- The iPhone app no longer closes when you press a notification it made itself.
- A phone or another computer no longer shows the button that opens a node's web page when it cannot use it.
- A hub started from a terminal no longer reports that no agent is installed after waiting for its shell.
- A helper or judge call that runs out of time now ends what it started, so the hub no longer keeps waiting for it.
- On a phone, the Cover table in Settings no longer runs off the screen with a long session name.

### After updating

- If this hub used only an API key, sign in once on its computer with claude auth login or codex login: agents the hub starts no longer get the key, so they do not answer until you do.
- If the hub's agents reached a company gateway through ANTHROPIC_BASE_URL, they now call Anthropic directly: for a gateway with its own key, add its address and key_file under providers in hub.json and name it as the provider of claude.main (claude.provider) or of a node; a gateway used with your Claude sign-in cannot be set in hub.json, and the documents session and the helper model do not use a provider.
- While Cover is on it now also presses the yes of some confirmation windows about a command; to keep those for yourself, set highfive.press_windows to false in hub.json. (optional)
- If your hubs are connected, update them at about the same time: mail unanswered for seven days now expires, and a hub on an older release does not receive a result that arrives after that. (optional)

## 1.0.0-beta.33 — 2026-12-29

### What is new

- Hub link (experimental, off by default): a terminal can hand a task to a terminal on another of your computers. The one that gave it sees when it is received, started and done, and can add to it, stop it, send it back or close it. Agents do this with a new task tool, and a hub with the link on has a Tasks tab that lists the open tasks. While it is off, terminals cannot hand each other tasks, on one computer or between two. It is still being tried out: how it behaves with real agents on two computers has not been measured yet, so how to turn it on is left for a later release.
- Sent mail: when a handoff or a question you sent is not being read, or the receiving terminal has no agent in it, the sending terminal's agent is told, and told again once it is read. On another hub this needs both hubs on this release.
- Connected hubs: an agent looking up the terminals of another hub now also sees whether each is there, how much mail it has not read, when it last used a hub tool, and how busy that computer is. This is shared only with hubs you allow to read sessions.
- Terminals open since before 3 December 2026: when mail cannot reach such a terminal, the Inbox now says why and what to do.

### What changed

- Removing a node now cuts that computer off at once. For a computer that connects from its side, its link, open terminals, agent sessions and tokens end, unused connection codes are cancelled, and adding it again needs a new connection code. For a computer the hub reaches over SSH, its agents' tokens end and the agent screens you opened there close; another terminal you opened there may stay open. On a Windows hub, an agent screen opened over SSH stays until you close it, but its token is refused.
- Renaming a node also ends its connection under the old name at once. A computer that connects from its side then needs a new install line run there; one reached over SSH does not.
- Inbox: "remove all past" takes out what you have read and every notice, including ones you have not seen, after showing how many; what waits for your answer stays, and removed items can be brought back.
- The Codex of a terminal no longer asks before using the task tool, once its Quilt connection is installed again.
- Tablet app: in a split tab there is one key bar under all the panes, for the pane in front, so panes no longer change size when you switch. Korean in the terminal is drawn larger with the D2Coding font.
- Cover: a terminal command that plainly deletes by force, force-pushes or otherwise cannot be undone is no longer approved for you, whatever you handed over. Cover leaves it waiting for you, and its record says why. A command whose shape hides what it runs, such as one handed to another shell as a string, is still approved as before; that is being worked on.
- Waiting approvals: an agent could use its own token to read a message from another hub that was still waiting for your approval, including one attached to a file; that text is now hidden from it. When you ask one agent to review such a message, only that agent and you can read the question and the answer, and if you edit the message before letting it in, agents do not see the original. Your screens are unchanged. Records of reviews you asked for before updating to this release can still be read by other agents.

### What was fixed

- On an Android phone, Korean typed straight into a terminal now appears as you type it, so a mark, a space, Enter or a key of the key bar no longer gets ahead of the last syllable.
- Inbox: unseen notices can be cleared, clearing more than 500 items at once works, items you removed no longer come back once you have removed more than 2000, and a request the hub can no longer answer can be removed.
- Inbox in Korean: Removed, remove and bring back are now translated.
- The Inbox summary an agent reads no longer fills with handoffs that are already finished, and the number of rows it asks for is kept. An agent whose question was refused, could not be delivered or was closed without an answer is now told so instead of waiting.
- Short English words on a screen, such as “in” at the head of an Inbox item, no longer show a translation written for another screen.
- Deleting a Korean, Vietnamese or other multi-byte letter no longer leaves a broken character in programs that do not edit their own input line, such as `cat`, `dash` or a script's `read`. This applies to terminals opened after you update.
- Board, Your turn: a line whose answer was refused stays in view, and the focus stays on the line you just answered.
- Board, Your turn: the confirmation for handing work to Cover scrolls into view and takes the focus.
- Board in Korean: the particle after an answer that ends in a bracket or a backtick is now right.
- Tablet app: the language choice under the left panel is no longer drawn as an oversized box.
- When a new version of Quilt does not match the terminal process that is still running, the guidance now says to restart the computer. It used to say to close the terminals and wait an hour, which did not help while the hub was running.

### After updating

- If you try the hub link, update Quilt on both computers first: it works only between hubs on this release. (optional)
- If you use Codex in a terminal, connect it again: Connect agents under Settings > Roles and instructions, or hubctl mcp install codex on the hub's machine. Until then Quilt may show its connection as another hub's or older, and Codex asks before it starts a task it was handed. (optional)
- If terminals have stayed open since before 3 December 2026, close all of them and open them again, or mail reminders and tasks do not reach them; closing a terminal ends its session. (optional)
- Update your other hubs too: you only hear that your mail is unread, and see how a terminal on another hub is doing, when both hubs are on this release. (optional)

## 1.0.0-beta.32 — 2026-12-29

### What is new

- Board, Your turn: what waits for you stands one line each under its goal — the goal, what to answer with the recommended answer, and the work that waits for your answer. Each goal shows its first three lines and folds the rest; requests without a card, work in progress and the board's goal are folded lines below.
- Board, answering in place: pressing a line opens it where it is, one at a time. It shows the problem the decision solves, the answers with what each brings and costs, why one is recommended and what each answer starts; you answer with a choice or in your own words. An order that waits to start offers Start now and Hand to Cover, and your own task has an I have done it button.
- Inbox: a notice when a terminal's agent does not read its hub mail — the agent has been gone from the terminal for more than 3 minutes, it was reminded three times and 20 more minutes passed, or the reminder could not be typed for 20 minutes. The notice closes when the mail is read.
- Change records: every release since the first one now has a record with the day it went out.

### What changed

- Unread terminal mail is announced until it is read, up to three times for a mail: at first, 5 minutes later, and 20 minutes after that. A Claude Code that opens a turn by itself when mail arrives gets the same typed line when it has not read the mail within 2 minutes.
- While you are typing in that terminal, the reminder waits until you have typed nothing for 60 seconds and the terminal rests.
- A handoff, a message to several terminals or a work split can say which board its card is on. When several boards the terminal leads have the same card and none is named, it is refused with the names of those boards.
- A terminal on another computer that only has the same name as a board's lead is no longer asked for cards.
- Handing work to a terminal on another hub with a card of this hub's board: the line that goes with it asks to put what is done in the answer, because only the board's own hub can write it.
- Settings: fields that hold several lines (an agent's guidance, launch arguments, hub guidance, the criteria for Cover, terminal theme text) sit under their name at full width, and effort is a row of choice buttons like the other choices.
- Settings: the lines that open another screen (nodes, artifacts, documents, security) are one line each under the hub's name with an open icon; the description is in the tooltip and shows on keyboard focus.
- Settings: the text is shorter. The conditions Cover keeps, the text the judging model receives and the signals for continuing a conversation fold their detail away, and names that stayed in English on a screen in another language are now in that language (model, effort and permission mode stay in English).
- Board: the rows of numbers and the progress bar at the top of the first screen are gone; the tab's number counts what waits for you.

### What was fixed

- Handing work over with a card: for a terminal that leads several boards, the card was looked for on the first board only, so a card of another board was reported as not on the board, or a card of the first board with the same number was taken. It is now looked for on every open board the terminal leads.
- Settings: in a short window the first line of the left list was squeezed and its text ran out of its background; the list now keeps its lines and scrolls.
- Settings: a section opened from another screen stayed out of view when the hub answered late; the screen now follows the section until it is in view, and stops when you scroll or type.
- Settings: after leaving through one of the lines to another screen with the mouse or a finger, coming back no longer leaves the focus ring on that line.

### After updating

- Update your other hubs too: a hub on an earlier release announces a terminal's unread mail only once and looks for a card on one board only. (optional)

## 1.0.0-beta.31 — 2026-12-28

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

## 1.0.0-beta.30 — 2026-12-27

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

## 1.0.0-beta.29 — 2026-12-23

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

## 1.0.0-beta.28 — 2026-12-22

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

## 1.0.0-beta.27 — 2026-12-22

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

## 1.0.0-beta.26 — 2026-12-22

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

## 1.0.0-beta.25 — 2026-12-21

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

## 1.0.0-beta.24 — 2026-12-21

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

## 1.0.0-beta.23 — 2026-12-20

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

## 1.0.0-beta.22 — 2026-12-20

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

## 1.0.0-beta.21 — 2026-12-19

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

## 1.0.0-beta.20 — 2026-12-17

### What is new

- When an account reaches its limit, is stopped or expires, its session moves to the next account of the same pool at once, without asking; one line in the Inbox says it moved. To move one by hand, `hubctl accounts switch` shows what would happen first and moves only after you confirm.
- A flow can run each time on a fresh copy of a template piece: the copies show under the template in the sidebar, and a copy still in use is not discarded.
- Screen actions have their way in: a lead asks through `screen_*`, the hub finds the target itself and judges it before anything is pressed, approvals carry a picture with the target boxed, and a finished screen task can be saved as a flow. They act on a screen once the screen helper ships; on your Mac that is a later release.
- Pieces report their container changes (start, stop, image swap) to the hub, kept for 90 days and shown on the piece's Containers side.

### What changed

- The hub's code has started moving out of one large package into smaller ones; nothing it does has changed.

### What was fixed

- A flow step that had already failed no longer asks its question twice when a late result comes back.

## 1.0.0-beta.19 — 2026-12-16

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

## 1.0.0-beta.18 — 2026-12-15

### What is new

- Agents can look up Quilt itself: the hub carries its own documents and indexes them, agents search and read them with hub_docs, and you with hubctl docs.
- After an update the Inbox has one notice saying what changed in each release since the one you ran, with what to do and a button to the place.
- A phone or a connected hub on an older release says so in one line, on the phone and in Settings › Connections.

### What changed

- Install and update shows a newer release's summary and what to do after updating, above its folded notes.
- Agents that attach after an update are told once which tools and commands changed.

### What was fixed

- The guide's list of hub-mcp tools now includes hub_docs.

## 1.0.0-beta.17 — 2026-12-15

### What is new

- After pairing a phone or device or linking an appliqué, set what it may do in the same window.

## 1.0.0-beta.16 — 2026-12-15

### What was fixed

- The Connect agents wizard can now be finished with Done when your agents are already connected, instead of getting stuck.

## 1.0.0-beta.15 — 2026-12-15

### What is new

- Command or Ctrl with a number switches tabs, and with 0 goes to this machine's home.
- Each session row in the sidebar has a ring showing how full its conversation context is.
- Settings can find the agent accounts signed in on this Mac and add them.

### What changed

- Sessions in a local piece use an account from the pool, and at a limit or expiry the next one is proposed and the same conversation continues.
- The amount in Korean won per dollar was removed from General settings.

### What was fixed

- Fixed settings fields stacking on top of each other and the second account being cut off at the bottom of the sidebar.

## 1.0.0-beta.14 — 2026-12-15

### What is new

- A key bar on the phone for a piece's Terminal tab.
- The hub keeps its records in a built-in database, with search through hub history and a Storage setting to clear caches.
- Guidance for agents on using the artifact piece.
- The website and manual add the beta test notice, the Mac download, account continuity and strata-kit.

### What changed

- Send offers fewer, clearer targets.
- Settings are organized by task into ten pages.
- The console is clearer about which machine you are looking at, with one name and one waiting count, and approvals show why, where and who asked.

### What was fixed

- A mail notice is now typed only for the agent attached to that terminal.
- Window buttons on the Mac no longer cover a setup station in the settings window.
- Fixed many overflow, height and touch target problems, and decision buttons are turned off while the hub is not answering.
- The website now answers at /sitemap.xml.

## 1.0.0-beta.12 — 2026-12-14

### What is new

- Sub-flows: a flow step can run another flow, with its own screens, Inbox grouping and hubctl support.
- Flows can run steps in temporary copies of a piece, which are cleaned up afterwards, with limits and waiting.
- The Flows screen has an introduction with an example flow to start from.
- A status line for agents in terminals (HUD) with three modes, set in Settings and also shown at the head of the terminal.
- Artifact host pieces: publish pages, Markdown, images and PDFs that agents make, view them in the app, archive and restore them, and export them to S3, MinIO, Cloudflare R2 or GitHub Pages.
- Several accounts for each agent: account pools and priority, and pausing per account.
- Accounts for agents inside pieces, one path for each agent.
- Reply to, or hand to a terminal, a message for a person that you saw through another hub.

### What changed

- Flows screens have clearer colors, lists, toolbar and inspector, a canvas that shows its logic, a line editor, undo and keyboard shortcuts.
- Claude subscription sessions no longer pick up paid API keys from your environment.

### What was fixed

- Fixed Korean typing on the iPhone splitting into separate letters in the word after Backspace.
- The hint for selecting terminal text on the phone now says correctly what can be selected on full-screen programs.
- Virtual machine and microVM clocks are set to this Mac's time when they wake, so certificates are no longer refused.
- The hub checks that a microVM piece can reach its model server before a session starts.

## 1.0.0-beta.11 — 2026-12-11

### What is new

- Add a job to an existing piece or take it away, and make a job from the skills on this Mac.

### What was fixed

- Fixed the settings screen overflowing.

## 1.0.0-beta.10 — 2026-12-11

### What is new

- Device and piece tokens now have a lifetime: they are replaced after 30 days and expire after 90 days unused, and screens say why something was cut off.
- The hub can change its key without dropping connections, and the hub can check a signature on piece programs (signing itself is not on yet in this release).
- Model server pieces have their own screen, with Load, Unload and Start server behind your approval, and lead sessions can use them as a provider.
- Job templates: add a job to a new local piece from a list, including 22 Claude job templates whose packs are downloaded when you pick them.
- A manual chapter on local models in six languages.

### What changed

- The console keeps its token in the system's secret store.

## 1.0.0-beta.9 — 2026-12-10

### What is new

- Local models: add a model server as a piece, link it to pieces and flows, and use an ask step in a flow.
- An Ask the model tab, and an app menu to set up and call that app.
- A developer mode that records key input, to diagnose Korean typing on the iPhone.

### What was fixed

- Fixed Korean text shifting on the iPhone when you delete and type again.
- On the phone, fixed the hidden Edit instructions field, the repeated documents rows in the drawer, adding a knowledge piece without a confirmation or with a clashing name, the piece count in Setup and the place of Later.

## 1.0.0-beta.8 — 2026-12-09

### What is new

- Share a document collection, read only, with another appliqué on the same Mac.
- The desktop app has its own settings window, which follows the theme you chose, with text size for the screen and for this device's terminals.
- The Quilt website, guide and manual in six languages, prepared and not yet open to the public.

### What changed

- Adding devices and appliqués now happens in one place, the fourth station of Setup.
- Usage is now a page of Settings, the bottom numbers are exact, and the app row in the sidebar is a small menu.
- The tab strip scrolls with the mouse wheel without a scroll bar and fades where tabs are hidden.

### What was fixed

- The last Korean letter no longer returns to the empty input box after you send on the phone.

## 1.0.0-beta.7 — 2026-12-08

### What is new

- Send files between your appliqués: Send file, receive them in the Inbox, drop them on a terminal or attach them to a message.
- Agents you started in a terminal can be carried on: when the conversation is nearly full, the Inbox proposes a handoff and the work continues in a new conversation.
- Split a piece of work among terminals and hubs: the hub proposes a split, you decide in a dialog on the desktop or phone, and results from other hubs come back.
- Send a flow you approved to a linked hub; the receiver reviews it in the Inbox and takes it only as a draft, by handing it to a terminal or filling it in.
- Manage skills and plugins on each machine: see the list, plan changes, apply them and undo them, and refresh marketplaces.
- Answer a HighFive question in your own words.
- Send a message to the person at another hub, not only to a session.
- Idle terminals are told in one line when new hub mail arrives.
- SGLang can be a source for the helper model.

### What changed

- Typing into a lead agent's conversation is locked by default, with a Type to lead switch.
- A file attached to a message for someone else's session needs one confirmation from the receiving side.
- Messages for a closed terminal go to that person's Inbox, the sender is told at once, and the Inbox shows how far a message got.
- Closed terminals of another person's hub are listed by name and marked closed; on your own devices with full trust, work goes straight into them.

### What was fixed

- When another hub refuses or cannot be reached, the sender now sees it.
- HighFive in the phone's top bar is now a round mark, so it no longer overlaps the tabs.

## 1.0.0-beta.6 — 2026-12-07

### What changed

- The Mac app now runs the hub that is inside Quilt.app and registers it with macOS, so login items and permission windows show Quilt.
- Install and update shows the state of the Mac permissions and opens the matching System Settings page.

### What was fixed

- A Mac notification no longer opens Script Editor.
- Copying from Claude Code's screen now reaches the clipboard, and only right after you have touched the terminal.

## 1.0.0-beta.5 — 2026-12-07

### What is new

- An Android phone app with push notifications, installed from an APK; this release's public files do not include it.
- Drag to arrange panes, tabs and the sidebar; the order is kept by the hub and the layout comes back.
- Lend one terminal for a time you set and take it back whenever you like.
- Settings › Helper model picks a model for small helper tasks: an account, LM Studio or Ollama.
- Explain buttons say what something does, why, what it touches, how to undo it and what is not known.
- New flow and Set up HighFive wizards make a draft from your own words; HighFive can also draft from your past records.
- Task scopes limit what HighFive answers for, for a set number of hours.
- Setup is one flow of four stations on This device, including connecting Claude Desktop.
- The console's connection now uses a hybrid key exchange prepared for quantum computers, and device lists show it.
- A first draft of the Quilt website in six languages, prepared and not yet open to the public.

### What changed

- First-time setup looks at your sign-in to pick the lead agent and asks before it sets anything up.
- On a new hub, the Claude and Codex lead agents also go through the gate.
- The phone's top bar is one tab button with a sheet of open tabs, and keeps a place for the open terminal.
- Copy in the terminal joins lines that were wrapped, while Copy as shown keeps them as they are.
- The phone remembers a hub by its name, and a typed address may start with tcp:.

### What was fixed

- Fixed the phone's Activity screen showing the list and the open item on top of each other.
- Fixed the phone app not reading whether notifications are allowed, and the place where phone messages pop up.
- hubctl has connect log, no longer treats --help as an argument, and a refusal because receiving is off now says where to turn it on.
- The session list of a connected hub now follows changes.
- Fixed the new terminal panel being cut off on Android, and a long press to delete on the iPhone.
- Also polished: the first screen of an unpaired phone, hub names on phone push messages, the Safety name, the order of Terminals, the close button on phone tabs and the header of a narrow terminal.

## 1.0.0-beta.4 — 2026-12-03

### What is new

- The app recognizes an agent running inside a terminal, shows its logo and offers to connect it.
- Permissions for connected hubs are now separate read and write items, listed on the connection card and in approval requests.
- Held requests from other hubs can be given to a session you choose, edited before you accept them, reviewed by a local agent first, or refused with a reason.
- Terminals can have a topic and a project, and you choose whether they appear in the Inbox.
- Choose the model and reasoning level of lead agents in Settings.
- A Connect agents wizard finds your agents, shows the changes before writing them, then checks them and can undo them.
- Split a terminal tab into up to four panes, with clipboard shortcuts and a right-click menu.

### What changed

- Allow for this session is available on approvals, and answers show their gist and results such as tests, files and links.

### What was fixed

- Work sent from another hub to a terminal is no longer refused.
- Security: a connected hub that was only allowed to see could act as the operator of yours. It no longer can.

## 1.0.0-beta.3 — 2026-12-03

### What is new

- The hub now remembers what you have read in the Inbox, so the Mac app and the phone agree.
- Remove one, selected or all read Inbox items, and bring removed ones back.
- Delete an appliqué from the app.
- The app finds a hub again after its address changes.

### What changed

- The console has a new look: a tidy workbench on the desktop, and one thing at a time for notifications and on the phone.
- The Inbox is split into what needs you and what to read, with keyboard shortcuts and the result shown on the row after you decide.
- The home screen lets you decide waiting items directly and shows what agents are doing now and recent work.
- Handed-out work shows as one timeline each on the Activity screen.

### What was fixed

- The first press on an approval opened from a notification now takes effect.

## 1.0.0-beta.2 — 2026-12-03

### What is new

- Mac keys in the terminal: Ctrl+C with the Korean keyboard, Command with period, Delete and the left arrow, and Option with the left arrow and Delete.

### What changed

- The hub is now updated together with the app: when the app reopens it updates the hub by itself, and if that fails it rolls back and says why.

## 1.0.0-beta.1 — 2026-12-02

### What is new

- Groundwork for Quilt on Linux: the code and build for the same app as on the Mac (AppImage and .deb, with hub management). This release has no Linux files; its files are the Mac app.

### What changed

- Releases are now numbered like 1.0.0-beta.1.

### What was fixed

- A second hub starting up no longer removes the socket of a hub that is already running.
- A hub installed from the app now uses your login shell's PATH, so agents find tools installed with managers such as asdf or nvm.
- The Lead agents box on Overview shows lead agents only.
- Removing a piece no longer leaves it behind on the hub.
- Typing Korean on the iPhone no longer repeats the previous word, shifts text on an agent's screen or makes final consonants flicker.
- A terminal row in the sidebar shows its icon on other screens only while it is open.
- An update no longer overwrites the saved copy of the settings version.

## 0.261129.1239 — 2026-11-29

### What is new

- The first public release of Quilt, a tool that runs several AI agent sessions from one hub on each device and lets devices work with each other.
- A Mac app and console with one-button hub setup; Windows and Linux machines can run a hub too. This release's public files are the Mac app.
- The app can check for a newer release, then download it and restart when you press the button.
- Lead agents: Claude, Codex and Antigravity sessions started by the hub on their first message, which hand work to each other through the hub.
- Pieces, the places where agents work apart from each other: a local folder, a container, a virtual machine or microVM, another machine, or a folder of documents.
- Read-only pieces for servers that only send their state, with patches needed, snapshots and audit; adding SSH opens a shell and commands there.
- An Inbox where everything that needs a person arrives: approvals, questions, knowledge proposals, work sent by other hubs and notices.
- A gate policy that blocks or asks you about what an agent is about to do.
- HighFive, which you can turn on while you are away to answer approvals and questions within the scope and time you set.
- Flows (Beta): draw a graph of agents, people, code and requests, run it, start it from a job or export it.
- Documents: upload files or point at a folder, then search, read, ask questions and review what sessions propose to change.
- Terminals inside the app that keep running when it is closed, with split panes, themes, saved lines and clickable paths and links.
- Agents you start in your own terminal can attach to the hub, and hubctl does the same work from the command line.
- An iPhone app, given out through TestFlight, that pairs by QR code, shows push notifications and works with the terminals of the paired machine.
- Connect your devices with a code, or find another hub on the network and link the two once its owner allows it.
- A Usage screen with subscription limits and token counts by session and by day.
- An optional way to send a repository's software bill of materials.
