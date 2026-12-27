# UIX Icons for AI assistants (MCP)

Search 23,000+ original icons by meaning and get the exact one as SVG. Three styles are free and MIT licensed: Regular Rounded, Regular Sharp and Solid. Twelve more come with UIX Pro.

This MCP server lets an AI assistant pick a real UIX icon by its exact name, then fetch it as SVG, a React (JSX) component or a URL. The assistant searches first and only uses names the search returns, so it never invents an icon that does not exist.

## Add it

Claude Code:

```bash
claude mcp add uix-icons -- npx -y @uixicons/mcp
```

Claude Desktop, Cursor and other clients (`mcpServers` in the client config):

```json
{
  "mcpServers": {
    "uix-icons": {
      "command": "npx",
      "args": ["-y", "@uixicons/mcp"]
    }
  }
}
```

That is all the free styles need: no account and no key. It runs on Node 18 or newer.

For the Pro styles, add your licence key next to `args`:

```json
"env": { "UIX_LICENSE_KEY": "UIX-XXXX-XXXX-XXXX-XXXX" }
```

## Try it

Ask your assistant:

- "Find an icon for a delivery truck and give me the SVG."
- "Add icons to this settings menu. Use UIX Icons, Solid."
- "Get the calendar icon as a React component, 20 px."

## Tools

| Tool | What it does |
|---|---|
| `search_icons({query, style?, limit?})` | Finds icons by meaning (name, synonyms, tags). Returns real names, best match first. |
| `get_icon({name, style?, format?, size?, color?})` | Returns one icon. `format` is `svg` (default), `jsx` or `url`. `size` is 8 to 512 px, `color` any CSS color. |
| `list_icon_styles()` | Lists the style ids with their tier, `free` or `pro`. |

Only names returned by `search_icons` exist. A name that is not in the library is refused with the closest real names.

## On Glama

[![UIX Icons MCP server](https://glama.ai/mcp/servers/mdrakibshekh/uix-icons-mcp/badges/score.svg)](https://glama.ai/mcp/servers/mdrakibshekh/uix-icons-mcp)

See the [UIX Icons listing on Glama](https://glama.ai/mcp/servers/mdrakibshekh/uix-icons-mcp) to browse the tools and check the quality score.

## Settings

| Variable | Meaning |
|---|---|
| `UIX_LICENSE_KEY` | UIX Pro licence key. Pro styles are fetched from `https://uixicons.com/api/icon/<style>/<name>.svg`, which checks that the key is an active Pro licence (subscription or one-time). |
| `UIX_ICONS_DIR` | A folder with `svg/<style>/<name>.svg` and `search/icons.search.json`, from `node src/publish.mjs build`. With it the free styles work offline. Without it they are fetched from the site. |
| `UIX_ICONS_ORIGIN` | The site to fetch from. Default `https://uixicons.com`. |

## License

MIT for this server and the free styles (Regular Rounded, Regular Sharp, Solid). The Pro styles need a paid Pro licence, a subscription or a one-time licence per seat.
