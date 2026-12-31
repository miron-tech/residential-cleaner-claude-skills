# Residential Cleaner Claude Skills by RankGrid

## What This Is
5 AI skills that turn Claude Code into your residential cleaning sales assistant: researching leads in seconds, building 3-tier quotes, coaching your follow-up, ranking your pipeline, and automating review collection.

## Data Sources

| Connection | What It Does | Required? |
|------------|-------------|-----------|
| **Perplexity** | Looks up property data, local cleaning market rates, and competitor pricing | Recommended |
| **Firecrawl** | Pulls property details from Redfin and Zillow (sqft, beds/baths, year built, home value) | Recommended |

## How To Use
1. Clone this repo into your project directory (see README for setup)
2. Connect Perplexity and Firecrawl for live data (see README)
3. Tell Claude what you need — it picks the right skill automatically
4. Or be specific: "Run lead recon on 2814 Autumn Ave, Memphis TN 38112"

## Available Skills

| Skill | Use When |
|-------|----------|
| **Lead Recon** | A lead comes in and you need to respond fast — property data, cleaning time estimate, speed response |
| **Quote Builder** | You need a 3-tier quote with recurring pricing, add-ons, and time-value framing |
| **Sales Coach** | A quote went unsold and you need to know what to say next |
| **Job Stacker** | You have multiple open quotes and need to know which ones to focus on this week |
| **Review Engine** | A clean is done and you need a 5-star review + Nextdoor recommendation |

## How Claude Picks the Right Skill

```
Lead comes in (new customer, address, phone call) → Lead Recon
Need to build a quote (recurring, deep clean, move-out) → Quote Builder
Quote went unsold or customer stopped responding → Sales Coach
Multiple leads/quotes and need to prioritize → Job Stacker
Clean is done, need a review request → Review Engine
"Show my pipeline," "stack my jobs" → Job Stacker
```

## How the Skills Work Together

Each skill passes information to the next one, so you don't repeat yourself:

```
Lead comes in → Lead Recon (research + speed response)
                    ↓
             Quote Builder (Standard/Deep/Premium with recurring pricing)
                    ↓
              Sales Coach (follow-up on unsold quotes)
                    ↓
              Job Stacker (weekly pipeline priority)
                    ↓
             Review Engine (post-clean review request + Nextdoor + referral)
```

| What You're Doing | What to Tell Claude |
|-------------------|-------------------|
| New lead comes in | "Run lead recon on [address]" |
| Need a quote | "Build a quote for this lead" |
| Quote went cold | "Coach me on this unsold quote" |
| Weekly planning | "Stack my jobs for this week" |
| Clean finished | "Generate a review request for [customer]" |

## Time Savings

| Task | Before | After | Time Back |
|------|--------|-------|-----------|
| Research a lead | 10-15 min | 60 seconds | ~12 min |
| Build a 3-tier quote | 20-30 min | 3 min | ~25 min |
| Figure out what to say on a cold quote | 10-15 min | 2 min | ~12 min |
| Weekly pipeline review | 1-2 hours | 10 min | ~80 min |
| Review request + Nextdoor + referral ask | 5-10 min per job | 1 min | ~7 min/job |

At 5 leads/day and 3 completed cleans/day: **2+ hours back every day.**

## Rules
- Always push toward recurring over one-time — recurring is the business
- Never underprice — the #1 mistake in residential cleaning
- First clean is ALWAYS priced higher than recurring
- Speed response must go out in under 60 seconds
- Review requests go to EVERY happy customer, not just the ecstatic ones
- Nextdoor strategy is separate from Google reviews — both matter

## Built by RankGrid
Built by [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-claude-md), a local SEO agency for contractors and home service businesses. Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-claude-md
