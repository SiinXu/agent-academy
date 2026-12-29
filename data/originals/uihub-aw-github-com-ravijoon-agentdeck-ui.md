# Agentdeck UI

Free, open source base components from the [Agentdeck](https://agentdeck.shop) UI kit. React + Tailwind CSS + Radix, written the shadcn/ui way: you copy the source into your app and own it. Every design token has a light and a dark value.

[![A run trace screen from the full Agentdeck kit. See it at agentdeck.shop](docs/full-kit-banner.jpg)](https://agentdeck.shop)

The screen above is from the paid [Agentdeck kit](https://agentdeck.shop). The components below are free and in this repository.

![Agentdeck UI components](.github/preview-light.png)

## Components

| File | Components |
| --- | --- |
| `button.tsx` | Button (primary, secondary, ghost, subtle, danger, link · sm, md, lg), IconButton |
| `badge.tsx` | Badge (6 tones × subtle, outline, solid, optional dot) |
| `input.tsx` | Input (leading/trailing slots, 3 sizes), Textarea, Select, Field |
| `controls.tsx` | Checkbox, Switch, Progress, Skeleton, Separator, Kbd, Spinner |
| `avatar.tsx` | Avatar (person, agent, team · 6 sizes), AvatarGroup |
| `card.tsx` | Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter |
| `tabs.tsx` | Tabs (underline, pill, counts), SegmentedControl |
| `table.tsx` | Table, THead, TBody, TR, TH, TD |
| `overlay.tsx` | Dialog (centered or side sheet), Tooltip, Alert, Toast, EmptyState |

Plus `tokens.css` (every token as a CSS variable), a Tailwind preset that maps the tokens to utilities, the Geist fonts and a `setTheme()` helper.

## Install with the shadcn CLI

This repository is a shadcn registry. Add a component to your project with one command:

```bash
npx shadcn@latest add ravijoon/agentdeck-ui/button
```

The CLI also installs the theme and utils items that the component needs.

Available items: `theme`, `utils`, `button`, `badge`, `input`, `controls`, `avatar`, `card`, `tabs`, `table`, `overlay`.

Note: the theme uses a Tailwind CSS v3 preset (`tailwind.preset.cjs`). Add it to the `presets` array in your Tailwind config.

The CLI does not copy the Geist font files. Copy `public/fonts` from this repository into your `public` folder.

## Run the docs locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # type-check and production build
```

## Use it in your app

1. Install the dependencies:

   ```bash
   npm i @radix-ui/react-checkbox @radix-ui/react-dialog @radix-ui/react-slot @radix-ui/react-switch @radix-ui/react-tabs @radix-ui/react-tooltip class-variance-authority clsx tailwind-merge lucide-react
   ```

2. Copy `src/styles`, `src/lib`, `src/components/ui`, `public/fonts` and `tailwind.preset.cjs` into your project. Make sure the `@/` alias points at your `src` folder.
3. Add the preset to your Tailwind config:

   ```js
   module.exports = {
     presets: [require('./tailwind.preset.cjs')],
     darkMode: ['selector', '[data-theme="dark"]'],
     content: ['./src/**/*.{ts,tsx}'],
   };
   ```

4. Import `src/styles/globals.css` once at the root, then use the components:

   ```tsx
   import { Button } from '@/components/ui/button';
   import { Badge } from '@/components/ui/badge';

   <Button variant="primary">Deploy</Button>
   ```

`components.json` is included, so the shadcn CLI can add more primitives that pick up the same tokens.

## Theming

`setTheme('dark')` from `src/lib/theme.ts` sets `data-theme` on `<html>` and every token swaps at once. To rebrand, change the `--accent-*` values in `src/styles/tokens.css`.

## Free vs. full kit

This repository holds the general-purpose base components. The [full Agentdeck kit](https://agentdeck.shop) adds the AI and agent components (run status, traces, tool calls, approvals, evals, chat), charts, app shell and command palette, 130+ desktop, tablet and mobile screens, five industry packs and the Figma file.

## License

[MIT](LICENSE). The Geist fonts are under the SIL Open Font License and Lucide icons under ISC; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
