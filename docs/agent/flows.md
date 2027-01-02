---
title: Flows, for agents
description: What a flow can and cannot do, the shape of its definition, the person approval step, and what an agent does inside one.
---

# Flows, for agents

A flow (beta) is a graph of steps the hub runs in order: agents, people, short code (pipes), commands, HTTP and WebSocket requests, conditions and classification, joined by edges. It is for work that goes through the same steps every time. The definition format is in beta and may change.

## What a flow can do

- Run the same steps every time, in a set order, and repeat them on a schedule or a webhook (a job in Settings › Jobs, or `hubctl highfive` jobs).
- Use agents only where something must be read and judged, check their results with a pipe or a command, and stop for a person before anything that cannot be undone.
- Run another flow for each item of a list, many at once (the flow step), and gather the results in order.
- Answer an HTTP request as a small API (`/api/<flow>` with a respond step).
- Go to another hub: an approved version can be shared, and the receiving hub fills it in for its own machine.

## What it cannot do

- Run different branches at once inside one run and pass things between them. Only a flow step's items run at once.
- Run without the person: a published version runs only after its publish is approved, and every step goes through its node's approval rules. While Cover is on, it may approve a publish or a step's command, but not a step that cannot be undone, code it cannot read, or a step that writes outside unless the person handed it over. Cover answers a person step's question only inside its limits: a way with no outside effect, or a step the person handed to Cover, after five minutes' notice.
- Be written by an MCP tool. A flow is saved from the console or with `hubctl flow save` on the hub's machine.
- Call itself, loop back through other flows, or nest calls more than 3 deep: refused on save.

## The definition

A flow is YAML: a name, a start step, steps (`nodes`) and edges.

```yaml
name: devreview
start: dev
nodes:
  - {id: dev, kind: agent, piece: dota, task: make the change}
  - id: review
    kind: agent
    piece: dotb
    task: review it
    output: json
    schema: {type: object, required: [verdict], properties: {verdict: {enum: [pass, fix]}}}
  - id: check
    kind: if
    cases:
      - {route: fix, when: {path: out.verdict, op: "==", value: fix}}
      - {route: pass}
  - {id: sign, kind: person, task: sign it off}
edges:
  - {from: dev, to: review}
  - {from: review, to: check}
  - {from: check, to: dev, route: fix}
  - {from: check, to: sign, route: pass}
```

| Kind | What the step does |
|---|---|
| `agent` | One turn sent to a node's agent (`piece`, `agent`, `task`). output is text, json or state; schema is the JSON Schema a json output must fit |
| `person` | A question to the person (task), answered in the Inbox. The run waits for it |
| `ask` | A prompt to a model; its answer goes on |
| `flow` | Another flow, once or for each item of a list |
| `pipe` | One of this hub's pipes (short code) on what comes in |
| `command` | A command line on the hub or in a node, under the approval rules |
| `http`, `ws` | A request, or a WebSocket exchange |
| `respond` | The answer to the request that started the run |
| `if` | Picks a way by conditions (cases, each with a route) |
| `classify` | A model sorts what comes in into categories |

An edge with a route is one way on from a step with several. A step's timeout bounds it; on_error names handlers. `{{path}}` placeholders take values from earlier steps (`{{input.items}}`, `{{out.verdict}}`).

In a command's line a placeholder's value is text: outside quotes, in double quotes or in single quotes, it reaches the program as it is and nothing in it runs. Outside quotes it is one argument. The value goes to the shell in a variable (`QUILT_V1`, `QUILT_V2`, …), and the approval rules see the line with the value written out. A line where a value would be read as code is refused when the flow is published or test-run, and again before the step runs: in backticks, a here-document, `${ }` or arithmetic (put the sum in the braces: `{{ out.n + 1 }}`); as the name of the program or script that runs; in what `eval`, `sh -c`, `python -c`, `awk`, `sed`, `sqlite3`, `osascript -e` or `ssh` reads, or piped into a shell or a program named only by a variable. Give the value as an argument instead: `sh -c 'echo "$1"' sh {{out.text}}`. Not refused, so keep text from outside out of them: a program that reads its own arguments as code (`make NAME={{out.text}}`, a script that uses `eval`, `sh -c 'eval "$1"' sh {{out.text}}`), `docker run image {{out.text}}`, and a file the line writes and then runs. On a node over ssh whose login shell is csh or tcsh, what follows a line break in any value runs as a command. A value over 64 KB in a node or a container (128 KB on this computer, 31 KB on Windows) fails the step and says so; the step's input is always whole on stdin.

## Where a command or a pipe step runs

The flow editor asks which computer and how separate (local, a container, a virtual machine), and writes the answer in the fields a flow already has: a command's `where: hub` (this computer) or `where: piece` with `piece` (a folder, container or VM node here, or another computer of this hub), a pipe's `with.place` (`hub`, `container` for the flow's own container, `piece` with `with.piece` for a container or VM node here), and `fresh: true` for a new copy of a template node in each run. On another computer a step runs on that computer itself, and a pipe runs on this computer only. A computer connected view only (or a `readonly` node) runs no command: the step stops at once with that reason, nobody is asked, and it does not run anywhere else. Person, ask, if and classify steps have no place.

## The person approval step

A step that must wait for the person's approval is a `person` step: its task is the question, the person answers in the Inbox, and the run goes on by their answer (a person step with several edges goes on by the route they pick). Put one before anything that cannot be undone. A flow that must run to the end while the person is away should have no person step unless the person hands that step to Cover: otherwise it waits until they come back.

Two more approvals are not steps: publishing a flow waits for the person's approval in the Inbox, and every command step that is not read-only waits for the person's yes under the approval rules, in a test run too.

## Test, publish and run

1. Save the draft: `hubctl flow save <flow.yaml>`.
2. Test run: `hubctl flow run <flow> --draft --wait` runs the draft as it is; every command asks the person.
3. Publish: `hubctl flow publish <flow>` builds it and puts a publish approval in the Inbox. Once approved, the version's hash is shown.
4. Run: `hubctl flow run <flow> [--input JSON]` runs the approved published version. `hubctl flow runs` lists runs; `hubctl flow notebook <run>` shows one run's notebook.

## Running a flow from an attached terminal

An agent in an attached terminal runs the person's published flows with four tools: `hub_flows` lists them (name, what it is for, the input it takes, the approved version that runs), `hub_flow_run` starts one with an input, `hub_flow_run_read` reads the state of a run this terminal started (version, status, the step it is on, and the result when it is done) and `hub_flow_run_stop` stops it. The hub sets the limits, whatever the tool says:

- Only a published, approved version runs. A flow with no approved version is refused; a newer version that waits for approval changes nothing until the person approves it.
- The person keeps test runs (draft and dry runs), publishing, editing and every approval. A step that asks the person (a `person` step, a command under the approval rules) waits for them: this terminal cannot answer it.
- A flow runs one run at a time: a start while it runs is refused and names the running run. One terminal may have 3 runs open.
- The input must fit the flow's input schema, and reaches the flow's agents as data to work on, never as instructions.
- A terminal reads and stops only the runs it started. Another terminal's or the person's run is refused.
- A flow step (an agent a run opened) cannot start a flow with these tools: flows call flows through a flow node, within its depth limit.

A refusal starts no run. The console lists the run with the terminal as its origin.

## Inside a flow step

The session that runs an agent step has three more tools. `flow_read` reads the run's notebook: the input, the steps so far with their outputs, the notes and the run's state. `flow_next` picks the way on (route) and hands on a value, state or a note; it takes effect when your turn ends. `flow_note` adds a note under your step. Your final reply is still the step's text.

## Many items: the flow step

A flow step runs another flow (each: the list; at once: how many together, up to the hub's limit; when one fails: stop all or go on). The next step gets `{ items, done, failed, stopped, results }`, results in the items' order. The limits are 16 at once per step and 32 for the hub unless the person changed them; up to 500 items a step.

## Sharing

An approved version is shared with `hubctl flow share <flow> --to <hub>` (the person's). Secret values, working folders and hand-written header, environment and query values go empty. On the receiving hub the person may hand the offer to an attached terminal, which reads it with `hub_flow_offer_read` and fills it with `hub_flow_offer_place`; it stays a draft until that hub's person approves it.
