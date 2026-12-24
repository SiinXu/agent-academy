# doad MCP server: TikTok Ads & Google Ads for AI agents

[doad](https://doad.ai) runs ad campaigns for the owner of an app or a website. This remote MCP server gives an AI agent (Claude Code, Cursor, VS Code, Codex, Lovable, n8n and others) the same path as the doad cabinet. The agent:

1. collects a brief;
2. builds a media plan;
3. writes ad texts;
4. creates the campaign in TikTok Ads or Google Ads;
5. reads the metrics.

- Endpoint: `https://doad.ai/mcp` (Streamable HTTP)
- Auth: a doad API key `lt_…`, sent as `Authorization: Bearer lt_…` or `X-API-Key: lt_…`
- Registry: [`ai.doad/tiktok-ads`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.doad) in the official MCP Registry

The server's code is not in this repository. It holds the registry entry (`server.json`) and the connection guide.

## Get a key

Sign in at [doad.ai](https://doad.ai) with Google, then create a key in **Settings → API keys**. The key acts as you in your workspace, so keep it out of shared files and repositories.

## Connect

**Claude Code**

```shell
claude mcp add --transport http doad https://doad.ai/mcp \
  --header "Authorization: Bearer lt_YOUR_KEY"
```

Run `/mcp` inside Claude Code to check that doad is connected.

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

Setup for Claude Desktop, Codex, Windsurf and Gemini CLI: [doad.ai/docs/connect-agent](https://doad.ai/docs/connect-agent).

## What the agent can do

There are 48 tools. Each carries MCP annotations, so the client knows which ones only read and which ones spend money:

| Kind | Tools | Examples |
|---|---|---|
| Read | 25 | `list_ad_accounts`, `get_campaign_metrics`, `get_metrics_overview`, `get_tracker_report` |
| Write in doad, no spend | 12 | `create_product`, `create_brief`, `create_campaign`, `upload_creative` |
| Generate with a model | 5 | `generate_media_plan`, `generate_ad_texts`, `generate_search_ads`, `review_campaign` |
| Spend or change what runs (`destructiveHint`) | 6 | `set_campaign_status`, `set_campaign_budget`, `delete_campaign` |

Full list with arguments: [doad.ai/docs/mcp-tools](https://doad.ai/docs/mcp-tools). Rate limits: [doad.ai/docs/mcp-limits](https://doad.ai/docs/mcp-limits).

**Before spending.** Launching a campaign, raising a budget and deleting a campaign are marked destructive. A client that respects the hint asks you before the call. doad itself does not ask, so check your client's settings.

## Links

- Docs: [doad.ai/docs/mcp](https://doad.ai/docs/mcp)
- Privacy: [doad.ai/privacy](https://doad.ai/privacy) · Terms: [doad.ai/terms](https://doad.ai/terms)
- Problems with the server: open an issue in this repository.
