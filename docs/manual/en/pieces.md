---
title: Nodes
description: A node is a computer. Place, connection and permission, this computer and the places to run inside it, the five steps of Add a node, the node screen, handing work to a shell node, and view-only computers.
---

# Nodes

A node is a **computer** the hub runs commands on or watches. The node list holds computers only. Documents and artifacts became basic features of the hub, now set in the rail's Documents and Artifacts screens (on the phone, `Settings › Basic features`). Model servers became addresses of models, now in `Settings › Agents and models › Model servers`. The screens you use every day are the rail's Documents and Artifacts. Nothing you could do before is gone. When an agent in a node does anything beyond reading, the [approval rules](gate-policy.md) allow it, block it, or hold it for a person in the Inbox.

## The three words for a computer

Every computer shows its place, connection and permission, at the head of its screen and in its row of the node list.

- **Place** is where the computer is: `This computer` (the one the hub runs on), `Other computer` (a server at home or at work, another Mac or PC), or `Cloud`.
- **Connection** is how the hub reaches it: `Direct` (the computer the hub runs on), SSH (the hub signs in to it), or `Connects from its side` (it connects to the hub, so no port opens on it).
- **Permission** is how far an agent may go there. With `View only`, only its state and lists come, and no command or terminal opens. With `Run after approval`, commands that read run at once, and commands that change something wait for you. With `Run at once`, commands run without asking, and only those on a set list wait for you, such as forced deletion, disks and power.

What turns on and off shows `on` and `off`; a computer that connects shows `connected` or `not connected`, with when it was last seen. A computer that connects is never called "stopped". Add a node cannot add a cloud server as such yet: `Cloud` is off there. Add one as another computer for now.

The files that store nodes keep their kinds and fields. The hub works out place, connection and permission from the definition you already have and tells the screen, so nodes you made earlier show as they did before. With an older hub that does not send those three, the screen looks as it did.

## This computer

`This computer` is one per hub, always on top of the node list, and cannot be deleted. A computer of another hub is not called "this computer"; it is called by that hub's name or alias. The screen of this computer shows its place, connection and permission, and the places to run and the containers inside it.

## Places to run inside a computer

Inside a computer are the places where agents work apart from everything else. In the node list they are under the computer, and the computer's screen lists those Quilt made under `Places to run`.

| Place | What it is | What it needs |
|---|---|---|
| Folder | A folder on this computer. Starts at once and shares this computer | Nothing (shell sessions use tmux) |
| Container | An isolated Linux environment with a browser and a desktop | Docker Desktop on a Mac, Docker on Linux |
| Virtual machine | A whole Linux computer. The strongest isolation, and the slowest to wake | QEMU on a Mac, KVM and QEMU on Linux |

When you pick, a place this computer cannot run appears as off, with the reason and how to get ready (`Settings › Install, update and backup`, or `hub image`). What works on each operating system is in the table of [Install, update, roll back](install.md).

**Containers that were already there.** Containers Quilt did not make are listed too, under `Containers on it` on the computer's screen, with name, image, on or off, and the number of GPUs if they use any. The ones Quilt made carry `made by Quilt`. Quilt reads the containers with read-only commands when you open the screen and when you press `Read again`, never in a loop. For a computer that connects from its side you see the list it last sent, and when. When a read fails, the screen says which of these is the reason: Docker is not installed there, the account Quilt uses may not read it (docker group), Docker does not answer, the hub does not reach that computer, or that computer's approval rules refuse the read.

Each container has a `Log` that reads its log. That is reading only. Quilt does not create, stop or delete a container. Running a command inside a container follows that computer's permission and approval rules, and you cannot run one on a view-only computer. When a container looks like a model server, `Add to models` opens the add form of `Settings › Agents and models › Model servers` with its address; a person confirms before it is added ([Local models](local-models.md)).

An agent or a flow can run a command in a container that was already there. The agent names the container when it asks the hub to run the command, and a flow's command step names it in the flow file. The command waits for your approval. There is no button for this on the screen yet, and a view-only computer runs no command in its containers.

## Adding a node

1. Open it from `Add a node` in the rail's Nodes panel, `Add a node` in the command palette (⌘K), or the Add a node station of `Settings › Setup`.
2. There are five steps: **Where it is**, **How**, **Install run shell**, **How far** and **Check**. On the right you see what is added and **what stays on that computer**. `Next` goes on once the step is filled in.
   - **Where it is** — `This computer` (a folder, a container or a virtual machine on the computer the hub runs on), `Another computer`, or `Cloud` (off for now). You write the node's name here too. The field already holds a free name; click the field and what you type replaces it. With more than one hub, you also choose which hub the node is added to.
   - **How** — on this computer: a folder (the fastest; it shares this computer), a container (apart from this computer; needs Docker), a virtual machine (the strongest isolation; takes a while to start). On another computer: `SSH sign-in` (the hub signs in to that computer) or `It connects from its side` (good for a server behind a firewall; one command runs on that computer). With `SSH sign-in`, press `Try this address`: only an address the hub reached goes on. With `It connects from its side`, tick `Send only — it sends its state and lists, and runs nothing` for a view-only computer. You choose the agents here too.
   - **Install run shell** — only for `It connects from its side`. `Make the install line` saves the node and gives one line to paste on that computer. The other ways have nothing to install.
   - **How far** — `View only`, `Run after approval` or `Run at once`. View only is for a computer that connects from its side and was set to send only. A place the hub makes on this computer runs what you allow, so you choose one of the other two. `Run at once` is the same as setting the node's `console commands` to send at once (below).
   - **Check** — lists the settings that will change, and the `Apply` button makes the node. For a computer that connects from its side, it shows how far the install got, and you press `Save how far and finish`.
3. Fill in only the fields the chosen way needs: a folder or address, how to sign in. You pick the folder from the list that 'Choose…' opens. That list is the hub computer's own, so from a phone or another computer you still pick a folder on the hub computer.
4. A choice that cannot be made is off, with the reason in one line. What it needs (Docker, say) is shown once below.
5. Once the node is made, `Undo` takes it out again.

On a phone or in a narrow window, the same questions are on one page. Press `Review changes` to see the settings that will change, then `Apply`. On a phone you can add only another computer; add this one at the computer.

What stays on that computer differs by choice. A folder leaves nothing new. A container or a virtual machine leaves a container made from Quilt's image, or a virtual machine's disk, on this computer. SSH sign-in with a password leaves one line, the hub's key, in `~/.ssh/authorized_keys` there (so the next sign-in needs no password); sign-in with a key file leaves nothing. `It connects from its side` runs the connection program `quilt-piece` there; with view only it runs in send-only mode and sends what the computer is made of and records such as network connections, sign-ins and privilege changes.

A model server and an artifact host are not computers, so they are not choices in Add a node. The links `Model server` and `Artifact host` under the choices open the form for each.

Sleep, model and ports are left at their defaults; change them later in the Settings tab of the node's screen (for a computer, also its `Place · connection · permission` tab and `…` menu). Where this chapter says the node's Settings tab, on the phone it is the node's card in `Settings › Environments › Nodes`. In a terminal, `hubctl piece add <name> --folder <folder>` makes a folder node.

## Where things moved

- **Documents (KB)** — the rail's Documents screen (on the phone, `Settings › Basic features › Documents`). It holds the document folder, its history, and the optional working rules (strata-kit). You need not make a document folder in advance: the first time a board is made, Quilt asks you once, right then ([Documents and KB search](documents.md)).
- **Artifacts** — the rail's Artifacts screen (on the phone, `Settings › Basic features › Artifacts`). It sets where to keep them and where they can be seen. The first time you publish a mock-up or an artifact you are asked where to keep them, once, on the spot. See 'Keeping artifacts: Artifact host' below.
- **Model servers** — `Settings › Agents and models › Model servers` ([Local models](local-models.md)).
- **Remote computers** — these are `Other computer`. **Read-only** is not a kind but a permission: another computer whose permission is `View only` (below).

## Node templates

A node template (on some screens, a job) is a role you put into a node. It is one pack holding skills, connectors (MCP servers), a role and instructions, and approval rules; the default list is Claude's 22 public job templates (engineering and the like). The pack is fetched from Quilt's releases when you pick the job.

- **Putting one in.** When you add a Local folder, Container or Virtual machine, the **How** step has a `job` picker (on a phone or in a narrow window it is on the one page). Once you pick a job, what it brings in shows right away: how many skills and MCP servers, and anything that runs commands. When you apply, Quilt saves the node and puts the job in before the node wakes. Codex and Antigravity get only the role and instructions. What runs commands (hooks, executables, MCP servers that run as a command) goes in only when you turn on `Put what runs commands too`. A Local folder node takes the job in that folder's `.claude`; your own `~/.claude` and `~/.codex` are left alone.
- **A node already there.** The Settings tab of the node's screen has a job line: `Put a job…` and `Change…` put one in or change it, `Remove` takes it out. The change reaches the node on its next wake.
- **Tending the list.** The `Node jobs` section in `Settings › Node sets and kinds` (on the phone, `Settings › Environments`) shows the templates your nodes use. `Manage templates…` there opens the `Node templates` window with the whole list. It has a search, `Add…`, `Use another list…` (an https address or a file) and `Check for a new version`, and `Edit…` and `Remove` on each template. It also has `Polish with the helper…` (the helper model suggests changes only to the name and description, and you check them) and `Make…` (makes a template of plugins and skills this Mac's Claude has installed). Another list or a new version first shows what would be added, taken away and changed, and changes the list only when you press `Use this list`. Taking a job off the list leaves the nodes that already have it as they are.

In a terminal, `hubctl templates` works on the same list (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` and `polish` only print what would change; add `--yes` to change it.

## Each agent's account

Each agent of a node can reach its account its own way. In the **How** step of Add a node and in the Settings tab of the node's screen, `account of each agent` is under `where the model runs`, one block per agent:

| Choice | Meaning |
|---|---|
| the node's way | What the node uses: the agent's own account, or the server or provider the node is on (the default) |
| on `<name>` | That model server or hub provider, for this agent only |

So in one node Claude can run on its subscription while Codex runs on LM Studio.

Claude Code in a container, a virtual machine or another computer takes a subscription token, which you put into the node (below). Codex takes no subscription token, so you log in inside the node (`codex login --device-auth` needs no pasting). Antigravity runs in a node as Gemini CLI on a model provider with a Google address, not on your Google account. Quilt adds no path that bills an API key.

A token file set up in an earlier version is not read any more. The node's settings say so beside the agent: put the token into the node once, then press `Take it out`. The file stays until you delete it.

## Putting a subscription token into a node

Some nodes cannot open a browser for an agent's own sign-in: container, microVM and remote nodes, and the fresh copies a flow makes of a template node for each run. For Claude Code in such a node, you make a subscription token yourself and type it in when you create the node or in its settings. The hub writes it once into that node and keeps nothing on its own side. You do not need to open the node's console.

1. **Make the token on your own machine.** In a terminal on a machine where you can sign in through a browser, run `claude setup-token` and sign in with your own account on Anthropic's sign-in screen. It prints a token that lasts about a year.
2. **Put it into the node.** The `Subscription token` field appears when the agent is Claude and uses its own subscription. When you create the node, paste the token there. Later, paste it in the node's settings and press `Put into the node`; it goes in at once, apart from `Save`. For a computer that connects from its side, put the token in after it has connected. The hub writes it once inside the node (the container, microVM or remote machine), readable only there, and does not keep it in `hub.json`, its state folder, logs or events. The node's Claude reads its own copy each time it starts. The token is never shown again.
3. **When it is missing.** If the node is rebuilt or the token expires, the node's settings show `no token` beside the agent. Make a new one and put it in through the same field.

A flow's fresh copy is a clone of its template node, so the token goes along with the copy: put the token into the template once. A Codex node takes no subscription token this way: sign in inside the node once (`codex login --device-auth` needs no pasting). The token belongs to your account; do not give it to anyone else.

**Opening a node's web port in a browser.** A web port a node publishes opens from its button on the node's screen, or from `Settings › Network`. The link works once, within 2 minutes; after that the browser stays signed in for 12 hours. Paired devices do not have these buttons. On a hub without the app, such as a Linux server, `hubctl routes` lists the ports and `hubctl routes link <node> <port name>` prints a link. Addresses with a token in them (`?token=`) no longer open.

## The node screen

Press a computer's row in the rail's Nodes panel to open it. In the node list this computer is always on top, the folders, containers and virtual machines inside it come under it, and the other computers follow with `connected` or `not connected, last seen …`. The hub remembers the order as one list, so it is the same in every console. The Nodes screen puts every hub's computers in one table, so you can compare how each stands, where it is, how it connects and what agents may do there. When a computer cannot be reached, the `Troubleshooting` button on its row opens its Troubleshooting tab at once. A hub whose nodes could not be read is named under the table. On a computer's screen, `‹ Nodes` above the name goes back to the table, with the row and the scroll as you left them. On a phone the list is as before. A computer's screen has five tabs. **Overview** shows what is inside it, what there is to see on it (its Console, its Files), its place, connection and permission, and how it is now. **Terminal** opens a shell there. **Place · connection · permission** changes its connection and permission, each with its own `Edit` button; it also holds the node's name, turning it off and removing it, and its other settings. **Install and check** makes the install line again and tests the connection. **Troubleshooting** says why the hub gets no answer and what to try, in order. The head shows its state and `sleep`, `stop` or `wake`. The `…` button there opens the same rename, turn off and remove. You change an SSH node's connection on the `Place · connection · permission` tab, and the hub tries the values you typed before saving them. A folder, container or virtual machine has its session (Conversation or Console), Terminal, Files and Settings as tabs; a container or a virtual machine has Desktop too. On a phone, a computer has the same kind of tabs as a folder, and `Inside`, which lists its containers. A node wakes when work comes and sleeps after a while unused. An agent starts in a node only once the hub's files, the approval rules among them, are in place there. Until then the node's screen shows one line with the reason, `Waiting for the hub’s files: …`, and the hub keeps trying.

If the Terminal tab disconnects (the server restarted, the connection dropped, or the shell ended with `exit`), `Disconnected` and `reconnect` stay in the strip at the top. Press `reconnect`, or press Enter in the terminal, to reattach in the same tab.

## Handing work to a shell node

You can hand work in words even to a node that has only a shell and no agent.

- **`@piece what you want`** — write this on a session screen and the hub turns your words into one command line and shows it; it runs only when you press run. The output shows on that screen, and the screen's agent reads it and answers.
- **`#piece command`** — runs exactly what you wrote and returns only the output.

The **sent** list on the right of the session screen collects what that session sent to other sessions, with the state of each (queued, waiting, answered).

## Commands agents send: console commands

**console commands** sets who decides the commands agents send to a node (`hub_exec`, a command sent to its shell session, a flow's command step). For a computer elsewhere, open the `Place · connection · permission` tab of its screen and press `Edit` beside Permission. Choose `Run after approval` (Always ask below), `As the approval rules say`, or `Run at once` (Send at once below). Opening it wider asks you to confirm first. For folders, containers and virtual machines it is on the node's Settings tab. A command you type yourself never waits, whichever you choose.

- **Always ask** (the default) — anything that does more than read waits for a person's yes.
- **As the approval rules say** — a command runs when the [approval rules](gate-policy.md) allow it and waits when they ask.
- **Send at once — ask only for sensitive commands** — it runs without asking. Sensitive commands still wait for a person. These are: deleting by force or recursively (`rm -rf` and the like); forced git (`push --force`, `reset --hard`); disks and file systems; permissions in bulk; power; killing processes in bulk; removing packages, containers or Kubernetes resources; stopping or restarting containers; any of these run inside a container (`docker exec web rm -rf …`); and any shape the hub cannot read, such as `sh -c`, `eval`, `$(…)` or `curl … | sh`. A command an ask rule matches waits too, and one a deny rule matches is always refused. A request from another connected hub waits as with Always ask. Stopping a service with `systemctl`, ending one process with `kill` and deleting a single file are not on the list, so they run at once. Commands that ran at once are recorded too.

Send at once is a guard against mistakes, not a security boundary: block what must never run with a deny rule in the approval rules. A view-only computer has this setting only when you added an SSH shell to it.

## View-only computers: servers that only send

A computer whose permission is `View only` is a Linux server that only sends the hub its operating system, packages, containers and records such as network connections, sign-ins and privilege changes. No terminal, command or file request goes to it. The hub refuses with a reason (`read-only node: it only sends`), and the `quilt-piece` on the server does not accept one by itself either. Use it when agents should read a production server's state but not touch it. View only can be chosen only for a computer that connects from its side; the places the hub makes on this computer do not have it.

1. The hub must be accepting node connections (`Settings › Network`).
2. In Add a node choose `Another computer` and type a name. In **How**, choose `It connects from its side` and tick `Send only — it sends its state and lists, and runs nothing`. **How far** is then `View only`.
3. In **Install run shell**, `Make the install line` gives one line to paste on the server. Paste it in the server's shell (Linux). The connection code in that line works once, within 10 minutes. There is also a line for a server that already has `quilt-piece`.

![Adding a view-only computer, on an earlier version's screen: the line to paste on the server, and the line for a server that already has quilt-piece. The key pin and the one-time code are hidden.](/captures/guide/pieces.webp)

Open Snapshot, Network, Audit and Containers under **To see on this computer** on its Overview tab. Snapshot shows what the server is made of (operating system, packages, images and containers). Network and Audit show the bundles of connections received, sign-ins, privilege changes and package changes. Containers shows containers starting, stopping and images changing, newest first. **View in Security ›** on each of them opens the Security screen. It shows what the security core thinks needs patching on that server. To change the permission, delete the node and connect again from that server to get a new connection code.

**Adding an SSH shell.** If you need that server's shell, on the `Place · connection · permission` tab of its screen press `Edit` beside Connection and choose `It sends, and a shell opens over SSH`. Fill in the address, the user and how to sign in, then press `Try the connection`. You can save only a connection that worked. Saving it opens the computer wider, so you confirm it first. Its Terminal tab then opens and Console is added to Overview. That shell is a person's. Read-only commands from agents run at once. For commands that change something, press `Edit` beside Permission on the same tab (on a phone, on the node's card in `Settings › Environments › Nodes`). Choose as in [console commands](#commands-agents-send-console-commands) above: `Run after approval` (what adding the shell starts with), `As the approval rules say` or `Run at once`. If you change the address, you confirm the permission again. A flow's command step does not run there. With `Run after approval` the node is called Read-only (agents) on screen, and with the other two Remote shell. A phone always says Remote shell. On a phone, the SSH shell setting is still in the Remote shell (SSH) part of the Settings tab. Remove the SSH shell and the computer is view only again, and the permission setting goes too.

## A fresh machine for each run: Template

A container, microVM or VM node can be a template for flows. Turn on **Template** in the Settings tab of the node's screen, and every run of a flow whose steps have `A fresh copy for each run` on gets its own copy of this node. The copy is made from the template's disk at that moment, so the tools, logins and job you set up there come along, and the files of two runs never mix.

- A copy is named `<template>~<run id>` and shows in the Nodes panel as an indented line under its template. Click it to open the copy's screen and look inside with Terminal.
- When the run succeeds, its copy is put to sleep and its disk removed at once. When the run fails, stops or runs out of time, the copy is kept asleep for 24 hours and then removed; meanwhile the copy shows `kept` and `kept until <time>`. To remove it sooner, press **Discard** on the copy's screen. A copy a run still uses cannot be discarded.
- **at most** is how many copies of this template may be in use at once (empty is 4). The limit for the whole hub, all templates together, is the Fresh machines field in `Settings › While you're away › Flows` (empty is 8). Past either, the step says `waiting for a machine` and waits for room.
- A template cannot be ephemeral (its copies are). Local, remote and read-only nodes have no machine to copy and cannot be templates.

**cpuset.** A container node can be held to some of Docker's CPUs by writing their numbers in `cpuset` (`0-1`, `2,3`). These are the virtual CPUs of the Docker Desktop VM, not the Mac's physical cores; use `cpuset` to keep containers from competing for the same CPUs. macOS cannot pin a VM to particular cores, so for a microVM or VM you set only `cpus` (how many).

## Turning nodes on and off, and deleting them

For a computer, `Turn off` (and turning it on again) and `Remove the node` are on its own screen, on the `Place · connection · permission` tab or behind the `…` button. On the phone, the switch in `Settings › Environments › Nodes` still turns it on and off. While it is off its sessions leave the hub and nothing wakes it; nothing is deleted.

`Remove the node` first shows what goes and what stays. The node's settings in the hub and its sessions go. The files on that computer, the records from before and the `quilt-piece` installed there stay. **Removing a node cuts that computer off at once.** For a computer that connects from its side (a view-only one too), its link, its open terminals and agent sessions, and its tokens end, and unused connection codes are cancelled. Adding it again under the same name, or restoring the settings, still needs a new connection code. For a computer the hub reaches over SSH, the tokens of the agents there end and the agent screens you opened yourself close. Another terminal you opened there may stay open; close it yourself. On a Windows hub, a screen you opened over SSH stays until you close it, but the agent token in it is refused. Renaming also cuts the connection under the old name at once.

To bring a removed node back, `Settings › Install, update and backup` keeps the last 20 versions of the hub's settings. Restoring one from before the removal brings the node back and also undoes every later change of the settings. After you rename a computer that connects from its side, run a new install line there; until then it does not connect under the new name.

Folders, containers and virtual machines are still turned on and off, changed and deleted on the node's Settings tab.


## Keeping artifacts: Artifact host

The **Artifact host** is the hub's basic feature that keeps and shows artifacts. It is not in the node list; you work with it in the rail's Artifacts screen (on the phone, `Settings › Basic features › Artifacts`). If there is no place to keep them yet, make one from the `Artifact host` link of Add a node. It has no sessions and is never woken. Any agent (Claude, Codex, Antigravity, local sLLM) or account can publish HTML bundles, auto-rendered Markdown (shown as safe HTML), images and PDFs there. Each publish is an immutable version (`v1`, `v2`, …), served from a separate-origin static HTTP port.

- **Origin isolation & access auth**: External CDN scripts (Chart.js, Mermaid, etc.) are isolated on a separate port from the console, and console inline previews strictly use `<iframe sandbox="allow-scripts">` (never `allow-same-origin`). Protection with a `token` or `password` is optional. Credentials on the Network & sharing tab keeps the token, or a slow hash of the password, in the hub's credential store (below). An older `0600` secret file is still read and copied there.
- **Where it opens**: `bind: tailnet` opens only at this machine's Tailscale address. With no Tailscale address, it opens on this machine only (`127.0.0.1`), never on every network, and the screen says why in one line. Once Tailscale is up, the host moves to the Tailscale address when the nodes are read again.
- **Immutable versions & soft delete**: Re-publishing the same `slug` from any agent or account appends `v1`, `v2`, … with `created_by`. `Archive` hides the artifact and returns HTTP 404 while keeping files on disk; `Restore` brings it back.
- **Publishing & external export**: Publish from the console, `hubctl artifact publish|ls|open|archive|restore`, or MCP `hub_artifact_publish|list|read|archive`. Second-stage external export to MinIO (path-style S3), AWS S3, Cloudflare R2, or GitHub Pages requires explicit human approval (`hubctl artifact export --approve`) and records the external URL on the version metadata.
- **Thumbnails**: the list shows still pictures, never live pages. For an image, the hub makes a small copy. An HTML, Markdown or PDF artifact can bring its own thumbnail (`hubctl artifact publish … --thumbnail shot.png`, MCP `thumbnail_path`). Without one, the list draws a card from the format, the title and the first heading.

### Publishing from another machine, and one list

Artifacts exist to keep what your sessions make in one place, however many accounts and machines you use. So a hub on another machine can publish here too.

- **Permission.** On the hub that has the Artifact host, turn on the Write item `Write shared pages` (`write.artifacts`) for that direction in the [connection card](handoffs.md). It is off by default. A connection made with Full trust from now on includes it, but a connection made before the item existed has it off: turn it on. Then that hub's sessions publish here by giving `hub_artifact_publish` this hub's name (`hub`). The version records the hub, the agent and the account, and is in the list at once. Still, only a person on this machine can share it outside.
- **When the receiving side is off.** The sending hub keeps the bundle for 24 hours (`Artifact to send` in the Inbox) and sends it when the other side is back. After 24 hours it says `Artifact not sent`, and the bundle is kept, not deleted.
- **A hub with no Artifact host.** When a session publishes without `hub`, the artifact goes to the place you collect artifacts on. If there is none yet, the Inbox asks once: `<appliqué> — from now on`, `This time only` (when there is one place to send to), or `Don't publish`. The session waits five minutes, then goes on while the bundle is held. When you answer, everything that waited is sent. To change the place later, use `hubctl artifact target set <appliqué>` or `hubctl artifact target clear`; there is no settings screen for it yet.
- **One list.** The artifacts screen shows this hub's artifacts first. Then it shows, grouped by hub, those of the connected hubs that give this hub their Read item `Session list` (`read.sessions`). A group that cannot be reached keeps the list last seen with its time; taking the permission back removes the group. Another hub's version is previewed at its own address, and Share is off for it, because only a person on that side can share it. A hub with no place to keep artifacts gets an Artifacts row in the Artifacts panel when such a connected hub exists.

### Sharing: who opens it

Pick a version and press **Share**: a drawer opens beside the version (a sheet from the bottom on a phone), and the first question is who opens the version. Every way ends in one link with `Copy link` and `QR`, and `Revoke` where it can be taken back.

1. **My devices** — your Macs, phone and other computers on the same tailnet. The host's address as it is; there is no link to make or take back.
2. **People outside — while this Mac is on** — a Quilt public link through the tunnel (see 'Public links through a tunnel' below). It ends after `1 hour`, `1 day` or `7 days` (1 day by default), and you can take it back at any time. If Funnel is closed, one yes to the public-internet warning opens it and makes the link. The link's address is shown once, when it is made; the list of this artifact's outside links below keeps only its state: `Active`, `Expired` or `Revoked` (nothing is deleted).
3. **People outside — always** — a public copy on GitHub Pages or a public bucket. It opens while the hub sleeps and does not end; the public warning is shown once before you choose it. `Revoke` really deletes that version's files from the target (the objects in a bucket, a deleting commit on Pages) and keeps Quilt's record as `Revoked`. Anyone who already opened or saved it keeps what they have.

Expiring bucket links (presigned) for S3, R2 and MinIO are gone, because such a link carries the access key id. A bucket target without a public address (`public_url`) is refused before anything goes up: give the bucket's public address, or share through a Quilt public link. An old `link_ttl` in the settings is read and not used.

### Network & sharing: reach, tunnel, outside targets, credentials

Change them on the artifacts screen's Network & sharing tab. Before saving, `Review changes` lists each line that changes, with `Opens wider` on a line that opens more and `Anyone` on a public copy. A new tunnel or another host name saves only once the public-internet warning is ticked. When Share lacks a tunnel or a target it brings you here, and saving takes you back to the same version and the same way.

- **Reach** — `local` or `tailnet`.
- **Public way** — none, Funnel, or Cloudflare (a host name and the tunnel's token).
- **Outside targets** — add, change or remove S3, Cloudflare R2, MinIO and GitHub Pages.
- **Credentials** — the host's token or password, each target's access key or GitHub token, and a test (a small file goes up under `.quilt-test/`; for GitHub, a permission check that writes nothing). These credentials go into the hub's credential store: macOS Keychain or Linux Secret Service. Where there is none (a headless Linux, or Windows for now), they go into a file sealed with AES-256-GCM under a device key readable by you only. No credential is written in plain text to the settings, the hub's state, events, logs or MCP answers, and none is shown again.

For GitHub, use a fine-grained token for **one repository** with **contents: write** and a short expiry (7–30 days), and enter the expiry date: the hub warns three days before and refuses an expired token. GitHub's API still uses a classical (not post-quantum) key exchange, which is why the token should be short-lived.

A credentials file you used before (`credentials_file`, `token_file`, `auth_secret_file`, `objstore.key`) is read once and copied into the store; Credentials then asks whether to remove the file.

### Public links through a tunnel (advanced)

A public link opens one artifact, or one version of it, outside the tailnet. The hub signs each link (HMAC-SHA256), and the link ends at the time you choose. You can take links back one by one, or all at once (which also replaces the signing key). A taken-back or expired link answers 403 at the next request.

Links leave through the Public way of Network & sharing (`artifact_host.public`):

- **Tailscale Funnel** (`"tunnel": "funnel"`) — needs Funnel allowed for this machine in your tailnet's policy. The hub mounts the host at `/<piece>` on this machine's Funnel address.
- **Cloudflare Named Tunnel** (`"tunnel": "cloudflared"`, `"hostname": "share.example.com"`) — in Cloudflare, create a tunnel, put its token in the `Tunnel token` field of Public way, and route the public host name to this machine's local address (`http://127.0.0.1:<port>`). The hub runs `cloudflared` beside the artifact host with the token in its environment, never on its command line.

Opening a tunnel always shows the public-internet warning and waits for your yes; it is not opened again by itself after the hub restarts, and closing it blocks every link at once. Behind the tunnel the hub serves only what a link opens, with a strict Content-Security-Policy; the host's own token or password is never accepted from outside. Other ways out — your own DNS and reverse proxy, frp or zrok — work the same way by forwarding to that local address.

## Several accounts, and handing work to another agent

Subscription accounts take priority over paid API keys. On this Mac, Claude and Codex sessions run, for each account, in that agent's own settings folder (`~/.quilt/accounts/<agent>/<name>` — `CLAUDE_CONFIG_DIR` for Claude, `CODEX_HOME` for Codex). The hub strips the paid key variables (`ANTHROPIC_API_KEY` and the like) from the environment so the sessions run on the subscription only. On this Mac Quilt does not read, keep or pass on subscription tokens; it passes the folder only. Usage pauses are per account: one account reaching its limit pauses only the sessions on that account.

Register only accounts that are yours — for example a personal subscription and a seat your employer gave you — and choose which one each piece of work runs on. Each account stays under its provider's terms and limits; Quilt does not raise or get around them. When an account reaches its limit, Quilt does not move the work to another account of the same agent by itself: it asks whether to wait or to hand the work to another agent (Codex, a local model). Moving work to another account of the same agent is your choice, made by hand. See also [Vendor terms and disclaimer](vendor-terms.md).

- **Account pools and node overrides**: `Settings › Agents and models › Accounts` lists each pool with its accounts and whether each is signed in. It also lists the local model to hand work to (sized to this machine's memory). `hubctl accounts` does the same in a terminal. Adding an account makes its folder, and the row's `Sign in here` runs the agent's own login (`claude auth login`, `codex login`) in that folder, in a Quilt terminal. When a sign-in expires, sign in again from the same place. A Claude account written earlier as a token file keeps its file and shows that it needs a sign-in in its folder. The screen shows what will go into `hub.json` before you save, and saves only when you press the button. You can read a node's own override (`token_files`, `pool`, `account_fallback`) and return it to the pool at any time. Token files are no longer read.
- **At a limit, and Account switches**: When a session or a terminal reaches its limit or its sign-in expires, it stays where it is. One line in the Inbox offers to wait (or to sign in again, when the sign-in expired) or to hand the work to another agent. Every switch is recorded in `Settings › Agents and models › Account switches` and `hubctl accounts history`.
- **Switching by hand in a Quilt terminal**: Choose another of your accounts on the terminal head's account chip and confirm (see the switching-accounts section of [Terminals](terminals.md)). A terminal running inside a shell restarts the agent in the same terminal after `/exit`, with a leading-space ` hubctl account exec <account> -- <agent>` in that account's folder (no token shows on screen, in history or in `ps`). A terminal that ran the agent directly goes on in a new terminal. A terminal opened outside Quilt gets the notice and the command to run only. In a terminal, `hubctl accounts switch` shows what would change first and switches only after you confirm.
