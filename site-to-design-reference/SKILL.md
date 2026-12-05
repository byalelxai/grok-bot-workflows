---
name: Site to design reference
description: >-
  Use when the operator shows (via screen recording, screenshot, or URL)
  a website they want their project to look like: capture it as a reusable
  design reference and build an inspired, not copied, landing page.
---

# Site to design reference

Input: a reference site URL (often shown in a top-to-bottom scroll recording) and the operator's own project (brand, offer, facts).

## 1. Capture the reference

1. Note the section order exactly as shown, top to bottom (hero, logo row, service cards, stats, tag grid, testimonials, FAQ, final call to action, footer, cookie banner, or whatever is actually there).
2. Fetch the page and its CSS with `curl` (use a browser User-Agent). Detect the builder (Squarespace, Webflow, Next.js, and so on) if you can.
3. Extract tokens: background and section colors, text colors, accent, fonts and weights, type scale, spacing rhythm, card radius and shadow, button shape, and max content width.
4. Optionally screenshot at 1440px and 390px.
5. Write a `DESIGN.md` design reference (tokens, section-by-section anatomy, do and don't), plus key frames if you have them. Put a copy in the operator's knowledge base if they have one.

## 2. Build the operator's page in that style

1. Use a new repo. Never touch repositories the operator has marked off-limits.
2. Follow the reference's section order and rhythm, but write original copy and never reuse the reference's text, images, logos, or name.
3. Fill sections only with verified facts from the operator. Sections that need proof (testimonials, client logos, stats, case studies) stay hidden until the operator supplies real content. List those slots for them.
4. Prefer a static site (no server, no database), mobile-first, with basic SEO and link-preview meta tags.
5. Deploy a preview to the operator's free host only when that is part of the request. Switch off any team visitor protection if the page is meant to be public. Do not attach a custom domain until the operator approves it.
6. Verify the live page returns a normal successful response and take desktop and mobile screenshots.

## 3. Report

Share the preview link, a screenshot, the hidden slots and the exact facts still needed to fill them, and any domain or DNS step that remains.
