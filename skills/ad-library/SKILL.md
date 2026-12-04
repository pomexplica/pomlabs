---
name: ad-library
description: "Gets the ads any advertiser runs on Google (Search, Display, YouTube, Shopping) from the Google Ads Transparency Center: ad id, format, first and last shown, days shown, preview, image and video links, ad copy, video transcripts, AI marketing analysis, political ad spend and a new-ads monitor. Search by domain, advertiser name or advertiser id, in any country. Use when the user asks what ads a competitor runs on Google, for how long, what they say, or wants creative inspiration or to see who advertises in a market. Runs on Apify with the user's own APIFY_TOKEN; pay per ad delivered."
license: MIT
---

# Ad library (Google Ads Transparency)

One Apify Actor by Pom Labs returns the ads an advertiser runs on Google, from the public Ads Transparency Center. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~google-ads-transparency-scraper` |
| Price | $0.0015 per ad delivered ($0.0008 on higher Apify plans); optional extras: video transcript $0.01, text read from an image $0.003, AI analysis $0.005 each; names that match nothing, advertisers with no ads and blocked requests are free |
| Auth | `Authorization: Bearer $APIFY_TOKEN` |
| Typical time | Seconds to a minute for 20 to 100 ads |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/google-ads-transparency-scraper if they matter to the user.

## Two ways to run it

**1. Apify connector (use this when it is there).** If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/google-ads-transparency-scraper`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

**2. API token and `curl`.** When those tools are not available, use the setup and the `curl` calls below.

Both ways bill the user's own Apify account at the prices in the table.

## Setup for the token path (once)

The user needs an Apify account and an API token from https://console.apify.com/account/integrations, exported as `APIFY_TOKEN`. Never print the token and never put it in a URL.

```bash
test -n "$APIFY_TOKEN" || echo "APIFY_TOKEN is not set: ask the user to create one at https://console.apify.com/account/integrations"
```

If the token is missing, stop and tell the user exactly that. Do not fall back to scraping the page yourself.

## Get ads

```bash
# advertisers: a domain, an advertiser name or an advertiser id (AR...)
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~google-ads-transparency-scraper/run-sync-get-dataset-items?timeout=280" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"advertisers":["nike.com"],"region":"US","maxAdsPerAdvertiser":20}'

# video ads with ad copy, speech and a marketing reading
#   -d '{"advertisers":["grammarly.com"],"region":"US","format":"video","maxAdsPerAdvertiser":5,"includeAdText":true,"transcribeVideos":true,"analyzeAds":true}'
# which advertisers are behind a brand name
#   -d '{"advertisers":["nike"],"region":"US","resultType":"advertisers"}'
# election ads with spend and impressions
#   -d '{"advertisers":["actblue.com"],"region":"US","topic":"POLITICAL","maxAdsPerAdvertiser":10}'
```

The response is a JSON array with one object per ad.

## Input fields

| Field | Meaning |
| --- | --- |
| `advertisers` (required) | Domains (`nike.com`), advertiser names, advertiser ids (`AR...`) or Transparency Center links. `searchQuery`, `queries`, `keywords`, `domains`, `advertiserIds` and `startUrls` are accepted too |
| `region` | 2-letter country code (`US`, `GB`, `DE`...) or `anywhere`. Always set it |
| `maxAdsPerAdvertiser` | Default 40; `0` = all. This is the cost cap: always set it, big advertisers have hundreds of thousands of ads |
| `format` | Only `text`, `image` or `video` ads |
| `platform` | Only ads shown on one Google platform (`google_search`, `youtube`, `google_shopping`, `google_maps`, `google_play`; `SEARCH`, `MAPS`... work too) |
| `dateFrom`, `dateTo` | Only ads shown in this date range (`YYYY-MM-DD`) |
| `activeOnly`, `minDaysShown` | Only ads still running, or running for at least N days |
| `includeDetails` | Opens each ad: regions with dates, platforms, targeting, variations |
| `includeAdText` | Headline, description, button, display URL and landing page |
| `ocrImageAds` | Words written on image ads (charged per ad read) |
| `transcribeVideos` | Speech of video ads as text (charged per video) |
| `analyzeAds` | Hook, offer, angle, persona and call to action (charged per ad) |
| `downloadMedia` | Stores ad images and returns permanent links |
| `onlyNewAds`, `monitorName` | Only ads not delivered before, for scheduled watching |
| `includeKeywords`, `excludeKeywords` | Keep or drop ads by words in the advertiser name, domain or ad copy |
| `excludeAdvertiserIds`, `excludeDomains` | Drop these advertisers or domains from the results |
| `includeRawData`, `excludeEmptyFields`, `compact` | Add the raw record of each ad, leave empty fields out, or return short rows without the long blocks (`variations`, `regionStats`, `targeting`) |
| `urlsFromFile` | Link to a txt, csv or Google Sheet with the advertisers or links to read |
| `resultType` | `advertisers` lists the advertisers behind a name or domain |
| `topic` | `POLITICAL` returns election ads with spend and impressions (needs one country) |

There are more fields on the Actor's page (https://apify.com/pomlabs/google-ads-transparency-scraper); these are the main ones.

## Output fields worth keeping

`advertiserName`, `advertiserId`, `advertiserLegalName`, `advertiserCountry`, `advertiserVerified` (identity verified by Google), `adId`, `format`, `firstShown`, `lastShown`, `daysShown`, `adUrl`, `previewUrl`, `imageUrl`, `domain`, `region`, `totalAdsRange`.

With the extras on, rows also carry `adText`, `imageText`, `transcript`, `analysis`; political ads carry `spend` and `impressions`.

With `resultType: advertisers` each row also says how it matched (`matchedQuery`, `matchedVia`, `matchedDomain`). Dynamic search ads, whose headline Google builds on the fly, are marked `headlineDynamic`.

An ad shown for many days is a hint that it works, not proof. Spend and impressions exist only for political ads, and clicks are never shown, so do not claim them.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| HTTP 401 | Token missing or wrong | Ask the user for a valid `APIFY_TOKEN` |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| Empty result for a name | No advertiser matches that name | Try the domain or the advertiser id; these rows are free |
| Empty result for a region | The advertiser has no ads there | Try `anywhere` or another region |

## Cost check before big batches

Ads cost `advertisers x maxAdsPerAdvertiser x $0.0015` at most, plus the extras per ad when they are on. Above $5 (about 3,300 ads), tell the user the estimate and wait for a yes.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.
