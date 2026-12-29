# Rabt MCP server

Connect your AI agent to [Rabt](https://rabt.systems) (نظام ربط), the customer service platform that brings WhatsApp, Instagram, Facebook, X, TikTok, email, calls and website chat into one inbox of tickets.

With Rabt connected, your agent can read and search tickets, contacts and companies, reply on the ticket's channel or add internal notes, assign, move and close tickets, and manage contacts, team chat and saved replies. Every action runs as you, within your permissions, and appears in your organization's audit log.

- **Server URL:** `https://api.rabt.systems/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with PKCE. You sign in with your Rabt account; no API key is needed.
- **Requires:** a Rabt account ([rabt.systems](https://rabt.systems)).

This repository holds connection files only. The server itself is hosted by Rabt.

## Connect

### Claude (claude.ai, Claude Desktop)

Settings › Connectors › Add custom connector, and paste `https://api.rabt.systems/mcp`.

### Claude Code

```bash
claude mcp add --transport http rabt https://api.rabt.systems/mcp
```

### ChatGPT

Settings › Apps › Advanced settings › Developer mode, then create an app with the URL `https://api.rabt.systems/mcp`.

### Gemini CLI

```bash
gemini extensions install https://github.com/rabt-systems/rabt-mcp
```

Then run `/mcp auth rabt` to sign in.

### Cursor, VS Code, Windsurf and other MCP clients

Add the server from [`.mcp.json`](.mcp.json):

```json
{
  "mcpServers": {
    "rabt": { "type": "http", "url": "https://api.rabt.systems/mcp" }
  }
}
```

## Registry

Published in the official MCP Registry as `systems.rabt/rabt` ([server.json](server.json)).

## Links

- Developer docs: https://rabt.systems/en/developers
- Privacy policy: https://rabt.systems/en/legal/privacy
- Terms: https://rabt.systems/en/legal/terms
- Support: info@rabt.systems
