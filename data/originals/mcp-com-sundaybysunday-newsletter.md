<img src="https://sundaybysunday.com/assets/logo-96.png" alt="Sunday by Sunday logo" width="72" height="72">

# Sunday by Sunday MCP server

Find, read and summarise [Sunday by Sunday](https://newsletter.sundaybysunday.com) newsletter articles from your own AI assistant. The articles give small business owners practical help with decisions on money, customers, people, security and AI.

| | |
| --- | --- |
| **Server address** | `https://mcp.sundaybysunday.com/mcp` |
| **Type** | Remote, Streamable HTTP |
| **Sign-in** | None |
| **Access** | Read only |
| **Cost** | Free to connect |
| **Run by** | Sunday by Sunday Digital Technology Ltd, Ireland |

This is the official server, run by the publisher. Read [our approach to AI](https://sundaybysunday.com/use-of-ai) to see how we use AI in our own work and how our content may be used.

## Connect it

### Claude

[Add Sunday by Sunday to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Sunday%20by%20Sunday&connectorUrl=https%3A%2F%2Fmcp.sundaybysunday.com%2Fmcp), or do it by hand:

1. Open **Customize > Connectors**.
2. Select **Add custom connector**.
3. Enter the name `Sunday by Sunday` and the address `https://mcp.sundaybysunday.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http sunday-by-sunday https://mcp.sundaybysunday.com/mcp
```

### Cursor and other apps that use `mcpServers`

```json
{
  "mcpServers": {
    "sunday-by-sunday": {
      "type": "http",
      "url": "https://mcp.sundaybysunday.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "sunday-by-sunday": {
      "type": "http",
      "url": "https://mcp.sundaybysunday.com/mcp"
    }
  }
}
```

### Other AI apps

Any app that supports remote MCP servers can use the same address. If it asks about authentication, choose none. Some apps limit custom servers to certain plans or countries.

## Things to ask

- Summarise the latest Sunday by Sunday article.
- What has Sunday by Sunday written about cash flow?
- List the five latest Sunday by Sunday articles with a one-line description of each.
- Which Sunday by Sunday articles would help me decide whether to raise my prices?

## Tools

All three tools only read. None of them can change anything.

| Tool | What it does | Inputs |
| --- | --- | --- |
| `list_articles` | Lists recent articles, newest first | `limit` (1 to 25), `topic`, `since` (YYYY-MM-DD). All optional. |
| `search_articles` | Finds articles by keyword | `query` (required), `limit` (1 to 25) |
| `get_article` | Returns the freely available text of one article | `article` (required): its link, slug or title |

## Ready-made prompts

| Prompt | What it does |
| --- | --- |
| `summarise_article` | Gives the main point, key points and actions from one article |
| `latest_roundup` | Summarises the five newest articles |

## What it covers

- The server reads recent articles from our public newsletter feed. New ones appear within about 10 minutes.
- For subscriber articles, it returns the free part and a link to the rest. It says so each time.
- Your AI assistant writes the summaries, not us. They can contain mistakes, so check the article before you act on one.
- The articles are general information, not advice about your own business.

## AI and content use

You can use this server to find, read and summarise our articles for yourself and inside your own business. Without our written permission, you may not republish our articles, copy them in bulk, or use them for AI training or for text and data mining.

- [Our approach to AI](https://sundaybysunday.com/use-of-ai)
- [How our articles may be used](CONTENT-USE.md)
- [Terms and conditions](https://sundaybysunday.com/terms)

## Privacy

The server has no accounts and does not save searches or requests. It receives only what your AI assistant sends to look up an article. It is hosted on Cloudflare, which processes technical data such as IP addresses to deliver the service. Your AI app has its own privacy terms.

See our [privacy policy](https://sundaybysunday.com/privacy).

## Help

- [Setup help](https://mcp.sundaybysunday.com)
- [Is the server working?](https://mcp.sundaybysunday.com/health)
- [Contact us](https://sundaybysunday.com/contact) or email hello@sundaybysunday.com
- [Report a security problem](SECURITY.md)

## About Sunday by Sunday

We help small business owners make better decisions, using business intelligence, investigation, research and technology.

- [Website](https://sundaybysunday.com)
- [Newsletter](https://newsletter.sundaybysunday.com)
- [Our approach to AI](https://sundaybysunday.com/use-of-ai)
- [LinkedIn](https://www.linkedin.com/company/sunday-by-sunday)

## Licence

The files in this repository are available under the [MIT licence](LICENSE). It does not cover Sunday by Sunday articles, or the Sunday by Sunday name and logo. All rights in those are reserved.
