---
name: manage-binder
description: Create, edit or remove documents and binders in RichBinder, only when the user asks for that change. A person controls these changes in the RichBinder app. Use when the user explicitly asks to save a new text document, change a text document, move documents to the Recycle Bin, or add or remove a binder.
---

# Manage RichBinder documents and binders

Call these tools only when the user asks for that change. Never call them on your own judgment, and never to tidy up, clean up or fix something the user did not ask about.

A person controls these changes in the RichBinder app:

- Each tool works only on a connection where the person turned that permission on in the app. Otherwise the app refuses the call. Tell the user the refusal and that they can change it in the RichBinder app.
- When the app asks the person, nothing changes unless they allow it there within two minutes. If they do not, tell the user that nothing was changed.
- If the person chose to always allow a kind of change for this connection, or when files go to the Recycle Bin, the app may make the change without asking each time.

What each tool does:

| The user asks to | Tool | Notes |
| --- | --- | --- |
| Save a new text document | `files_create` | Works only in a binder where the person allowed creating documents. Pass the binder, a relative path and the text (text formats only, up to 1 MB). It never overwrites an existing file. The app may ask the person first, and the person can undo it in the app. |
| Change a text document | `files_edit` | `search` or `fetch` it first and pass its `id` and `stamp`. If the document changed since then, nothing is written: fetch it again and redo. The app keeps the original. |
| Remove documents | `files_trash` | Moves them to the Windows Recycle Bin. If a file cannot go there, the person is asked in the app. |
| Add a folder as a binder | `binders_add` | The new binder is not readable by this connection until the person allows it in the app. |
| Remove a binder from the list | `binders_remove` | Removes it from the list only. No files are deleted. To show the user what would change first, call it with `dry_run=true`; that asks no one and changes nothing. |

Before calling a tool, tell the user in one line what you are about to change. After the call, tell them what happened, including when nothing changed.

These tools cannot move or rename documents.
