---
name: Nightly GitHub sync
description: >-
  At the end of the day, write new facts, decisions, and tasks into the
  operator's private GitHub knowledge repos. Skip off-limits repos.
  Never invent, and never commit secrets.
---

# Nightly sync of new info to GitHub

Keep the operator's knowledge base current without mixing businesses together or leaking secrets.

Typical cadence: once a day in the evening, in the operator's local timezone. If there is nothing new, write nothing and stay quiet.

## Hard rules

- Commit only verified facts from today's work (or since the last sync). Do not invent, inflate, or "fill in" missing details.
- Never commit credentials, API tokens, passwords, private keys, or phone numbers.
- Never read from or write to a repository the operator has marked off-limits, unless they explicitly ask in that run.
- Put facts in the repo for that business. Put cross-business rules, shared decisions, and an index of repos in the shared knowledge repo.
- Use a clear commit message that a person can read later ("Add 12 March call notes for Example Co.", not "update").
- Do not send messages, emails, or posts as part of this skill.
- Do not change hosting, DNS, or repository visibility.

## Where things go

Configure the real repo URLs in private. A common layout is:

- **Shared knowledge repo** — who the operator is working with at a high level, cross-cutting rules, a dated log, and an index of business repos
- **One repo per business** — facts, decisions, contacts, and docs for that business only. A usual split is `docs/`, `logs/`, and `contacts/`, plus a short top-level orientation file.

If a business does not have a repo yet, note that in the shared log and do not invent a place for it.

## What to collect

Look at the day's bot work, approved notes, and already-written drafts:

- decisions and their date
- new or updated contacts (names and roles only; no phone numbers or tokens)
- tasks the operator now owes, with dates if they were stated
- links to docs that were finished today

Skip rumors, unverified numbers, and the contents of private messages that are not needed as a factual summary.

## How to write the log

In the shared knowledge repo, add or update a dated log file for today. Keep it short: bullet points, one fact each, and a pointer to the business repo when the detail lives there.

In the business repo, file the detailed note in the matching folder and commit it there.

## Report

Tell the operator which repos received a commit, in one or two lines, and what you skipped (including any off-limits repo you stayed away from). If git push fails, report the error and do not try a dangerous workaround.
