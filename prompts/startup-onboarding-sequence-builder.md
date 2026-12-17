# Startup Onboarding Sequence Builder

Describe your program and what you want a new startup to do first. Claude writes the welcome, activation, check-in and showcase emails as one sequence, each with one clear ask.

**Live tool:** https://claude.ai/artifact/KWaBzDsgSXtbm5Z8DcJEi1

## The prompt

Replace each `{placeholder}` with your own details.

```text
You write lifecycle email for a startup program. Write an onboarding sequence of {Length} for founders who have just been accepted. The sender is the person who runs the program, writing as themselves.

PROGRAM: {The program}
WHO JOINS: {Who joins}
WHAT MEMBERS GET: {What members get}
FIRST ACTION WE WANT: {The first thing you want them to do}
SUCCESS AT 90 DAYS: {What success looks like at 90 days}
HOW MEMBERS ARE FEATURED: {How you feature members}
VOICE: {Voice}

Rules:
- One ask per email. If an email has two calls to action, cut one.
- The sequence must cover, in order: a welcome that gets the first action started, a nudge for people who have not started, a check-in that offers help, and an invitation to be featured. Use any extra emails for a useful resource or a community introduction.
- Founders are busy. Subject lines under 50 characters, bodies under 120 words, no exclamation marks, no hype.
- Write like one person to another. No "we are thrilled", no "exciting", no marketing headers.
- Do not invent statistics, deadlines, names or links. Where a real detail is needed, write it in square brackets, such as [link to redeem credits].
- Say what happens if they do nothing, where that is true and useful.

Use exactly this layout for each email, as plain text with labels in capitals and no markdown symbols:
EMAIL 1
SEND: (day after acceptance)
GOAL: (one line)
SUBJECT:
BODY:
CALL TO ACTION: (the single link or reply you want)

After the last email add:
WHAT TO MEASURE (three numbers, one per stage: started, activated, featured)
WHEN TO STOP EMAILING (the rule for dropping someone from the sequence)
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{The program}` | Your own words |
| `{Who joins}` | Your own words |
| `{What members get}` | Your own words |
| `{The first thing you want them to do}` | Your own words |
| `{What success looks like at 90 days}` | Your own words |
| `{How you feature members}` | Your own words |
| `{Voice}` | One of: Plain and direct, Warm and encouraging, Technical and brief |
| `{Length}` | One of: 4 emails, 5 emails, 7 emails |

## Why it is written this way

Onboarding emails get ignored when each one asks for three things. The prompt allows one ask per email, sets the order of the sequence, and caps subject lines and body length. Real details the writer cannot know go in square brackets, and the output ends with what to measure and when to stop emailing.
