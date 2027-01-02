# Quilt

Languages: **English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh.md) · [Español](README.es.md) · [Français](README.fr.md)

Quilt is a Mac app that runs the AI agents you use on your own subscriptions (Claude Code, Codex, Antigravity) under one hub per machine.
The hub starts agent sessions and passes work between them. Approval rules block what an agent should not do, or ask you first.
Everything that needs your hand gathers in one Inbox, and you decide it there.

![A hub's Overview: what is waiting for you, the default agents claude-1 and codex-1, the nodes and their states, recent work, and jobs.](captures/guide/applique.webp)

**[Download Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)** (Apple silicon) · [Manual](https://quilt.tatters.io/docs/) · [Getting started](docs/manual/en/getting-started.md) · [Releases](https://github.com/team-tatters/quilt/releases)

This repository holds the signed and notarized releases, the manual and the agent guide. The source is not public.

## Install

1. Download `Quilt.dmg` from the [latest release](https://github.com/team-tatters/quilt/releases/latest).
2. Open it and move Quilt to the Applications folder.
3. On first launch, set up this Mac's hub under Settings › Install, update and backup.

Every release is signed with Developer ID Application: Tatters Lab INC. and notarized by Apple.

## Requirements

- A Mac with Apple silicon.
- One agent to use as the default agent (Claude Code, Codex or Antigravity), installed and logged in with your own subscription.
- Tailscale, to connect a phone or another machine.
- Optional: Docker Desktop for container nodes, QEMU for virtual machine nodes, tmux for shell sessions.

The details, and what other operating systems need, are in [Install, update and roll back](docs/manual/en/install.md).

## A look around

| | |
|---|---|
| ![An approval in the Inbox: a terminal's agent wants to run a command on the srv node, with Approve, Deny and Later.](captures/guide/inbox.webp) | ![The approval rules as a table with allow, ask or deny on each rule, and a box to try a call before saving.](captures/guide/gate.webp) |
| **Inbox.** Approvals, questions and work handed to you, decided in one place. | **Approval rules.** What agents may do without asking, and what waits for you. |
| ![A new flow drafted by a local helper model on the Flows canvas: an ask step, an http step and a respond step, with the fields it left blank marked for review.](captures/value/flows.webp) | ![Connecting another hub: choose whose machine it is and what each side may do; nothing changes until a person on the other side allows it.](captures/guide/handoffs.webp) |
| **Flows.** Turn repeated work into a graph the hub runs. | **Connecting hubs.** Hand work to your other machines or a colleague's hub. |

## Documentation

- [Manual](https://quilt.tatters.io/docs/) on quilt.tatters.io, in six languages. The same pages are in this repository under [docs/manual](docs/manual/en/index.md).
- [Getting started](docs/manual/en/getting-started.md): from setting up the hub to approving the first handoff between agents.
- [Troubleshooting and common questions](docs/manual/en/troubleshooting.md).
- [Quilt for agents](docs/agent/index.md): what an agent does in Quilt and the hub tools it uses.

## Update

The app checks for new versions by itself. When one is out, Settings at the bottom of the rail is marked. Press `download and restart` under Settings › Install, update and backup. The app then downloads the new version and starts again. If the app carries a newer hub, the installed app updates this machine's hub by itself when it starts, and the Summary says how it went. Where it cannot, such as a hub you run by hand, the Summary shows an `update the hub` line, and the hub changes when you update it there.

## Files in each release

| File | What it is for |
|---|---|
| `Quilt.dmg` | First install |
| `Quilt.app.tar.gz`, `Quilt.app.tar.gz.sig` | The update the app downloads when you press `download and restart`, and its signature |
| `latest.json` | The latest version's information, which the app asks for |
| `quilt-pieces-<platform>.tar.gz`, `.minisig` | The node programs that the app does not carry, for Linux and Windows machines, and their signatures |

## Feedback and security

Report a bug or ask for a feature with an [issue](https://github.com/team-tatters/quilt/issues/new/choose). Report a vulnerability privately, as described in [SECURITY.md](SECURITY.md).

## Terms of use

© Tatters Lab INC. All rights reserved.

Quilt runs Claude Code, Codex and Antigravity under each company's own terms. For what Quilt keeps to and where its responsibility ends, see [Vendor terms and disclaimer](https://quilt.tatters.io/docs/vendor-terms/).
