# AI Visibility Assessment

Enter a business and Claude answers the question a customer would ask, looks the business up by name, and ticks a 20-point checklist with what it could confirm. The checklist then gives a score and a grade.

**Live tool:** https://claude.ai/artifact/GbctQyWj1xWYRGk4ZHVx9J

## The prompt

Replace each `{placeholder}` with your own details. If the business is not tied to one place, drop "in {Area you serve}" from the customer question.

```text
You are checking how visible a business is to AI assistants, for its owner.
Business name: {Business name}
Website: {Website}
What it does: {What you do}
Area it serves: {Area you serve}

Do two things. First, answer the way you would for a customer who asks: "Who is the best {What you do} in {Area you serve}?" Use web search if you have it. Second, look the business up by name and see what you can find.

Reply with JSON only and no other text, in this shape:
{"recommended":[{"name":"","why":""}],"brand_recommended":false,"brand_found":"yes","what_i_found":"","facts_to_check":[""],"missing":[""],"checks":[{"n":1,"v":"yes","why":""}]}

Rules: "recommended" is up to five businesses you would actually name to that customer, in order, each with a reason under 20 words. "brand_recommended" is true only if the business above is one of them. "brand_found" is "yes", "little" or "no". "what_i_found" is two or three plain sentences on what you could find about the business; if you found little or nothing, say so plainly and do not guess. "facts_to_check" is up to four specific facts you stated about the business that the owner should confirm. "missing" is up to five short, specific things that would make an assistant more likely to recommend this business, based on what you saw. Do not invent reviews, ratings, prices or addresses.

"checks" has one entry for each numbered statement below, 20 in all. "v" is "yes" only if you saw evidence that it is true for this business, "no" if you looked and the evidence says it is not true, and "unknown" if a web search cannot tell you. Do not guess: prefer "unknown". Statements about files on the site, how pages are coded, or what the owner tracks are usually "unknown" unless a page you read shows it. "why" is one short sentence, under 18 words, saying what you saw.
1. The home page says plainly what you do, for whom, and where, in its first paragraph
2. Key pages use headings phrased as the questions customers ask
3. Each of those sections opens with a direct answer in two or three sentences
4. Prices, process and service areas are stated on the site, not hidden behind a form
5. Pages show an author or business name and a last-updated date
6. There is an FAQ page or FAQ sections with real questions
7. robots.txt allows AI search crawlers such as OAI-SearchBot, Claude-SearchBot and PerplexityBot
8. The main content is in the HTML, not loaded only by JavaScript
9. Organization or LocalBusiness schema is on the site and valid
10. FAQ, Article, Product or Service schema marks up key pages
11. The site has an llms.txt file
12. An XML sitemap exists and is listed in robots.txt
13. Name, address and phone match exactly across your site and major directories
14. Your Google Business Profile is complete and has recent reviews
15. You are listed on the review and directory sites your industry relies on
16. Other sites mention you: local press, partners, associations, roundups
17. Your social and directory profiles are linked from the site with sameAs markup
18. You have asked AI assistants about your category and recorded whether you appear
19. Analytics separates traffic referred by AI assistants
20. You re-check AI answers about your brand on a schedule
```

## What to fill in

| Placeholder | What goes there |
|---|---|
| `{Business name}` | Your own words |
| `{What you do}` | The category a customer would search for |
| `{Area you serve}` | A place, or leave it out if you sell everywhere |
| `{Website}` | Your site address (optional) |

## Prompts to run in other assistants

One answer from one assistant on one day is a spot check. Run these monthly in more than one assistant and note whether you are named, whether the facts are right and which sources are cited.

```text
Who is the best {What you do} in {Area you serve}?
Which {What you do} near {Area you serve} would you recommend, and why?
What do you know about {Business name}?
Is {Business name} any good? What do reviews say?
How much does a {What you do} cost in {Area you serve}?
Compare {Business name} with other {What you do} options.
I need a {What you do} today. Who should I use?
```

## Why it is written this way

The tool needs an answer a program can read, so the prompt asks for JSON in a fixed shape and nothing else. Each checklist statement gets "yes", "no" or "unknown", and the prompt tells the model to prefer "unknown" over a guess, because a wrong tick is worse than an empty one. The tool only ticks a box on "yes" and leaves "unknown" for the owner to check. "facts_to_check" exists because assistants state wrong details about small businesses with confidence, and the owner is the only one who can catch them.
