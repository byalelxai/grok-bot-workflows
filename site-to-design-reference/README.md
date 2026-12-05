# Site to design reference

When the operator shows a website they like (a top-to-bottom recording, a screenshot, or a URL), capture it as a reusable design reference and then build an inspired — not copied — page for their own project.

## Who runs it

A builder or designer bot, or a primary Grok Bot that can fetch pages, extract visual tokens, and ship a static preview.

## Tools

- `curl` (or a browser) to fetch the reference page and its CSS
- Optional screenshots at desktop and mobile widths
- A new git repo for the operator's project
- A free preview host (for example a static-site CLI), only after the usual deploy rules

## What this skill does not do

It does not clone the reference site's copy, images, logos, or name, and it does not attach a custom domain until the operator approves that step. Examples in `examples/` are fictional.
