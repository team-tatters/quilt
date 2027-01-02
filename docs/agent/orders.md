---
title: Orders — the order template
description: Where an order file goes, how its id is made, a minimal _order.yaml template with the fields the board reads, and the steps from draft to Publish to hub_plan_propose.
---

# Orders — the order template

An order is one job split into tasks, written as one YAML file in the project's knowledge base. The HighFive board reads it into an order card, a card for each task and a card for each decision it needs; a work split (`hub_plan_propose`) names it as `order_path`. You write the file with your own file tools: no plugin or skill is needed. If you use strata-kit, its order skill writes the same file.

## Where the file goes

`projects/<project>/tasks/<YYYY.MM.DD>/<NN>-<short-name>/_order.yaml`, in the KB node's folder (the vault). `<project>` is the project's folder under `projects/`; `<YYYY.MM.DD>` is the day you write it; `<NN>` is the next free two-digit number in that day's folder (01, 02, …); `<short-name>` is a few words with dashes, for people. Nothing under the KB node's never-read paths (`kb.never`) is read by the board.

## The order id

The id is `<YYYY.MM.DD>-<NN>`, the day and the number of the folder: `2026.12.21-03` is the order in `tasks/2026.12.21/03-…/_order.yaml`. The board finds an order by this id, so `order.id` must match the folder. A task's card is `order:<id>/<task id>` on the board.

## The template

Copy it, fill it in and keep the keys as they are. Every field here is one the board or the hub reads; a field you leave out shows as empty.

```yaml
order:
  id: "2026.12.21-03"            # <YYYY.MM.DD>-<NN>, the same as the folder
  title: "One line: what this order does"
  summary: "Two or three sentences: why, and what is out of scope"
  date: "2026-12-21"
  project: "quilt"               # the folder under projects/
  board: "release-1-1-0"         # the board it belongs to (the board's folder name)
  status: "draft"                # always start as draft; the person (or Cover, see below) publishes it
  milestone: "quilt/beta.34"     # optional: <project>/<milestone>; leave out when none
  lane: "new-screens"            # the lane toward the goal it is on: an id under lanes in board.md; leave out for none
  goal_need: "undecided"         # whether the board's goal needs it; only the person changes this
  plain:                         # the order in plain words for the person, one line each
    title: "A short title"
    does: "What it does"
    why: "Why it is done"
    changes: "What is different once it is done"
    gives: "What it hands to the work after it"

  acceptance:                    # what must be true when the order is done
    - "A sentence the person can check"

  decisions_needed:              # leave the list empty when nothing waits on the person
    - key: "which-store"
      question: "Where should the app keep what it has already loaded?"
      problem: "After a restart the first screen takes ten seconds, because everything is loaded again"
      options:                   # two or more, each with one thing it gains and one it costs
        - name: "On disk"
          gains: "The first screen opens at once after a restart"
          costs: "It takes up space, and old files have to be cleaned up"
        - name: "In memory"
          gains: "Nothing is left behind on the computer"
          costs: "The wait after a restart stays"
      recommend: "On disk"       # one of the names above, as written there
      reason: "People restart the app every morning, and the space it takes is small"
      blocks: ["task-02"]        # tasks that wait for the answer

  tasks:
    - id: "task-01"
      status: "planned"          # planned, in-progress, done, or dropped
      title: "Short title of the task"
      summary: "What the task is, in one or two sentences"
      plain:                     # the same five lines for the task
        title: "A short title"
        does: "What it does"
        why: "Why it is done"
        changes: "What is different once it is done"
        gives: "What it hands to the next task"
      layer: "internal/store"    # the one layer it works in
      what:                      # its to-do items, one line each
        - "First thing to change"
        - "Second thing to change"
      verify: "go test ./internal/store/..."   # how to check it
      depends_on: []             # task ids or decision keys of this order it waits for
      model_tier: "standard"     # deep, standard or light; leave out for the default
      where: "dev-server"        # optional: the node it runs on, by the name the hub lists; leave out when any
    - id: "task-02"
      status: "planned"
      title: "Second task"
      summary: "What it is"
      layer: "cmd/hub"
      what: ["What to change"]
      verify: "go test ./cmd/hub/..."
      depends_on: ["task-01"]
      hold: "Waits for task-01's store"   # optional: why it waits, in words
    - id: "task-03"
      status: "planned"          # when it is done, write the day beside it: completed: "2026-12-22"
      title: "Try it by hand"
      owner: "person"            # only for a task the person does; leave out otherwise
      depends_on: ["task-02"]
```

## How each field shows on the board

- `title` and `summary` are the order card's heading and text; `status` is its column (`draft` and `planned` are in the order column, `in-progress` running, `done` done).
- Each `decisions_needed` entry is a decision card that waits on the person; `blocks` draws a line from it to each task it holds. The person's answer is written back as `answer` under the entry.
- `problem`, `options`, `recommend` and `reason` are what the person decides by, on the card alone, without the code, this file or your conversation. Write them in the person's words: no code names, no paths, no decision or order numbers. `problem` is what is hard now, in one or two sentences, not what you will do. Give each option a short name, one thing it `gains` and one it `costs` instead. Leave out what you do not know rather than make it up: the card says it is not written. While the question waits you can change these lines in the file, or fill in missing ones with `hub_board_propose` (`edit` with `problem`, `options`, `recommend`, `why`); once the person has answered, leave them as they are. If the question changes while the person is reading it, their answer is not taken and they are asked to read it again. An option written as one line, `"On disk — the first screen opens at once"`, is read as a name and what it gains. To raise a decision that belongs to no order, use `hub_board_propose` (`decision`) with the same words; there `reason` is `why`.
- Each task is a task card in the column its `status` says. `summary`, `what`, `verify`, `layer` and `hold` show on the card; `hold` is the reason on the line to what it waits for.
- `plain` is what the person reads first on the Flow screen, on an order and on each task. Write one line each, in words someone who has not seen the code understands: no code names, no paths, no decision or order numbers. The board does not fill a missing line from `summary` or `what`; the screen says it is not written.
- `lane` ties the order to one of the board's lanes. `board.md` lists them in its front matter: `lanes:` with `- {id: new-screens, title: "New screens", summary: "One sentence"}` for each. An order with no lane, or one the board does not list, stands apart from the way to the goal.
- `milestone` puts the order in one milestone of a project that holds its board; its tasks and the cards pointing at it go with it. One order is one milestone: write tasks that go to the next version as a new order. `hub_board_read` lists the milestones. For an order or a card already there use `hub_board_propose` (`milestone`, many at once with `cards`; leave many to the terminal that leads the board, since from another each card asks the person once); a new project or milestone, or ending one, you only propose (`hub_project_propose`). Into a milestone the person has called done, put only finished work (an order with a question the person put off is not finished).
- `goal_need` is `needed`, `not_needed` or `undecided`. Only the person decides it, on the board: leave it `undecided`, never write another value yourself, and say what you think on the order's card instead. The hub refuses it from an agent.
- `owner: "person"` makes a task the person's: it joins what waits on them once nothing before it is open.
- `where` is the node the task runs on, by the name the hub lists it under (`where`, `node`, `piece` or `machine` on a task, or `where`, `node` or `machine` on the order for all its tasks). Write it only when the task must run there; a place not decided yet (`?`, `TBD`) waits for the person while they hold a node. Changing it after the person handed the order to Cover takes the hand back. Cover never publishes an order with a task on one of the person's always-wait nodes.
- `completed` is the day an order or a task was done (`"2026-12-22"`), written when its `status` becomes `done`. The board shows the day only when the file says it.
- `depends_on` draws a relation line to a task or decision of this order. Anything else there (another order's PR, a merge) shows as a block before the task until the task is done.
- `board` puts the order on that board. Also add the order id to that board's `board.md` `orders` list; when the list does not have it, the board still reads the order and shows a note to add it.
- `acceptance` is for you and the person: the board does not draw it, and the work split tells the builder to check it at the end. `model_tier` picks the model a task's session runs on when the hub starts one.

## From draft to a work split

1. Write the file as above with `status: "draft"`. Read the board (`hub_board_read`) to see that it shows the order and its tasks with no unread-file note (the note gives the file, the line and why: put the file right and read the board again); once an order or a task you read, or one listed as changed, has no plain words, it tells you so one time. You can also write them later with `hub_board_propose` (`edit` with `plain`, or with `lane` for an order).
2. Tell the person the draft is ready. Publishing is the person's: they press `Publish` on the board, which changes the order's `status` from `draft` to `planned`. Do not change it yourself, and do not ask the hub to: a lead's publish is refused even while Cover is on. While the person is away with Cover on, Cover may publish a draft you submitted (below) when every condition holds: the person answered every decision it rests on, a task can start now, and its tier allows it (every task in the project's code and docs, none in the person's always-wait folders and none on their always-wait nodes; or the person handed this order to Cover). The board lists beside each draft what it lacks, its tier and Cover's lines. When Cover publishes, you are told five minutes later, and the note says Cover (not the person) published it; merges, work trees, deploys, releases and rights changes still wait for the person. If the person undoes Cover's publish, stop work on that order.

   If you lead the board (the person picked your terminal), also call `hub_board_submit` with the order id once you have read the person's answers to the decisions the order rests on. It tells the hub "this draft is ready and I, the terminal that leads the board, stand behind it": the hub checks you against its own record of the person's pick, reads the file itself and keeps its hash. It publishes nothing. Any later edit of the file, and any answer the person gives after you submitted, needs a new submit; the board lists beside each draft what it still lacks. Your other acts on the board you lead are written at once, except what would get past the person, which becomes a proposal in their Inbox even from you: `unblock` or `block` on a card held for the person (a `person` or `hold` block), `end` on such a card or on a decision not answered yet, `move` of a waiting decision out of `waiting`, and `unlink` of a `blocked_by` that points to the person's task, to an open decision (or an answer that left the card waiting), to a card that itself waits on the person or to a card the board does not have. So is `end` of a card that waits on the person, directly or through the cards before it, while another card waits on it. Putting a `person` block on a card is still written at once. A block read from a handoff is not taken off with `unblock`: change the handoff. Once you have proposed an act on a card, writing that card (a note too) before the person says yes makes the approval fail.
3. To give the tasks to terminals, call `hub_plan_read` for the candidates, ask each one you mean to use about itself (`hub_send` kind ask), then `hub_plan_propose` with `order_path` set to the file: its absolute path, or its path from the vault when the hub knows the vault. The person arranges and runs the plan.
4. A task with `done_when` (what the person asked, one item per thing) is done only when every item is checked with evidence: read its card (`hub_board_read` with `card`) and check each item you finished with `hub_board_check` (the item's number, the evidence, the base the card gives). Items of a task written as the person's are theirs to check.
5. When every task is done, check `acceptance` and each task's `verify`, then set the order's `status` to `done` with the day in `completed`. Whenever your session ends (the person ends the terminal and the hub asks) or the tasks you hold are finished, report each of them with `hub_board_task_report`: `done` with its PR or commit, or `left` with what remains. Report only your own tasks (the ones in a work split sent to you; the terminal that leads the board holds the rest). The hub counts an order Cover published done only when every task is reported done and the order file says `done`. That holds for a task dropped from the plan, taken out of the file or given to the person too: with no report from the terminal that holds it now, the order waits for the person to keep it.
