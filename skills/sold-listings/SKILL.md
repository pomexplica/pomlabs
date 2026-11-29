---
name: "sold-listings"
description: "Gets eBay sold (completed) listings by keyword from 13 eBay sites: real sold price, sold date, condition, shipping, auction or buy-it-now, seller and link, plus a free price summary per keyword (recommended price, median, quartiles, sales per day, sell-through rate). Use when the user asks what something actually sells for on eBay, wants resale value, price trends or comparables for a product. Runs on Apify through the Apify connector in the user's own Apify account; pay per sold listing."
license: MIT
---

# Sold listings (eBay)

One Apify Actor by Pom Labs reads what items actually sold for on eBay and returns the sold listings and a price summary per keyword. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~ebay-sold-listings` |
| Price | $0.002 per sold listing delivered ($2 per 1,000); $0.004 per item page details delivered ($4 per 1,000) (only with `includeDetails`); the price summary row, empty keywords and blocked pages are free |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser |
| Typical time | Seconds to a minute for 50 listings; eBay allows about 12 item pages a minute for `includeDetails` |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/ebay-sold-listings if they matter to the user.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/ebay-sold-listings`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

Runs bill the user's own Apify account at the prices in the table.

## Get sold listings

Input for `call-actor` with `actor` `pomlabs/ebay-sold-listings`:

```json
{"keywords":["nintendo switch oled"],"site":"com","maxItems":50,"soldWithinDays":30,"includeSummary":true}
```

The response is a JSON array: one row per sold listing, plus one free summary row per keyword.

## Input fields

| Field | Meaning |
| --- | --- |
| `keywords` | What to search, one per line. Each is searched with the Sold filter on |
| `site` | `com`, `co.uk`, `de` (default), `fr`, `it`, `es`, `ca`, `com.au`, `at`, `ch`, `ie`, `nl`, `pl` |
| `maxItems` | Listings per keyword, 1 to 2,000, default 50. This is the cost cap: always set it |
| `soldWithinDays` | Only sales of the last N days |
| `condition` | `new`, `open_box`, `refurbished`, `used`, `for_parts` |
| `minPrice`, `maxPrice` | Price range in the site currency |
| `buyingFormat` | `all`, `auction`, `buyItNow`, `acceptsOffers` |
| `excludeKeywords` | Words to leave out (case, box, broken) |
| `skipOtherModels` | Drop listings that name another model than the keyword |
| `includeSummary` | The free price summary row per keyword (default on) |
| `deltaMode` | Only sales not delivered before for the same keyword, site and filters |
| `includeDetails` | Also open the item page of the first listings: category, item specifics, product ids. Extra charge |

There are more fields on the Actor's page (https://apify.com/pomlabs/ebay-sold-listings); these are the main ones.

## Output fields worth keeping

Listing rows: `title`, sold price and currency, `soldDate`, condition, buying format, bids, shipping, item location, seller name and feedback, `itemId`, link and photo. Summary row: `recommendedPrice`, `priceRange`, median, quartiles, `salesPerDay`, `priceTrendPercent`, sell-through rate and a `confidence` note.

The prices are in the currency of the chosen site. When giving a resale value, quote the summary row and say how many listings it is based on.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| Keyword returns no rows | Nothing sold in the period, or the filters are too tight | Widen `soldWithinDays`, drop filters; empty keywords are free |
| A site is reported as unavailable or blocked | eBay refused the page | Retry once later; these rows are free |

## Cost check before big batches

Cost is `keywords x maxItems x $0.002` at most, plus $0.004 per item page when `includeDetails` is on. Above $5, tell the user the estimate and wait for a yes.
