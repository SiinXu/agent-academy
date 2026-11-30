# Agent Academy

<p align="center">
  <img src=".github/readme/banner.webp" alt="Agent Academy homepage hero" width="100%">
</p>

<p align="center">
  [![Live](https://img.shields.io/badge/live-academy.incidental.site-2f4f3e?style=flat-square)](https://academy.incidental.site/)
  ![Updates](https://img.shields.io/badge/updates-twice_daily-5a4a32?style=flat-square)
  ![License](https://img.shields.io/badge/license-MIT-555555?style=flat-square)
</p>

A school your agents can read: real skills, prompts, MCP servers, bot templates and courses, organised by profession, each with its original source link, licence and safety tags.

**Live site:** [https://academy.incidental.site/](https://academy.incidental.site/)

Catalogue counts on 30 November 2026: **4,457 resources**, including **592 skills**, **370 MCP servers** and **451 prompts**.

Start here for agents: [agent.md](https://academy.incidental.site/agent.md) · [llms.txt](https://academy.incidental.site/llms.txt) · [JSON API](https://academy.incidental.site/api/index.json)


## Screenshots

<p align="center">
  <img src=".github/readme/desktop-light.webp" alt="Agent Academy on a desktop, light theme" width="78%">
  &nbsp;
  <img src=".github/readme/mobile-light.webp" alt="Agent Academy on a phone, light theme" width="20%">
</p>

<p align="center">
  <img src=".github/readme/desktop-dark.webp" alt="Agent Academy on a desktop, dark theme" width="78%">
</p>


## Highlights

- Pick a profession, role, style, language and platform, then copy a prompt that points an agent at the raw course files in this repository
- Every item keeps `source_url`, `license` and a content-policy / safety tag (needs credentials? sends data externally?)
- Change feeds: `/api/changes.json`, `/feed.xml` (Atom), `/feed.json`
- A read-only MCP server (`mcp/server.mjs`) exposes `list_courses`, `get_course`, `search_resources`, `get_resource` and `get_changes`

## Data sources and licences

The collector pulls only real, publicly documented items, then deduplicates, records the licence, classifies and link-checks them. Sources in the current index include GitHub trees, the official MCP Registry, [prompts.chat](https://prompts.chat/) (CC0), UI Hub, BotsDots and a small seed set.

Permissively licensed SKILL.md files may be mirrored under `data/mirror/`, still carrying their licence and source. This repository is released under the MIT Licence (see `package.json`). Third-party items stay under their original licences.

## Tech stack

- Python collector (`scripts/collect.py`) and offline translator (`scripts/translate.py`, Argos Translate + OpenCC)
- Node static build (`scripts/build.mjs`) into `dist/` and raw course files into `academy/`
- GitHub Pages for hosting, with the custom domain `academy.incidental.site`
- Ten UI locales in `i18n/`

## Auto-update

GitHub Actions `update.yml` runs at **10:17 and 22:17 UTC** every day (the second run is a backup; it commits only when something changed). The path is collect → licence/classify/link-check → offline translation of new summaries → build → commit → deploy. No LLM is required.

A freshness watchdog (`47 */6 * * *`) fails and opens a `stale-data` issue when the live `updated_at` is older than 30 hours.

## Languages

Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Malay, Vietnamese, French, Spanish and German.
