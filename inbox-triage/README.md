# Inbox triage

On a schedule, check the operator's connected inboxes for messages that need a human reply, research the sender when it helps, and leave a ready-to-send draft in the same channel. The bot never sends. The operator reviews the draft and presses send.

## Who runs it

A dedicated inbox bot, or a primary Grok Bot with mail and chat connectors.

## Tools

- Email (one or more accounts, including forwarded addresses)
- X Chat / DMs (drafts stay as unsent drafts)
- WhatsApp or similar, if connected
- Optional: a research bot, for public facts about a sender's product
- A private local log of already-handled message IDs, not committed to git

## What this skill does not do

It does not auto-reply, auto-send, or invent prices or offers. Support-only addresses can be notify-only. Examples in `examples/` are fictional.
