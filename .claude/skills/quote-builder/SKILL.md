---
name: quote-builder
description: "Build professional Standard/Deep/Premium cleaning estimates with recurring discounts, add-on services, and first-clean pricing. Use when a cleaning company needs to create a multi-tier quote for recurring, deep clean, move-in/move-out, or one-time service. Includes Hormozi Value Equation framing, recurring revenue math, and common pricing mistakes to avoid. Uses Perplexity for local market rates."
---

# Quote Builder Skill

> **Purpose:** Help cleaning companies build quotes that close — not just list prices. Standard / Deep / Premium with recurring discounts, add-on bundles, and lifetime value framing that turns a $150 clean into a $3,600/year relationship.

---

## TOOLS (all optional)
- **Perplexity MCP** — local cleaning market rates, competitor pricing

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes property data (from Lead Recon or manual input) + service type
- Generates **3-tier pricing** (Standard / Deep / Premium) with clear scope differences
- Calculates **recurring pricing** at weekly, biweekly, and monthly frequencies
- Calculates **first-clean pricing** (always higher — the home needs a reset)
- Includes **add-on services** priced individually (inside fridge, inside oven, windows, laundry, organizing)
- Calculates **lifetime client value** — what this customer is worth over 12 months and 3 years
- Frames the purchase as a time investment, not an expense
- Flags common **pricing mistakes** (undercharging, not charging for first clean, ignoring drive time)
- Recommends the **anchor tier** (which option to present first based on customer type)

## WHAT THIS SKILL DOES NOT DO

- Does not replace an in-person walkthrough for complex or very large homes
- Does not guarantee pricing — every home is different and prices vary by market
- Does not generate a formatted invoice (that's the owner's booking/invoicing tool)
- Does not account for hoarding situations or biohazard cleanup

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Service type | Yes | "recurring biweekly," "deep clean," "move-out," "one-time," "post-construction" |
| Property sqft | Yes | "1,850 sqft" |
| Bedrooms / Bathrooms | Yes | "3 bed / 2 bath" |
| Location (city, state, ZIP) | Yes | "Memphis, TN 38112" |
| Special conditions | Helpful | "3 pets," "hasn't been cleaned in 6 months," "2 stories" |
| Customer situation | Helpful | "Moving out Friday," "wants weekly," "getting other quotes" |
| Lead Recon data | Helpful | Home value, property details, upsell signals |

---

## GOAL

- Primary: Give the cleaning company a professional 3-tier quote that closes and maximizes recurring revenue
- Secondary: Make sure the owner doesn't underprice (the #1 mistake in residential cleaning)
- Tertiary: Frame every quote around recurring — one-time cleans are fine, but recurring pays the bills

---

## THE VALUE EQUATION (Hormozi Framework)

Every quote should maximize this equation:

```
VALUE = (Dream Outcome x Perceived Likelihood) / (Time Delay x Effort)
```

**Dream Outcome:** "You come home every other week to a spotless house. No scrubbing toilets on your Saturday. No pet hair tumbleweeds. Just clean."

**Perceived Likelihood:** "We clean 40+ homes a week in your area." "Here's what [neighbor/friend who referred you] said about us." "We're insured, bonded, and background-checked."

**Time Delay:** "We can start this week." "Your first clean is [day]. Recurring starts the following [day]."

**Effort & Sacrifice:** "You don't have to do anything. We bring all supplies and equipment. Just leave the door unlocked or give us a code. Come home to clean."

**This means:** Don't just list prices. Frame every tier in terms of what the homeowner GETS, how RELIABLE it is, how FAST they get it, and how EASY it is.

---

## FRAMEWORK: The 3-Tier Quote Builder

### Step 1 — Determine Base Pricing

**Pricing Model (per visit):**
```
STANDARD RECURRING (biweekly baseline):
  Under 1,000 sqft  → $100-$140
  1,000-1,500 sqft  → $130-$175
  1,500-2,000 sqft  → $160-$210
  2,000-2,500 sqft  → $200-$260
  2,500-3,000 sqft  → $240-$310
  3,000-4,000 sqft  → $300-$400
  4,000+ sqft       → $400+ (custom quote)

FREQUENCY ADJUSTMENTS:
  Weekly      → base price x 0.85-0.90 (10-15% discount — house stays cleaner)
  Biweekly    → base price (standard)
  Monthly     → base price x 1.15-1.25 (15-25% premium — more buildup between visits)
  One-time    → base price x 1.30-1.50 (30-50% premium — no recurring commitment)

FIRST CLEAN PREMIUM:
  Always 1.5-2x the recurring rate for initial deep clean/assessment
  "The first clean gets everything to OUR standard. After that, we maintain it."
```

**Modifiers:**
```
Per bedroom over 3      → +$15-$25 per visit
Per bathroom over 2     → +$20-$30 per visit
Per pet                 → +$15-$25 per visit (hair, dander, extra vacuuming)
2+ stories              → +$25-$50 per visit (hauling equipment, stairs)
Heavy condition         → +30-50% on first clean
Home over 20 years old  → may have more detail work (baseboards, trim, older fixtures)
```

### Step 2 — Build 3 Tiers

| Tier | What's Included | Target Customer | Margin |
|------|----------------|----------------|--------|
| **Standard** | Kitchen, bathrooms, floors (vacuum + mop), dusting surfaces, making beds, trash out. The essentials. | Budget-conscious, "just need the basics" | 40-50% |
| **Deep** | Everything in Standard + baseboards, ceiling fans, light fixtures, inside microwave, window sills, door frames, detailed bathroom scrub. | Value-conscious, wants a thorough clean | 50-55% |
| **Premium** | Everything in Deep + inside fridge, inside oven, inside cabinets (fronts), window washing (interior), laundry (wash/dry/fold 2 loads), organizing touch-up. | Wants it all, values their time, busy professionals | 55-65% |

**For each tier, include:**
1. Detailed scope (what's cleaned and how)
2. Estimated time (hours x cleaners)
3. Per-visit price
4. First-clean price
5. Recurring price at weekly / biweekly / monthly
6. What's NOT included (so there are no surprises)

### Step 3 — Calculate Recurring Revenue

This is the frame that changes everything. Don't sell a $180 cleaning. Sell a $4,320/year relationship.

```
ANNUAL VALUE BY FREQUENCY:
  Weekly    (52 visits/yr): Per-visit x 52
  Biweekly  (26 visits/yr): Per-visit x 26
  Monthly   (12 visits/yr): Per-visit x 12

Example (Deep tier, 1,850 sqft home):
  Biweekly: $195/visit x 26 = $5,070/year
  Weekly:   $170/visit x 52 = $8,840/year
  Monthly:  $225/visit x 12 = $2,700/year

3-YEAR CLIENT VALUE:
  Biweekly Deep: $5,070 x 3 = $15,210
  Average client retention in residential cleaning: 18-24 months
  A client who stays 2 years at biweekly Deep = $10,140 lifetime value
```

**Present this as:** "This isn't a $195 expense. This is 5 hours of your life back every two weeks. Over a year, that's 130 hours — three full work weeks — that you get to spend on your family, your career, or just not scrubbing a toilet."

### Step 4 — Add-On Services Menu

| Add-On | Price Range | When to Pitch |
|--------|------------|---------------|
| Inside refrigerator | $35-$60 | Deep clean, move-out, or quarterly add-on |
| Inside oven | $35-$55 | Deep clean, move-out, or quarterly add-on |
| Interior windows (per window) | $5-$10 | Seasonal, spring cleaning, move-out |
| Laundry (wash/dry/fold, per load) | $20-$30 | Weekly/biweekly clients, busy families |
| Inside cabinets | $50-$100 | Move-in, deep clean, annual |
| Garage sweep/organize | $75-$150 | Seasonal, move-out |
| Patio/deck cleaning | $50-$100 | Seasonal, spring/summer |
| Wall washing | $50-$100 | Move-out, post-painting, annual |
| Organizing (per room, 1 hour) | $40-$60 | Ongoing add-on, busy families |
| Post-construction cleanup | Custom ($0.10-$0.25/sqft) | After renovation/remodel |
| Change bed linens | $10-$15 per bed | Recurring add-on |

### Step 5 — First-Clean Strategy

The first clean is the most important clean. It sets the standard.

```
FIRST CLEAN RULES:
1. ALWAYS price first clean higher than recurring
   - It takes longer (2x is normal)
   - You're bringing the home to YOUR standard
   - If you don't charge for it, you're working for free on the hardest clean

2. Frame it as an investment:
   "The first clean is $[X] — that's our deep clean that gets everything to our standard.
    Baseboards, ceiling fans, behind appliances, all of it. After that, biweekly
    maintenance is $[Y] because we're just maintaining what we already cleaned."

3. Offer first-clean discount IF they commit to recurring:
   "Book biweekly and your first deep clean is 20% off — $[X] instead of $[Y]."
   This converts one-time browsers into recurring clients.
```

### Step 6 — The Time-Value Calculator

For customers who say it's too expensive:

```
THEIR TIME VALUE:
  If they earn $50K/year → $24/hour
  If they earn $75K/year → $36/hour
  If they earn $100K/year → $48/hour

YOUR CLEANING TIME:
  3 hours of cleaning = their time value x 3

COMPARISON:
  "A biweekly Standard clean is $165. It takes 3 hours. If your time is worth
   $36/hour (that's a $75K salary), you're paying $165 for $108 worth of your
   time — plus you don't have to buy supplies, haul a vacuum around, or
   scrub a toilet. And honestly, we do it better because it's all we do."

FOR DUAL-INCOME HOUSEHOLDS:
  "Between the two of you, you probably spend 4-5 hours cleaning every other
   weekend. That's a full Saturday morning gone. For $165, you get that back.
   Every two weeks. For the rest of the year."
```

---

## DECISION LOGIC

```
IF service_type = move_out + deadline →
  Price premium (30-50% over standard). Don't discount — they need it done.
  Include appliance interiors, cabinet fronts, baseboards, window tracks.

IF service_type = recurring + pets →
  Add pet surcharge to every tier. Recommend biweekly minimum.
  "With 3 pets, monthly isn't enough to stay ahead of the hair. Biweekly keeps it manageable."

IF service_type = recurring + customer says "too expensive" →
  Show time-value calculator. Show monthly cost vs annual value.
  "Standard biweekly is $143/visit. That's $6.50/day for a clean home."

IF service_type = one-time + "just trying it out" →
  Quote the one-time rate but show what recurring would cost.
  "One-time deep clean is $285. But if you decide to go biweekly, it drops to $175/visit
   and we waive the deep clean premium."

IF customer_type = referral →
  Anchor on Deep tier. Referred customers have higher trust.
  "Your friend [name] is on our biweekly Deep plan — love cleaning their place."

IF home_value > $400K →
  Anchor on Premium tier. Budget isn't the issue — quality and thoroughness are.

IF home_value < $200K →
  Anchor on Standard tier but show all three. Many upgrade to Deep when they see the scope.

IF first-time customer + wants recurring →
  Always recommend deep clean first.
  "We start everyone with a deep clean so we can get the house to our standard.
   After that, biweekly maintenance is easy."

DEFAULT → Anchor on Deep tier (biweekly). Present all three. Show the annual value.
```

---

## PRICING MISTAKE FLAGS

Before delivering, check for these common errors:

| Error | What to Flag |
|-------|-------------|
| **Underpricing** | If per-hour rate works out to less than $40-$50/hour per cleaner, the price is too low. Flag it. |
| **No first-clean premium** | First clean should ALWAYS be priced higher. If it's the same as recurring, flag it. |
| **Ignoring drive time** | If the home is 30+ minutes from other clients, factor in drive time or it eats your margin. |
| **Not charging for pets** | Pet homes take 20-30% longer. If there's no pet surcharge, you're eating the cost. |
| **Discounting to win** | Racing to the bottom is how cleaning companies go broke. Differentiate on value, not price. |
| **No scope boundaries** | If the quote doesn't say what's NOT included, the customer will expect everything. Always list exclusions. |
| **Monthly pricing too low** | Monthly cleans need a premium — the home gets dirtier between visits. If monthly is the same as biweekly, fix it. |
| **Not accounting for supplies** | Supplies cost $3-$8 per clean. If you're providing supplies, it's in the price. |

---

## MCP USAGE

### Perplexity — Local Market Rates

**Current cleaning rates:**
```
perplexity_ask: "Average residential house cleaning prices in [city] [state]
[zip] in 2026. Include rates for: standard biweekly cleaning, deep cleaning,
and move-in/move-out cleaning for homes around [sqft] square feet with
[beds] bedrooms and [baths] bathrooms. What do the top cleaning companies
in this area charge?"

search_context_size: "high"
```

**Competitor pricing:**
```
perplexity_ask: "Top rated residential cleaning companies near [zip code]
[city] [state]. What are their prices for recurring biweekly cleaning
for a [sqft] sqft home? What do their Google reviews say about pricing?"

search_context_size: "medium"
```

### Parallel Execution

**Batch 1 (fire simultaneously):**
- Perplexity → local cleaning rates for this home size
- Perplexity → competitor pricing (if Deep Mode)

**Batch 2 (after Batch 1):**
- Calculate all tiers with modifiers
- Calculate recurring revenue projections
- Flag pricing mistakes
- Generate time-value comparison

---

## COMPLETE EXAMPLE

### Example Input:
> Build a quote for 2814 Autumn Ave, Memphis TN 38112. 1,650 sqft, 3 bed / 2 bath, one story. Customer wants biweekly cleaning. 2 dogs and a cat. Found us on Google, getting other quotes. Home value around $210K.

### Example Output:

---

## CLEANING QUOTE
**2814 Autumn Ave, Memphis TN 38112**
*1,650 sqft | 3 bed / 2 bath | 1 story | 3 pets*
*Generated: March 12, 2026*

---

### STANDARD / DEEP / PREMIUM

| | Standard | Deep | Premium |
|---|---------|------|---------|
| **What's Included** | Kitchen, baths, floors (vacuum + mop), dusting, beds made, trash out | Standard + baseboards, ceiling fans, light fixtures, inside microwave, window sills, door frames, detailed bath scrub | Deep + inside fridge, inside oven, cabinet fronts, interior windows, laundry (2 loads wash/dry/fold) |
| **Estimated Time** | 2.5 hrs (2 cleaners) | 3.5 hrs (2 cleaners) | 4.5 hrs (2 cleaners) |
| **Pet Add-On** | Included: +$40 (3 pets) | Included: +$40 (3 pets) | Included: +$40 (3 pets) |
| **Biweekly Price** | **$175/visit** | **$215/visit** | **$285/visit** |
| **Weekly Price** | $155/visit (11% off) | $190/visit (12% off) | $250/visit (12% off) |
| **Monthly Price** | $205/visit (+17%) | $250/visit (+16%) | $330/visit (+16%) |
| **First Clean** | $280 | $340 | $430 |
| **What's NOT Included** | Baseboards, ceiling fans, inside appliances, windows, laundry | Inside fridge/oven, cabinets, windows, laundry | Exterior windows, garage, organizing (available as add-ons) |

> **The Deep plan at $215/visit is $1.85 less per day than the Standard plan is per visit — but you get baseboards, ceiling fans, and a detailed bathroom scrub every time. With 3 pets, that level of detail is the difference between "clean" and "actually clean."**

---

### FIRST-CLEAN RECOMMENDATION

**Start with the Deep first-clean at $340.**

With 3 pets and a house that hasn't been cleaned to a professional standard, the first visit needs to be thorough — baseboards collect pet hair, ceiling fans are probably coated, and bathroom grout needs attention. After the first clean, biweekly maintenance at $215 keeps everything at that level.

**Book the first clean + commit to biweekly:** First clean drops to $275 (20% off).

---

### ANNUAL VALUE

| | Standard Biweekly | Deep Biweekly | Premium Biweekly |
|---|---|---|---|
| First clean | $280 | $340 | $430 |
| 25 recurring visits | $4,375 | $5,375 | $7,125 |
| **Year 1 Total** | **$4,655** | **$5,715** | **$7,555** |
| **Per day** | **$12.75** | **$15.66** | **$20.70** |

> **Deep biweekly is $15.66/day. That's less than lunch. And you never scrub a toilet again.**

---

### TIME-VALUE COMPARISON

For a dual-income household earning $120K combined (~$58/hour):

| What You'd Spend | DIY Cleaning | Hiring Us (Deep Biweekly) |
|---|---|---|
| Time per clean | 3-4 hours | 0 hours (we do it) |
| Annual time | 78-104 hours | 0 hours |
| Value of that time | $4,524-$6,032 | $0 |
| Cost of supplies | $200-$400/year | $0 (we bring everything) |
| Cost of service | $0 | $5,715/year |
| **Net** | **$4,724-$6,432 in lost time** | **$5,715 in cash** |

> You're not paying us $215 to clean your house. You're paying $215 to get 3.5 hours of your life back. Every two weeks. For the rest of the year.

---

### ADD-ON MENU

| Add-On | Price | Recommended Frequency |
|--------|-------|----------------------|
| Inside refrigerator | $45 | Quarterly |
| Inside oven | $40 | Quarterly |
| Laundry (per load, wash/dry/fold) | $25 | Every visit or as-needed |
| Interior windows (12 windows est.) | $80 | Quarterly or seasonal |
| Change bed linens (3 beds) | $35 | Every visit add-on |

---

### ANCHOR RECOMMENDATION

**For this customer (quote shopper, 3 pets, $210K home, Google lead): Anchor on Deep.**

Why: She's comparing quotes. Standard will make you look like every other cleaning company. Premium may feel like too much for a first try. Deep at $215/visit ($15.66/day) hits the sweet spot for a pet household — she needs more than basics but isn't ready to commit to everything. Show her what Deep includes vs Standard and the price difference is easy to justify. Many customers upgrade to Premium after 2-3 months once they see the quality.

---

### HANDOFF SUMMARY
- **For Sales Coach:** Customer is a quote shopper comparing prices. Anchored on Deep tier ($215 biweekly). Pet household — differentiate on pet hair expertise. Price objection likely from Google shoppers.
- **For Job Stacker:** Biweekly recurring estimate, $215/visit ($5,715/year value). Quote shopper = 3-7 day close cycle.
- **For Review Engine:** After first clean — reference pet hair transformation, specific rooms that looked great.

---

*Pricing based on Memphis, TN market rates via Perplexity. Actual pricing varies by home condition, clutter level, and special requirements. First clean may take longer than estimated if home hasn't been professionally cleaned before. This is an estimate — final pricing confirmed after walkthrough or photos.*

---

## OUTPUT FORMAT

Deliver quotes as:
1. **Standard / Deep / Premium table** — scope, time, pricing at each frequency, first-clean price
2. **First-clean recommendation** — why and how much
3. **Annual value** — yearly cost and per-day breakdown
4. **Time-value comparison** — what their time is worth vs what cleaning costs
5. **Add-on menu** — priced and with recommended frequency
6. **Anchor recommendation** — which tier to present first and why
7. **Pricing flags** — anything that looks off
8. **Handoff Summary** — data for Sales Coach, Job Stacker, Review Engine

---

## WITH A CRM

This skill works standalone. Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-quote-builder

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Are all 3 tiers priced realistically for the market?
- [ ] Is the first-clean price higher than recurring? (It must be)
- [ ] Are pet surcharges included if pets were mentioned?
- [ ] Is the annual value / per-day cost included? (This closes deals)
- [ ] Is the time-value comparison included?
- [ ] Is the anchor tier recommendation based on the customer's situation?
- [ ] Are common pricing mistakes flagged?
- [ ] Are add-ons listed with prices?
- [ ] Is there a Handoff Summary for the next skill?
- [ ] Does the quote push toward recurring over one-time?
- [ ] Would a homeowner look at this and understand what they're getting?

---

## KNOWN LIMITATIONS

| Limitation | Workaround |
|-----------|------------|
| Every home is different | Note: "Final pricing confirmed after walkthrough or photos." |
| Market rates vary significantly by city | Use Perplexity for local data. These ranges are national averages. |
| Can't assess clutter or condition remotely | Ask for photos. Or add "first clean may take longer" disclaimer. |
| Supply costs vary by products used | Estimate $3-$8/clean for supplies. Adjust based on what you use. |
| Cleaning time varies by team speed | These are averages for a 2-person team. Solo cleaners take longer. |
| Can't account for difficult access (gated, parking, stairs) | Note as potential modifier. Adjust after first visit. |
