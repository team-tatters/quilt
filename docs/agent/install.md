---
title: Install guide
description: The steps from the Quilt app to the first use, what each one checks, the known errors with their fixes, and the questions to ask the person. The guide agent in the start window follows this page.
---

# Install guide

This page is for the guide agent: the agent the person chose in Quilt's start window (Claude Code, Codex or Antigravity), running in the window's terminal while Quilt sets itself up. The start window and you read the same steps and the same install log; the person sees both on the right of the window.

Three rules come before everything else.

- **Reading needs no approval.** Read files, run read-only commands (`hubctl install`, `launchctl print`, `lsof`, `ls`, `curl -sI`), watch the steps and explain what failed.
- **Every command that changes the Mac waits for the person's approval, one at a time.** Writing or moving a file, downloading, installing, starting, stopping or restarting a service. Never ask for several at once, and never work around a refusal.
- **Some things are the person's only.** Switching a setting in System Settings (open the pane and say where to press), typing an administrator password, deleting anything outside Quilt's folder. Never read or move token or login files.

The person can press **Do it myself** at any time; you then stop where you are and wait.

## The steps

Each step has a state: waiting, running, done, failed, skipped or needs approval. `hubctl install` prints them with the log's last lines; once the hub answers, it is the hub that keeps them. Mark a step as you go: `hubctl install note <step> <state> [why]`, and add what you read to the log: `hubctl install log <step> <text>`.

| # | Step (id) | What it does | What to check |
|---|---|---|---|
| 1 | Install the hub (`install`) | The app puts its hub in `~/.quilt` | `~/.quilt` exists and is the person's; the hub binary runs `--version` |
| 2 | Start the hub (`start`) | Registers the hub as a background service and starts it; macOS asks for a Login Items permission | `launchctl print gui/$(id -u)/lab.tatters.quilt.hub` shows it running; Login Items has Quilt on |
| 3 | Check the hub answers (`answer`) | The app reads the hub's socket | `hubctl install` answers; the end of the service log has no known failure |
| 4 | Connect agents (`agents`) | The agents get the hub's mailbox (their quilt MCP entry) | Each agent is found, logged in, and its entry is this hub's (the Connect agents step shows it) |
| 5 | Harness (`harness`) | Quilt's guidance and session hooks for the agents — recommended (ticked to begin with; skipping is the person's explicit choice) | The harness wizard in the window applies it: it stands on the window's right, at Connect agents and Add a node, until the step is done or skipped. Ask the harness question below and note the answer with `hubctl install note harness waiting <id>`, the choice's id in that row; the wizard opens on that path. Then ask the person to press **Preview** and **Apply n ticked** there (on the other path, **Approve and install**). You cannot apply it yourself: no command of yours writes the harness |
| 6 | Search engine (`uv`) | uv for the knowledge-base search engine: Quilt downloads the official release, checks its checksum and puts it in `~/.quilt/tools` | `uv` on the PATH or in `~/.quilt/tools`; Documents shows the engine's state. Without it, search is plain text |
| 7 | Other devices (`devices`) | Phone and Tailscale — optional | Tailscale running and logged in; a phone paired |

After the last step the window shows the first use: a terminal, HighFive, a node, search, in that order. The main button opens the first terminal.

## How a step ends

- **Done**: what the step checks is true.
- **Failed**: say what failed and why in one or two sentences, from the log, then offer the fix from the table below. A fix that changes the Mac waits for approval.
- **Skipped**: the person avoided it, or it could not be done and the person chose to go on. Say what will not work without it. A skipped step is listed in Home under To check; the person is not asked again.
- **Needs approval**: you asked for a command that changes the Mac and the person has not answered yet.

A step the hub reads itself cannot be marked otherwise. The hub answers, so 1–3 are done. An agent connected makes 4 done; with no agent signed in at all, 4 is **skipped · after sign-in**, and it moves on by itself once an agent signs in. 5 is done once an agent here has Quilt's guidance block and session hook in its own settings folder (or the other path installed there), and skipped when the person chose no harness in the wizard; until then it follows the marks. 6 is done when the hub finds uv, running while it installs it, and failed with its reason when the last install failed; Try again is then the install itself, with the person's approval, not a mark.

A step that stays stuck is asked about once, then left in To check. The one exception is the hub's start: nothing goes on without it.

## Known errors

| What you see | Why | Fix |
|---|---|---|
| The service registers but does not start; the log says the job requires approval | Login Items is off for Quilt | Open System Settings › General › Login Items (no approval: opening changes nothing) and ask the person to turn Quilt on. Quilt checks again every 3 seconds and goes on by itself |
| macOS refuses the registration | The person refused the Login Items prompt, or a policy blocks it | The same pane; then Try again. If a work profile blocks it, the hub cannot run as a service on this Mac |
| `bind: address already in use` | An older hub, started by hand, holds the hub's port | `lsof -iTCP:<port> -sTCP:LISTEN` (read). Stopping that process waits for approval; the other way is another port in the hub's settings |
| The hub's socket file is there but nobody answers | A hub that ended left `~/.quilt/hub.sock` | Move the old socket aside (not deleted) and restart the service — one approval |
| `permission denied` under `~/.quilt` | A file there belongs to another user (often an earlier `sudo`) | Say which file; fixing the owner needs the person's password, so it is theirs to do |
| The hub answers with an older version | The service still runs the hub from before the update | Restart the service (approval); the app then runs its own hub |
| The hub does not answer and the log names nothing known | Not known | Copy diagnostics from the window and stop: do not guess a fix |
| An agent is not found | It is not installed, or not on the service's PATH | Point to its install guide; after installing, Check again |
| An agent is logged out | Its own login expired or never happened | The window's **Sign in here**, or its own login in the window's terminal: `claude /login`, `codex login`, `agy` (first run) |
| An agent's quilt entry differs | The entry points at another hub or an old path | The Connect agents step rewrites only that entry, with a copy first (it shows the change before) |
| uv download blocked | `github.com` cannot be reached (a proxy, a firewall) | Check with `curl -sI https://github.com` and `curl -sI https://pypi.org` (read). Try again; or install from a file (the same URL and sha256, saved by the person); or skip and search as plain text |
| uv checksum does not match | The downloaded file is not the official one | Nothing was unpacked. Try again; if it repeats, skip and tell the person |
| Not enough disk space | Fewer free bytes than the step needs | Say how much is needed and how much is free; the person frees space |
| Tailscale is not running or not logged in | The other devices step needs it | Open Tailscale (no approval), or go on with this Mac only |

## The questions

Ask only these, one at a time, each with why it is needed and what will not work if avoided. Whatever the person avoids is marked skipped with the reason (`hubctl install note <step> skipped <why>`) and not asked again. An answer that goes on is noted on its step too (`hubctl install note <step> waiting <id>`), so the window opens on it. When no agent runs, the window asks the same questions as cards, in the same words.

| Question | Why it is needed | If avoided | Choices | Step |
|---|---|---|---|---|
| Answer approvals and questions on your phone too? | While you are away, an agent's approval or question waits for you; the phone answers it | Nothing reaches the phone; approvals wait at the Mac | Connect now · Later | `devices` |
| Use Quilt from outside home (Tailscale)? | Tailscale lets your phone and other computers reach this hub away from home | Other devices reach this hub only on the same network | Install Tailscale · This Mac only | `devices` |
| Which harness should your agents follow? | Recommended: with Quilt's guidance and session hooks, your agents use the hub's mailbox and boards on any Mac, not only this one. Your own instructions stay as they are | Agents reach the hub through MCP only and are not told to read its mailbox or boards | Keep mine, add Quilt's guidance — recommended (your instructions stay as they are; a short Quilt block that points to `hub_docs` goes at the end, and the session hooks go in every settings folder the hub knows, account folders included; id `own`) · strata-kit (id `strata`) · Skip — no guidance or hooks (`skipped no harness`) | `harness` |
| Set up the search engine (uv)? | It finds a node's documents by meaning | Search finds documents by their words only (plain text); everything else works | Install (one approval) · Plain search | `uv` |
| Notify you when an agent waits? | An approval or a question that waits is easy to miss | You see waiting items only when you open Quilt | On · Off | — |

## When the person takes over

Do it myself closes any approval you were waiting for; it is recorded as refused, because the person chose to do it themselves. The window then shows that step's own screen. If the person hands it back, read `hubctl install` again before doing anything.
