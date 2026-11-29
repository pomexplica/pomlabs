---
name: "glassdoor-reviews"
description: "Gets Glassdoor data as JSON without login - employee reviews in every language (not only English), company profile and ratings, interviews, salaries, benefits, open jobs, offices, Community posts, company contacts and an AI pain-point report whose quotes are checked against the reviews. Also job search with every filter, company search, salary benchmark and side-by-side company comparison. Use when the user asks what employees say about a company, wants employer ratings, interview questions, pay for a job title, jobs on Glassdoor, or to compare employers or track new reviews. Runs on Apify through the Apify connector in the user's own Apify account; pay per item delivered."
license: MIT
---

# Glassdoor reviews, jobs and salaries

One Apify Actor by Pom Labs reads public Glassdoor pages. This skill is written and maintained by Pom Labs, the author of the Actor.

## Quick reference

| | |
| --- | --- |
| Actor | `pomlabs~glassdoor-reviews-scraper` |
| Price | $0.04 per 1,000 reviews, interviews, salary rows or benefit reviews; $0.0009 per company row; $0.10 per 1,000 jobs; $0.0043 per Community bowl, post or comment; $0.045 per AI pain-point analysis (one per company, only when delivered); $0.0009 per company with contacts found. Free Apify plan prices, less on paid plans. Unknown companies and blocked requests are free |
| Auth | Apify connector (`https://mcp.apify.com`); the user signs in to Apify once in the browser |
| Typical time | The AI analysis adds about 15 s per company (`aiSpeed: "best"`) or 7 s (`"fast"`) |

Prices are the ones on the Actor's page; check https://apify.com/pomlabs/glassdoor-reviews-scraper if they matter to the user. 100 reviews of one company with the AI analysis cost about $0.05.

## How to run it

If the Apify tools `call-actor` and `get-dataset-items` are available (Apify is in Claude's connector directory, `https://mcp.apify.com`), call `call-actor` with `actor` set to `pomlabs/glassdoor-reviews-scraper` and `input` set to the same JSON shown below. `call-actor` waits up to 45 s (`waitSecs`); if it answers with `status` `RUNNING`, call `get-actor-run` with the `runId` until the status is `SUCCEEDED`. Then call `get-dataset-items` with the dataset id found at `storages.datasets.default.id`. To cap what a run can cost, pass `callOptions` with `maxTotalChargeUsd`.

Runs bill the user's own Apify account at the prices in the table.

## Reviews and ratings of a company

Input for `call-actor` with `actor` `pomlabs/glassdoor-reviews-scraper`:

```json
{"companies":["Nubank"],"include":["reviews","ratings"],"maxReviews":50}
```

With the review digest and the AI pain-point report (in English, whatever the language of the reviews):

Input for `call-actor` with `actor` `pomlabs/glassdoor-reviews-scraper`:

```json
{"companies":["Nubank"],"include":["reviews","ratings","insights","aiAnalysis"],"maxReviews":200,"aiLanguage":"en"}
```

Jobs:

Input for `call-actor` with `actor` `pomlabs/glassdoor-reviews-scraper`:

```json
{"mode":"jobs","keywords":["data analyst"],"location":"London","daysOld":"7","workplace":"hybrid","maxJobs":20}
```

Compare companies, with the pay of one job title at each:

Input for `call-actor` with `actor` `pomlabs/glassdoor-reviews-scraper`:

```json
{"mode":"compare","companies":["Nubank","Itaú Unibanco","Banco Inter"],"jobTitle":"Software Engineer"}
```

The response is a JSON array; each row has `type` (`company`, `review`, `interview`, `salary`, `job`, `aiAnalysis`, ...) and `status`.

## Modes (`mode`)

| Mode | What you get |
| --- | --- |
| `companies` (default) | A company row, then the sections in `include` |
| `jobs` | Jobs for `keywords` (or Glassdoor search links) and `location`, or the status of `jobIds` (`stillOpen`) |
| `community` | Bowls (`consulting`), Community post links, or the posts about each company |
| `searchCompanies` | Companies in the directory for `searchKeyword` and `location` |
| `salaryBenchmark` | Pay p10 to p90 for each of `jobTitles` in each of `salaryLocations` |
| `compare` | The `companies` side by side, plus the salary of `jobTitle` at each |

## Main input fields

| Field | Meaning |
| --- | --- |
| `companies` | Name (`Nubank`), Glassdoor link or employer id (`827975`); up to 10 |
| `include` | `reviews`, `ratings`, `interviews`, `salaries`, `benefits`, `benefitReviews`, `jobs`, `locations`, `photos`, `community`, `contacts`, `culture`, `insights` (review digest), `aiAnalysis` |
| `maxReviews` | 1 to 5,000 (default 100) |
| `reviewLanguage` | `auto` (language with the most reviews), `all`, or one language. Glassdoor itself shows only English by default |
| `sort`, `rating`, `reviewsSince`, `query`, `reviewKeywords`, `employmentStatus` | Review order and filters |
| `jobTitle`, `location` | Reviews, interviews and salaries for one job title or place |
| `onlyNewReviews` | Only reviews new since the last run with this on, per company (schedule it to monitor) |
| `maxInterviews`, `maxSalaries`, `maxBenefitReviews`, `maxJobs`, `maxPhotos` | Caps per section |
| `aiLanguage`, `aiSpeed` | Language of the AI report; `best` or `fast` |
| `keywords`, `jobIds`, `daysOld`, `jobType`, `seniority`, `workplace`, `easyApplyOnly`, `minSalary`, `maxSalary`, `minRating`, `companySize`, `industry`, `radius`, `sortBy`, `matchTitle`, `excludeCompanies`, `postedBy`, `deepSearch`, `resumeKeywords`, `salaryBenchmark` | Job search and its filters |
| `maxItems` | One cap for reviews, interviews, salaries, benefit reviews and jobs |

## Output fields worth keeping

Review: `id`, `link`, `title`, `pros`, `cons`, advice, `rating` and sub-ratings, `date`, `job_title`, `location`, employment status, `recommends_company`, CEO opinion, business outlook, helpful votes, employer reply, `language`.

Company row: profile (website, size, revenue, industry, headquarters, CEO), overall and category ratings with the distribution by star, CEO approval, recommend to a friend, reviews available per language.

AI analysis: `summary`, `complaintThemes` (theme, severity 1-5, `reviewsMentioning`, `trend`, evidence quotes with `reviewId`, `reviewLink` and `verified`), `strengths`, `attritionSignals`, `quickWins`, `riskScore`, `reviewsAnalyzed`. Cite only quotes with `verified: true`.

## When something fails

| What you see | Meaning | What to do |
| --- | --- | --- |
| The connector asks to sign in | Not signed in to Apify | Ask the user to sign in to Apify in the browser |
| HTTP 402 or a message about usage limits | The Apify account is out of credit | Tell the user; do not retry |
| HTTP 408, or the call runs past 280 s | Batch too large for a sync call | Fewer companies or a smaller `maxReviews`, and retry once |
| A row with `status` other than `ok` | Unknown company, blocked request or job not found (free) | Check the name or use the Glassdoor link or id |
| Only English reviews | `reviewLanguage` was set to English | Use `auto` or `all` |

## Cost check before big batches

Cost is about `reviews x $0.00004` plus `$0.0009` per company, plus `$0.045` per company with `aiAnalysis` and `$0.0043` per Community item. Community and AI analysis are the expensive parts: above $2 estimated, tell the user the estimate and wait for a yes.
