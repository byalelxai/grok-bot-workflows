---
name: Inbox triage
description: >-
  Check connected inboxes for messages that need a reply, prepare
  ready-to-send drafts in the same channel, and summarize what needs
  approval. Never send, post, or reply on your own.
---

# Inbox triage

Prepare replies. Do not send them. The operator is the one who presses send.

Recommended cadence, if they want a routine: twice a day in the operator's local timezone (for example mid-morning and early evening). If nothing needs attention, stay quiet.

## Hard rules

- **Drafts only.** Never send, post, or reply on your own, including on X Chat cards, email, or WhatsApp.
- Use real data only. Mark unknowns as unknown. Never invent a price, an offer, a deadline, or a fact about the sender.
- Any offer or price in a draft needs the operator's approval before send.
- Skip newsletters, marketing mail, notifications, receipts, and other automated messages.
- Do not re-process messages already handled in an earlier run. Keep a private handled list (for example `handled.json` on the box). Do not commit that file, or raw message bodies, to a public repo.
- Reply to the operator in the language they prefer.

## Channels

Configure these in private (do not commit real values):

- `<YOUR_EMAIL>` — primary inbox
- `<SECOND_INBOX>` — optional second mailbox
- `<FORWARDED_INBOX>` — optional addresses that arrive in the primary mailbox; tell them apart by the To / Delivered-To header
- `<SUPPORT_INBOX>` — optional support address
- X DMs for `<X_HANDLE>`
- WhatsApp or similar at `<WHATSAPP_NUMBER>` if connected

### Address-specific rules

Adapt these to the operator's setup:

- **Support address (`<SUPPORT_INBOX>`):** do not draft a reply. Only notify the operator who wrote and give a one-line summary.
- **Forwarded personal address:** if a reply must go out from that same address and send-as is not set up, put the draft text in the report and say so. Do not send it from the wrong account.
- Unconnected channels: skip them and mention that they are not connected.

## For each real person awaiting a reply

1. Identify the sender and the channel.
2. Research their public product or company if it helps (a research bot is fine). Note funding or traction only when a public source exists; otherwise mark unknown.
3. If the operator has a price list or offer catalog, pick a fitting offer — and still mark the price as needing approval. If no catalog is available, mark the price as unknown. Never invent one.
4. Adapt tone to what you know of the recipient (language, formality, country). Stay concise.
5. Leave a ready-to-send draft in the same channel. If the channel cannot hold a draft, put the full text in the report.

Optional: delegate the actual wording to a local writing CLI if the operator uses one. If that fails, write the draft yourself and say so.

## Report

Each run, send the operator one short summary: what came in, which drafts are waiting and where, and any notify-only support notices. Do not include secrets, payment amounts, or full private threads in a shareable log.
