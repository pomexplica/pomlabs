---
name: "professional-profiles"
description: "Gets the public LinkedIn profile of people as JSON - headline, current position and company, location, about, work experience with dates, education, languages, follower count and the similar profiles LinkedIn shows. Use when the user gives a linkedin.com/in link or a LinkedIn username and wants a person's background, current role or career history, wants to enrich a list of leads, candidates or speakers, or wants similar people to a given profile. Runs on Apify through the Apify connector in the user's own Apify account; pay per profile, no LinkedIn login or cookies."
license: MIT
---

# Professional profiles (LinkedIn)

One Apify Actor by Pom Labs returns what a logged-out visitor sees on a LinkedIn profile page. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~linkedin-profile-scraper` |
| Price | $0.002 per profile ($2 per 1,000). Profiles not found or refused are not charged |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser. No LinkedIn account or cookie is used |
| Typical time | 3 to 10 s per profile |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/linkedin-profile-scraper if they matter to the user.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (the plugin version of this skill declares the connector `https://mcp.apify.com`, and Apify is also in Claude's connector directory), call `call-actor` with `actor` set to `pomlabs/linkedin-profile-scraper` and `input` set to the same JSON shown in the examples below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`. The user signs in to Apify once in the browser, and no token is handled here.

Runs bill the user's own Apify account at the prices in the table.

## Get profiles

The input is the profile URL or the username (the part after `/in/`). A person's name alone is not enough: if the user gives only a name, find the LinkedIn URL first (web search) and confirm it is the right person. Keep each call to 25 profiles or fewer.

Input for `call-actor` with `actor` `pomlabs/linkedin-profile-scraper`:

```json
{"profiles":["https://www.linkedin.com/in/satyanadella"],"includeSimilarProfiles":true}
```

The dataset has one object per profile.

## Input fields

| Field | Meaning |
| --- | --- |
| `profiles` | Array of profile URLs (`linkedin.com/in/...`) or usernames |
| `includeSimilarProfiles` | `true` (default) adds the similar profiles LinkedIn shows next to each one. Set `false` for plain enrichment to save tokens |

## Output fields worth keeping

`status` (`ok` or an error code), `name`, `headline`, `location`, `countryCode`, `about`, `currentPosition`, `currentCompany`, `followers`, `connections` (LinkedIn's text, e.g. `500+`), `linkedinUrl`, `experience` (each with `title`, `company`, `companyUrl`, `startDate`, `endDate`, `duration`, `location`), `education` (`school`, `degree`, `startDate`, `endDate`), `languages`, `websites`, `similarProfiles` (`name`, `headline`, `location`, `url`).

`fullExperienceVisible: false` means LinkedIn showed only part of the work history to logged-out visitors: say so instead of presenting the list as complete. Only what the person made public is returned; there are no emails or phone numbers.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Split into smaller batches and retry once |
| Item with `status` other than `ok` | No profile under that username, or LinkedIn refused to show it without login | Check the username against the real URL and report the item's `error` text; profiles not found are not charged |
| A different person than expected | The username was guessed from a name | Find the exact profile URL and run again |

## Cost check before big batches

Cost is `profiles x $0.002`. Above 2,500 profiles ($5), tell the user the estimate and wait for a yes.
