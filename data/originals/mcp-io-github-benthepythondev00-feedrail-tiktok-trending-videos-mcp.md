# TikTok Trending Videos MCP & Automation Starter Pack

Open-source MIT JSON-RPC 2.0 MCP stdio server for TikTok Trending Videos snapshots. It exposes 3 deterministic offline tools in Python 3.9+ standard library, with no API key and no network call. The full $39 starter pack with relational Notion workspace blueprint, schemas, formulas, views and 60-day guarantee is at https://getfeedrail.com/store/packs/tiktok-trending-videos-mcp-pack.

## What tools are included?

| Tool | What it does | Auth required |
|---|---|---|
| `fetch_tiktok_trending` | Filter, deduplicate and total numeric fields in supplied tiktok trending videos snapshot records offline. | None |
| `normalize_records` | Normalize, deduplicate and total numeric fields of record snapshots by key field. | None |
| `export_csv_diff` | Diff previous and current snapshots by key field; return added, removed and changed rows as CSV. | None |

## Quick start (no API key)

```bash
git clone https://github.com/benthepythondev00/feedrail-tiktok-trending-videos-mcp.git
cd feedrail-tiktok-trending-videos-mcp
python3 mcp_server.py < sample_payload.json
```

Add it to Claude Desktop (`claude_desktop_config.json`), Cursor (`.cursor/mcp.json`) or VS Code (`.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "feedrail-tiktok-trending-videos-mcp": {
      "command": "python3",
      "args": [
        "./mcp_server.py"
      ]
    }
  }
}
```

Ready-to-paste configs are in `configs/claude-desktop.json`, `configs/cursor.json` and `configs/vscode.json`. Run the repository tests with `python3 tests/test_server.py`.

## Verified sample output (2026-12-27)

Running the bundled `sample_payload.json` through `fetch_tiktok_trending` returns `{"tool": "fetch_tiktok_trending", "input_records": 3, "unique_records": 2, "duplicates_removed": 1, "numeric_totals": {"amount_usd": 1215.0}, "records_count": 2}`. The fixture is synthetic TikTok Trending Videos data; the server returns deterministic rows and CSV diffs for any JSON snapshot you supply.

## Honest limits

- This repository is an offline snapshot server. It does not fetch live TikTok Trending Videos data or call third-party APIs.
- It runs on Python 3.9+ standard library only and needs no credentials.
- The relational Notion workspace blueprint, schemas, formulas and views are sold in the $39 starter pack and are not included in this MIT repository.

## License

MIT. See [LICENSE](LICENSE). The full starter pack is at https://getfeedrail.com/store/packs/tiktok-trending-videos-mcp-pack.
