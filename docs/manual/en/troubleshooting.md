---
title: Troubleshooting and common questions
description: What to check when you cannot reach the hub, the default agent does not start, notifications do not reach the phone, or a terminal does not open.
---

# Troubleshooting and common questions

There are two places to look first. The question mark at the foot of the rail (**Guide**) shows what works and what is missing on the hub you are looking at, and where to fix it. **Settings › Setup** tells you which of the four stations of Setup needs work, with `needs attention` and one line of reason. Below are things you commonly run into and the way through.

## You cannot reach the hub

If the console cannot reach the hub you opened, a notice appears just below the top strip. It shows the hub's name and address, what happened and what to try. What happened is one of these: timed out, refused, name not found, key does not match, or the hub on this machine is off.

![The notice when a hub cannot be reached: which hub, what happened, what to try, with retry and connection. The socket path is masked.](/captures/guide/hub-unreachable.webp)

- Check that you are on the same network, or that Tailscale is on at both ends.
- Check that the hub's Mac is awake.
- If you have just moved to another network, wait a moment: the app looks for the hub's other addresses by itself ([The phone and devices](phone.md)). `answered with another key` means the hub at that address is not the one you paired with.
- If the hub you cannot reach is on this machine, start it in `Settings › Install, update and backup`.
- `retry` asks again at once, and `connection` opens the connection panel. Open `original error` to see the original text of the error.

When the hub answers again, the notice goes away by itself.

## The default agent does not start

- **"not started yet — the first message starts it"** is not an error. Send the first message and it starts.
- If the agent is not on the hub's machine, a card appears on the Summary. Install it with `copy the install command` and press `restart`. To make another agent the default agent, choose it in `Settings › Agents and models › Default agent` and press `save and restart the hub`.
- If the login has expired, log in again in a terminal (`claude auth login`, `codex login`, `agy`). `check again` in `Settings › Agents and models › Default agent` reads the state again.
- The hub also finds agents installed with nvm, asdf or Homebrew on the login shell's PATH. If it still cannot find one, write the path in Default agent's Advanced › command.

## Notifications do not reach the phone

1. Look at the `push` row at the very top of `Settings › Notifications` on the phone. If it is `off`, it says what is missing.
2. The push key must be in the hub's home folder. If you installed the iPhone app through TestFlight, it needs the production key. Android needs `fcm/service-account.json` ([The phone and devices](phone.md)).
3. While you are at the console on the Mac, pushes are deliberately not sent.
4. If the system's notification permission is off, turn it on in the Settings app under Notifications › Quilt. Use `send a test notification` to check that notifications get through.
5. If notifications arrive late on Android, allow background activity in Quilt's battery settings.

## The connection code does not work

A code can be used only once, within 10 minutes. If time has run out or it has been used, make a new one. Paste codes for phones and consoles into `Settings › Devices and other hubs › Connect to a hub`. Paste codes for other hubs into the folded field at the bottom of the connection screen of `Connect another hub`, the fourth station. Also check that the hub is accepting other devices (`let other devices in`).

## Another hub will not connect

- If the other side is `no answer` in the find list, that machine has no Quilt, is off, or is not listening. Turn on `let other devices in` on that machine. Both sides must be listening.
- The person on the other side must press `allow` within 10 minutes. Check with each other that the four digits are the same.

## An approval does not come to the Inbox

- The approval rules may have set that call to allow or deny. Use `Try it` in `Settings › Approvals and safety › Node approval rules` to see which rule decides.
- If HighFive is on, it may have answered for you. Check in the Inbox's Decided whether the one who decided is `HighFive`.
- Work between sessions is not in For you but in the Agents chip.

## A terminal does not open

- If Terminals says it cannot be used, the hub has no keeper process (`quilt-term`). Update the hub.
- If, after updating the app, the new version says it does not match the old keeper process, finish the work in your open terminals and restart the computer. Restarting ends the open terminals and the old keeper process, and the terminals you open after that run on the new one.
- On another device, a terminal opens only after you turn on machine terminals for that device on the hub's machine.
- When you reboot the machine, terminals are gone.

## The Mac will not let the app open

The Mac app is notarized by Apple, so this usually means the copy did not come from the release page. Download Quilt.dmg again from the [latest release](https://github.com/team-tatters/quilt/releases/latest). If macOS still blocks it, Control-click it in Finder and choose Open, or click Open Anyway in System Settings › Privacy & Security.

## Something is wrong after an update

`hub rollback` goes back to the binary of the most recent backup. To roll back the settings too, use `hub rollback --files` ([Install, update and roll back](install.md)).

## Common questions

**Does Quilt send my code or conversations anywhere?** No. The hub runs on your machine and agents run on your subscription. Traffic between devices and the hub uses TLS and goes over a private network such as Tailscale. A push's text holds only what happened and who.

**Do I need an API key?** No. Agents run on the login of that machine's user.

**Can I keep several hubs on one machine?** Yes. Add them in `Settings › Devices and other hubs › Hubs this app opens`. Each hub has its own settings, nodes and policy.

**Can I run more than one default agent?** You choose one. Attach other agents as terminal agents with Connect agents, or run them in nodes.

**Can I use just the phone without a hub?** The phone is a screen for looking at a hub, so you need at least one machine running a hub.
