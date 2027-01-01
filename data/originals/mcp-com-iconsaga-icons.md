<p align="center">
  <a href="https://iconsaga.com"><img src="assets/readme/readme-1-hook-1600x800.png" width="880" alt="IconSaga: 5,527 free icons. IconSaga's icon sets and a grid of its icons on a dark stage, with iconsaga.com."></a>
</p>

# IconSaga

**Icons that match. In your colors.**

IconSaga has <!-- sync:icons -->5,527<!-- /sync --> free icons for your website, slides and documents, all drawn in one style so they belong together.

**Use them yourself, or let your AI pick them for you.**

- **Yourself:** find an icon at [iconsaga.com](https://iconsaga.com), choose your colors, then copy it into your slides or download it.
- **With your AI:** connect IconSaga once to the AI that builds your website. Then just ask, in your own words and your own language: *"add an icon to each feature card, in our brand colors."* Your AI finds icons that fit and puts them in.

## See it in action

<p align="center">
  <a href="https://youtu.be/cNZ1gJO2w-A"><img src="assets/readme/readme-4-demo-1600x900.png" width="880" alt="Watch the IconSaga demo on YouTube (1:23): Icons that match. In your colors. 5,527 icons in 62 sets, line, solid and duo. Free, no credit line."></a>
</p>

<p align="center"><a href="https://youtu.be/cNZ1gJO2w-A">Watch the demo on YouTube</a> (1:23) · <a href="https://youtu.be/H1BwibkKLDE">Thai version</a></p>

<p align="center">
  <img src="assets/readme/readme-2-colors-1600x800.png" width="880" alt="Pick your brand colors. Every icon follows. IconSaga's color picker with ready color pairs, and a page of icons shown in the chosen colors.">
</p>

## Connect your AI

<p align="center">
  <img src="assets/readme/readme-3-mcp-1600x800.png" width="880" alt="Let your AI pick icons via MCP. Claude Code, Codex and Cursor, and a chat where the AI finds three cloud backup icons in your colors.">
</p>

It takes about a minute. Your tool asks you to sign in to IconSaga once, and a free account is enough.

### Claude

The easiest way: **[add IconSaga from Claude's directory](https://claude.ai/directory/iconsaga)** and click Connect. You sign in to IconSaga once (a free account is enough), then ask Claude for icons in your own words.

### Claude Code

Run this once in your terminal:

<!-- sync:connect:claude-code -->
```bash
claude mcp add --transport http iconsaga https://iconsaga.com/mcp/account
```
<!-- /sync -->

Then type `/mcp` in Claude Code, choose iconsaga and sign in. After that, ask Claude for icons in your own words.

### Codex

Run this once in your terminal:

<!-- sync:connect:codex -->
```bash
codex mcp add iconsaga --url https://iconsaga.com/mcp/account
```
<!-- /sync -->

Your browser opens so you can sign in. If it doesn't, run `codex mcp login iconsaga`. After that, ask Codex for icons in your own words.

### Cursor

**[Add IconSaga to Cursor][add-to-cursor]**. Cursor opens and asks you to confirm, then to sign in once.

<!-- sync:cursor-ref -->
[add-to-cursor]: https://cursor.com/install-mcp?name=iconsaga&config=eyJ1cmwiOiJodHRwczovL2ljb25zYWdhLmNvbS9tY3AvYWNjb3VudCJ9
<!-- /sync -->

<details>
<summary>Or add it by hand</summary>

Put this in `.cursor/mcp.json` in your project:

<!-- sync:connect:cursor -->
```json
{
  "mcpServers": {
    "iconsaga": {
      "url": "https://iconsaga.com/mcp/account"
    }
  }
}
```
<!-- /sync -->

</details>

### Any other AI tool that supports MCP

MCP is the standard way for an AI tool to use another service. If your tool has a place for connectors or MCP servers, add IconSaga there:

<!-- sync:connect:builders -->
```text
In the tool's connectors or integrations, add a custom MCP server:
Name: IconSaga
URL: https://iconsaga.com/mcp/account
Then sign in when the tool asks. (If it can't open a sign-in page: https://iconsaga.com/mcp with a personal key, below.)
```
<!-- /sync -->

### Keep your AI on track (optional)

Paste a few lines of instructions into your project once, so your AI keeps using IconSaga the same way every time: one style for the whole site, and your colors. **[What to paste, and where](ai/README.md)**

### How much your AI can use

Searching is free, with or without an account. To fetch icons, your AI needs an account: a free one gives it <!-- sync:free-ai-icons -->50<!-- /sync --> icons a month, and Pro has no monthly limit. These limits start on January 9, 2027; until then your AI can fetch more, with or without an account. **[Sign in, or connect with a key](docs/connect-with-your-account.md)**

## What to ask for

- *"Add an icon to each of the three feature cards. Use our brand colors."*
- *"Replace the icons on the pricing page with IconSaga icons."*
- *"Make a slide about our three-step process, with one icon for each step."*

Two short examples: **[a website section](examples/website-section.md)** · **[a slide](examples/slide.md)**

## Free and Pro

| | Free | Pro |
|---|---|---|
| All <!-- sync:icons -->5,527<!-- /sync --> icons, in three styles and your colors | Yes | Yes |
| Use them in your own work and your clients' work | Yes | Yes |
| Credit line | Not needed | Not needed |
| Icons your AI can fetch (from January 9, 2027) | <!-- sync:free-ai-icons -->50<!-- /sync --> a month with a free account | No monthly limit, for normal use by one person |
| Your AI uses your saved brand colors by itself | | Yes |
| Moving icons for slides and videos | <!-- sync:free-exports -->10<!-- /sync --> a month with a free account | No limit |
| Download a whole set at once | | Yes |
| Sell templates, UI kits and print products made with the icons | | Yes |
| Price | Free | <!-- sync:price-monthly -->$8<!-- /sync --> a month (new members pay <!-- sync:price-first-month -->$4<!-- /sync --> for the first month), or <!-- sync:price-yearly -->$39<!-- /sync --> a year |

More about Pro: [iconsaga.com/pro](https://iconsaga.com/pro)

### No credit line

Since January 2, 2027 you don't need to credit us, on any plan. That includes icons you downloaded before, when a credit line was asked for: you may remove it. If you'd like to mention IconSaga, it's welcome, and it's up to you.

## Can't find an icon?

**[Request an icon](https://github.com/iconsaga/iconsaga/issues/new?template=request-an-icon.yml)** and tell us what it should show. New icons come out in every release: see the [changelog](CHANGELOG.md).

## License

- **The icons** are not in this repository. You get them from [iconsaga.com](https://iconsaga.com) or through your AI, under the [IconSaga License](https://iconsaga.com/license). In short: use them in your own work and your clients' work, but don't resell or share them as an icon set, and don't use them in a logo.
- **The examples and text in this repository** are under the [MIT License](LICENSE).

---

<p align="center"><a href="https://iconsaga.com">iconsaga.com</a></p>
