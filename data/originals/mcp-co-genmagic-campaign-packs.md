# GenMagic Multi-Asset Campaign Packs & MCP Starter (2027)

Generate a coordinated multi-modality campaign pack (hero product image, 9:16 motion reels opening on the hero frame, spoken voiceover hook, and original background music) in **one pay-as-you-go API call** or **one MCP tool call** from Claude Code, Cursor, Gemini CLI, Grok Bot, OpenCode, n8n, Make, or Zapier.

- **Studio UI:** https://genmagic.co/campaign-pack
- **Zero-Install npm CLI:** `npx genmagic-campaign-packs quote --blueprint ecommerce-launch --subject "Your Product"` ([npmjs.com/package/genmagic-campaign-packs](https://www.npmjs.com/package/genmagic-campaign-packs))
- **Non-ChatGPT Multi-Assistant Configs (`multi-assistant/`):** Drop-in configs for Claude Code (`SKILL.md`), Claude Desktop (`claude_desktop_config.json`), Gemini CLI (`gemini-extension.json` + `GEMINI.md`), Cursor/OpenCode MCP, Perplexity, and Meta AI
- **Live 483-Model Calculator & Multi-Assistant Hub:** https://genmagic.codeberg.page/assistants.html
- **REST API Docs:** https://genmagic.co/developers
- **MCP Server:** `https://genmagic.co/api/mcp` (OAuth discovery: `https://genmagic.co/api/mcp/connect`)
- **Zapier Integration (4 published templates):** https://zapier.com/apps/genmagic/integrations
- **Pricing model:** Pay-as-you-go from $5 (no monthly subscription required), $0 charged on failed assets, credits valid 12 months, per-key spend caps, and `estimate_only: true` for $0 dry-run quoting.

## Why Campaign Packs?

Running separate APIs for stills, video models, TTS voiceovers, and music creates broken visual continuity, four billing dashboards, and runaway retry spend. GenMagic's `POST /api/v1/campaign-packs` endpoint (and MCP `create_campaign_pack` / `get_campaign_pack` tools):

1. **Quotes the entire pack before spending $0.01** (`estimate_only: true`), returning exact per-asset `est_cents`, `estimated_total_cents`, and live `balance_cents` coverage.
2. **Chains hero frame to video automatically** when `useHeroFrame: true` is set on video slots, keeping product/character continuity across reels.
3. **Deduplicates retries** via the standard `Idempotency-Key` header.
4. **Delivers asynchronously or via signed webhooks** (`webhook_url`, Standard Webhooks HMAC signed) and supports resuming `waiting_for_credit` slots after top-up.
5. **Mints a public share & 1-click remix URL** (`/pack/<token>`) when `share: true` is passed.

## Quick Start (Zero Dependencies)

### 1. Python 3 (stdlib only, zero pip installs)

```bash
export GENMAGIC_API_KEY="gm_..."

# $0 dry-run quote first
python3 scripts/create_pack.py --spec examples/q1-product-launch-pack.json --estimate-only

# Execute with budget cap ($2.50 max) and poll until finished
python3 scripts/create_pack.py --spec examples/q1-product-launch-pack.json --max-cents 250 --poll --share
```

### 2. Node.js 20+ (native fetch, zero npm installs)

```bash
export GENMAGIC_API_KEY="gm_..."

# $0 dry-run quote
node scripts/create_pack.mjs --spec examples/q1-product-launch-pack.json --estimate-only

# Execute with Idempotency-Key and poll
node scripts/create_pack.mjs --spec examples/q1-product-launch-pack.json --max-cents 250 --poll --share
```

## REST API Reference (`POST /api/v1/campaign-packs`)

### Request Body

```json
{
  "blueprint": "ecommerce-launch",
  "title": "Q1 Ceramic Pour-Over Launch Pack",
  "brief": {
    "subject": "Matte black ceramic pour-over coffee dripper on warm oak counter",
    "angle": "Morning ritual, tactile steam and clean pour",
    "brandNote": "Minimal warm editorial lighting, no text overlays"
  },
  "estimate_only": true,
  "share": true,
  "assets": [
    {
      "slot": "studio_packshot",
      "label": "Hero Studio Packshot",
      "kind": "image",
      "aspect": "1:1",
      "resolution": "1K",
      "prompt": "Matte black ceramic pour-over coffee dripper on warm oak counter, soft morning window light, editorial product photography"
    },
    {
      "slot": "product_reel",
      "label": "9:16 Launch Reel",
      "kind": "video",
      "model": "bytedance/seedance-2.6-flash",
      "aspect": "9:16",
      "resolution": "720p",
      "seconds": 5,
      "useHeroFrame": true,
      "prompt": "Slow macro push-in as hot water spirals over fresh coffee grounds, gentle rising steam, warm sunlit kitchen"
    },
    {
      "slot": "voiceover_hook",
      "label": "10s Spoken Hook",
      "kind": "speech",
      "voice": "alloy",
      "prompt": "Better mornings start with one clean pour. Meet our matte ceramic dripper, built for everyday coffee."
    },
    {
      "slot": "music_bed",
      "label": "Warm Acoustic Loop",
      "kind": "music",
      "prompt": "Warm minimal acoustic guitar and soft brushed percussion morning background loop, instrumental, 95 BPM"
    }
  ]
}
```

### Supported Blueprints & Asset Kinds

| Field | Allowed Values | Notes |
| --- | --- | --- |
| `blueprint` | `ecommerce-launch`, `social-batch`, `saas-launch`, `api-pipeline` | Default: `ecommerce-launch` |
| `assets[].kind` | `image`, `video`, `speech`, `music` | Mix up to 8 coordinated assets in one call |
| `assets[].useHeroFrame` | `true` / `false` | Video slots reuse the pack's first completed image as opening frame |
| `estimate_only` | `true` / `false` | Returns `campaign_pack.estimate` at $0 cost |
| `share` | `true` / `false` | Publishes a public `/pack/<token>` delivery & remix page |
| `webhook_url` | `https://...` | Optional public HTTPS endpoint (Standard Webhooks HMAC signed) |

### Polling & Resuming (`GET /api/v1/campaign-packs/{id}`)

- `GET /api/v1/campaign-packs` lists recent packs (newest first).
- `GET /api/v1/campaign-packs/{id}` returns live per-asset status (`completed`, `running`, `waiting_for_credit`, `failed`), `actual_cost_cents`, `output_url`, and `share_url`.

## MCP Setup (Claude Code, Cursor, Gemini CLI, Grok Bot, OpenCode)

GenMagic exposes `create_campaign_pack` and `get_campaign_pack` directly over Streamable HTTP MCP at `https://genmagic.co/api/mcp`.

### Claude Code (`mcp/claude-code-mcp.json`)

```json
{
  "mcpServers": {
    "genmagic": {
      "type": "http",
      "url": "https://genmagic.co/api/mcp",
      "headers": {
        "Authorization": "Bearer ${GENMAGIC_API_KEY}"
      }
    }
  }
}
```

### Cursor (`.cursor/mcp.json` / `mcp/cursor-mcp.json`)

```json
{
  "mcpServers": {
    "genmagic": {
      "url": "https://genmagic.co/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_GENMAGIC_API_KEY"
      }
    }
  }
}
```

### Gemini CLI (`~/.gemini/settings.json` / `mcp/gemini-cli-mcp.json`)

```json
{
  "mcpServers": {
    "genmagic": {
      "httpUrl": "https://genmagic.co/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_GENMAGIC_API_KEY"
      }
    }
  }
}
```

### Example Agent Prompt

> "Use GenMagic `create_campaign_pack` with `estimate_only: true` to quote an `ecommerce-launch` pack (1 hero packshot, 1 9:16 Seedance 2.6 Flash reel using `useHeroFrame: true`, 1 voiceover hook, and 1 acoustic music bed) for our Q1 pour-over launch. Show me the per-asset cents breakdown before running."

## Live Zapier Templates & No-Code Workflows

GenMagic's official Zapier integration (https://zapier.com/apps/genmagic/integrations) includes 4 published templates approved in January 2027 (templates `255741627`, `255741628`, `255741629`, `255741630`), alongside native nodes for n8n and Make.

## Live Pay-As-You-Go Reference Rates (Jan 2027)

| Asset Type | Popular Models | Typical Cost |
| --- | --- | --- |
| Fast 9:16 / 16:9 video | Seedance 2.6 Flash, Grok Imagine Video 1.5 Lite, Veo 3.1 Lite | ~$0.20 - $0.49 / clip |
| Flagship cinematic video | Kling 4.0 / 4.5 Preview, PixVerse v7, Wan 3.0, Meta Muse Video 2 | ~$0.35 - $0.90 / clip |
| Hero product image | GPT Image / Flux / Imagen / Nano Banana | ~$0.02 - $0.08 / image |
| Voiceover & music | GenMagic Speech & Music models | ~$0.01 - $0.10 / track |
| Failed generation | Any model | $0 (auto-refunded) |

Live catalog and exact per-model pricing: https://genmagic.co/pricing and `GET https://genmagic.co/api/v1/models`.

## License

MIT
