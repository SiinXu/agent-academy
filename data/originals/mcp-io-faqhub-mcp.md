# FAQ Hub MCP server

[FAQ Hub](https://www.faqhub.io/) is a hosted help centre and knowledge base for software teams. Its MCP server lets AI agents answer from your published articles, report the questions they could not answer, and keep the content up to date.

The server is hosted, so there is nothing to install or run. This repository holds the setup instructions and the registry entry. It does not contain the FAQ Hub source code.

| | |
|---|---|
| Endpoint | `https://api.faqhub.io/mcp` |
| Transport | Streamable HTTP |
| Authentication | `Authorization: Bearer YOUR_FAQHUB_API_KEY` |
| Registry name | `io.faqhub/mcp` |

## Get a key

1. [Create a free account](https://www.faqhub.io/sign-up/) and set up your help centre.
2. Open **Product Info** and switch on MCP access.
3. Create a key with the preset that fits the job, and copy it while it is visible.

| Preset | Plan | What the agent can do |
|---|---|---|
| Support Agent | Every plan, including Free | Search and read published articles, and report questions it could not answer |
| Content Writer | From Starter | Read content and the gap list, and save changes as drafts |
| Content Reviewer | From Starter | Everything a Content Writer can do, plus publish and unpublish |
| Admin | From Starter | All product tools, including archive |
| Client Automation | Growth, Portfolio and Enterprise | Create and set up products across the account |

A product key reaches one product only. The server takes the product from the key, never from a tool argument.

## Connect

### Claude Code

```bash
claude mcp add --transport http faqhub https://api.faqhub.io/mcp --header "Authorization: Bearer YOUR_FAQHUB_API_KEY"
```

### Claude Desktop

Add this to `claude_desktop_config.json`. It needs Node.js for `npx`.

```json
{
  "mcpServers": {
    "faqhub": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.faqhub.io/mcp", "--header", "Authorization:${FAQHUB_AUTH}"],
      "env": { "FAQHUB_AUTH": "Bearer YOUR_FAQHUB_API_KEY" }
    }
  }
}
```

### Cursor

Add this to `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "faqhub": {
      "url": "https://api.faqhub.io/mcp",
      "headers": { "Authorization": "Bearer YOUR_FAQHUB_API_KEY" }
    }
  }
}
```

### VS Code with GitHub Copilot

Add this to `.vscode/mcp.json`. VS Code asks for the key and keeps it out of the file.

```json
{
  "servers": {
    "faqhub": {
      "type": "http",
      "url": "https://api.faqhub.io/mcp",
      "headers": { "Authorization": "Bearer ${input:faqhub-api-key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "faqhub-api-key", "description": "FAQ Hub product API key", "password": true }
  ]
}
```

### Codex

Add this to `~/.codex/config.toml`, then set `FAQHUB_API_KEY` in your shell.

```toml
[mcp_servers.faqhub]
url = "https://api.faqhub.io/mcp"
bearer_token_env_var = "FAQHUB_API_KEY"
```

## Try it

With a Support Agent key:

- "Search our help centre for how to invite a team member, and answer with a link."
- "Answer this customer from our published articles. If nothing covers it, report the gap."

With a Content Writer key:

- "List the questions our help centre could not answer, most frequent first."
- "Compare the docs in this repository with FAQ Hub, and show me the planned changes before you save drafts."

## Tools

The key decides which tools the agent sees.

### Answer from published articles

| Tool | What it does |
|---|---|
| `product_get` | Returns the product details and article limits |
| `knowledge_search` | Searches published articles by keyword or meaning |
| `knowledge_get` | Reads one published article, category or the index |
| `knowledge_report_gap` | Reports a question that no article answered, and merges repeats |
| `product_memory_list` | Returns the team's approved notes, such as terminology and known issues |

### Maintain content

| Tool | What it does |
|---|---|
| `content_list`, `content_get`, `content_export` | Read drafts and published content |
| `content_gaps_list` | Lists unanswered questions, weak pages and changed sources |
| `content_plan_sync`, `content_plan_okf_sync` | Preview a set of changes without writing anything |
| `content_apply_sync` | Saves an accepted plan as drafts |
| `content_validate_template`, `content_import_template` | Check and import a JSON template as drafts |
| `content_publish`, `content_unpublish` | Publish or unpublish the items you list |
| `content_archive` | Moves the items you list to the recycle bin |
| `media_list`, `media_create_upload`, `media_complete_upload`, `media_archive` | Manage images and files |
| `product_memory_notes_list`, `product_memory_propose`, `product_memory_review` | Propose and review team notes |

### Set up products (client keys)

| Tool | What it does |
|---|---|
| `client_get`, `client_products_list` | Read the account, its plan and its products |
| `client_product_create` | Creates a product, in Private Preview by default |
| `client_product_onboard`, `client_onboarding_status` | Build a help centre from a website or an import, and follow progress. This publishes the articles |
| `client_product_set_features` | Turns chat, lead capture and Private Preview on or off |
| `client_product_archive` | Moves a product to the recycle bin |

## Keep your key safe

- Use the preset with the least access that does the job.
- Keep keys out of shared files and source control.
- If a key leaks, revoke it in Product Info and create a new one.

## Links

- [Setup guide for AI agents](https://www.faqhub.io/ai-agents/)
- [Manage content with MCP or REST](https://www.faqhub.io/blog/manage-faq-hub-content-with-mcp-or-rest/)
- [Help centre](https://help.faqhub.io/)
- [Pricing](https://www.faqhub.io/pricing/)
- [Privacy](https://www.faqhub.io/privacy/) and [Terms](https://www.faqhub.io/terms/)

## Licence

The files in this repository are available under the [MIT License](LICENSE). The licence does not cover the FAQ Hub service, its source code, or the FAQ Hub name and logo. The [Terms](https://www.faqhub.io/terms/) apply to the service.
