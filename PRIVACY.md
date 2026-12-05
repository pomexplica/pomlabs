# Privacy

Last updated: 29 November 2026.

This repository holds agent skills (text instructions) and a plugin manifest published by Trawlyard. It contains no program that runs on its own.

## What the skills and the plugin collect

The skills and the plugin themselves collect nothing: no telemetry, no analytics, and nothing from your prompts or your files. What the Trawlyard Actors keep when they run is described below.

## What happens when a skill is used

Your agent starts a Trawlyard Actor on Apify, through the Apify connector (`mcp.apify.com`) or the Apify API (`api.apify.com`), with your own Apify account. What is sent is the input shown in each `SKILL.md`: the links, usernames, company pages, subreddits or search words you asked about, and the options of the run.

- The run, its input and its results are stored in your Apify account, under Apify's retention rules and privacy policy: https://apify.com/privacy-policy
- As the author of the Actors, Trawlyard sees through Apify the aggregate usage and billing figures of each Actor. Trawlyard does not receive your Apify token.
- Each run of a Trawlyard Actor sends Trawlyard usage counts of the same kind (mode, which options were used but never their values, result and error class, paying plan or not) and a keyed one-way hash of your Apify user id, kept for 90 days. No URL, title, file or input value is sent. When an Actor uses the Trawlyard Data API to do its work, that API's rules apply: the parameters of a failed request are kept for 7 days to fix the robot, and a copy of the last good answer for 3 days.
- The full policy, with every provider and retention period: https://pom-data-api.pomlabs.workers.dev/privacy
- The Actors read public pages only. Results can include personal data that people made public, such as the author name of a comment or the owner of a profile. You decide what to do with it, and the data protection law that applies to you applies to that use.

## Contact

Open an issue at https://github.com/pomexplica/pomlabs/issues.
