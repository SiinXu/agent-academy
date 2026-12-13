# Valkiria for AI assistants

Plugins and install instructions that connect an AI assistant to [Valkiria](https://valkiria.pro) - one workspace
for the ad accounts you run (Google Ads, Meta, TikTok, LinkedIn, Telegram Ads and more) with SMM, SEO and
app-store data.

The assistant talks to Valkiria's remote MCP server: **`https://valkiria.pro/mcp`** (Streamable HTTP, OAuth 2.1
with PKCE). You sign in with your Valkiria account in the browser; the assistant never sees your password or
your ad-platform tokens. Connected assistants can read and prepare drafts. Launching, resuming, budget changes
and deletion stay with you in the dashboard. You can revoke an assistant any time at
https://valkiria.pro/connect-ai/.

You need a Valkiria account with at least one ad account connected.

## Install

| Assistant | How |
| --- | --- |
| **Claude Code** (plugin with a skill) | `claude plugin marketplace add valkiria-pro/valkiria-ai-plugins` then `claude plugin install valkiria@valkiria` |
| Claude Code (server only) | `claude mcp add --transport http valkiria https://valkiria.pro/mcp` |
| **Claude.ai / Claude Desktop** | Settings -> Connectors -> Add custom connector -> `https://valkiria.pro/mcp` |
| **ChatGPT** | Settings -> Connectors -> Create (developer mode) -> MCP server URL `https://valkiria.pro/mcp`, OAuth |
| **Gemini CLI** | `gemini extensions install https://github.com/valkiria-pro/valkiria-ai-plugins` |
| **Codex CLI** | `codex mcp add valkiria --url https://valkiria.pro/mcp` then `codex mcp login valkiria` |
| **Cursor** | see [docs/cursor.md](docs/cursor.md), or `.cursor/mcp.json`: `{"mcpServers":{"valkiria":{"url":"https://valkiria.pro/mcp"}}}` |
| **VS Code / GitHub Copilot** | **MCP: Add Server** -> HTTP -> `https://valkiria.pro/mcp`, or `.vscode/mcp.json`: `{"servers":{"valkiria":{"type":"http","url":"https://valkiria.pro/mcp"}}}` |
| **Cline** | MCP Servers -> Configure: `{"mcpServers":{"valkiria":{"type":"streamableHttp","url":"https://valkiria.pro/mcp"}}}` (agents: [llms-install.md](llms-install.md)) |
| **Kimi Code CLI** | `/plugins install https://github.com/valkiria-pro/valkiria-ai-plugins` then `/reload` |
| Windsurf | `~/.codeium/windsurf/mcp_config.json`: `{"mcpServers":{"valkiria":{"serverUrl":"https://valkiria.pro/mcp"}}}` |
| Kiro | [Add to Kiro](https://kiro.dev/launch/mcp/add?name=valkiria&config=%7B%22url%22%3A%22https%3A%2F%2Fvalkiria.pro%2Fmcp%22%7D), or `~/.kiro/settings/mcp.json`: `{"mcpServers":{"valkiria":{"url":"https://valkiria.pro/mcp"}}}` |
| Zed | `settings.json`: `{"context_servers":{"valkiria":{"url":"https://valkiria.pro/mcp"}}}` - Zed runs the OAuth sign-in itself |
| Goose | `goose configure` -> Add Extension -> Remote Extension (Streamable HTTP) -> `https://valkiria.pro/mcp`, or in `~/.config/goose/config.yaml`: `extensions: {valkiria: {type: streamable_http, name: valkiria, uri: "https://valkiria.pro/mcp", enabled: true, timeout: 300}}` |
| LM Studio (0.3.17+) | Program -> Install -> Edit `mcp.json`: `{"mcpServers":{"valkiria":{"url":"https://valkiria.pro/mcp"}}}` |
| Continue | `.continue/mcpServers/valkiria.yaml` with `type: streamable-http`, `url: https://valkiria.pro/mcp` and an `Authorization: Bearer vk_live_...` header (developer API key) |
| OpenClaw | `openclaw mcp add valkiria --url https://valkiria.pro/mcp --transport streamable-http` then `openclaw mcp login valkiria` |
| Perplexity (Mac app, Pro/Max) | Settings -> Connectors -> Add custom remote connector -> `https://valkiria.pro/mcp`, Streamable HTTP, OAuth |
| Manus | Connectors -> Add custom MCP -> by URL -> `https://valkiria.pro/mcp` |
| Any other MCP client | Streamable HTTP, URL `https://valkiria.pro/mcp`, OAuth discovery at `https://valkiria.pro/.well-known/oauth-protected-resource` |

## Focused plugins

Besides the full server, Valkiria serves 14 smaller ones, one per ad platform or job, each with only the tools for that job. Same sign-in, same account, changes still wait for your approval. Details: https://valkiria.pro/en/ai/plugins/

| Plugin | MCP URL | Claude Code | Cursor |
| --- | --- | --- | --- |
| Valkiria for Amazon Ads | `https://valkiria.pro/mcp/amazon-ads` | `claude plugin install valkiria-amazon-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-amazon-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvYW1hem9uLWFkcyJ9) |
| Valkiria Marketing Analytics | `https://valkiria.pro/mcp/analytics` | `claude plugin install valkiria-analytics@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-analytics&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvYW5hbHl0aWNzIn0=) |
| Valkiria App Growth | `https://valkiria.pro/mcp/app-growth` | `claude plugin install valkiria-app-growth@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-app-growth&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvYXBwLWdyb3d0aCJ9) |
| Valkiria for Google Ads | `https://valkiria.pro/mcp/google-ads` | `claude plugin install valkiria-google-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-google-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvZ29vZ2xlLWFkcyJ9) |
| Valkiria for LinkedIn Ads | `https://valkiria.pro/mcp/linkedin-ads` | `claude plugin install valkiria-linkedin-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-linkedin-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvbGlua2VkaW4tYWRzIn0=) |
| Valkiria for Meta Ads | `https://valkiria.pro/mcp/meta-ads` | `claude plugin install valkiria-meta-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-meta-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvbWV0YS1hZHMifQ==) |
| Valkiria for Microsoft Ads | `https://valkiria.pro/mcp/microsoft-ads` | `claude plugin install valkiria-microsoft-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-microsoft-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvbWljcm9zb2Z0LWFkcyJ9) |
| Valkiria for Pinterest Ads | `https://valkiria.pro/mcp/pinterest-ads` | `claude plugin install valkiria-pinterest-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-pinterest-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvcGludGVyZXN0LWFkcyJ9) |
| Valkiria for Reddit Ads | `https://valkiria.pro/mcp/reddit-ads` | `claude plugin install valkiria-reddit-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-reddit-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvcmVkZGl0LWFkcyJ9) |
| Valkiria SEO | `https://valkiria.pro/mcp/seo` | `claude plugin install valkiria-seo@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-seo&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3Avc2VvIn0=) |
| Valkiria for Snapchat Ads | `https://valkiria.pro/mcp/snapchat-ads` | `claude plugin install valkiria-snapchat-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-snapchat-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3Avc25hcGNoYXQtYWRzIn0=) |
| Valkiria Social Media | `https://valkiria.pro/mcp/social-media` | `claude plugin install valkiria-social-media@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-social-media&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3Avc29jaWFsLW1lZGlhIn0=) |
| Valkiria for Telegram Ads | `https://valkiria.pro/mcp/telegram-ads` | `claude plugin install valkiria-telegram-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-telegram-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvdGVsZWdyYW0tYWRzIn0=) |
| Valkiria for TikTok Ads | `https://valkiria.pro/mcp/tiktok-ads` | `claude plugin install valkiria-tiktok-ads@valkiria` | [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=valkiria-tiktok-ads&config=eyJ1cmwiOiJodHRwczovL3ZhbGtpcmlhLnByby9tY3AvdGlrdG9rLWFkcyJ9) |

Any other client: add the URL as a remote Streamable HTTP server, as in the table above.

## First prompt to try

> Call get_started, then audit the spend of my ad accounts for the last 30 days and show the top 3 money leaks in native currency.

## For developers

- **Tool reference** - every tool with its parameters, required scope and a ready `curl` and MCP call:
  https://valkiria.pro/en/api-docs/tools/ (plain text for models: https://valkiria.pro/llms-tools.txt). It is rebuilt
  from the server's tool registry at each release.
- **REST mirror** - every tool is also an HTTP endpoint: `GET https://valkiria.pro/api/v1/tools` lists them,
  `POST https://valkiria.pro/api/v1/tools/{name}` calls one with the arguments as the JSON body. Same Bearer
  credential (OAuth access token or `vk_live_` API key), same scopes and approval flow as the MCP endpoint.
- **Scopes** - OAuth: `read` (everything that only reads) and `propose` (drafts, AI generation, change proposals
  that wait for the owner's approval). API keys carry tool scopes such as `campaigns:read`, `analytics:read`,
  `campaigns:write`, `ai:generate`.
- **Limits** - 100 requests a minute per credential. Reading is free (fair use: 2000 read calls a day); changes and
  AI generations spend the plan's monthly allowance.
- **Guides** - authentication, limits, the approval flow with a worked example and the error codes:
  https://valkiria.pro/en/api-docs/ (13 languages).

## What is in this repository

- `.claude-plugin/marketplace.json`, `claude-code-plugin/` - Claude Code marketplace and plugin (MCP server + `valkiria-ads-ops` skill)
- `gemini-extension.json`, `GEMINI.md` - Gemini CLI extension
- `kimi.plugin.json` - Kimi Code CLI plugin
- `llms-install.md` - install instructions for agents (Cline marketplace)

## Links

Documentation: https://valkiria.pro/en/api-docs/ - Privacy: https://valkiria.pro/en/privacy/ -
Terms: https://valkiria.pro/en/terms/ - Support: support@valkiria.pro

Listed in the official MCP Registry as `pro.valkiria/valkiria`.

[![Valkiria MCP connector](https://glama.ai/mcp/connectors/pro.valkiria/valkiria/badges/score.svg)](https://glama.ai/mcp/connectors/pro.valkiria/valkiria)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/valkiria-pro/valkiria-ai-plugins)
