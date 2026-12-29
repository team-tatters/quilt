---
title: Inbox
description: The Inbox, where approvals, questions, work handed to you and notices gather. The four chips, how to read an approval, past decisions and what you removed.
---

# Inbox

Everything that needs a person's hand gathers in one **Inbox**: approvals, questions, proposals, work · messages · files · flows other hubs sent, and notices the hub left. The Inbox always opens on what is for you (**For you**), and within that, what waits for your decision (**Waiting**) is at the top and the notices you only need to read (**Notices**) are below it. Work that passed between sessions is not deleted; it is kept aside behind the **Agents** chip.

![An approval in the Inbox: a terminal's agent wants to run a command on the srv node, with Approve, Deny and Later.](/captures/guide/inbox.webp)

## The four chips

| Chip | What it shows |
|---|---|
| **For you** | Approvals, questions, document proposals, notices, and answers to questions you sent with `Send…` to sessions on other hubs. The number beside it is the count of things waiting for your decision |
| **Agents** | Only work that passed between sessions. Questions (`ask · waiting for an answer`), answers (`reply`), work handed off and not yet closed (`handoff · open`), and messages you sent from another session's screen (`person · mention`, `person · direct`). Open work says how far it has got instead, when that is known (below) |
| **Decided** | Approvals already decided and what happened after, newest first |
| **Removed** | Rows you removed from the Inbox. They are not deleted; they stay here, and you can bring them back |

The chosen chip is not remembered. When you go to another screen and come back, it is For you again. Typing in the search field at the top (filter…) looks through For you and Agents together.

## Waiting and notices

The hub marks every Inbox row as one of two things: something that **waits** for you (an approval, a question, a request to connect, work to let in, a file someone else sent) or a **notice** you only need to read (the update notice, a token or connection notice, the notice that storage moved, a file placed at once from your own machine, the answer to a question you sent, and events such as a node that failed to wake). For you shows them as two groups, **Waiting** and **Notices**.

- There is one number for what waits. It is the number on Inbox in the rail, and the Inbox tab, Needs you on the Summary, the Waiting group, the Inbox icon on the phone's top bar and another hub's group in the Inbox panel all say the same. The hub counts it, so every device shows the same number.
- Work between sessions is not counted. The count of open work is separate, as `open handoffs` on the Summary; pressing it opens the Inbox on Agents.
- A notice row has no `Approve` or `Deny`. `Seen` only marks it read and changes no number.
- An update notice with something you must do (`must`) left stands at the top of Notices in bold, with a `must do` pill. It is still not counted among what waits.
- The Summary has one filled main button. Notices are one quiet line under Needs you.
- On the phone, a band over screens other than Home shows the one next thing to do. It hides while you have that item open.
- In a terminal `hubctl inbox`, and for an agent the `hub_inbox_summary` tool, give the same number, with the few that have waited longest and the number of notices.

## Rows that come to the Inbox

The pill at the end of a row says what that row is.

| Pill | What it is | How you decide |
|---|---|---|
| `approval` | An agent's tool call or command waiting for your permission | `Approve`, `Deny`, `Later` |
| `question` | A question from an agent or a flow's step | Choose or write an answer |
| `held` | Work another hub sent to a session on this hub, waiting until it is let in | `Let in` (you can change the receiving session and the text), `Refuse…` |
| `message` | A message from another hub's session or person to this hub's person | `Done` (read; the sender's work closes), `Reply…`, `Hand to a terminal…` |
| `file` | A file another hub sent ([Sending files](files.md)) | `Accept`, `Decline`, `Later` |
| `flow` | A flow another hub shared ([Flows and flow sharing](flows.md)) | `Accept` (hand the placing to a terminal, or fill it in directly with Fill it in myself), `Decline`, `Later` |
| `skill` | A plugin · skill change an agent asked for ([Skills and plugins](skills.md)) | `Open in Changes`, `Decline`, `Later`. There is no `Approve` |
| `handoff` | A proposal to carry a terminal whose conversation is full on into a new conversation ([Terminals](terminals.md)) | `Hand off now`, `Not now`, `Later` |
| `connect` | Another hub asking to connect ([Handing off work and connecting hubs](handoffs.md)) | Check the four digits, then `allow` or `deny` |

Besides these there are document proposals, flow publish approvals and the hub's notices. Once decided, the pill changes to the result (`received`, `applied`, `declined` and so on). A work split a terminal put up is opened from a notification and the command palette, not from an Inbox row ([Work split](work-split.md)).

### The update notice

After an update the hub leaves one notice, `Quilt was updated: what changed and what to do`. Its row says the releases and how many changes and things to do, with a `to do n` mark while something is left. Opened, it has a part for each release (skipped ones too): what is new, what changed, what was fixed, and what to do — what you must do first, each with a button to where it is done (a settings section, or the Inbox) and `Done`. `Done` is kept on the hub, so your other devices see it done too; once all is done the mark goes. What is left to do is not counted in the number of what waits for you. `Seen` marks it read.

## Reading and deciding an approval

An approval's row says what, who and where. The top line is what (the command to run in the node, otherwise the tool and its arguments), and the bottom line is who asked and where.

- `terminal · notes → gpu-server`: the agent in the terminal opened in the notes folder wants to run a command on the gpu-server node.
- The asker is `terminal · <folder>` for a terminal, `piece <piece>` for a node's session, and its name (`claude-1`) for a default agent.

Select the row and the right side shows the whole command, Why, Where, Asked by and how long it waits (`waits until …`). Why first says, in plain words, what kind of act the approval rules mark it as (a deploy, a push, a publish, a delete), then the agent's own reason. Where is the node, or `<appliqué> · this machine` for something on the hub's own machine; the session that asked is under Asked by. There are three buttons to decide with. While the hub does not answer, Approve and Deny are off, and a line under Needs you on Home says so.

- **Approve** — allows that call once. An approved command runs exactly once.
- **Deny** — refuses it. The note you write in the note field below goes to the agent.
- **Later** — leaves it undecided for now. If nobody answers by the set time, the hub withdraws it.

On the keyboard, J · K move between rows, A approves, D denies and E removes. A and D do not work on some kinds of row. Connection requests and flow offers are decided only with that row's buttons, skill proposals are not approved with A, and work from another hub is let in with the session and text chosen in the detail, so A does not work on it. If you are not at the Mac, do the same on the phone that got the notification ([The phone and devices](phone.md)).

## Past decisions: Decided

Press **Decided** and the hub reads decided approvals from its records and lists them newest first. They show even after the hub restarts. Each row has three parts.

1. What: the command, the tool and its arguments, or the question.
2. Who · where, and the time it was decided.
3. The decision (`approved`, `refused`, `withdrawn` …), who decided, and what happened after.

Who decided is `this machine` (the console or hubctl on the machine the hub runs on), the name of a paired device (for example a phone), `HighFive`, `policy`, `gate`, or `the hub` (nobody answered, so the hub withdrew it). What happened is, if a command ran, its exit code and how long it took, such as `exit 0 · 0.4s`; otherwise `no result`.

Select a row and the right side shows everything, and `show output` opens the end of the output the hub kept. The search field narrows this list too, by node name, part of a command, the terminal's folder or a device name. It reads 50 at first, and `show more` adds more.

## Removing and bringing back: Removed

You can remove rows you have read from the Inbox. `Remove` on the right of a row (key E), or `remove all past (n)` at the top, which removes at once the rows you have read and every notice (it asks first when there are notices you have not seen). You can also choose several rows with `Select` and remove them. Removed rows stay in **Removed**; choose them there and bring them back with `bring back`. An approval still waiting for your decision cannot be removed. Decide it first. The exception is a request the hub cannot answer (one answered only in the provider's own app): you can remove that one without deciding it.

## When you have several hubs

When there are connected hubs, a hub picker appears next to the Inbox title: `every hub`, the hub you are looking at, and the connected hubs. Viewed as every hub, each row says which hub it belongs to (`codex-1 in alpha`). That is how sessions with the same name on two machines are told apart.

## Sending: Send…

`Send…` at the top sends a message or question to a session straight from the Inbox. `Hand off work` on the Summary opens the same panel. The list has this hub's sessions and the sessions of connected hubs, grouped by hub.

At first the list shows only the rows you can use now: default agents, node sessions, terminals that are attached or briefly away, connected hubs' open terminals, a hub's person, the three targets this device sent to last (even when they are not open now), and the row you chose. The rest (terminals closed days ago, say) are folded into one row at the end of each hub's group, `Not open now (n)`, which opens that group when pressed. Typing in the search box finds in every row, folded ones included. The targets sent to last are remembered on this device only. The phone's Send sheet and a held request's `Let in to` and `Hand to a terminal` pickers are the same list.

- **`closed`.** A terminal that its hub's person has not opened to other hubs. Only its name shows, and what you send waits in that hub's Inbox until the person there lets it in. In the list it is among the folded rows.
- **`<hub> — its person`.** A message to that hub's person rather than to a session. It waits in that side's Inbox until the person reads it, answers it, or hands it to a terminal on their side.
- **Rows with the same name.** When two or more rows share a first line (a topic or a folder name), each one's second line ends with the agent and when it was last seen (`Claude Code · 3 d ago`), so you can tell them apart.
- **Attachments.** You can attach files to a message ([Sending files](files.md)).

Answers to questions sent to another hub come to For you ([Handing off work and connecting hubs](handoffs.md)).

## How far open work has got

In the Agents chip, open work says how far it has got instead of `open`, when the hub knows.

- Work sent to a session on another hub: `on its way to <hub>` (not arrived yet), `waits for the person on <hub>` (waiting for the person there to let it in; if it waits because the terminal is closed, that reason is added), `let in on <hub>, not answered yet`, `delivered, not answered yet` (if the person there is working in another terminal of the same project, that terminal is named too).
- Work sent to a terminal on this hub: `in its mailbox, not read yet`, `read, not answered yet`.

## Notifications

While the console is running, a system notification appears when something you chose happens. Choose what to be notified about in `This device › Notifications`: when a tool call waits for your decision, when an agent asks, when a turn ends or fails, when a new row appears in the Inbox, when a node wakes or sleeps, and HighFive's work. Nothing is notified for the screen you have in front of you. Approvals and questions from connected hubs are also notified, with that hub's name before the title.
