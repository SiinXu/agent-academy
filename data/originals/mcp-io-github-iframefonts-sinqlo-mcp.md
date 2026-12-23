# Sinqlo MCP: your AI-ready brand kit

[![Sinqlo MCP connector](https://glama.ai/mcp/connectors/com.sinqlo.mcp/sinqlo/badges/score.svg)](https://glama.ai/mcp/connectors/com.sinqlo.mcp/sinqlo)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](./LICENSE)

**[Sinqlo](https://sinqlo.com/) keeps your logos, colors, fonts and brand rules in one live brand kit. This MCP server lets Claude, Cursor and other AI agents read it, so they use your real logo and exact hex codes instead of guessing.**

Update the kit once and every connected agent gets the current version. Access is read-only, and the MCP is included on every plan, Free too.

This repository holds the setup guide, config templates and a Claude Skill for the remote server at `https://mcp.sinqlo.com/mcp`.

**What an agent can read**

- Logos and their variations, as SVG or PNG
- Color roles and design tokens (CSS, Tailwind, JSON)
- Fonts and typography
- Brand rules, written in plain sentences
- Patterns, backgrounds and other visual elements

**Links**

- **Website:** [AI-ready brand kit for your whole team](https://sinqlo.com/)
- **Docs:** [Sinqlo MCP setup guide](https://sinqlo.com/mcp/) · [Sinqlo for Claude](https://sinqlo.com/claude/)
- **Background reading:** [Brand kits for AI agents](https://sinqlo.com/blog/brand-kit-for-ai-agents/) · [Best MCP servers for designers](https://sinqlo.com/blog/best-mcp-servers-for-designers/)
- **MCP endpoint:** `https://mcp.sinqlo.com/mcp` (Streamable HTTP)
- **Glama directory:** https://glama.ai/mcp/connectors/com.sinqlo.mcp/sinqlo

---

## Quickstart

> **Requirements:** Any Sinqlo account with at least one brand kit. The MCP is on [every plan, Free included](https://sinqlo.com/pricing/): 150 calls a month on Free, 6,000 on Studio, 16,000 on Agency.

### Claude.ai / Claude Desktop / Claude Mobile (OAuth 2.1)

1. Open **Settings → Connectors** in Claude.
2. Add **Sinqlo** from the connector directory (or choose **Add custom connector** and enter `https://mcp.sinqlo.com/mcp`).
3. Sign in to Sinqlo and click **Allow access** (OAuth 2.1 with PKCE — Claude never sees your password).

### Claude Code

```bash
claude mcp add --transport http sinqlo https://mcp.sinqlo.com/mcp
```

### Cursor, Windsurf & VS Code (`mcp.json`)

Create an API key in Sinqlo under **Profile → API keys** (it starts with `sk_`), then add Sinqlo to your MCP config. VS Code uses `"servers"` with `"type": "http"`, and Windsurf uses `serverUrl` instead of `url`; see [the setup guide](https://sinqlo.com/mcp/#connect).

```json
{
  "mcpServers": {
    "sinqlo": {
      "url": "https://mcp.sinqlo.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SINQLO_API_KEY"
      }
    }
  }
}
```

---

## Available Tools (5 Read-Only Tools)

All tools are **read-only by design**. Connected agents cannot create, edit, overwrite, or delete brands, files, or account settings.

| Tool | Description |
| :--- | :--- |
| `get_design_system` | The whole design system as one DESIGN.md: brand rules, logos, visual elements, colors, gradients, and typography. Agents start here. |
| `get_brand_tokens` | Design tokens as CSS custom properties, a Tailwind v4 theme, or W3C JSON. |
| `get_logo_image` | A logo or any of its variations as SVG markup or PNG (download URL valid for 1 hour). |
| `get_graphic_image` | A visual element (pattern, frame, background, or reference example) as SVG or PNG, with placement notes. |
| `list_brands` | Your design systems with client name and Brand Link, with search and paging, so you can name a brand instead of using its ID. |

Full tool docs and setup for every client: [Sinqlo MCP](https://sinqlo.com/mcp/).

---

## Example Prompts

- *"Get the Acme design system and summarize its colors, fonts, and rules."*
- *"Give me Acme's Tailwind v4 tokens and build a landing-page hero using their logo."*
- *"Show me Acme's white logo variation as an SVG."*
- *"Make an Instagram post for Acme announcing our spring launch. Use the white logo on the dark background."*
- *"Which Northwind logo should go on a yellow banner? Show it as SVG."*

---

## Claude Skill Included

This repository includes a ready-to-use Claude Skill at [`skills/sinqlo-brand-kit/SKILL.md`](./skills/sinqlo-brand-kit/SKILL.md) that instructs Claude to pull the live brand kit and design tokens from Sinqlo before writing UI code or generating visuals.

To install it in Claude Code, copy the `skills/sinqlo-brand-kit` folder into your project's `.claude/skills/` directory (or `~/.claude/skills/` for global use).

---

## Security & Privacy

- **Read-only:** Agents cannot modify or delete anything in Sinqlo.
- **Scoped access:** Agents only see brand kits you own or belong to via team membership.
- **Audit visibility:** Every MCP read appears on the kit owner's Sinqlo dashboard.
- **EU-hosted:** Encrypted in transit and at rest. See [Security](https://sinqlo.com/security/), [Privacy Policy](https://sinqlo.com/privacy-policy/), and [DPA](https://sinqlo.com/dpa/).

## Support

Questions or issues? Email [support@sinqlo.com](mailto:support@sinqlo.com).
