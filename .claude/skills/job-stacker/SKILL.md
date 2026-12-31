---
name: job-stacker
description: "Weekly pipeline review — rank all open quotes and active leads by close probability and client value so the cleaning company knows exactly who to follow up with today and in what order. Scores leads with the CLEAN system across 4 dimensions, flags stale quotes, identifies recurring conversion opportunities, and builds a day-by-day action plan. Uses Perplexity for seasonal demand context."
---

# Job Stacker / Pipeline Prioritizer Skill

> **Purpose:** Stop treating 15 open quotes equally. Stack-rank your pipeline so you spend this week on the 3 leads most likely to book — and most likely to become recurring clients.

---

## TOOLS (all optional)
- **Perplexity MCP** — seasonal demand context, local market conditions (recommended)

**None of these are required.** This skill runs on Claude Code's built-in web search (WebSearch) and page reader (WebFetch). The tools above are upgrades: use each one when it's connected. When one isn't, use the fallback below and keep going. Never stop to ask the user to install something.

| Upgrade | Fallback when it's not connected |
|---------|----------------------------------|
| Perplexity | WebSearch. Run 2-3 focused searches in place of one Perplexity question, and read the top results with WebFetch when the snippet isn't enough. |
| Firecrawl (scrape/search) | WebFetch on the page URL. To find a URL, WebSearch with `site:` plus the name or address. |

Big sites (Redfin, Zillow, Yelp, Google Maps) often block WebFetch. When a page is blocked, try another source, use the facts shown in search result snippets, and mark those fields **(unverified)**. If you still can't get a fact, ask the user for it in one line and continue with the rest.

When any fallback was used, end the output with one line naming the data that Perplexity or Firecrawl would have made deeper, and point to the README's "Optional upgrades" section.

---

## WHAT THIS SKILL DOES

- Takes your entire pipeline (3, 10, or 50 leads/quotes) and ranks them by close probability
- Scores each lead across 4 dimensions using the **CLEAN Score** (0-20)
- Classifies into 4 priority buckets: **Urgent / Hot / Warm / Cold**
- Identifies your **TOP 3 leads to close this week**
- Flags stale quotes, seasonal opportunities, and pipeline problems
- Recommends the **ONE next action per lead** that moves it forward
- Calculates **annual revenue at risk** from stale quotes (every lost recurring client = $4K-$6K/year)
- Builds a **day-by-day action plan starting from TODAY**
- Prioritizes recurring clients over one-time jobs (higher lifetime value)

## WHAT THIS SKILL DOES NOT DO

- Does not manage your pipeline for you (you update the data)
- Does not pull data from your CRM automatically (you paste or describe your pipeline)
- Does not guarantee which leads will book — it's a prioritization framework

---

## SKILL CHAIN INTEGRATION

Job Stacker is Skill #4 in the chain. If previous skills ran on a lead, USE THAT DATA.

| If This Skill Was Run | Data Available | How to Use It |
|-----------------------|---------------|---------------|
| Lead Recon | Property data, home size, lead classification | Pre-populates lead details, uses bucket for scoring |
| Quote Builder | 3-tier quote, pricing, frequency | Use for revenue scoring. Know which tier was quoted. |
| Sales Coach | Customer type, follow-up history, objection status | Use for readiness scoring. Know where conversation stands. |

---

## INPUTS NEEDED

| Input | Required | Example |
|-------|----------|---------|
| Open quotes / leads | Yes | See format below |
| Your goal this month | Helpful | "Book 8 new recurring clients" or "Close $10K in first cleans" |
| Hours available this week | Helpful | "I can do 20 hours of sales/follow-up this week" |
| Previous skill data | Helpful | "I already ran Quote Builder on Lead #1" |

**Lead format (per lead):**
```
Customer: Jessica T.
Address: 2814 Autumn Ave, Memphis TN 38112
Service type: Biweekly recurring / One-time deep clean / Move-out
Quote: $215/visit Deep tier (biweekly)
Lead source: Google / Thumbtack / Nextdoor / Referral / Repeat
Last contact: 4 days ago — "let me talk to my husband"
Days in pipeline: 4
Notes: 3 pets. Getting other quotes. Quote shopper.
```

---

## FRAMEWORK: The CLEAN Score

Each lead gets a score from 0-20 across 4 dimensions (0-5 each).

### COMMITMENT (Service Type Value) — 0 to 5

| Service Type | Score |
|-------------|-------|
| Weekly recurring | 5 |
| Biweekly recurring | 4 |
| Monthly recurring | 3 |
| One-time deep clean (with recurring potential) | 3 |
| Move-in/move-out (with recurring potential) | 3 |
| One-time only, no recurring signal | 2 |
| "Just getting prices" / info request | 1 |

### LIKELIHOOD (Customer Readiness) — 0 to 5

| Customer Signal | Score |
|----------------|-------|
| Verbal yes / "let's book it" / picking a date | 5 |
| Asking about scheduling, availability, or payment | 4 |
| Engaged, responding, asking detailed questions | 3 |
| Comparing quotes, slow responses, "thinking about it" | 2 |
| No engagement, "not now," ghosting | 1 |
| New lead, haven't spoken yet | 2 (neutral) |

### EARNINGS (Revenue Impact) — 0 to 5

| Annual Revenue Potential | Score |
|------------------------|-------|
| $6,000+/year (weekly premium, large home) | 5 |
| $4,000-$5,999/year (biweekly, mid-range) | 4 |
| $2,000-$3,999/year (monthly or smaller home) | 3 |
| $200-$1,999/year (one-time cleans) | 2 |
| Under $200 (single small job) | 1 |

### ARRIVAL (Speed to Close) — 0 to 5

| Timeline | Score |
|----------|-------|
| Can book today / this week | 5 |
| Can book within 7 days | 4 |
| Can book within 14 days | 3 |
| 2-4 weeks | 2 |
| 30+ days or no clear timeline | 1 |

### CLEAN Score Calculation

```
CLEAN Score = COMMITMENT + LIKELIHOOD + EARNINGS + ARRIVAL
Maximum: 20 points
```

### Score → Priority Bucket

| CLEAN Score | Bucket | Action |
|------------|--------|--------|
| 16-20 | **URGENT** | Drop everything. Book this today/tomorrow. |
| 11-15 | **HOT** | Daily attention. Active follow-up. |
| 6-10 | **WARM** | Scheduled follow-up. Weekly touchpoints. |
| 0-5 | **COLD** | Monthly drip or remove. Don't spend time here. |

---

## PIPELINE HEALTH FLAGS

After scoring all leads, flag these conditions:

```
🔥 URGENT:          Move-out lead with deadline, no response from you in 4+ hours
⚠️ EXPIRING:         Quote sent 10+ days ago with no follow-up
⚠️ STALE:            No contact in 7+ days on active lead
⚠️ SEASONAL:         Spring cleaning season and you're not pushing deep cleans
⚠️ QUOTE SHOPPER:    Customer mentioned getting other quotes
⚠️ NO FOLLOW-UP:     Quote sent with zero follow-up touches
⚠️ RECURRING OPP:    One-time customer not pitched on recurring
⚠️ REFERRAL OPP:     Happy recurring client not asked for referrals in 90+ days
⚠️ PIPELINE EMPTY:   Fewer than 5 active leads
⚠️ DEAD WEIGHT:      Multiple leads scoring 0-5 clogging the pipeline
⚠️ NO REVIEWS:       Completed cleans in last 30 days with no review request sent
💰 REVENUE AT RISK:   Total annual value of recurring quotes going stale
```

---

## DECISION LOGIC

```
IF all leads score under 6 →
  Pipeline is cold. Say it directly: "None of these are likely to book this week.
  Spend 80% of your time on lead generation — Nextdoor posts, Google profile,
  referral asks. You need more at-bats."

IF 1-2 leads score 16+ →
  These are the ONLY priority. Everything else can wait.

IF 3+ leads score 11+ →
  Owner needs to focus. Recommend top 3 only.

IF a lead has been in pipeline 14+ days with no progress →
  Flag for final re-engagement or removal.

IF move-out lead has no response in 4+ hours →
  FLAG. This lead is probably lost to a competitor.

IF quote sent with no follow-up →
  This is the #1 problem. Surface it prominently.

IF one-time clean completed but no recurring pitch →
  Lost recurring revenue. Flag it. $4K+/year left on the table.

IF recurring client completed 3+ cleans and no referral ask →
  Missing free marketing. Flag it.

IF pipeline has fewer than 5 active leads →
  "You need more leads. At 35% booking rate, 5 quotes = 1-2 bookings.
  Below 5, you're gambling."

ALWAYS prioritize recurring leads over one-time leads of equal score.
A recurring client at CLEAN score 12 beats a one-time deep clean at CLEAN score 13.

DEFAULT → Rank by CLEAN score, present top 3, recommend one action per lead.
```

---

## CONSTRAINTS

- [ ] Never rank more than 3 leads as "top priority" — the whole point is focus
- [ ] Always include the ONE next action per lead
- [ ] Flag leads that should be dropped or moved to drip
- [ ] If a lead is urgent (move-out deadline), it's always #1 regardless of score
- [ ] Present the full ranked list but make the top 3 visually obvious
- [ ] Build the weekly schedule starting from TODAY
- [ ] Include total pipeline value and revenue at risk
- [ ] Recurring leads always get priority weight over one-time leads
- [ ] If pipeline has <5 leads, lead gen warning must be prominent

---

## COMPLETE EXAMPLE

### Example Input:
> Goal: Book 6 new recurring clients this month. 15 hrs/week for sales/follow-up.
>
> 1. Jessica T — 2814 Autumn Ave, Memphis 38112. Biweekly Deep $215. Google lead. 3 pets. Getting other quotes. Sent quote 4 days ago. "Let me talk to my husband."
>
> 2. Mark & Lisa P — 5920 Walnut Grove, Memphis 38120. Move-out clean. Moving Saturday. Called today. Haven't responded yet. Probably $350-$450.
>
> 3. Angela R — 1503 Peabody Ave, Memphis 38104. Referred by existing client. Wants weekly cleaning. Large home, 3,200 sqft. Quoted $280/visit Premium weekly. She said "this looks great, let me check my calendar."
>
> 4. David K — 892 Cherry Rd, Memphis 38117. One-time deep clean from Thumbtack. Quoted $250. No response for 8 days.
>
> 5. Sarah W — 3401 Park Ave, Memphis 38111. Asked about monthly cleaning on Nextdoor. Small home, 1,100 sqft. Quoted $165/visit Standard monthly. Responded "that's more than I expected."

### Example Output:

---

## JOB STACK: Week of March 12, 2026 (Starting Wednesday)
**Goal:** 6 new recurring clients this month | **Available:** 15 hrs/week

---

### RANKED PIPELINE

| Rank | Customer | CLEAN | C | L | E | A | Service | Bucket |
|------|----------|-------|---|---|---|---|---------|--------|
| **1** | **Mark & Lisa P (Walnut Grove)** | **17** | 3 | 4 | 2 | 5 | Move-out $400 + recurring opp | **URGENT** |
| **2** | **Angela R (Peabody Ave)** | **17** | 5 | 4 | 5 | 3 | Weekly Premium $280 | **URGENT** |
| **3** | **Jessica T (Autumn Ave)** | **13** | 4 | 2 | 4 | 3 | Biweekly Deep $215 | **HOT** |
| 4 | Sarah W (Park Ave) | 8 | 3 | 2 | 2 | 1 | Monthly Standard $165 | WARM |
| 5 | David K (Cherry Rd) | 5 | 2 | 1 | 2 | 0 | One-time Deep $250 | COLD |

---

### YOUR TOP 3 THIS WEEK

---

**#1 — Mark & Lisa P, 5920 Walnut Grove (CLEAN: 17/20) — URGENT**
**Moving Saturday. Called today. You haven't responded yet.**

⚠️ **RESPOND RIGHT NOW.** They're moving in 3 days and need a move-out clean before walkthrough. They're calling every cleaning company in Memphis. First one to confirm availability wins.

**ONE ACTION:** Call back in the next 15 minutes. "Hi Mark, this is [Name] with [Company]. Got your message about the move-out clean. I can get a team there [Thursday/Friday] so you're ready for the walkthrough Saturday. What time works?"

**Revenue:** $350-$450 (move-out) + recurring potential at new address
**Close probability:** 80%+ if you respond within the hour

---

**#2 — Angela R, 1503 Peabody Ave (CLEAN: 17/20) — URGENT**
**Referred by existing client. Weekly Premium $280. "Let me check my calendar." 2 days ago.**

This is your highest-value lead. Weekly Premium at $280 = **$14,560/year.** Referral customers close at the highest rate. "Let me check my calendar" means she's picking a day, not deciding whether to book.

**ONE ACTION:** Text today: "Hey Angela — any luck finding a day that works? I have Tuesday and Thursday openings for weekly. Would either of those work for you? [Referrer name] is on Tuesdays — she loves it."

**Revenue:** $14,560/year | **Close probability:** 70-80% | **Time-to-close:** 1-5 more days

---

**#3 — Jessica T, 2814 Autumn Ave (CLEAN: 13/20) — HOT**
**Quote shopper, $215 biweekly Deep, 3 pets, 4 days since quote, comparing quotes.**

She's in the decision window. Day 4 is still alive for a recurring browser. Next message needs to add value — differentiate on pet expertise.

**ONE ACTION:** Text today: "Hey Jessica — with 3 pets, one thing worth asking every company: do they bring HEPA vacuums? We do, and we hit baseboards and under furniture every visit — that's where pet hair hides. Happy to answer any questions you and your husband have."

**Revenue:** $5,590/year | **Close probability:** 40-50% | **Time-to-close:** 5-10 more days

---

### OTHER LEADS

**Sarah W — Park Ave (CLEAN: 8) — WARM**
Monthly Standard at $165. She said "more than I expected." This is a price objection on the lowest tier.

**Action:** Text: "Hey Sarah — I hear you. Monthly at $165 works out to $5.50/day. That's for a full clean of your whole 1,100 sqft, supplies included. For a home your size, it takes about 2 hours — if your Saturday is worth more than $80/hour to you, it's a good trade. But no pressure — happy to answer any questions."

**David K — Cherry Rd (CLEAN: 5) — COLD**
⚠️ **STALE — 8 days, no response to one-time deep clean quote.**

**Action:** One final text: "Hey David — just checking in on the deep clean. Still interested? I have a couple of openings this week if you want to grab one." If no response in 5 days, remove from active pipeline.

---

### PIPELINE HEALTH

| Metric | Status |
|--------|--------|
| Active leads (CLEAN 11+) | 3 — solid |
| Pipeline value (annual) | $20,150 (recurring) + $400 (one-time) = **$20,550 potential** |
| Revenue at risk | $5,590/year (Jessica — going stale) + $250 (David — nearly dead) |
| 🔥 **URGENT** | Mark & Lisa — move-out Saturday, NO RESPONSE YET |
| ⚠️ STALE | David K — 8 days no contact |
| ⚠️ QUOTE SHOPPER | Jessica T — comparing 3 quotes |
| ⚠️ PRICE OBJECTION | Sarah W — "more than I expected" |
| ⚠️ NO FOLLOW-UP | David K — quote sent, zero follow-up |
| ⚠️ RECURRING OPP | Mark & Lisa — pitch recurring at new address after move-out |
| Monthly goal progress | 0 booked / 6 target — need Angela + Jessica + 4 more |
| Pipeline depth | 5 active leads — minimum acceptable. Add 5+ more leads this week. |

---

### THIS WEEK'S SCHEDULE (Starting Wednesday March 12)

| Day | Lead | Action | Est. Time |
|-----|------|--------|-----------|
| **Wed AM** | #1 Mark & Lisa P | CALL NOW. Confirm move-out clean date. | 10 min |
| **Wed AM** | #2 Angela R | Text re: scheduling weekly | 5 min |
| **Wed PM** | #3 Jessica T | Text pet-expertise differentiator | 5 min |
| **Wed PM** | Sarah W | Text per-day reframe | 5 min |
| **Wed PM** | David K | Final re-engagement text | 5 min |
| **Thu** | #1 Mark & Lisa P | Move-out clean (if booked for Thu) | 4-5 hrs on-site |
| **Thu** | #2 Angela R | Follow up if no response to Wed text | 5 min |
| **Fri** | #1 Mark & Lisa P | Move-out clean (if booked for Fri). After: pitch recurring at new address. | 4-5 hrs |
| **Fri** | #3 Jessica T | If no response: call her (Touch 4) | 10 min |
| **Fri PM** | Pipeline | Review all leads. Update status. Plan next week. | 20 min |
| | | **Total: ~1.5 hrs follow-up + 4-5 hrs on-site** | |
| | | **Remaining: 9-10 hrs for lead generation and existing client service** | |

---

## OUTPUT FORMAT

Deliver pipeline analysis as:
1. **Ranked pipeline table** — all leads with CLEAN scores + bucket
2. **Top 3 deep dive** — revenue, close probability, and ONE action per lead
3. **Other leads** — brief status + action
4. **Pipeline health** — all flags + metrics + revenue at risk
5. **Weekly schedule** — day-by-day action plan starting from TODAY

---

## WITH A CRM

This skill works standalone. Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-job-stacker

---

## QUALITY CHECKLIST

Before delivering, verify:
- [ ] Are CLEAN scores calculated correctly across all 4 dimensions?
- [ ] Are the top 3 clearly identified with specific next actions?
- [ ] Is each action specific enough to execute? (Not "follow up" — WHO, WHAT, HOW)
- [ ] Are stale/expiring/urgent flags prominently displayed?
- [ ] Is there a revenue at risk calculation (annual, not per-visit)?
- [ ] If pipeline has <5 leads, is the lead gen warning prominent?
- [ ] Does the weekly schedule start from TODAY?
- [ ] Are recurring conversion opportunities flagged?
- [ ] Are dead leads honestly identified?
- [ ] Does the ranking prioritize recurring over one-time?
- [ ] Would a cleaning company owner open this and immediately know what to do today?

---

## KNOWN LIMITATIONS

| Limitation | Workaround |
|-----------|------------|
| Can't auto-pull pipeline from CRM | User provides leads manually |
| Seasonal context requires Perplexity | Without it, use general knowledge (spring = deep clean season, holidays = spike) |
| Close probability is estimated | Based on customer type patterns, not individual prediction |
| Schedule assumes weekday follow-up | Adjust if owner says otherwise (many cleaning companies book/follow-up on weekends) |
| Can't track if follow-ups were actually sent | Owner confirms. |
