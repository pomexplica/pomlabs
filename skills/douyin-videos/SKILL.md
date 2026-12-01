---
name: douyin-videos
description: "Reads Douyin (the Chinese TikTok) without a login or cookies: creator profiles with their latest posts, full video stats with comments and danmaku, videos that use a sound, the hot search boards and creator search by keyword. Use when the user wants Douyin creators, videos, comments or trends as JSON in English field names. Runs on Apify with the user's own APIFY_TOKEN; pay per result."
license: MIT
---

# Douyin videos

One Apify Actor by Pom Labs reads public Douyin pages and returns clean JSON with English field names, with no Douyin account or cookies. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~douyin-scraper` |
| Price | $0.0015 per video, profile, comment, trend or danmaku ($1.50 per 1,000, list price on Apify's free plan; paid plans pay less); $0.0025 per stored file when downloading MP4, covers or images. Errors and empty queries are free |
| Auth | `Authorization: Bearer $APIFY_TOKEN` |
| Typical time | About 10 seconds for a short pull |

Prices are the ones in the Actor's configuration; check https://apify.com/pomlabs/douyin-scraper if they matter to the user.

## Two ways to run it

**1. Apify connector (use this when it is there).** If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/douyin-scraper`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

**2. API token and `curl`.** When those tools are not available, use the setup and the `curl` calls below.

Both ways bill the user's own Apify account at the prices in the table.

## Setup for the token path (once)

The user needs an Apify account and an API token from https://console.apify.com/account/integrations, exported as `APIFY_TOKEN`. Never print the token and never put it in a URL.

```bash
test -n "$APIFY_TOKEN" || echo "APIFY_TOKEN is not set: ask the user to create one at https://console.apify.com/account/integrations"
```

If the token is missing, stop and tell the user exactly that. Do not fall back to scraping the page yourself.

## Hot search board

```bash
curl -sS -X POST \
  "https://api.apify.com/v2/acts/pomlabs~douyin-scraper/run-sync-get-dataset-items?timeout=280&maxTotalChargeUsd=1" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"queries":["trending"],"maxResults":10}'
```

The response is a JSON array with one object per topic.

## Profile, video, sound and creator search

```bash
# the latest posts of a creator, last 30 days only
-d '{"queries":["https://www.douyin.com/user/MS4wLjABAAAA..."],"maxResults":30,"recentDays":30}'
# one video with 100 comments and 50 danmaku
-d '{"queries":["https://www.douyin.com/video/7709904111285587242"],"maxComments":100,"maxDanmaku":50}'
# creators found by keyword
-d '{"queries":["coffee"],"maxResults":10}'
```

## Input fields

| Field | Meaning |
| --- | --- |
| `queries` | Up to 20, one per entry: a profile link, a video link or id, a short share link (`v.douyin.com/...`), a sound link (`douyin.com/music/<id>`), `trending` (or `trending:entertainment`, `trending:society`, `trending:seeding`, `trending:challenge`), or a keyword for creator search |
| `maxResults` | Posts per profile, videos per sound, trends per board or creators per keyword, 1 to 1,000 (default 30) |
| `maxComments` | For video queries: comments to return, up to 1,000 (default 0) |
| `maxDanmaku` | For video queries: on-screen bullet comments with the second they appear, up to 1,000 (default 0) |
| `includeRelated` | For video queries: also the videos Douyin recommends next to it |
| `trendBoards`, `includeTrendVideos` | Which hot boards `trending` returns, and whether to add the video behind each topic (charged as a video) |
| `recentDays`, `oldestPostDate`, `excludePinned` | Profile filters: last N days, oldest date (`YYYY-MM-DD`), skip pinned posts |
| `downloadVideos`, `downloadCovers`, `downloadImages` | Save the MP4 (no watermark), cover or photos to the run's key-value store (charged per stored file) |

There are more fields on the Actor's page (https://apify.com/pomlabs/douyin-scraper); these are the main ones.

## Output fields worth keeping

Each row has a `type` and a `status`. For the hot board (checked on a live run) each `trend` row carried: `board`, `boardName`, `rank`, `word`, `videoCount`, `topicId`, `url`.

Video, profile, comment and danmaku rows have their own fields, listed on the Actor's page; this test did not pull them, so read the first row of the result to see them rather than guessing.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| HTTP 401 | Token missing or wrong | Ask the user for a valid `APIFY_TOKEN` |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Too much for a sync call | Lower `maxResults` or `maxComments`, or start the run with `/runs` and poll it |
| A profile returns fewer posts than asked | Douyin shows visitors only about the latest 40 posts | Report it as the site's limit |

## Cost check before big pulls

Cost is `rows x $0.0015` plus `$0.0025` per stored file. Above $5 (about 3,300 rows), tell the user the estimate and wait for a yes. Pass `maxTotalChargeUsd` to cap a run.

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.
