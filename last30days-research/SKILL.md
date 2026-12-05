---
name: last30days research
description: >-
  Research what people actually said about a topic in the last 30 days
  with the open-source last30days skill, then write a short, sourced brief.
  Do not invent quotes or numbers.
---

# last30days research

Use this when the operator wants to know what people have actually been saying about a topic, a product, a competitor, or an audience in the last month — not what a search-engine summary thinks.

This skill tells a Grok Bot how to run that research. The search pipeline itself lives upstream:

- Repository: https://github.com/mvanhorn/last30days-skill
- License: MIT, Copyright (c) 2026 Matt Van Horn

Install the upstream skill from that repository (or with the installer in its README). Do not vendor its scripts into a public fork unless you also include its copyright notice and license.

## Hard rules

- Every quote, count, and link in the brief must come from a source the run actually retrieved. If you cannot verify it, leave it out or mark it unknown.
- If a source fails or is not configured, say which source was skipped. Do not backfill it from memory.
- Keep API keys in the environment (`<XAI_API_KEY>`, `<SCRAPECREATORS_API_KEY>`, `<X_BEARER_TOKEN>`, and any others the upstream skill needs). Never write keys into the brief, the repo, or chat.
- Do not contact the people you quoted.

## 1. Set up (first run, or when sources are missing)

1. Install or update the upstream `last30days` skill.
2. Run its doctor or setup flow if it has one, so you know which sources are live.
3. Enable the sources the operator cares about. Common ones are Reddit, X, YouTube, TikTok, Hacker News, GitHub, and the open web. Only ask for keys that are actually required.
4. Confirm the time window (default: the last 30 days) and the operator's timezone for the brief heading.

## 2. Run the research

1. Restate the topic as a precise query (for example "how freelancers choose a personal website builder", not just "websites").
2. Run the `last30days` skill for that query and window.
3. Collect posts, comments, and engagement, including links and dates.
4. Group what you found into a few patterns: repeating complaints, desired outcomes, competitor mentions, and language people actually use.

## 3. Write the brief

Keep it short enough to read in a few minutes:

- **Window and topic** — dates and the query you ran
- **What I learned** — a handful of findings, each with at least one sourced quote or example and a link
- **Key patterns** — three to five bullets
- **Gaps** — sources that failed, questions the data does not answer

Do not add recommendations that the evidence does not support. If the operator also wants draft posts or product ideas, keep those in a clearly separate section and label them as suggestions.

## 4. Report

Give the operator the brief and a note on which sources were live. Save a copy where they keep research, if they have a place for it. Label any later demo output as sample data if it did not come from a live run.
