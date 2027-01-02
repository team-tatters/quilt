---
title: Work split
description: How an agent in a terminal becomes the builder and puts up a plan that splits work across several terminals, and how a person checks it and runs it through Plan, Arrange, Decide and Run.
---

# Work split

Use this to hand a large piece of work to several terminals (on this machine and on connected hubs). You talk not to the default agent but to an **agent in a terminal**. For example, "Let's split this with the work Mac". That terminal becomes the **builder** and puts up a plan, and the work goes out only when a person checks the plan and presses `Run`. The default agent takes part in none of the steps.

## What the builder does

1. It writes an order file (`_order.yaml`) into the project's KB, following the order template the hub carries for agents (`orders` in `hub_docs`). No plugin or skill is needed; a project that uses strata-kit can write the same file with the kit. The plan must point to that order file. If the hub does not know the vault, the hub accepts only an absolute path.
2. It asks the candidate targets about their situation. Candidates are the agent terminals on this machine, then the terminals on connected hubs. Default agents and nodes are not candidates.
3. It puts up the plan with `hub_plan_propose`. Each task has a layer, the files it touches, how to check it, its full text, and a target. The hub only keeps the plan; it sends nothing anywhere.

## What a person does: Plan, Arrange, Decide, Run

When a plan is put up, a `<builder> proposes a work split` notification appears. Press it and the split panel opens. You can also open it from the `work split` group in the command palette (⌘K). The panel has the same frame as the Setup stations, and four steps.

- **Plan** — the plan the builder put up. It shows as a step already done.
- **Arrange** — one column per target, and each task is a card. A column for another hub says whether work goes straight through on that connection, has to be let in by the person there, or cannot be sent. Move a card to another column with its `Move to…`, and the builder rewrites the task to suit that target and puts up a new version. If two tasks touch the same file, an overlap mark appears and Run is blocked. Resolving overlaps and editing the text is the builder's job, so ask the builder in its terminal to rework the plan.
- **Decide** — answer the decisions the builder asked about. When several tasks use one checkout, choose how to run them: one after another (`Run in turn`), or taking turns (`Alternate`). When the builder proposed worktrees, you can also run them side by side (`Use a worktree`). The answers go to the builder and are recorded as the order's decisions. On the right, what changed in the version the builder reworked is shown.
- **Run** — on only when nothing blocks it. Nothing is sent before you press it. When you press it, one handoff per task goes from the builder to the target, and a task that waits on an earlier one goes when that one is done.

After you press Run, the same panel becomes a progress panel. It shows each task's result and how far the task has got: in the mailbox, working, waiting for the person there, blocked, or done. `Stop the rest` sends nothing more. When everything is done, the bundle of results goes to the builder once, and an `A work split is done` notification appears.

## Good to know

- A task going to a terminal on another hub goes straight through or waits for a person in that side's Inbox, depending on the connection and on whether that terminal is open to other hubs ([Handing off work and connecting hubs](handoffs.md)).
- A plan needs an order. If the hub cannot find or read the order file, it refuses and points the builder to the order template (`orders` in `hub_docs`).
- When the order's tasks carry a `model_tier`, the hub reads it and the plan shows each task's tier and model: deep is opus, and standard and light are sonnet. With none written it shows `No tier written`; with a value the hub does not know, `Tier not known` and why. A terminal runs on its person's Claude settings, so its model is not changed. The plan says `Runs on that terminal’s model`, and the handoff's first line says the tier, such as `tier: standard (sonnet)`. To see what splitting by tier saved, compare each model's tokens and turns in Usage under `each model, the last 30 days`.
- Only a person can move tasks, answer decisions, choose the checkout method, cancel and press Run. With an agent's token they are refused.
