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
  status: "draft"                # always start as draft; the person publishes it

  acceptance:                    # what must be true when the order is done
    - "A sentence the person can check"

  decisions_needed:              # leave the list empty when nothing waits on the person
    - key: "which-store"
      question: "Keep the cache in memory or on disk?"
      blocks: ["task-02"]        # tasks that wait for the answer

  tasks:
    - id: "task-01"
      status: "planned"          # planned, in-progress, done, or dropped
      title: "Short title of the task"
      summary: "What the task is, in one or two sentences"
      layer: "internal/store"    # the one layer it works in
      what:                      # its to-do items, one line each
        - "First thing to change"
        - "Second thing to change"
      verify: "go test ./internal/store/..."   # how to check it
      depends_on: []             # task ids or decision keys of this order it waits for
      model_tier: "standard"     # deep, standard or light; leave out for the default
    - id: "task-02"
      status: "planned"
      title: "Second task"
      summary: "What it is"
      layer: "cmd/hub"
      what: ["What to change"]
      verify: "go test ./cmd/hub/..."
      depends_on: ["task-01"]
      hold: "Waits for task-01's store"   # optional: why it waits, in words
```

## How each field shows on the board

- `title` and `summary` are the order card's heading and text; `status` is its column (`draft` and `planned` are in the order column, `in-progress` running, `done` done).
- Each `decisions_needed` entry is a decision card that waits on the person; `blocks` draws a line from it to each task it holds. The person's answer is written back as `answer` under the entry.
- Each task is a task card in the column its `status` says. `summary`, `what`, `verify`, `layer` and `hold` show on the card; `hold` is the reason on the line to what it waits for.
- `depends_on` draws a relation line to a task or decision of this order. Anything else there (another order's PR, a merge) shows as a block before the task until the task is done.
- `board` puts the order on that board. Also add the order id to that board's `board.md` `orders` list; when the list does not have it, the board still reads the order and shows a note to add it.
- `acceptance` is for you and the person: the board does not draw it, and the work split tells the builder to check it at the end. `model_tier` picks the model a task's session runs on when the hub starts one.

## From draft to a work split

1. Write the file as above with `status: "draft"`. Read the board (`hub_board_read`) to see that it shows the order and its tasks with no unread-file note.
2. Tell the person the draft is ready. Publishing is the person's: they press `Publish` on the board, which changes the order's `status` from `draft` to `planned`. Do not change it yourself.
3. To give the tasks to terminals, call `hub_plan_read` for the candidates, ask each one you mean to use about itself (`hub_send` kind ask), then `hub_plan_propose` with `order_path` set to the file: its absolute path, or its path from the vault when the hub knows the vault. The person arranges and runs the plan.
4. When every task is done, check `acceptance` and each task's `verify`, then set the order's `status` to `done`.
