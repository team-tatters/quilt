---
title: Sending files between hubs
description: The three ways to send files to a connected hub (a hub on another machine), the receiving side's folder and permissions, and size limits and resuming.
---

# Sending files between hubs

Send a file to a connected hub (a hub on another machine) and it lands in a folder on that machine. Both hubs record who sent what and when. You do not open a separate remote connection. The connection must allow files: the Write item `files` for that direction must be on in the [connection card](handoffs.md). A connection made with Full trust includes that item.

## Three ways to send

- **Send file…** — `Send file…` at the head of the hub's Summary (shown only when there is a connected hub), or the menu on a connected hub's row in the Hubs panel. In the `Send file…` panel, choose the file and where it goes (To). If you want, also choose a terminal on that machine to hand the path to (`Hand the path to`, your own machines only). Each row in To says what happens if you send there. On your own machine connected with Full trust, the file lands at once, unless that hub is set to ask. On someone else's machine, that person must first accept it in their Inbox. A row for a connection that does not allow files shows only the reason, and you cannot choose it.
- **Dropping or pasting onto a terminal on another machine** — drag a file onto a terminal on another machine, or paste it there. The file can also come from the tree or the open file in Files, beside a terminal of this machine ([Terminals](terminals.md)). A question over the terminal asks once: which machine the file goes to, where it lands, and that the path will go into this terminal's input line. `Copy and put in` sends it, and when it is done the received path goes into the input line (Enter is not pressed). Drop it on a terminal on this machine and only the path goes in, as before ([Terminals](terminals.md)).
- **An attachment in Send…** — attach a file to a message sent with the Inbox's `Send…` to a session on another hub. The file uploads the moment you attach it, and Send can be pressed only once everything has uploaded. The message goes with the file's path after the file has landed. If it is someone else's session, the file and the message wait together until that person presses accept.

A phone can only send. It does not receive files.

## The receiving side: `Settings › Received files`

Where files land is set by the receiving hub. The sender cannot choose a path on the receiving machine. Set it in `Settings › Received files`, with the receiving hub chosen.

| Field | Meaning |
|---|---|
| Folder | The folder received files land in. Empty means `~/Downloads`. If a file with the same name exists, it is not overwritten; a number is added after the name (`budget (2).xlsx`). Quilt does not delete received files |
| From someone else's hubs | `Always ask`. Files from someone else's hub always wait in the Inbox to be accepted. You cannot turn `Always ask` off |
| From my devices | Files from your own machines connected with Full trust. With `Place at once, without asking` on, they land at once. If you turn it off, Quilt asks you about files from your own machines too |
| Largest file | 2 GB per file. The hub sets this value, and a larger file is refused before it is sent |
| Unanswered files | A file not accepted is held by the sender for a day, then becomes `not received` |

A file waiting to be accepted is in the Inbox as a `file` row. The row shows who sent the file, its name and size, the sha256 and any message that came with it. You choose `Accept`, `Decline` (the note goes to the sender) or `Later`. While Cover is on, it can accept a file from your own computers for you; one from another person's hub only if you chose to let it take those in.

## While sending and after

- **While sending.** The strip and the row show the bytes received and the whole size, and `Stop` stops it.
- **If it breaks off.** For files dropped or pasted onto a terminal, `Copy the rest` and `Give up` appear, with the reason.
- **When it is done.** The received path, the sha256 and `Copy path` appear.
- **The record.** Both hubs record these states: sent, received, declined, not received and failed. The file's contents are not kept in the record.

In a terminal, `hubctl file send <hub> <file…>` sends, with the options `--terminal`, `--session` and `--message`. `hubctl file ls` lists. The receiving side decides with `hubctl file accept` or `hubctl file decline`. `hubctl file stop`, `hubctl file resume` and `hubctl file cancel` handle what is being sent.
