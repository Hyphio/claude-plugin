# Hyphio plugin for Claude

Connect your AI to [Hyphio](https://hyphio.com), managed EmDash hosting on Cloudflare, and ask about your agency's sites: which ones need attention, backups, domains, uptime, usage and client reports.

- **Read only.** The server cannot change, delete or pay for anything.
- **Agency plan.** Sign in with your Hyphio account (Google) and choose which workspaces the AI may read. You can disconnect any time under Settings → AI connections.
- **Server:** `https://hyphio.com/app/mcp` (OAuth).

## Install

Claude Code:

```
claude mcp add --transport http hyphio https://hyphio.com/app/mcp
```

Other AI apps: add `https://hyphio.com/app/mcp` as a remote MCP server and sign in when asked.

## What is inside

- `.mcp.json`: the Hyphio MCP server.
- `skills/hyphio-agency-ops`: how to check on client sites with it.

Docs: https://hyphio.com/docs/ · Site: https://hyphio.com

MIT licence (this plugin's configuration only).
