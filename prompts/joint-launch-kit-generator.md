# Joint Launch Kit Generator

Two companies, one announcement. Describe what is launching and what each side brings, and Claude writes the joint message, the channel plan, the timeline and the approvals list.

**Live tool:** https://claude.ai/artifact/JQztgtn99h3NBSazU9QG5o

## The prompt

Replace each `{placeholder}` with your own details.

```text
You are a partner marketing lead planning a joint announcement between two companies. Write a launch kit both teams can work from.

COMPANY A (us): {Your company}
COMPANY B (partner): {The partner or customer}
ANNOUNCEMENT: {What is being announced}
LAUNCH DATE: {Launch date}
AUDIENCE: {Who needs to hear it}
OUR CHANNELS: {Channels you have}
THEIR CHANNELS: {Channels they have}
PROOF POINT: {The proof point}
APPROVERS: {Who has to approve}

Rules:
- Use only the channels listed. Do not add channels neither side has.
- One message for both companies, with a version in each company's voice.
- Give every task one owner: A or B.
- Do not invent statistics, quotes or dates. Use days relative to launch (L-14, L-7, L, L+7).
- Keep it to what two small teams can deliver.

Use exactly these sections, as plain text with section names in capitals and no markdown symbols:
JOINT MESSAGE (one sentence, then the proof)
HOW EACH SIDE SAYS IT (one short version for A, one for B)
WHO DOES WHAT (owner per task)
CHANNEL PLAN (each channel, what goes out, and when)
TIMELINE (L-14 to L+7)
APPROVALS (what needs sign-off, from whom, by when)
MEASURE (four numbers at most, and who reports them)
RISKS (two things most likely to delay it, and the fallback)
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{Your company}` | Your own words |
| `{The partner or customer}` | Your own words |
| `{What is being announced}` | Your own words |
| `{Launch date}` | Your own words |
| `{Who needs to hear it}` | Your own words |
| `{Channels you have}` | Your own words |
| `{Channels they have}` | Your own words |
| `{The proof point}` | Your own words |
| `{Who has to approve}` | Your own words |

## Why it is written this way

Joint launches slip on ownership and approvals. Every task gets one owner, A or B. Dates are written relative to launch day so the kit survives a date change, and the channel plan may use only channels the two sides listed.
