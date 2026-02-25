# Pressroom

AI-powered marketing content engine. Signals come in, content goes out.

Pressroom monitors signal sources (Hacker News, Reddit, GitHub, RSS, Google Search Console), identifies relevant stories using Claude AI, generates ready-to-publish content across channels, and publishes to LinkedIn, Dev.to, Medium, Facebook, HubSpot, YouTube, and more.

## How it works

```
Sources (HN, Reddit, GitHub, RSS)
        |
    [ Scout ]         Pull signals, filter for relevance
        |
    [ Stories ]        Curate signals into editorial stories
        |
    [ Generate ]       Brief + multi-channel content + humanizer
        |
    [ Queue ]          Review, edit, approve, or spike
        |
    [ Publish ]        Push to LinkedIn, X, Dev.to, blog, Medium, email, YouTube
```

## Documentation

### Getting started

- [Getting started](getting-started.md) — Sign up, onboard your company, and run your first pipeline

### Concepts and architecture

- [Architecture](architecture.md) — System design, data model, and how it all fits together

### Guides

- [Scout and signals](guides/scout-and-signals.md) — Signal sourcing from GitHub, HN, Reddit, RSS, and the Wire
- [Content pipeline](guides/content-pipeline.md) — Generate, humanize, approve, schedule, and publish
- [Story workbench](guides/story-workbench.md) — Curate signals into editorial stories with angles
- [SEO and audits](guides/seo-and-audits.md) — Technical SEO, GEO optimization, and automated PR pipeline
- [Voice and skills](guides/voice-and-skills.md) — Voice profiles, the humanizer, and custom skills
- [AI visibility](guides/ai-visibility.md) — Track which AI models cite your content
- [Integrations](guides/integrations.md) — GitHub, LinkedIn, Facebook, HubSpot, DreamFactory
- [Video studio](guides/video-studio.md) — YouTube scripts, Remotion rendering, video upload
- [GSC integration](guides/gsc-integration.md) — Google Search Console analytics and URL inspection
- [Blog and publishing](guides/blog-and-publishing.md) — Blog scraping, Medium, Slack, multi-channel publishing

### Reference

- [API reference](api/reference.md) — All REST endpoints with parameters and response shapes
- [MCP server setup](mcp/setup.md) — Connect Pressroom to Claude Code via MCP
- [MCP tools reference](mcp/tools.md) — All ~100 MCP tools with parameters and usage

### LLM-optimized

- [llms.txt](llms.txt) — Concise single-file summary for AI crawlers
- [llms-full.txt](llms-full.txt) — Complete reference for AI agents and tools
