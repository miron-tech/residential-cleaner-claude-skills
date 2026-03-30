# 6 AI Skills That Run Your Residential Cleaning Sales Operation

Built by [CyclSales](https://cyclsales.com) — AI-powered CRM for home service businesses.

These aren't templates. They're AI skills that plug into Claude Code and do real work — research leads in 60 seconds, build 3-tier quotes with recurring pricing, coach your follow-up, rank your pipeline, and automate review collection across Google and Nextdoor.

---

## What's Inside

### 1. Lead Recon
Give Claude an address. In 60 seconds, it estimates the home's size, bedrooms, bathrooms, and cleaning time — then writes a personalized speed response ready to send. 78% of customers hire the first service provider who responds professionally. This puts you first. Deep Mode pulls property details from Redfin, local market rates, and competitor pricing. Two modes: Fast (60-second, no API calls) and Deep (full research in 3-5 minutes).

### 2. Quote Builder
Stop sending flat-rate quotes that lose to Groupon cleaners. Quote Builder creates Standard / Deep / Premium tiers with recurring pricing at weekly, biweekly, and monthly frequencies. Includes first-clean pricing (always higher), add-on services menu, time-value calculator ("$15.66/day for a spotless home"), and lifetime client value math. Frames the purchase as getting your Saturday back, not an expense. Uses the Hormozi Value Equation to close.

### 3. Sales Coach
Most cleaning companies send one quote and wait. 80% of bookings require at least 3-5 follow-ups. Sales Coach reads your conversation, classifies the customer type (Quote Shopper, DIY Holdout, Trust-Concerned, Referred, etc.), and tells you exactly what to say next — the message, the timing, and why it works. Handles every cleaning-specific objection: "I can do it myself," "How do I know I can trust you," "It's too expensive." Includes recurring conversion scripts and referral generation scripts.

### 4. Job Stacker
Give Claude your open quotes — 5 or 50 — and it ranks them using the CLEAN score: Commitment, Likelihood, Earnings, and Arrival. Prioritizes recurring leads over one-time jobs (higher lifetime value). Tells you which 3 leads to focus on this week, flags stale quotes, and builds a day-by-day action plan. A recurring client is worth $4,000-$6,000/year — every lost follow-up is a $4K mistake.

### 5. Review Engine
After every clean, generates a personalized review request timed by clean type (first clean = 2-4 hours after, recurring = same evening, move-out = immediately). Includes a direct Google review link, 3-touch follow-up sequence, Nextdoor recommendation strategy (separate from Google), and referral ask paired with every review moment. Plus keyword-rich response templates that boost your Google ranking. Target: 200+ reviews at 4.8+ stars.

### 6. CRM Connect 🔒 CyclSales Clients Only
Ties everything together. Lead Recon saves contacts. Quote Builder pushes quotes to pipeline. Sales Coach triggers follow-ups. Job Stacker reads pipeline live. Review Engine fires on clean completion.

**This skill is available exclusively to CyclSales clients.** [Learn more at cyclsales.com](https://cyclsales.com)

---

## The Skill Chain

```
Lead comes in
    ↓
Lead Recon → Speed response out in 60 seconds
    ↓
Quote Builder → Standard/Deep/Premium with recurring pricing
    ↓
Sales Coach → Follow-up on unsold quotes (7-touch cadence)
    ↓
Job Stacker → Weekly pipeline priority (who to follow up first)
    ↓
Review Engine → 5-star review + Nextdoor post + referral ask
    ↓
CRM Connect → Everything flows into your CRM automatically (CyclSales clients only)
```

---

## Setup

### Step 1: Clone the repo
```bash
git clone https://github.com/miron-tech/residential-cleaner-claude-skills.git
```

### Step 2: Copy skills into your project
```bash
cp -r residential-cleaner-claude-skills/.claudeskills your-project/.claudeskills
cp residential-cleaner-claude-skills/CLAUDE.md your-project/CLAUDE.md
```

### Step 3: Connect your data sources (recommended)

These skills work best when Claude can look up property data and market information on its own. Without these connections, the skills still work — Claude will just ask you to provide the data manually.

Add these to your Claude Code settings file (`.mcp.json` in your project folder or `~/.claude/mcp.json` for global access).

**Perplexity** — powers property research, market rate lookups, and competitor analysis:
```json
{
  "mcpServers": {
    "perplexity": {
      "command": "npx",
      "args": ["-y", "@perplexity-ai/mcp-server"],
      "env": {
        "PERPLEXITY_API_KEY": "your-key-here"
      }
    }
  }
}
```
Get your API key at [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api)

**Firecrawl** — pulls property details from Redfin and Zillow (sqft, beds/baths, year built, home value):
```json
{
  "mcpServers": {
    "firecrawl": {
      "command": "npx",
      "args": ["-y", "firecrawl-mcp"],
      "env": {
        "FIRECRAWL_API_KEY": "your-key-here"
      }
    }
  }
}
```
Get your API key at [firecrawl.dev](https://www.firecrawl.dev/)

**CRM Connection** — connects Claude directly to your CyclSales CRM:
```json
{
  "mcpServers": {
    "gohighlevel": {
      "type": "url",
      "url": "https://services.leadconnectorhq.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_PRIVATE_INTEGRATION_TOKEN",
        "Version": "2021-07-28"
      }
    }
  }
}
```
To get your token: CyclSales → Settings → Integrations → Private Integrations → Create New → Select scopes (contacts, conversations, opportunities, calendars) → Copy the token.

### Step 4: Start using
Open Claude Code in your project folder. The skills are ready — just tell Claude what you need.

---

## Usage Examples

**Lead recon (60-second speed response):**
> "Run lead recon on 2814 Autumn Ave, Memphis TN 38112. She wants biweekly cleaning, found us on Google. Has 2 dogs and a cat."

**Build a cleaning quote:**
> "Build a quote for 2814 Autumn Ave — 1,650 sqft, 3 bed / 2 bath, 3 pets. She wants biweekly. Getting other quotes."

**Sales coaching on unsold quote:**
> "I sent Jessica the $215 biweekly Deep quote 4 days ago. She said 'let me talk to my husband' and hasn't responded. She's getting 2 other quotes. What do I say?"

**Pipeline prioritization:**
> "Here are my 5 open quotes: [paste list]. I have 15 hours this week for sales. Which ones should I focus on?"

**Review request:**
> "Just finished the first deep clean for Jessica at 2814 Autumn Ave. She texted 'OMG my house has never looked this good.' Generate a review request."

**CRM integration:**
> "Save this lead to my CRM." / "Push this quote to pipeline." / "Show my pipeline." / "Stack my jobs." / "Send that review request."

---

## What Makes These Different

| What You Do Now | What These Skills Do |
|----------------|---------------------|
| Google the address, guess the home size | Claude pulls property data from Redfin, estimates cleaning time, and writes a speed response in 60 seconds |
| Text a flat price and hope for the best | Claude builds 3-tier pricing with recurring discounts, time-value framing, and first-clean strategy |
| Send one quote and forget to follow up | Claude gives you a 7-touch follow-up plan with exact messages and timing for each customer type |
| Look at your pipeline and guess who to call | Claude scores every lead and builds a day-by-day action plan |
| Remember to ask for reviews sometimes | Claude generates review request + Nextdoor ask + referral ask, timed to the clean type |
| Copy-paste into your CRM | Claude reads from and writes to your CRM directly |

---

## The Numbers That Matter

| Metric | Average Cleaner | With These Skills |
|--------|----------------|-------------------|
| Response time | 5+ hours | 60 seconds |
| Quote booking rate | 20-25% | 35-45% |
| Follow-up touches | 1 (then give up) | 7 (structured cadence) |
| Recurring conversion | "Maybe next time" | Deep clean → biweekly pipeline |
| Review velocity | 2-3/month | 8-15/month |
| Annual client value tracked | Never | $4,000-$6,000/year per recurring client |

---

## Who This Is For

- Residential cleaning companies that want to book more of the quotes they already send
- Owners spending 2+ hours a day on follow-up, quotes, and admin
- Cleaning companies that know they need to follow up but don't have a system
- Anyone who wants 200+ Google reviews but can't remember to ask after every clean
- Companies that want every one-time customer converted into a recurring client

## Who This Is NOT For

- Companies already booking at 45%+ with 300+ reviews — you're already doing this
- Anyone expecting AI to show up and clean a house — Claude handles research, quotes, and messaging. You do the work.
- People who don't have Claude Code yet — [get it here](https://claude.com/code)

---

## Want This Running on Autopilot?

These skills are powerful inside Claude Code. But if you want lead research triggering automatically when a call comes in, follow-up sequences running while you sleep, review requests firing when you mark a clean complete, and your pipeline updating itself — that's what [CyclSales](https://cyclsales.com) does.

- AI follow-up that runs 24/7 — SMS, email, and voice
- Pipeline with scoring and automatic stage advancement
- Voice AI that answers inbound calls and qualifies leads
- Review requests that fire on every completed clean
- All 6 skills pre-configured and connected to your CRM
- Done-for-you setup

**[Book a demo](https://cyclsales.com)** and see what it looks like when these skills run without you touching anything.

---

## License

MIT — use these however you want. If they help you book a client, that's all we need.

---

Built by [Miron Briley](https://cyclsales.com) at CyclSales.
