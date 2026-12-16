# MCP for TikTok (official API)

### Your TikTok account, through the official API, inside Claude, ChatGPT and AI agents

> ⚠️ Independent connector by MCP.AI, not affiliated with, sponsored or endorsed by TikTok. TikTok is a trademark of the ByteDance group, named only to identify the platform.

Connect your own TikTok account to Claude, ChatGPT, Cursor or your own agent through TikTok's official API. Sign in with TikTok (your password never touches mcp.ai); your agent then reads profile and per-video insights, reads the comments on each video, drafts replies you approve, and hides spam. Publishing videos and photo carousels and real-time comment webhooks are in beta. Hosted: one URL, nothing to install.

- 📊 **Profile insights**: followers, likes, daily views, profile views and follower changes, up to 60 days back
- 🎬 **Per-video metrics**: reach, watch time, likes, comments and shares
- 💬 **Comments**: read, reply after your approval, hide or unhide, delete the account's own
- 👥 **Audience** (Business accounts): country, gender and age of your viewers
- 🧪 **Beta**: publish a video or a 1 to 35 photo carousel with TikTok's required labels; webhook for new comments and publishing status
- 🔑 **TikTok sign-in**: no developer app of your own, access renews automatically
- 🌐 **Mirrored REST API** for your backend, on top of MCP

## TikTok Ads

Ad accounts live in a separate MCP, the **TikTok Ads MCP** ([mcp.ai/tiktok_ads](https://mcp.ai/tiktok_ads)): spend, CTR, CPC, conversions and cost per conversion by campaign, ad group or ad, and pausing or changing budgets with your confirmation. It does not create campaigns or creatives. Waitlist open.

[Versão em português](README.pt.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `MCP for TikTok` and **URL** `https://api.mcp.ai/p_tiktok_official`.

### Cursor

[➕ Install MCP for TikTok in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=tiktok_official&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF90aWt0b2tfb2ZmaWNpYWwifQ==)

### VS Code (Copilot Chat)

[➕ Install MCP for TikTok in VS Code](vscode:mcp/install?name=tiktok_official&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_tiktok_official%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_tiktok_official
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
How did my TikTok views, likes and followers do over the last 7 days compared with the week before?
Which of my last 20 TikTok videos had the most reach and watch time? What do they have in common?
List the comments on my latest video that I haven't replied to and suggest a reply for each. Only post after I approve
Find spam comments on my 5 most recent videos and show me before hiding them
```

---

## 0 tools available

| Tool | Description |
|---|---|


Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Free.

---

## Privacy & data protection

- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is this a TikTok product?**
No. It's an independent MCP.AI connector that uses TikTok's official API with TikTok's own sign-in. No affiliation, sponsorship or endorsement by TikTok.

**Do I need a Business account?**
No. Personal and Business accounts both work. Audience data (country, gender, age) only comes with a Business account.

**Does it read DMs or manage ads?**
No. No direct messages, no TikTok Ads, no video downloads and no other people's profiles: only your own account.

**How much does it cost?**
Free on MCP.AI.

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.


---

## Support

- 📧 [tiktok_official@mcp.ai](mailto:tiktok_official@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/mcp-for-tiktok/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_tiktok_official` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
