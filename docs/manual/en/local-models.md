---
title: Local models
description: Keeping this machine's LM Studio or Ollama, or a team's SGLang server, as a model server node, so agent nodes, default agents and flows work with its models. Loading and unloading models, and the tab that asks one directly.
---

# Local models

You can use LM Studio or Ollama on the machine the hub runs on, or a team's SGLang server whose address you know, from inside Quilt. Keep one server as a **model server node**, and agent nodes and default agents work with that server's models instead of an account, and a flow's `ask` step asks them. What you send to this machine's models does not leave this machine.

Quilt does not download models. Get them in LM Studio or Ollama first; loading and unloading happen on the model server screen below, only after you have seen the command and allowed it.

## Adding a model server node

1. Open Add a node with `+` on the sidebar's Nodes line and pick `Model server` in **Find**.
2. Pick the server in **Choose**. The LM Studio and Ollama the hub found on this machine are listed with their state. For SGLang, write the server's address.
3. Look over **Changes** and apply.

`Add as Model Server…` in the menu of the sidebar's LM Studio app row opens the same place. A model server node has no session and no folder, and is never woken or put to sleep. In the sidebar it shows `model server` instead of a state.

## Choosing it for an agent node

When you add an agent node, pick where its model runs under `where the model runs` in **Choose**.

| Choice | Meaning |
|---|---|
| The agent's own account | The agent's account (the default) |
| A model server node | That server's models. Only a loaded model can be picked |
| A server that is not a node yet | Picking it makes a model server node along with the agent node |
| hub.json provider | A provider in the hub's settings |
| Other address… | A server at another address |

When you pick a model, the hub checks once which request shapes the server answers in. Claude Code needs the Anthropic shape, Codex the OpenAI Responses shape and Antigravity the Gemini shape; an agent whose shape is missing is turned off with the reason. LM Studio does not offer the Gemini shape, so Antigravity is off there. The check's result stays when the hub starts again.

When the node wakes and the server is off or has no model, the node's sessions do not start and say why, for example `piece dev is not started: model server lm: LM Studio is installed but not running on <machine>`.

## Choosing it for a default agent

The Claude Code and Codex parts of `<appliqué> settings › Default agent` have `where the model runs`. Pick the agent's own account, a model server node or a hub.json provider. A model server node can be picked even while its server is off, and its line shows the state now. A server that is not a node yet is shown off: add it as a model server node in Add a node first.

The hub reads this value when it starts, so after a change restart the hub with `save and restart the hub`. From then on the hub looks for the server every time the default agent starts. When the server is off, the default agent does not start and says why, like `claude.main is not started: …`.

## The model server screen

Click a model server node in the sidebar to open it.

- **At the top.** The server's state and address, and the agent nodes and flows that use it.
- **The models.** For each model, whether it is loaded and its context length, and the agents the last check turned on. A loaded model has `Ask` and `Unload…`; one that is not loaded has `Load…`. Beside LM Studio's `Load…` is a context length field; left empty, LM Studio chooses.
- **Start server….** Shown when the server is off.

`Load…`, `Unload…` and `Start server…` first show the command the hub would run on this machine, with the full path of the program, for example `/Users/<you>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`. Only `Run it` runs exactly that line, once; the outcome and the output stay where they are, and the table is read again. `Cancel` runs nothing. A large model can take a few minutes to load (five at most).

When a Claude Code uses this node and the context length chosen is shorter than the context Claude Code takes the model to have, a warning under the command says a long session can run over before it is compacted.

An SGLang node, and a server on another machine, show their state only and have no commands: the hub runs commands on its own machine only.

## Asking a model directly

`Ask` on the model server screen, or `Ask <model>…` on the sidebar's LM Studio app row, opens an ask tab in the work area. Write a prompt and send it with `⌘ Enter`; under the answer come the time it took and the tokens, and what the model thought is folded apart under `Thinking`. Switch the model at the top of the tab, and ask the server again with `Refresh`.

The conversation stays only while the tab is open and is saved nowhere. A model that is not loaded is off with `Load it first`; when the server has a model server node, `Load it on its model server…` goes to that screen.

## Asking from a flow

The `ask` step in the work group of a [flow](flows.md) sends a prompt made from the earlier steps' text to a model server node's model, or to Claude or Codex (account or provider) or Antigravity (provider), and passes the answer on to the next step. When the server is off or the model is not loaded, the step fails with the reason.

## Who can do what

Asking a model, checking a server, and loading, unloading or starting one are for the person on this machine only (the operator token or a paired console). Agents cannot, and a connected hub only sees this machine's model servers. Usage through a model server node is counted apart as `provider:<piece name>`.
