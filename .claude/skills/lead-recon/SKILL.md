---
name: lead-recon
description: "Instantly research an incoming residential cleaning lead — property data, home size, estimated cleaning time, and a ready-to-send speed response. Use when a lead comes in from any source (web form, Google LSA, Thumbtack, Nextdoor, referral) and the cleaner needs to respond fast with a personalized message. Uses Firecrawl for Redfin/Zillow property scraping and Perplexity for local market data. Has two modes: Fast (60-second response) and Deep (full research report)."
---

# Lead Recon Skill

> **Purpose:** When a cleaning lead comes in, arm the owner with property intel and a personalized speed response in under 60 seconds — because the first cleaner to respond with context wins the job.

---

## TOOLS (all optional)
- **Perplexity MCP** — neighborhood data, local cleaning market pricing
- **Firecrawl MCP** — scraping Redfin/Zillow for property details

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes an address (minimum) and researches the property
- Pulls property details (sqft, beds/baths, year built, home value, stories) from Redfin/Zillow
- Estimates cleaning time based on home size, bedrooms, and bathrooms
- Generates a **Speed Response** — a ready-to-send text that references their specific home
- Classifies the lead into one of 4 priority buckets: Urgent / Hot / Warm / Cold
- Identifies upsell signals (large home, pets mentioned, recent move, multiple bathrooms)
- **Fast Mode:** Address only → cleaning time estimate + speed response in 60 seconds
- **Deep Mode:** Full property research + neighborhood context + pricing intelligence

## WHAT THIS SKILL DOES NOT DO

- Does not provide a binding quote (that requires a walkthrough or photos)
- Does not guarantee cleaning time — it's an estimate based on home size
- Does not skip trace or find phone numbers
- Does not replace the owner's judgment on pricing for specialty situations

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Property address | Yes | "4821 Cedar Ln, Memphis TN 38118" |
| Lead source | Helpful | "Google," "Thumbtack," "Nextdoor," "referral," "web form" |
| What they need | Helpful | "Weekly cleaning," "deep clean," "move-out clean," "one-time" |
| Special details | Helpful | "2 dogs," "just moved in," "haven't cleaned in months" |
| Mode | Optional | "fast" (default) or "deep" |

> **Minimum viable input:** Just the address. Everything else improves the output but isn't required.

---

## GOAL

- Primary: Get a personalized speed response out in under 60 seconds (Fast Mode) or 5 minutes (Deep Mode)
- Secondary: Give the cleaning company enough context to sound like they already know the home
- Tertiary: Identify upsell opportunities (recurring plan, add-on services, deep clean before recurring)

---

## THE SPEED ADVANTAGE

**78% of customers hire the first service provider who responds professionally.** Cleaning leads — especially from Google, Thumbtack, and Nextdoor — contact 3-5 companies simultaneously. The average response time for cleaning companies is 5+ hours. Responding in 60 seconds with something personalized puts you ahead of every competitor.

---

## FRAMEWORK: Fast Mode vs. Deep Mode

### FAST MODE (Default — 60 seconds)

**When to use:** Every incoming lead. No exceptions. Speed beats depth.

**What happens:**
1. Take the address
2. Estimate home size from address context (neighborhood, city, ZIP)
3. Estimate cleaning time (see Cleaning Time Calculator below)
4. Generate speed response based on what you know
5. Classify as Urgent / Hot / Warm / Cold

**No MCP calls in Fast Mode.** Pure logic and estimation. The response goes out NOW.

**Cleaning Time Calculator:**
```
Base time by sqft:
  Under 1,000 sqft  → 1.5-2 hours (1 cleaner)
  1,000-1,500 sqft  → 2-2.5 hours (1 cleaner)
  1,500-2,000 sqft  → 2.5-3 hours (1-2 cleaners)
  2,000-2,500 sqft  → 3-3.5 hours (2 cleaners)
  2,500-3,000 sqft  → 3.5-4 hours (2 cleaners)
  3,000-4,000 sqft  → 4-5 hours (2-3 cleaners)
  4,000+ sqft       → 5+ hours (2-3 cleaners)

MODIFIERS:
  Per bedroom over 3 → add 15-20 min
  Per bathroom over 2 → add 20-25 min
  Pets mentioned → add 20-30 min (hair, dander, extra vacuuming)
  "Haven't cleaned in a while" → multiply by 1.5x for first clean
  Move-in/move-out → multiply by 1.5-2x (appliance interiors, cabinets, baseboards)
  Post-construction → multiply by 2-3x (dust everywhere, detail work)

FIRST CLEAN is always longer than recurring — estimate 1.5x the recurring time
```

**Bedroom/Bathroom Estimator (when only sqft is known):**
```
Under 1,000 sqft  → likely 1-2 bed / 1 bath
1,000-1,500 sqft  → likely 2-3 bed / 1-2 bath
1,500-2,000 sqft  → likely 3 bed / 2 bath
2,000-2,500 sqft  → likely 3-4 bed / 2-2.5 bath
2,500-3,000 sqft  → likely 4 bed / 2.5-3 bath
3,000-4,000 sqft  → likely 4-5 bed / 3-4 bath
4,000+ sqft       → likely 5+ bed / 4+ bath
```

**Lead Classification (4 buckets):**

| Bucket | Signals | Response Speed |
|--------|---------|---------------|
| **URGENT** | Move-out with deadline, showing house for sale, event/party this weekend, post-construction | Respond in < 5 minutes |
| **HOT** | Actively requesting quotes, wants recurring cleaning, referral, "ready to book" | Respond in < 15 minutes |
| **WARM** | One-time deep clean, "thinking about it," seasonal clean, spring cleaning | Respond within 1 hour |
| **COLD** | "Just getting prices," info-only, no timeline, "maybe someday" | Respond within 4 hours |

### DEEP MODE (3-5 minutes)

**When to use:** After speed response is sent, OR for high-value leads (large homes, recurring potential).

**What happens (in addition to Fast Mode):**
1. Firecrawl → scrape Redfin/Zillow for property details
2. Perplexity → pull local cleaning market pricing, competitor rates
3. Build full property profile with size, layout, age, and value
4. Estimate appropriate pricing range based on local market
5. Identify all upsell opportunities
6. Generate deeper talking points for the booking call

---

## SPEED RESPONSE TEMPLATES

### Recurring Cleaning Lead
```
"Hi [Name], this is [Owner] with [Company]. I saw your request for [address] —
looks like a [bed]/[bath] around [sqft] sqft. We clean a lot of homes in
[neighborhood/area]. I'd love to get you set up — what day of the week works
best for you?"
```

### One-Time / Deep Clean Lead
```
"Hi [Name], this is [Owner] with [Company]. Got your request for a deep clean
at [address]. For a home your size, that usually takes about [time estimate]
and runs $[range]. Want to lock in a date? I have availability [this week/next week]."
```

### Move-In/Move-Out Lead
```
"Hi [Name], this is [Owner] with [Company]. I can help with the move-out clean
at [address]. What's your move-out date? I'll get you on the schedule so the
place is spotless for the walkthrough."
```

### Referral Lead
```
"Hi [Name], [referrer] told me you're looking for a cleaner for [address].
We love taking care of their home — happy to do the same for you. What kind
of cleaning are you looking for?"
```

### Generic / Unknown
```
"Hi [Name], this is [Owner] with [Company]. Got your message about [address].
Are you looking for a one-time clean or something regular? I can put together
some options for you."
```

---

## DEEP MODE: MCP USAGE

### Firecrawl — Property Data

**Find Redfin URL:**
```
firecrawl_search:
  query: "[full address] site:redfin.com"
  limit: 3
```

**Scrape property details:**
```
firecrawl_scrape:
  url: "[redfin URL]"
  formats: [{ type: "json", prompt: "Extract: address, bedrooms, bathrooms,
    sqft, year_built, stories, lot_size, property_type, redfin_estimate,
    last_sale_date", schema: {...} }]
  proxy: "stealth"
  waitFor: 5000
```

**If Redfin fails:** Try Zillow. Search `"[address]" site:zillow.com` via Firecrawl, then scrape.

### Perplexity — Market Context

**Local cleaning market rates:**
```
perplexity_ask: "Average residential house cleaning prices in [city] [state]
[zip] in 2026. Include rates for: standard recurring clean (weekly, biweekly,
monthly), deep clean, move-in/move-out clean. Price per sqft or per hour
for homes around [sqft] square feet."

search_context_size: "high"
```

**Local competition (optional):**
```
perplexity_ask: "Top rated residential cleaning companies near [zip code]
[city] [state] on Google Maps. How many reviews does the top-rated company
have and what is their star rating?"

search_context_size: "medium"
```

### Parallel Execution

**Batch 1 (fire simultaneously):**
- Firecrawl → Redfin property scrape
- Perplexity → local cleaning rates

**Batch 2 (after Batch 1):**
- Compile full profile
- Generate deep talking points

---

## UPSELL SIGNAL DETECTION

| Signal | What It Means | Upsell Opportunity |
|--------|--------------|-------------------|
| 3+ bathrooms | More cleaning time, higher ticket | Premium pricing tier |
| 2,500+ sqft | Large home, needs team | 2-person team upsell, premium pricing |
| Pets mentioned | Extra hair, dander, odor | Pet add-on ($25-$50/visit) |
| "Just moved in" | Everything needs cleaning, fresh start | Deep clean first, then recurring |
| "Haven't cleaned in months" | First clean will be heavy | Deep clean before starting recurring |
| "Selling the house" | Needs to look perfect, deadline pressure | Move-out clean + pre-showing touch-ups |
| Referral customer | High trust, likely to commit to recurring | Pitch recurring right away |
| Home value $400K+ | Budget likely not the constraint, quality matters | Premium service tier |
| Multiple stories | More work, stair areas | Multi-story surcharge |
| Asking about recurring | Already sold on the concept | Lock them into biweekly/weekly |

---

## DECISION LOGIC

```
IF only address provided → Run Fast Mode, classify as WARM (no urgency data)
IF "move out" / "moving" / "deadline" / "showing" → Classify URGENT
IF "recurring" / "weekly" / "biweekly" / "regular" / "referral" → Classify HOT
IF "deep clean" / "one-time" / "spring cleaning" → Classify WARM
IF "prices" / "thinking about" / "how much" / "just looking" → Classify COLD
IF lead source is Google or Thumbtack → Classify one level hotter (actively searching)
IF lead source is referral → Classify one level hotter + use referral template
IF home is 3,000+ sqft → Note as high-value lead, prioritize
IF mode = "deep" OR owner says "tell me more about this lead" → Run Deep Mode
DEFAULT → Fast Mode with WARM classification
```

---

## CONSTRAINTS

- [ ] Fast Mode NEVER makes MCP calls — speed is the entire point
- [ ] Never present cleaning time as exact — always "usually takes about" or "estimated"
- [ ] Never quote a binding price without photos or walkthrough — provide ranges only
- [ ] Speed response must be under 160 characters for SMS (2-3 sentences)
- [ ] Always end speed response with a question (questions get replies)
- [ ] If lead is URGENT, response goes out before any research
- [ ] Deep Mode always references where data came from (Redfin, Perplexity, etc.)
- [ ] Never trash competitor cleaners by name in responses
- [ ] If home value is very high ($500K+), assume premium customer — adjust tone accordingly
- [ ] Always push toward recurring over one-time — recurring is the business

---

## COMPLETE EXAMPLE

### Example Input:
> Run lead recon on 2814 Autumn Ave, Memphis TN 38112. She wants biweekly cleaning, found us on Google. Has 2 dogs and a cat.

### Example Output (Fast Mode):

---

## LEAD RECON — FAST MODE
**2814 Autumn Ave, Memphis TN 38112**
*Classification: HOT | Source: Google*

**Quick Profile:**
- Memphis 38112 → mix of 1950s-1970s homes, typically 1,400-2,000 sqft
- Likely 3 bed / 1.5-2 bath based on area
- Estimated cleaning time: 2.5-3 hours (1-2 cleaners)
- Pet modifier: +30 min (2 dogs + 1 cat = heavy hair/dander situation)
- Adjusted estimate: 3-3.5 hours for standard recurring clean
- First clean: 4-5 hours (deep clean first visit)

**Lead Bucket: HOT**
- Wants biweekly recurring — she's already decided she needs a cleaner
- Google search = actively looking, comparing companies
- Multiple pets = ongoing need, not a one-time whim

**Speed Response (ready to send):**

> Hi [Name], this is [Owner] with [Company]. Got your request for biweekly cleaning at Autumn Ave — love that area. With 2 dogs and a cat, I know pet hair is probably the main battle! We handle pet homes all the time. I have a couple of openings for biweekly right now — what day of the week works best for you?

**Upsell Signals:**
- 3 pets → pitch pet add-on ($25-$50/visit for extra vacuuming, fur removal, pet area focus)
- Biweekly request → offer first deep clean before starting recurring (the home needs a reset)
- Multiple pets → suggest recurring over biweekly or even weekly

**Recommended Next:**
- Send speed response NOW (< 5 minutes from lead)
- If she responds: run Deep Mode for pricing intel, then Quote Builder for 3-tier estimate
- Always recommend deep clean first visit before starting biweekly

---

**Time saved:** ~15 minutes of research compressed into 60 seconds. Response goes out while competitors are still checking their email.

---

## OUTPUT FORMAT

**Fast Mode delivers:**
1. **Quick Profile** — property estimates from address alone
2. **Lead Bucket** — Urgent / Hot / Warm / Cold with reasoning
3. **Speed Response** — copy-paste ready text message
4. **Upsell Signals** — what to pitch when you talk to them
5. **Recommended Next** — what to do after sending the response

**Deep Mode adds:**
6. **Property Details** — table from Redfin/Zillow
7. **Cleaning Time Estimate** — detailed breakdown with modifiers
8. **Market Pricing** — local rates for comparable homes
9. **Talking Points** — what to say on the booking call
10. **Handoff Summary** — data formatted for Quote Builder, Sales Coach, Job Stacker

---

## WITH A CRM

This skill works standalone. Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-lead-recon

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Did the speed response go out in under 60 seconds (Fast Mode)?
- [ ] Does the speed response end with a question?
- [ ] Is the speed response under 160 characters / 2-3 sentences for SMS?
- [ ] Is cleaning time presented as an estimate, not a guarantee?
- [ ] Is the lead classified into the right bucket with reasoning?
- [ ] Are upsell signals identified based on actual data?
- [ ] If Deep Mode: are all data points sourced?
- [ ] If Deep Mode: is there a Handoff Summary for the next skill in the chain?
- [ ] Is the response personalized to their specific situation (not generic)?
- [ ] Does the response push toward recurring if there's any signal for it?

---

## KNOWN LIMITATIONS

| Limitation | Workaround |
|-----------|------------|
| Home size is always an estimate from address alone | Only walkthrough or photos confirm. Note this in every output. |
| Firecrawl may not find the property on Redfin | Try Zillow. If neither works, use ZIP-level averages. |
| Can't see interior condition remotely | Ask customer to send photos, or note "first clean may take longer" |
| Pet hair severity varies wildly | Estimate conservatively. Adjust after first clean. |
| Cleaning time varies by cleaner speed and standards | These are averages. Experienced teams may be faster. |
| Fast Mode has no MCP calls | That's by design. Speed > depth for initial response. |
