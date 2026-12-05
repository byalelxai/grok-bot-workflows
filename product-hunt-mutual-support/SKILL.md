---
name: Product Hunt mutual-support tracking
description: >-
  Scan chats for Product Hunt and similar launch-support asks, then update
  a give/get tracking sheet. Do not message anyone. Never invent outcomes
  or point totals.
---

# Product Hunt mutual-support tracking

Keep a single tracking sheet of mutual launch support. The job is to read conversations the operator already has, extract support asks, and update the sheet without changing its format.

## Hard rules

- Do not send, reply, or follow up with anyone as part of this skill.
- Never invent a product name, a date, a link, or whether the support actually happened. If the chat does not confirm it, mark the status as unknown.
- Do not fill competitive point totals, account tiers, or other scores unless the operator has already provided them. Leave those cells as they are.
- Keep the existing column order and headings. Do not redesign the sheet.
- Do not record payment amounts, private phone numbers, or message IDs in the sheet or in a public report. Use placeholders in any published example.
- Store the real spreadsheet URL only in private config as `<SHEET_URL>`.

## Channels to scan

Read, if connected:

- X direct messages
- WhatsApp
- LinkedIn messages
- Any other channel the operator names for this run

Look for asks about Product Hunt and similar launch surfaces (for example a comment, an upvote, hunting a launch, or a like or repost of a launch post). Include asks the operator made and asks other people made of the operator.

## What to extract

For each support exchange:

- **Name** and **Company** as they appear in the chat or public profile (unknown if unclear)
- **PH Profile URL** if a public Product Hunt profile or launch link was shared, otherwise unknown
- **Account Tier/Type** and **PH Points** — leave blank unless the operator already filled them
- **Relationship** — a short, factual summary of how they know each other, taken from the chat
- **Primary Channel** — for example `X DMs (@handle)`, `WhatsApp`, or `LinkedIn`
- **Timezone** — only if a location or timezone is already known; otherwise unknown
- **Give / Get History** — each ask as a short line: product, what was asked, date, and status
- **Last Contact** — date of the latest message in that thread
- **Notes** — public links and direction only, no private message quotes in a shareable export

**Direction** is one of: they asked me, I asked them, or both ways.

**Status** for each ask is one of:

- `done` — the chat clearly confirms it happened
- `missed/declined` — the chat clearly confirms it did not
- `not confirmed` — the chat does not say

If a person is already in the sheet, update their history and last-contact date. Do not create a duplicate row. If the operator already uses an "in the sheet already" marker, keep it.

Skip conversations with no support ask.

## Report

Tell the operator how many threads you scanned, how many rows you added or updated, and which statuses are still unknown. Do not paste private message bodies into the report unless they ask.
