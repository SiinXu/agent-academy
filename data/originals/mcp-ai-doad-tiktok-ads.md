# doad MCP server: TikTok Ads & Google Ads for AI agents

[doad](https://doad.ai) runs ad campaigns for the owner of an app or a website. This remote MCP server gives an AI agent (Claude Code, Cursor, VS Code, Codex, Lovable, n8n and others) the same path as the doad cabinet. The agent:

1. collects a brief;
2. builds a media plan;
3. writes ad texts;
4. creates the campaign in TikTok Ads or Google Ads;
5. reads the metrics.

- Endpoint: `https://doad.ai/mcp` (Streamable HTTP)
- Auth: sign-in in the browser (MCP authorization, OAuth), no key; or a doad API key `lt_…` for clients without it, sent as `Authorization: Bearer lt_…` or `X-API-Key: lt_…`
- Registry: [`ai.doad/tiktok-ads`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.doad) in the official MCP Registry

The server's code is not in this repository. It holds the registry entry (`server.json`) and the connection guide.

## Connect with sign-in

A client that supports MCP authorization needs only the address. Checked with Claude (claude.ai and Claude Desktop), Claude Code and Codex.

**Claude Code**

```shell
claude mcp add --transport http doad https://doad.ai/mcp
```

Run `/mcp` inside Claude Code, pick doad and sign in.

**Codex**

```shell
codex mcp add doad --url https://doad.ai/mcp
```

If the sign-in does not start, run `codex mcp login doad`.

**Claude (claude.ai and Claude Desktop)**: Settings → Connectors → Add custom connector, with the address `https://doad.ai/mcp`.

The doad plugin adds the server and an agent skill in one step for Claude Code, Codex, Antigravity, Cursor, Grok Build and Gemini CLI: [vibexsoft/doad-plugin](https://github.com/vibexsoft/doad-plugin).

The first call opens doad.ai in your browser:

1. Sign in with Google, if you are not signed in to doad yet.
2. Check the request. The page shows which app is asking and the address it returns you to. Claude, Claude Code and Codex carry a "verified" mark; any other app gets an "unverified app" warning: allow it only if you started the connection yourself.
3. Pick the workspace the agent will work in and press Allow.

The agent then works in that workspace with the rights of an API key, except launching, raising a budget and deleting a campaign, and managing API keys and connected apps. Access renews itself while you use the agent; after 30 days without use doad asks you to sign in again. To cut an agent off, open **Settings → API keys & apps → Connected apps** and press Disconnect: its calls are refused within a minute.

## Connect with an API key

For clients without MCP sign-in. Sign in at [doad.ai](https://doad.ai) with Google, then create a key in **Settings → API keys & apps**. The key starts with `lt_`, is shown once and acts as you in your workspace, so keep it out of shared files and repositories.

**Cursor**: `~/.cursor/mcp.json`

```json
{
  "mcpServers": {
    "doad": {
      "url": "https://doad.ai/mcp",
      "headers": { "Authorization": "Bearer lt_YOUR_KEY" }
    }
  }
}
```

**VS Code**: `.vscode/mcp.json` in your project

```json
{
  "servers": {
    "doad": {
      "type": "http",
      "url": "https://doad.ai/mcp",
      "headers": { "Authorization": "Bearer lt_YOUR_KEY" }
    }
  }
}
```

**Lovable, Replit, Bolt.new, n8n and other clients.** Add a custom MCP server with the URL `https://doad.ai/mcp` and the header `X-API-Key: lt_YOUR_KEY`. Use `Authorization: Bearer lt_YOUR_KEY` if the client offers a bearer token field.

More clients, Windsurf and Gemini CLI among them: [doad.ai/docs/connect-agent](https://doad.ai/docs/connect-agent).

## What the agent can do

There are 49 tools. Each carries MCP annotations, so the client knows which ones only read and which ones spend money:

| Kind | Tools | Examples |
|---|---|---|
| Read | 26 | `list_ad_accounts`, `get_campaign_metrics`, `get_metrics_overview`, `get_tracker_report` |
| Write in doad, no spend | 12 | `create_product`, `create_brief`, `create_campaign`, `upload_creative` |
| Generate with a model | 5 | `generate_media_plan`, `generate_ad_texts`, `generate_search_ads`, `review_campaign` |
| Spend or change what runs (`destructiveHint`) | 6 | `set_campaign_status`, `set_campaign_budget`, `delete_campaign` |

Full list with arguments: [doad.ai/docs/mcp-tools](https://doad.ai/docs/mcp-tools). Rate limits: [doad.ai/docs/mcp-limits](https://doad.ai/docs/mcp-limits).

**Before spending.** Launching a campaign, raising a budget and deleting a campaign are marked destructive. Over sign-in, doad refuses them: do them in the web cabinet at doad.ai, where you see the exact change before it applies. With an API key they go through; a client that respects the hint asks you before the call, but doad itself does not ask, so check your client's settings.

## Links

- Docs: [doad.ai/docs/mcp](https://doad.ai/docs/mcp)
- Privacy: [doad.ai/privacy](https://doad.ai/privacy) · Terms: [doad.ai/terms](https://doad.ai/terms)
- Problems with the server: open an issue in this repository.
