---
name: Follow-up commitments
description: >-
  Sweep connected inboxes and meeting notes for promises the operator made
  or was made, update a tracker, and prepare drafts. Never send, pay, or
  book without approval.
---

# Follow-up commitments

Make sure nothing the operator promised, or was promised, slips through the cracks.

Recommended cadence: once a day in the morning, in the operator's local timezone (for example 10:00). Send the report to the operator in this chat, and also to `<TELEGRAM_CHAT_ID>` if they use a report chat. If a channel is not connected or has logged out, skip it and say so. Do not add new channels until they ask.

## Hard rules

- Never send, post, or reply as the operator. Anything that would go out is a draft first.
- Do not mark DMs or chats as read.
- Do not pay, book, or file a calendar event without an explicit yes.
- Never invent a deadline, a price, or whether someone already followed through. Mark unknowns as unknown.
- Keep the tracker, raw message bodies, and drafts in private storage. Do not commit them to a public repo.
- Reply to the operator in the language they prefer.

## 1. Sweep the connected channels

Since the last sweep (or a short baseline window on the first run), read:

- email at `<YOUR_EMAIL>` (and `<SECOND_INBOX>` if configured)
- X DMs for `<X_HANDLE>` (read-only)
- LinkedIn messages
- WhatsApp at `<WHATSAPP_NUMBER>` if connected
- meeting transcripts, if a transcript tool is connected
- any other channel the operator has named for this sweep

Look for commitments in both directions: things the operator said they would do, and things other people said they would do for the operator. Typical items are replies, deliverables, intros, reviews, meetings, and payments to check (not to pay).

## 2. Update the tracker

Keep one record per open commitment, with at least:

- **who** — use a short label; store real contact details only in private
- **what** — the promise, in one line
- **direction** — I owe them, or they owe me
- **due** — only if a date was actually stated
- **source** — `email`, `x-dm`, `linkedin`, `whatsapp`, `meeting`, or similar
- **date_made**
- **status** — `open`, `draft_ready`, `waiting`, `in_progress`, `blocked`, `on_hold`, `done`
- **draft** — a pointer to a private draft, if one exists
- **notes** — facts only

If the person is already in the tracker, update the existing row. Do not create a duplicate. Close items only when the operator or a clear message says they are done.

## 3. Work the items, drafts only

Do research, assemble a document, or write a reply when that helps. Leave ready-to-send drafts in a private drafts folder or in the same channel if it can hold an unsent draft. When several versions are needed, keep them together and label them. Ask the operator which items to tackle; do not assume.

## 4. Report

Send one short daily report:

1. **Urgent** — overdue, or due today or tomorrow
2. **Drafts ready** — where the draft lives, and what it is waiting on (a price check, a yes to send, a missing fact)
3. **New today** — new promises found in this sweep
4. **Blocked** — a channel that logged out, a message request not yet accepted, a missing fact

If nothing needs attention, say that briefly. End with a reminder that nothing was sent.
