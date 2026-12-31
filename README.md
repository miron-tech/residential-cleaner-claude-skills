# 5 AI Skills That Run Your Residential Cleaning Sales Operation

Built by [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-readme), a local SEO agency for contractors and home service businesses.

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
```

---

## Setup

### Step 1: Install Claude Code

macOS, Linux, or WSL:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell:

```powershell
irm https://claude.ai/install.ps1 | iex
```

Claude Code needs a paid Claude plan (Pro, Max, Team, or Enterprise) or an Anthropic API key. The free Claude plan does not include it. Other install options are in the [official setup guide](https://code.claude.com/docs/en/setup).

### Step 2: Install the skills

Make a folder to work from and start Claude Code inside it.

```bash
mkdir -p ~/Documents/my-cleaning-business
cd ~/Documents/my-cleaning-business
claude
```

Inside Claude Code, run these two commands, one at a time:

```
/plugin marketplace add miron-tech/residential-cleaner-claude-skills
/plugin install cleaner@rankgrid-cleaner
```

Restart Claude Code (type `/exit`, then `claude` again). Type `/cleaner` and you'll see every skill: `/cleaner:quote-builder` and the rest. You can also just ask in plain English and Claude picks the right one.

To get new skills and fixes later, run `/plugin marketplace update rankgrid-cleaner`.

**Prefer to copy the files yourself?** Clone the repo and copy the `.claude` folder and `CLAUDE.md` into your working folder:

```bash
git clone https://github.com/miron-tech/residential-cleaner-claude-skills.git
cp -r residential-cleaner-claude-skills/.claude residential-cleaner-claude-skills/CLAUDE.md ~/Documents/my-cleaning-business/
```

Already have a `CLAUDE.md` there? Paste ours at the bottom of yours instead of overwriting it. Copied skills show up without the `cleaner:` prefix (`/quote-builder`).

### Step 3: Start using it

```bash
cd ~/Documents/my-cleaning-business
claude
```

Then tell Claude what you need. See [Usage Examples](#usage-examples) below. Use your own addresses and details; the ones in this guide only show the format.

### What you get with no API keys

Every skill works with just Claude Code. Local cleaning rates, competitor pricing, and neighborhood info come from built-in web search. Redfin and Zillow block the built-in reader, so home details (sqft, beds, baths) come from you or the customer, or from Firecrawl if you add it. Anything Claude couldn't confirm is marked **(unverified)**.

### Optional upgrades

Two API keys make the data faster and more complete: Perplexity (property research, market rates, competitor analysis) and Firecrawl (sqft, beds/baths, year built, and home value from Redfin and Zillow). The skills use them automatically once they're connected. Add them from your terminal (`--scope user` makes them available in every folder):

```bash
claude mcp add --scope user perplexity -e PERPLEXITY_API_KEY=your-key-here -- npx -y @perplexity-ai/mcp-server
claude mcp add --scope user firecrawl -e FIRECRAWL_API_KEY=your-key-here -- npx -y firecrawl-mcp
```

Get keys at [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api) (prepaid credits, about $5 to start) and [firecrawl.dev](https://www.firecrawl.dev/) (free tier). Restart Claude Code, then type `/mcp` to check they're connected. You need [Node.js](https://nodejs.org/) installed for `npx`.

Want this connected to a CRM with automated follow-up? That's what the RankGrid platform does: https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-readme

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

---

## What Makes These Different

| What You Do Now | What These Skills Do |
|----------------|---------------------|
| Google the address, guess the home size | Claude pulls property data from Redfin, estimates cleaning time, and writes a speed response in 60 seconds |
| Text a flat price and hope for the best | Claude builds 3-tier pricing with recurring discounts, time-value framing, and first-clean strategy |
| Send one quote and forget to follow up | Claude gives you a 7-touch follow-up plan with exact messages and timing for each customer type |
| Look at your pipeline and guess who to call | Claude scores every lead and builds a day-by-day action plan |
| Remember to ask for reviews sometimes | Claude generates review request + Nextdoor ask + referral ask, timed to the clean type |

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

## License

MIT. See [LICENSE](LICENSE). Use these however you want. If they help you book a client, that's all we need.

---

Built by Miron Briley at [RankGrid](https://rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-readme). RankGrid builds lead websites that rank and gets home service businesses found on Google and AI search. Want to see where your site stands? Get a [free SEO audit](https://audit.rankgrid.ai?utm_source=github&utm_medium=claude-skills&utm_content=cleaner-readme).
