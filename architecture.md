# Architecture

## System overview

Pressroom is a hosted platform with a web dashboard, a REST API, and an MCP server for headless access via Claude Code.

```
┌─────────────────────────────────────────────────────┐
│                   Web Dashboard                     │
│  Scout | Stories | Queue | Publish | Audit | Voice  │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│                 Pressroom Platform                    │
│                                                      │
│  ┌─────────┐  ┌──────────┐  ┌────────────────────┐  │
│  │ API     │  │ Engine   │  │ Skills             │  │
│  │         │→ │          │→ │ humanizer, seo_geo │  │
│  │         │  │          │  │ taste, custom...   │  │
│  └─────────┘  └────┬─────┘  └────────────────────┘  │
│                     │                                │
│  ┌──────────────────┴───────────────────────────┐    │
│  │              Data Layer                       │    │
│  │   Per-org isolated storage + DreamFactory     │    │
│  └───────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│                 External Services                    │
│  Claude API | GitHub | LinkedIn | HubSpot | RSS     │
└──────────────────────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│                  MCP Server                          │
│  57 tools — headless access for Claude Code          │
└──────────────────────────────────────────────────────┘
```

## Data model

### Core

| Concept | Purpose |
|---------|---------|
| Organizations | Multi-tenant workspaces — each org is isolated |
| Signals | Industry signals pulled from HN, Reddit, GitHub, RSS |
| Content | Generated content queue with status workflow |
| Stories | Editorial story containers (curated signals + angle) |
| Story signals | Signal-story relationships with editor notes |
| Briefs | Daily brief summarizing signals + editorial angle |
| Settings | Key-value org configuration |

### SIGINT pipeline

| Concept | Purpose |
|---------|---------|
| Sources | Global source library (Reddit, HN, RSS, X search, trends) |
| Org sources | Per-org source subscriptions |
| Raw signals | Crawled signals before relevance filtering |
| Org fingerprints | Per-org embedding vector for relevance scoring |

### Wire

| Concept | Purpose |
|---------|---------|
| Wire sources | Company-owned feeds (GitHub repos, blog RSS, changelog) |
| Wire signals | Signals from company's own channels |

### Supporting

| Concept | Purpose |
|---------|---------|
| Team members | Discovered team members with expertise tags |
| Blog posts | Scraped blog context for voice training |
| Company assets | Tracked digital assets (blog, docs, repos, social) |
| Audit results | SEO/README audit results |
| SEO PR runs | SEO PR pipeline run tracking |
| Email drafts | Composed email templates |
| AI visibility | Questions + citation results from ChatGPT/Perplexity/Claude |
| Competitor audits | Competitor SEO + citation scores |

## Content status workflow

```
generating → queued → approved → published
                  ↘ spiked
```

- **generating** — Claude is producing content
- **queued** — Ready for human review
- **approved** — Greenlit for publish
- **spiked** — Rejected (used as anti-pattern memory for future generation)
- **published** — Sent to destination platform

## Multi-tenancy

Each organization is fully isolated. Signals, content, settings, team members, and audit results are scoped per org. Account-level settings (API keys, OAuth credentials) are shared across orgs within the same account.

## Signal types

| Type | Source |
|------|--------|
| `github_release` | GitHub releases API |
| `github_commit` | GitHub commits API |
| `hackernews` | HN search API |
| `reddit` | Reddit scraping |
| `rss` | RSS feed parsing |
| `web_search` | Web search |
| `trend` | Trend discovery |
| `support` | Support ticket analysis |
| `performance` | Performance metrics |

## Content channels

| Channel | Output format |
|---------|--------------|
| `linkedin` | Professional post with hooks |
| `x_thread` | Thread-format short posts |
| `facebook` | Social post |
| `blog` | Long-form article with headers |
| `release_email` | Email template with subject line |
| `newsletter` | Newsletter digest format |
| `yt_script` | YouTube script with hook, sections, lower thirds |

## AI models

| Task | Model |
|------|-------|
| Content generation | Claude Sonnet |
| Humanization | Claude Sonnet |
| Relevance filtering | Claude Sonnet |
| SEO analysis | Claude Sonnet |
| Fast tasks (classification) | Claude Haiku |
| Embeddings (optional) | Voyage |

## Access methods

| Method | Best for |
|--------|----------|
| Web dashboard | Day-to-day content workflow, approvals, publishing |
| REST API | Custom integrations, automation, programmatic access |
| MCP server | Claude Code sessions, AI-driven content operations |
