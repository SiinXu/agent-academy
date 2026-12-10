# Marketing Audit for Claude Code & MCP

**Ask your AI agent "Is Consent Mode v2 set up on these 40 client sites?" or "Which of our ad landing pages are broken?" and get a ranked fix list plus a client-ready report.**

Two audits, usable from Claude Code (as a plugin) or any MCP client:

| Tool | What it checks | Price |
|---|---|---|
| **Tracking & Consent Auditor** | GA4, Google Tag Manager, Google Ads, Meta, TikTok, LinkedIn, Microsoft and Pinterest tags · 18 cookie banners (CMPs) · Google Consent Mode v2 · server-side GTM · AI-crawler rules in robots.txt · llms.txt | $0.005 per site |
| **Ad Landing Page Checker** | 404s and soft 404s · redirect loops · lost UTM / gclid · sold-out products · forms and buy buttons missing on mobile · wrong tracking IDs · pixels firing before consent | $0.005 per page |

Both run as [Apify](https://apify.com/hammond_digital) Actors through Apify's official hosted MCP server. You only pay for sites that load; unreachable sites are free. Apify's free plan includes monthly credit that covers about 1,000 checks.

![Tracking & consent audit report](docs/tracking-audit-report.png)

## Install in Claude Code (2 commands)

```
/plugin marketplace add hammonty/marketing-audit-mcp
/plugin install marketing-audit@hammond-digital
```

Then run `/mcp`, pick `marketing-audit` and sign in to Apify in the browser (a free account works). Done.

**Try it:** *"Audit tracking and consent on example.com and example.org"* or *"Check these landing pages for broken pages and lost UTMs: …"*

The plugin connects Apify's hosted MCP server (`mcp.apify.com`, limited to these two Actors) and adds two skills (`tracking-audit`, `landing-page-check`) that tell Claude which Actor to run, cap the cost of every run and answer with the verdict first.

## Use with any other MCP client

Server URL limited to these two tools (OAuth sign-in, no token in your config):

```
https://mcp.apify.com/?tools=hammond_digital/marketing-tracking-auditor,hammond_digital/revenue-journey-inspector
```

Claude Code without the plugin:

```bash
claude mcp add --transport http apify "https://mcp.apify.com/?tools=hammond_digital/marketing-tracking-auditor,hammond_digital/revenue-journey-inspector"
```

If your client can't do OAuth, send an [Apify API token](https://console.apify.com/settings/integrations) as `Authorization: Bearer <token>`. Keep the token out of repositories.

## What you get back

- **A verdict first:** "2 of 6 sites have a consent gap. Start with: add a cookie banner."
- **Fixes ranked by urgency**, each with why it matters and the effort (S / M / L).
- **A table per site:** analytics, ad platforms, consent banner, Consent Mode.
- **A white-label HTML report** with your client's and your agency's name, ready to send or print to PDF.

![Ad landing page report](docs/landing-page-report.png)

## Good uses

1. **Monthly client checks:** every client domain in one run, about $0.20 for 40 sites.
2. **Before and after a site relaunch:** catch lost tags, broken redirects and dropped UTMs.
3. **Agency prospecting:** rank a list of business websites by tracking problems, then offer a fix.
   Uses public website data only and returns no contact details. In Germany and much of the EU, advertising by
   email needs the recipient's prior consent, also between businesses.

## Honest limits

- The tracking audit reads page HTML. Tags fired only from inside a GTM container are not visible (the container is detected). "Not found" means "not in the page source".
- The landing page checker runs from a data centre. Geo-blocks or bot protection can change what it sees.
- Pages blocked by a site's robots.txt are skipped and not charged. Technical checks, not legal advice.

## Links

- [Tracking & Consent Auditor on Apify](https://apify.com/hammond_digital/marketing-tracking-auditor)
- [Ad Landing Page Checker on Apify](https://apify.com/hammond_digital/revenue-journey-inspector)
- Questions or bugs: open an issue in this repository.

[Privacy](PRIVACY.md): the publisher receives no data; everything runs in your own Apify account.

MIT licensed (this repository: plugin, skills and config). The Actors are paid services on Apify.
