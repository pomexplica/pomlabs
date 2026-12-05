---
name: website-traffic
description: Gets website traffic and authority figures as JSON for any list of domains - monthly visits and history, Authority Score, global and country rank, organic and paid search traffic, top keywords, countries, traffic sources, visits sent by AI assistants, backlink totals and competitors - plus keyword research (volume, difficulty, CPC, intent, variations, questions) and the biggest websites of a country or industry. Use when the user asks how much traffic a site gets, wants to compare competitors, size a market, check a domain's authority, or research a keyword. Runs on Apify with the user's own APIFY_TOKEN; pay per domain, keyword or ranked website returned.
license: MIT
---

# Website traffic and authority (Semrush public figures)

One Apify Actor by Trawlyard reads what Semrush publishes about websites and keywords. This skill is written and maintained by Trawlyard, the author of the Actor. No Semrush subscription or login.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~semrush-domain-overview-scraper` |
| Price | $0.002 per domain ($1 per 1,000 on the higher Apify plans); $0.0054 per keyword; $0.0003 per website of a ranking. Add-ons per domain: competitor details $0.001, Moz $0.003, SEO audit $0.002, AI reading $0.008. Domains and keywords without data are free |
| Auth | `Authorization: Bearer $APIFY_TOKEN` |
| Typical time | a few seconds for a few domains |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/semrush-domain-overview-scraper if they matter to the user.

## Traffic and authority of domains

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~semrush-domain-overview-scraper/run-sync-get-dataset-items?timeout=280" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"domains":["canva.com","figma.com"]}'
```

One object per domain: `authorityScore`, `globalRank`, `countryRank`, `categoryRank`, `visits`, `visitsChangePercent`, `visitsHistory`, `pagesPerVisit`, `avgVisitDurationSeconds`, `bounceRatePercent`, desktop and mobile split, organic and paid search traffic, top keywords, top countries, traffic sources, AI referrals, `backlinks`, `referringDomains` and `competitors`. `dataMonth` says which month the estimates are for.

## Keyword research

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~semrush-domain-overview-scraper/run-sync-get-dataset-items?timeout=280" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode":"keywordOverview","keywords":["coffee maker"],"database":"us"}'
```

Keyword reports have a limited daily capacity. When it is used up, the row comes back as `unavailable` and is not charged.

## Top websites of a country or industry

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~semrush-domain-overview-scraper/run-sync-get-dataset-items?timeout=280" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"mode":"topWebsites","topCountry":"us","topIndustry":"finance","maxTopSites":50}'
```

## Input fields

| Field | Meaning |
| --- | --- |
| `domains` | Domains or any URL |
| `startUrls`, `urlsFromFile` | A list from links, a file or a Google Sheet |
| `mode` | `domainOverview` (default), `keywordOverview`, `topWebsites` |
| `keywords`, `database` | Keyword research: the keywords and the 2-letter country (default `us`) |
| `includeCompetitorDetails`, `competitorLandscape`, `maxLandscapeCompetitors` | Full figures of competitors, or one row per competitor (up to 7) |
| `compareDomains` | One side-by-side table with leaders and shared keywords |
| `includeMozMetrics`, `includeSeoAudit`, `includeAiInsights` | Paid add-ons per domain |
| `monitorName`, `onlyChanged` | Return only what changed since the last run |
| `topCountry`, `topIndustry`, `maxTopSites`, `minVisits` | The ranking mode |
| `useRootDomain`, `includeHistory`, `excludeEmptyFields`, `maxItems` | Output control |

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| HTTP 401 | Token missing or wrong | Ask the user for a valid `APIFY_TOKEN` |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| A domain marked as not found | Semrush has no page for it | Nothing to retry; it is not charged |
| A keyword row marked `unavailable` | Daily keyword capacity used up | Try again the next day |

## Cost check before big batches

Cost is `domains x $0.002` plus the add-ons asked for. Above $4, tell the user the estimate and wait for a yes. Cap a run with `maxTotalChargeUsd`.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **support@trawlyard.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.
