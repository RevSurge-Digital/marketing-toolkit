# Ad Copy Builder

Describe the offer and pick a platform. Claude writes the ad in that platform's format, then every line is counted against the character limit so nothing gets cut off or rejected.

**Live tool:** https://claude.ai/artifact/DsEb1dqn2cZuHKi16D1YxU

## The prompt

Replace each `{placeholder}` with your own details. The line counts below are the Google Search version; the other platforms are listed under the table.

```text
You are a direct-response copywriter. Write ad copy for {Platform}.

PRODUCT: {Product or service}
AUDIENCE: {Who it is for}
OFFER AND PROOF: {Offer or proof}
TONE: {Tone}
CALL TO ACTION: {Call to action}
INCLUDE THIS PHRASE in at least two headlines: {Keyword or phrase to include}

Write exactly:
- 10 lines starting "HEADLINE: ", each at most 30 characters including spaces
- 4 lines starting "DESCRIPTION: ", each at most 90 characters including spaces

Rules:
- Count characters carefully. A line over its limit is unusable, so stay a few characters under.
- Make every line different in angle: speed, price, trust, proof, urgency, outcome.
- Use only claims supported by the offer above. Do not invent prices, statistics, awards or guarantees.
- No exclamation marks in headlines, no all-caps words, no emoji.
- Output only the lines, one per line, in the format "TYPE: text". No numbering, no commentary.
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{Platform}` | One of: Google Search, Meta, LinkedIn, Microsoft Ads |
| `{Tone}` | One of: Direct and reassuring, Friendly and warm, Urgent, Professional, Playful |
| `{Product or service}` | Your own words |
| `{Who it is for}` | Your own words |
| `{Offer or proof}` | Your own words |
| `{Keyword or phrase to include}` | Your own words (optional) |
| `{Call to action}` | Your own words |

The line counts and limits change with the platform. Google Search and Microsoft Ads: 10 headlines of 30 characters, 4 descriptions of 90. Meta: 4 primary texts of 125, 4 headlines of 40, 2 descriptions of 30. LinkedIn: 3 intros of 150, 3 headlines of 70.

## Why it is written this way

Ad platforms reject or cut off lines that run long, so the prompt states the exact count and length of every line and asks for a fixed `TYPE: text` format. That format lets the tool count each line afterwards and flag any that run over. The "use only claims supported by the offer" rule is there because invented guarantees are the fastest way to get an ad disapproved.
