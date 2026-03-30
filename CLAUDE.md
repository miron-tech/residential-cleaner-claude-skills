# Residential Cleaner Claude Skills — by CyclSales

## What This Is
6 AI skills that turn Claude Code into your residential cleaning sales assistant — researching leads in seconds, building 3-tier quotes, coaching your follow-up, ranking your pipeline, automating review collection, and connecting everything to your CRM.

## Data Sources

| Connection | What It Does | Required? |
|------------|-------------|-----------|
| **Perplexity** | Looks up property data, local cleaning market rates, and competitor pricing | Recommended |
| **Firecrawl** | Pulls property details from Redfin and Zillow (sqft, beds/baths, year built, home value) | Recommended |
| **CRM (CyclSales)** | Reads and writes to your CRM — contacts, pipeline, conversations, review requests | For CRM Connect |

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
| **CRM Connect** | You want Claude to save leads, push quotes, send follow-ups, or pull your pipeline from CRM |

## How Claude Picks the Right Skill

```
Lead comes in (new customer, address, phone call) → Lead Recon
Need to build a quote (recurring, deep clean, move-out) → Quote Builder
Quote went unsold or customer stopped responding → Sales Coach
Multiple leads/quotes and need to prioritize → Job Stacker
Clean is done, need a review request → Review Engine
"Save to CRM," "push this quote," "show my pipeline," "stack my jobs" → CRM Connect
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
                    ↓
             CRM Connect (saves everything to your CRM automatically)
```

| What You're Doing | What to Tell Claude |
|-------------------|-------------------|
| New lead comes in | "Run lead recon on [address]" → then "Save this lead to my CRM" |
| Need a quote | "Build a quote for this lead" → "Push this quote to my pipeline" |
| Quote went cold | "Coach me on this unsold quote" → "Send that follow-up" |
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

## Built by CyclSales
Built by [CyclSales](https://cyclsales.com) — an AI-powered CRM for home service businesses. If you want these skills running on autopilot with AI follow-up, pipeline management, and review automation built in — [see what we built](https://cyclsales.com).
