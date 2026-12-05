# Bookmarks inbox

Collect links the operator wants to keep — X bookmarks, plus web pages, repos, and videos they send — into one library. Each item gets a category tag, a short summary, and a date. A morning run can pull new X bookmarks, skip duplicates, and report what was added.

## Who runs it

A bookmark bot, or a primary Grok Bot with an X connector and a Notion (or GitHub) place to store rows.

## Tools

- X bookmarks, if the connector can read them
- A Notion database at `<NOTION_DATABASE_URL>`, or a repo the operator prefers
- The open web, for pages the operator pastes in

## What this skill does not do

It does not tweet, like, or follow from a saved link, and it does not add items already in the library. Examples in `examples/` are fictional.
