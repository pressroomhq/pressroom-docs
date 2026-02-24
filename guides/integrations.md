# Integrations

## GitHub

GitHub integration powers several features:

**Signal scouting** — Monitor repos for releases and commits:
```
# Scout config
scout_github_repos = "owner/repo1,owner/repo2"
```

**Wire sources** — Track your own repos:
```
POST /api/wire/sources
{"type": "github_release", "name": "My Repo Releases", "config": {"repo": "owner/repo"}}
```

**SEO PR pipeline** — Automatically open PRs with SEO fixes:
```
POST /api/seo-pr/run
{"repo_url": "https://github.com/owner/repo"}
```

**Team discovery** — Find team members from GitHub org membership:
```
POST /api/team/discover
```

**Webhooks** — Receive push events for real-time signal ingestion:
```
POST /api/webhook/github
```

**Setup:** Set `GITHUB_TOKEN` in environment or via settings.

## LinkedIn

Publish approved content directly to LinkedIn.

**OAuth setup:**
1. Create a LinkedIn app at developers.linkedin.com
2. Set `LINKEDIN_CLIENT_ID` and `LINKEDIN_CLIENT_SECRET`
3. Complete OAuth flow: `POST /api/linkedin/authorize`
4. Verify connection: `GET /api/linkedin/profile`

**Publishing:** When you publish content with channel `linkedin`, it posts to the connected LinkedIn profile.

## Facebook

Publish to Facebook pages.

**OAuth setup:**
1. Create a Facebook app at developers.facebook.com
2. Set `FACEBOOK_APP_ID` and `FACEBOOK_APP_SECRET`
3. Complete OAuth flow: `POST /api/facebook/authorize`

**Publishing:** Content with channel `facebook` posts to the connected page.

## HubSpot

Sync content to HubSpot CMS.

```
POST /api/hubspot/sync
```

Publishes blog content to HubSpot's content management system.

## Medium

Publish blog posts to Medium.

**Setup:** Configure Medium integration token in settings.

## Slack

Send content suggestions and notifications to Slack channels.

```
POST /api/slack/notify
```

Useful for alerting the team when new content is ready for review.

## DreamFactory

Optional backend data layer. When configured, Pressroom can read customer data from DreamFactory services (CRM, analytics, support) and use it as intelligence during content generation.

**Setup:**
```
DF_BASE_URL=http://localhost:8080
DF_API_KEY=your-key
```

**Service discovery:**
```
POST /api/onboard/df-classify
```

Introspects DreamFactory to discover and classify available data services.

**Dual-mode data layer:** When DreamFactory is available, the data layer routes through it. Otherwise falls back to SQLite.

## Connection status

Check all integrations at once:

```
GET /api/settings/status
```

Returns connection status for Claude, GitHub, LinkedIn, Facebook, HubSpot, DreamFactory, and other configured services.
