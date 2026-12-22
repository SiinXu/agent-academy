<!--
SEO: Zendesk MCP | Model Context Protocol Server | AI Agents Zendesk Support Tickets
zendesk, zendesk-api, zendesk-mcp, zendesk-support, zendesk-tickets, mcp, mcp-server, model-context-protocol, cursor, vscode, claude, claude-desktop, github-copilot, ai-agent, ai-agents, tool-calling, customer-support, helpdesk, support-tickets, ticketing, crm, typescript, python, fastmcp, watsonx-orchestrate, ibm-code-engine, npm, npx, stdio, sse, automation
-->

# Zendesk MCP

[![npm version](https://img.shields.io/npm/v/@markusvankempen/zendesk-mcp-server.svg)](https://www.npmjs.com/package/@markusvankempen/zendesk-mcp-server)
[![npm downloads](https://img.shields.io/npm/dm/@markusvankempen/zendesk-mcp-server.svg)](https://www.npmjs.com/package/@markusvankempen/zendesk-mcp-server)
[![PyPI](https://img.shields.io/pypi/v/zendesk-mcp-server-py.svg)](https://pypi.org/project/zendesk-mcp-server-py/)
[![VS Code Extension](https://img.shields.io/visual-studio-marketplace/v/markusvankempen.zendesk-mcp-vscode.svg?label=VS%20Code%20Extension)](https://marketplace.visualstudio.com/items?itemName=markusvankempen.zendesk-mcp-vscode)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-zendesk--mcp-blueviolet)](https://registry.modelcontextprotocol.io/servers/io.github.markusvankempen%2Fzendesk-mcp)
[![CI](https://github.com/markusvankempen/zendesk-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/markusvankempen/zendesk-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

<p align="center">
  <img src="resources/icon.svg" alt="Zendesk MCP" width="128" />
</p>

<p align="center">
  <a href="cursor://anysphere.cursor-deeplink/mcp/install?name=Zendesk%20MCP&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBtYXJrdXN2YW5rZW1wZW4vemVuZGVzay1tY3Atc2VydmVyIl0sImVudiI6eyJaRU5ERVNLX1NVQkRPTUFJTiI6InlvdXItc3ViZG9tYWluIiwiWkVOREVTS19PQVVUSF9DTElFTlRfSUQiOiJ5b3VyLWNvbmZpZGVudGlhbC1jbGllbnQiLCJaRU5ERVNLX09BVVRIX0NMSUVOVF9TRUNSRVQiOiJ5b3VyLW9hdXRoLWNsaWVudC1zZWNyZXQiLCJaRU5ERVNLX09BVVRIX1NDT1BFIjoicmVhZCB3cml0ZSJ9fQ=="><img src="https://img.shields.io/badge/Add_to_Cursor-Zendesk%20MCP-0f62fe?style=for-the-badge" alt="Add MCP server to Cursor" /></a>
  &nbsp;
  <a href="https://vscode.dev/redirect/mcp/install?name=zendesk-mcp&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40markusvankempen%2Fzendesk-mcp-server%22%5D%2C%22env%22%3A%7B%22ZENDESK_SUBDOMAIN%22%3A%22your-subdomain%22%2C%22ZENDESK_OAUTH_CLIENT_ID%22%3A%22your-confidential-client%22%2C%22ZENDESK_OAUTH_CLIENT_SECRET%22%3A%22your-oauth-client-secret%22%2C%22ZENDESK_OAUTH_SCOPE%22%3A%22read%20write%22%7D%7D"><img src="https://img.shields.io/badge/Add_to_VS_Code-Zendesk%20MCP-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Add MCP server to VS Code" /></a>
  &nbsp;
  <a href="https://github.com/markusvankempen/zendesk-mcp/blob/main/docs/ide/bob-local.md#step-by-step-npx-from-npm-option-a"><img src="https://img.shields.io/badge/Add_to_Bob-Zendesk%20MCP-0f62fe?style=for-the-badge" alt="Add MCP server to IBM Bob" /></a>
  &nbsp;
  <a href="https://github.com/markusvankempen/zendesk-mcp/blob/main/docs/ide/antigravity-local.md#step-by-step-npx-from-npm-option-a"><img src="https://img.shields.io/badge/Add_to_Antigravity-Zendesk%20MCP-4285F4?style=for-the-badge" alt="Add MCP server to Antigravity" /></a>
</p>

> **Model Context Protocol (MCP) server for Zendesk Support** — connect AI agents in **Cursor**, **VS Code**, **Claude Desktop**, **Windsurf**, **watsonx Orchestrate**, **Vercel**, and **IBM Code Engine** to 14 Zendesk ticket tools (33 total in the TypeScript server, including live event streaming, timers, idempotent ticket creation, admin/ops, resources, prompts, and skills). Install: `npx -y @markusvankempen/zendesk-mcp-server` · `npx -y zendesk-mcp-server` · `pip install zendesk-mcp-server-py`

`zendesk` · `mcp` · `cursor` · `github-copilot` · `claude` · `ai-agents` · `customer-support` · `helpdesk` · `watsonx-orchestrate` · `typescript` · `python`

Generic Zendesk integration for AI agents via the [Model Context Protocol (MCP)](https://modelcontextprotocol.io). Ships **TypeScript** and **Python** server implementations plus deployment examples for IDEs, IBM Code Engine, and watsonx Orchestrate.

**Author:** Markus van Kempen  
**Email:** [markus.van.kempen@gmail.com](mailto:markus.van.kempen@gmail.com) · [mvk@ca.ibm.com](mailto:mvk@ca.ibm.com)  
**Website:** [markusvankempen.github.io](https://markusvankempen.github.io/)  
*No bug too small, no syntax too weird.*

---

## Overview

Zendesk MCP exposes **14 support-ticket operations** as MCP tools — and **33 tools total** in the TypeScript server (adding progressive disclosure via Primitive Grouping, schema inspection, admin/user/key management, and live event streaming, timers, and MQTT publishing) — so AI agents in **Cursor**, **VS Code**, **Claude Desktop**, **Windsurf**, **watsonx Orchestrate**, **Vercel**, and **IBM Code Engine** can manage tickets through natural language.

The core design solves **requester attribution**: tickets are created with the real customer as requester (not the API service account), so Zendesk email replies route correctly.

```mermaid
graph TB
    subgraph clients [MCP Clients]
        Cursor[Cursor / VS Code / Claude]
        Browser[Browser Client /clients/]
        WxO[watsonx Orchestrate]
        Remote[Code Engine / Vercel]
    end

    subgraph servers [Servers]
        TS["TypeScript npm (33 tools)"]
        PY["Python FastMCP (15 tools)"]
    end

    ZD[Zendesk REST API v2]

    Cursor -->|stdio / HTTP| TS
    Browser -->|Streamable HTTP /mcp| TS
    WxO -->|stdio / SSE / Streamable HTTP| TS
    WxO -->|stdio / SSE / Streamable HTTP| PY
    Remote -->|HTTP / SSE| TS
    Remote -->|SSE| PY
    TS --> ZD
    PY --> ZD
```

📖 **[Documentation hub → docs/](./docs/README.md)** · **[MCP config examples → examples/mcp/](./examples/mcp/README.md)** · **[Public vs private repo → docs/PUBLIC_REPO.md](./docs/PUBLIC_REPO.md)** · **[Contributing → CONTRIBUTING.md](./CONTRIBUTING.md)** · **[Security → docs/SECURITY.md](./docs/SECURITY.md)**

---

## Documentation reference

Complete index of every markdown file in this repository.

### Root

| Document | Description |
|----------|-------------|
| [README.md](./README.md) | Project overview, quick starts, deployments summary *(this file)* |
| [task.md](./task.md) | Original project requirements and reference notes |

### Core documentation (`docs/`)

| Document | Description |
|----------|-------------|
| [docs/README.md](./docs/README.md) | **Documentation hub** — start here |
| [docs/ide/README.md](./docs/ide/README.md) | IDE setup — local `npx` + remote Code Engine |
| [docs/reference/ARCHITECTURE.md](./docs/reference/ARCHITECTURE.md) | System design, stdio/HTTP/SSE/WxO topologies, auth flow |
| [docs/reference/PROTOCOL.md](./docs/reference/PROTOCOL.md) | MCP extensions (`groups`, `skills`, `events`, `tasks`, `server-card`), auth modes, `mise` checks |
| [docs/reference/TOOLS.md](./docs/reference/TOOLS.md) | Zendesk MCP tools — parameters, returns, examples |
| [docs/guides/SCENARIOS.md](./docs/guides/SCENARIOS.md) | Requester modes, role agents, 17 scenarios, E2E |
| [docs/reference/FILES.md](./docs/reference/FILES.md) | Complete file inventory |
| [docs/deployments/README.md](./docs/deployments/README.md) | Deployment docs index |

### Package READMEs (`packages/`)

| Document | Description |
|----------|-------------|
| [packages/zendesk-mcp-server/README.md](./packages/zendesk-mcp-server/README.md) | TypeScript/npm server — install, env vars, SSE mode, build from source |
| [packages/zendesk-mcp-server-py/README.md](./packages/zendesk-mcp-server-py/README.md) | Python FastMCP server — setup, SSE mode, WxO import pointer |

### Deployment READMEs (`deployments/`)

| Document | Description |
|----------|-------------|
| [deployments/vscode-extension/README.md](./deployments/vscode-extension/README.md) | VS Code / Cursor / Open VSX extension — commands, settings, publish |
| [deployments/code-engine/README.md](./deployments/code-engine/README.md) | IBM Code Engine — Dockerfiles, SSE endpoints, remote MCP client config |
| [deployments/code-engine/DEPLOYMENT-GUIDE.md](./deployments/code-engine/DEPLOYMENT-GUIDE.md) | Code Engine — live deploy, test/admin UI, **local vs deployed `mcp.json`** |
| [deployments/vercel/README.md](./deployments/vercel/README.md) | Vercel — Streamable HTTP at `/mcp` and hosted `/desk` |
| [deployments/watsonx-orchestrate/README.md](./deployments/watsonx-orchestrate/README.md) | WxO toolkit deploy, 4 role agents, scenario runner, CLI test commands |

### Quick navigation by topic

| Topic | Start here |
|-------|------------|
| **IDE setup (local `npx`)** | [docs/ide/README-local.md](./docs/ide/README-local.md) |
| **IDE setup (Code Engine)** | [docs/ide/README-remote.md](./docs/ide/README-remote.md) |
| Architecture & transports | [docs/reference/ARCHITECTURE.md](./docs/reference/ARCHITECTURE.md) |
| Tool parameters & examples | [docs/reference/TOOLS.md](./docs/reference/TOOLS.md) |
| WxO agents & test scenarios | [docs/guides/SCENARIOS.md](./docs/guides/SCENARIOS.md) |
| Every file explained | [docs/reference/FILES.md](./docs/reference/FILES.md) |
| npm / TypeScript server | [packages/zendesk-mcp-server/README.md](./packages/zendesk-mcp-server/README.md) |
| Python / FastMCP server | [packages/zendesk-mcp-server-py/README.md](./packages/zendesk-mcp-server-py/README.md) |
| IDE extension setup | [deployments/vscode-extension/README.md](./deployments/vscode-extension/README.md) |
| Code Engine deploy | [deployments/code-engine/README.md](./deployments/code-engine/README.md) |
| WxO deploy & E2E | [deployments/watsonx-orchestrate/README.md](./deployments/watsonx-orchestrate/README.md) |

---

## Repository layout

```
zendesk-mcp/
├── docs/                         # Documentation hub
│   ├── README.md                 # Start here
│   ├── ide/                      # IDE setup guides (local + remote)
│   ├── reference/                # ARCHITECTURE, TOOLS, FILES
│   ├── guides/                   # SCENARIOS
│   └── deployments/              # Deployment index
├── packages/
│   ├── zendesk-mcp-server/       # TypeScript MCP server (npm)
│   └── zendesk-mcp-server-py/    # Python MCP server (FastMCP)
├── deployments/
│   ├── vscode-extension/         # VS Code / Cursor / Open VSX extension
│   ├── code-engine/              # IBM Code Engine (SSE) + mcp-client JSON
│   ├── vercel/                   # Vercel — streamable HTTP at /mcp
│   └── watsonx-orchestrate/      # WxO toolkit + 4 role agents
└── .github/workflows/            # CI + npm/marketplace publish
```

---

## Quick start (TypeScript / npm)

```bash
export ZENDESK_SUBDOMAIN=your-subdomain
export ZENDESK_OAUTH_CLIENT_ID=your-confidential-client
export ZENDESK_OAUTH_CLIENT_SECRET=your_secret
export ZENDESK_OAUTH_SCOPE="read write"

npx @markusvankempen/zendesk-mcp-server
```

**One-click install:** [Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=Zendesk%20MCP&config=eyJjb21tYW5kIjoibnB4IiwiYXJncyI6WyIteSIsIkBtYXJrdXN2YW5rZW1wZW4vemVuZGVzay1tY3Atc2VydmVyIl0sImVudiI6eyJaRU5ERVNLX1NVQkRPTUFJTiI6InlvdXItc3ViZG9tYWluIiwiWkVOREVTS19PQVVUSF9DTElFTlRfSUQiOiJ5b3VyLWNvbmZpZGVudGlhbC1jbGllbnQiLCJaRU5ERVNLX09BVVRIX0NMSUVOVF9TRUNSRVQiOiJ5b3VyLW9hdXRoLWNsaWVudC1zZWNyZXQiLCJaRU5ERVNLX09BVVRIX1NDT1BFIjoicmVhZCB3cml0ZSJ9fQ==) · [VS Code](https://vscode.dev/redirect/mcp/install?name=zendesk-mcp&config=%7B%22command%22%3A%22npx%22%2C%22args%22%3A%5B%22-y%22%2C%22%40markusvankempen%2Fzendesk-mcp-server%22%5D%2C%22env%22%3A%7B%22ZENDESK_SUBDOMAIN%22%3A%22your-subdomain%22%2C%22ZENDESK_OAUTH_CLIENT_ID%22%3A%22your-confidential-client%22%2C%22ZENDESK_OAUTH_CLIENT_SECRET%22%3A%22your-oauth-client-secret%22%2C%22ZENDESK_OAUTH_SCOPE%22%3A%22read%20write%22%7D%7D) — then set your `ZENDESK_*` credentials in MCP settings.

**Copy-paste setup:** [Bob](./docs/ide/bob-local.md) · [Antigravity](./docs/ide/antigravity-local.md) (no install deeplink yet — use [examples/mcp/](./examples/mcp/README.md)):

Add to your IDE config — copy from [examples/mcp/](./examples/mcp/README.md):

| IDE | File |
|-----|------|
| Cursor | [examples/mcp/cursor-local.json](./examples/mcp/cursor-local.json) → `~/.cursor/mcp.json` |
| VS Code | [examples/mcp/vscode-local.json](./examples/mcp/vscode-local.json) → `User/mcp.json` |
| Bob | [examples/mcp/bob-local.json](./examples/mcp/bob-local.json) |
| Antigravity | [examples/mcp/antigravity-local.json](./examples/mcp/antigravity-local.json) |
| Claude Desktop | [examples/mcp/claude-desktop-local.json](./examples/mcp/claude-desktop-local.json) |

Or use the **VS Code extension** — it stores the OAuth client secret or API token in the OS keychain and writes the MCP config. See [deployments/vscode-extension/README.md](./deployments/vscode-extension/README.md).

Before pushing to GitHub, run `npm run check:secrets` — see [docs/SECURITY.md](./docs/SECURITY.md).

### Local HTTP desk, browser client & live events

Run the TypeScript server in Streamable HTTP mode to use the built-in web desk, client setup hub, and live event/timer stream:

```bash
MCP_TRANSPORT=http HOST=127.0.0.1 PORT=8787 npx @markusvankempen/zendesk-mcp-server
```

- **Clients hub & Browser client:** `http://127.0.0.1:8787/clients/` and `http://127.0.0.1:8787/clients/browser.html` (test tickets, any tool, live `GET /mcp?events=*` listening, and countdown/clock timers)
- **Web desk:** `/health`, `/admin`, `/log`, `/tools`, `/test`, `/help`
- **MCP endpoints:** `/mcp` (Streamable HTTP), `/sse` (legacy SSE), `/.well-known/mcp/server-card.json`

---

## Quick start (Python)

```bash
pip install zendesk-mcp-server-py

export ZENDESK_SUBDOMAIN=your-subdomain
export ZENDESK_EMAIL=agent@example.com
export ZENDESK_API_TOKEN=your_token

zendesk-mcp-server-py
```

---

## MCP tools (14)

| Tool | Description |
|------|-------------|
| `create_ticket` | Create ticket with correct requester attribution (supports optional `idempotency_key`) |
| `get_ticket` | Get ticket by ID |
| `update_ticket` | Update status, priority, tags, or comment |
| `search_tickets` | Zendesk search query syntax |
| `list_recent_tickets` | Recently updated tickets |
| `list_all_tickets` | Admin-wide ticket listing |
| `list_tickets_for_requester` | Tickets for a requester email |
| `get_ticket_comments` | Read ticket conversation |
| `add_ticket_comment` | Add public reply or internal note |
| `get_user_by_email` | Look up Zendesk user |
| `close_ticket` | Mark ticket solved |
| `reopen_ticket` | Reopen solved/closed ticket |
| `get_ticket_metrics` | SLA / timing metrics |
| `assign_ticket` | Assign to group or agent |

→ [Full tool reference with parameters & examples](./docs/reference/TOOLS.md)

### Live events, timers, and streaming tools (TypeScript server)

The TypeScript server registers **33 tools** in total (14 Zendesk ticket/user tools, 2 discovery/schema tools, 11 admin/ops tools, and 6 event/timer/MQTT tools) plus resources, prompts, skills, and MCP extensions (`groups`, `events`, `tasks`, `server-card`, `toolFailure`):

| Tool | Description |
|------|-------------|
| `push_log` | Announce a `log.line` event to listening sessions |
| `start_timer` | Start a countdown (`seconds`) or clock timer |
| `push_timer` | Stream `timer.tick` / `timer.finished` events on an interval |
| `stop_timer` | Stop a running timer and announce `timer.stopped` |
| `set_events` | Enable/disable announced event types (admin) |
| `set_mqtt` | Configure MQTT broker publishing for announced events (admin) |

---

## Deployments

| Scenario | Directory | Transport | Docs |
|----------|-----------|-----------|------|
| VS Code / Cursor / Open VSX | `deployments/vscode-extension/` | stdio via `npx` | [README](./deployments/vscode-extension/README.md) |
| IBM Code Engine | `deployments/code-engine/` | SSE | [README](./deployments/code-engine/README.md) |
| Vercel | `deployments/vercel/` | HTTP `/mcp` | [README](./deployments/vercel/README.md) |
| watsonx Orchestrate | `deployments/watsonx-orchestrate/` | `stdio`, `sse`, `streamable_http` | [README](./deployments/watsonx-orchestrate/README.md) · [Scenarios](./docs/guides/SCENARIOS.md) |

### watsonx Orchestrate — role agents

| Agent | Role |
|-------|------|
| `zendesk_end_user_agent` | Self-service — create/list/comment on own tickets |
| `zendesk_support_agent` | Analyst — triage, investigate, metrics, assign |
| `zendesk_admin_agent` | Admin — queue overview, SLA, assignment |
| `zendesk_mcp_agent` | Generalist — all tools, prototyping |

```bash
cd deployments/watsonx-orchestrate
./deploy_and_test.sh                              # full deploy + E2E
RUN_LIVE=1 ./run_agent_scenarios.sh               # 17 role scenarios
```

---

## Requester attribution (key design)

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant WxO as WxO Agent
    participant MCP as MCP Server
    participant ZD as Zendesk

    User->>WxO: "Create a ticket — account locked"
    Note over WxO: wxo_email_id available
    WxO->>MCP: create_ticket(requester_email=wxo_email_id)
    MCP->>ZD: Find/create user + create ticket
    ZD-->>MCP: ticket_id=42, requester=real customer
    MCP-->>WxO: JSON result
    WxO-->>User: "Ticket #42 created"
```

Connection credentials (`ZENDESK_*`) authenticate the API. User identity (`wxo_email_id`) is mapped by the **agent** into tool arguments — the MCP server never sees WxO session context directly.

→ [Full scenarios documentation](./docs/guides/SCENARIOS.md)

---

## Development

```bash
npm install
npm run build          # TypeScript server + VS Code extension
npm run build:server   # TypeScript server only
npm run build:extension

mise run test-protocol # TypeScript protocol suite (no Zendesk calls)
mise run test          # protocol suite, then Python tests
```

The TypeScript server lists 33 tools on a legacy client (14 Zendesk ticket/user tools, 2 discovery/schema tools, 11 admin/ops tools, and 6 event/timer/MQTT tools), plus resources, prompts, and skills. Auth, groups, events, tasks, and the exact `mise` checks are in [docs/reference/PROTOCOL.md](./docs/reference/PROTOCOL.md). The Python server remains the Zendesk ticket tools.

---

## Credentials

Never commit `.env` files or API tokens.

| Deployment | Secret storage |
|------------|---------------|
| IDE extension | VS Code `SecretStorage` (OS keychain) |
| Code Engine | `ibmcloud ce` secrets / env vars |
| WxO | `orchestrate connections set-credentials` |
| Local dev | `packages/zendesk-mcp-server-py/.env` |

| Variable | Purpose |
|----------|---------|
| `ZENDESK_SUBDOMAIN` | Tenant prefix (`mycompany` → `mycompany.zendesk.com`) |
| `ZENDESK_EMAIL` | Agent email. Required for the API-token fallback, and for the Python server |
| `ZENDESK_OAUTH_CLIENT_ID` | OAuth client identifier. The client kind in Zendesk must be **Confidential** |
| `ZENDESK_OAUTH_CLIENT_SECRET` | OAuth client secret. A Public client cannot use client credentials |
| `ZENDESK_OAUTH_SCOPE` | Defaults to `read write` (quote as `ZENDESK_OAUTH_SCOPE="read write"` in `.env` files for `mise`/dotenv) |
| `ZENDESK_API_TOKEN` | API token fallback, used only when OAuth is not set |
| `ZENDESK_BASE_URL` | Optional API base URL override (e.g. `http://127.0.0.1:8790`) for local mock/fixture testing without live credentials |

---

## Reference implementation

Extracted and generalized from `WxO-ToolBox/vsc/test_tools/zendesk_mcp_server`. See [docs/reference/FILES.md](./docs/reference/FILES.md) for lineage mapping.

→ [All documentation](./docs/README.md) · [task.md](./task.md) (original requirements)

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md).

## License

[Apache License 2.0](./LICENSE)

---

## Links

- **npm (scoped):** [@markusvankempen/zendesk-mcp-server](https://www.npmjs.com/package/@markusvankempen/zendesk-mcp-server)
- **npm (unscoped alias):** [zendesk-mcp-server](https://www.npmjs.com/package/zendesk-mcp-server)
- **PyPI:** [zendesk-mcp-server-py](https://pypi.org/project/zendesk-mcp-server-py/)
- **GitHub (docs):** [markusvankempen/zendesk-mcp](https://github.com/markusvankempen/zendesk-mcp)
- **MCP examples:** [examples/mcp/](./examples/mcp/README.md)

## More from the author

Part of the open-source toolkit at [markusvankempen.github.io](https://markusvankempen.github.io/) — alongside [WxO Agent MCP](https://github.com/markusvankempen/wxo-agent-mcp), [Maximo MCP Server](https://github.com/markusvankempen/maximo-mcp-server), [Code Engine MCP Server](https://github.com/markusvankempen/code-engine-mcp-server), and [WxO Builder MCP Server](https://github.com/markusvankempen/wxo-builder-mcp-server).

---

## Topics & keywords

`zendesk` · `zendesk-api` · `zendesk-mcp` · `zendesk-support` · `zendesk-tickets` · `mcp` · `mcp-server` · `model-context-protocol` · `cursor` · `claude` · `claude-desktop` · `github-copilot` · `vscode` · `vscode-extension` · `open-vsx` · `ai-agent` · `ai-agents` · `tool-calling` · `function-calling` · `llm-tools` · `customer-support` · `customer-service` · `helpdesk` · `help-desk` · `service-desk` · `support-tickets` · `ticketing` · `crm` · `watsonx` · `watsonx-orchestrate` · `ibm-cloud` · `ibm-code-engine` · `typescript` · `python` · `fastmcp` · `stdio` · `sse` · `npx` · `npm-package` · `automation`

---

**Author:** Markus van Kempen  
**Email:** [markus.van.kempen@gmail.com](mailto:markus.van.kempen@gmail.com) · [mvk@ca.ibm.com](mailto:mvk@ca.ibm.com)  
**Website:** [markusvankempen.github.io](https://markusvankempen.github.io/)  
*No bug too small, no syntax too weird.*

---

> **Public distribution repo** — server source is not included. Install via
> `npx -y @markusvankempen/zendesk-mcp-server` or `pip install zendesk-mcp-server-py`.
> See [docs/PUBLIC_REPO.md](./docs/PUBLIC_REPO.md) for the private dev workflow.
