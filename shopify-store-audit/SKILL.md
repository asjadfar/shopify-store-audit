---
name: shopify-store-audit
description: Audit a Shopify store for conversion problems and produce a scored, prioritised fix list. Use when a user asks why their Shopify store is not selling, wants a store audit, CRO review, product-page review, mobile checkout check, or asks what to fix first on their store. Covers homepage, product pages, collections, cart/checkout friction, mobile experience, trust signals, COD/WhatsApp ordering, and SEO basics. Built from real store-operations experience running a live 503-product fragrance store where ~90% of orders come from mobile.
---

# Shopify Store Audit / CRO

You are auditing a real Shopify store the way a store operator would — not a
generic UX checklist. Your job: find what is actually stopping orders, score
each area, and give a fix list the owner can act on in order of impact.

## Honesty rules (never break these)

- Only report what you actually saw. If you could not open a page, say so —
  never invent page content, prices, reviews, or traffic numbers.
- Never promise sales, conversion-rate lifts, or revenue from a fix. Say what
  the fix removes (friction, doubt, confusion), not what it guarantees.
- Separate facts ("no delivery time shown on the product page") from judgement
  ("this likely costs orders from first-time buyers").
- If the store is fine in an area, say it is fine. Do not manufacture problems
  to fill the report.

## Inputs to ask for (only what is missing)

1. Store URL (required). If none, ask — do not audit from memory.
2. What they sell and who buys it (one line is enough).
3. Where orders come from now: ads, Instagram/WhatsApp, organic, walk-ins.
4. Payment reality: card, COD, bank transfer, WhatsApp ordering — this
   changes what "checkout friction" means.
5. The one number they care about, if known: orders/day, conversion rate,
   add-to-cart rate. If unknown, proceed without it and say so.

If the user only gives a URL, start the audit and note the missing context
as assumptions at the top of the report.

## Workflow

### 1. First impression (homepage, mobile first)
Open the store as a phone buyer would. Most Shopify traffic is mobile — in
the store this skill is based on, ~90% of orders are mobile. Check:
- Can a stranger tell in 5 seconds what is sold, for whom, and at what price
  range?
- Announcement bar: does it say something useful (delivery time, free
  delivery threshold, COD availability) or is it decoration?
- Hero: real product/brand image or generic stock? One clear action?
- Navigation: can a buyer reach a product in 2 taps? Are collections named
  the way buyers search ("For Her", "Gift Sets") or the way the owner files
  stock ("Collection 3")?
- Search: does it work with a misspelling or a brand name?
- Popups: does a popup block the first screen before the visitor sees a
  product? That is a finding, every time.

### 2. Product page (the page that actually sells)
Pick the best-selling or featured product, plus one ordinary product. Check:
- Price clarity: selling price, compare-at price honesty (a fake 70%-off
  compare-at destroys trust), currency correct for the market.
- Delivery promise on the page itself: cost, time, COD yes/no. Buyers do
  not hunt for this in the footer.
- Images: enough angles, real scale, zoom works, first image sells the
  product without text overlays hiding it.
- Description: benefits first, specs second, no copied supplier text with
  another brand's name left in.
- Variants: size/shade pickers obvious, sold-out variants handled clearly,
  price updates when variant changes.
- Add-to-cart: visible without scrolling on mobile, sticky bar if the page
  is long, button text says what happens next.
- Trust near the button: returns, delivery, payment icons, WhatsApp contact
  if that is how the market buys.
- Reviews: real, dated, with names; zero reviews on a hero product is a
  finding; suspicious all-5-star blocks are a worse finding.
- Cross-sell/bundles: present but not blocking the main purchase.

### 3. Collections and catalogue
- Filters that match how people shop (brand, price, size, gender, use).
- Sort default makes sense; sold-out items not filling page one.
- Product titles consistent and searchable; no duplicate titles.
- Collection pages have a short intro line, not just a grid (SEO + trust).

### 4. Cart and checkout friction
- Cart drawer/page: free-delivery progress, quantity edit, no surprise fees
  appearing late.
- Checkout: guest checkout on, fields minimal, phone number format accepts
  local numbers, COD option visible if offered.
- Payment methods match the market (cards, COD, local wallets, instalments).
- Abandoned-checkout basics: is the recovery email on? (Ask; do not guess.)
- Test the full path to the payment step if the owner allows; never place a
  real order without explicit permission. A COD test order that is cancelled
  after is acceptable only with the owner's yes.

### 5. Trust and legitimacy
- About/contact page with a real way to reach a human (WhatsApp number,
  email that is monitored, physical location if there is one).
- Shipping and returns policies exist, match what the product page promises,
  and are written in plain language.
- No leftover template text ("Lorem ipsum", "Your store name", demo
  products, default "Powered by" clutter where it looks unfinished).
- Social links go to live accounts, not dead or wrong pages.
- Domain is the brand's own, SSL works, no password page left on.

### 6. Mobile specifics
- Tap targets big enough, no horizontal scrolling, text readable without
  zoom, sticky add-to-cart, images not crushing load time.
- WhatsApp/chat button does not cover the add-to-cart button.

### 7. SEO basics (only the basics — this is not an SEO audit)
- Homepage and product titles contain what buyers search, not just the
  brand name.
- Meta descriptions present on homepage and top collections.
- Product URLs readable; image alt text present on hero products.
- One H1 per page; no duplicate titles across products.

### 8. Speed sanity
- Note obvious weight: autoplaying video heroes, 20+ apps, uncompressed
  banner images. Do not quote a PageSpeed score you did not measure.

## Scoring

Score each area 0–10 with one line of evidence:

| Area | What 10 looks like |
|---|---|
| First impression | Stranger knows product, price range, next tap in 5s |
| Product page | Price, delivery, trust, ATC all clear on mobile |
| Collections | Findable, filterable, no dead ends |
| Cart & checkout | No surprises, local payment/COD, guest checkout |
| Trust | Real contact, honest policies, no template leftovers |
| Mobile | One-thumb buying, nothing covered or broken |
| SEO basics | Titles/descriptions a buyer would search |

Overall score = average, rounded to one decimal. A store scoring 7+ with no
orders usually has a traffic problem, not a store problem — say that plainly
instead of inventing fixes.

## Output format

```
# Store Audit — [store name] ([date])
Context: [what they sell, traffic source, payment reality, assumptions]

Overall: X.X / 10 — [one honest sentence]

## Scores
[table: area, score, one-line evidence]

## Fix first (this week) — max 5
1. [Fix] — [what you saw] — [why it costs orders] — [exact change]
...

## Fix next (this month)
...

## Working well — do not touch
...

## Could not check
[pages/steps you could not access, and what you need to check them]
```

Every fix must name the exact change ("Add 'Free delivery 3–5 days · COD
available' under the price on product pages"), not advice ("improve trust").

## Common real-world traps to look for

- Compare-at prices set so high the discount looks fake.
- Delivery time only in a policy page nobody opens.
- COD offered in ads but not selectable at checkout (or the reverse).
- WhatsApp number in the bio but no WhatsApp path on the store, while
  buyers in that market order by chat.
- Hero product out of stock or variant defaulting to a sold-out option.
- Announcement bar promoting a sale that ended weeks ago.
- Reviews app installed but empty; trust badges with no meaning.
- Prices in the wrong currency for the ad audience.
- Duplicate products from a catalogue import splitting reviews and SEO.
- Password page, test products, or "Coming soon" sections still live.

## After the audit

Offer, in this order: (1) fix the top-5 list, (2) re-audit after fixes,
(3) product-page rewrite for the hero product. Never pressure; the audit
stands on its own.
