# Getting started

## Prerequisites

- Python 3.10+
- Node.js 18+ (for the frontend)
- An Anthropic API key (`ANTHROPIC_API_KEY`)

## Local setup

### 1. Clone and install

```bash
# Backend
cd pressroom-app
pip install -r requirements.txt

# Frontend
cd frontend
npm install
npm run build
```

### 2. Configure environment

Copy `.env.example` to `.env` and set your keys:

```bash
cp .env.example .env
```

Required:

```
ANTHROPIC_API_KEY=sk-ant-...
DATABASE_URL=sqlite+aiosqlite:///./pressroom.db
```

Optional integrations:

```
GITHUB_TOKEN=ghp_...
LINKEDIN_CLIENT_ID=...
LINKEDIN_CLIENT_SECRET=...
FACEBOOK_APP_ID=...
FACEBOOK_APP_SECRET=...
VOYAGE_API_KEY=...
DF_BASE_URL=http://localhost:8080
DF_API_KEY=...
```

Model configuration:

```
CLAUDE_MODEL=claude-sonnet-4-6
CLAUDE_MODEL_FAST=claude-haiku-4-5-20251001
```

### 3. Run

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Open `http://localhost:8000` in your browser.

### 4. Onboard your first org

1. Go to Settings and add your Anthropic API key
2. Create an organization with your company name and domain
3. Run the onboarding flow — Pressroom crawls your domain and synthesizes a company profile
4. Configure scout sources (HN keywords, subreddits, RSS feeds)
5. Run your first scout to pull signals

## Deploy to Fly.io

```bash
fly launch --name pressroomhq --region sea --no-deploy
fly volumes create pressroom_data --size 1 --region sea
fly secrets set ANTHROPIC_API_KEY=sk-ant-...
./scripts/fly-deploy.sh
```

## MCP server setup

See [MCP server setup](mcp/setup.md) for connecting Pressroom to Claude Code as an MCP server.

## First pipeline run

Once onboarded, run the full pipeline:

1. **Scout** — Pull signals from configured sources
2. **Generate** — Create content across channels (blog, LinkedIn, X, email, etc.)
3. **Review** — Approve, edit, or spike content in the queue
4. **Publish** — Push approved content to connected platforms

This can be done through the web UI or via the [MCP tools](mcp/tools.md).
