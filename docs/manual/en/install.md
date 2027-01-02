---
title: Install, update and roll back
description: How to set up a hub on a Mac, a Linux desktop, Windows and a Linux server, move to a new version, and go back to the previous one. What works on each operating system.
---

# Install, update and roll back

On any operating system, setting up the hub is the same `hub init`. On a Mac and a Linux desktop, the app shows it as a screen in `Settings › Install, update and backup`. On Windows, one `install.ps1` line runs it. On a Linux server with no screen, you run it in the shell. Running it again on a hub that is already set up is an update. An update first says what changes and backs up the settings and the previous binary. `hub rollback` takes the update back.

## What you need

| Machine | What it needs |
|---|---|
| Mac | Apple silicon. One agent to use as the default agent (Claude Code, Codex or Antigravity), installed and logged in. Tailscale to connect other devices. Docker Desktop for container nodes, QEMU for VM nodes, tmux for shell sessions |
| Linux desktop | The app has not yet been checked on a real machine (below). One agent and Tailscale. `wl-clipboard` or `xclip` to paste images into the terminal. KVM and QEMU for VM nodes, Docker for container nodes |
| Windows PC | Claude Code, Tailscale. With Git for Windows, shell sessions run in bash |
| Linux server | One agent and Tailscale. KVM and QEMU for VM nodes |
| A server to attach as a view-only computer | A route to the hub (Tailscale or similar) and `curl`. No agent needed |

## Mac

1. [Download Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg) (Apple silicon), open it and move Quilt to the Applications folder.
2. Open Quilt. The Mac app is signed with Developer ID and notarized by Apple, so macOS only asks once whether to open an app downloaded from the internet.
3. If there is no hub, the first-install review in `Settings › Install, update and backup` appears. Check the default agent, other devices, the background service and what the default agent may do, and press `set up the hub`. The detailed steps are in [Getting started](getting-started.md).

If you need VM or container nodes, the Virtual machine nodes and Container nodes groups on the same page show what is missing, and you get the images there too.

The **Permissions** group on the same page shows what macOS has allowed Quilt: Files and folders (Full Disk Access), Screen recording (agents that take screenshots), Automation (agents that work other apps), and Local network. On each row, `Open System Settings` opens that place in System Settings.

A Mac hub set up with the app is a program inside the app, and the app registers it as its own login item (a launchd agent). That is why the hub shows as Quilt in Login Items and in the permission lists of System Settings. When you update or move the app, the app registers the hub again the next time the app starts.

## Linux desktop

The same app and the same screens as on the Mac. Releases come in two forms.

- **AppImage**: make it executable (`chmod +x`) and open it. The app notices new versions by itself, and you update with `download and restart` on the app row of Install and update.
- **.deb**: install it with `sudo apt install ./Quilt_….deb`. For a new version, download it by hand and install it again.

The hub runs as a systemd user service. To keep it running after you log out, an administrator runs `sudo loginctl enable-linger <user>`. The app does not install system packages by itself; if something is missing, it shows one `sudo apt install …` line. The Linux desktop app's code is complete, but building and running it on a real machine has not yet been checked.

## Windows

Unzip the release zip (`quilt-windows-amd64.zip`) and, in PowerShell in that folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

It unblocks the files, checks Claude Code and Tailscale, and runs `hub init`. `hub init` sets up the hub as a scheduled task that starts under your account when you log in, with no administrator rights. Then the script prints a connection code for the machine named with `-Device`. A Windows hub is a hub without the app, so paste that code into `Hub without the app` in the Mac console. The field is in the `Advanced — an address not listed · a hub without the app · a connection code` fold at the bottom of the connection screen of `Connect another hub`, in the fourth station of `Settings › Setup` ([Handing off work and connecting hubs](handoffs.md)).

## Linux server

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

The hub runs as a systemd user service. To add the first node, run `hubctl piece add <name> --folder <folder>`. What the app's review screen does, the shell does with arguments.

```bash
hub init --plan          # what changes and what stays, lead candidates and logins. Changes nothing
hub init --lead codex    # sets up with the chosen lead: auto (default), claude, codex, antigravity, none
hub init --listen none   # does not accept other devices
```

## A server as a view-only computer

On a Linux server that should only send its environment, without setting up a hub, install just `quilt-piece`. In Add a node on the hub, choose `Another computer` › `It connects from its side` and tick `Send only — it sends its state and lists, and runs nothing`. The hub then gives you a line to paste on the server ([Nodes](pieces.md)).

## What works on each operating system

| Feature | Mac | Linux | Windows |
|---|---|---|---|
| First install | The app, or `hub init` | The app on a desktop, `hub init` on a server | `install.ps1` |
| Hub as a service | The app's login item (launchd). Set up with `hub init`, it is a launchd service | systemd user service | Scheduled task (no administrator rights) |
| Shell sessions | tmux | tmux | bash with Git Bash, otherwise PowerShell |
| Terminals in the app (keep running when closed) | Yes | In the build, not yet checked | No |
| Container nodes | Docker Desktop | Docker | Docker Desktop (WSL2), not yet checked |
| VM nodes | QEMU + HVF | QEMU + KVM | No |
| View-only computers (server side) | No | Yes | No |
| Console app | Yes (notarized) | AppImage and .deb, not yet checked | Code only, not yet checked |

If you try to use a feature that is not there, you get an error saying the feature is not available on this platform yet.

A flow's command step on a Windows node needs Git Bash: without it, or with `QUILT_WINDOWS_SHELL=powershell` set, the step stops and says why.

## Updating

Running the same install again is an update. When the hub is older than what the app carries, the installed Mac or Linux app updates it by itself as it starts, and the Summary says how it went; if it failed, the Summary says why, with `try again`. Where the app cannot do it, such as a hub you run by hand, the Summary shows an `update the hub` line instead. Press it, and the Update the hub box at the top of `Settings › Install, update and backup` shows, before you press anything:

- **What changes**: the binary version, the approval rules mod, the image materials, a restart.
- **What stays**: settings, approval rules, tokens, the hub key, devices, state, records and nodes.

Before replacing the binary, an update copies the settings, tokens, keys, state and the previous binary to `~/.quilt/backups/<time>-<previous version>`, and keeps the latest three. When it finishes, it checks and reports that the settings, policy, tokens and keys are unchanged. In the shell, `hub init --plan` also says what changes and what stays. Other hubs on this machine that were running are also restarted with the same binary. Open terminals are not cut off by an update.

### What changed and what to do

Each release has a change record: what is new, what changed, what was fixed, and what to do after updating. Before you update, the new release's card in `Settings › Install, update and backup` shows three lines of the change record, what to do (what you must do first) and `Full change record`. A release made before change records shows only its notes.

After an update, the first time the hub runs the new release it leaves one notice in the Inbox, `Quilt was updated: what changed and what to do`. If you skipped releases (1.0.0-beta.14 to 17), they are in one notice, a part each ([Inbox](inbox.md)). The console also shows it once: a small window at the top right (from the bottom on a phone). If there is something you must do, or you skipped releases, the update page opens instead.

When the phone app is older than the hub, a line under the phone's top bar says so (`Hub 1.0.0-beta.17: update this app to use what is new`). The Mac's row for that phone in `Settings › Devices and other hubs › Phones and computers` says the same. A connected hub of an older release has the same line on its card. An agent that first attaches after the update is told once which tools changed, and reads the change record with `hub_docs`.

## Rolling back

```bash
hub rollback            # to the binary of the most recent backup
hub rollback --files    # settings · tokens · keys · state too, from that backup
hub rollback --list     # list of backups
```

Rolling back without `--files` keeps settings you changed after the update. To take just one setting back, restore that version in `Settings › Install, update and backup › Backup and moving`.

An update backup also holds a copy of `quilt.db`. `hub rollback --files` does not delete the current `quilt.db`: it moves the current file into `replaced/<time>/` and puts the backup's copy back. The release that moved the records into `quilt.db` (2026-12-15) brings in the old files (`transcript.jsonl`, `terminals.json`, `state.json`) once, when it first starts. That release also keeps writing those files. So if you roll back to the release before, the records, mail and state of the time between are still there. When you update again, what the release before wrote meanwhile is brought into `quilt.db` too.

## The hub's home folder

Everything the hub uses is in `~/.quilt` (`%USERPROFILE%\.quilt` on Windows). Additional hubs on one machine are in `~/.quilt/appliques/<name>/`, laid out the same way. Do not edit files in this folder by hand; change them through the app's Settings or `hubctl`.

| Location | Contents |
|---|---|
| `hub.json` | Settings for the hub, agents, nodes and jobs |
| `policy.json` | The approval rules |
| `operator.token` | The person's (operator's) token. It never leaves this machine |
| `quilt.db` | Records, terminal mail and hub state (from the 2026-12-15 release). When the records pass 200 MB, the oldest move to `quilt-archive-<date>.db` beside it and are not deleted. See the sizes in `Settings › Install, update and backup › Storage` |
| `history/`, `backups/` | Previous versions of the settings, backups from before updates |
| `lead/work/` | The folder the default agent works in |
