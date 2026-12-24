# Financial Advisor Plugin for Claude

Build plan summaries, draft portfolio reviews, prepare client meeting documentation, run tax-loss harvesting and ESG screens, track regulatory change, and coordinate multi-jurisdiction tax strategy.

Built by [The AI Career Lab](https://theaicareerlab.com/professions/financial-advisor) — AI tools, guides, and weekly digests designed specifically for financial advisors.

## Commands

| Command | Description |
|---------|-------------|
| `/plan-summary` | Generate plain-language financial plan summaries that clients can understand and reference |
| `/review-letter` | Draft quarterly portfolio review letters personalized to client goals and risk tolerance |
| `/meeting-notes` | Transform raw meeting notes into professional documentation with follow-up email |
| `/recommendation-memo` | Create structured recommendation memos for financial planning decisions with compliance-friendly language |
| `/tax-loss-harvest` | Identify tax-loss harvesting opportunities, estimate tax savings, and flag wash-sale risks across all account types |
| `/screen-esg-portfolio` | Screen holdings against ESG criteria using SASB materiality and produce a detractors / improvers exposure report |
| `/compliance-tracker` | Surface relevant SEC, FINRA, and IRS rule updates and translate impact on portfolios and disclosures |
| `/multi-jurisdiction-tax` | Coordinate tax strategy across state and country lines for clients with multi-jurisdiction exposure |

## Skills

This plugin includes skills that activate automatically when you're working on financial advisory tasks:

- **Financial Planning** — Retirement, education, estate, tax, and insurance planning knowledge including Social Security optimization, Roth conversion strategies, and Monte Carlo simulation interpretation
- **Advisory Communication** — Client communication with fiduciary tone, compliance-friendly language, plain-language financial education, and constructive volatility framing
- **Regulatory Change Monitor** — Current SEC, FINRA, IRS landscape with effective dates; auto-flags advice impacted by Marketing Rule, SECURE 2.0, Names Rule, NIIT, IRMAA, and recent litigation

## Usage examples

```
/plan-summary
Client: "Michael and Sarah Chen," ages 45 and 43. Combined income $280K.
Goals: retire at 62, fund college for 2 kids (ages 10, 13). Current savings:
$650K in 401ks, $120K in Roth IRAs, $85K in 529s, $200K taxable. Saving
15% of income. Mortgage: $380K remaining. No other debt. Term life on
both. No estate documents. Recommend: increase to 20% savings, add
umbrella insurance, create wills and revocable trust.
```

```
/tax-loss-harvest
Year-end TLH analysis for "Patricia Long," 24% federal bracket, NY resident.
Taxable account: $1.4M. Holdings with unrealized losses: large-cap growth
ETF (-$42K, lots from 2021), international developed ETF (-$28K), small-cap
value fund (-$11K). Spouse has Roth IRA holding the same large-cap growth
ETF — has been DCA'ing monthly. Prior-year carryforward: $18K LTCL.
Estimate savings, flag wash-sale risks (especially the cross-account Roth),
suggest replacement strategies for 31-day window.
```

```
/screen-esg-portfolio
ESG screen for "Marcus Webb," 38, has stated priorities: decarbonization
(Paris-aligned), no civilian firearms, board diversity. Portfolio: 60% US
equity (S&P 500 fund), 25% intl equity (developed markets fund), 15% bonds
(US aggregate). Apply SASB materiality, produce detractors/improvers list,
recommend strategy adjustments, and draft IPS language.
```

```
/multi-jurisdiction-tax
Client "Aisha Rahman," CA resident relocating to TX in Q3. Owns: $4M taxable
brokerage, $2M traditional IRA, $800K NSO and RSU equity from current CA-based
employer (vesting through 2027), CA primary residence ($1.6M, mortgage $400K),
small Toronto rental property. Considering Roth conversion of $200K. Map
residency change strategy, allocation for equity comp during partial-year,
Roth conversion timing relative to CA exit, and Toronto rental compliance.
```

```
/compliance-tracker
RIA, $400M AUM, retail + HNW. Mostly diversified ETFs, two private credit
sleeves for HNW clients, growing use of AI tools in marketing emails. State
of registration: CA + filed in 7 others. Question: what's hit our practice
in the last 12 months and what's coming? Especially Marketing Rule,
private-fund rules post-vacatur, and SECURE 2.0 catch-up Roth.
```

```
/recommendation-memo
Recommending Roth conversion strategy for "David Wright," age 55, recently
early-retired. Current income: $0 (living off savings). Has $800K in
traditional IRA, $200K in Roth, $300K taxable. Tax bracket: 12% this year.
Recommend converting $80K/year for 5 years before Social Security starts.
This fills the 22% bracket. Trade-off: pay tax now at low rate vs higher
rate later with RMDs. Risk: tax rates could decrease, market drop after
conversion.
```

## Disclaimer

This output is a professional draft — verify all financial data and ensure compliance with your firm's regulatory requirements before client delivery. Tax and regulatory landscapes shift frequently — coordinate with your firm's Chief Compliance Officer, the client's tax professional, and qualified counsel for any actionable position.

## Install

In Claude Cowork or Claude Code (plugins work on every Claude plan; Cowork and Claude Code need a paid one):

```
/plugin marketplace add alexclowe/awesome-claude-cowork-plugins
/plugin install financial-advisor@awesome-claude-cowork-plugins
```

## More resources

- **Profession hub** — Free tools, guides, and the AI Career Lab pillar guide for financial advisors: https://theaicareerlab.com/professions/financial-advisor
- **Claude Cowork playbook** — How to set up Claude as your daily co-worker: https://theaicareerlab.com/resources/claude-cowork-financial-advisor
- **Financial Advisor AI Operating System** — A command center plus five connected jobs for Reg BI rationale memos, Form ADV-consistent disclosures, and client emails in your voice — drafted into your Gmail, Calendar, and Drive for your approval, with living trackers. Stacks on Anthropic's free Claude for Financial Services plugin. Ambient compliance-boundary + client-NPI guards built in. Every prompt included — 39 skills in all. The done-for-you version of this workflow, $19 one-time: https://clowealex.gumroad.com/l/financial-advisor-ai-prompts?ref=plugin-financial-advisor
- **AI Readiness Audit** — 2-minute score for your practice: https://theaicareerlab.com/audit?profession=financial-advisor
- **Weekly AI Digest** — Curated AI updates for financial advisors: https://theaicareerlab.com/newsletter

> **Want a quick win without installing this plugin?** [The free web tools](https://theaicareerlab.com/professions/financial-advisor) on AI Career Lab give you five runs a day on a free account — no credit card required.
