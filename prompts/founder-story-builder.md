# Founder Story Builder

Paste what the founder told you. Claude drafts the customer story, pulls the quotes and writes the social posts, using only the facts you gave it and marking everything the founder needs to approve.

**Live tool:** https://claude.ai/artifact/UCysgAMFmkhqs8dekexc8V

## The prompt

Replace each `{placeholder}` with your own details.

```text
You are a customer marketing writer. Draft a customer story from the notes below. It will be published by the company that makes {Your product they use}, about its customer {The startup}.

STARTUP: {The startup}
WHAT THEY DO: {What they do, in one line}
FOUNDER: {Founder name and role}
PRODUCT USED: {Your product they use}
PROBLEM BEFORE: {The problem before}
WHAT THEY BUILT: {What they built or changed}
RESULTS: {Results, with numbers if you have them}
FOUNDER'S WORDS: {In the founder's own words}
TONE: {Tone}

Rules:
- Use only the facts above. Do not invent numbers, names, dates, features or quotes.
- The story is about the founder and their customers. The product is the tool they used, not the hero.
- Quotes must come from the founder's words above. You may trim them. Do not write new ones. Put [NEEDS APPROVAL] after every quote and every number.
- If something a reader would expect is missing, such as a result with no number, list it under GAPS instead of filling it in.
- No superlatives and no marketing filler.

Use exactly these sections, as plain text with section names in capitals and no markdown symbols:
HEADLINE (under 12 words, leads with the result)
SUMMARY (two sentences)
THE CHALLENGE
WHAT THEY BUILT
THE RESULTS
PULL QUOTES (two)
POST FOR THE STARTUP TO SHARE (under 80 words, in the founder's voice)
POST FOR US TO SHARE (under 80 words, credits the startup)
GAPS (questions to ask the founder before publishing)
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{The startup}` | Your own words |
| `{What they do, in one line}` | Your own words |
| `{Founder name and role}` | Your own words |
| `{Your product they use}` | Your own words |
| `{The problem before}` | Your own words |
| `{What they built or changed}` | Your own words |
| `{Results, with numbers if you have them}` | Your own words |
| `{In the founder's own words}` | Your own words |
| `{Tone}` | One of: Plain and specific, Warm and narrative, Technical |

## Why it is written this way

A customer story is only usable if the customer will approve it. The prompt allows only the facts supplied, lets the model trim quotes but not write them, and marks every quote and number `[NEEDS APPROVAL]`. Anything missing goes under GAPS as a question for the founder, not filled in.
