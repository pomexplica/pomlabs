---
name: "video-comments"
description: "Gets the public comments and replies of YouTube videos and Shorts as JSON, with likes, reply counts and author. Use when the user shares a video link and wants to know what viewers are saying, the most liked comments, recurring questions, objections or requests, sentiment, or quotes from the audience for research or content ideas. Runs on Apify through the Apify connector in the user's own Apify account; pay per comment, no login to YouTube."
license: MIT
---

# Video comments (YouTube)

One Apify Actor by Pom Labs returns the comment section of public YouTube videos. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~youtube-comments-scraper` |
| Price | $0.001 per comment or reply delivered ($1 per 1,000) |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser |
| Typical time | 5 to 15 s for 100 comments |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/youtube-comments-scraper if they matter to the user.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to the Actor name from the table, written with `/` instead of `~` (for example `pomlabs/youtube-comments-scraper`), and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

Runs bill the user's own Apify account at the prices in the table.

## Get comments

Input for `call-actor` with `actor` `pomlabs/youtube-comments-scraper`:

Watch URLs, youtu.be links, Shorts or the 11-character video id.

```json
{"videos":["https://www.youtube.com/watch?v=jNQXAC9IVRw"],"maxCommentsPerVideo":100,"sortBy":"top","includeReplies":false}
```

The dataset has one object per comment.

## Input fields

| Field | Meaning |
| --- | --- |
| `videos` (required) | Array of video links or ids. Duplicates are removed |
| `maxCommentsPerVideo` | Comments plus replies per video, default 100. This is the cost cap: always set it |
| `sortBy` | `top` (default) or `newest`, as in the YouTube comment section |
| `includeReplies` | `true` (default) also returns replies, marked with `isReply` and `parentCommentId`. Use `false` for a first read of what viewers think |
| `maxRepliesPerComment` | Default 5. Lower it to get more distinct top-level comments for the same cost |

## Output fields worth keeping

`text`, `likes`, `replyCount`, `author`, `publishedTimeText` (as YouTube shows it, e.g. "6 years ago"), `publishedAtApprox`, `isReply`, `parentCommentId`, `heartedByCreator`, `videoId`. Dates are approximate because YouTube only shows relative time.

When summarizing, quote comments exactly and say how many comments were read: 100 top comments are not the whole audience.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| Empty array for a video | Comments are turned off, or the video is private or removed | Say so for that video; charges are per comment delivered |

## Cost check before big batches

Cost is `videos x maxCommentsPerVideo x $0.001` at most. Above 5,000 comments ($5), tell the user the estimate and wait for a yes.
