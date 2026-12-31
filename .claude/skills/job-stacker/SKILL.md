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

A full worked example of this skill's output is in `examples.md` in this skill's folder. The OUTPUT FORMAT section in this file is enough for a normal run. Read `examples.md` only if you are unsure how detailed a section should be or how it should look. Never copy its facts.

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
