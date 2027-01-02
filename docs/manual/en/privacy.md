---
title: Privacy policy
description: What the Quilt apps keep, where they keep it, and who they send it to. The apps do not send us any of your information.
---

# Privacy policy

Quilt is made by Tatters Lab INC. ("we", "us"). There are Mac and Linux apps and iPhone, iPad and Android apps. This policy explains what information these apps handle.

**In short.** The Quilt app talks to the Quilt hub you run yourself. Besides the hub, the phone app gets a push address from Apple or Google, and the Mac and Linux apps read release information on GitHub. Your hub sends some information out, such as notifications and what you give an agent. "What leaves the hub" below lists what it sends. Nothing is sent to our servers. We do not ask you to create an account, and we do not collect usage statistics, advertising data or crash reports. We receive only what you give us when you sponsor Quilt or write to us (see "Sponsoring and writing to us" below).

## What never reaches us

The app and the hub have no way to send us information, so none of this reaches us:

- The contents of your files, what you send an agent and what it answers, what you type in a terminal and what it prints.
- The names and paths of repositories, branches and folders, commit messages, and addresses (URLs).
- The names of your computers and devices, your user name and your hub's address.
- A record of what you used or how often. We do not create an identifier for each installation either.

Because there is no feature that sends us data, there is no switch to turn off. When the app connects to a place in the table below, that place sees the IP address you connect from. We do not receive that address.

## Where the app connects

| Where | What | When |
|---|---|---|
| The Quilt hub you connected to | See "What goes to the hub" below | The whole time you use the app |
| Apple Push Notification service (iPhone, iPad) | Gets the device's push address | When you allow notifications |
| Google Firebase Cloud Messaging (Android) | Gets the device's push address | When you allow notifications |
| GitHub (Mac and Linux apps) | Reads release information, and downloads a new version | Reads when the app starts and about once a day while it runs. Downloads when you press |
| Web pages such as quilt.tatters.io and tailscale.com | Nothing: a link you tap opens in the device's browser | When you tap a link |

You run the hub yourself, on your own Mac, Linux or Windows computer. Your phone and the hub talk over an encrypted connection (TLS), and the app checks the hub by its pinned certificate. No server of ours is in between.

The Mac and Linux apps read release information on GitHub (github.com/team-tatters/quilt) to see whether a new version is out, and download it only when you press. The phone app does neither.

## What the app keeps on your device

- **The hub connection:** the hub's name, address and certificate fingerprint, kept inside the app.
- **The device token:** the key the hub gave this device when you paired it. It is encrypted in the Keychain on iPhone and iPad and with the Android Keystore on Android.
- **Display settings:** language, appearance, text size, read marks and the like.
- **Pasted images:** the Mac and Linux apps save a pasted image as a file to send to the hub. The app deletes files more than a day old the next time it starts. The phone apps do not save these files.
- **Documents opened in another program:** when you open a document's original file, the app puts a copy in its cache folder. It deletes copies more than a day old the next time it starts.

Deleting the phone app deletes this information from the phone. The device token on iPhone and iPad can be an exception: it is in the system's Keychain, so it may stay there after you delete the app. On Android, if you have turned on device backup, Google may keep a copy of the app's data in your Google account and restore it when you install the app again. Once you disconnect the device on the hub, the hub no longer accepts the token.

## What goes to the hub

The hub is on your computer, and the information below is kept on that computer. Some of it goes out again from there; see "What leaves the hub" below.

- The device token, the app's version and the platform (iOS or Android)
- When the device last connected, and from which IP address
- The push address and the notification settings: what you chose to be notified about (approvals, questions, turns and so on)
- What you do in the app: terminal input, approvals and notes, photos and files you attach

Whoever runs the hub can see this device in the hub's device list, name it and disconnect it.

## What leaves the hub

**By itself, once you are signed in to an agent:**

- **Account limits:** every five minutes the hub runs Claude Code to ask Anthropic how much of your account's limit is used. A Codex session asks OpenAI the same when it starts. The hub does not include any of your work in these requests.
- **The agent programs' own traffic:** Claude Code, Codex and Antigravity are made by other companies. What each program exchanges with its maker follows that company's terms and your settings there. By default Claude Code sends usage metrics to Anthropic and to an outside logging service. If you signed in with a Pro, Max or Ultra plan, it also sends error reports to an outside error-tracking service. This also happens when the hub runs Claude Code to ask about the limit. Anthropic says the metrics never include your code, prompts or file paths. Codex and Antigravity may also send such data. Quilt adds nothing to this traffic and does not turn it off. To turn it off in Claude Code, see [Anthropic's data usage page](https://code.claude.com/docs/en/data-usage); for the other programs, see their makers' documentation.

**Only after you turn it on, connect it or ask for it:**

- **Notifications:** the hub gives the push address and the notification's text to Apple or Google (see "Push notifications" below).
- **Agents and models:** what you send to an agent, and what the agent reads while it works, goes to the service its model runs on: Anthropic, OpenAI, Google, or the model server you chose. Once you turn them on, scheduled jobs, flows and HighFive send requests to agents and models without you pressing anything each time. The hub does the same when the conversation of a session it started grows long and the hub continues it in a new one.
- **Connected hubs:** what you or your agents send to another hub goes to that hub. Every connected hub gets the names of your sessions, and the project and topic of the terminals you opened to other hubs. What else a connected hub can read on this hub depends on what you allowed:
  - **Session list:** your sessions and the state of your nodes. It also includes your artifacts and their contents, your accounts' usage, scheduled jobs and their contents, and the model servers, tools and packs on this computer.
  - **Inbox:** items waiting between the two hubs. If you also allowed Nodes, this is the whole Inbox except notices about connections.
  - **Activity and records:** the sessions' output and conversation history, and HighFive's records.
  - **Boards:** your boards, projects and milestones.
  - **Terminals:** a shell on this computer, so that hub can read anything your account on this computer can read.
  - **Nodes:** your documents, flows and the agents' instructions, and the nodes' files, terminals, screens, logs and settings. You can allow this only for your own computers.
  - **Settings:** the hub's settings, the approval rules, the agents' instructions and the list of their skills. You can allow this only for your own computers.
- **Lent terminals:** someone you lend a terminal to sees what is in it.
- **Nodes on other computers:** work you give such a node goes to that computer. If the node is connected through AWS Systems Manager (SSM), it passes through AWS.
- **Published artifacts:** an artifact you publish outside goes to the place you chose: S3, Cloudflare R2, MinIO or GitHub Pages. If you make a public link, anyone with the link can read the artifact through Tailscale or Cloudflare until the link ends.
- **Flow steps:** a request or command in a flow sends what you wrote in the step, and the values it takes from earlier steps, to the address written in that step.
- **Documents for a central KB:** if you set up a central KB, the documents you approve go there.
- **Downloads:** the images, tools, plugins and node programs needed for what you set up come from wherever each is published, such as GitHub or Ubuntu. That place sees your computer's IP address.
- **The daily security check:** if you turn it on, it reads public vulnerability sources such as NVD, CISA, Ubuntu, Apple, Microsoft and GitHub. It sends the names and versions of the packages on your security lists to OSV.dev to ask which have known vulnerabilities. It also commits its notes, results and package lists to your security vault and pushes them to that vault's Git remote, if it has one.

## Push notifications

When you allow notifications, the phone gets a push address from Apple (iPhone, iPad) or Google (Android) and sends it to the hub. The hub then sends notifications straight to Apple's or Google's push service. A notification says what happened and who did it, with names such as the session, the terminal, the board or the other hub. A notification about a proposed work split also includes the split's title. One about a decision on a board also includes the card and the first 60 characters of the question. Notifications never include a tool's arguments or output, or what is in a terminal. While your phone is off, the push service keeps a notification for a day and then drops it.

The Android app uses only push (Cloud Messaging) from Google Firebase; Firebase's analytics and crash reporting are not included. Apple's and Google's own policies apply to what they handle while they make the push address and deliver notifications.

- Apple: https://www.apple.com/legal/privacy/
- Google: https://policies.google.com/privacy

Push notifications come only from a hub that holds the app's push key. To send them to the app from the store, a hub needs the key that we hold. If you connect to a hub without the key, the app notifies you only while it is open.

## The website

quilt.tatters.io is a static site on GitHub Pages. It has no analytics, cookies or visitor identifiers. When you open a page, GitHub keeps an access log that includes your IP address, and GitHub's own policy applies to it. We do not receive that log.

## Permissions

| Permission | Why |
|---|---|
| Notifications | To show the notifications the hub sends. The app still works if you refuse |
| Internet | To talk to the hub |

The app does not ask for the camera, microphone, location or contacts. When you pair, the device's camera app reads the QR code and opens Quilt using the link in it.

## Sponsoring and writing to us

**Sponsoring.** The sponsor menu in the Mac and Linux apps opens the GitHub Sponsors page in your browser. That page also has a link to Buy Me a Coffee and a contact address for company sponsorship. The phone apps have no sponsor menu. The app does not tell us whether you opened the page or whether you sponsored. The app's "I sponsored" mark is kept on that device only.

If you sponsor, the service you choose (GitHub or Buy Me a Coffee) handles the payment, and its own policy applies. We receive only what that service passes on: your name or account name, the amount and date, any message you leave and, depending on the service, your email address. We do not receive card numbers or other payment details. We use what we receive only to confirm the sponsorship and to keep tax and accounting records.

- GitHub: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement
- Buy Me a Coffee: https://www.buymeacoffee.com/privacy-policy

**Writing to us.** When you write to us (for a privacy question, company sponsorship or working together), we use your address and message to answer you, and keep them for as long as that takes. If you ask us to delete them, we do.

## Keeping and deleting

- **What is on your computer and phone:** we do not have it. Everything the hub writes is in the `~/.quilt` folder on that computer (`%USERPROFILE%\.quilt` on Windows), and deleting that folder deletes it. What is on your phone is deleted when you delete the app (see "What the app keeps on your device" above).
- **Sponsorship records:** we keep them for as long as tax and accounting law requires.
- **Your messages to us:** we keep them for as long as it takes to answer, and delete them when you ask.
- **What went to another company:** for information held by an agent's maker, Apple, Google, GitHub or a sponsoring service, contact that company. We cannot see or delete it.

## Requests about your information

The only information we have about you is your sponsorship records and your messages to us. To see, correct or delete them, write to contact@tatters.io. You do not need an account, and it costs nothing. Do not put a password, token or API key in the message.

## What we do not do

- Ask you to create an account or sign in.
- Collect usage statistics, advertising identifiers or crash reports.
- Sell information or use it for advertising.
- Train a model on your code or on what you send to an agent. We do not receive either.
- Take payments inside the app.

## Minors

Quilt is a developer tool. It is not made for minors under 14.

## Changes

When this policy changes, we note it on this page and in the app's change notes.

## Contact

For questions about your privacy, write to contact@tatters.io.

Effective: January 4, 2027
