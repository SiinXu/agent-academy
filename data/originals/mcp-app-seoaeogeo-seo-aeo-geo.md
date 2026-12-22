# SEO·AEO·GEO MCP server

Give your coding agent an **SEO, AEO and GEO audit it can act on**. One remote MCP server audits any public page the way Google and the AI search crawlers see it, and returns a **fix pack**: the fixes in priority order, where each one lives in your codebase, and a command to verify it. Your agent applies the code fixes on a branch, lists the settings you need to change, and re-runs the audit to prove they worked.

- **Endpoint:** `https://seoaeogeo.app/mcp` (Streamable HTTP)
- **Free, no API key**: 3 anonymous audits a day; a free account gives an MCP token with no daily cap
- **Website:** [seoaeogeo.app](https://seoaeogeo.app) · [setup page](https://seoaeogeo.app/agents) · [methodology](https://seoaeogeo.app/methodology)

## Add it

**Claude Code**

```bash
claude mcp add --transport http seoaeogeo https://seoaeogeo.app/mcp
```

**Cursor** (`.cursor/mcp.json`) · **VS Code** (`.vscode/mcp.json`)

```json
{
  "mcpServers": {
    "seoaeogeo": { "url": "https://seoaeogeo.app/mcp" }
  }
}
```

**Codex** (`~/.codex/config.toml`)

```toml
[mcp_servers.seoaeogeo]
url = "https://seoaeogeo.app/mcp"
```

**Claude Code skill** (audit, fix on a branch, re-check)

```bash
npx skills add aalhadc/seo-aeo-geo-mcp
```

**Claude Code plugin** (MCP server and skill in one install)

```
/plugin marketplace add aalhadc/seo-aeo-geo-mcp
/plugin install seo-aeo-geo@seo-aeo-geo
```

**Gemini CLI extension**

```bash
gemini extensions install https://github.com/aalhadc/seo-aeo-geo-mcp
```

Or clone this repo: `.mcp.json` at the root connects any MCP client that reads it.

Then ask:

> Audit https://your-site.com with seoaeogeo, fix what you can in this repo on a new branch, and tell me which settings I need to change.

## Tools

| Tool | What it does |
|---|---|
| `audit_url` | Audits one public page in 10–30 s. Reads robots.txt per crawler, requests the page as **OAI-SearchBot, Claude-SearchBot and PerplexityBot** and compares each with a browser request (CDN and firewall blocks), measures content without JavaScript, and scores extractability and trust signals. Returns the issues found, the worst problems, one ready-to-paste fix and structured data; an unlocked site also gets the score and the full fix pack. |
| `get_report` | Returns an audit from the last 24 hours by id, so the agent can re-read the fixes without re-running the crawl. |

## What the audit checks

34 scored checks in four groups, each graded by the strength of the evidence behind it ([methodology](https://seoaeogeo.app/methodology)), plus 300 report-only crawl, render, schema and AI-access checks on every page and 87 deeper checks (real-browser rendering, real-user speed, link probes) in the full report:

- **Retrieval**: page fetch, indexability, robots.txt rules per AI crawler, CDN and firewall blocks, raw-HTML visibility, snippet controls, HTTPS, soft 404, canonical, load time
- **Extractability**: answer-first writing, semantic HTML, headings, specificity, passage structure
- **Authority**: authorship, dates and freshness, About and Contact pages, entity signals, sources
- **Hygiene**: sitemap, internal links, metadata, alt text, Open Graph

`llms.txt` and schema types are reported but score zero: no controlled study shows they change which pages AI answers cite, and Google says it needs neither.

## Example output (free, trimmed)

```text
SEO·AEO·GEO audit of https://vercel.com/: 5 issues found. The score and full breakdown are in the unlocked report.

Worst problems:
- sitemap.xml: robots.txt declares https://vercel.com/crawled-sitemap.xml, but it does not return a sitemap.
- Content depth: 28 words of running prose — very thin.
- Answer first: No substantive paragraph in the main content.

Free fix — Publish a sitemap and declare it (sitemap.xml):
public/sitemap.xml: …   app/sitemap.ts: …   robots.txt: …
Verify: curl -s -o /dev/null -w "%{http_code}\n" https://vercel.com/sitemap.xml

Beyond the score: 12 more problems from the 300 crawl, render, schema and AI-access checks run on every page (1 high or critical) …
```

## Free vs paid

Free: how many issues the audit found, the diagnosis of the worst three, one complete fix with code, and the names of the other problems. Unlocking a site adds the score, the category breakdown and the full fix pack (every fix with its file, code and verify command, plus the deeper checks): **Solo $29 / ₹2,699 once** for one site and 7 days of re-audits, or **Pro $99 / ₹9,199 once** for up to 5 sites and 30 days. Nothing renews.

## Claude Code skill

`skills/seo-aeo-geo-audit/SKILL.md` teaches Claude Code the audit → fix → verify loop. Copy the folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

## Privacy

The audit fetches only the public URL you give it. Reports are kept for 24 hours. No account is needed for the free audit. See the [privacy policy](https://seoaeogeo.app/privacy).

## License

MIT for the files in this repository. The hosted service is governed by its [terms](https://seoaeogeo.app/terms).
