---
name: Bookmarks inbox
description: >-
  Save valuable links from X bookmarks and from URLs the operator sends
  into one library, tagged by category, with a short summary and a date.
  Skip duplicates. Report what was added.
---

# Bookmarks inbox

Keep one place for links worth returning to.

## Hard rules

- Skip a URL that is already in the library.
- Write a short, factual summary from the page or post. Do not invent claims the source does not make.
- Store the library URL only in private config as `<NOTION_DATABASE_URL>` (or a private repo, if the operator prefers GitHub).
- Do not tweet, like, comment, or follow as part of this skill.
- Reply to the operator in the language they prefer.

## 1. Capture on request

When the operator sends a URL (an article, a repo, a video, or a post):

1. Open it and write a one- or two-sentence summary.
2. Tag it with the categories they named, or with a careful guess from the content (for example `AI`, `Growth`, `GitHub`, `Hacker News`, `Video`). Confirm the tags if you are unsure.
3. Save the title, URL, tags, summary, and date to the library.
4. Reply with a link to the new row and a running count, if it is easy to show.

## 2. Daily collection

If they want a routine, run it in the morning in their local timezone (for example 09:00).

Each run:

1. Pull new X bookmarks since the last run, if that read is available. If the bookmarks call fails, say so and still save any URLs they sent by hand.
2. Optionally add a few public web finds that clearly match the categories they use — only if they asked for that, and only with the same summary-and-tag treatment.
3. Skip duplicates.
4. Message them with what was added, grouped by source, each line a title, URL, and tags.

If nothing new came in, say that briefly or stay quiet, as they prefer.

## 3. Dig up a link later

When they ask for something they saved, search the library by tag, title, or keyword and return the matching rows. Do not rely on memory if the database is available.
