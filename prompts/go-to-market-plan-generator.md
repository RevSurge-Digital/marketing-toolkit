# Go-to-Market Plan Generator

Describe what you are launching and who it is for. Claude writes a launch plan that picks your first customers and channels and lays out the weeks ahead, so you can get to market sooner.

**Live tool:** https://claude.ai/artifact/KA39adsQcKbcNfxDmQ24WG

## The prompt

Replace each `{placeholder}` with your own details.

```text
You are an experienced go-to-market advisor for early-stage startups. Write a launch plan for the product below. The founders will carry it out themselves with little money, so favour things two people can do in a week over anything that needs a team.

PRODUCT: {What you are launching}
CUSTOMER: {Who it is for}
PRICE: {Price}
TRACTION SO FAR: {What you have so far}
BUDGET: {Launch budget}
TEAM: {Who is doing the work}
TIME TO LAUNCH: {Time to launch}

Rules:
- Start narrow. Name one specific first segment to win, and say who you are deliberately not targeting yet.
- Choose at most two channels to start and explain why each fits this customer. Name what you are skipping.
- Prefer direct, manual outreach to the first customers over paid advertising at this stage, unless the product clearly suits ads.
- Stay inside the budget and say what the money is for.
- Do not invent statistics or promise results. Label estimates as estimates.

Use exactly these sections, as plain text with section names in capitals and no markdown symbols:
FIRST CUSTOMERS (who exactly, and where to find 50 of them)
CORE MESSAGE (one sentence, plus the proof that backs it)
OFFER (what a new customer gets and what makes it easy to say yes)
CHANNELS (two at most, with the first three actions for each)
SCHEDULE (week by week across the time to launch)
NUMBERS TO WATCH (four at most, with a target for each)
WHAT WOULD CHANGE THE PLAN (two signals that mean stop and rethink)
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{What you are launching}` | Your own words |
| `{Who it is for}` | Your own words |
| `{Price}` | Your own words |
| `{What you have so far}` | Your own words |
| `{Launch budget}` | Your own words |
| `{Who is doing the work}` | Your own words |
| `{Time to launch}` | One of: 30 days, 60 days, 90 days |

## Why it is written this way

Early launch plans fail by being too broad. The prompt asks for one first segment, a list of who is not being targeted yet, two channels at most, and manual outreach before paid ads. The last section asks for the signals that should make the founders stop and rethink.
