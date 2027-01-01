# Multi SEO

SEO and AI visibility for all your sites: Google, Bing, ChatGPT, Claude, Perplexity, Brave, Parallel

Multi SEO is a remote MCP server run by Lumman Ltd. For every site of the Google accounts and the Bing Webmaster Tools account you connect, it finds the pages that lost traffic and why, and checks if ChatGPT, Claude, Perplexity, Google and Bing can read a page. With Multi SEO Premium, it also shows how often AI models from the makers of ChatGPT, Claude and Perplexity name your site, and where your pages rank in Brave, Perplexity and Parallel. It sends a sitemap to Google or new pages to Bing where you allow it.

This repository holds what clients install: the manifests for Claude Code, Cursor, Gemini CLI and Antigravity, and two skills. The server itself is not in it.

## Before you start

You need a Lumman account with at least one Google or Bing account connected - in the window your AI client opens when it first connects, or at https://lumman.co/mcp/account/multi-seo. You sign in at Google or Bing; no API key is needed. Sending is off for each account until you turn it on, on the same page.

## Add it to your client

### Claude

On https://lumman.co/mcp/multi-seo, press Add to Claude: it opens Claude's Add custom connector form with Multi SEO's name and address, https://seo.lumman.co/mcp, filled in. Press Continue, then Confirm and add, then Connect, and add your Google or Bing account on lumman.co.

### Claude Code

```
/plugin marketplace add lumman-lab/multi-seo
/plugin install multi-seo@multi-seo
```

The plugin adds the connector at https://seo.lumman.co/mcp and the two skills below. The first time a skill reaches the connector, Claude Code asks you to sign in; if it does not, run `/mcp` and choose the multi-seo server.

### Cursor

Add the connector to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "multi-seo": { "url": "https://seo.lumman.co/mcp" }
  }
}
```

### VS Code

Run `MCP: Add Server`, choose `HTTP`, paste `https://seo.lumman.co/mcp` and name it `multi-seo`. Or add it to your user `mcp.json`:

```json
{
  "servers": {
    "multi-seo": { "type": "http", "url": "https://seo.lumman.co/mcp" }
  }
}
```

### Gemini CLI

```
gemini extensions install https://github.com/lumman-lab/multi-seo
```

The extension adds the connector at https://seo.lumman.co/mcp and the two skills below. Its first call opens Lumman's sign-in in your browser; `/mcp auth multi-seo` opens it again.

### Antigravity

```
agy plugin install https://github.com/lumman-lab/multi-seo
```

The plugin adds the connector at https://seo.lumman.co/mcp and the two skills below, for the Antigravity CLI, app and IDE alike. To sign in, run `/mcp` in the CLI, open `multi-seo_multi-seo` and choose Authenticate, or in the app or IDE press Authenticate next to it under Agent settings, Customizations; approve on the Lumman page that opens, then paste the code Antigravity's page shows back into Antigravity.

### Any other client

Add a remote MCP server at `https://seo.lumman.co/mcp`: Streamable HTTP, OAuth 2.1 with dynamic client registration. No key or client id is needed.

## Signing in

The connector answers a client's first call with where to sign in. The client registers itself with Lumman's authorisation server and opens a Lumman page that names it: sign in, add a Google or Bing account if none is connected, and approve. Every client you approve is listed under AI apps at https://lumman.co/mcp/account/multi-seo, where its access can be taken back.

## Skills

Claude Code, Cursor, Gemini CLI and Antigravity load two skills with the connector, and pick one by themselves when a request matches it. In Claude Code each is also a command, such as `/multi-seo:drops`.

- `check` - one page checked as search and AI crawlers read it, with its state at Google and Bing and its speed for real visitors. The skill tells the client to wait for your yes before it sends the page to an engine.
- `drops` - the pages that lost the most clicks and visits between two periods, across every site, each with its cause where one is found. Changes nothing.

Examples:

- "Which of my sites lost the most clicks last week, and why?"
- "Check https://example.com/pricing: can ChatGPT, Claude, Perplexity and Google read it?"
- "How often do AI answers name my site, and which rivals do they name?"
- "Where does my site rank in Brave, Perplexity and Parallel?"
- "Send my new blog posts to Bing."

## Tools

| Tool | Name |
|---|---|
| `sites_list` | List sites |
| `search_performance` | Search performance |
| `visits` | Visits |
| `changes_find` | Find traffic drops |
| `changes_record` | Record a change |
| `changes_list` | List changes |
| `page_check` | Check a page |
| `pages_submit` | Send to Google or Bing |
| `answers_watch` | Set questions for AI answers |
| `ai_answers` | Read AI answers |
| `index_check` | Check places in AI search |

`answers_watch` replaces the names and rivals set for a site before, and its questions when you give new ones.

## Where your figures go

Every client sends its calls to https://seo.lumman.co/mcp, run by Lumman. Sign-in runs through the OAuth server that address points to.

Lumman keeps no copy of your search and visit figures: they are read from Google and Bing each time a client asks, and passed on to the client you approved. Each week Lumman also reads which of your pages get the most clicks in Google and opens them, to note what changed. Site addresses, search queries, page addresses and page titles are screened for prompt attacks before they reach your AI client.

What the connector passes on, and to whom - the screening service among them - is in the privacy policy: https://lumman.co/privacy.

For a site that Multi SEO Premium covers, the questions you set go to AI models from OpenAI, Anthropic and Perplexity, and `index_check` searches them in Brave, Parallel and Perplexity. Where you set none, OpenAI's model drafts a first set from the site's address, its names, what its home page says it offers and its top searches. None is given your name or your account.

The check skill asks the client to wait for your yes. What the connector itself enforces is each account's sending permission: while it is off, `pages_submit` is refused, whatever a client asks. No tool changes a page of your site.

## Limits

- One Bing Webmaster Tools account connects to each Lumman account; any number of Google accounts do.
- Visits, noted changes, Google's AI figures and most causes of a fall need a Google account. Bing gives clicks by query or by page.
- `ai_answers` and `index_check` answer for the sites your account's Multi SEO Premium covers.
- One call reads up to 50 sites and says how many are left. Multi SEO has a daily limit of actions, counted from 00:00 UTC, and an account without a plan has a monthly one too. Past a limit it says when to ask again.
- An account whose sign-in ended answers nothing until you press Reconnect on its row at https://lumman.co/mcp/account/multi-seo.
- Google's figures for the last days may still change, and Bing counts queries and pages by the week.

## Security

Report a vulnerability privately through GitHub, as [SECURITY.md](SECURITY.md) describes.

## Support

Write to the address under Contact Us in Lumman's privacy policy: https://lumman.co/privacy.

## Licence

The files in this repository are under the MIT licence in [LICENSE](LICENSE). The Multi SEO service they connect to is provided under Lumman's terms: https://lumman.co/terms.

Google Search Console and Google Analytics are trademarks of Google LLC. Bing is a trademark of the Microsoft group of companies. Other names are trademarks of their owners.
