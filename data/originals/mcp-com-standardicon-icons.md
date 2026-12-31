# The Standard Icon Set

> This is the public copy of the Standard Icon source. The icons, the `standardicon` CLI, `@standardicon/react` and `@standardicon/mcp` all build from it. The website's typeface, Polymath, is licensed and isn't included, so the site itself (`npm run build`) needs those fonts in `app/fonts`.

About 1,500 free SVG line icons, drawn on a 16px grid and released under the MIT license. Each icon is one drawing that works at any size, and its line grows with it, like text.

Browse the set at [standardicon.com](https://standardicon.com).

This is an alpha. Names, sizes and defaults may change before 1.0.0, so pin versions.

## Install and use

In a React project, use the components. Only the icons you import are bundled.

```sh
npm install @standardicon/react
```

```tsx
import { ClockIcon, TrashIcon } from '@standardicon/react';

<ClockIcon size={20} />
<TrashIcon strokeWidth={1.5} title="Delete" />
```

Anywhere else, use the CLI to copy SVG files into your project. It is a build-time tool, so install it as a dev dependency or run it with `npx`.

```sh
npm install --save-dev standardicon
npx standardicon add arrow-up check search --out src/icons
npx standardicon get arrow-up --size 20      # print one SVG
npx standardicon search "bell with a plus"   # find an icon by meaning
npx standardicon from lucide x Trash2        # our name for another set's icon
```

Or fetch a file directly: `curl -fsS https://standardicon.com/svg/arrow-up.svg`.

For AI apps that can't run commands, such as Claude Desktop, there is an optional MCP server, `@standardicon/mcp`. A coding agent that can run commands should use the CLI.

```sh
claude mcp add standardicon -- npx -y @standardicon/mcp
```

Icons draw in `currentColor`, so they take the color of the text around them. Package details are in [`packages/react`](packages/react/README.md), [`cli`](cli/README.md) and [`packages/mcp`](packages/mcp/README.md).

## Picking a size

Any size works. The default is 18. Pick the size from the text the icon sits beside, at about 1.25 times the text size:

| Text | Icon |
| --- | --- |
| 12 to 13px | 16 |
| 14 to 15px | 18 (the default) |
| 16 to 17px | 20 |
| 18 to 19px | 22 |
| 20 to 21px | 24 |

A sidebar title or heading in larger type needs a larger icon than the items under it. Every size is the same drawing scaled up, so one SVG file works at any size: set its `width` and `height`.

## The line

The line is a stroke width on the 16px grid, 1.333 by default. It grows with the icon:

| Size | Line |
| --- | --- |
| 16 | 1.33px |
| 18 | 1.5px |
| 24 | 2px |

Set the stroke width to make every icon lighter or heavier: `strokeWidth` in React, `--stroke-width` in the CLI, or the `stroke-width` attribute on the `<svg>`. An absolute stroke width (`absoluteStrokeWidth`, `--absolute-stroke-width`) holds the line at that many pixels at any size. Small filled parts, such as dots, stay as drawn.

## Links

- [standardicon.com](https://standardicon.com)
- [For agents](https://standardicon.com/agents/)
- [Changelog](https://standardicon.com/changelog/)
- [llms.txt](https://standardicon.com/llms.txt), and [SKILL.md](skills/standard-icon/SKILL.md) for agent skills (`npx skills add Standard-Icon/standardicon`)

To keep using the set in a project, add this line to its `AGENTS.md` or `CLAUDE.md`:

> Use The Standard Icon Set for every icon: `@standardicon/react` in React projects, otherwise `npx standardicon add <name>`. Find names with `npx standardicon search <words>` before adding an icon from anywhere else.

## Requests and bugs

Use the issue templates: [icon request](../../issues/new?template=icon-request.yml) or [bug report](../../issues/new?template=bug.yml). Search the set first, since the icon may exist under another name.

## Security

Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md). Don't open a public issue.

## License

MIT, for the icons and the code. See [LICENSE](LICENSE). The name and logo of The Standard Icon Set, and the Polymath typeface used on standardicon.com, are not covered by the license.

## Working on this repo

```sh
npm install
npm test            # CLI, MCP and React package tests
npm run generate    # writes public/ and skills/standard-icon/SKILL.md
npm run check       # checks every SVG
node packages/react/build.mjs
node packages/mcp/build.mjs
```

`icons/icons.json` is the source of truth: each icon's 16px master. `lib/icon.mjs` builds every SVG from it, at any size and stroke width, and the site, the raw SVGs and the packages all use the same data. Run `npm run generate` after changing icons, because the committed skill is tested against it.

The website itself (`npm run build`) needs the Polymath font files in `app/fonts`. They are licensed and not included in this repo.
