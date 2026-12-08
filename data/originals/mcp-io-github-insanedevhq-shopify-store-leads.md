# insanedev MCP servers

Remote MCP servers for the insanedev Actors on Apify. Each one runs on Apify's hosted MCP server
(`mcp.apify.com`), so there is nothing to install: add the URL to your MCP client and sign in with your Apify account.

| Server | What it does | MCP URL |
| --- | --- | --- |
| [Shopify Store Leads](shopify-store-leads/) | Shopify stores by country, installed apps, theme or brand, with public e-mails, phones and social profiles | `https://mcp.apify.com/?tools=insanedev/shopify-store-list` |
| [1688 Scraper](1688-scraper/) | 1688.com (Alibaba China wholesale) products and suppliers by keyword, offer link or photo | `https://mcp.apify.com/?tools=insanedev/1688-scraper` |
| [Contact Details Scraper](contact-details-scraper/) | Emails by role, phones, socials, legal name, address and VAT from company websites | `https://mcp.apify.com/?tools=insanedev/contact-details-scraper` |
| [WooCommerce Store Leads](woocommerce-store-leads/) | WooCommerce stores by country, niche, plugin or theme, with public emails, phones and socials | `https://mcp.apify.com/?tools=insanedev/woocommerce-store-leads` |
| [1688 Supplier Finder](1688-supplier-finder/) | The 1688 factories behind a product link or photo, sorted by landed cost and margin | `https://mcp.apify.com/?tools=insanedev/1688-supplier-finder` |
| [Tennis Odds & Stats](tennis-data/) | ATP, WTA, Challenger and ITF scores, stats, point-by-point, H2H and odds from up to 175 bookmakers | `https://mcp.apify.com/?tools=insanedev/tennis-data` |
| [Instagram Reels Transcript](instagram-reels-transcript/) | Instagram reels to text with the hook, timestamps, SRT and language | `https://mcp.apify.com/?tools=insanedev/instagram-reels-transcript` |

Runs are billed to your own Apify account at the Actor's Store price. Apify gives every account $5 of free usage a month.

## Connect

Claude (claude.ai or Claude Desktop): Settings → Connectors → Add custom connector, paste the URL and sign in to Apify.

Claude Code:

```bash
claude mcp add --transport http shopify-store-leads "https://mcp.apify.com/?tools=insanedev/shopify-store-list"
```

Cursor, VS Code and other clients that take a JSON config:

```json
{
  "mcpServers": {
    "shopify-store-leads": {
      "url": "https://mcp.apify.com/?tools=insanedev/shopify-store-list"
    }
  }
}
```

If your client has no OAuth support, add the header `Authorization: Bearer <your Apify API token>`. The token is in
[Apify Console → Settings → API & Integrations](https://console.apify.com/settings/integrations).

## License

MIT for this repository (configuration and docs). The Actors themselves are paid services on Apify.
