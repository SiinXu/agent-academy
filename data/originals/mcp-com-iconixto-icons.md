# Iconixto MCP server

Give your AI assistant a real icon library. Iconixto's MCP server lets Claude,
ChatGPT, Cursor, VS Code and other assistants search
[Iconixto](https://www.iconixto.com) and put the right icon straight into your
code, as an inline SVG or as a React component. The assistant uses a
consistent, designed set instead of drawing icons itself.

```
https://api.iconixto.com/mcp
```

No account, no API key, nothing to install. It is a hosted, read-only server
using the Streamable HTTP transport.

## What you can ask

> Add a settings icon and a user icon to the navbar, using Iconixto.

> Find an Iconixto icon for file uploads and use it on the upload button in #8700C6.

> Which Iconixto icons are there for African music? Put a djembe icon in the hero.

The assistant searches the library, picks an icon and writes the code. For
example, it might write this in a React project:

```tsx
import { SettingsLine, UserLine } from "iconixto";

<SettingsLine size={20} />
<UserLine size={20} color="#8700C6" />
```

In any other framework, or in plain HTML, you get the SVG itself, sized and
colored as you asked. By default its color follows the surrounding text
(`currentColor`).

## Connect

### Claude Code

```bash
claude mcp add --transport http iconixto https://api.iconixto.com/mcp
```

### Claude.ai, Claude Desktop and ChatGPT

Add a custom connector in the app's connector settings, using the URL
`https://api.iconixto.com/mcp`.

### Cursor

In `.cursor/mcp.json` (this project) or `~/.cursor/mcp.json` (all projects):

```json
{
  "mcpServers": {
    "iconixto": { "url": "https://api.iconixto.com/mcp" }
  }
}
```

### VS Code

In `.vscode/mcp.json`:

```json
{
  "servers": {
    "iconixto": { "type": "http", "url": "https://api.iconixto.com/mcp" }
  }
}
```

### Other clients

For clients that only run local (stdio) servers, use the
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge:

```json
{
  "mcpServers": {
    "iconixto": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://api.iconixto.com/mcp"]
    }
  }
}
```

### Not connecting?

Some antivirus apps that scan HTTPS traffic, such as Avast and AVG, can block
AI tool servers. Use `https://api.iconixto.com/mcp/stream` instead. It's the
same server at another address. You can also add an exception for
`api.iconixto.com` in the antivirus.

## Tools

All three tools are read-only.

| Tool | What it does | Parameters |
|---|---|---|
| `search_icons` | Finds icons by what they show or are for, best match first | `query` (a few words), `set`, `style`, `limit` (1–50, default 15) |
| `get_icon` | Returns one icon as SVG, plus the React component for free Iconixto icons | `name` (e.g. `"arrow circle left"`), `set`, `style`, `color` (hex), `accent_color` (hex, duo styles), `size` (8–1024 px, default 24) |
| `list_icon_sets` | Lists the sets: what each is for, its styles, what's free, icon counts and categories | none |

`set` is one of `iconixto`, `afriqcons` or `glazicons`. `style` is one of
`line`, `solid`, `duoline`, `duocolor`, `duosolid` or `glass`.

## The icon sets

| Set | What it's for | Free styles | Pro styles |
|---|---|---|---|
| **Iconixto** | About 1,000 UI icons for apps, websites and dashboards | Line, Solid | Duo line, Duo color, Duo solid |
| **Afriqcons** | African culture icons, rare elsewhere: instruments (djembe, talking drum, kora), masks, landmarks, household items, maps | Line | Duo line, Duo color |
| **Glazicons** | Colorful glass-style (glassmorphism) icons | Glass | none |

Free icons come back as ready-to-use code. For a Pro icon, the assistant gets
a preview and a link to [Iconixto Pro](https://www.iconixto.com/pricing).
With a license, you can generate Pro icons as React components with
`npx iconixto pro --key YOUR-LICENSE-KEY`.

## Other ways to use Iconixto

- **Website:** [iconixto.com/icons](https://www.iconixto.com/icons) to search,
  customise and download SVG or PNG.
- **React:** `npm install iconixto` ([docs](https://www.iconixto.com/docs)).
- **Figma:** the [Iconixto plugin](https://www.figma.com/community/plugin/1720453564768371402).
- **For AI tools that browse:** [llms.txt](https://www.iconixto.com/llms.txt)
  and the [full icon index](https://www.iconixto.com/llms-full.txt).

## Privacy and limits

- The server only reads the public icon library. It sees only what your
  assistant sends to its tools (search words, icon names, colors and sizes),
  never your conversation or your files.
- We log searches, the icons returned, the assistant's name and a
  daily-changing anonymous ID, so we can improve the library. IP addresses are
  not stored. See the [privacy policy](https://www.iconixto.com/privacy).
- There is a fair-use limit of 120 requests per minute per IP address.

## License

The icons are covered by the [Iconixto terms](https://www.iconixto.com/terms).
You may use free styles in personal and commercial projects. Don't resell
or redistribute the icons as standalone assets.

This repository holds documentation and configuration examples only, under
the [MIT license](LICENSE). The MIT license doesn't cover the Iconixto icons,
artwork or brand, or the hosted server at `https://api.iconixto.com/mcp`.
Iconixto runs the server, and the terms above cover the icons.

## Support

Questions or a missing icon? Open an issue here or email
[info@iconixto.com](mailto:info@iconixto.com).
