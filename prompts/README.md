# Prompt library

The actual prompts behind the eight tools in this toolkit that ask Claude to write something. Each file has the full prompt with `{placeholders}`, a table of what to fill in, and a short note on why it is worded the way it is.

Copy any of them into a chat with Claude or another assistant. They work without the tools.

| Prompt | What it produces | Live tool |
|---|---|---|
| [Ad Copy Builder](ad-copy-builder.md) | Platform-ready ad lines, each inside its character limit | [Open](https://claude.ai/artifact/DsEb1dqn2cZuHKi16D1YxU) |
| [AI Visibility Assessment](ai-visibility-assessment.md) | A structured check of whether AI assistants name a business, with a 20-point checklist | [Open](https://claude.ai/artifact/GbctQyWj1xWYRGk4ZHVx9J) |
| [Audience Persona Generator](audience-persona-generator.md) | Two to four buyer personas, labeled as hypotheses to test | [Open](https://claude.ai/artifact/YEJ4NpmtP5WvMSV3vHjYiS) |
| [Founder Story Builder](founder-story-builder.md) | A customer story draft with every quote and number marked for approval | [Open](https://claude.ai/artifact/UCysgAMFmkhqs8dekexc8V) |
| [Go-to-Market Plan Generator](go-to-market-plan-generator.md) | A narrow launch plan two founders can carry out | [Open](https://claude.ai/artifact/KA39adsQcKbcNfxDmQ24WG) |
| [Joint Launch Kit Generator](joint-launch-kit-generator.md) | A launch kit two companies can work from, with one owner per task | [Open](https://claude.ai/artifact/JQztgtn99h3NBSazU9QG5o) |
| [Marketing Strategy Generator](marketing-strategy-generator.md) | A strategy with at most three channels and a budget that adds up | [Open](https://claude.ai/artifact/Qt3GuLVHiJJ1MS7qXD5ABd) |
| [Startup Onboarding Sequence Builder](startup-onboarding-sequence-builder.md) | An onboarding email sequence with one ask per email | [Open](https://claude.ai/artifact/KWaBzDsgSXtbm5Z8DcJEi1) |

## Patterns that repeat

- **A role and a reader.** Each prompt says who is writing and who will act on the result.
- **Labeled inputs in capitals.** The model can tell your facts from its instructions.
- **Hard limits.** Two channels at most, one ask per email, 30 characters a headline. Limits force choices.
- **No invented facts.** Every prompt bans made-up statistics, quotes, prices or names, and says where to put a gap instead.
- **A fixed output layout.** Section names in capitals and no markdown, so the result can be read by a person or checked by code.
- **A way to be wrong.** Most end with risks, gaps or signals that should change the plan.
