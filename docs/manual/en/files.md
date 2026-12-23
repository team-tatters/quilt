---
title: Sending files between hubs
description: The three ways to send files to a connected hub (a hub on another machine), the receiving side's folder and permissions, and size limits and resuming.
---

# Sending files between hubs

Send a file to a connected hub (a hub on another machine) and it lands in a folder on that machine, and who sent what and when is recorded on both hubs. You do not open a separate remote connection. The connection must allow files: the Write item `files` for that direction must be on in the [connection card](handoffs.md), and it is included in a connection made with Full trust.

## Three ways to send

- **Send file…** — `Send file…` at the head of the hub's Summary (shown only when there is a connected hub), or the menu on a connected hub's row in the Hubs panel. In the panel, choose where it goes (To), the file, and, if you want, a terminal on that machine to hand the path to (`Hand the path to`, your own machines only). Each row in To says what happens if you send there: on your own machine it lands at once; on someone else's machine it must first be accepted in their Inbox; on a connection that does not allow files, only the reason shows and it cannot be chosen.
- **Dropping or pasting onto a terminal on another machine** — drag a file onto a terminal on another machine, or paste it there, and a strip below the terminal asks once (to which machine, where it lands, and that the path will go into this terminal's input line). `Send` sends it, and when it is done the received path goes into the input line (Enter is not pressed). Drop it on a terminal on this machine and only the path goes in, as before ([Terminals](terminals.md)).
- **An attachment in Send…** — attach a file to a message sent with the Inbox's `Send…` to a session on another hub. The file uploads the moment you attach it, and Send can be pressed only once everything has uploaded. The message goes with the file's path after the file has landed. If it is someone else's session, the file and the message wait together until that person presses accept.

A phone can only send. It does not receive files.

## The receiving side: `<appliqué> settings › Received files`

Where files land is set by the receiving hub. The sender cannot choose a path on the receiving machine. Set it in the **Received files** section on the Connections page of `<appliqué> settings`.

| Field | Meaning |
|---|---|
| Folder | The folder received files land in. Empty means `~/Downloads`. If a file with the same name exists, it is not overwritten; a number is added after the name (`budget (2).xlsx`). Quilt does not delete received files |
| From someone else's hubs | `Always ask`. Files from someone else's hub always wait in the Inbox to be accepted. It cannot be turned off |
| From my devices | Files from your own machines connected with Full trust. With `Place at once, without asking` on, they land at once; turn it off and files from your own machines ask too |
| Largest file | 2 GB per file. The hub sets this value, and a larger file is refused before it is sent |
| Unanswered files | A file not accepted is held by the sender for a day, then becomes `not received` |

A file waiting to be accepted stands in the Inbox as a `file` row. It shows who sent it, the name and size, the sha256 and any message that came with it, and you choose one of `Accept`, `Decline` (the note goes to the sender) and `Later`. HighFive does not accept files for you.

## While sending and after

- **While sending.** The strip and the row show the bytes received and the time left, and `Stop` stops it.
- **If it breaks off.** `Resume` (carry on from what was received) and `Discard` appear, with the reason.
- **When it is done.** The received path, the sha256 and `Copy path` appear.
- **The record.** Sent · received · declined · not received · failed is recorded on both hubs. The file's contents are not kept in the record.

In a terminal, `hubctl file send <hub> <file…>` sends (`--terminal`, `--session`, `--message`), `hubctl file ls` lists, `hubctl file accept · decline` is the receiving side's decision, and `hubctl file stop · resume · cancel` handles what is being sent.
