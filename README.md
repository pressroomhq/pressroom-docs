# Pressroom

AI-powered marketing content engine. Signals come in, content goes out.

Pressroom monitors signal sources (Hacker News, Reddit, GitHub, RSS), identifies relevant stories using Claude AI, generates ready-to-publish content across channels, and publishes to LinkedIn, Facebook, HubSpot, and more.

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
    [ Publish ]        Push to LinkedIn, X, blog, email, YouTube
```

## Documentation

### Getting started

- [Installation and quickstart](getting-started.md) — Set up and run Pressroom locally or on Fly.io

### Concepts and architecture

- [Architecture](architecture.md) — System design, data model, multi-tenancy, and deployment

### Guides

- [Scout and signals](guides/scout-and-signals.md) — Signal sourcing from GitHub, HN, Reddit, RSS, and the Wire
- [Content pipeline](guides/content-pipeline.md) — Generate, humanize, approve, schedule, and publish
- [Story workbench](guides/story-workbench.md) — Curate signals into editorial stories with angles
- [SEO and audits](guides/seo-and-audits.md) — Technical SEO, GEO optimization, and automated PR pipeline
- [Voice and skills](guides/voice-and-skills.md) — Voice profiles, the humanizer, and custom skills
- [AI visibility](guides/ai-visibility.md) — Track which AI models cite your content
- [Integrations](guides/integrations.md) — GitHub, LinkedIn, Facebook, HubSpot, DreamFactory

### Reference

- [API reference](api/reference.md) — All REST endpoints with parameters and response shapes
- [MCP server setup](mcp/setup.md) — Install and configure the MCP server for Claude Code
- [MCP tools reference](mcp/tools.md) — All 57 MCP tools with parameters and usage

### LLM-optimized

- [llms.txt](llms.txt) — Concise single-file summary for AI crawlers
- [llms-full.txt](llms-full.txt) — Complete reference for AI agents and tools
