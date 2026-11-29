# EasyMCP: Shopify connector for ChatGPT and Claude

EasyMCP is a Shopify app that lets you manage your store by chat. It works in ChatGPT, and also in Claude, Cursor and other MCP clients.

- Website: https://easymcp.net
- MCP endpoint: `https://easymcp.net/mcp-shopify.ashx` (streamable HTTP, OAuth)
- Setup guide: https://easymcp.net/setup

EasyMCP is made by Anderseen OÜ, Estonia. It is a third-party app and is not affiliated with OpenAI, Google or Shopify.

## What you can do

- Update many products at once: descriptions, and price changes by collection
- Create collections and assign products
- Write pages and blog posts, and generate images
- Edit your theme. Changes go to a theme draft. EasyMCP never publishes live; you publish in Shopify admin
- Connect Google Search Console and GA4 to see what searches and pages bring traffic
- Move a WordPress site to Shopify, with SEO redirects
- Use the built-in Shopify guides

## Price

$3.90 per month, with a 30-day free trial. Billed through Shopify. Free on development stores. It works with the free ChatGPT plan.

## Set up in ChatGPT

1. Install EasyMCP from the Shopify App Store.
2. In ChatGPT open Plugins, then Add, then Add custom MCP server.
3. Name: `EasyMCP`. URL: `https://easymcp.net/mcp-shopify.ashx`. Authentication: OAuth.
4. Tick "I understand and want to continue", then choose "Create as a plugin".
5. Click Connect EasyMCP, enter your store address (`your-store.myshopify.com`) and click Allow.
6. Test with: `With EasyMCP, list my themes.`

Full steps with pictures: https://easymcp.net/setup

## Safety

- ChatGPT usually asks before it changes or deletes something. Read the request before you approve.
- EasyMCP cannot restore deleted items.
- To disconnect, remove the plugin under Connected apps in ChatGPT, or uninstall the app in Shopify.

## Links

- Contact: https://easymcp.net/contact.aspx
- Privacy: https://easymcp.net/privacy.aspx
- Terms: https://easymcp.net/terms.aspx
- Security: [SECURITY.md](SECURITY.md)

This repository holds documentation only. The server code is not published here.
