---
name: "web-search"
description: "Searches Google, Bing, Yahoo, DuckDuckGo and Brave in one call and returns one merged list with real URLs and how many engines agree, plus Google's AI Overview, People Also Ask, related searches, ads, optional page text as Markdown, and optional answers from AI assistants with their sources. Use when the user needs web search results with country, date or site filters, wants to compare engines, check which pages AI assistants cite, or read the text of the top results. Runs on Apify through the Apify connector in the user's own Apify account; pay per engine that answered."
license: MIT
---

# Web search (several engines)

One Apify Actor by Pom Labs asks several search engines at once and returns one merged result list. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~multi-engine-web-search` |
| Price | $0.0025 per engine that answered ($2.5 per 1,000); $0.002 per page read as Markdown ($2 per 1,000) and per AI assistant answer or lead found when those options are on (see the Actor's page); blocked or empty engines are free |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser |
| Typical time | Seconds per query with Google and Bing; more with extra engines or page reading |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/multi-engine-web-search if they matter to the user.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/multi-engine-web-search`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

Runs bill the user's own Apify account at the prices in the table.

## Search

Input for `call-actor` with `actor` `pomlabs/multi-engine-web-search`:

```json
{"queries":["best running shoes 2026"],"engines":["google","bing"],"maxResultsPerEngine":10}
```

The dataset has one object per query.

## Input fields

| Field | Meaning |
| --- | --- |
| `queries` | One search per line, up to 20. A full address (`https://...`) is read directly |
| `engines` | `google`, `bing`, `yahoo`, `duckduckgo`, `brave` (default: Google and Bing) |
| `country`, `language` | Two-letter codes for where and in what language to search |
| `timeRange`, `dateFrom`, `dateTo` | Only pages from a period or a date range |
| `maxResultsPerEngine` | 1 to 10 (default 10) |
| `maxPagesPerQuery` | 1 to 5 result pages per engine; each extra page is another engine charge |
| `includeDomains`, `excludeDomains` | Keep or drop sites |
| `forceExactMatch` | Search the query as an exact phrase |
| `fileTypes` | Only files such as `pdf`, `xlsx` |
| `fetchContent` | Read the main text of the top 1 to 10 pages as Markdown. Extra charge |
| `mobileResults` | Search as a phone |

There are more fields on the Actor's page (https://apify.com/pomlabs/multi-engine-web-search); these are the main ones.

## Output fields worth keeping

Per query: `status`, `enginesAnswered`, `results` (title, real URL, `snippet`, `engines` that returned it), `aiOverview`, `peopleAlsoAsk`, `relatedQueries`, `paidResults`, and `content` when pages are read. AI assistant answers come in `aiAnswers` with the sources they cited, when requested.

Give the URL with each claim. Search results are what the engines showed at that moment, from the chosen country and language.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| An engine shows `blocked` or `empty` | The engine did not answer | Not charged; retry later or use another engine |

## Cost check before big batches

Cost is `queries x engines x pages x $0.0025` at most, more with page reading or AI answers. Above $5, tell the user the estimate and wait for a yes.
