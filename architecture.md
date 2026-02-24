# Architecture

## System overview

Pressroom is a FastAPI backend with a React SPA frontend, backed by SQLite (async via aiosqlite) with an optional DreamFactory data layer.

```
┌─────────────────────────────────────────────────────┐
│                   React SPA (Vite)                  │
│  Scout | Stories | Queue | Publish | Audit | Voice  │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP / SSE
┌──────────────────────┴──────────────────────────────┐
│               FastAPI Backend (main.py)              │
│                                                      │
│  ┌─────────┐  ┌──────────┐  ┌────────────────────┐  │
│  │ API     │  │ Services │  │ Skills (.md)       │  │
│  │ Routes  │→ │ Layer    │→ │ humanizer, seo_geo │  │
│  │ (37)    │  │          │  │ taste, custom...   │  │
│  └─────────┘  └────┬─────┘  └────────────────────┘  │
│                     │                                │
│  ┌──────────────────┴───────────────────────────┐    │
│  │          Data Layer (data_layer.py)           │    │
│  │   SQLite (default) | DreamFactory (optional)  │    │
│  └───────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│                 External Services                    │
│  Claude API | GitHub | LinkedIn | HubSpot | RSS     │
└──────────────────────────────────────────────────────┘
                       │
┌──────────────────────┴──────────────────────────────┐
│              MCP Server (pressroom-mcp)               │
│  57 tools — headless access for Claude Code          │
└──────────────────────────────────────────────────────┘
```

## Directory structure

```
pressroom-app/
├── main.py              # FastAPI app, route registration
├── config.py            # Pydantic settings from .env
├── database.py          # Async SQLite + migrations
├── models.py            # SQLAlchemy ORM (20+ tables)
├── api/                 # 37 route files
├── services/            # Business logic layer
├── skills/              # Claude prompt templates (.md)
├── frontend/            # React SPA (Vite)
└── pressroom.db         # SQLite database

pressroom-mcp/
├── server.py            # FastMCP server (57 tools)
├── test_server.py       # Test suite
└── requirements.txt     # mcp, httpx, python-dotenv
```

## Data model

### Core tables

| Table | Purpose |
|-------|---------|
| `organizations` | Multi-tenant org records |
| `signals` | Industry signals (HN, Reddit, GitHub, RSS) |
| `content` | Generated content queue with status workflow |
| `stories` | Editorial story containers (curated signals + angle) |
| `story_signals` | Join table: story-signal with editor notes |
| `briefs` | Daily brief summarizing signals + editorial angle |
| `settings` | Key-value org configuration |

### SIGINT pipeline tables

| Table | Purpose |
|-------|---------|
| `sources` | Global source library (Reddit, HN, RSS, X search, trends) |
| `org_sources` | Per-org source subscriptions |
| `raw_signals` | Crawled signals before relevance filtering |
| `org_fingerprints` | Per-org embedding vector for relevance scoring |

### Wire tables

| Table | Purpose |
|-------|---------|
| `wire_sources` | Company-owned feeds (GitHub repos, blog RSS, changelog) |
| `wire_signals` | Signals from company's own channels |

### Supporting tables

| Table | Purpose |
|-------|---------|
| `team_members` | Discovered team members with expertise tags |
| `blog_posts` | Scraped blog context for voice training |
| `company_assets` | Tracked digital assets (blog, docs, repos, social) |
| `audit_results` | SEO/README audit results |
| `seo_pr_runs` | SEO PR pipeline run tracking |
| `site_properties` | Domain-repo bonding for SEO workflows |
| `email_drafts` | Composed email templates |
| `token_usage` | Claude API usage tracking per org |
| `ai_visibility_questions` | Questions to ask LLMs for citation tracking |
| `ai_visibility_results` | Citation results from ChatGPT/Perplexity/Claude |
| `competitor_audits` | Competitor SEO + citation scores |

## Content status workflow

```
generating → queued → approved → published
                  ↘ spiked
```

- **generating** — Claude is producing content
- **queued** — Ready for human review
- **approved** — Greenlit for publish
- **spiked** — Rejected (used as anti-pattern memory)
- **published** — Sent to destination platform

## Multi-tenancy

All requests are scoped by the `X-Org-Id` header. Each org has isolated signals, content, settings, team members, and audit results.

Account-level settings (org_id=NULL) are shared across orgs: API keys, Claude model config, OAuth app credentials. Per-org settings override account-level where specified.

Cascading deletes: deleting an org removes all related records.

## Signal types

| Type | Source |
|------|--------|
| `github_release` | GitHub releases API |
| `github_commit` | GitHub commits API |
| `hackernews` | HN search API |
| `reddit` | Reddit web scraping |
| `rss` | FeedParser |
| `web_search` | WebFetch |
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

## Services layer

| Service | Responsibility |
|---------|---------------|
| `engine.py` | Claude content generation (voice + memory + intelligence) |
| `scout.py` | Multi-source signal scraping |
| `humanizer.py` | AI-tell removal and voice matching |
| `publisher.py` | Platform-specific publish routing |
| `seo_audit.py` | Technical SEO analysis |
| `seo_pipeline.py` | Full audit → fix → PR workflow |
| `data_layer.py` | Unified data access (SQLite or DreamFactory) |
| `scheduler.py` | Background auto-publish loop |
| `onboarding.py` | Domain crawl + profile synthesis |
| `embeddings.py` | Signal relevance scoring via cosine similarity |

## AI model usage

| Task | Model |
|------|-------|
| Content generation | Claude Sonnet (configurable) |
| Humanization | Claude Sonnet |
| Relevance filtering | Claude Sonnet |
| SEO analysis | Claude Sonnet |
| Fast tasks (classification) | Claude Haiku |
| Embeddings (optional) | Voyage |
