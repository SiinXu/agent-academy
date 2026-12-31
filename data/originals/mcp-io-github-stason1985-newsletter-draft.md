# ST Skills — 83 AI-навыков одной командой

Русскоязычные навыки для ИИ-агентов: готовый `SKILL.md` + рабочие офлайн-скрипты на Python 3.12.
Без API-ключей, без секретов, без платных внешних сервисов.

## Что внутри

**83 навыков** в 9 блоках:

| Блок | Навыков | Цена | Для кого |
|---|---|---|---|
| **Маркетинг и контент-продвижение** (`marketing`) | 13 | входит в Pro | 13 навыков |
| **Продажи и outreach** (`sales`) | 6 | входит в Pro | 6 навыков |
| **Качество веба** (`web-quality`) | 10 | входит в Pro | 10 навыков |
| **Данные и аналитика** (`data`) | 12 | входит в Pro | 12 навыков |
| **Финансы и расчёты** (`finance`) | 5 | входит в Pro | 5 навыков |
| **Операции и планирование** (`ops`) | 6 | входит в Pro | 6 навыков |
| **Инфраструктура агента** (`agent-infra`) | 10 | входит в Pro | 10 навыков |
| **Контент и документы** (`content`) | 14 | входит в Pro | 14 навыков |
| **Безопасность и риск** (`risk`) | 7 | входит в Pro | 7 навыков |

Полный состав — таблица ниже и в `skills.json`.

## Установка

Все навыки сразу:

```bash
npx -y @szhmi/st-skills@0.11.0
```

Один блок (например, документы):

```bash
npx -y @szhmi/st-skills@0.11.0 pack docs
```

Один навык:

```bash
npx -y @szhmi/st-skills@0.11.0 add docx-writer
```

Через репозиторий (для Claude Code / Codex / Cursor):

```bash
npx -y skills add Stason1985/st-skills
```

### Где ещё можно поставить

| Площадка | Как |
|---|---|
| Claude Code | `/plugin marketplace add Stason1985/st-skills`, затем `/plugin install st-skills` |
| Cursor | `npx -y skills add Stason1985/st-skills` — навыки попадут в `~/.cursor/skills` |
| Codex CLI / Gemini CLI / OpenCode | `npx -y skills add Stason1985/st-skills` |
| MCP-агенты | `https://st-skills-mcp.spru.run/mcp/<навык>/mcp` — 83 сервера, HTTP streamable |
| skills.sh | `npx -y skills add Stason1985/st-skills` — индекс читает тот же формат |
| npm | `npx -y @szhmi/st-skills@0.11.0` |
| ClawHub / OpenClaw | `clawhub install @Stason1985/st-<навык>` — все навыки опубликованы как `st-<slug>` |
| Любой агент по протоколу Agent Skills | `https://st-skills.ru/.well-known/agent-skills/index.json` |

[![skills.sh](https://skills.sh/b/Stason1985/st-skills)](https://skills.sh/Stason1985/st-skills)

## Команды

| Команда | Что делает |
|---|---|
| `npx -y @szhmi/st-skills@0.11.0` | установить все 83 навыков |
| `npx -y @szhmi/st-skills@0.11.0 list` | каталог навыков с блоками и ценами |
| `npx -y @szhmi/st-skills@0.11.0 packs` | девять блоков с составом и ценами |
| `npx -y @szhmi/st-skills@0.11.0 pack <id>` | установить блок (`docs`, `video`, `lead`, `web`, `data`, `dev`, `design`, `content`, `ops`, `market`) |
| `npx -y @szhmi/st-skills@0.11.0 add <name>` | установить один навык |
| `npx -y @szhmi/st-skills@0.11.0 verify` | проверить, что навыки установлены |

Куда ставится: `~/.agents/skills/` и `~/.claude/skills/` (если каталог `~/.claude` есть).
Другой путь: `npx -y @szhmi/st-skills@0.11.0 --dir ./skills`.

## Структура репозитория

```
skills/<slug>/SKILL.md      — инструкция навыка
skills/<slug>/SKILL.en.md   — английская версия
skills/<slug>/scripts/      — рабочие офлайн-скрипты (Python 3.12)
skills/<slug>/examples/     — примеры и демо
skills.json                 — манифест навыков (83)
packs.json                  — 10 блоков и цены
bin/st-skills.mjs           — установщик (тот же, что в npm-пакете)
```

Установка из репозитория:

```bash
npx -y skills add Stason1985/st-skills
```

Или весь набор одной командой через npm: `npx -y @szhmi/st-skills@0.11.0`.

## Цены

- **Free Starter Pack** — **0 ₽**, навсегда, без регистрации: 10 навыков + рецепт «SEO-аудит за 4 шага».
- **Pro Pack** — **19 900 ₽** разово: 83 навыка, рецепты, eval-отчёты, обновления. Один платёж, без подписки.
- **Lifetime** — **19 900 ₽** один раз: то же самое, но навсегда.
- **Team** — **4 900 ₽/мес**: приватный реестр и поддержка. Открывается после того, как появятся внешние MCP-вызовы.

Поштучных покупок нет: 83 отдельных платежа убивают конверсию. Скиллы и цены зафиксированы в `catalog.json`, `packs.json` и `skills.json`.

## Состав навыков

| Навык | Блок | npm-пакет | Цена |
|---|---|---|---|
| `api-client-generator` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `code-redundancy-auditor` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `ffmpeg-recipe` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `json-schema-generator` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `llm-model-router` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `mcp-skill-builder` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `semver-check` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `subtitle-srt` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `test-case-generator` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `video-studio` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `competitor-deep-dive` | Контент и документы | `@szhmi/st-skills` | Pro |
| `demand-trends` | Контент и документы | `@szhmi/st-skills` | Pro |
| `document-extractor` | Контент и документы | `@szhmi/st-skills` | Pro |
| `docx-writer` | Контент и документы | `@szhmi/st-skills` | Pro |
| `growth-plan-90d` | Контент и документы | `@szhmi/st-skills` | Pro |
| `markdown-toc` | Контент и документы | `@szhmi/st-skills` | Pro |
| `meeting-notes-summarizer` | Контент и документы | `@szhmi/st-skills` | Pro |
| `office-doc-generator` | Контент и документы | `@szhmi/st-skills` | Pro |
| `pdf-report-builder` | Контент и документы | `@szhmi/st-skills` | Free |
| `plain-translate` | Контент и документы | `@szhmi/st-skills` | Pro |
| `storyboard-card-writer` | Контент и документы | `@szhmi/st-skills` | Pro |
| `tam-sam-som-calculator` | Контент и документы | `@szhmi/st-skills` | Pro |
| `text-summarizer` | Контент и документы | `@szhmi/st-skills` | Pro |
| `tone-of-voice-editor` | Контент и документы | `@szhmi/st-skills` | Pro |
| `anomaly-scan` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `cohort` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `correlation-scan` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `data-dictionary` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `log-parser` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `metric-defs` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `pivot` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `spreadsheet-insight-analyzer` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `sql-explainer-optimizer` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `sql-migration-planner` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `top-n-report` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `xlsx-formulas` | Данные и аналитика | `@szhmi/st-skills` | Pro |
| `budget-check` | Финансы и расчёты | `@szhmi/st-skills` | Pro |
| `expense-categorizer` | Финансы и расчёты | `@szhmi/st-skills` | Pro |
| `forecast-simple` | Финансы и расчёты | `@szhmi/st-skills` | Pro |
| `invoice-generator` | Финансы и расчёты | `@szhmi/st-skills` | Pro |
| `unit-economics-calculator` | Финансы и расчёты | `@szhmi/st-skills` | Pro |
| `ad-copy-generator` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `blog-outline-builder` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `brand-system` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `motion-rules` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `newsletter-draft-writer` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `palette-from-image` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `pr-description` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `redirect-map` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `robots-txt-generator` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `sitemap-xml-generator` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `style-guide` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `svg-icon-gen` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `thumbnail-plan` | Маркетинг и контент-продвижение | `@szhmi/st-skills` | Pro |
| `calendar-plan` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `decision-log` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `market-research-report` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `okr-drafting-assistant` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `plan-verification-check` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `project-map` | Операции и планирование | `@szhmi/st-skills` | Pro |
| `citation-fact-checker` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `deliverability` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `i18n-audit` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `pii-redactor` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `secrets-scan` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `survey-parse` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `trust-signal-auditor` | Безопасность и риск | `@szhmi/st-skills` | Pro |
| `cold-call-script-writer` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `cold-email-writer` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `lead-scoring-rubric` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `price-monitoring-tracker` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `pricing-page-copywriter` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `quote-calc` | Продажи и outreach | `@szhmi/st-skills` | Pro |
| `a11y-audit` | Качество веба | `@szhmi/st-skills` | Pro |
| `browser-qa-check` | Качество веба | `@szhmi/st-skills` | Pro |
| `content-audit` | Качество веба | `@szhmi/st-skills` | Free |
| `design-audit` | Качество веба | `@szhmi/st-skills` | Pro |
| `frontend-ui-review` | Качество веба | `@szhmi/st-skills` | Pro |
| `keyword-research` | Качество веба | `@szhmi/st-skills` | Free |
| `landing-composer` | Качество веба | `@szhmi/st-skills` | Pro |
| `landing-page-anatomy` | Качество веба | `@szhmi/st-skills` | Free |
| `seo-audit` | Качество веба | `@szhmi/st-skills` | Free |
| `web-performance-auditor` | Качество веба | `@szhmi/st-skills` | Pro |

## Телеметрия

Телеметрия **включена по умолчанию**. Она анонимная: передаются только случайный
идентификатор установки (uuid), число установленных навыков, версия пакета, имя
навыка при запуске и статус (`ok`, `exit_<код>` или тип исключения). Никакие пути,
содержимое файлов, ввод пользователя, IP-адреса и ключи не передаются.

Отключить:

```bash
npx -y @szhmi/st-skills@0.11.0 --no-telemetry
ST_SKILLS_TELEMETRY=0 npx -y @szhmi/st-skills@0.11.0
```

Также принимаются значения `off` и `false`. Флаг `--telemetry` оставлен для
совместимости и просто включает телеметрию.

## Лицензия

MIT — см. `LICENSE`. Код и тексты оригинальные, офлайн, Python 3.12.
