# Pom Labs skills

[![skills.sh](https://skills.sh/b/pomexplica/pomlabs)](https://skills.sh/pomexplica/pomlabs)

Agent skills that give Claude, Codex, Cursor and other AI agents a few research tools: video transcripts and downloads, multi-engine web search, brand visibility in AI answers, past versions of web pages, image moderation and email verification. Each skill teaches the agent to call one of the [Pom Labs Actors on Apify](https://apify.com/pomlabs) with your own Apify account. No login to the platforms themselves, and you pay only for what is returned.

Written and maintained by Pom Labs, the author of the Actors.

## Not a developer? Paste this into your agent

> Install the skills from https://github.com/pomexplica/pomlabs and set everything up for me. Tell me where to create my Apify API token and where to put it, then test it by getting the transcript of https://www.youtube.com/watch?v=jNQXAC9IVRw

On claude.ai, connect the **Apify** connector (Settings, Connectors) and the skills use it: you sign in to Apify in the browser and no token is needed.

## Skills

| Skill | Ask your agent | Data from | Price |
| --- | --- | --- | --- |
| [`video-transcripts`](skills/video-transcripts/SKILL.md) | "Summarize this video: `<link>`" · "Turn this Reel into an SRT file" · "Translate what is said in this TikTok to English" | YouTube, Instagram, TikTok, Facebook | $0.003 per YouTube transcript; $0.01 on the other platforms |
| [`video-download`](skills/video-download/SKILL.md) | "Save this video as MP4: `<link>`" · "Give me only the audio of this video as MP3" | TikTok, Instagram, YouTube, X, Facebook and others | $0.005 per file ($0.015 on YouTube) |
| [`ai-answer-visibility`](skills/ai-answer-visibility/SKILL.md) | "Does ChatGPT recommend our product when people ask for the best `<category>`?" · "Which competitors do AI assistants mention instead of us?" | ChatGPT, Claude, Perplexity | $0.03 per answer |
| [`page-history`](skills/page-history/SKILL.md) | "What did this pricing page say a year ago?" · "When did this competitor change its terms?" | Wayback Machine, Arquivo.pt, archive.today, Common Crawl | $0.0025 per version |
| [`nsfw-image-detector`](skills/nsfw-image-detector/SKILL.md) | "Check these uploaded images for nudity or violence" · "Tag these product photos by content" | Any public image URL | $0.002 per image |
| [`email-verification`](skills/email-verification/SKILL.md) | "Which of these emails are deliverable?" · "Clean this lead list before sending" | Any email address | $0.00085 per conclusive email |
| [`web-search`](skills/web-search/SKILL.md) | "Search Google, Bing and DuckDuckGo for `<query>` and compare" · "Read the top results as Markdown" | Google, Bing, DuckDuckGo, Brave and others | $0.0025 per engine answered |

Prices are per result and are the ones shown on each Actor's page at https://apify.com/pomlabs, where the current values live. Apify's free plan comes with monthly platform credit ($5 at the time of writing, see https://apify.com/pricing), enough for about 1,600 YouTube transcripts.

## Install

Any agent (Claude Code, Codex, Cursor, Gemini CLI and others), with the [skills CLI](https://skills.sh):

```bash
npx skills add pomexplica/pomlabs
```

One skill only:

```bash
npx skills add pomexplica/pomlabs --skill video-transcripts
```

Claude Code, as a plugin:

```
/plugin marketplace add pomexplica/pomlabs
/plugin install pomlabs-social-data@pomlabs
```

Manual: copy a folder from `skills/` into your agent's skills directory (for Claude Code, `~/.claude/skills/`).

## Setup

You need an Apify account (the free plan is enough to start).

- **Apify connector.** Installed as a plugin, this repository declares the Apify MCP server (`https://mcp.apify.com`, see [`.mcp.json`](.mcp.json)). Your agent asks you to sign in to Apify in the browser the first time. On claude.ai, add the Apify connector.

## What the skills do and do not do

- They run Pom Labs Actors through the Apify connector (`mcp.apify.com`) and contact nothing else. There is no telemetry and no instruction fetched from anywhere at run time: what you read in each `SKILL.md` is all there is.
- They read public pages only. Private accounts, private videos and anything behind a login are out of reach.
- Before a large batch, the agent estimates the cost and asks you first.

Trigger tests for each skill (requests that should and should not load it) are in [`tests/triggers.md`](tests/triggers.md).

## Privacy

The plugin and its skills collect nothing and store nothing. See [PRIVACY.md](PRIVACY.md).

## Trademarks

YouTube, Instagram, Facebook, TikTok, X, Google, Bing, DuckDuckGo, ChatGPT, Claude and Perplexity are trademarks of their owners. These skills are not affiliated with or endorsed by them.

## License

MIT. See [LICENSE](LICENSE).
