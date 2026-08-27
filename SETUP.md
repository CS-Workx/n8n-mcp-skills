# Setup

These skills talk to n8n in two ways:

1. **n8n-mcp server** — an MCP server (run locally via `npx`) that provides node
   documentation, 2,700+ workflow templates, and workflow validation. It can also manage
   workflows on your instance when given an API key.
2. **n8n REST API** — your instance's own `/api/v1/` endpoints, used for listing,
   deploying, and inspecting workflows and executions.

## 1. Get your n8n API key

In your n8n instance: **Settings → n8n API → Create an API key**. Copy the key and note
your instance base URL (for example `https://n8n.example.com`).

Keep this key secret. Never commit it to a repository.

## 2. Configure the n8n-mcp server

The [n8n-mcp](https://www.npmjs.com/package/n8n-mcp) server runs over stdio via `npx`.
Add it to your assistant's MCP configuration using the standard `mcpServers` shape:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["-y", "n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "https://your-n8n-instance.example.com",
        "N8N_API_KEY": "your-n8n-api-key"
      }
    }
  }
}
```

- `N8N_API_URL` and `N8N_API_KEY` are optional. Without them, node docs, template search,
  and validation still work — you just can't manage workflows on your instance through the
  MCP server.
- Node discovery, template search, and validation need **no API key**.

### Where the config file lives

| Assistant | Config location |
|-----------|-----------------|
| **Claude Desktop** | `claude_desktop_config.json` — macOS: `~/Library/Application Support/Claude/`, Windows: `%APPDATA%\Claude\` |
| **Claude Code** | Run `claude mcp add`, or edit `~/.claude.json` / project `.mcp.json` |
| **Codex** | Add the server under `mcp_servers` in `~/.codex/config.toml` |
| **ChatGPT Desktop** | Add the server via **Settings → Connectors / MCP** (where available) |

Refer to your assistant's own MCP documentation for the exact steps — the server command
and environment variables above stay the same across all of them.

## 3. (Optional) Hosted n8n-mcp

If running the server locally is slow or unavailable, a hosted version exists that exposes
the same tools over a remote MCP endpoint with bearer-token auth. Point your assistant at
the hosted URL instead of the `npx` command and supply the token it issues. The skills work
identically either way.

## 4. Verify

Ask your assistant to run a quick check, for example:

- "Search n8n nodes for `webhook`" (exercises node discovery — no API key needed)
- "List my n8n workflows" (exercises the REST API — needs URL + key)

If both respond, you're ready. Load `skills/n8n-course/SKILL.md` for an orientation.
