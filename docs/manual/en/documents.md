---
title: Documents and KB search
description: Documents, where people and sessions share a hub's documents. Making collections, searching, asking questions of documents, uploading, and reviewing sessions' proposals.
---

# Documents and KB search

**Documents** is where people and sessions share a hub's documents. A Markdown folder you point at, or files you upload (PDFs, office documents, spreadsheets, mail and so on), become documents. What you find and what sessions find with `kb_search` are the same, and sessions cannot edit documents directly; they leave proposals. The Documents panel of the rail opens it (`All documents`), and its collection rows open it with that collection chosen. There are four tabs: Search, Ask, Manage and Proposals.

![Documents › Search: matching lines under section titles, and a document open beside them.](/captures/guide/documents.webp)

## Making a collection

Documents go into a collection. There are two kinds.

- **Point at a folder** — points at a Markdown folder you have. The files stay where they are.
- **Upload here** — the hub keeps files you upload.

On a computer, four steps make a collection: choose the folder and a name (lowercase English letters, digits, dashes), choose who reads it, make the index, and try it, which ends with one document open. A hub without documents shows these steps at once; otherwise press `Add a collection`. `Edit`, over the documents of a chosen collection, goes through the same steps to point it at another folder or to change who reads it. The old folder's documents are gone from the searches, and other hubs read the new folder only if you choose them again. On a phone, `+ new collection` in the Manage tab asks for the name and the kind.

The rows in the panel show the number of documents of each collection. The line over the documents of the chosen one shows its number, who reads it, the kind and the search method. Quilt has no indexer of its own. By default it uses plain scan, which reads through the documents every time you search with no index; if you write a search engine (an MCP server command that finds documents) in the collection's settings, that engine does the finding.

## Search: finding

Opened with no words, it shows the most recently changed documents first; enter words and it searches. Results show the matching line and which section (slide, chapter, heading) it is under. Press a result and the document opens in a drawer on the right; `Open large` in it gives it the whole screen, and a link to another document opens that one over it with the way back. If it has three or more sections, a table of contents appears. `Ask about this` under a document opens Ask about that one document only.

## Ask: asking questions of documents

What answers is not the default agent but a **session only for documents**. It holds only the tools to find and read documents, and answers only from what is written in them. It is off at first; turn it on with `turn on` in the Ask tab. For now only Claude Code works, and it runs on your subscription (you do not put in an API key).

- **Scope.** Choose a collection on the left and it answers from that collection only; choose none and it answers from all collections.
- **Sources.** Sentences in the answer get numbers, and the sources are listed as lines below the answer. Press one to open that section of that document.
- **read and not read.** read means the session actually read that document. not read means it listed as a source a document it did not read.
- **no sources** is an answer with no source it read, so do not take it as what the documents say. **no answer** means the documents do not have the answer.

`new conversation` clears the screen and makes the session forget what it read. If you do not ask for 30 minutes after the last question, the session's process goes down, and the next question starts it again.

## Manage: uploading and editing

In an upload collection, you upload documents, rename them, replace them with new files, and remove them. Press the Upload button or drag files onto the screen. Up to 20 MB per document and 2,000 per collection.

| Accepted | Examples |
|---|---|
| Markdown, text | `.md` `.markdown` `.mdx` `.txt` |
| Data text | `.json` `.xml` `.yml` `.yaml` `.conf` `.log` `.sql` |
| Documents | PDF, Word (`.docx`), PowerPoint (`.pptx`), e-books (`.epub`), web pages (`.html`), mail (`.eml`) |
| Spreadsheets | `.csv` `.tsv` `.xlsx` `.xlsm` |
| Images | `.png` `.jpg` `.jpeg` `.webp`. Not searched; shown in place when a Markdown document points to them |
| zip | Comes in with its folders. Only the accepted kinds inside are taken in; the rest are skipped |

Text in CP949 (EUC-KR) and UTF-16 is converted when taken in. Web addresses in documents do not go out at once when pressed; the whole address is shown first, with `open in browser` and `copy address`.

## Sharing: letting another hub read

You can let another hub on the same Mac search and read one of your collections. For example, methodology documents kept in your personal hub can also be read in your work hub. Sharing is set up only from the hub that holds the documents (the owner). The receiving side cannot pull in someone else's collection.

- **Where to set it.** In the owner hub's Manage, choose a collection and there is a Sharing card. Choose another hub on this Mac and press `share`. The card shows each hub reading it now on its own line, and `stop sharing` on a line takes it back. The line over the collection's documents also says which hubs read it.
- **The receiving side.** In the receiving hub's Documents, it appears as `<collection>@<owner>` with `shared by <owner>`. That hub's person and sessions (the default agent, node sessions, the documents-only session) search and read it.
- **Read only.** On the receiving side, proposals, uploads and changing settings are all blocked. Make changes in the owner hub. There is only one original, and the owner has it.
- **What stays hidden.** Documents the owner keeps home with the collection's paths to hide and with never in `_meta/share.yaml` do not show on the receiving side. What the receiving side reads goes to the model under the receiving hub's account.
- **Only within this Mac.** Only the receiving hub's person and sessions see the shared collection. Connected hubs on other machines cannot reach it, even through the receiving hub.
- **Taking it back.** When the share is taken back, or the owner turns off or removes the collection, it disappears from the receiving side at once. A share stays in the owner's settings and continues after the hub restarts.
- **From the terminal.** `hubctl kb share-read <collection> <appliqué>`, `hubctl kb unshare-read <collection> <appliqué>`.

Two things to know. The first hub on a machine is recorded under the name in its settings, so renaming it breaks the shares made under the old name; take them back on the owner and share again. And the line about shared collections in a session's instructions is the one from when the session started. A change to sharing applies to searching and reading at once, but the instruction text changes only when the session restarts.

## Proposals: sessions' proposals

Sessions cannot edit documents directly; they leave proposals. Choose a waiting proposal and the changed lines show in colours for what is added and what is removed, and you approve or refuse it with a note. When you approve, the hub writes it (if the folder is a git repository, it commits), and the result stays on the proposal. The same proposals also show in the Inbox. You cannot propose changes to text extracted from an original, such as a PDF or an office document.

## What is hidden

- Paths to hide that you write in a collection's settings are shown to no one on this hub. Not on screen, and not to sessions.
- never in a document folder's `_meta/share.yaml` only stops exporting to the central KB. On this hub they are visible and searchable.
- In a collection shared with another hub to read, both of the above are hidden from the receiving side as well (see Sharing).

On a hub that has only Codex, Ask and reading PDFs page by page stay off; the rest works.

## How agents find Quilt's own documents

The hub carries Quilt's own documents: this manual (six languages), a guide for agents (which tool to call for each task and in what order, flows, nodes, a reference of every tool), each release's change record, and the hub's spec. There is nothing to install, and the documents are always of the hub's version. When the hub first starts as a new version, it indexes them into quilt.db (about a second).

- **Agents** find and read them with the `hub_docs` tool. The default agents, the nodes' agents and agents in terminals attached to the hub all get it, and their instructions carry one line saying to look up how Quilt does something with hub_docs. Ask for "a flow that waits for my approval", for example, and the agent reads the person approval step of the flow guide before it builds one.
- **You** see the same in a terminal with `hubctl docs`: `hubctl docs` lists them, `hubctl docs --search flow approval` finds, `hubctl docs flows#the-person-approval-step` reads that section.
- Without a language given, it answers in the hub's language (`hub.roster`), then English. Words of two characters or fewer are looked for without the index, and it says so.
- Agents working from the phone or from a connected hub's console get the same documents. A connected hub needs Read sessions to read this hub's documents.
- Finding documents uses no outside service or model.
