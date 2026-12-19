---
title: HighFive and Jobs
description: HighFive, which answers approvals and questions for you while you are away; HighFive boards, which show a goal as cards; Jobs, which run work on a set schedule; and sessions' renewal and limit pauses.
---

# HighFive and Jobs

**HighFive** answers approvals and questions for you while you are away, so sessions do not stop and wait for your answer. It is off at first, and it answers only within the scope and freedom you set, and only until you turn it off or the time you set comes. Each answer it gives is kept with its reason. **Jobs**, on the same While you're away page, send a prompt to a session or run a flow on a set schedule. HighFive's **boards** spread a goal out as cards and show what is decided, what waits for your decision, and what is held up and why (the Boards section below).

## Turning HighFive on

Open `<appliqué> settings › HighFive` (on the While you're away page). Holding the `Cover` row at the bottom of the sidebar's HighFive group, or its menu, and the HighFive button in the bottom strip when it is on, also open this section. A plain press on that row turns it on or off.

![HighFive: scope, freedom, until, and a table of what is holding it right now.](/captures/guide/highfive.webp)

When you turn it on, you set three things.

| Field | Meaning |
|---|---|
| `scope` | Session names or node names, separated by commas. A node name means all of that node's sessions. Empty means all sessions |
| `freedom` | `low`: approves nothing (questions wait for you). `medium`: for each question, the judge (a small model) decides against the guidance you wrote, and refuses what the guidance does not cover. For a question you could answer in your own words, when none of the options fits, the judge may answer in its own words; that answer goes out as if it were yours, and the record keeps those words. `high`: approves every question in scope |
| `until` | A length such as `8h` or a time such as `07:00`. Empty means until you turn it off |

medium turns on only when you have written guidance, and does not turn on if the hub has no judge. `turn on` and `turn off` save at once.

**Set up HighFive…** is a wizard that drafts guidance · scope · freedom. The helper model writes sentences from your words (`Your words`) and, if you want, from your approve · refuse record of the last 7 days (`Use my history`), and each sentence says where it came from. Before you turn it on, it runs past questions through the judge again to see how well they match your decisions. This check approves nothing.

## What it does not do even when on

Whatever the freedom, the following are not answered for you and wait for you in the Inbox. The section's `never decided for you` lists them just as the hub reports them.

- Proposals (work that changes something you own): document proposals, whether to let in work another hub sent, and messages to you from another hub.
- Proposals to install · update · remove skills and plugins ([Skills and plugins](skills.md)).
- Publishing a flow, questions and commands from a flow's steps, and flows other hubs shared ([Flows and flow sharing](flows.md)).
- Requests to connect hubs.
- Files other hubs sent ([Sending files](files.md)).

A call the approval rules set to deny is refused in the node at once and never even reaches HighFive.

## When it rests and stops by itself

- **It rests when you are at the console.** If the console window is in front and you have touched it in the last 5 minutes, the hub holds off deciding for 5 minutes after the last notification.
- While the hub has paused automatic turns because a usage limit is nearly full, judging rests too.
- It turns off when the `until` time comes.
- Once turned off, it makes no new decisions. A turn already approved and running runs to the end.

What is holding HighFive right now shows in the `what holds it right now` table, one row each (switch, scope, freedom, approval rules, presence, until), as `holding` or `open`. When it is off, the same table appears as `what it would be bound by` and shows in advance what it would be bound by if you turned it on.

## Past record: runs

In `runs`, each time you turned it on is one row. It has when it was turned on and off, the freedom, the scope, how it ended, and the counts of approvals and refusals; press it and each decision is listed in time order with `approved` or `refused`, the tool, the session and the reason. Every decision also adds a notice row to the Inbox, and in Decided the one who decided is recorded as `HighFive`.

**Covering just one task: Task scopes.** Before handing off work, press `Explain`, and press `Add for this task` on a call that work will ask about; HighFive then approves that call for you for the duration of that work only. It ends when the work ends, when the set time comes (4 hours by default, 24 hours at most), or when you press `End scope`. Each is one row in `<appliqué> settings › HighFive › Task scopes`.

## Boards: a goal as cards

A **board** spreads one goal out as cards and shows on one screen what is decided, what waits for your decision, and what is held up and why. This edition only reads. A board is read from its board folder in the vault and from the orders, decision records and handoffs it points at, and the hub writes nothing to the vault. Answering a decision on a card, commenting, moving cards between columns and closing a board come in the next edition (the write edition).

### The HighFive group in the sidebar

At the top of the sidebar's HighFive group is the mode switch. **Drive**, where HighFive takes a goal with you and carries it to done, is locked and marked `next edition`. **Cover** is today's HighFive described above, which answers for you while you are away; the `Cover` row at the bottom of the group is its switch (a press turns it on or off; hold it, or use its menu, to open settings).

Between them is one row for each open board. Each row has the board's title, the number of cards waiting for your decision (`waiting n`), the number of held cards (`blocked n`), the finished orders and tasks, and a progress bar. One press on a row opens the board screen. Closed boards (done or folded) stay below in the `Closed boards n` fold with the date they closed, and are not deleted.

For boards to appear, the hub needs an open local KB node whose vault has `projects/<project>/boards/<board>/board.md`. Boards of a borrowed KB do not appear.

### The board screen

At the head is the goal card: `Problem`, `Scope`, `Done when`, and the numbers now. Below it are seven columns.

| Column | What stands in it |
|---|---|
| `Research` | Cards still being looked into |
| `Waiting on you` | Decision cards waiting for your decision |
| `Decided` | Decisions that have an answer |
| `Mock` | Mock cards |
| `Order` | Orders and tasks not started yet |
| `Running · checking` | Tasks in progress or under review |
| `Done` | Finished orders and tasks — only orders and tasks come to this column |

An order card shows its tasks inside it, and research and mock cards absorbed into an order go inside that order card as folded evidence. Cards that ended without going into an order stay under the columns in `Cards ended outside an order`, in four groups: `decided` (to a decision record), `knowledge` (to the KB or an artifact), `folded` (dropped, with the reason) and `passed on` (to another board or project). Ended cards are not deleted either, so the same research is not done again.

**A block is separate from the column.** The face of a held card shows why, as a mark and one line, and there are six reasons: `prior card`, `decision on hold`, `subscription limit`, `outside integration`, `a person's task` and `conflict review`.

Press a card and its issue card opens beside the board. It has the state and kind, where it was read from, `Now`, the block box (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`), `Relations` (the cards holding this one, the cards it holds, related cards and their states), `Chain to done` and `Free first`, the evidence in the order it built up, attachments (artifact versions as preview cards rather than the original) and comments. Choosing a card also lights, on the board, the cards holding it and the cards it holds.

A task with prior cards still open cannot go to done, and cards such as research and mocks end only by the end paths above, never in the done column. The hub keeps these rules; in this edition the board only shows them (moving cards is the write edition's).

The screen's tabs are `Board`, `Flow` and `Report`.

- **Flow** shows the board's flow log day by day in time order: what came from talk, research, terminals and workers, the repo (PRs, merges), decisions, orders, the KB and artifacts. A line that became a card opens that card when pressed; `To a card` on a line that did not works in the write edition. Filters at the top narrow it to lines that became cards, lines that did not, or one source. The flow ribbon under the Board tab shows the same log: blue dots became cards, green ones were decided.
- **Report** is a report you can read without asking: the numbers in `Now on this board`, what waits for your decision, each held card with why it is held and what frees it, and the blocks written in handoffs that point at no card.

A closed board opens the same way, and its head says when and how it closed.

### Boards beside a terminal

A terminal's head has a `Boards` chip, with a count when cards are waiting for your decision. On a desktop the chip opens and closes a drawer on the terminal's right. The drawer does not compete with split panes for room. On a phone the same chip opens a sheet from the bottom.

The drawer shows, for each board, the cards waiting for your decision and the first few blocks; press one to open that card on the board screen. A terminal is bound to no board. In this edition the hub does not yet say which boards each terminal read, so the drawer shows all open boards. The `Cards from this terminal` list is filled in the write edition.

### Where a board comes from

A board's truth is files in the vault; the hub reads them and indexes them in quilt.db. The screens and agents read the index, and when a file changes, the next read reads again only what changed. The hub looks at the files on every read, and every 2 minutes when nobody asks.

- **The board folder** `projects/<project>/boards/<board>/`: the goal card `board.md`, one file per card in `cards/<id>.md`, and a flow log per day in `flow/<date>.jsonl`.
- **Cards read from orders**: from the `_order.yaml` of the orders `board.md` lists (or that a card points at), each entry of `decisions_needed` becomes a decision card (decided when it has an answer), and each task a task card. A task's status decides its column, `depends_on` becomes a relation, and something outside the order, such as another order's PR, shows as a `prior card` block.
- **Decision records**: the decision notes the board and its cards name become decided cards. A superseded decision stays as `superseded` and is linked to the new one.
- **Handoffs**: in the project's latest handoff, the blocker of each in-progress item becomes a block. If the item names a card or an order's task, the block goes on that card; otherwise it is a block of the whole board. When the item leaves the handoff, the block goes too.

A read card's state lives only in its original file. Even when the vault has a card file for the same card, the state follows the order or decision record, and the card file adds only evidence and comments. You may edit the vault files directly in an editor; the hub follows them on the next read. If some file cannot be read, the board opens with the rest and shows `n files could not be read`. Files under the KB node's `kb.never` are shown on no screen and to no agent.

### How agents read a board

On a hub with an open KB node, agents read boards with the `hub_board_read` tool. The default is a short summary. The first read gives only the numbers, the cards waiting for your decision and the held cards; after that, each read gives only the cards that changed since the last, one line each, and a single line when nothing changed. To read one card whole (with its relations, its chain and what to free first) an agent gives `card`; for the whole board, `full`. So after a session is cleared, one summary is enough for the agent to recover the board's decisions and blocks.

You see the same in a terminal: `hubctl board ls` lists the boards with their numbers, `hubctl board read [<board>]` gives the summary, `--card <id>` one card, and `--full` the whole board. Reading boards takes the same permission as reading sessions; another connected hub cannot read this hub's boards yet (that comes with the write edition).

## Jobs: running work on a schedule

Make jobs in `<appliqué> settings › Jobs`. For each row, choose when (a schedule or a webhook) and, in the does field, what to do.

- **send text** — sends a prompt to the set session. If the target is a default agent that has not started yet, that prompt starts it.
- **run a flow** — runs a published flow. It shows in the Overview's Jobs as `flow <name>`, and pressing it goes to that flow on the Flows screen. How to draw and publish a flow is in [Flows and flow sharing](flows.md). HighFive does not answer a flow's person steps or publish approvals, so do not put person steps in a flow that must run to the end while you are away.

## Answering terminal continuity proposals

When nobody answers an Inbox proposal to carry a terminal whose conversation is full on into a new conversation ([Terminals](terminals.md)) within 10 minutes (Wait for an answer in `<appliqué> settings › Terminal continuity`), HighFive decides if it is on. `high` goes ahead, `medium` asks the judge (if the judge says no, it leaves it to you with the reason), and `low` or off leaves it to you. While you are at the console, that clock stops.

## Sessions' renewal and limit pauses

Regardless of HighFive, the hub does two things by itself for every agent session the hub started. Change the thresholds in `<appliqué> settings › Sessions` (on the Continuity page).

- **Renewal.** When an idle session's context goes over 70%, the hub has it write a handoff, and restarts the session as a new conversation that reads that handoff and carries on. The session's row on the Overview is marked `renewed` or `writing handoff`.
- **Limit pause.** When the 5-hour usage window reaches 90% or the weekly window reaches 95%, the hub sends no turns a person did not send (jobs, a flow's agent steps, HighFive's judging, renewal) until the window opens again. Messages you send are not paused. While paused, the Overview has one line: `automatic turns paused until …`. How full the windows are and when they reset is shown in Account limits under `<appliqué> settings › Account limits` and in the number at the bottom of the sidebar.

## The helper model

In `<appliqué> settings › Helper model` (on the Accounts and models page; also opened by `Models and Helper Model…` on the LM Studio row in the sidebar), choose the model that writes drafts (flow drafts, HighFive guidance, Explain). It is one of a local model on the hub's machine (LM Studio, Ollama), a model on your team's SGLang server whose address you wrote down, a model from your account, or none. Write the address in Model servers in the same section. The helper model decides nothing, and it is not HighFive's judge. What you send to a local model stays on that machine, what you send to an SGLang model goes to that server, and an account's model sends it out.
