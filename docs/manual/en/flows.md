---
title: Flows and flow sharing
description: Flows (Beta), which join agents, people, code, commands and requests as steps. How to draw, test, publish and run them, and how to share flows with connected hubs and receive them.
---

# Flows and flow sharing

A **flow** (Beta) is a graph the hub runs in order, step by step. You place a node's agents, people, short code (pipe), commands, HTTP and WebSocket requests, conditions (if) and classification (classify) as steps, and join them with paths. You try a draft with a test run, and once you publish it and approve it in the Inbox, a person or a [job](highfive.md) runs it. An approved version can be shared with connected hubs. The definition format is in beta and may change.

## What flows are good for

Use a flow when a job goes through the same steps every time: draw it once, and the hub repeats it. What you used to tell an agent step by step becomes one definition, and before a step that cannot be undone the hub asks you.

**Good fits**

- **Repeated work with a set order** — the same steps every time: pick what changed, let an agent handle it, have a machine check it, approve it yourself, then record it outside.
- **Splitting judgement, running and deciding** — agents only where something must be read and judged, their results checked by a pipe or a command, and a person step before any write.
- **Many items** — dozens of screens, several measurement runs: the same work for each item. A `flow` step runs a set number at once and gathers the results (see Running another flow for each item below).
- **Work that runs while you are away** — regular jobs started on a schedule or by a webhook. If it must run to the end, put no person step in it.
- **A small API** — take a request, go through a few steps and answer, with `/api/<flow>` and a `respond` step.
- **The same procedure on another machine** — send it with `Share…`; the receiving side fills it in for its own machine.

**Poor fits**

- One-off work — telling an agent directly is quicker.
- Exploration whose next step cannot be known in advance (debugging, design thinking) — an agent session fits better.
- Running different branches at once inside one run and passing things between them — not supported. Only the runs for the items of a list can go at once.
- Work that cannot live with the definition format changing — it is still in beta.

| Example | How to draw it |
|---|---|
| QA for every release | read the deployed commit → pick the changed screens (pipe) → for each screen, an extracting agent and a browser test (`flow` step) → a judging agent → the person approves → record in the defect tracker (`http`) |
| Running a measurement several times to compare | several runs of the same setup at once with a `flow` step (run → grade) → a gathering pipe → the person reviews |
| Going round until a text reads right | write → check → an `if` picks fix, done or again (the example in Your first flow below) |
| PR review | started by a webhook job → an agent reviews → `classify` sets the risk → high to a person, low to a comment over `http` |

## Your first flow

When there are no flows, the Flows screen shows an example. The person writes a text (generate) and checks it (check), and an `if` (route) picks the way on. It goes through repair and back to the check when the text can be fixed, to done when the text reads right or has been tried too often, and otherwise back to the start. The ways' names are under the step, and the ways going back up run beside the steps. The example cannot be moved or changed.

![The Flows screen with no flows: under the explanation, the example flow release-note-check with its ways' labels and the ways running up the side, and below it Start from this, New flow… and Blank flow.](/captures/guide/flows-intro.webp)

- **Start from this** — makes the example a draft on this hub as it is and opens the editor on it. Its sentences come in the language the screen is in.
- **New flow…** and **Blank flow** — start from your own words or an empty canvas, as in Drawing below. **Blank flow** asks for a name first; `Cancel` or Esc closes it. Until you save a new flow, it is only on this screen — except the files you attach to a step, which go to the hub at once. `Discard` in the ⋯ menu leaves the flow, and those files stay.

## Drawing

**Flows** in the rail opens a panel with a row for each hub. Press a row to open that hub's Flows screen. If there are no flows, start in one of these ways, or with `Start from this` above.

- **New flow…** — write what you want done in plain words, and the [helper model](highfive.md) draws a draft on the canvas. The steps are Find → Choose → Changes → Check. Only the names of nodes and sessions go to the helper along with your words; secret values and tokens are not sent. Without a helper, you start from an empty canvas.
- **Blank flow** — give only a name and draw it yourself on an empty canvas.

The add step button on the canvas opens the kinds of step.

| Group | Steps |
|---|---|
| work | `agent` (one turn sent to a node's agent), `person` (a question to a person, answered in the Inbox), `ask` (a prompt to a model; its answer goes on to the next step — [Local models](local-models.md)), `flow` (another flow, once or for each item of a list — the section below) |
| code | `pipe` (runs one of this hub's pipes on what comes in), `command` (a command that runs on the hub or in a node) |
| network | `http`, `ws` (send, collect what comes in, ask and wait), `respond` (the answer to the request that started the run) |
| decide | `if` (choose a path by a condition), `classify` (a model sorts what comes in into categories) |

Edit the chosen step in the panel on the right. `Save` writes the draft to the hub.

## Testing, publishing and running

- **Test run** — runs the current draft as it is. Every command asks first. While Cover is on, it can answer for some of them (below).
- **Publish** — builds the draft and puts a publish approval in the Inbox. Once approved, the head shows `published` and the version's hash.
- **Run** — runs the approved published version. To run it on a set schedule or webhook, use run a flow in `Settings › While you're away › Jobs` ([HighFive and Jobs](highfive.md)).
- **Export** — exports the approved version as an executable that runs without Quilt.

Choose a run in the list below and the canvas shows the path that run took and where it is now. Each step goes through that node's approval rules. While Cover is on, it can also answer for you on publishing a flow and on commands from a flow's steps. It leaves to you a step that cannot be undone, code it cannot read (pipe code, or a command that runs a script file) and another person's flow (unless you chose to let Cover take those in), and it approves a step that writes outside only when you handed that step over. Cover answers a question from a person step only in a published run, only while it is on, and only inside its boundary. By itself it picks a choice that writes nothing outside. It approves a write outside, or gives a final confirmation, only for a step you chose and handed over with `Hand to Cover` (see 'When it answers flow questions and publishes orders' in [HighFive and Jobs](highfive.md)). The run list shows for each run who started it (you, an agent terminal, a schedule or webhook of the hub, another flow) and whether Cover answered. Do not put person steps in a flow that must run to the end while you are away.

## Running another flow for each item: the flow step

A `flow` step runs another flow of this hub (a subflow). When an earlier step hands on a list, the `flow` step runs the subflow once for each item, a set number at once. When all have ended, it hands the results on to the next step, in the items' order. Redrawing 94 screens one by one, or grading many runs side by side, is one step.

What you choose in the inspector:

| Field | What it is |
|---|---|
| flow | The flow it runs. Its approved version shows beside it, and `Open` opens that flow. A flow cannot run itself |
| each | The place that holds the list (`{{input.items}}`, an earlier agent's `{{out.screens}}`). Empty runs it once. Up to 500 items a step |
| input of each run | Each run's input as key = value rows. The `{{item}}` and `{{index}}` chips put in the item and its number. Empty, the item itself is the input |
| at once | How many runs go at once, from 1 to this hub's limit |
| when one fails | `Stop all` (start no more, stop those going, and this step fails) or `Go on` (run them all and put the failures in the result) |

- The next step gets `{ items, done, failed, stopped, results }`; `results` holds each child's last output in the items' order. To take another way when some failed, put an `if` after the `flow` step and look at `out.failed`. A result over 1MB keeps only the run id instead of the output.
- A child's steps follow the child flow's own approval rules and approvals; the parent's approval does not stand in for them. Agents in runs going at once share their subscription's limits.
- **Test run** runs the children's drafts as tests. **Publish** pins the child's version approved at that moment into the parent's published version, and the publish approval's What it runs shows the flows it calls and their versions under `Flows it calls`. Publishing is refused while a child has no approved version.
- A flow that calls itself, a loop of calls that comes back, and calls more than 3 deep are refused on save, and the problems list says the same.
- Choose a run, and the step's head and the run list show its count, such as `37 of 94 · 2 failed`. Under the count is a table of the child runs for each step, with their number, item, state and time. `failed only` keeps the failed ones; a row opens that child run on the canvas, and `← <parent> run <id>, item N` at its head goes back.
- The questions and commands of one parent run's children come together in the Inbox as one line, `<parent flow> · N questions`, which opens when pressed.
- Stopping the parent, or reaching its time limit, stops the children that are running. After the hub starts again, the parent goes on from the items not started yet. A `flow` step cannot be exported with Export.

The two limits are in `Settings › While you're away › Flows`: one step's limit (16 when empty) and the whole hub's (32 when empty). Runs over the limit wait for room, and their step says so. In a terminal, `hubctl flow runs` shows the same line and `hubctl flow children <run> [--failed]` the children's table.

## Values from earlier steps in a command

`{{out.text}}` in a command's line puts in a value from the step before. The value is text: with or without quotes around it, it reaches the program as it is, and a command inside it does not run.

Where a value could only be read as a command, publishing and test runs are refused, with the step, the place and how to write it instead. These are:

- backticks, here-documents, `${ }` and arithmetic
- the name of the program that runs
- text that `eval`, `sh -c`, `awk`, `sed`, `sqlite3` or `ssh` reads as code
- a pipe into a shell, or into a program named only by a variable

Give the value as an argument: `sh -c 'echo "$1"' sh {{out.text}}`.

Some lines are not refused although the program in them may run the value:

- a program that reads its own arguments as code (`make NAME={{out.text}}`, a script of yours that uses `eval`, `sh -c 'eval "$1"' sh {{out.text}}`)
- an image whose program the value names (`docker run image {{out.text}}`)

Do not put text from outside there. A node reached over ssh whose login shell is csh or tcsh runs what follows a line break in a value as a command, on any line: change that account's login shell, or do not send such values there.

One value can be up to 128 KB on this computer, 64 KB in a node or a container, and 31 KB on Windows. A bigger one is not cut: the step fails and says why. Read big values on stdin. A value that begins with `-` may be read as an option; put `--` before it if the program takes that.

## Where a step runs

The inspector of a command step and of a pipe step has two fields for where the step runs.

- **Which computer** — this computer, or another computer of this hub. A view-only computer is in the list but cannot be chosen, because no command runs there.
- **How separate** — three choices, from the weakest separation to the strongest.
  - **Local** — runs on that computer itself. On this computer it can also run in a folder node.
  - **Container** — runs in a container node on this computer. A container marked Template gives each run a new copy, removed when the run succeeds and kept 24 hours when it fails. A pipe can also use the flow's own container.
  - **Virtual machine** — runs in a virtual machine node on this computer. The template rule is the same as for a container.

On another computer only Local is offered. A pipe runs on this computer only. Person, ask-a-model and condition steps have no place to run, so they have no such field. A choice that cannot be made is off, with the reason in one line. The flow file keeps its old fields, so flows made earlier run unchanged. The copies and their cleanup are described below in 'On a fresh machine for each run' and in Template of [Nodes](pieces.md).

## On a fresh machine for each run: fresh

When a node is a template, a step that runs in it gets **A fresh copy for each run** in the inspector. This covers an agent step, a command step and a pipe step whose place is a node. Turn it on and each run gets its own copy of the node, shared by that run's fresh steps. Two runs at once have two machines, so their files never mix; a subflow's children (flow step) are runs too, so each item gets its own copy.

- The publish approval's What it runs shows a `Fresh machines` line: which templates are copied, and at most how many at once.
- A successful run's copy is removed at once; a failed one's is kept 24 hours so you can look inside (see Template in [Nodes](pieces.md)).
- A step marked fresh on a node that is not a template runs on the node itself, and the publish summary says so.

**A pipe in a node.** Choose the node in `Which computer`, `How separate` and `In which` of a pipe step, and the pipe is built and run inside that node with its own tools (a venv for python, node_modules for node, go build for go). The same version is not built again. If the node lacks the runtime the step fails with, for example, `python3 is not in node <node>`. A pipe step that runs in a node is left out of an Export.

## Sharing with connected hubs: Share…

A flow that has an approved published version can be sent to a connected hub with `Share…` at its head. If the version has not been published or is waiting for approval, the button is off and the reason appears below it.

1. The panel `Share…` opens shows the version to send (its hash), the receiving hub (To), and what will go empty, by group. Connections that do not allow Send work stay in the list with the reason, but cannot be chosen.
2. These go by name only, and their values always go empty: places for secret values (key files, environment variable names, tokens); commands' working folders; headers, commands and environment values written by hand; and requests' query values. There is nothing to choose. pipe code goes as it is.
3. Press `Send to <hub>`. The flow's **Shared** card keeps, for each version sent, the state on the receiving side (waiting, accepted, declined, not received, refused, with the reason).

The flows a `flow` step calls do not go with the shared flow: `Share…` names them first, and the shared flow runs on the receiving side only if approved flows of those names are there. If you later publish a new version and send it again, it becomes a new offer. The flow on the receiving side does not change to follow the sending side. In a terminal, `hubctl flow share <flow> --to <hub>` first shows what will go empty, and sends it when you add `--yes`.

## Placing a flow you received

A flow another hub sent is in the Inbox as a `flow` row. Even when it was sent from another machine of yours over Full trust, it always waits in the Inbox first, and nothing is written to the hub's home until it is placed. The row shows who sent the flow and over which connection, the flow and its version, whether a flow with the same name is here, and the number of fields that came empty. It also shows What it runs, in the same order as a publish approval. You can read the pipe code when you expand it.

- **Accept** — opens the **Place … with a terminal** panel, where you choose how to place it.
  - Hand it to a terminal on this hub: choose a suitable terminal (with the reason), a prompt you can edit, and how it ends, and press `Send to <terminal>`. With `Let me check before it's saved`, the default, the placed result comes back to the Inbox for you to check. With `Save as draft directly`, the terminal saves it straight as a draft. The agent in the terminal fills in the empty values to suit this machine, and asks you for secret values instead of making them up. Terminals on other hubs cannot be chosen.
  - `Fill it in myself`: opens the receiving screen, and you fill in the empty fields yourself. Fields filled in beforehand because the names matched are marked `check needed`. If a flow with the same name exists, place it under another name or as a new draft of that flow.
- **Decline** — closes it, leaving nothing behind. If not decided within a day, it closes by itself.

When you check what a terminal placed, look at the table on the row (what it filled in and how) and choose one of `Approve`, `Send back…` (sends it back to the same terminal with a note), `Fill it in myself` and `Later`. Whichever way you take, what is placed is only a draft; it runs only after this hub's publish approval, and each step follows this hub's approval rules. While Cover is on, it can place an offer as a draft by itself when the offer comes from your own computer (or from another person's, if you chose to let Cover take those in), nothing is left to fill in, and no flow of that name is here yet. It leaves the others to you.

In a terminal, `hubctl flow offers` shows the offers waiting, and `offers accept <id> --map <file>` and `offers decline <id> --note <text>` decide them.
