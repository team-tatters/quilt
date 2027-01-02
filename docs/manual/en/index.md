---
title: Quilt manual
description: From setting Quilt up for the first time, through the features you use every day, to what to do when something goes wrong. One page per chapter.
---

# Quilt manual

Quilt runs the AI agents you use on your own subscriptions (Claude Code, Codex, Antigravity) under one hub per device. The hub starts agent sessions, passes work between sessions, and uses a policy to block what an agent wants to do or to ask a person about it. Everything that needs your hand gathers in one Inbox, and you decide it there, on the Mac or on your phone.

![A hub's Summary: what is waiting for you, the nodes and their states, recent work shown with open work, and jobs.](/captures/guide/applique.webp)

## How to read this manual

If you are new, start with [Getting started](getting-started.md). It takes you in one pass from setting up the hub, through connecting agents and handing off your first piece of work, to approving it in the Inbox. After that, pick the chapter for the feature you need.

| Chapter | Read it when |
|---|---|
| [Getting started](getting-started.md) | You install for the first time and want to hand off a first piece of work |
| [Hubs and the default agent](appliques.md) | You want to know how the console's screens are laid out, where settings are, or how to change the default agent |
| [Nodes](pieces.md) | You add a computer (this one or another) and the folders, containers and virtual machines inside it |
| [Terminals](terminals.md) | You open a terminal in the app, leave it running after you close its tab, attach a terminal's agent to the hub, or carry on in a new conversation when the conversation is full |
| [Inbox](inbox.md) | You handle approvals, questions, work handed to you, files and proposals, or look at past decisions |
| [Approval rules](gate-policy.md) | You decide what agents may do without asking and what waits for a person |
| [Handing off work and connecting hubs](handoffs.md) | You send work and messages between sessions, or to another machine of yours or a colleague's hub |
| [Work split](work-split.md) | You split a large piece of work across several terminals |
| [Sending files between hubs](files.md) | You send files to, and receive them from, a hub on another machine |
| [Documents and KB search](documents.md) | You gather documents to search, ask questions of them, or review proposals from sessions |
| [Flows and flow sharing](flows.md) | You turn repeated work into a graph to run, and share it with connected hubs |
| [HighFive and Jobs](highfive.md) | You want something to answer for you while you are away, or to run work on a schedule |
| [Local models](local-models.md) | You run agents or drafts on a model server of your own |
| [Skills and plugins](skills.md) | You look at and change the plugins and skills your agents have installed |
| [The phone and devices](phone.md) | You attach the phone app, or another PC that has only the app, to the hub |
| [Install, update and roll back](install.md) | You install on a given operating system, move to a new version, or go back to the previous one |
| [Troubleshooting and common questions](troubleshooting.md) | You cannot reach the hub, or something does not show up |
| [Glossary](glossary.md) | You want the meaning of words such as hub, node and terminal bridge |
| [Privacy policy](privacy.md) | You want to know what is kept on your machine and what leaves it |
| [Vendor terms and disclaimer](vendor-terms.md) | You want to know what Quilt keeps to under each company's terms, and what it is not responsible for |

## Screen names and languages

The settings (their pages, sections and fields), the setup wizard's steps and buttons, and many other screen names are shown in the screen's language. This manual writes screen names as they appear on an English screen. A place in the settings is written with the real titles of its page and section, for example `Settings › Approvals and safety › Node approval rules`. The settings are one: those of the hub chosen at the top and those of this device are on the same pages. In the desktop app, they are a separate settings window. Open it with ⌘, or Ctrl+,, or with Settings at the foot of the rail. In a browser, press Settings at the foot of the rail. On the phone, use `Settings ↗` on the hub screen or Settings in the ≡ menu. In the manual's other languages, the explanatory sentences and the settings' names are translated; most other screen names are written in English.

## What Quilt is made of

- **Hub.** A background service that runs on each computer, together with its nodes and its default agent. It starts agent sessions, keeps records, and connects to other hubs. In the console's panel, each area's list is grouped by hub.
- **Console.** The app you use to see and work the hub. The Mac and Linux desktop apps, the iPhone and Android apps, and the browser all use the same screens.
- **Node.** A computer the hub runs commands on or watches: this computer or another one. Agents work in the folders, containers and virtual machines inside it.
- **hubctl.** The command that does the same things as the console, from a terminal. On the hub's machine, `~/.quilt/bin/hubctl` reaches that hub with no setup.

The meanings of these words are collected in the [Glossary](glossary.md).

*Screens were captured by the console's end-to-end tests on test hubs. Names such as alpha, beta and dev are test data, and machine names, paths, addresses and codes are masked.*
