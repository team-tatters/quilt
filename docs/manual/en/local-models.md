---
title: Local models
description: The list of model servers takes LM Studio and Ollama on this computer, a team's SGLang server and OpenAI-compatible addresses. Agent nodes, the default agent and flows can work with their models. Loading and unloading models, and the tab for asking one directly.
---

# Local models

Inside Quilt you can use LM Studio or Ollama on the computer the hub runs on. You can also use a team's SGLang server whose address you know, and any OpenAI-compatible server. These are not nodes but **addresses of models**, and they are in one list in `Settings › Agents and models › Model servers`. Agent nodes and the default agent work with a server's models instead of an account, and the helper model and a flow's `ask` step can choose them too. What you send to a model on this computer does not leave this computer.

Quilt does not download models. You fetch them in LM Studio or Ollama. Quilt loads and unloads them only from the model server screen below, after you have seen the command and allowed it.

## The list of model servers

`Settings › Agents and models › Model servers` has two groups.

- **Found on this computer.** The LM Studio, Ollama and SGLang the hub found at their usual places on this computer. If there are none, it says you do not need one. One that is installed but not running is shown that way.
- **Addresses added.** `Add an address` adds an address that answers the way OpenAI does (a team inference server, or a server on another computer). Type the address and a name and press `Check`. The hub really asks that address, and shows whether it answers and its list of models. Only after that can you press `Add`. Each of these gets its own message: no answer, an untrusted https certificate, a key it asks for, a key it refused, and not being OpenAI-compatible. A key the server needs is kept in the hub's credential store and never shown again.

Each line shows whether the server answers (answers or does not answer), how many models it has, and **who uses it** (the default agent, the helper model, an agent on a node, or a flow). If a server is off, the line says what its users do then (use the agent's own account, use another provider, or fail until changed). If you try to remove an address something uses, you are told first and asked `Remove it all the same` or `Keep it`. This list does not start a server or load or unload a model.

**From a container.** When a container on a computer's screen looks like a model server, `Add to models` opens this list's add form with its address. Pressing `Add to models` does not add the server by itself; a person presses `Add` after checking.

A server you set up earlier as a model server node keeps working. Below in this chapter, "model server node" means a server set up that way.


## Choosing a model server for an agent node

When you add an agent node, pick where its model runs under `where the model runs` in **Choose**.

| Choice | Meaning |
|---|---|
| The agent's own account | The agent's account (the default) |
| A model server node | That server's models. Only a loaded model can be picked |
| A server that is not a node yet | Picking it makes a model server node along with the agent node |
| hub.json provider | A provider in the hub's settings |
| Other address… | A server at another address |

When you pick a model, the hub checks once which request shapes the server answers in. Claude Code needs the Anthropic shape, Codex the OpenAI Responses shape and Antigravity the Gemini shape; an agent whose shape is missing is turned off with the reason. LM Studio does not offer the Gemini shape, so Antigravity is off there. The check's result stays when the hub starts again.

When the node wakes and the server is off or has no model, the node's sessions do not start and say why, for example `node dev is not started: model server lm: LM Studio is installed but not running on <machine>`.

## Choosing a model server for a default agent

In `Settings › Agents and models › Default agent`, the Claude Code and Codex fields have `where the model runs`. Choose one of the agent's own account, a model server, or a hub.json provider. You can choose a model server node even while its server is off, and the node's line shows the server's current state. A server that is not a node yet appears as a line you cannot pick.

The hub reads this value when it starts, so after a change restart the hub with `save and restart the hub`. From then on the hub looks for the server every time the default agent starts. When the server is off, the default agent does not start and says why, like `claude.main is not started: …`.

## The model server screen

This is the screen of a server set up as a model server node.

- **At the top.** The server's state and address, and the agent nodes and flows that use it.
- **The models.** For each model, whether it is loaded and its context length, and the agents the last check turned on. A loaded model has `Ask` and `Unload…`; one that is not loaded has `Load…`. Beside LM Studio's `Load…` is a context length field; left empty, LM Studio chooses.
- **Start server….** Shown when the server is off.

`Load…`, `Unload…` and `Start server…` first show the command the hub would run on this machine, with the full path of the program, for example `/Users/<you>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`. Only `Run it` runs exactly that line, once. The outcome and the output stay in place, and the table is read again. `Cancel` runs nothing. A large model can take a few minutes to load (five at most).

Claude Code expects a model to have a certain context length. If Claude Code uses this node and the context length you choose is shorter than that, a warning under the command says a long session can run over before it is compacted.

An SGLang node, and a server on another machine, show their state only and have no commands: the hub runs commands on its own machine only.

## Asking a model directly

`Ask` on the model server screen, or `Ask <model>…` on the LM Studio app row in the Terminals panel, opens an ask tab in the work area. Write a prompt and send it with `⌘ Enter` (`Ctrl+Enter` on Windows and Linux). Under the answer are the time it took and the tokens, and what the model thought is folded away under `Thinking`. Switch the model at the top of the tab, and ask the server again with `Refresh`.

The conversation stays only while the tab is open and is saved nowhere. A model that is not loaded cannot be picked and is marked `Load it first`. When the server has a model server node, `Load it on its model server…` goes to that screen.

## Asking from a flow

The `ask` step in the work group of a [flow](flows.md) makes a prompt from the earlier steps' text, sends it to a model, and passes the answer on to the next step. That model can be a model server node's model, Claude or Codex (account or provider), or Antigravity (provider). When the server is off or the model is not loaded, the step fails with the reason.

## Who can do what

Asking a model, checking a server, and loading, unloading or starting one are for the person on this machine only (the operator token or a paired console). Agents cannot, and a connected hub only sees this machine's model servers. Usage through a model server node is counted apart as `provider:<piece name>`.
