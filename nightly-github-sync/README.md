# Nightly sync of new info to GitHub

Once a day, usually after work, collect new facts, decisions, and open tasks from the day's bot work and commit them to the operator's private knowledge repos. Business-specific notes go to the matching business repo. Cross-cutting notes go to a shared knowledge repo.

## Who runs it

Usually the primary Grok Bot, as a scheduled routine.

## Tools

- Git and GitHub, logged in as the operator
- The operator's private knowledge repos (configure locally; do not publish private repo names from this skill)
- The day's logs, call notes, and already-approved artifacts on the shared box

## What this skill does not do

It does not create public repos, force-push, or write to any repository the operator has marked off-limits. It does not invent facts that did not happen today. Examples in `examples/` are fictional.
