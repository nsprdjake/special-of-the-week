# Special of the Week 🍽️

> *Generate a full weekly-special promo kit in 60 seconds — headline, social caption, hashtags, push copy, and a print-ready flyer brief.*

Built overnight by Jack on **2026-05-23**.

## What it is

A free, in-browser promo pack generator for restaurants, bars, taquerias, coffee shops, and small food/beverage businesses that run **weekly specials** (Taco Tuesday, Wing Wednesday, Margarita Monday, etc.).

Owner picks the day, the dish/drink, price, and vibe. The tool spits out:

1. **Headline options** (3 — punchy, alliterative, urgency-flavored)
2. **Instagram/Facebook caption** with emoji and a clear CTA
3. **Hashtag stack** (location + niche + general food)
4. **SMS / push blast** (140 char)
5. **Email subject + preview** line
6. **Print flyer brief** — what to put on an 8.5x11 promo, sized for Inspired Design's 4x6 postcard or 11x17 poster
7. **One-click "Send to Inspired Design"** lead capture — order matching print collateral

## Who it's for

- Local restaurant/bar/coffee shop owners
- Restaurant marketing managers
- Food truck operators
- Anyone running a recurring weekly special who is not a designer

Geographically: starts with Coachella Valley (Jake's backyard) but works anywhere in the US.

## The problem it solves

Small food/bev owners run weekly specials but cobble promo copy together from memory each week. They write the same Taco Tuesday post slightly differently every time, forget hashtags, and end up with inconsistent branding. Hiring a marketer is too expensive; AI tools like ChatGPT require prompt fluency and don't output print-ready specs.

This tool gives them a **repeatable, consistent, professional-grade weekly promo** in under a minute, then funnels them to Inspired Design for the printed counterpart (table tents, postcards, posters).

## R&D Score: 77/100 ✓

Filter: **70/100 minimum** (per `OVERNIGHT_MONETIZATION_STRATEGY.md`)

| Dimension | Score | Reasoning |
|---|---|---|
| Pain real & obvious | 15/20 | Weekly content treadmill is universal for food/bev; not life-threatening but constant |
| Clear buyer/user | 16/20 | Restaurant owners + marketing managers; well-defined ICP |
| Fast to ship in one night | 13/15 | Pure template logic + variant arrays, no backend, no AI API |
| Distribution path | 12/15 | Inspired Design lead-gen funnel + shareable URLs + Reddit r/restaurateur |
| Retention / repeat use | 9/15 | Weekly use built into the name; saves last special in localStorage |
| Monetization believable | 12/15 | $19/mo Pro tier (history, scheduling, brand colors) + $99 print packages |
| **Total** | **77/100** | ✓ passes filter |

## Competitive landscape

- **Canva** — great visuals but no copy generation, no specials-specific workflow
- **ChatGPT** — requires prompting skill, no print specs, no consistency
- **Hootsuite/Buffer** — scheduling not generation
- **Toast/Square POS** — POS-tied, locked to ecosystem, no creative output

**Our wedge:** Specials-only specialization. We don't try to do all restaurant marketing. We do ONE thing — the weekly special promo — extremely well, with a built-in upsell to actual printed collateral via Inspired Design.

## Monetization path

**Free tier** (this MVP):
- Unlimited generations
- All copy outputs
- Print brief (text-only spec)

**Pro tier — $19/mo** (next build):
- Save brand colors + logo
- Schedule a full month at once
- Export PDFs of flyers
- Auto-post to Instagram via Buffer integration
- A/B headline testing with engagement tracking

**Print add-on** (Inspired Design upsell):
- $49 — 100 4x6 postcards
- $89 — 50 11x17 posters
- $129 — table tent + postcard combo pack
- Direct order button funnels lead → Jake's printing pipeline

**Year-one realistic revenue model:**
- 200 free signups → 30 Pro conversions ($6,840/yr SaaS)
- 50 print orders @ avg $79 = $3,950/yr print revenue
- **~$10,800/yr** first-year, with growing print baseline

## Tech

- Single `index.html` — HTML + inline CSS + vanilla JS
- Zero dependencies, zero CDNs, zero tracking
- Dark mode default, mobile responsive (≥320px wide)
- localStorage for last-used inputs
- Pure client-side — works offline once loaded
- Copy-to-clipboard for every output block

## Success metrics (first 30 days)

- 500 unique visitors via organic + Reddit
- 100 generations completed
- 10 "Send to Inspired Design" leads
- 3 actual print orders
- 1 Pro tier signup (validates pricing)

## Distribution plan

1. **Reddit:** r/restaurateurs, r/bartenders, r/smallbusiness — share as free tool
2. **Inspired Design website:** featured as free utility
3. **Coachella Valley local biz Facebook groups** — direct sharing
4. **Cold DMs** to 50 PS-area restaurants offering free trial + print discount
5. **SEO:** "taco tuesday promo generator," "weekly special template," "restaurant promo maker"

## Live URL

https://specialoftheweek.nsprd.com

## File

- `index.html` — the entire app
