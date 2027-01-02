---
title: Tasks and the tools for them
description: What an agent does in Quilt, task by task, with the tools to call and in what order.
---

# Tasks and the tools for them

Each section is one task: the tools in the order you call them, then what to watch for. Tool names are the short ones; Codex shows them as `mcp__<server>__<tool>`. Every tool and its arguments are in tools.md.

| Task | Tools, in order |
|---|---|
| Find out what this hub has | `hub_here` |
| Find how Quilt does something | `hub_docs` (query, then read) |
| Hand work to another session | `hub_here` → `hub_send` (kind handoff) |
| Ask another session and wait for the answer | `hub_send` (kind ask, wait) → `hub_inbox` if it did not come in time |
| Ask the person | `hub_ask` |
| Run a command in a node | `hub_send` to `<piece>.shell` (kind ask), or `hub_exec` |
| Read what a node's terminal shows | `hub_screen` |
| Wake a node | `hub_here` → `hub_send` to its agent or shell |
| Make a flow and run it | `hub_here` → write the YAML → hubctl flow save · run · publish |
| Work inside a flow step | `flow_read` → your work → `flow_next` |
| Propose a work split | write the order (orders.md) → `hub_plan_read` → `hub_send` (ask) → `hub_plan_propose` |
| Publish an artifact | `hub_artifact_publish` → `hub_artifact_read` |
| Send files with a message | `hub_send` with files |
| Find past records | `hub_read` (query, or since and until) |
| Wait for an approval | `hub_exec` or `hub_send` (wait) tell you; `hub_decide` when one is routed to you |
| Answer your mail (attached terminal) | `hub_inbox` → `hub_reply` |
| Close a task handed to you (hub session) | `hub_close` |
| Place a flow someone shared | `hub_flow_offer_read` → `hub_flow_offer_place` |
| Propose a plugin | `hub_skill_propose` |
| Work to the project's specs | `kb_spec` → `kb_read` → change → `kb_propose` or `kb_no_change` |

## Find out what this hub has

Call `hub_here`. It answers who you are here, the nodes (name, kind, sessions, whether each has a shell, read-only, state), the default agents' sessions and terminals, the knowledge bases and the connected hubs with their sessions, how their open terminals stand and how busy their computers are. Names are loose: "dev" finds dev-server, and a name in another language finds the node the person means. When a name is unclear, call it again rather than guess.

## Find how Quilt does something

Quilt's own documents are in the hub, of its version: this guide, the tool reference, the person's manual in six languages, each release's change record and the hub's spec. `hub_docs` with query finds sections by words, best first, each with a ref; `hub_docs` with read gives the section (`flows#the-person-approval-step`) or the whole document (`tasks`), a long one in pages. It answers in the hub's language, then English. Read the guide before guessing how Quilt works.

## Hand work to another session

1. `hub_here` to find the target's name: `<piece>.claude`, `<piece>.codex`, `term.<folder>`, or `<hub>/<session>` on a connected hub.
2. `hub_send` with target, message and kind handoff (the default). The target closes it when done, and you get its answer as a turn (a hub session) or in your mailbox (an attached terminal). If you lead a HighFive board, give the card the work belongs to (card); when several boards you lead have that card, say which with board (`<project>/<board>`), or the hub refuses it and names them.

After you hand work to a terminal of a connected hub, check with `hub_here` that it was read: that terminal's unread count goes back to 0 and its last hub tool time moves on. Read is not started, and 0 counts only when the state was heard after you sent and the work does not wait in that hub's Inbox. The values are as old as the line says (each hub is asked once a minute), so look again a minute or two later. Mail still unread at a terminal that is here may mean a long turn: the agent reads it when the turn ends. Wait longer or ask the person. You cannot take a handoff back, so do not hand the same work elsewhere on your own, or two agents may do it. If the person moves the work, first send the first terminal a message not to do it: it reads both together, unless it has already begun. A terminal that is away or left has no agent to read it now: tell the person. An old tool time alone does not mean idle: only Quilt's own tools move it. When a hub did not answer the last time it was asked, or was last heard more than 3 minutes ago, the line says its state is not known now: do not count its terminals as free. A hub that is older, or whose connection does not let this one read its sessions, tells none of this.

Send only what is meant to be handed on; do not relay every reply. While you are handling a relayed message, `hub_send` is refused by the hop limit: answer through `hub_close` (a hub session) or `hub_reply` (an attached terminal). A connected hub that does not trust this one holds your work in its Inbox until its person lets it in; the answer still comes back.

A terminal's mailbox can hold your work while nobody reads it. The hub that has it then sends a notice to your mailbox (an attached terminal's), at most three for one handoff, `read now` always the last:

- `not read yet`: the agent there was told several times and has not read it, or the hub could not tell it for 20 minutes (a long turn, or a prompt that waits for a person).
- `no agent there`: no agent is in that terminal. It waits until one is started.
- `read now`: it was read after such a notice.

A notice is not the answer: the handoff stays open and nothing needs a reply. If the work cannot wait, send it to another session and tell the first one, or it may be done twice. No notice does not mean it was read: a hub on an older version sends none.

## Ask another session and wait for the answer

`hub_send` with kind ask. From an attached terminal, add wait (seconds, at most 1800): the call returns the answer when it comes. When it does not come in time, the answer goes to your mailbox; read it later with `hub_inbox`. If the other side waits for a person (a consent, a held relay), the call says so. If a notice says that nobody there reads the question, the call stops waiting and returns it as not answered.

## Ask the person

At a fork that is the person's to decide, call `hub_ask` with the question and two to four options, the one you recommend first. The person picks in the console and the call returns the choice. Do not write the question in your reply and stop. An attached terminal has no `hub_ask`: ask in your own terminal, where the person is.

## Run a command in a node

- **A local node**: `hub_send` to `<piece>.shell` with kind ask and the complete command line. The shell runs it exactly as written and its output comes back.
- **A remote node** (another machine running quilt-piece, or reached over ssh): `hub_exec` with the node (`piece`) and the command.
- **A container or virtual machine node** has no shell session: ask its agent with `hub_send`.

Start with commands that only read. A command that does more waits for the person's yes in the Inbox, and `hub_exec` waits and tells you what was decided; one the approval rules refuse stays refused. Keep output short (`head`, `tail`, `--no-pager`) and avoid programs that wait for input.

Output over 8 KB comes shortened: the exit status, the beginning, the end and the lines between that look like errors. The answer names the exact call for the rest, `hub_read` with a key and an offset. Read only the part you need; do not run the command again to see it. The original is kept for one hour, for your session only.

## Read what a node's terminal shows

`hub_screen` with the node reads what its terminal shows now: a build, a log, a top. Ask for the last few lines with lines when that is enough.

## Wake a node

A node wakes by itself when work arrives: `hub_send` to its agent or its shell wakes it, and the work waits until it is up. `hub_here` shows its state (sleeping or stopped: a send wakes it; booting; running). A virtual machine takes the longest to wake. pieces.md says more.

## Make a flow and run it

No MCP tool writes a flow: a flow is a YAML definition the hub keeps, made in the console's Flows screen or with hubctl on the hub's machine. An attached terminal on that machine can do it:

1. `hub_here` for the nodes and agents the steps will use.
2. Write the definition (flows.md has the shape) and save it as a draft: `hubctl flow save <flow.yaml>`.
3. Try it: `hubctl flow run <flow> --draft --wait`. Every command step asks the person.
4. `hubctl flow publish <flow>` puts a publish approval in the person's Inbox. Only after they approve does `hubctl flow run <flow>` run the published version.

For a step that waits for the person's approval, put a person step in the flow. A hub session's agent cannot run hubctl: hand the work to an attached terminal with `hub_send`, or ask the person.

## Work inside a flow step

When you run a flow's agent step: `flow_read` for the run's input, the steps so far and their notes; do the step; then `flow_next` to pick the way on (route) and hand on what the next step needs (value, state, note). `flow_note` adds a note later steps read. Your final reply is still the step's text.

## Propose a work split

As the builder (an attached terminal): write the order first, as an `_order.yaml` in the KB (orders.md has where it goes and a template; `hub_docs` with read orders), then `hub_plan_read` for the candidate terminals, ask each one you mean to use about itself with `hub_send` (kind ask, a short wait), and `hub_plan_propose` with the order's path and the tasks. The person arranges, decides and runs it; `hub_plan_read` with the plan's id shows how far it got.

## Put work in a milestone

`hub_board_read` lists a board's milestones with their numbers and what is in none. `hub_board_propose` (`milestone`) puts orders and cards in one, many at once with `cards`; a refused one comes back with why. From the terminal that leads the board it is written at once, from another it waits for the person, one question a card, so leave many cards to the lead. A connected hub's board gives the number of cards in no milestone and no list, in a full read too. One order is one milestone, and tasks that go to the next version are a new order. A new project or milestone and a state (done, dropped, completed) you only propose, with `hub_project_propose`, the lead of a board too: the person decides. `kb_propose` does not take a project file (`portfolios/<id>.md`): it is refused. A milestone is not done while work is left or a decision is not answered (one the person put off too), and one said done takes only finished work: a decision put off is not finished. Completing a project is not refused for work left; you are told how much is. A planning or research document's card is not counted as work.

## Publish an artifact

`hub_artifact_publish` with a slug and a file, folder or inline content puts a new version on the artifact host node and returns its address. `hub_artifact_list` and `hub_artifact_read` read them; `hub_artifact_archive` hides one without deleting it. All four are listed when the hub has an artifact host node. `hub_artifact_list` also shows, by hub, the artifacts of the connected hubs that let this one read (read.sessions); a hub not reached now comes with the time its list was last seen.

To publish on a connected hub's artifact node, give `hub` its name or alias; that hub must let this one write artifacts (write.artifacts in the connection), or the answer says it does not. The version there records this hub, your agent and account. If that hub is not reachable now, the answer says the bundle is held: this hub keeps it for 24 hours and sends it when that hub is back, so do not publish it again. A large folder (over 8 MB) is read by the hub itself from its path on this machine.

A hub with no artifact host node lists `hub_artifact_publish` alone when a connected hub lets it write artifacts, and `hub_artifact_list` when one lets it read. Publish there without `hub`: the bundle goes to the hub the person collects artifacts on. If none is chosen yet the person is asked once in the Inbox and the call waits up to five minutes; when the answer says it is held, it goes once they answer, so do not publish it again.

### A mock on its board card

Publish a mock with the tag `mock`, and with `board` and `card` for the card it is for. The version goes on that card, and the person is shown it as something to open. Once opened it is seen, commented when they send pins, accepted when they accept it. The next versions go on the same card by themselves, with no card said again. When the answer says the mock is on no card, give `board` and `card` with the next version, or the person picks a card for it. A card that does not take it (not there, a closed board) never stops the publish: the answer says why.

The person pins opinions on the mock and sends them together. They come to your terminal's inbox in one message with each pin's number, spot and words, new pins, changed ones and answers told apart, so you can change the mock without opening anything else; when your terminal is closed they go to the one that leads the board. Publish the changed mock under the same slug. Opening a mock, accepting it and sending pins are the person's: the hub refuses an agent.

Putting an artifact outside (a Quilt public link, a public copy, revoking either) is the person's, from the app's Share; an agent has no tool for it.

## Send files with a message

`hub_send` with files: up to 10 text files from your working folder, as paths relative to it (256 KB each, 512 KB together). The target finds them in its inbox folder. Sending files to another hub outright (not with a message) is the person's, from the console.

## Find past records

`hub_read` with query finds words in the hub's events, newest first; three or more characters use the index. since and until (RFC 3339) read a time range. selector trace with a turn_id follows one turn and the turns it started. Use these instead of reading the whole transcript.

An answer over 8 KB comes shortened with a key. A line marked `[whole: offset N, …]` has only the start of its text: `hub_read` with that key and offset gives it whole, a page of at most 8 KB at a time. A key that expired says so: read the records again.

## Wait for an approval

- `hub_exec` waits for the person's yes on a command that is not read-only and tells you what was decided.
- `hub_send` with kind ask and wait says when the other side waits for a person.
- `hub_decide` approves or denies another session's pending action, only when the hub routed that approval to you for review.
- HighFive may answer for the person while they are away, within the scope they set; it may also answer a flow's publish, a flow step's question or command, or a flow from their own computers, within its limits, and leaves what cannot be undone to the person.

## Answer your mail (attached terminal)

`hub_inbox` reads what waits: the person's words from the app, other sessions' asks and tasks, and answers to your own asks. Answer each with `hub_reply` and the id it shows. When the answer reports work, fill summary, files, tests and links too. Nothing you write in the terminal goes back by itself.

## Close a task handed to you (hub session)

Every relayed message carries a handoff_id. When you are done, `hub_close` with that id, a reason (completed, blocked, denied, canceled, escalated) and your answer as the note. blocked, denied and escalated need a note.

## Place a flow someone shared

When the person hands you a flow another hub shared: `hub_flow_offer_read` for its definition and the slots that came empty, then `hub_flow_offer_place` with a value for every slot that suits this machine. Ask the person for secret values; never make them up. What you place is a draft until the person approves it.

## Propose a plugin

`hub_skill_propose` puts one line in the person's Inbox proposing to install, update or remove a Claude Code or Codex plugin. It installs nothing; the person applies it, or Cover for some changes while they are away.

## Work to the project's specs

With a KB node: before changing code, `kb_spec` with the paths you will change, `kb_read` the spec that owns them, and work to it. After the change, `kb_propose` the spec's update, or `kb_no_change` with the reason it still holds. `kb_search` and `kb_read` find anything else in the project's knowledge base.
