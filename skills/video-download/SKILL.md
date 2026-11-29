---
name: "video-download"
description: "Downloads a public video as an MP4 file, or its audio as M4A, MP3 or WAV, from TikTok, Instagram, YouTube, X, Facebook, Threads, Reddit, Vimeo and other sites, and returns a stable file link with title, author, duration, resolution and view counts. Use when the user shares a video link and wants the file saved, wants only the audio, wants a clip between two timestamps, wants a version without sound, or needs the video file as input for editing, analysis or archiving. Runs on Apify through the Apify connector in the user's own Apify account; pay per file, no login to the platforms."
license: MIT
---

# Video download

One Apify Actor by Pom Labs saves public videos as files and returns a link to each one. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~video-downloader` |
| Price | $0.005 per file up to 10 MB ($0.015 for YouTube); + $0.004 per extra 10 MB; + $0.01 per minute only when a video must be converted to H.264; + $0.012 per MB on a few sites that need it (see the Actor's page) |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser |
| Sites | TikTok, Instagram, YouTube, X, Facebook, Threads, Reddit, Kwai, Vimeo, Snapchat Spotlight, Bilibili, Pinterest and others; the Actor's page has the current list |
| Typical time | 5 to 15 s per video; YouTube takes 1 to 5 minutes per video |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/video-downloader if they matter to the user.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to `pomlabs/video-downloader` and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

Runs bill the user's own Apify account at the prices in the table.

## Download videos

Private, deleted, login-only and unsupported links are not charged. Because YouTube is slow, send YouTube links one per call, and other platforms up to 10 per call.

Input for `call-actor` with `actor` `pomlabs/video-downloader`:

TikTok, Instagram, X, Facebook, Threads, Reddit, Vimeo and others.

```json
{"urls":["https://www.tiktok.com/@scout2015/video/6718335390845095173"],"quality":"1080"}
```

Input for `call-actor` with `actor` `pomlabs/video-downloader`:

YouTube, one link per call; here only the audio, as MP3.

```json
{"urls":["https://www.youtube.com/watch?v=jNQXAC9IVRw"],"audio":"only","audioFormat":"mp3"}
```

The dataset has one object per link. `fileUrl` is a signed link that opens without a token: download the file from it directly, and share it only with whoever should have the file.

## Input fields

| Field | Meaning |
| --- | --- |
| `urls` (required) | Array of public video links |
| `quality` | Best resolution up to this one: `best`, `2160`, `1440`, `1080` (default), `720`, `480`, `360`, `240`, `144`, `smallest` |
| `audio` | `video` (default, with sound), `none` (muted MP4) or `only` (just the sound) |
| `audioFormat` | With `audio: only`: `m4a` (default, the original track), `mp3` or `wav` |
| `clipStart`, `clipEnd` | Seconds or `mm:ss`. Downloads only that part. Works best on YouTube and X |
| `compatibleMp4` | `true` (default) prefers H.264 with AAC, which plays everywhere; conversion is charged per minute only when the platform has no H.264 version |
| `maxFileSizeMb` | Default 500. Bigger files are skipped and not charged. Lower it to bound the cost |

## Output fields worth keeping

`status` (`ok` or an error code), `platform`, `title`, `author`, `durationSeconds`, `uploadDate`, `viewCount`, `likeCount`, `commentCount`, `fileUrl`, `fileKey`, `fileSizeBytes`, `width`, `height`, `videoCodec`, `audioCodec`, `hasAudio`, `sha256`.

The file lives in the run's key-value store in the user's Apify account and follows that account's retention: tell the user to save it if they need it for long. The user is responsible for having the right to download and reuse the video.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Usually a YouTube link in a batch | Send that link alone and retry once |
| `run-failed` with status `TIMED-OUT` | The run did not finish inside the timeout, seen with YouTube mixed with other links | Send YouTube links one per call |
| Item with `status` other than `ok` | The video is private, deleted, needs login or the site is not supported | Report the item's `error` text for that link; it was not charged |

## Cost check before big batches

A short clip costs $0.005 ($0.015 on YouTube). A long video costs more: about `$0.004 x (size in MB / 10)` on top. Above 50 videos, or for any video longer than 30 minutes, tell the user the estimate and wait for a yes.
