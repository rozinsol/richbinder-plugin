---
name: check-decision
description: Find what the user's RichBinder documents already say about a decision before it is made, with citations. Use when the user asks whether a decision, plan or statement is backed by or conflicts with their records.
---

# Check a decision against RichBinder records

Use the RichBinder tools in this order.

1. Call `check_decision` with the decision text, in the user's words.
2. Read the result:
   - `no_record` means no document matched the words of the decision and the index is complete. Documents that use different words may still exist. Tell the user that, including this limit.
   - `undetermined` means candidate records were found, the index is not complete, or no binder is approved for reading. If no binder is approved, call `state` and tell the user the next step. RichBinder does not judge whether they agree or conflict.
3. Call `fetch` on the candidates you need, and read the passages yourself.
4. Tell the user what each record says, with a citation for each, and say clearly which parts are your reading. Do not present your reading as RichBinder's verdict.

If the result says the index is not complete, say that some documents may not have been checked.
