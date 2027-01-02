# Security

Quilt runs on your own machines. Each hub starts agent sessions on the login of its machine's user and keeps its
settings and keys in that user's home folder. Your other devices (the phone app, another Mac or PC, another hub) reach a
hub only after you pair them with a connection code, over the network you chose for that hub. The approval rules decide
what an agent may do without asking and what waits for you in the Inbox.

## Reporting a vulnerability

Please report a vulnerability privately through GitHub's security advisory form, not in a public issue. Use **Report a
vulnerability** on this repository's Security tab, or go to
https://github.com/team-tatters/quilt/security/advisories/new. Include:

- the Quilt version (Settings › Install, update and backup shows it) and the operating system,
- what an attacker can do, and from where (the same machine, the local network, the tailnet, the internet),
- the steps to reproduce.

As soon as we can look at your report, you will get an acknowledgement, and then a fix or a plan. Please give us a
chance to ship a fix before you publish details.

## Supported versions

Fixes go into the next release, so the latest release is the supported one. The desktop app checks for a new version by
itself, but downloads and installs it only when you press `download and restart` (Settings › Install, update and backup).
The phone app does not check; update it where you got it.

## In scope

- A device or hub reaching a hub, its sessions, files or terminals without being paired, or beyond the rights that
  device or hub was given.
- An agent getting past the approval rules: running something the rules block or should ask about, without a person's
  approval.
- A node (container, virtual machine, remote machine, read-only server) reaching the hub or other nodes beyond what
  it was set up for.
- Keys, tokens or connection codes leaking into logs, screens, notifications, shared files or artifacts.
- The update path: an update the app would accept that was not signed for Quilt.

Weaknesses in the agents themselves (Claude Code, Codex, Antigravity) or in Tailscale belong to their makers.
