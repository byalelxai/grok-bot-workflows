# Grok Bot Workflows

A collection of reusable [Grok Bot](https://grok.com/) skills for everyday operator work: finding people to help, drafting messages, following up on promises, distributing content, watching a beat on X, saving bookmarks, making lead-magnet PDFs and decks, researching what people actually say, and keeping a knowledge base up to date.

These skills were written from real bot workflows, then generalized. They are meant to be copied into your own Grok Bot (or any agent that can follow a `SKILL.md`) and filled in with your private configuration.

**This repository contains no API keys, inbox credentials, or personal data.** Every `examples/` file is fictional sample output, clearly labeled as such. Replace placeholders such as `<YOUR_EMAIL>` and `<SHEET_URL>` in your own private config. Do not commit real values back here.

## How to use a skill with Grok Bot

1. Open the folder for the workflow you want.
2. Read its short `README.md` for what it does, which bots it usually runs on, and which tools it needs.
3. Give Grok Bot the `SKILL.md` (paste it, attach it, or install it as a skill in your bot).
4. Fill in the placeholders for your setup: inboxes, a tracking spreadsheet, knowledge-base repos, and so on. Keep those values in a private note or environment file, not in this repo.
5. Tell the bot to follow the skill. For a one-off run, say what to do this time. For recurring work, attach the skill to a scheduled routine.

Hard rules that apply to every skill in this collection:

- Never send, post, or publish a message unless the operator has explicitly approved that exact send.
- Never invent facts, quotes, numbers, prices, or whether someone followed through on a promise. Mark unknowns as unknown.
- Never commit API keys, tokens, passwords, phone numbers, or private message contents to git.

## Workflows

| Workflow | What it does |
|---|---|
| [portfolio-outreach](portfolio-outreach/) | Find people on X who need a personal or portfolio site, draft a sample page, then write a personalized outreach note. Drafts only. |
| [product-hunt-mutual-support](product-hunt-mutual-support/) | Scan chats for Product Hunt (and similar) support asks and update a give/get tracking sheet. |
| [inbox-triage](inbox-triage/) | Check inboxes on a schedule, prepare ready-to-send reply drafts, and summarize what needs attention. Never send on its own. |
| [nightly-github-sync](nightly-github-sync/) | At the end of the day, write new facts and decisions into the right GitHub knowledge repos. |
| [site-to-design-reference](site-to-design-reference/) | Turn a reference website (recording, screenshot, or URL) into a reusable design brief, then build an inspired — not copied — page. |
| [last30days-research](last30days-research/) | Research what people actually said about a topic in the last 30 days, using the open-source `last30days` skill, and write a short brief. |
| [follow-up-commitments](follow-up-commitments/) | Sweep inboxes and meeting notes for promises, keep a tracker, and leave reply drafts. Never send on its own. |
| [content-distribution](content-distribution/) | Adapt one idea into platform-specific drafts, follow a style guide and topic log, and publish only after approval. |
| [trend-radar](trend-radar/) | Scan X on a schedule for news, launches, and early-momentum posts, then send a ranked list with a draft reaction. |
| [bookmarks](bookmarks/) | Save X bookmarks and other URLs into one tagged library, skip duplicates, and report what was added. |
| [lead-magnet](lead-magnet/) | Turn a thread or short document into a multi-page A4 PDF playbook in a reference visual style. |
| [pitch-decks](pitch-decks/) | Critique or build a pitch or advertising deck from sourced evidence, then revise from feedback. |

## License

MIT. See [LICENSE](LICENSE).

The [last30days-research](last30days-research/) workflow explains how to use the separate open-source project [`mvanhorn/last30days-skill`](https://github.com/mvanhorn/last30days-skill) (also MIT). That project's code is not vendored here; install it from upstream.
