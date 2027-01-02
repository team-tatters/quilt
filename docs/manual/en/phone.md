---
title: The phone and devices
description: How to pair the iPhone and Android apps with a hub, approve from a push, and attach a Mac or PC that has only the app. Permissions per device.
---

# The phone and devices

The phone is a screen that shows the sessions, Inbox and terminals of the hub it is paired with. Even with the app closed, approvals and questions come as pushes; tap the notification and decide with your thumb. A Mac, Windows or Linux PC running only the app, with no hub, is likewise a **device** that attaches to a hub on another machine. A device attaches with a one-time QR or link, and once attached it uses its own token without a password.

## Getting the app

- **iPhone.** Get it through TestFlight. Accept the invitation in the TestFlight app and install it; on the home screen it shows as Quilt (its name in App Store Connect is Quilt Agent Hub).
- **Android.** Move the signed APK file to the phone and open it (Android 10 or later). If Android asks whether to allow installing unknown apps, allow it. For a new version, install an APK signed with the same key over the existing app, and the pairing and settings remain.
- Install Tailscale on the phone too, and log in.

## When you first open it

A phone app not attached to a hub yet opens on its own first screen. First, that screen says the phone app is a remote for Quilt on your computer and does nothing on its own. The phone app needs the Quilt app running on a desktop (Mac, Windows or Linux), with the phone connected to that desktop app. Then come three steps.

1. Install and open Quilt on the desktop where your agents run.
2. On that machine, open Add a device. It shows a QR.
3. Point the phone's camera app at the QR. Quilt opens and asks which hub it is before it connects. A link sent from the Mac and opened on the phone works too.

There is no QR scanner inside the app. When the built-in camera app reads the QR, Quilt opens through a `quilt://` link, and the app asks which hub it is before it connects (see "Pairing a phone" below). When opened by a link, Quilt goes straight to that question and skips the first screen.

Before the phone is connected, the ≡ menu holds Terminals, Inbox, `No hub yet` and Settings. The Terminals and Inbox screens each say in one sentence what they show once connected, and each has a `Connect to a hub` button that goes back to the first screen. `no hub` in the middle of the top bar opens the first screen too. The first screen also says that to reach the Mac away from home, both the Mac and the phone need Tailscale logged in with the same account, and shows `Get Tailscale`. It also warns about using the same Wi-Fi only. If you cannot point the camera at the QR, open `Advanced — paste a link` and paste the link copied on the hub's machine. `Settings › Devices and other hubs › Connect to a hub` in Settings is the same place.

When a link does not connect, one sentence says what to fix, and the hub's own words are folded under it in `the hub's words`.

- Not a whole link: copy it again from the hub's machine, all of it.
- Already used or expired: a QR and its link work once, within 10 minutes. Make a new QR on the hub's machine.
- The hub did not answer: check that its machine is awake and that the phone is on the same network (or Tailscale).

### Preview: looking around without a hub

`Look around` at the foot of the first screen shows Inbox, Home and Terminals with made-up data the app carries. Every screen has a "Preview — not a real hub" band at the top, and buttons that would decide, such as Approve, are off and say why. The preview sends nothing to a hub or to the network. `Leave preview` goes back to the first screen.

### Reconnect

When the hub no longer takes an attached phone (because the device was removed on the hub's machine, or its token expired), the phone shows **Reconnect** instead of the first screen. That screen shows which hub it was and one sentence on what does not work. Make a new QR on that hub (Add a device) and connect again. `Connect to another hub` forgets this hub and goes to the first screen. When the hub only does not answer for a while (the Mac went to sleep, the network changed), the connection stays, and you use `retry` in the notice under the top bar.

## First: let the hub accept other devices

On the hub's machine, press `let other devices in` in the Other devices group of `Settings › Install, update and backup`. The hub listens at this machine's Tailscale address and restarts once. If you turned on `let other devices in` at first install, this step is already done.

**A machine without Tailscale.** `let other devices in` offers this machine's private-network address (for example `192.168.0.12:7788`) instead of a Tailscale address, with a warning that anyone on that network can reach this port. The same holds on a public Wi-Fi such as a café's or a hotel's. A device still needs a QR or link made here to get in. With no private-network address either, you cannot let other devices in, and the screen says why. Installing Tailscale is the safest way.

### Choosing how it is reached: Reach

`Choose how it is reached…` in `Settings › Network` opens the Reach window.

1. **Find** shows the address the hub listens on now and the network profile in use. `Scan` only reads this machine's addresses and writes nothing.
2. **Choose** puts Tailscale first, as recommended. IPv4 addresses and DNS names appear only with `Also offer IPv4 addresses and DNS names` on, and choosing one adds a warning of who can reach that port. Tick `I understand who can reach this port` to go on. Profiles saved before are under `Saved profiles`.
3. **Changes** shows each setting that changes, now and after, side by side.
4. The way you chose is saved as a network profile and used at once. The hub moves its listening address without restarting and tells the connected hubs its new address. `Undo` in **Check** goes back to the profile used before.

Save the places you move between, such as a home LAN, tailnet A and tailnet B, as profiles; when you move, pick one in Reach. A profile changes only when a person picks it. You can also edit `hub.network_profiles` in the settings file directly.

## Pairing a phone

1. On the hub's machine, open **Add a device**. The same station opens from any of `Settings › Devices and other hubs › Hubs this app opens`, the head of `Settings › Devices and other hubs`, the command palette, or the Other devices & hubs station of `Settings › Setup`. Opened from one of them, its head says where it was opened from (`opened from …`), and the back button returns there. While the hub does not accept other devices yet, a **Network** step comes first: three paragraphs on what Tailscale is and why it is needed, then the way to choose. `Use Tailscale` ticks three things from their real state: installed on the Mac, logged in, and the phone seen on the same tailnet. It reads them again when you come back to the app, and `Continue` turns on once the Mac is on the tailnet. `Same Wi-Fi only` says that the phone will not reach the Mac away from home and warns about public Wi-Fi; you tick the warning to go on. A hub that already accepts devices shows the same checks from `How a phone reaches this Mac` on the **What** step.
2. Choose phone as the device kind, and the **Connect** step shows a QR. Above the QR are the name the phone will show this hub by (its alias) and `Rename`. Below the QR is `Copy link`, and the text to paste when the camera cannot be used is folded under `Advanced — paste on the phone instead`.
3. Point the phone's camera app (the iPhone's built-in camera, for instance) at the QR and Quilt opens. If you cannot, paste the link or the text on the phone's first screen or under Advanced in `Settings › Devices and other hubs › Connect to a hub`. That place names where the QR is made: `On the hub's machine: Settings › Setup › Other devices & hubs.` Before it connects, the phone cannot know which machine (Mac, Linux or Windows) the hub is on, so it says only "the hub's machine".
4. The app does not connect at once; it first shows which hub it is: the hub's name, address and the start of its key pin. If it is your hub, `connect`; if not, `cancel`.
5. Back on the hub's machine, the same window waits for the QR to be used and then asks `<device> is connected — what may it do?`. Above it are two names, the hub's and the device's, each with `Rename`. A name is not a secret. Rename the hub or device on either side, and the other side's device list and notifications show the same name. Below are this machine's terminals, the nodes whose terminals the device may open, and where the device's notifications are chosen (on the phone, in `Settings › Notifications`). Everything starts off; `Done` saves what you turned on and closes. If the QR runs out unused, the window says you can set this later in `Settings › Devices and other hubs`.

![Quilt on the phone after scanning the QR code: the hub's name, address and key pin, with connect and cancel.](/captures/guide/phone.webp)

A QR and its link work only once, within 10 minutes. If you scan one already used or expired, the app says why and does nothing, so make a new one. The phone holds the token of one hub only. Other hubs connected to that hub show under Hubs in the ≡ menu, through that hub.

## When the network changes

A phone, or a PC with only the app, knows its hub by its key, not by its address. It keeps the addresses in the connection code and the ones the hub tells it. When the address it holds stops answering, it greets the others with the same key. If the hub is at none of them, the device asks the other hubs it reaches directly for the address of that key. Once found, it moves to that address quietly and carries on, so there is no need to pair again.

If an address answers with another key, that hub is not used and the connection line says so (`… answered with another key`). This means the hub at that address is not the one you paired with. If you set the hub up anew, pair again with a new QR.

## Using it on the phone

The phone is a remote: the terminal you are working in takes the whole screen, and everything else is one tap away.

**The top bar** is the same on every screen. On the left is ≡, the menu of areas. On the right is the Inbox icon with the number waiting for you; it opens the Inbox as a sheet from any screen. In the middle is what you are looking at:

- **On a terminal**, the terminal's name, hub and state with ▾. Tap it for the list of terminals, grouped by hub: each row with its state word and ×, `New terminal on <machine>` for each hub, and the terminals that ended folded under `Past terminals`. × ends the terminal and always asks first; an agent's terminal can end with or without writing a handoff. Swipe sideways on the name to go to the next or previous running terminal. Hold a row for +30 min, `Change to watch only`, `Take back`, `Share with…` and `Reorder`.
- **Elsewhere**, the name of that area. On a hub screen and on Flows, Artifacts, Documents and Security, ▾ picks the hub when there is more than one; on Boards and on a board, ▾ picks the board.

**The strip under the top bar** is on a terminal only, and shows topic, account, Files, Boards and ⚙.

- **Topic** opens `Name, topic and icon`: the name, topic, repository, whether it shows in other hubs' Inbox, and the icon.
- **Account** (for Claude and Codex) opens the agent's accounts with what each has used, `Sign in or add an account…`, and `Hand work to another agent…`, which opens Send….
- **Files** opens the terminal's folder over the whole screen. Hold a file or press its `…` for `Put path in terminal`, `Put as @path`, `Copy path` and `Open in viewer` ([Terminals](terminals.md)). Files is there only when this phone may open that machine's terminals and the hub is new enough to show their files.
- **Boards** opens a sheet from the bottom with what the drawer beside a terminal shows on a desktop. It shows one board: what waits on you first, then this terminal's work, the lanes to the goal and the other boards ([HighFive and Jobs](highfive.md)).
- **⚙** opens the terminal's settings. First come what runs in it and its model, what it is attached as, its account, usage, context and state. Then come `Name, topic and icon…`, `Switch account…`, Boards, `Show in other hubs`, `Terminal bridge`, `Copy folder` and sharing, with `End terminal…` at the very bottom.

**The ≡ menu** comes in from the left. From the top, the menu lists Terminals, Inbox, Boards, Hubs (one row per hub), and More. Under Terminals are up to four recent terminals you can go straight to, along with `Show all · New terminal`. Under More are Agents, Nodes, Flows, Artifacts, Documents, Security and Settings. Where you are now is highlighted. Hold a hub row to reorder the hubs.

**Choosing an area** closes the menu and the area takes the whole screen. At the top of it, `Back to <terminal>` returns to the last terminal you looked at. Terminals goes to the last terminal; with none open, it opens the terminals screen, whose tabs are Open, Past and Bridges. Under Past, `Clear past terminals` hides them on this phone and deletes nothing. A hub opens its screen with the same tabs as on the desktop (Summary, Activity, one per default agent) and `Settings ↗`. Under the hub's name, the Summary says where the hub runs and its version (for example `Quilt 1.0.0-beta.35`); `Settings › Appearance › This hub` shows the version too. Agents and Nodes are lists grouped by hub.

**Boards** gives each open board a row showing its lead terminal and what it is doing, the next step, and what waits for a decision or is blocked. Boards that no terminal leads, or whose lead is not connected, come first. `Boards by hub` and `Start a new goal` are below the list. A board opens on `Your turn`; the `Flow` and `Board` tabs are at the top. The `Board` tab's column buttons and its `View` and `?` sheets are described in [HighFive and Jobs](highfive.md).

- **Inbox.** The icon's sheet shows what waits, and you decide approvals right there with Approve, Deny (with a note) or Later. `Open Inbox` opens the whole Inbox, as Inbox in the ≡ menu does. In the Inbox, what needs your hand comes first, and what you only need to read is below it.
- **Terminals.** There is a key bar and a text input field, and you can attach photos and files ([Terminals](terminals.md)). Holding the text gives Copy, Copy as shown, Paste and Select All.
- **Settings.** Shows that hub's settings. Steps that can be done only on the hub's machine say "Applies on <machine>". The exception is changes to skills and plugins, which you can also apply from a paired phone ([Skills and plugins](skills.md)).

**Back on Android** closes the nearest thing first: a sheet, then the terminal list or the ≡ menu, then the area screen, which goes back to the last terminal. On a terminal, back puts the app in the background.

![On the phone: codex-1 wants to run a command. Approve it, deny it with a note, or put it off until later.](/captures/android-phone-approval-412.webp)

## Push

A paired phone rings even with the app closed. The hub sends directly, to the iPhone through Apple's push service (APNs) and to Android through Firebase Cloud Messaging (FCM). There is no other server in between.

- Choose what to be notified about in `Settings › Notifications` on the phone. Every switch is on at first except `between agents: work handed on or answered`; an answer to what you asked, something shared with you and work that did not arrive are under `for you`. The hub keeps this choice for that phone.
- The `push` row at the very top of the section says how things stand now: `on (APNs production)` or `on (FCM)` means it is sending; `off` says what is missing.
- A push's text holds what happened and who (for example `claude.main asks to run a tool`). A proposed work split adds its title, and a decision on a board adds the card and the start of its question. A tool's arguments and output are not included, because they would pass through Apple's or Google's servers. Open the app to see the content.
- When a person is at the console on the Mac, the hub holds back and does not send a push.
- Approvals from connected hubs are also followed and sent to the phone by the paired hub. The connected hub's name appears before the title.
- The same notification never comes twice. With several hubs connected to the paired one, one event still rings once, and a request that waits for input and for approval is one notification. While the app is in front, the phone shows no banner; the notification appears once inside the app.
- When you write on one board several times in a row, the first write rings at once. Writes in the next 2 minutes come as one notification with a count. What waits for you, such as a decision or an approval, is never grouped and always comes at once.
- Mail that agents send to a terminal does not ring when it reaches the mailbox. Approvals, questions for you and turns that really ended ring as before.

What turns pushes on is a key file that the person running the hub places in the hub's home folder (`~/.quilt`). For the iPhone, it is Apple's key (`apns/AuthKey_<Key ID>.p8` and the `push` section of `hub.json`); for Android, a Firebase service account key (`fcm/service-account.json`). An iPhone app installed through TestFlight needs the production key (`production_key_id`). Some Android phones delay notifications from closed apps to save battery. If they arrive late, allow background activity in that phone's battery settings for Quilt.

## Attaching a Mac or PC that has only the app

A Mac, Windows or Linux PC running only the app, with no hub, is a screen for looking at a hub on another machine.

1. Log in to Tailscale on that PC, then install and open Quilt. Since it has no hub, the onboarding window opens first. If you are not setting up a hub on this PC, close it with `Later`.
2. On the hub's machine, choose the kind of that PC in Add a device; Add a device then shows a text to paste.
3. Paste it into `Settings › Devices and other hubs › Connect to a hub` on that PC (the A hub on another machine row at the bottom of Install and update is the same place).

A machine with its own hub is not a device but a hub. Connect such machines to each other with Connect; see [Handing off work and connecting hubs](handoffs.md).

## Permissions per device

Attached devices show in `Settings › Devices and other hubs › Phones and computers`, with the time each was last seen and its route.

![A hub's Connections settings: the paired consoles and phones, the nodes where each device may open terminals, and whether work other hubs send runs at once or waits in the Inbox.](/captures/devices.webp)

- **machine terminals.** Terminals on the machine that the hub itself runs on. Off at first, and turned on only on the hub's machine. Each press goes to the hub at once, so there is nothing separate to save. When turned off, that device's terminal screens drop within 1 second, and the terminals and the programs in them remain.
- **A node's terminals and files.** Allowed per node. A computer whose permission is view only does not open from any device.
- `Disconnect this device…` disconnects that one device only. Disconnecting the phone also removes its push address.
