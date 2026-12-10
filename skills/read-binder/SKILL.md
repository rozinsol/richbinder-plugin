---
name: read-binder
description: Read a RichBinder document in full, or open it on the user's screen in the RichBinder viewer. Use when the user wants the contents of a specific document, or wants to see it in the app.
---

# Read a RichBinder document

Use the RichBinder tools in this order.

1. If you do not yet have the document, call `search` with the user's words and pick the hit they mean. If you are not sure which hit, list the best few and ask.
2. Call `fetch` with that hit. If the response says `truncated=true`, call `fetch` again with `offset` set to the `next_offset` it returned, until you have what you need.
3. Quote and summarize from `fetch` only. Say which document and passage each quote comes from.
4. If the user wants to see the document themselves, call `open` with the hit id, and with the `screen.set` too if `search` returned one. Do not call `search` again just to get a `screen.set`. `open` only shows the document in the RichBinder app; it changes only what is shown in the app, changes no data and returns no text.

If `fetch` cannot read a document, say so and call `state` to tell the user why. Do not guess the contents of a document.
