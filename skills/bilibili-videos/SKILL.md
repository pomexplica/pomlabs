---
name: bilibili-videos
description: "Reads Bilibili, no login needed: video search (also by the Chinese name of a brand), whole channels, video stats, comments and replies, danmaku (bullet comments with the second they appear), subtitles, category rankings and the trending list. Use when the user wants Bilibili videos, creators, reactions or trends as JSON. Runs on Apify with the user's own APIFY_TOKEN; pay per result."
license: MIT
---

# Bilibili videos

One Apify Actor by Pom Labs reads public Bilibili pages and returns clean JSON, with no Bilibili account or cookies. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~bilibili-scraper` |
| Price | $0.00007 per video, $0.00007 per user or channel, $0.0006 per comment or reply, $0.0001 per danmaku row, $0.01 per danmaku profile, $0.003 per transcript (list price on Apify's free plan; paid plans pay less). Errors and empty queries are free |
| Auth | `Authorization: Bearer $APIFY_TOKEN` |
| Typical time | About 10 seconds for a few videos; large pulls take minutes |

Prices are the ones in the Actor's configuration; check https://apify.com/pomlabs/bilibili-scraper if they matter to the user.

## Two ways to run it

**1. Apify connector (use this when it is there).** If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/bilibili-scraper`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

**2. API token and `curl`.** When those tools are not available, use the setup and the `curl` calls below.

Both ways bill the user's own Apify account at the prices in the table.

## Setup for the token path (once)

The user needs an Apify account and an API token from https://console.apify.com/account/integrations, exported as `APIFY_TOKEN`. Never print the token and never put it in a URL.

```bash
test -n "$APIFY_TOKEN" || echo "APIFY_TOKEN is not set: ask the user to create one at https://console.apify.com/account/integrations"
```

If the token is missing, stop and tell the user exactly that. Do not fall back to scraping the page yourself.

## Search videos

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~bilibili-scraper/run-sync-get-dataset-items?timeout=280&maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"queries":["nike"],"maxResults":20,"order":"views"}'
```

The response is a JSON array with one object per video.

## Video with comments, subtitles and danmaku

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~bilibili-scraper/run-sync-get-dataset-items?timeout=280&maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"queries":["BV1izyiztEqo"],"includeComments":true,"maxComments":50,"includeSubtitles":true,"includeDanmaku":true}'
```

## Channel and trending

```bash
# every video of a channel
-d '{"queries":["https://space.bilibili.com/546195"],"maxResults":100}'
# trending now, or the top 100 of a category
-d '{"queries":["popular"],"category":"tech"}'
```

## Input fields

| Field | Meaning |
| --- | --- |
| `queries` | Up to 20, one per entry: a keyword, a channel link or `uid:546195`, a video link or BV id, or the word `popular` |
| `mode` | `search` (default), `video_comments`, `user_profile`, `danmaku`, `popular` or `transcript`: a shortcut that returns only that kind of row |
| `maxResults` | Videos per query, 1 to 5,000 (default 40) |
| `searchType` | `videos` (default) or `users` for keyword queries |
| `order` | `relevance` (default), `views`, `newest`, `danmaku`, `favorites` or `comments` |
| `duration` | `any`, `under10`, `10to30`, `30to60` or `over60` |
| `onlyPostsAfter`, `onlyPostsBefore` | A date (`2026-11-01`) or a period (`7 days`, `3 months`) |
| `autoLocalize` | Also search the Chinese name of a Latin brand keyword (default `true`) |
| `category` | With `popular`: the top 100 of one category (`tech`, `game`, `music`, `food`, ...) |
| `includeComments`, `maxComments`, `sortComments`, `includeReplies` | Comments per video (up to 1,000), their order (`hot`, `time`, `likes`, `all`) and the replies as their own rows |
| `includeSubtitles`, `subtitleLanguages` | Subtitles as a transcript row, optionally only some languages |
| `includeDanmaku`, `includeDanmakuRows`, `maxDanmakuPerVideo` | A danmaku profile per video, or each danmaku as its own row |
| `sentimentAnalysis` | Add a Chinese sentiment score to titles, comments and danmaku profiles |
| `deltaMode`, `deltaStateKey` | Return only videos not delivered in earlier runs with the same key, for schedules |

There are more fields on the Actor's page (https://apify.com/pomlabs/bilibili-scraper); these are the main ones.

## Output fields worth keeping

Each row has a `type` and a `status`. In a keyword search (checked on a live run) each `video` row carried: `bvid`, `aid`, `url`, `title`, `description`, `author`, `authorId`, `authorUrl`, `category`, `tags`, `views`, `likes`, `favorites`, `comments`, `danmaku`, `durationSec`, `durationText`, `publishedAt`, `cover`, `rank`, `query`, `matchedIn`, `totalResults`, `scrapedAt`.

Comment, danmaku, transcript and channel rows have their own fields, listed on the Actor's page; read the first row of the result to see them rather than guessing.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| HTTP 401 | Token missing or wrong | Ask the user for a valid `APIFY_TOKEN` |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Too much for a sync call | Lower `maxResults`, or start the run with `/runs` and poll it |
| An empty array | No match for the query | Try another keyword or `searchAliases`; empty queries are free |

## Cost check before big pulls

Cost is roughly `videos x $0.00007 + comments x $0.0006 + danmaku rows x $0.0001`. Above $5, tell the user the estimate and wait for a yes. Pass `maxTotalChargeUsd` to cap a run.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.
