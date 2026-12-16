# The local microsite network

**One small site per keyword cluster, each with its own lead funnel.**

## The idea

A single agency website cannot rank for everything. A page that tries to target every town and every service ends up specific to none of them. So I split the problem up: a network of small, fast sites, each built around one tightly defined cluster of localized keywords, and each feeding its own lead funnel.

Search engines and AI assistants both reward specificity. A site that is only about restaurant marketing in one area, or only about marketing for trades, can be the most relevant answer for that query in a way a general site cannot.

## How the network is laid out

Eight sites, in three groups:

| Group | What each site targets | Why it gets its own site |
|---|---|---|
| **Place sites** | One town or neighbourhood each, with service pages written for that place | "Marketing agency in [town]" searches are won by the most local result |
| **Service sites** | One service each, such as SEO or web design | Buyers searching for a service compare specialists, not generalists |
| **Vertical sites** | One industry each, such as restaurants or home-service trades | Industry language, proof and offers differ completely by vertical |
| **Flagship** | AI search optimization for the region | The newest category, where a focused site can lead early |

Each site has:

- **Its own keyword map.** Service plus place plus intent, written down before any page is built.
- **Its own funnel.** A separate form, offer and thank-you path, so a lead arrives already labelled with what they searched for.
- **Its own analytics stream.** Sessions and leads are measured per site, so each one can be judged on its own.
- **Its own voice and design.** A restaurant owner and a roofing contractor should not land on the same page.

## The rules

1. **No cross-linking.** Each site has to earn its ranking on its own content.
2. **No duplicated content.** A shared log records every topic published, across all sites, so nothing is written twice.
3. **Additive changes only.** New pages and improvements are added. Working pages are not rewritten for the sake of it.
4. **Static and fast.** Plain HTML on a CDN, with schema markup, a sitemap, robots rules and an `llms.txt` file on every site.

## How Claude runs it

The network is maintained by a weekly routine I built with Claude:

1. **Audit** each site: titles, descriptions, headings, canonical tags, analytics tag, sitemap and robots file.
2. **Read the data**: search queries and analytics for each property.
3. **Choose topics** from real queries, checked against the shared log.
4. **Write** five new posts per site, forty per pass, each aimed at one localized query.
5. **Deploy** the full site folders, then verify the live pages.
6. **Report** what changed and what needs a person.

## What I learned

- **A deploy tool's defaults can bite.** One run pushed only the changed files, and the hosting tool treated that as the whole site. Every other page returned an error until I rolled back. The rule since then: deploy the complete folder, or do not deploy.
- **Write the rules down where the agent reads them.** The fix only held once it was recorded in the routine's own notes. The following runs refused the unsafe step on their own, even when the task prompt still asked for it.
- **Know what an unattended run can and cannot see.** A run without access to search data should audit and report, not publish. Guessing at topics creates duplicate content.
- **Measure leads, not sessions.** Traffic is easy to count and easy to be fooled by. The number that matters is form submissions per site.
- **Check the tag is firing.** An audit found one site with no analytics tag at all. Every visit to it had been invisible.

## Status

The network is live and still early. The sites are indexed and the routine is running; organic traffic and lead volume are still small, and I am not publishing numbers until there is enough data to mean something.

## Why this is here

It is the clearest example I have of how I work: decide who the customer is, get specific about the query, build the smallest thing that can win it, then let an agent do the repetitive part while I keep the judgment.
