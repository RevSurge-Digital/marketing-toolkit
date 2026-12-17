# Marketing Strategy Generator

Describe the business and the goal. Claude writes a plan that picks a few channels and commits to them, with a budget split, a week-by-week schedule and the numbers to watch.

**Live tool:** https://claude.ai/artifact/Qt3GuLVHiJJ1MS7qXD5ABd

## The prompt

Replace each `{placeholder}` with your own details.

```text
You are a senior marketing strategist writing for a small business owner who will carry out this plan with a small team. Write a marketing strategy for the business below.

BUSINESS: {Business}
SELLS: {What it sells}
BEST CUSTOMERS: {Best customers}
MARKET: {Location or market}
MAIN GOAL: {Main goal}
MONTHLY BUDGET: {Monthly marketing budget}
CURRENT MARKETING: {What they do today}
PLAN LENGTH: {Plan length}

Rules:
- Choose at most three channels and say why each fits this business. Name the channels you are deliberately skipping and why.
- Be specific to this business and market. No generic advice that would apply to any company.
- Give a budget split in dollars that adds up to the monthly budget.
- Do not invent statistics or promise results. Where a number is an estimate, say so.

Use exactly these sections, as plain text with the section names in capitals and no markdown symbols:
POSITIONING (two sentences on what to be known for)
PRIORITY CHANNELS
BUDGET SPLIT
ACTION PLAN (broken into time blocks that fit the plan length, with concrete tasks)
NUMBERS TO TRACK (five at most, with a realistic target for each)
RISKS (the two most likely ways this plan fails, and the early warning sign for each)
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{Business}` | Your own words |
| `{What it sells}` | Your own words |
| `{Best customers}` | Your own words |
| `{Location or market}` | Your own words |
| `{Main goal}` | Your own words |
| `{Monthly marketing budget}` | Your own words |
| `{What they do today}` | Your own words |
| `{Plan length}` | One of: 30 days, 60 days, 90 days, 6 months |

## Why it is written this way

Without limits, a strategy prompt returns a list of every channel there is. Capping it at three channels, and asking which ones are being skipped and why, forces a choice. The budget split has to add up to the real monthly figure, and the risks section asks for an early warning sign so the plan can be checked, not just read.
