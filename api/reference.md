# API reference

Base URL: `https://app.pressroom.com`

## Authentication

All API requests require a bearer token in the `Authorization` header:

```
Authorization: Bearer pr_your_token_here
```

Create API tokens in **Settings > API Tokens** in the Pressroom dashboard. Tokens are scoped to your organization — a valid token authenticates the request and sets the org context automatically.

If no token is provided, you'll receive a `401 Unauthorized` response.

## Organizations

### List organizations

```
GET /api/orgs
```

Returns: `[{id, name, domain, created_at}]`

### Create organization

```
POST /api/orgs
{
  "name": "Acme Inc",
  "domain": "acme.com"
}
```

### Get organization

```
GET /api/orgs/{org_id}
```

### Delete organization

```
DELETE /api/orgs/{org_id}
```

Cascading delete — removes all signals, content, settings, team, and audit data.

---

## Pipeline

### Scout

```
POST /api/pipeline/scout
```

Query params:
- `since_hours` (int, default 24) — How far back to look

Response:
```json
{
  "signals_raw": 45,
  "signals_relevant": 12,
  "signals_saved": 10,
  "signals_skipped_dupes": 2,
  "signals": [{...}]
}
```

### Generate

```
POST /api/pipeline/generate
```

Body:
```json
{
  "channels": ["linkedin", "blog", "x_thread"]
}
```

Response:
```json
{
  "items": [
    {"id": 1, "channel": "linkedin", "headline": "..."},
    {"id": 2, "channel": "blog", "headline": "..."}
  ]
}
```

### Regenerate

```
POST /api/pipeline/regenerate
```

Body: `{"content_id": 42, "channel": "linkedin"}`

---

## Signals

### List signals

```
GET /api/signals
```

Query params:
- `limit` (int, default 50)

Response: `[{id, type, source, title, url, summary, prioritized, created_at}]`

---

## Content

### List content

```
GET /api/content
```

Query params:
- `status` (str) — "queued", "approved", "published", "spiked", or empty for all
- `limit` (int, default 50)

### Get content

```
GET /api/content/{content_id}
```

Returns full content including body text.

### Update content

```
PATCH /api/content/{content_id}
```

Body (all fields optional):
```json
{
  "status": "approved",
  "headline": "New headline",
  "body": "Updated body text"
}
```

### Humanize content

```
PATCH /api/content/{content_id}/humanize
```

Runs the humanizer skill on the content body.

### Schedule content

```
POST /api/content/{content_id}/schedule
```

Body: `{"publish_at": "2025-01-15T09:00:00Z"}`

### Delete (spike) content

```
DELETE /api/content/{content_id}
```

---

## Stories

### List stories

```
GET /api/stories
```

Query params:
- `limit` (int, default 20)

### Create story

```
POST /api/stories
```

Body:
```json
{
  "title": "Story headline",
  "angle": "Editorial angle",
  "editorial_notes": "Context for generation",
  "signal_ids": [12, 15, 23]
}
```

### Get story

```
GET /api/stories/{story_id}
```

Returns story with all attached signals and editor notes.

### Update story

```
PUT /api/stories/{story_id}
```

Body: `{title?, angle?, editorial_notes?}`

### Delete story

```
DELETE /api/stories/{story_id}
```

### Add signal to story

```
POST /api/stories/{story_id}/signals
```

Body: `{"signal_id": 28, "editor_notes": "Use as evidence"}`

### Remove signal from story

```
DELETE /api/stories/{story_id}/signals/{story_signal_id}
```

### Update signal notes

```
PUT /api/stories/{story_id}/signals/{story_signal_id}
```

Body: `{"editor_notes": "Updated notes"}`

### Generate from story

```
POST /api/stories/{story_id}/generate
```

Body:
```json
{
  "channels": ["linkedin", "blog"],
  "team_member_id": 5
}
```

Response: `{"story_id": 1, "generated": 2, "content": [{...}]}`

### Discover signals

```
POST /api/stories/{story_id}/discover
```

Body: `{"mode": "web"}`

---

## Sources (SIGINT)

### List sources

```
GET /api/sources
```

Query params:
- `type` (str) — "reddit", "hackernews", "rss", "x_search", "trend"
- `active_only` (bool, default true)

### Create source

```
POST /api/sources
```

Body:
```json
{
  "type": "reddit",
  "name": "r/programming",
  "config": {"subreddit": "programming"},
  "category_tags": ["tech", "development"],
  "fetch_interval_hours": 6
}
```

### Update source

```
PATCH /api/sources/{source_id}
```

### Delete source

```
DELETE /api/sources/{source_id}
```

### Source subscriptions

```
GET /api/sources/subscriptions
POST /api/sources/subscriptions        — {"source_id": 5, "enabled": true}
POST /api/sources/subscriptions/bulk   — {"source_ids": [1, 2, 3]}
```

### Sweep sources

```
POST /api/sources/sweep
```

Body: `{"source_ids": [1, 2, 3]}` (optional — sweeps all if empty)

### SIGINT feed

```
GET /api/sources/feed
```

Query params:
- `limit` (int, default 40)
- `min_score` (float, optional)

Returns relevance-scored signals.

### Fingerprint

```
POST /api/sources/fingerprint/rebuild
GET /api/sources/fingerprint
```

### Recommended sources

```
GET /api/sources/recommended
```

### Seed defaults

```
POST /api/sources/seed
```

---

## Wire

### List wire sources

```
GET /api/wire/sources
```

### Create wire source

```
POST /api/wire/sources
```

Body:
```json
{
  "type": "github_release",
  "name": "My Repo Releases",
  "config": {"repo": "owner/repo"}
}
```

### Update wire source

```
PATCH /api/wire/sources/{source_id}
```

### Delete wire source

```
DELETE /api/wire/sources/{source_id}
```

### Fetch wire signals

```
POST /api/wire/fetch
```

Body: `{"wire_source_id": 5}` (optional — fetches all if empty)

### List wire signals

```
GET /api/wire/signals
```

Query params:
- `limit` (int, default 40)
- `type` (str, optional)

---

## Settings

### Get all settings

```
GET /api/settings
```

Returns all settings with sensitive values masked.

### Get single setting (unmasked)

```
GET /api/settings/raw/{key}
```

### Update settings

```
PUT /api/settings
```

Body: `{"settings": {"key1": "value1", "key2": "value2"}}`

### Connection status

```
GET /api/settings/status
```

Returns connection status for all services.

### API keys

```
GET /api/settings/api-keys
POST /api/settings/api-keys     — {"label": "My Key", "key_value": "sk-..."}
PUT /api/settings/api-keys/{id} — {"label": "Updated Label"}
DELETE /api/settings/api-keys/{id}
```

---

## Publishing

### Publish approved content

```
POST /api/publish
```

Response: `{"published": 3, "errors": 0, "results": [{channel, status}]}`

### LinkedIn OAuth

```
POST /api/linkedin/authorize
GET /api/linkedin/profile
```

### Facebook OAuth

```
POST /api/facebook/authorize
```

---

## SEO Audit

### Run audit

```
POST /api/audit/seo
```

Body: `{"domain": "example.com"}`

Query params:
- `deep` (bool, default true) — Enable Claude-powered analysis

### README audit

```
POST /api/audit/readme
```

Body: `{"repo": "owner/repo"}`

### Audit history

```
GET /api/audit/history
```

Query params:
- `audit_type` (str) — "seo" or "readme"
- `limit` (int, default 20)

### Scoreboard

```
GET /api/scoreboard
```

Returns all orgs ranked by SEO score, AI citability, content activity.

---

## SEO PR Pipeline

### Start run

```
POST /api/seo-pr/run
```

Body:
```json
{
  "repo_url": "https://github.com/owner/repo",
  "domain": "example.com",
  "base_branch": "main"
}
```

### List runs

```
GET /api/seo-pr/runs
```

### Get run status

```
GET /api/seo-pr/runs/{run_id}
```

### Get run plan

```
GET /api/seo-pr/runs/{run_id}/plan
```

### Delete run

```
DELETE /api/seo-pr/runs/{run_id}
```

---

## Competitive Intelligence

### Scan competitors

```
POST /api/competitive/scan
```

Body: `{"competitor_urls": ["https://competitor1.com", "https://competitor2.com"]}`

### Get results

```
GET /api/competitive/{org_id}
```

---

## AI Visibility

### Scan

```
POST /api/ai-visibility/scan
```

### Results

```
GET /api/ai-visibility/{org_id}
```

### Manage questions

```
GET /api/ai-visibility/{org_id}/questions
PUT /api/ai-visibility/{org_id}/questions
```

Body: `{"questions": ["What is the best CI/CD tool?", "How to implement GitOps?"]}`

---

## Analytics

### Dashboard

```
GET /api/analytics/dashboard
```

Response:
```json
{
  "signals": {"total": 150, "today": 12, "week": 45},
  "content": {"queued": 5, "approved": 3, "published": 20, "spiked": 8},
  "approval_rate": 0.71,
  "top_signals": [{...}],
  "top_spiked": [{...}]
}
```

---

## YouTube

### Generate script

```
POST /api/youtube/generate
```

Body: `{"content_id": 42}` or `{"brief": "Topic description"}`

### List scripts

```
GET /api/youtube/scripts
```

### Export as Remotion JSON

```
GET /api/youtube/scripts/{script_id}/export
```

---

## Onboarding

### Crawl domain

```
POST /api/onboard/crawl
```

Body: `{"domain": "example.com"}`

### Synthesize profile

```
POST /api/onboard/profile
```

Body: `{"crawl_data": {...}, "domain": "example.com", "extra_context": ""}`

### Classify DreamFactory services

```
POST /api/onboard/df-classify
```

### Apply profile

```
POST /api/onboard/apply
```

Body: `{"profile": {...}, "service_map": {...}, "crawl_pages": {...}}`

### Check status

```
GET /api/onboard/status
```

Response: `{complete, has_company, has_voice, has_df, has_service_map, company_name, industry, org_id}`

---

## Team

### List members

```
GET /api/team
```

### Add member

```
POST /api/team
```

Body:
```json
{
  "name": "Jane Smith",
  "title": "VP Engineering",
  "bio": "...",
  "email": "jane@example.com",
  "linkedin_url": "...",
  "expertise_tags": ["backend", "devops"]
}
```

### Update member

```
PUT /api/team/{member_id}
```

### Delete member

```
DELETE /api/team/{member_id}
```

### Discover team

```
POST /api/team/discover
```

Auto-discovers members from GitHub org and company pages.

---

## Email

### Compose draft

```
POST /api/email/drafts/compose
```

Body: `{"content_id": 42}`

### List drafts

```
GET /api/email/drafts
```

Query params:
- `status` (str, optional)
- `limit` (int, default 20)

### Get draft

```
GET /api/email/drafts/{draft_id}
```

### Update draft

```
PUT /api/email/drafts/{draft_id}
```

Body: `{subject?, html_body?, text_body?, recipients?, status?}`

### Delete draft

```
DELETE /api/email/drafts/{draft_id}
```

### Preview (HTML)

```
GET /api/email/drafts/{draft_id}/preview
```

Returns rendered HTML.

---

## Assets

### List assets

```
GET /api/assets
```

Query params:
- `type` (str, optional)

### Add asset

```
POST /api/assets
```

Body: `{"asset_type": "blog", "url": "https://blog.example.com", "label": "Company Blog", "description": ""}`

### Update asset

```
PUT /api/assets/{asset_id}
```

### Delete asset

```
DELETE /api/assets/{asset_id}
```

### Sync GitHub orgs

```
POST /api/assets/github/sync-orgs
```

---

## Skills

### List skills

```
GET /api/skills
```

### Read skill

```
GET /api/skills/{name}
```

### Update skill

```
PUT /api/skills/{name}
```

Body: `{"content": "# Skill prompt..."}`

### Create skill

```
POST /api/skills
```

Body: `{"name": "my_skill", "content": "# My Skill\n..."}`

### Delete skill

```
DELETE /api/skills/{name}
```

Core skills (humanizer, seo_geo) are protected from deletion.

### Invoke skill

```
POST /api/skills/invoke/{name}
```

Body: `{"text": "Text to process"}`

---

## Webhooks

### GitHub webhook

```
POST /api/webhook/github
```

Handles push, release, and other GitHub events.

---

## Other

```
POST /api/slack/notify    — Send Slack notification
POST /api/hubspot/sync    — Sync to HubSpot
GET /api/usage            — Token usage tracking
GET /api/log              — Activity log
```
