# MCP server setup

The Pressroom MCP server exposes the full Pressroom pipeline as 57 tools for Claude Code or any MCP-compatible client.

## Prerequisites

- Python 3.10+
- A running Pressroom backend (`http://localhost:8000` by default)

## Installation

```bash
cd pressroom-mcp
./install.sh
```

Or manually:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

## Configuration

Edit `.env`:

```
PRESSROOM_URL=http://localhost:8000
```

## Connect to Claude Code

Add to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "pressroom": {
      "command": "/path/to/pressroom-mcp/venv/bin/python",
      "args": ["/path/to/pressroom-mcp/server.py"],
      "env": {
        "PRESSROOM_URL": "http://localhost:8000"
      }
    }
  }
}
```

## Run standalone

```bash
source venv/bin/activate
python server.py
```

## Test

With the Pressroom backend running:

```bash
python test_server.py
```

Tests all 57 tools against the live API.

## Architecture

The MCP server is a thin HTTP client layer over the Pressroom REST API:

```
Claude Code → MCP Protocol → pressroom-mcp/server.py → HTTP → pressroom-app API
```

- Uses `httpx.AsyncClient` with 120-second timeout
- Org context passed via `X-Org-Id` header
- All tools return formatted strings (not raw JSON)
- Error handling returns descriptive messages

## Dependencies

- `mcp` — Model Context Protocol library (FastMCP)
- `httpx` — Async HTTP client
- `python-dotenv` — Environment configuration
