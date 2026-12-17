# Shopify Store Audit / CRO — Claude Skill

Audit a Shopify store the way a store operator would: scored findings,
evidence for every score, and a fix list in order of impact. No fake
promises, no invented numbers — only what is actually on the store.

## Why this exists

Most audit checklists are generic UX advice. This one is built from running
a live Shopify fragrance store (503 products, 53 brands) where ~90% of
orders come from mobile and many buyers order by COD and WhatsApp. It checks
the things that actually stop orders in that reality: delivery promise
missing from the product page, fake compare-at discounts, COD promised in
ads but missing at checkout, popups blocking the first mobile screen,
template leftovers that make a real store look unfinished.

## What it does

- Scores 7 areas 0–10 with one line of evidence each: first impression,
  product page, collections, cart & checkout, trust, mobile, SEO basics.
- Gives a "fix first" list (max 5) with the exact change to make.
- Names what is working well and should not be touched.
- States plainly what it could not check.
- If the store is fine and orders are not coming, it says the problem is
  probably traffic — it does not manufacture fixes.

## How to use

Install the skill, then ask:

> Audit my Shopify store: https://yourstore.com — we sell perfume in
> Malaysia, orders come from Meta ads, COD and card.

You get the full scored report. See `examples/` for a sample audit.

## Honesty rules built in

- Only reports what it saw; never invents content, prices, or traffic.
- Never promises sales or conversion lifts from a fix.
- Separates facts from judgement.

## Author

Asjad Farooq — Shopify store designer; runs the digital side of a live
fragrance store (503 products / 53 brands, mobile-first, Meta ads to real
orders). Store design packages and audits: ask for a free demo first,
payment after you have seen it.
