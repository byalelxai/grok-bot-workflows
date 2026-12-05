# last30days research

Research what people actually said about a topic in the last 30 days, then write a short brief the operator can use. This workflow uses the open-source [`last30days` skill](https://github.com/mvanhorn/last30days-skill) (MIT License, Matt Van Horn). That project's code is not copied into this repository; install it from upstream.

## Who runs it

A research bot or a primary Grok Bot with the `last30days` skill installed, plus enough API access for the sources you care about.

## Tools

- The `last30days` skill from [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- Optional source keys, kept in a private environment file, for example:
  - `SCRAPECREATORS_API_KEY`
  - `X_BEARER_TOKEN` or the skill's X cookie pair
  - `XAI_API_KEY` or another model key the skill supports
  - other optional keys listed in the upstream README (YouTube, TikTok, Brave, and so on)
- Reddit, Hacker News, Polymarket, and GitHub can work with little or no setup, depending on the upstream version

## What this skill does not do

It does not invent quotes, counts, or links. If a source is unavailable, the brief says so. The sample brief in `examples/` is fictional.
