---
title: Nodes
description: The kinds of node (the places where agents work), how to add one, the node screen, handing work to a shell node, and read-only servers.
---

# Nodes

A node is a place where an agent works apart from everything else. A folder on this machine, a container, a virtual machine, another machine reached over SSH, or a folder of documents can be a node, and so can a Linux server that only sends (a read-only node). When an agent in a node does something beyond reading, it is allowed, blocked, or left waiting for a person in the Inbox, according to the [approval rules](gate-policy.md).

## Kinds

| Kind | What it is | What it needs |
|---|---|---|
| Local folder | A folder on this machine. It starts at once and shares this machine | Nothing (tmux for shell sessions) |
| Container | An isolated Linux box with a browser and a desktop | Docker Desktop on a Mac, Docker on Linux |
| Virtual machine | A whole Linux machine. The strongest isolation, and the slowest to wake | QEMU on a Mac, KVM and QEMU on Linux |
| Remote machine | A server or another computer running `quilt-piece`. That side connects to this hub first, and the hub does not install anything or log in there | `quilt-piece` on that machine |
| Knowledge base | A folder of documents that every session searches and reads. No agent runs in it, and changes come to the Inbox as proposals. In the sidebar it shows under Documents ([Documents and KB search](documents.md)) | Nothing |
| Read-only | A Linux server that sends only what it is made of (system, packages, containers). The hub opens no terminal, command or file on it | `curl` on the server |
| Model server | This machine's LM Studio or Ollama, or a team's SGLang server. No session and no folder; agent nodes, default agents and flows use its models ([Local models](local-models.md)) | The server |

A kind this machine cannot run is blocked when you choose it, with the reason and the way to get it (`This device › Install and update` or `hub image`). What works on each operating system is in the table in [Install, update and roll back](install.md).

## Adding one

1. Open it from `+` on the Nodes row of the sidebar, `Add a node` in the command palette (⌘K), or the Add a node stop of `This device › Setup`.
2. In **Find**, choose the kind.
3. In **Choose**, set the name, the folder (or address) and the agents. Choose the folder from the folder tree that `choose…` opens. The tree belongs to the machine the hub runs on, so from a phone or another machine you can still choose that machine's folders. The agents field is in the order Claude Code · Codex · Antigravity, and any that are not on that machine are disabled with `not found on <machine>`.
4. In **Changes**, see the settings that will change, and apply them.
5. In **Check**, see the result of waking it. For remote and read-only nodes, a line to paste on that machine appears. If you do not like it, `Undo`.

Sleep, model and ports are left at their defaults; change them later on the node's card in `<appliqué> settings › Nodes`. `add piece` in that section adds one node card to the settings without the wizard, and you fill in the fields yourself. In a terminal, `hubctl piece add <name> --folder <folder>` creates a folder node.

## Node templates

A node template (a job, on screen) is a role you put into a node. It is one pack holding skills, connectors (MCP servers), a role and instructions, and approval rules; the default list is Claude's 22 public job templates (engineering and the like). The pack is fetched from Quilt's releases when you pick the job.

- **Putting one in.** When you add a Local folder, Container or Virtual machine, **Choose** has a `job` picker. Once you pick a job, what it brings in (how many skills and MCP servers, anything that runs commands) shows right away, and applying saves the node and puts the job in before the wake. Codex and Antigravity get only the role and instructions. What runs commands (hooks, executables, MCP servers that run as a command) goes in only when you turn on `Put what runs commands too`. A Local folder node takes it in that folder's `.claude`; your own `~/.claude` and `~/.codex` are left alone.
- **A node already there.** The node's card in `<appliqué> settings › Nodes` has a job line: `Put a job…` and `Change…` put one in or change it, `Remove` takes it out. It reaches the node on its next wake.
- **Tending the list.** The `Node jobs` section on the same page is the list you pick from. It has `Use another list…` (an https address or a file), `Check for a new version`, `Add a job…`, `Edit…` and `Remove`, `Polish with the helper…` (changes only the name and description suggestions from the helper model that you check) and `Make a job…` (makes a job of plugins and skills this Mac's Claude has installed). Another list or a new version first shows what would be added, taken away and changed, and changes the list only when you press `Use this list`. Taking a job off the list leaves the nodes that already have it as they are.

In a terminal, `hubctl templates` works on the same list (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` and `polish` only print what would change; add `--yes` to change it.

## Each agent's account

Each agent of a node can reach its account its own way. In **Choose** and on the node's card in `<appliqué> settings › Nodes`, `account of each agent` sits under `where the model runs`, one block per agent:

| Choice | Meaning |
|---|---|
| the node's way | What the node uses: the agent's own account, or the server or provider the node is on (the default) |
| a token file | A file on the hub's machine holding the agent's subscription token on one line. The hub reads it when the session starts; only the path is kept |
| on `<name>` | That model server node or hub provider, for this agent only |

So in one node Claude can run on its subscription while Codex runs on LM Studio.

A token file is offered only to an agent that takes its subscription token from the environment: Claude Code today. Make the token on the hub's machine with `claude setup-token` and save it on one line, for example in `~/.quilt/keys/<piece>.claude`. Codex and Gemini CLI take no subscription token that way, so they log in inside the node (`codex login --device-auth` needs no pasting). Quilt adds no path that bills an API key.

If the file is missing or empty, that agent's session does not start and says so: `token file ~/.quilt/keys/flowvm.claude for claude in piece flowvm is missing`. A pack or an exported configuration leaves token files behind; whoever gets it picks their own. In a terminal: `hubctl piece set <piece> accounts.claude.token_file=~/.quilt/keys/<piece>.claude`.

## Putting a subscription token into a node

<!-- Maintainers: the piece-settings steps below come with order 2026.12.18-02 task-03 (writing the token into the piece) and task-04 (console). Until both merge, this section describes the intended flow; today a piece takes its token from the token file described above. Button and field names may change with task-04. -->

Some nodes cannot open a browser for an agent's own sign-in: container, microVM and remote nodes, and the fresh copies a flow makes of a template node for each run. For Claude Code in such a node, you make a subscription token yourself and type it in when you create the node or in its settings. The hub writes it once into that node and keeps nothing on its own side. You do not need to open the node's console.

1. **Make the token on your own machine.** In a terminal on a machine where you can sign in through a browser, run `claude setup-token` and sign in with your own account on Anthropic's sign-in screen. It prints a token that lasts about a year.
2. **Type it into the node.** When you create the node, or later on its card in `<appliqué> settings › Nodes`, the `Subscription token` field appears when the agent is Claude. Paste the token and save. The hub writes it once inside the node (the container, microVM or remote machine), readable only there, and does not keep it in `hub.json`, its state folder, logs or events. The node's Claude reads its own copy each time it starts. The token is never shown again.
3. **When it is missing.** If the node is rebuilt or the token expires, the node's screen says the token is missing. Make a new one and type it into the same field.

A flow's fresh copy is a clone of its template node, so the token goes along with it: put it into the template once. A node set up the older way, with a token file, keeps working; to move it to this way, type the token into the node's field once. The hub does not move it for you. Codex and Antigravity nodes take no subscription token this way: sign in inside the node once (`codex login --device-auth` needs no pasting). The token belongs to your account; do not give it to anyone else.

## The node screen

Press a node's row in the sidebar to open it. The head has the state and `wake`, `sleep` and `stop`, and the tabs are the session (Conversation or Console), Terminal, Files and Desktop. A node wakes when work arrives, and sleeps when it has not been used for a while.

If the Terminal tab disconnects (the server restarted, the connection dropped, or the shell ended with `exit`), `Disconnected` and `reconnect` stay in the strip at the top. Press it, or press Enter in the terminal, to reattach in the same tab.

## Handing work to a shell node

You can hand work in words even to a node that has only a shell and no agent.

- **`@piece what you want`** — write this on a session screen and the hub turns your words into one command line and shows it; it runs only when you press run. The output shows on that screen, and the screen's agent reads it and answers.
- **`#piece command`** — runs exactly what you wrote and returns only the output.

The **sent** list on the right of the session screen collects what that session sent to other sessions, with its state (queued, waiting, answered).

## Commands agents send: console commands

On a node's card in `<appliqué> settings › Nodes`, **console commands** chooses who decides the commands agents send to the node (`hub_exec`, a command sent to its shell session, a flow's command step). A command you type yourself never waits, whichever you choose.

- **Always ask** (the default) — anything that does more than read waits for a person's yes.
- **As the approval rules say** — it runs when the [approval rules](gate-policy.md) allow it and waits when they ask.
- **Send at once — ask only for sensitive commands** — it runs without asking. Sensitive commands still wait for a person: deleting (`rm -rf` and the like), forced git (`push --force`, `reset --hard`), disks and file systems, permissions in bulk, power, killing processes in bulk, removing packages, containers or Kubernetes resources, and any shape the hub cannot read, such as `sh -c`, `eval`, `$(…)` or `curl … | sh`. A command an ask rule matches waits too, and one a deny rule matches is always refused. A request from another connected hub waits as with Always ask. Commands that ran at once are recorded too.

Send at once is a guard against mistakes, not a security boundary: block what must never run with a deny rule in the approval rules. Read-only nodes do not have this setting.

## Read-only nodes: servers that only send

A read-only node is a Linux server that only sends the hub its operating system, packages and containers, and records such as network connections, logins and privilege escalation. No terminal, command or file request goes to that server. The hub refuses them with the reason (`read-only piece: it only sends`), and the server's `quilt-piece` does not accept them either. Use it when you want agents to read a production server's state but not touch it.

1. The hub must be accepting node connections (`<appliqué> settings › Incoming: reach this one`).
2. In Add a node, choose **Read-only** and write a name.
3. The last step shows one line to paste on the server. Paste it in the server's (Linux) shell. The connection code in this line can be used only once, within 10 minutes. A line for a server that already has `quilt-piece` is there as well.

![The last step of adding a read-only node: the line to paste on the server, and the line for a server that already has quilt-piece. The key pin and the one-time code are masked.](/captures/guide/pieces.webp)

The node screen has four views: Snapshot, Network, Audit and Containers. Snapshot is what the server is made of (operating system, packages, images and containers), Network and Audit are the connection bundles and the logins, privilege changes and package changes received, and Containers lists, newest first, when containers started, stopped or changed image. **View in Security ›** on every view opens, on the Security screen, what the security core found needs a patch on that server. To change the kind, delete the node and add it again as another kind to get a new connection code.

**Adding an SSH shell.** If you need that server's shell, fill in the address, user and login method (password or key file) in the Remote shell (SSH) section of that node's card in `<appliqué> settings › Nodes`. The Console and Terminal tabs then appear, the approval rules judge each command, and anything that is not read-only waits for a person's permission. A node with a shell open is called Remote shell on screen. Take SSH away and it is Read-only again.

## A fresh machine for each run: Template

A container, microVM or VM node can be a template for flows. Turn on **Template** on the node's card in `<appliqué> settings › Nodes`, and every run of a flow whose steps have `A fresh copy for each run` on gets its own copy of this node. The copy is made from the template's disk at that moment, so the tools, logins and job you set up there come along, and the files of two runs never mix.

- A copy is named `<template>~<run id>` and shows in the sidebar as an indented line under its template. Click it to open the copy's screen and look inside with Terminal.
- When the run succeeds, its copy is put to sleep and its disk removed at once. When it fails, stops or runs out of time, the copy is kept asleep for 24 hours and then removed; meanwhile it shows `kept` and `kept until <time>`. To remove it sooner, press **Discard** on the copy's screen. A copy a run still uses cannot be discarded.
- **at most** is how many copies of this template may be in use at once (empty is 4). The limit for the whole hub, all templates together, is the Fresh machines field in `<appliqué> settings › Flows` (empty is 8). Past either, the step says `waiting for a machine` and waits for room.
- A template cannot be ephemeral (its copies are). Local, remote and read-only nodes have no machine to copy and cannot be templates.

**cpuset.** A container node can be held to some of Docker's CPUs by writing their numbers in `cpuset` (`0-1`, `2,3`). These are the virtual CPUs of the Docker Desktop VM, not the Mac's physical cores; use it to keep containers from competing for the same CPUs. macOS cannot pin a VM to particular cores, so for a microVM or VM you set only `cpus` (how many).

## Turning nodes on and off, and deleting them

On the node's card in `<appliqué> settings › Nodes` you turn it on and off, change its settings and delete it. Deleting it disconnects the node and revokes its token, so the old token does not work even if you add it again under the same name.


## Artifact host node

An **Artifact host** is a service-only node (no sessions, never woken) where any agent or account (Claude, Codex, Antigravity, local sLLM) can publish HTML bundles, auto-rendered Markdown, images, and PDFs as immutable versions (`v1`, `v2`, …) served from a separate-origin static HTTP port.

- **Origin isolation & access auth**: External CDN scripts (Chart.js, Mermaid, etc.) are isolated on a separate port from the console, and console inline previews strictly use `<iframe sandbox="allow-scripts">` (never `allow-same-origin`). Optional `token` or `password` protection: Credentials on the Network & sharing tab keeps the token, or the password slow-hashed, in the hub's credential store (below); an older `0600` secret file is still read and copied there.
- **Where it opens**: `bind: tailnet` opens only at this machine's Tailscale address. With no Tailscale address, it opens on this machine only (`127.0.0.1`), never on every network, and the screen says why in one line. Once Tailscale is up, it moves to the Tailscale address when the nodes are read again.
- **Immutable versions & soft delete**: Re-publishing the same `slug` from any agent or account appends `v1`, `v2`, … with `created_by`. `Archive` hides the artifact and returns HTTP 404 while keeping files on disk; `Restore` brings it back.
- **Publishing & external export**: Publish from the console, `hubctl artifact publish|ls|open|archive|restore`, or MCP `hub_artifact_publish|list|read|archive`. Second-stage external export to MinIO (path-style S3), AWS S3, Cloudflare R2, or GitHub Pages requires explicit human approval (`hubctl artifact export --approve`) and records the external URL on the version metadata.
- **Thumbnails**: the list shows still pictures, never live pages. An image gets a small copy the hub makes; an HTML, Markdown or PDF artifact can bring its own (`hubctl artifact publish … --thumbnail shot.png`, MCP `thumbnail_path`); without one the list draws a card from the format, the title and the first heading.

### Publishing from another machine, and one list

Artifacts exist to keep what your sessions make in one place, however many accounts and machines you use. So a hub on another machine can publish to this node too.

- **Permission.** On the hub that has the node, turn on the Write item `Write shared pages` (`write.artifacts`) for that direction in the [connection card](handoffs.md). It is off by default. A connection made with Full trust from now on includes it, but a connection made before the item existed has it off: turn it on. Then that hub's sessions publish here by giving `hub_artifact_publish` this hub's name (`hub`). The version records the hub, the agent and the account, and stands in the list at once. Putting it outside is still done by a person on this machine.
- **When the receiving side is off.** The sending hub keeps the bundle for 24 hours (`Artifact to send` in the Inbox) and sends it when the other side is back. After 24 hours it says `Artifact not sent`, and the bundle is kept, not deleted.
- **A hub with no artifact node.** When a session publishes without `hub`, it goes to the place you collect artifacts on. If there is none yet, the Inbox asks once: `<appliqué> — from now on`, `This time only` (when there is one place to send to), or `Don't publish`. The session waits five minutes, then goes on with the bundle held, and when you answer everything that waited goes. To change the place later, use `hubctl artifact target set <appliqué>` or `hubctl artifact target clear`; there is no settings screen for it yet.
- **One list.** The artifacts screen shows this hub's artifacts, then, grouped by hub, those of the connected hubs that allow this one their Read item `Session list` (`read.sessions`). A group that cannot be reached keeps the list last seen with its time; taking the permission back removes the group. Another hub's version is previewed at its own address, and Share is off for it, because sharing it is that side's person's. A hub with no artifact node gets an Artifacts row in the sidebar when such a connected hub exists.

### Sharing: who opens it

Pick a version and press **Share**: a drawer opens beside it (a sheet from the bottom on a phone), and its first question is who opens it. Every way ends in one link with `Copy link` and `QR`, and `Revoke` where it can be taken back.

1. **My devices** — your Macs, phone and other computers on the same tailnet. The host's address as it is; there is no link to make or take back.
2. **People outside — while this Mac is on** — a Quilt public link through the tunnel (see 'Public links through a tunnel' below). It ends after `1 hour`, `1 day` or `7 days` (1 day by default), and you can take it back at any time. If Funnel is closed, one yes to the public-internet warning opens it and makes the link. The link's address is shown once, when it is made; the list of this artifact's outside links below keeps only its state: `Active`, `Expired` or `Revoked` (nothing is deleted).
3. **People outside — always** — a public copy on GitHub Pages or a public bucket. It opens while the hub sleeps and does not end; the public warning is shown once before you choose it. `Revoke` really deletes that version's files from the target (the objects in a bucket, a deleting commit on Pages) and keeps Quilt's record as `Revoked`. Anyone who already opened or saved it keeps what they have.

Expiring bucket links (presigned) for S3, R2 and MinIO are gone, because such a link carries the access key id. A bucket target without a public address (`public_url`) is refused before anything goes up: give the bucket's public address, or share through a Quilt public link. An old `link_ttl` in the settings is read and not used.

### Network & sharing: reach, tunnel, outside targets, credentials

Change them on the artifacts screen's Network & sharing tab. Before saving, `Review changes` lists each line that changes, with `Opens wider` on a line that opens more and `Anyone` on a public copy. A new tunnel or another host name saves only once the public-internet warning is ticked. When Share lacks a tunnel or a target it brings you here, and saving takes you back to the same version and the same way.

- **Reach** — `local` or `tailnet`.
- **Public way** — none, Funnel, or Cloudflare (a host name and the tunnel's token).
- **Outside targets** — add, change or remove S3, Cloudflare R2, MinIO and GitHub Pages.
- **Credentials** — the host's token or password, each target's access key or GitHub token, and a test (a small file goes up under `.quilt-test/`; for GitHub, a permission check that writes nothing). They go into the hub's credential store: macOS Keychain, Linux Secret Service, or, where there is none (a headless Linux, Windows for now), a file sealed with AES-256-GCM under a device key readable by you only. No credential is written in plain text to the settings, the hub's state, events, logs or MCP answers, and none is shown again.

For GitHub, use a fine-grained token for **one repository** with **contents: write** and a short expiry (7–30 days), and enter the expiry date: the hub warns three days before and refuses an expired token. GitHub's API still uses a classical (not post-quantum) key exchange, which is why the token should be short-lived.

A credentials file you used before (`credentials_file`, `token_file`, `auth_secret_file`, `objstore.key`) is read once and copied into the store; Credentials then asks whether to remove the file.

### Public links through a tunnel (advanced)

A public link opens one artifact, or one version of it, outside the tailnet. It is signed by the hub (HMAC-SHA256), ends at the time you choose and can be taken back one by one, or all at once (which also replaces the signing key). A taken-back or expired link answers 403 at the next request.

Links leave through the Public way of Network & sharing (`artifact_host.public`):

- **Tailscale Funnel** (`"tunnel": "funnel"`) — needs Funnel allowed for this machine in your tailnet's policy. The hub mounts the host at `/<piece>` on this machine's Funnel address.
- **Cloudflare Named Tunnel** (`"tunnel": "cloudflared"`, `"hostname": "share.example.com"`) — in Cloudflare, create a tunnel, put its token in the `Tunnel token` field of Public way, and route the public host name to this machine's local address (`http://127.0.0.1:<port>`). The hub runs `cloudflared` beside it with the token in its environment, never on its command line.

Opening a tunnel always shows the public-internet warning and waits for your yes; it is not opened again by itself after the hub restarts, and closing it blocks every link at once. Behind the tunnel the hub serves only what a link opens, with a strict Content-Security-Policy; the host's own token or password is never accepted from outside. Other ways out — your own DNS and reverse proxy, frp or zrok — work the same way by forwarding to that local address.

## Several accounts, and handing work to another agent

Subscription accounts take priority over paid API keys. On this Mac, Claude and Codex sessions run, for each account, in that agent's own settings folder (`~/.quilt/accounts/<agent>/<name>` — `CLAUDE_CONFIG_DIR` for Claude, `CODEX_HOME` for Codex), and the hub strips the paid key variables (`ANTHROPIC_API_KEY` and the like) from the environment so they run on the subscription only. On this Mac Quilt does not read, keep or pass on subscription tokens; it passes the folder only. Usage pauses are per account: one account reaching its limit pauses only the sessions on that account.

Register only accounts that are yours — for example a personal subscription and a seat your employer gave you — and choose which one each node of work runs on. Each account stays under its provider's terms and limits; Quilt does not raise or get around them. When an account reaches its limit, Quilt does not move the work to another account of the same agent by itself: it asks whether to wait or to hand the work to another agent (Codex, a local model). Moving work to another account of the same agent is your choice, made by hand. See also [Vendor terms and disclaimer](vendor-terms.md).

- **Account pools and node overrides**: `<appliqué> settings › Accounts` (on the Accounts and models page) lists each pool with its accounts and whether each is signed in, and the local model to hand work to (sized to this machine's memory); `hubctl accounts` does the same in a terminal. Adding an account makes its folder, and the row's `Sign in here` runs the agent's own login (`claude auth login`, `codex login`) in that folder, in a Quilt terminal. When a sign-in expires, sign in again from the same place. A Claude account written earlier as a token file keeps its file and shows that it needs a sign-in in its folder. It shows what will go into `hub.json` before you save, and saves only when you press it. A node's own override (`token_files`, `pool`, `account_fallback`) can be read and returned to the pool at any time; token files are for container, VM and remote nodes, which cannot sign in in a browser.
- **At a limit, and Account switches**: When a session or a terminal reaches its limit or its sign-in expires, it stays where it is, and one line in the Inbox offers to wait (or to sign in again, when it expired) or to hand the work to another agent. Every switch is recorded in `<appliqué> settings › Account switches` (on the Continuity page) and `hubctl accounts history`.
- **Switching by hand in a Quilt terminal**: Choose another of your accounts on the terminal head's account chip and confirm (see the switching-accounts section of [Terminals](terminals.md)). A terminal running inside a shell restarts the agent in the same terminal after `/exit`, with a leading-space ` hubctl account exec <account> -- <agent>`, in that account's folder (no token shows on screen, in history or in `ps`); a terminal that ran the agent directly goes on in a new terminal. A terminal opened outside Quilt gets the notice and the command to run only. In a terminal, `hubctl accounts switch` shows what would change first and switches only after you confirm.
