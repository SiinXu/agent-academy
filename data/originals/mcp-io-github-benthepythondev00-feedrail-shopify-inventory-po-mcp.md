# Shopify Inventory & Supplier PO MCP Starter Pack

Open-source MIT JSON-RPC 2.0 MCP stdio server for Shopify Inventory & Supplier PO snapshots. It exposes 3 deterministic offline tools in Python 3.9+ standard library, with no API key and no network call. The full $49 starter pack with relational Notion workspace blueprint, schemas, formulas, views and 60-day guarantee is at https://getfeedrail.com/store/packs/shopify-inventory-po-mcp-pack.

## What tools are included?

| Tool | What it does | Auth required |
|---|---|---|
| `calculate_reorder_points` | Compute safety stock, reorder point, and recommended purchase order quantities per SKU from daily velocity and lead times. | None |
| `generate_supplier_po_csv` | Group replenishment SKUs by supplier, calculate extended PO cost, and return an import-ready supplier PO CSV. | None |
| `detect_stockout_risk` | Calculate days of inventory cover vs supplier lead time and classify SKUs as critical, warning, or healthy. | None |

## Quick start (no API key)

```bash
git clone https://github.com/benthepythondev00/feedrail-shopify-inventory-po-mcp.git
cd feedrail-shopify-inventory-po-mcp
python3 mcp_server.py < sample_payload.json
```

Add it to Claude Desktop (`claude_desktop_config.json`), Cursor (`.cursor/mcp.json`) or VS Code (`.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "feedrail-shopify-inventory-po-mcp": {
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

Running the bundled `sample_payload.json` through `calculate_reorder_points` returns `{"skus_evaluated": 3, "skus_needing_reorder": 2, "total_po_cost_usd": 6544.4, "items_count": 3}`. The fixture is synthetic Shopify Inventory & Supplier PO data; the server returns deterministic rows and CSV diffs for any JSON snapshot you supply.

## Honest limits

- This repository is an offline snapshot server. It does not fetch live Shopify Inventory & Supplier PO data or call third-party APIs.
- It runs on Python 3.9+ standard library only and needs no credentials.
- The relational Notion workspace blueprint, schemas, formulas and views are sold in the $49 starter pack and are not included in this MIT repository.

## License

MIT. See [LICENSE](LICENSE). The full starter pack is at https://getfeedrail.com/store/packs/shopify-inventory-po-mcp-pack.
