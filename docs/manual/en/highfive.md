---
title: HighFive and Jobs
description: HighFive, which answers approvals and questions for you while you are away; HighFive boards, which show a goal as cards; Jobs, which run work on a set schedule; and sessions' renewal and limit pauses.
---

# HighFive and Jobs

**HighFive** answers approvals and questions for you while you are away, so sessions do not stop and wait for your answer. It is off at first, and it answers only within the scope and freedom you set, and only until you turn it off or the time you set comes. Each answer it gives is kept with its reason. **Jobs**, on the same While you're away page, send a prompt to a session or run a flow on a set schedule. HighFive's **boards** spread a goal out as cards and show what is decided, what waits for your decision, and what is held up and why (the Boards section below).

## Turning HighFive on

Open `Settings › While you're away › HighFive`. You can also open this section by holding the `Cover` row at the bottom of the Boards panel, from that row's menu, or with the HighFive button in the bottom strip while HighFive is on. A plain press on that row turns Cover on or off.

![HighFive: scope, freedom, until, and a table of what is holding it right now.](/captures/guide/highfive.webp)

When you turn it on, you set three things.

| Field | Meaning |
|---|---|
| `scope` | Session names or node names, separated by commas. A node name means all of that node's sessions. Empty means all sessions |
| `freedom` | `low`: approves nothing (requests wait for you). `medium`: for each request — whether a terminal, a session the hub started or a node asks — the judge (a small model) decides by the guidance you wrote. Anything the guidance does not cover is left to you, not refused. A call your guidance plainly forbids is refused at once, with the reason. This also applies to what Cover never approves, such as a delete or a deploy. When you could answer a question in your own words and none of the options fits, the judge may answer in its own words. That answer goes out as if it were yours, and the record keeps those words. `high`: approves every request in scope without asking the judge, except what is always left to you (the next section). A question gets the answer its asker marked as the default, or else its first choice. If the question or one of its choices mentions something that cannot be undone, Cover picks nothing and leaves it to you |
| `until` | A length such as `8h` or a time such as `07:00`. Empty means until you turn it off |

medium turns on only when you have written guidance, and does not turn on if the hub has no judge. `turn on` and `turn off` save at once. The judge follows only your guidance and what you wrote in the hub instructions in the settings. The instruction files strata-kit keeps in a working folder go only to the agents in that folder; the judge does not use them.

There is one more choice, and it starts unticked each time you turn Cover on: `Cover also lets in text, files and flows sent from someone else's machines`. Before `medium` or `high` turns on, the page shows what Cover does, what it leaves to you and what it cannot tell. Where the terms carry a risk, you confirm with `I understand, turn it on`.

Cover answers as soon as a request is made. To have some time to answer first, turn it on with `hubctl highfive on --wait 5m` in a terminal outside Quilt.

In a terminal inside the Quilt app, `hubctl` cannot turn Cover on or decide an approval. Nor can it change the settings that bear on Cover and approvals, such as the approval rules, the hub instructions and the programs run as agents. Change those in the console or on your phone.

**Windows on a terminal's screen.** When Claude Code or Codex in a terminal shows a window that asks to run one command, Cover can press the plain yes once, if the judge agrees. It presses only when it can read the whole command and nothing in the command is left to you. It never presses a choice that allows more than this one time, and never answers a folder trust, login or usage limit window. It does not press Antigravity's windows. To stop the pressing, set `highfive.press_windows` to `false` in the hub's settings file. Cover does not type answers to questions a terminal asks in plain words unless `highfive.type_replies` is `true` there.

**Set up HighFive…** is a wizard that drafts guidance, scope and freedom. The helper model writes sentences from your words (`Your words`) and, if you want, from your approve and refuse record of the last 7 days (`Use my history`), and each sentence says where it came from. Before you turn HighFive on, the wizard runs past questions through the judge again to see how well the results match your decisions. This check approves nothing.

## What it does not do even when on

Whatever the freedom, Cover never approves the following for you. They wait for you in the Inbox.

**What cannot be undone, and Cover itself.** Cover reads the command, the path of the file a request would write, and the questions an agent asks with their choices. It leaves these to you whichever agent or node asks. A question is left to you when it or one of its choices speaks of something that cannot be undone. When in doubt, Cover leaves it to you.

- **Deleting:** `rm` with `-r`, `-f` or a wildcard (except inside a temporary folder such as `/tmp`), removing packages, stopping or removing containers, killing processes by name, and deleting things in a cloud or a cluster.
- **Git that forces or throws work away:** a forced push, `git reset --hard`, deleting a branch by force, and a merge that skips the branch's protection.
- **Releasing and deploying:** publishing a package, making a release, pushing a version tag, `kubectl apply`, and a script or `make` target named for a deploy, a release or a publish.
- **Spending money:** making or starting something at a cloud.
- **Keys, logins and devices:** making a key, signing in or out, switching accounts, connecting or pairing a device, and writing files that hold keys, such as those in `~/.ssh`.
- **Cover itself and what agents may do:** turning Cover on, deciding an approval, changing the approval rules, stopping the hub, starting an agent with more tools or with its permission checks off, and writing the settings of the hub or an agent, a project's `CLAUDE.md`, `AGENTS.md` or `.mcp.json`, strata-kit's `quilt-charter` and `quilt-piece` files, or a shell start-up file.

A request that says neither which tool it uses nor what it would do is left to you too. So is a proposal to switch to another account of the same agent.

An ordinary `git push`, an ordinary merge (`gh pr merge`), deleting a single named file with plain `rm`, and overwriting a file are not on this list. With `high`, Cover approves them.

**What Cover cannot tell.** Cover reads the command line only. It does not see what happens inside a script file, `make` or `npm run`, what is lost when a file is overwritten, or what an outside tool does when the tool's name does not say. Some commands cannot be read at all, such as `curl … | sh`, `eval "$X"`, or a write after a `cd` to a folder the line does not name. `high` approves such a command and marks it as approved without being read; with `medium`, the judge decides. Cover leaves it to you only while Cover takes requests from someone else's machines, or when another person's words have reached that terminal. This check guards against mistakes and is not a security boundary: block what must never run with a deny rule in the [approval rules](gate-policy.md). Those rules cover nodes and the default agents. They do not judge what an agent in your own terminal runs on this machine.

**Requests that are yours by their kind.** `never decided for you` in the section lists these kinds as the hub reports them. The list above is not in it.

- Messages addressed to you from another hub, and work another person's hub sent (unless you chose to let Cover take those in). Even then, what another person sends to a closed terminal is left to you. Cover can decide on work from your own other computers connected with Full trust.
- Some of what agents propose to change in documents and on boards: a new board, setting a milestone, freeing a block, ending or moving a decision, a skill file, and agents' guidance. Cover can decide on the other document and board proposals.
- Adding a marketplace, and installing a plugin into a project's own settings. Cover can decide on other installs, updates and removals of skills and plugins ([Skills and plugins](skills.md)).
- In flows, a step that cannot be undone, code it cannot read (pipe code, or a command that runs a script file), and another person's flow (unless you chose to let Cover take those in). Otherwise Cover can decide on publishing a flow, on commands from its steps and on flows offered from your own computers. It approves a step that writes outside only when you handed that step over ([Flows and flow sharing](flows.md)). It answers questions from a flow's steps only inside the boundary below.
- Requests to connect hubs.
- Files another person's hub sent, unless you chose to let Cover take those in ([Sending files](files.md)). Whoever sent it, a file that would land in your home folder or a folder that holds keys is left to you, and so are several files attached to one message. If you set files from your own computers to ask you, Cover leaves those to you as well.

When Cover leaves a request, it does not refuse it. Whoever asked is told once, with the reason: a terminal's agent in its hub mailbox, another hub over the connection.

A call the approval rules set to deny is refused in the node at once and never even reaches HighFive.

## When it answers flow questions and publishes orders

Cover answers a flow's question or publishes a draft order on the HighFive board only when Cover is on, the freedom is not `low`, and the judge and your guidance are both there. The boundary has three layers. Cover does what is safe by itself. It does what cannot be checked only when you have handed it over once. It does not do what cannot be undone, even when you have handed it over. `Settings › While you're away › HighFive` lists this under `decided for you`.

**Flow questions.** In a run of a published flow, Cover picks one of the set choices and writes nothing.

- By itself: a step that only read and failed, or an agent step that never started, is retried once. When there are two or more choices, the judge picks by your guidance among those that write nothing outside. A choice that hands work to an agent counts as one of these when that agent step has already run in this run or runs on a fresh copy.
- Only steps you handed over: approval before writing a result outside, a choice where you cannot tell what follows, and the final confirmation. On the flow screen, pick a person step and press `Hand to Cover`. The commands and addresses that follow the step are shown as they are, and then the step is handed over. The flow does not need to be published again, and if that step or a step after it changes in a new version, the handover is lifted. You can take a handed-over step back from the list in the same section.
- It does not: an answer that leads to a step that cannot be undone, such as deleting, deploying or a force push, and a question about something you have to do yourself. A question with only one choice waits unless you handed it over. In a run started by a webhook, an outside request, an agent or a connected hub, it gives no handed-over answer.

Once Cover settles on an answer, it does not apply the answer at once. It waits 5 minutes. The Inbox and your phone get "Cover will answer '…' at HH:MM" with the reason, and if you answer before then, your answer stays. A run takes up to three answers, and the same step up to two. If you answer differently from Cover or stop that run, Cover does not answer that flow until you turn Cover on again. The run record shows Cover as the one who answered.

**Publishing an order.** Before Cover publishes an order, all of this must be true: the leading terminal has handed the draft to the hub (`hub_board_submit`), you have answered every decision the order rests on, and there is a task that can start now. Each draft row on the board shows, one line at a time, what is missing.

- By itself: an order whose tasks are all inside the project's code and documents and do not touch an always-waiting folder.
- Only orders you handed over: an order that measures or installs on a real device, specs and mockups, decision records, a vault or another repository, or anything involving accounts, permissions or deletion. Press `Hand to Cover` on the draft row on the board. If the leading terminal changes a task, the handover is lifted.
- It does not: an order that touches deploying, releases, stores, money, public repositories and sites, keys, device links and approval rules, or Cover's own permissions.

You set the **always-waiting folders** per project, with the repository path, under `decided for you`. In a project with no list, Cover does not publish by itself. The list and the handovers are recorded only in the hub, and an agent writing them in a file does not count.

The **always-waiting nodes** are in the same place, under each project's folders: Cover never publishes an order whose task says it runs on one of those nodes. Pick a node from the hub's list and press Add. Only the person at the hub's own console can change the list of always-waiting nodes.

When Cover publishes, the Inbox and your phone get "Cover published the order '…'", and the leading terminal is told 5 minutes later. `Undo the publish` on that row, if nobody has touched it yet, turns the order back into a draft, and reopens the card that publishing folded. If the order file changed, a task started, a work split was proposed, or the folded card changed, it does not undo and shows why. `Confirm` keeps the publication and makes it impossible to undo. A board can have only one unfinished order that Cover published, and at most three in all during one time Cover is on. Publishing starts nothing else: Cover does not run the work split, make worktrees, merge, deploy or release by itself. The order also counts as done when the terminals holding its tasks report them done and the order file says so. The Inbox tells you, and there is nothing to press. You can take this back with `hubctl board cover-reopen`. A session that ends without its report leaves the order open, and the Inbox says so.

## When it rests and stops by itself

- **HighFive rests for a terminal while you type in it.** A terminal you typed in within the last 2 minutes waits, and only that one. Using the console does not stop HighFive. What HighFive will not decide (because it is always left to you, or because your guidance does not cover it) it leaves to you and does not refuse. The request stays open while the terminal's hook waits. Then the terminal asks, with the reason on screen and a line in the Inbox.
- While the hub has paused automatic turns because a usage limit is nearly full, judging rests too. Only a proposal to hand the work to another agent is still decided.
- HighFive turns off when the `until` time comes.
- Once turned off, it makes no new decisions. A turn already approved and running runs to the end.

What is holding HighFive right now shows in the `what holds it right now` table, one row each (switch, scope, freedom, approval rules, presence, until), as `holding` or `open`. The presence row tells whether you are at a console; that alone does not stop HighFive from deciding. When it is off, the same table appears as `what it would be bound by`, before you turn it on.

## Past record: runs

In `runs`, each time you turned HighFive on is one row. The row has when it was turned on and off, the freedom, the scope, how it ended, and the counts of approvals and refusals. Press the row to list each decision in time order, with `approved` or `refused`, the tool, the session and the reason. Every decision also adds a notice row to the Inbox, and in Decided the one who decided is recorded as `HighFive`.

`The page when you come back` on an opened row gathers that run on one page: what Cover approved, what it left to you and why, what it `Approved without being read`, and what it let in from someone else's machine. For a command on that page, press `Correct this` and then `Leave commands like this to me`, and Cover leaves such commands to you from then on.

A command that has run cannot be undone. A document or board change that Cover applied can be put back from Decided ([Inbox](inbox.md)).

**Covering just one task: Task scopes.** Before handing off work, press `Explain`. Then press `Add for this task` on a call that the work will ask about. That call is then approved for you for that work only, whether HighFive is on or off. Your press is the approval, so this also holds for a call that Cover would otherwise leave to you, such as a delete. The task scope ends when the work ends, when the set time comes (4 hours by default, 24 hours at most), or when you press `End scope`. Each is one row in `Settings › While you're away › HighFive › Task scopes`.

## Boards: a goal as cards

A **board** spreads one goal out as cards. When you open it, its first screen shows from the top what waits on you, the flow to the goal from what is done to what comes next, and what happened day by day. On a board you answer decisions, comment, move, make and end cards, start orders, look at mocks and close the board. Pick one **leading terminal** for each board: its agent keeps the cards in order and carries the work on, and that terminal is right under the board. A board's source of truth is files in the vault, and every change is one file in one commit (see "Where a board comes from" below).

On the board screen the tab names, the column names, the state names and most buttons are in English in every language, like the other screens. The sentences, list names and headings, and the Boards panel and the drawer beside a terminal, are in the screen's language.

### The HighFive group in the Boards panel

Press `HighFive` at the top of the group to open the board list, and the + beside it to start a new goal. Under it is one row for each open board. Each row has the board's title, the number of cards waiting for your decision (`waiting n`), the number of held cards (`blocked n`), the finished tasks and a progress bar; one press on a row opens the board screen. Closed boards (done or folded) stay below in the `Closed boards n` fold with the date they closed, and are not deleted. The `Cover` row at the bottom of the group is the switch of Cover, described above. On a phone, Boards opens on the board list first: every open board in a row with its leading terminal and what is next. At its foot, `Boards by hub` opens the boards grouped by hub. There, `All boards` brings back the list and `Start a new goal` starts a goal. The list also has its own `Start a new goal` at its foot.

**A new goal** starts when you write the goal and send it to a terminal. That terminal's agent proposes a board, and the board is made when you approve it in the Inbox. The terminal that proposed the board is its first leading terminal.

For boards to appear, the hub needs an open document folder (a local KB) whose vault has `projects/<project>/boards/<board>/board.md`. You set the document folder in the rail's Documents screen (on the phone, `Settings › Basic features › Documents`). If there is none yet, you are asked once when you first make a board. Boards of a borrowed KB do not appear.

### The board list

The `Boards` screen shows one row for each open board. The columns are `Board` (the title), `Lead · now` (the leading terminal and what it is doing now), `Next` (what comes next, in one line), `Decide`, `Blocked` and `Progress`. Boards that no terminal leads (`no lead`) or whose leading terminal is not connected (`not connected`) come first, because nothing goes on there until you pick one. A row opens its board; closed boards are in the fold below, and `Start a new goal` is at the foot. On a narrow screen each board is a card of its own.

**The blocked count is the real blocks only.** The blocked count in the Boards panel and the list counts the cards that a person or something outside has to free. A card that only waits for the cards before it to finish is not held but waiting its turn, and is not counted there.

### The board screen

The first line at the top has the title, how much is done, and the `⋯` menu (`New card`, `Edit the goal`, the leading terminal, `Close the board`).

The screen has the tabs `Your turn`, `Flow`, `Board`, `Mocks` and `History` (a phone has the first three). A board opens on `Your turn`, and after that on the tab you last used on it. `Board` is where you sort the cards.

### The Flow tab

**The head sentence** says how many lanes are left to the goal, how many cards are being done, and how many wait on you. A board without lanes says only the last two.

**Your turn** lists, one card each, what waits on you: a decision, a block only you can free, a task written as yours, an order waiting for you to start it, and a mock you have not looked at yet. Each card says what it is in plain words and, after `Frees:`, what goes on once you deal with it. Press it and the right place opens: a decision or a block opens the card's drawer, an order waiting to start opens the split window, and a mock opens its viewer. The number in the head is the number of cards in this list. A block on no card is not counted.

**The flow to the goal** has one band for each lane, with its name and one sentence. From left to right the columns are `Done`, `Now`, `Next`, `Then` and `Goal`. Done shows the latest finished card of each lane and `n done before`. Now holds what is in progress, what waits on you and what can start now. Next holds what waits for the cards in Now, and Then holds what comes after. Anything further is folded into `n more after`. Each card says what it does in plain words and its state: `In progress`, `Your turn`, `Ready to start`, or `Waits on` and the card it waits for. Cards that wait on each other in a loop say so.

**A line is drawn only where an open card holds another open card**, and it always runs to the right. A solid line is a sequence written on the board; a dashed line to the goal means nobody has decided yet whether the goal needs that lane. Freed blocks, where a card came from and related cards are not drawn; you read them when you choose the card.

**Choose a card** and only the cards before and after it stay clear; the rest fade. Under the flow, the card's words appear: `Why`, `What changes`, `Hands on`, `It takes` (the cards it waits for, freed ones marked, and where it came from) and `Related`. `Open card` opens the card's drawer. On the keyboard, ← and → move to the card it waits on and the card it holds, and ↑ and ↓ to the previous and next card. A card with no plain words shows `No description yet` beside its original title; nothing is made up for it.

**Mocks** come under the flow when the board has any (see "Mocks and pins" below). **Orders not tied to the goal** lists the orders that belong to no lane, each with its name and one line. A draft order or an order that can start now has `Split`; an order the board names that has no file yet says `Not written yet`; the others say how many of their tasks are done.

**History** shows, day by day, the cards finished and the decisions you made, four days at first and more with `More`. A day's `n notes` opens that day's flow log lines. At the very bottom, `Every note by day` unfolds the whole flow log with its filters: what came from talk, research, terminals and workers, the repo, decisions, orders, the KB and artifacts. A line that became a card opens that card. On a line that did not become a card, `To a card` opens a new card with the line's words filled in.

On a phone, Your turn comes first (three cards, then `+n`), and under it each lane runs from top to bottom as Now, Next and Then. The sequence and the `Waits on` words take the place of the lines.

**Where the plain words come from.** An order, its tasks and a card can each have a short title and four lines in plain words: what it does, why, what changes when it is done, and what it hands on to the next work. Agents write them when they make an order or a card; when one is missing, the tool's answer names it in one line and nothing is held up. A board names its lanes in `board.md`, and an order says which lane it belongs to. Whether the goal needs an order (`needed`, `not needed`, or not decided) is for you alone to set: the hub refuses it from any agent, the leading terminal too. The screen has no button for it yet; use `hubctl board goal-need <order> --to needed|not_needed|undecided`.

### The Board tab

The Board tab is where you sort the cards. Its bar has, from the left, the chooser of which cards to see, a find box, `View`, `?` and `New card`. `In the goal` is the goal's cards, `Orders not tied to the goal` is the open orders not tied to it (you can `Split` them there), and `Ended outside an order` is the cards that ended without going into an order. A set with no card is not offered. The find box looks through every set by title or card number, and offers a way there when a match is only in another set.

Below are five columns.

| Column | What is in it |
|---|---|
| `Research` | Cards still being looked into, and mock cards |
| `Waiting on you` | Decision cards waiting for your decision |
| `Decided` | Decisions that have an answer, and orders not started yet |
| `Running · checking` | Tasks in progress or under review |
| `Done` | Finished orders, tasks and fix cards. It starts folded as a narrow band; press it to unfold |

The files still keep their seven states; only the screen groups them into five. An empty column shrinks to a narrow band. A column shows five cards, `n more` shows more, and `Show fewer` shortens it again. When the card you choose is past the fifth, its column unfolds by itself.

**Reading a card.** Columns and cards are told apart by shade rather than lines. A card reads title first, then where it stands, then its kind and number. Only a card waiting for your answer has a blue face, with `Waiting for an answer`. A held card has a dashed border in the warning colour and says why under its title. A card waiting on cards before it names the first of them, `after <title>`, or `after <title> and n more`. There are six reasons for being held: `prior card`, `decision on hold`, `subscription limit`, `outside integration`, `a person's task` and `conflict review`. A task with done conditions also shows how many are checked.

**An order card** is one card that holds its tasks. Under the finished count and a bar it shows up to two tasks that are running or held; `Show all tasks` unfolds every one and `Show fewer` folds them again. Lines to tasks that are not shown meet the order card. Research and mock cards absorbed into an order go inside its card as evidence. Cards that ended without going into an order stay in `Ended outside an order`, in four groups: `decided` (to a decision record), `knowledge` (to the KB or an artifact), `folded` (dropped, with the reason) and `passed on` (to another board or project). They are not deleted.

A closed board opens the same way, and its top says when and how it closed. When another hub writes the board, that hub's name shows at the top, and a write from here is refused.

### Choosing what a card shows: View

`View` sets what a card shows on its face. A change shows on the cards at once, with the window still open.

![The Board tab with the question mark's window open: the dashed card and the dots, the six reasons a card is held and the five relation lines.](/captures/guide/board-marks.webp)

- Choose at once: `None` (title and state only), `Recommended` (up to the cards it holds; the default) and `All` (all eight).
- The eight: how many cards it holds, what frees it, evidence count, comment count, who goes on after an answer and whether it was read, how many cards it took in, task tags of an order, and the number of its order.
- Under the line: kind mark, number and why-held chip, and the milestone name when the board has milestones. All three sets above leave these on.

A small dot is on the `View` button when the choice differs from the default. The choice is kept for each board on this device. What you turn off can still be read in the card's drawer. Press `?` for what the marks mean; press it again, press Esc or press outside to close it.

### The Board tab on a phone

On a phone the lists `Waiting on your decision`, `Waiting for Publish` and `In progress` are at the top as lines that fold. Below them, `View` and `?` open sheets from the foot of the screen, closed by drawing them down, pressing outside or going back. The column buttons are one row you swipe, and pressing one goes to that column. A column is a screen wide, and an empty one shows its name across. Under the columns are `Cards ended outside an order` and the `Flow` ribbon of the flow log.

### The split window: starting an order

The split window shows one order's remaining tasks before you start it. Open it with `Split` on an order under Orders not tied to the goal, with an order waiting to start in Your turn, or with `Publish` in the Waiting for Publish list. There is no standing plan table any more.

- **On the left** are the rounds from left to right: what goes first, and what can go side by side. Each task says what it does, who does it (`Worker n`, or ◆ `You` for a task of yours) and the days it may take. A task that waits on another order says so and is not put in a round. Finished tasks are not counted.
- **On the right** are the estimate for all the tasks, how many run at once and how many worktrees that takes, and the accounts to hand them to, with each account's 5-hour usage. The estimate is based on finished tasks of the same layer; with fewer than three, it uses every finished task and says the range is wide. You pick the account; the first pick is a suggestion, the least used one. Worktrees are made only after you press `Start`, and only what passed its tests is merged.
- **`Start`** is the one button. For a draft order the window first shows the publish confirmation and the cards that fold into the order; pressing `Start` then publishes it and sends the leading terminal one request to propose the work split, with the account you picked. Publishing turns the order's status from `draft` to `planned` (one line, one commit). It folds the open research, fact, mock, spec and fix cards bound to the order into it as folded evidence (nothing is deleted; decision cards are not folded). It also records the estimate on the order's card. For an order already published, `Start` only sends the request.
- When the board has no leading terminal, the window offers a terminal to pick and `Lead` in place of `Start`. When the hub refuses, its reason stays in the window. When the order was published but the request did not go, the window says so and `Send again` sends only the request. `Later` changes nothing. On another hub's board, the window is read only.

You run the work split, the worktrees and the merging; the window only asks the leading terminal to propose them.

### Cards and relation lines

Press a card and its drawer opens beside the board. The drawer shows the kind and state, where the card was read from (`Read from`), `Now`, and the block box (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`). It also shows `Relations` (every relation, freed ones too: the cards holding this one, the cards it holds, and related cards with their states), `Chain to done` and `Free first`, the evidence in the order it built up, attachments and comments. An order task's card also shows the task's to-do items (`To do`), how to check it (`How to check`) and its `Layer`.

**The Board tab draws only the lines that still hold.** Point at a card and, a moment later, its lines show. Press the card to keep them. On a phone, only a press shows them. The lines go to the cards holding it and the chain before them (fainter from the second link on), the cards it holds, and related cards. Only a holding line carries a word, `holds`; the other kinds are told by their colour and the legend. A relation already freed (`freed`) is not drawn: you find it in the card's `Relations` and in the card's words on the Flow tab.

### Writing on a board

From the card drawer and the top of the board you can:

- **Answer a decision.** In a decision card's `Your answer`, pick an option (the one an agent recommends is marked `recommended`), add your own words if you like, and press `Answer`. The answer goes into the file the decision is in (the board's decision card, or the order's `decisions_needed`), and the card keeps an evidence line with the answer. The hub does not write the decision record (DEC); the project's session takes the answer and writes it. An answered card says in one line who carries it on, and when.
- **Comment or add evidence.** `Comment`, or `Add evidence` to keep it as evidence. These are appended, so they are not refused when someone changed the card in the meantime.
- **Move or end a card.** In `Change the card`, `Move to` then `Move`, or `End as` then `End`. Only the columns and ends the card can take are offered. Only an order, a task or a fix card with nothing open before it and no block of its own can go to `Done`; when something is left, the hub names it. Cards such as research and mocks never go to `Done` and end only by one of the ends.
- **Make a card.** `New card` at the top: choose `Kind`, `Column`, `Title`, `First evidence` and `Relation`, then `Make the card`.
- **Close the board.** `Close the board`, then `Close as done` or `Fold the board` (a fold needs a reason). Closing as done is refused while cards are open, and those cards are named. A closed board is read only.

A card read from an order or a decision record keeps its state in that file, so it cannot be moved or ended on the board; an order task's state is written in the order file by the session that runs the order. You can still answer and comment on such cards. If a card changed after you read it, the write is refused and `Read again` appears: read it again and do it once more against what it says now. Merging two decisions into one, and splitting or merging boards, are not on the screen; use `hubctl board` in a terminal (`hubctl board help`).

Only the board's home hub (`home` in `board.md`) writes it. Each change is one file in one commit, by `<person>@<hub>`. The hub only commits; pushing to the remote repository is done by the session's handoff.

### Mocks and pins

**The mock list** on the Flow tab shows the board's mocks with a preview, the title, the version and the state, four at first and the rest with `See all`. Its head counts each state. The states are `To see` (not opened yet), `Commented`, `Seen` (opened, with no comment and not accepted) and `Accepted`, in that order. To see is also one line in Your turn, counted once; Seen leaves Your turn and stays in the list. A board with no mocks has no list.

**Mocks join their card by themselves.** When an agent publishes a mock and names the board and the card, that version is attached to the card, and its next versions follow without naming it again. When the agent names no card, the tool says so in one line and the mock is still published. Mocks of the board's project that are not on a card gather under `n mocks are not on a card`. `Pick a card` lets you pick the mock by its preview and the card by its plain title, then press `Put it on this card`. Mocks whose project is not known show only inside `See all`.

**The viewer.** Press a mock and it opens with its pins beside it; a pin and its thread point at each other. Pick the version and the width (1280, 768, 390) at the top. `Place a pin` and then a spot puts a pin there, and `Pin on the whole version` puts one on the whole version. `−` and `+` make the mock smaller and larger, pressing the number between them shows the mock at its actual size, and the button after them fits it to its place again; on a trackpad, two fingers over the mock do the same. A mock larger than its place scrolls there. Pins stick to the mock's content, so they stay in place when you change the width, zoom or scroll. A version you open while it is To see becomes Seen.

**Send your comments at once.** A new pin, an edit and a reply wait as `not sent yet`, and you may still change or delete them. `Send n comments` sends them together to the terminal that made the mock, or to the board's leading terminal when that one is closed; with neither, they stay on the board. One line says where they went. A pin with unsent comments asks you to send them before you close it. Pins put before 1.0.0-beta.29 count as sent. Pins put from an older app without the send button show at once, as before, and go to no terminal.

**`Accept`** is yours alone; the hub refuses it from an agent. When a new version comes after you accepted, the mock is To see again, and the accepted version stays in the record.

`Reply` answers in a pin's thread, and `To a fix card` makes a card to fix what the pin says; the thread keeps a link to that card. Only the person who put a pin may edit or delete it; anyone may `Close the pin` or `Reopen` it. Closed pins are faded and folded under `Closed pins n`. From the card drawer, `Pins n` beside an attached version opens the same viewer. On a phone the list has one mock a row and the viewer fills the screen. Comparing a version side by side with the one before, and placing a pin by a long press on a phone, are not there yet.

### The terminal that leads a board

The line at the foot of the board shows the leading terminal's name, its hub alias (press to copy), a status dot and whether it is working. `Change the lead terminal` in the board's `⋯` menu (`Connect a terminal` when there is none) opens a drawer where you can pick an open terminal, stop the lead, or press `Open terminal` to open the leading terminal. On a phone, `Lead` at the top of the board shows the same, and you pick with `Change ▾` (`Pick ▾`). A terminal that is not connected stays at the top of the list as `not connected`. If no open terminal fits, choose a `Folder` and an `Agent` under `Or open one here` in the same window and press `Open and lead`. The hub opens a terminal with that agent. Once the agent connects to the hub, the terminal leads the board, and its first line tells it to read the board. The pick is kept in `board.md` as `lead:`.

The hub decides what the leading terminal may and may not do.

- When the leading terminal's agent makes a card, raises a decision card, moves a card, adds a block or a relation, or ends a card as knowledge, it is written on the board at once, by `highfive`. But these wait for your approval in the Inbox, even from the leading terminal: taking off or covering a block that waits on you or on a decision put off; ending as knowledge a decision you have not answered or a card with such a block; moving a decision that waits for you to another column; and removing a wait on your own task or on an open decision, directly or through another card (or ending that card while others wait on it). When an agent in another terminal asks for the same, it waits for your approval in the Inbox. Any agent may add evidence and comments without approval.
- These are yours, and the hub refuses them whoever asks: answering a decision, merging decisions, folding or passing on a card, publishing an order, changing a task's status, running the work split, merging, closing the board, switching to another account of the same agent, deploying and picking the leading terminal. Publishing an order is the one exception: Cover also does it when Cover is on and every condition above is met (a publication the leading terminal asks for is still refused then). When the leading terminal asked, the hub raises one decision card "… — for the person" ("… — 사람이 할 일" when the hub's language is Korean) in `Waiting on you`, and raises none while the same card is open. The card says in a sentence what to do and has the button that does it: `Publish order` for a draft order, and `Move`, `End`, `Merge`, `Make it lead` or `Close as done` when the board can do what was asked. The card ends once that is done. For what is done elsewhere (merging code, deploying, running the work split, switching accounts) it says where, and `I did it` or `Not doing it` tells the leading terminal. Answering a decision raises no card: that decision card is waiting on you already. When an agent in another terminal asked, nothing is written.
- When a decision card you did not make comes to `Waiting on you`, you get one Inbox notice and a phone push for that card, once. This covers cards the leading terminal raised, proposals you approved, and "for the person" cards the hub raised. When you answer it, or the card ends or leaves the column, the notice closes. You get no notice for decisions read from an order: the session running the order asks you about them.
- When the leading terminal's account reaches its usage limit, the hub puts a `subscription limit` block on the card the terminal was leading (or an evidence line if the card was read from an order). It also raises a decision card, once per board, asking whether to hand the work to another agent. When the limit lifts, the block goes. When you have turned on `Hand over to another agent` in the accounts settings, the hub hands the work to another agent with a handoff instead. The cards get an evidence line saying where the work went rather than a block, and the session that took the work over becomes the board's leading terminal. The hub never switches to another account of the same agent by itself.

**What you write reaches the leading terminal.** When you answer a decision, comment, move a card or publish an order, the hub puts one line in the leading terminal's hub mailbox. The card shows that line's state: `Sent to <terminal> · not seen yet`, `Seen by <terminal> HH:MM`, or `Sent to <terminal> · not connected`. "Seen" means the terminal's agent took the line from its mailbox, not that a person looked at the terminal. If the line is not seen within 10 minutes, or the leading terminal is not connected, or the board has none, you get one Inbox notice and a phone push; if it is seen later, that notice closes. A new card is not sent: the leading terminal sees it at its next read of the board. Pins go only when you press `Send n comments`.

### The terminal under the board

On a desktop or a tablet there is a terminal pane under the columns. It shows the leading terminal (`Lead`) and follows it when you pick another. It starts as one line: `Expand` opens it, `Collapse` folds it, and dragging its top edge changes its height. While it is open, `Look at another terminal` shows another terminal for a while; the board's leading terminal does not change. Whether it is open and how tall it is are kept for each board on this device. Opening or closing a card's drawer does not move it: the terminal stays under the list and the drawer beside both. Esc closes whichever of the two you opened last; while you type in the terminal, Esc goes to the terminal. When there is no leading terminal or it is not connected, the line says so, with a button to connect one. When it runs in a terminal this screen cannot show, the line says that, with no such button. In each case `Expand` lists the open terminals, each with a `Show` button.

On a phone (720 wide or less) there is one terminal chip under the board; press it to open the terminal in a sheet 85% of the screen tall. Draw it down, press `Close`, go back or press Escape to close it.

### Boards beside a terminal

A terminal's head has a `Board` button; while cards wait on you it reads `Board · Your turn n`. On a desktop it opens and closes a drawer on the terminal's right, which does not compete with split panes for room. The drawer shows one board, so you can follow it while you work without going to the board screen, and it shows no card numbers. From the top:

- **The head**: the board's name and a picker for the other boards, a `Lead` mark when this terminal leads it, `Flow` to open the board screen, and `Close`. The board this terminal leads comes first. In a tab split into panes, the drawer follows the board of the pane you pressed last, and picking a board changes only what the drawer shows.
- **Your turn**: you answer the first decision right there, with its options and `Answer`; this writes the same record as answering in the card's drawer. The rest follow two lines at a time with `n more`. Orders waiting for you to start them, and mocks to see, are here too; press one to open it on the board screen.
- **This terminal's work**: the cards whose order or card names this terminal as the one doing them, each with its state and, after `then:`, what follows when it is done. Nothing is guessed from who leads; with none, it says `No work assigned here.`
- **To the goal**: one line for each lane, what is now and what is next. Press it to see what comes after that.
- **Other boards**: one line each, with how many wait on you.

A board of another Mac that is not connected shows when it was last read, and you can only read it: it has no `Answer`. On a phone, `Boards` in the strip under a terminal's top bar opens the same contents in a sheet from the bottom.

### Where a board comes from

A board's source of truth is files in the vault; the hub reads them and indexes them in quilt.db. The screens and agents read the index. When a file changes, the next read takes in only what changed. The hub looks at the files on every read, after each write, and every 2 minutes when nobody asks.

- **The board folder** `projects/<project>/boards/<board>/`: the goal card `board.md` (with the leading terminal `lead`, the home hub `home` and the lanes `lanes`), one file per card in `cards/<id>.md`, and a flow log per day in `flow/<date>.jsonl`. A flow log has one event per line, its words in `text`. A line with no `text` is not shown as an empty entry: it is reported as a line that could not be read.
- **Cards read from orders**: from the `_order.yaml` of the orders `board.md` lists (or that a card points at), each entry of `decisions_needed` becomes a decision card (decided when it has an answer), and each task a task card. A task's status decides its column, `depends_on` becomes a relation, and something outside the order, such as another order's PR, shows as a `prior card` block. The task's `summary`, `what`, `verify`, `layer`, `hold` (why it waits) and `unblocked_by` (what frees it) show on its card too. An order may also have `plain` (the plain words), `lane` and `goal_need`, and a task `plain` and `owner` (who does it; `person` or `사람` marks your own task).
- **Decision records**: the decision notes the board and its cards name become decided cards. A superseded decision stays as `superseded` and is linked to the new one.
- **Handoffs**: in the project's latest handoff, the blocker of each in-progress item becomes a block. If the item names a card or an order's task, the block goes on that card; otherwise it is a block of the whole board (`From handoffs`). When the item leaves the handoff, the block goes too.

The state of a card read from an order or a decision record is only in its original file. Even when the vault has a card file for the same card, the state follows the order or decision record, and the card file adds only evidence and comments. You may edit the vault files directly in an editor; the hub follows them on the next read. If some file or line cannot be read, the board opens with the rest and shows `n files could not be read`. Open that line to see each file and why. An order that could not be read is listed here too, on the board its `board` line names. A board, order or card written before lanes and plain words opens as it is, with those parts empty. Files under the KB node's `kb.never` are shown on no screen and to no agent.

### How agents read and write a board

On a hub with an open document folder (KB), agents read boards with the `hub_board_read` tool. The default is a short summary. The first read gives only the numbers, what waits on you, and the held cards; after that, each read gives only the cards that changed since the last, one line each, and a single line when nothing changed. In the numbers line, `blocked N (in turn T)`, N is every held card and T those of them waiting their turn. A held card's line names the cards it waits on by title and adds `frees when:` with what frees it. To read one card whole (with its relations, its chain and what to free first) an agent gives `card`; for the whole board, `full`. So after a session is cleared, one summary is enough for the agent to recover the board's decisions and blocks.

Agents add evidence or comments to a card with `hub_board_note`. With `hub_board_propose`, they ask for a card, a decision card, a move, a block, a relation, an end as knowledge, a change of plain words or of an order's lane, or a new board. What is written at once and what waits for your approval is as in "The terminal that leads a board" above. A new board always waits for your approval, even when the leading terminal asks. An agent attaches a mock to a card by giving the board and the card to `hub_artifact_publish`. With evidence, agents give a one-line summary (up to 140 characters) and its source (a PR, a decision or a document) apart from the full text, and the card file keeps all three. Older evidence without a summary is left as it is, and its first sentence serves as the summary.

You see the same in a terminal: `hubctl board ls` lists the boards with their numbers, `hubctl board read [<board>]` gives the summary, `--card <id>` one card, and `--full` the whole board. `hubctl board decide|comment|move|new|end|close|pin|absorb|goal-need|lane|plain|mock` does what the screen's writes do, and `hubctl board mocks` lists a board's mocks. Reading boards takes the same permission as reading sessions; another connected hub can read this hub's boards when its connection allows `Boards`, and cannot write them yet.

## Jobs: running work on a schedule

Make jobs in `Settings › While you're away › Jobs`. For each row, choose when (a schedule or a webhook) and, in the does field, what to do.

- **send text** — sends a prompt to the set session. If the target is a default agent that has not started yet, that prompt starts it.
- **run a flow** — runs a published flow. It shows in the Overview's Jobs as `flow <name>`, and pressing it goes to that flow on the Flows screen. How to draw and publish a flow is in [Flows and flow sharing](flows.md). Cover answers a flow's person steps and publish approvals only inside the limits described above, and the rest waits for you, so do not put person steps in a flow that must run to the end while you are away.

## Answering terminal continuity proposals

An Inbox proposal may ask to carry a terminal's full conversation on into a new one ([Terminals](terminals.md)). If HighFive is on for that terminal, it decides at once, or after the wait you turned it on with. `high` goes ahead, `medium` asks the judge (if the judge says no, HighFive leaves it to you with the reason), and `low` or off leaves it to you.

## Sessions' renewal and limit pauses

Regardless of HighFive, the hub does two things by itself for every agent session the hub started. Change the thresholds in `Settings › Agents and models › Sessions`.

- **Renewal.** When an idle session's context goes over 70%, the hub has it write a handoff, and restarts the session as a new conversation that reads that handoff and carries on. The session's row on the Overview is marked `renewed` or `writing handoff`.
- **Limit pause.** When the 5-hour usage window reaches 90% or the weekly window reaches 95%, the hub sends no turns a person did not send (jobs, a flow's agent steps, HighFive's judging, renewal) until the window opens again. Messages you send are not paused. While paused, the Overview has one line: `automatic turns paused until …`. How full the windows are and when they reset is shown in `Settings › Agents and models › Account limits` and in the number at the bottom of the panel.

## The helper model

In `Settings › Agents and models › Helper model`, choose the model that writes drafts (flow drafts, HighFive guidance, Explain). You can also open this section from `Models and Helper Model…` on the LM Studio row in the Terminals panel. You can choose one of these: a local model on the hub's machine (LM Studio, Ollama), a model on your team's SGLang server whose address you wrote down, a model from your account, or none. Write the address in Model servers in the same section. The helper model decides nothing, and it is not HighFive's judge. What you send to a local model stays on that machine, what you send to an SGLang model goes to that server, and what you send to an account's model is sent out.
