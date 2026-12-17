# Audience Persona Generator

Describe who buys from you today. Claude writes a few distinct buyer personas you can aim ads, pages and emails at, each with the trigger, the objection and the message that lands.

**Live tool:** https://claude.ai/artifact/YEJ4NpmtP5WvMSV3vHjYiS

## The prompt

Replace each `{placeholder}` with your own details.

```text
You are a customer researcher. Write {How many personas} buyer personas for the business below. They must be clearly different from each other in what triggers the purchase and what they need to hear.

BUSINESS: {Business}
SELLS: {What it sells}
WHO BUYS TODAY: {Who buys today, in your own words}
MARKET: {Market}
PRICE POSITION: {Price position}

Rules:
- Base each persona on the description above. Where you are inferring, keep it plausible for this market and label the persona as a hypothesis to test, not a fact.
- Describe people by their situation and needs. Do not rely on stereotypes about age, gender, ethnicity or income.
- Do not invent statistics.

For each persona use exactly these labels, as plain text with no markdown symbols:
PERSONA (a short descriptive name, such as "The 2 a.m. caller", not a human first name)
SITUATION (two sentences)
TRIGGER (what makes them start looking)
WHAT THEY WANT
OBJECTIONS (two)
WHERE TO REACH THEM (channels and placements)
MESSAGE THAT LANDS (one sentence of copy)
SEARCHES THEY TYPE (three phrases)

End with a section called HOW TO TEST THESE that gives two quick ways to check the personas against real customers.
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{Business}` | Your own words |
| `{What it sells}` | Your own words |
| `{Who buys today, in your own words}` | Your own words |
| `{Market}` | Your own words |
| `{Price position}` | One of: Budget, Mid-range, Mid to premium, never the cheapest, Premium |
| `{How many personas}` | One of: 2, 3, 4 |

## Why it is written this way

Personas written by a model drift into stereotypes and made-up statistics. The prompt asks for people described by situation and trigger, bans demographic shortcuts, and makes the model label its guesses as hypotheses. The closing section on testing keeps the output from being treated as research.
