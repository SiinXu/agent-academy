# Fontsona

Ask an AI tool for a page with no font named and it picks one for you. Fontsona lets it ask first.

![The same example page twice: on the left in Inter, on the right in the fonts of a preset](https://raw.githubusercontent.com/fontsona/fontsona-plugin/main/assets/before-after.png)

*An example page. Only the fonts changed.*

You choose fonts, sizes and spacing once at [fontsona.ai](https://fontsona.ai): fonts you hold a licence for, or open-source ones from more than 3,500 families. When your AI tool builds a page, a slide or a document, it reads that choice through this MCP server and gets the CSS for it. Text in Chinese, Japanese, Korean, Cyrillic, Arabic, Devanagari or Thai gets a font of its own, matched to the Latin one in size, weight and baseline.

The server runs at `https://fontsona.ai/mcp`, so there is nothing to host and no key to paste. This repository holds the instructions and the plugin for Claude Code, not the server's code.

## Connect

**VS Code**: open [this install link](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522fontsona%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Ffontsona.ai%252Fmcp%2522%257D) and press *Install*. Or run *MCP: Add Server* from the Command Palette, choose *HTTP* and enter `https://fontsona.ai/mcp`.

**GitHub Copilot CLI**

```
copilot mcp add --transport http fontsona https://fontsona.ai/mcp
```

**Claude Code**

```
/plugin marketplace add fontsona/fontsona-plugin
/plugin install fontsona@fontsona
```

Then type `/mcp`, choose fontsona and sign in. If you have added the server before with `claude mcp add`, remove that one first (`claude mcp remove fontsona`), so the tools are not there twice.

**Claude, ChatGPT, Codex, Gemini CLI, Antigravity**: the steps are in the [docs](https://fontsona.ai/docs/).

When the server starts for the first time, your browser opens a page where you sign in, with Google or an e-mailed link, and approve. If you have no account yet, this makes a free one.

## Things to ask

- "Make a one-page landing page for a tea brand, in Chinese and English. Use fonts from Fontsona."
- "Which open-source fonts are closest to Inter?"
- "Can Playfair Display set this headline: 新品发布 · Spring Launch? Check it with Fontsona."

If you have no fonts of your own yet, start from one of the [123 ready-made sets](https://fontsona.ai/presets/).

## The main tools

- `get_profile` reads the presets you saved, so that "use preset 2" works.
- `resolve` turns a preset, the languages of the page and its kind into a font and weight for each role, one stylesheet, and the problems to tell you about, such as missing characters.
- `search` finds fonts by mood, look or use, among yours and the open-source ones.
- `similar` finds the families closest to an open-source font or one of yours.
- `get_font_card` returns what we measured in a font and what it suits.
- `check` says whether a font has the characters and weights a text needs.
- `save_preset` saves a preset, when you ask for it.
- `report_usage` adds what was made to the Activity page of your account.

The last two write to your Fontsona account. The others only read.

## Questions people ask

### Is there an MCP server that gives Claude and ChatGPT my own licensed fonts?

This one does. Upload the fonts you hold a licence for, or register a font by name where its licence forbids uploading. Your AI tool then gets the CSS and, where a font may be embedded, links to its files that work for 24 hours. Two others bring brand fonts to Claude: Monotype's Enterprise connector, for companies with a Monotype Fonts library, and Canva's, for designs made inside Canva. We [compared ten font MCP servers](https://fontsona.ai/guides/font-mcp-servers-compared/).

### Which MCP server suggests font pairings?

Say what the page is for. If you have no preset yet, `resolve` picks one of 123 ready-made sets: fonts and weights for headings, body text, captions and code that go together. To find a partner for one Latin font, the [Font Pairing Stylist](https://fontsona.ai/tools/font-pairing/) on our site offers eight, with its reasons. In Figma, [our plugin](https://fontsona.ai/docs/#figma) writes a set into the file as text styles and variables.

### Which MCP servers do I need for front-end design?

Fontsona covers the type and nothing else. It goes beside a server for the design file, such as Figma's, one for components, such as shadcn/ui's, and one for the browser, such as Playwright's. If you only use Google Fonts and want quick picks, a small Google Fonts server is enough.

### Can I use my own font in a Claude artifact?

Yes, if the font is inside the artifact. A link to a font on your own website or on Adobe Fonts is blocked there and shows no error: we tested both on 25 December 2026. With this server, the CSS Claude gets can carry a small cut of your font, with only the letters the page shows. See [custom fonts in Claude](https://fontsona.ai/guides/custom-fonts-in-claude/) and [in ChatGPT](https://fontsona.ai/guides/custom-fonts-in-chatgpt/).

### How do I keep our brand fonts the same in Claude Code, Codex and other coding agents?

Connect each of them to the same account. "Use preset 2" then means the same fonts in all of them. Without a server, put the WOFF2 files in the project, load them in one stylesheet, and name that stylesheet in `CLAUDE.md` or `AGENTS.md`. We tried five ways to place a font file, and one of them lost the font although the build succeeded: [brand fonts in coding agents](https://fontsona.ai/guides/brand-fonts-coding-agents/).

### Why do pages made with AI look the same?

With no font named, the tool picks one out of habit. Inter was on 37 of the 103 pages [we counted in November 2026](https://fontsona.ai/guides/ai-default-fonts/). The pages' fonts, the prompts and the scripts are in [a repository of their own](https://github.com/ChiZhangcn/ai-default-fonts). The design skills that say "avoid Inter" mostly name the same eight other fonts. Here are [19 that are close to Inter and in neither group](https://fontsona.ai/guides/font-instead-of-inter/).

### Why do Russian headings or Japanese text come out in another font?

Of the 37 Latin fonts that AI-made pages and design skills name most, 24 have no Russian letters, so the browser takes those from the next font in the list. Japanese text takes Chinese shapes when a Chinese font is named first. `resolve` names a font for each language of the page. More on [Russian headings](https://fontsona.ai/guides/russian-headings-fallback/) and on [one character drawn five ways](https://fontsona.ai/guides/han-unification/).

### How do I find missing characters, faux bold or a font that may not be embedded?

`check` says whether a font has every character and weight a text needs, and `resolve` warns about the same and about fonts that may not be embedded. For a page that is already made, [three tests](https://fontsona.ai/guides/ai-font-looks-wrong/) tell a font that never loaded, a faked bold and a missing character apart. Chrome's list of rendered fonts doesn't: in the last two cases it names the font you asked for.

## What is sent, and what it costs

- **Sent**: what each call needs, such as the kind of page, the words to check or a font's name. The text you have checked and the words of a search are not kept. Each call is listed on your Activity page with a one-line summary. The [Privacy Policy](https://fontsona.ai/privacy/) has the details.
- **On your computer**: the plugin has no hooks, scripts or commands of its own. When you keep a page that uses your own fonts, your assistant may save those font files beside it. For a PowerPoint file it may run our npm package, which puts Google Fonts families inside it.
- **Cost**: calls are free on every plan. The free plan holds 3 font families of your own and 3 presets. The paid plans are on the [pricing page](https://fontsona.ai/pricing/).

Fontsona does not sell or grant font licences. Each font keeps its own.

## Remove it

- VS Code: run *MCP: Show Installed Servers*, right-click fontsona and choose *Uninstall*.
- Copilot CLI: `copilot mcp remove fontsona`
- Claude Code: `/plugin uninstall fontsona@fontsona`

To end its access as well, disconnect it on the Connect page of your account.

## More

- [Docs](https://fontsona.ai/docs/)
- [Type Guides](https://fontsona.ai/guides/): choosing, pairing and licensing fonts, most of them with our own measurements
- [AI default fonts](https://github.com/ChiZhangcn/ai-default-fonts): which fonts ChatGPT, Gemini and Claude put on a web page when none is named, as data
- [Font Tools](https://fontsona.ai/tools/): [name the font in a picture](https://fontsona.ai/tools/identify-font/) or [on a website](https://fontsona.ai/tools/website-font-finder/), [find a free font close to a paid one](https://fontsona.ai/tools/similar-fonts/), [examine one font before you use it](https://fontsona.ai/tools/font-checkup/)

Questions and faults: open an issue here or write to hello@fontsona.ai. The files in this repository are under the MIT licence; the Fontsona service itself is not open source.
