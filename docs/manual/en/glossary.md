---
title: Glossary
description: What the words used in Quilt mean. Hub, node, default agent, terminal bridge, HighFive and so on.
---

# Glossary

Quilt gathers the places where agents work (nodes) under one hub on each computer, and connects hubs to each other. Each term below is the word you see on an English screen; in another language the settings, the setup wizard and many other screen names are shown in the screen's language.

| Term | Meaning |
|---|---|
| hub | The background service on a device, together with its nodes and its default agent. It starts agent sessions, hands off work, keeps records, and connects to other hubs. On screen each hub is a row in the Hubs panel, its default agent is on the Agents tab of the hub screen, and its nodes are grouped by hub in the Nodes panel. One hub runs on each computer, and several hubs on one computer also work |
| node | A computer the hub runs commands on or watches. It is described by place, connection and permission. On screen, the list of nodes is Nodes |
| computer | A row of the node list. Each hub has one `This computer`, which cannot be deleted; any other computer shows `connected` or `not connected` |
| place · connection · permission | The three words for a computer: where it is, how the hub reaches it, and how far an agent may go there |
| places to run | Where an agent works apart from everything else inside a computer: a folder, a container, a virtual machine |
| default agent | The hub's own session rather than a node's (`claude.main`, `codex.main`, `antigravity.main`). It receives work and starts on the first message, not with the hub. On screen it has a name such as `claude-1` |
| session | An agent session (Claude Code, Codex or Antigravity run by the hub), a shell session (a turn is a command and the output is the answer), or a conversation a person uses in a terminal |
| console | The app for seeing and working with the hub. The Mac and Linux app, the phone app and the browser have the same screens |
| device | A screen for seeing and working with the hub from elsewhere: a phone, or a PC running only the app with no hub. It attaches with a connection code |
| Inbox | Where everything that needs a person's hand gathers: approvals, questions, proposals, work handed to you, and notices |
| approval | A person allowing or refusing what an agent wants to do. It waits in the Inbox |
| Approval rules | The table of rules that sets allow, ask or deny for each agent call |
| handoff | A session handing work to another session. The receiver closes it with a result. Together with send and ask, it is one of the three ways to pass work |
| terminal bridge | Where an agent a person started in a terminal is attached to the hub (`term.<folder>`). Requests pass through the terminal bridge; the agent in that terminal is what reads and answers them |
| quilt-term | The keeper process that holds the terminals in the app. It keeps terminals running when the app or the hub restarts |
| HighFive | The hub's mode that answers approvals and questions for you while you are away, within the scope, freedom and time you set |
| Jobs | Sending a prompt or running a flow on a set schedule or webhook |
| Flows | A graph that joins agents, people, code and requests as steps (Beta). An approved version can be shared with connected hubs |
| work split | A plan in which an agent in a terminal (the builder) splits work across several terminals. It goes out only when a person checks it and presses Run |
| builder | The agent in a terminal that proposes a work split plan |
| Terminal continuity | Moving an agent whose conversation is full into a new conversation, together with a handoff file. For terminals, the move comes as a proposal, and a person or HighFive decides on it |
| New hub mail | The hub typing one line into an idle terminal to let it know there is mail in its mailbox (the mail nudge) |
| collection | A collection of documents in Documents. Either a folder you point at or files you upload |
| Helper model | The model that drafts flows, HighFive guidance and Explain. It decides nothing |
| Model servers | The addresses of models. The LM Studio, Ollama and SGLang found on this computer and the OpenAI-compatible addresses you added are in one list in `Settings › Agents and models › Model servers`. They are not nodes ([Local models](local-models.md)) |
| Basic features | Documents and artifacts. Where boards, mock-ups and search keep their files. Basic features are not nodes. On the phone, `Settings › Basic features`; on other screens, the rail's Documents and Artifacts |
| Skills and plugins | The plugins, marketplaces and skills agents have installed. Only a person applies changes; agents only propose |
| connection code | A one-time code that connects a device or a hub. It can be used only once, within 10 minutes |
| connection card | The card that shows a connected hub and the permissions in each direction. It is in `Settings › Devices and other hubs › Other hubs` |
| Everything both ways | A hub connection where each side opens the other's screens and terminals, and work sent runs at once |
| Only send work | A hub connection where each side only passes work, and that work waits until the other side lets it in |
| View only | A permission: only the other side's state and lists come, and no command runs and no terminal opens. A server that connects from its side can have View only |
| hubctl | The command for working with the hub from a terminal |
| `~/.quilt` | The hub's home folder, holding the settings, tokens and records the hub uses |
