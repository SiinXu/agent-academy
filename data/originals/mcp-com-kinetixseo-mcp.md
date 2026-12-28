# KinetixSEO MCP server: GEO audit tool and AI citation tracker

KinetixSEO is a hosted MCP server that works as a GEO audit tool and an AI citation tracker inside Claude,
ChatGPT, Cursor, Codex, Kiro, Zed or any other MCP client. The GEO (generative engine optimization) audit
scores how ready a website is to be read and quoted by AI search engines, free and without an account. The
citation tracker shows whether those engines name or cite your site, and needs a KinetixSEO account with a
paid plan.

The same server runs technical SEO checks on any website without an account. With an account it also runs
page audits, keyword research, content briefs and llms.txt generation.

- **Endpoint:** `https://kinetixseo.com/mcp/kinetix`
- **Transport:** Streamable HTTP (JSON-RPC 2.0). No SSE endpoint.
- **Auth:** none for the website checks. Account tools use OAuth 2.1 (authorization code + PKCE, dynamic
  client registration, scope `mcp:use`); your client opens the sign-in page for you.
- **Registry:** `com.kinetixseo/mcp` in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.kinetixseo)
- **Docs:** [kinetixseo.com/mcp-server](https://kinetixseo.com/mcp-server?utm_source=github&utm_medium=readme)

The server is hosted by KinetixSEO; there is nothing to install or run locally. This repository holds the
connection config, the agent skill and the registry entry, so clients and directories can read them.

## GEO audit tool: free, no account

Connect the server, then ask your assistant:

> Run a GEO audit of example.com and give me the three fixes that matter most.

`check_ai_search_readiness` checks the home page and returns a score out of 100, with suggested fixes for
what the page misses:

| Dimension | Weight | What it looks at |
| --- | --- | --- |
| Technical accessibility | 30% | AI crawler access in robots.txt, content present in the raw HTML |
| Citability | 25% | An early direct answer, sourced and dated statistics, claims backed by evidence |
| Authority and brand | 20% | Author or organization attribution, one brand name across title, description and H1 |
| Multi-modal content | 15% | Images, video, data tables |
| Structural readability | 10% | A `<main>` landmark, real headings, lists |

Example: kinetixseo.com scored 82 out of 100 on 28 December 2026. It lost most of its points on
multi-modal content (45) and citability (74).

`start_website_check` runs the wider check: the same readiness score plus technical SEO health. To audit
a page other than the home page, use `start_url_audit` (account, spends credits).

The audit measures readiness, not results. No tool can guarantee that an AI engine cites you. More on the
[GEO audit tool page](https://kinetixseo.com/geo-audit-tool?utm_source=github&utm_medium=readme) and in the
[scoring methodology](https://kinetixseo.com/methodology?utm_source=github&utm_medium=readme).

## AI citation tracker: paid plan

KinetixSEO asks AI engines the questions you choose, every week, and records whether the answers name or
cite your site. It covers ChatGPT, Google AI Overviews, Google AI Mode, Gemini, Claude, Perplexity,
Microsoft Copilot, Grok, Meta AI and DeepSeek. You set up keywords on kinetixseo.com, then ask your
assistant:

> Is my site cited for "project management software"? Who gets named instead, and why?

`get_geo_citation_status` returns, for one tracked keyword:

- how often models answering from memory name your site
- how often engines that search the web cite it, per engine, with the number of answers behind each figure
- which competitors are named instead, with the reasons the answers gave

Named from memory and cited by live search are different measurements, so they are reported apart. Reading
the results spends no credits. More on the
[AI citation tracker page](https://kinetixseo.com/ai-citation-tracker?utm_source=github&utm_medium=readme).

## Connect

**Claude Code** (plugin: server + skill in one step)

```bash
claude plugin marketplace add KinetixSEO/kinetixseo-mcp
claude plugin install kinetixseo@kinetixseo
```

Or the server alone:

```bash
claude mcp add --transport http kinetixseo https://kinetixseo.com/mcp/kinetix
```

The website checks work straight away. For the account tools, sign in with `/mcp` in a session or
`claude mcp login kinetixseo` in the shell.

**Claude (claude.ai, desktop app):** Settings → Connectors → Add custom connector, paste the endpoint.
Choose "Sign in when needed", not "No sign-in", or the account tools will not work.

**Cursor:** `~/.cursor/mcp.json`

```json
{ "mcpServers": { "kinetixseo": { "url": "https://kinetixseo.com/mcp/kinetix" } } }
```

**Kiro** (IDE and CLI): the same block in `~/.kiro/settings/mcp.json`.

**Zed:** `settings.json`

```json
{ "context_servers": { "kinetixseo": { "url": "https://kinetixseo.com/mcp/kinetix" } } }
```

**Codex:** MCP servers → Add server → Streamable HTTP, paste the endpoint, leave token and header fields
empty, then Authenticate.

## Tools

### Website checks: no account, no credits

| Tool | What it checks |
| --- | --- |
| `start_website_check` / `get_website_check` | Full check of a home page: SEO health and AI search readiness, scored, findings ranked by priority |
| `check_ai_search_readiness` | How ready a page is to be read and quoted by ChatGPT, Perplexity and Google AI Overviews |
| `check_structured_data` | JSON-LD: parse errors, schema.org types, required properties, conflicting ids |
| `check_meta_tags` | Title and meta description length, canonical, meta robots, H1 |
| `check_robots_and_sitemap` | robots.txt syntax, which AI crawlers are allowed or blocked, sitemap validity and limits |
| `check_security_headers` | HSTS, CSP, frame options, Referrer-Policy, Permissions-Policy, cookie flags |
| `check_ssl_certificate` | Expiry, chain, hostname match, TLS version, HTTP → HTTPS redirect |
| `check_dns_health` | SPF, DKIM, DMARC, nameserver redundancy, MX |
| `check_broken_links` | A live sample of the home page links, plus `target=_blank` links missing `rel=noopener` |
| `check_redirects` | http/https and www/non-www, hop by hop: loops, chains, temporary redirects, downgrades |

### Account tools: sign in with a KinetixSEO account

| Tool | Credits |
| --- | --- |
| `start_url_audit` / `get_url_audit` | Starting an audit spends credits |
| `start_keyword_research` / `get_keyword_research` | Starting research spends credits |
| `start_content_brief` / `get_content_brief` | Starting a brief spends credits |
| `start_llms_txt_generation` / `get_llms_txt` | Starting a generation spends credits |
| `get_geo_citation_status` | Free |
| `get_backlink_summary` | Free (reads stored data, never fetches) |
| `list_tracked_sites` / `list_tracked_keywords` | Free |

Every tool that spends credits states its price in its own description, and the agent skill tells the
model never to start one unless you ask. The `get_*` and `list_*` tools are free.

## Agent skill

[`skills/kinetixseo/SKILL.md`](skills/kinetixseo/SKILL.md) tells an agent how to connect, which tools are
free, the rate limits and the rules it follows (report only what a tool returned, never spend credits
unasked). The live copy is at [kinetixseo.com/SKILL.md](https://kinetixseo.com/SKILL.md); this one is
synced from it weekly by a GitHub Action.

## Workflow skills

Five skills that each do one job with the tools above: which tools to call, in what order, what to
check and when to stop. They write "unknown" instead of guessing when a check fails. The two that spend
credits tell you the price from the tool's own description and wait for your yes, one call per yes.

| Skill | What it does | Account |
| --- | --- | --- |
| [`kinetixseo-site-health`](skills/kinetixseo-site-health/SKILL.md) | Free website check, turned into the three fixes that matter most | No |
| [`kinetixseo-verify-fix`](skills/kinetixseo-verify-fix/SKILL.md) | Re-runs the check behind a fix: fixed, not fixed or cannot tell | No |
| [`kinetixseo-ai-visibility-review`](skills/kinetixseo-ai-visibility-review/SKILL.md) | Weekly review: named from memory, cited by live search, who gets named instead and why | Yes, free |
| [`kinetixseo-page-audit`](skills/kinetixseo-page-audit/SKILL.md) | Audits any URL, not just the home page, into a fix list | Yes, spends credits |
| [`kinetixseo-content-brief`](skills/kinetixseo-content-brief/SKILL.md) | Content brief for a tracked keyword, turned into an outline | Yes, spends credits |

The plugin install above includes them. Without the plugin, download the
[zip](https://kinetixseo.com/mcp-server/claude-skills.zip) and run
`unzip kinetixseo-claude-skills.zip -d ~/.claude/skills`. The weekly Action syncs them from that zip.

## Without the server: geo-audit

[`KinetixSEO/geo-audit`](https://github.com/KinetixSEO/geo-audit) holds seven more free skills: a GEO audit of
any page, AI crawler access, citable content, buyer prompts, a manual AI citation log, who gets cited instead of
you, and checking a fix. They work without an account or this server, and add its scores when it is connected.

## Limits

- Without an account: 30 tool calls per minute per IP address, and a daily number of website checks
  shared by everyone without an account.
- Signed in: 10 to 120 tool calls per minute depending on plan, and your own daily number of checks.
- A site checked in the last 24 hours is answered from that result.

## Files

| File | What it is |
| --- | --- |
| `server.json` | The entry in the official MCP Registry |
| `.mcp.json` | Server config for the Claude Code plugin |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests |
| `skills/kinetixseo/SKILL.md` | The agent skill |
| `skills/kinetixseo-*/SKILL.md` | The workflow skills |

## Links

[Privacy](https://kinetixseo.com/privacy) · [Terms](https://kinetixseo.com/terms) ·
[Security](https://kinetixseo.com/.well-known/security.txt) · [Support](https://kinetixseo.com/contact)

KinetixSEO is built by Aevonix B.V. The files in this repository are MIT licensed; the hosted service
is not open source.
