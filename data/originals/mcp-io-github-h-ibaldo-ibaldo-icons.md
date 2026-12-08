# Ibaldo Icons

[![Icons are opinions. Pick yours.](static/og.png)](https://icons.ibald.ooo)

**Icons are opinions. Pick yours.**

Most icon sets decide what a bell looks like. Ibaldo Icons draws it seven ways, by hand. Over 6,000 line icons by one designer, and growing, with several drawings for many ideas and 36 faces instead of one default person. Options, not defaults.

Every icon is named, described and tagged, so your AI agent can search by meaning and show you the options too.

[Browse the icons](https://icons.ibald.ooo) · [Connect the MCP](https://icons.ibald.ooo/mcp) · [Packages](https://icons.ibald.ooo/packages)

## Give your agent the library

A free, hosted MCP server. No account, no key, nothing to install.

```
https://icons.ibald.ooo/mcp
```

Claude Code:

```bash
claude mcp add --transport http ibaldo-icons https://icons.ibald.ooo/mcp
```

Cursor, VS Code, Claude Desktop and others: one-click buttons and setup on [icons.ibald.ooo/mcp](https://icons.ibald.ooo/mcp). Listed in the official MCP Registry as `io.github.h-ibaldo/ibaldo-icons`.

Then ask in plain words:

> Our sidebar icons look generic. Replace them with Ibaldo Icons that match the labels.

## Use it in code

| Framework | Package |
| --- | --- |
| React | [`@ibaldo/icons-react`](https://www.npmjs.com/package/@ibaldo/icons-react) |
| Svelte | [`@ibaldo/icons-svelte`](https://www.npmjs.com/package/@ibaldo/icons-svelte) |
| Vue | [`@ibaldo/icons-vue`](https://www.npmjs.com/package/@ibaldo/icons-vue) |
| React Native | [`@ibaldo/icons-react-native`](https://www.npmjs.com/package/@ibaldo/icons-react-native) |

```bash
npm install @ibaldo/icons-react
```

```jsx
import { Bell, Gear } from '@ibaldo/icons-react';

<Bell />
<Gear size={32} strokeWidth={2} color="#0900FF" />
```

Same names in every package. Props: `size` (24), `color` (`currentColor`), `strokeWidth` (1.5). Tree-shakeable and typed. Every icon is also available as plain SVG on the site.

## Missing an icon?

[Request it](https://icons.ibald.ooo/request-icon). The library grows from requests, not from a checklist.

## Contributing to the library

The icons are drawn by one person, so new designs come from requests rather than pull requests. Bug reports and fixes to the site, packages or MCP are welcome. How icons go from Illustrator to the site and packages is in [docs/PIPELINE.md](docs/PIPELINE.md).

## License

MIT. Free for personal and commercial use. See [LICENSE](LICENSE).

Designed by [Henrique Ibaldo](https://www.ibald.ooo).
