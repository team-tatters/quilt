---
title: Handing off work and connecting hubs
description: Sending, asking and handing off between sessions, and how to connect to another machine of yours or a colleague's hub. Full trust and Send work, permissions item by item, how messages reach their target, and the connection card.
---

# Handing off work and connecting hubs

Sessions pass work in three ways: **send**, **ask** (the answer comes back in the same call) and **hand off** (the receiver closes it with a result). Who handed what to whom stays in the record all the way through. When you connect another hub (another machine of yours or a colleague's machine), you hand work to its sessions in the same way. Hubs find each other and ask, and they are connected when the person on the other side checks that the same four digits show and allows it.

## Handing off work between sessions

- **Talk to an agent in a terminal.** Tell an agent attached through the terminal bridge what to do, and it uses the hub's tools (`hub_send`) to send, ask or hand off work to other sessions. The default agent's input is locked at first, so give work through a terminal ([Hubs and the default agent](appliques.md)).
- **Ask with @name.** Write something like `@codex-1 …` in the input on a session's screen to ask that session. A session on a connected hub is `@<hub>/<name>`.
- **Send… in the Inbox.** Choose among the sessions of this hub and of connected hubs, and send a message or question. `Hand off work` on the Summary opens the same panel.
- **Split across several terminals.** For a large piece of work, an agent in a terminal becomes the builder and puts up a plan, and a person checks it and runs it ([Work split](work-split.md)).

Work a session handed off gathers in the **Handed out** tab and the sent list of that session's screen, and the Summary counts work not yet closed as `open handoffs`. Rows that passed between sessions are behind the Inbox's **Agents** chip, and open work says how far it has got ([Inbox](inbox.md)).

**Explain: look before you hand off.** Every place you send work out has `Explain` to the left of the main button. Press it for an estimate of what that work will do. The estimate has five parts: What you need to do, What will happen, What will change, What may ask you, and Risks and unknowns. Facts the hub knows and the model's guesses are marked separately, and nothing is run.

## Connecting hub to hub

### First: open this hub

For one hub to reach another, both hubs must listen on the private network. Press `let other devices in` in the Other devices group of `Settings › Install, update and backup`, and the hub listens at this machine's Tailscale address and restarts once. For a machine without Tailscale, and for Reach, which changes how the hub is reached, see [The phone and devices](phone.md).

### Find, choose, ask, and be allowed

Open the fourth station of `Settings › Setup`, **Other devices & hubs**, and choose `Connect another hub`. Every way in to connecting opens this one station with that branch already chosen. The ways in are `Connect a hub` in the command palette, the `+` in the Hubs panel, the same button at the head of `Settings › Devices and other hubs › Hubs this app opens` and `Settings › Devices and other hubs`, `Settings › Devices and other hubs › Connect to a hub`, and connection in the strip at the bottom of the screen. When you open the station from one of those places, its head says `Setup · station 4 of 4 · opened from <that place>`, and the back button (`Back to <that place>`) returns you to that place. The screen has four steps: Find, Check who, Rights and Test. What is already connected is in `Settings › Devices and other hubs › Other hubs`. On the phone you cannot choose this branch; connect from a machine that has a hub.

1. **Find.** The hub asks the machines on the private network whether Quilt answers. Each row has the machine, operating system, Quilt version and either a `Pick` button or a state (`Connected already`, `No Quilt`, `Offline`, `Other key`). On a network other than Tailscale, write addresses in `Addresses to look at`, under `Advanced — an address not listed · a hub without the app · a connection code`.
2. **Choose.** Press `Pick`, check which hub it is, and press `Next`. Then choose whose machine it is (`Mine` or `Someone else's`) and, under `How much?`, what to allow.
   - **Everything both ways** — each side reads the other's sessions, Inbox and records, work sent runs at once, and each side uses the other's terminals, files, nodes and settings. Someone else's machine does not receive nodes and settings.
   - **Only send work** — each side can only pass work to the other's sessions, and that work waits in the other side's Inbox until they let it in. No screens and no terminals.
3. **Ask.** Press `Ask <other side>` and four digits and the time left appear. The request goes into the other hub's Inbox, and a push goes to the phones paired with that hub.
4. **Allow.** The person on the other side sees on that row of their Inbox who it is, what each direction allows, and the four digits. If the digits are the same as on this side's screen, they press `allow`. This side's screen changes to `Connected with <other side>`. If they `deny`, or nobody answers within 10 minutes, nothing changes. Then this side's window shows what each side may do. The buttons are `Open <other side>` (or `Done` when there is no screen to open) and `Connect another`. Change what is allowed later, on the hub's card.

![Connecting another hub with Send work, ask first: both sides only pass work to each other's sessions, and that work waits in the Inbox until the receiving side lets it in.](/captures/guide/handoffs.webp)

Even between your own machines, nothing connects without the other side's permission. Not every machine that shows up as the same Tailscale user is yours. Agents and HighFive do not decide this request for you.

### Your machine, or someone else's?

Choose `Someone else's` and the choice changes to Only send work. If you would give this machine's terminals to someone else's machine, a warning appears once. It means anyone using that machine could open a shell on this machine and run anything as you. You must confirm by pressing `give <other side> this machine's terminals` before you can ask. Each hub keeps the `Someone else's` mark on its own side only.

### Choosing item by item

Choose `Choose each` to turn items on and off one by one for each direction (that side → this side, this side → that side). The items start as the choice before it left them.

| Group | Item | Meaning |
|---|---|---|
| Read | sessions | The other side's list of sessions and their state |
| | Inbox | What is waiting between the two hubs |
| | activity | Output and conversation history |
| Write | send work | Passing work: `Not taken`, `Waits in the Inbox` (until let in), `Runs at once` (runs straight away) |
| | terminals | That machine's shell |
| | files | Sending files to that machine. Files someone else sent wait in the Inbox ([Sending files](files.md)) |
| | nodes | Making, changing and running nodes, including decisions in the Inbox |
| | settings | Settings |

Someone else's machine cannot receive this machine's nodes and settings, and those two fields are locked and show the reason. Only the person on this side can widen what the other side may do here, so the other side's screen can only narrow those permissions.

## After connecting

A connected hub joins the Hubs panel as one row, and shows as a **connection card** in `Settings › Devices and other hubs › Other hubs`. The card has when and by which route (same machine, Tailscale direct or relay) it was connected, and two sentences: "this side → that side" and "that side → this side".

- `Change rights…` changes permissions. This side can only reduce what it may do on the other side; increasing it is done by the person on the other side.
- `Disconnect…` asks once, then deletes the other side's token and its place in the Hubs panel on both hubs.

**When an address changes.** Connected hubs know each other by their keys. Each time they greet, they exchange the addresses where they can be reached. When one side changes its network profile in Reach, it tells the connected hubs its new address at once. A hub that cannot be found at any address stays on its card with its old address. Write the new address on that card and press `Use this address`. The hub then asks the hub it reached for the current addresses of the other connected hubs and fixes the lost connections too. When two or more are lost, a line above the cards says so; fixing one is enough. An address that answers with another key is not taken.

**A hub connected with Send work.** You cannot open its screens, so its row in the Hubs panel is marked `sends work only` and does not open when pressed. Send work from the end of the Inbox's `Send…` list (`<hub>/<session> · sends work only`). The work runs when the person on that side lets it in, or when their Cover does: that happens only if they chose to let Cover take in what someone else's machines send ([HighFive and Jobs](highfive.md)). When an answer comes, the answer appears in this side's For you. If they refuse, the work closes with their note; if the other hub is not reached within a day, the work closes as cancelled.

## How messages get there

Where work sent to a terminal on a connected hub goes depends on whether that terminal is open to other hubs.

- **Open and closed terminals.** The topic editor at the head of a terminal has a `Show in other hubs' Inbox` switch. Turn it on and other hubs see that terminal by its project and topic, and what they send reaches it. Turn it off (the default) and other hubs see only its name, as `closed`, and work they send waits for a person in this side's Inbox (`held`). The person lets it in to that terminal or another session with `Let in`, or refuses it with `Refuse…`. Cover never lets in what another person sends to a closed terminal.
- **Straight through between your own machines.** What comes from another machine of yours connected with Full trust goes straight in, even to a closed terminal.
- **Sending to a person.** `<hub> — its person` in `Send…`, or an agent's `hub_send` (target `<hub>/person`), goes to that hub's person rather than to a session. It is a `message` row in the receiving Inbox. It goes into no session until that person chooses `Done` (read; the sender's work closes), `Reply…` (the answer goes back to the sender) or `Hand to a terminal…` (hands it to a terminal on that side).
- **How far it has got.** In the Agents chip of the sending side's Inbox, open work says where it is now with words such as `on its way to <hub>`, `waits for the person on <hub>` and `delivered, not answered yet` ([Inbox](inbox.md)). If the other hub refuses the work, you get the refusal and its reason in the Inbox and as a notification.

## Hubs without the app connect with a code

A Linux server with no screen, or a Windows hub set up with `install.ps1`, has no screen to receive requests. Connect such a hub by pasting a code into `Hub without the app`, in the `Advanced — an address not listed · a hub without the app · a connection code` fold at the bottom of the Connect screen.

| Hub | On that side | Code |
|---|---|---|
| Linux server | `bin/hub init`, then `bin/hubctl pair code <this appliqué>` | Put the printed code in the field on this side |
| Windows hub | `install.ps1 -Device <this appliqué>` | Put the code the script printed in the field on this side |

A connection code can be used only once, within 10 minutes. Connections between devices and hubs use TLS 1.3, and the key exchange is X25519MLKEM768, which layers a quantum-resistant method on top.
