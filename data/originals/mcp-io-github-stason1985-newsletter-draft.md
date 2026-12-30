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
npx -y @szhmi/st-skills
```

Один блок (например, документы):

```bash
npx -y @szhmi/st-skills pack docs
```

Один навык:

```bash
npx -y @szhmi/st-skills add docx-writer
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
| npm | `npx -y @szhmi/st-skills` |
| Любой агент по протоколу Agent Skills | `https://st-skills.ru/.well-known/agent-skills/index.json` |

[![skills.sh](https://skills.sh/b/Stason1985/st-skills)](https://skills.sh/Stason1985/st-skills)

## Команды

| Команда | Что делает |
|---|---|
| `npx -y @szhmi/st-skills` | установить все 83 навыков |
| `npx -y @szhmi/st-skills list` | каталог навыков с блоками и ценами |
| `npx -y @szhmi/st-skills packs` | девять блоков с составом и ценами |
| `npx -y @szhmi/st-skills pack <id>` | установить блок (`docs`, `video`, `lead`, `web`, `data`, `dev`, `design`, `content`, `ops`, `market`) |
| `npx -y @szhmi/st-skills add <name>` | установить один навык |
| `npx -y @szhmi/st-skills verify` | проверить, что навыки установлены |

Куда ставится: `~/.agents/skills/` и `~/.claude/skills/` (если каталог `~/.claude` есть).
Другой путь: `npx -y @szhmi/st-skills --dir ./skills`.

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

Или весь набор одной командой через npm: `npx -y @szhmi/st-skills`.

## Цены

- **Free Starter Pack** — **0 ₽**, навсегда, без регистрации: 10 навыков + рецепт «SEO-аудит за 4 шага».
- **Pro Pack** — **19 900 ₽** разово: 83 навыка, рецепты, eval-отчёты, обновления. Один платёж, без подписки.
- **Lifetime** — **19 900 ₽** один раз: то же самое, но навсегда.
- **Team** — **4 900 ₽/мес**: приватный реестр и поддержка. Открывается после того, как появятся внешние MCP-вызовы.

Поштучных покупок нет: 83 отдельных платежа убивают конверсию. Скиллы и цены зафиксированы в `catalog.json`, `packs.json` и `skills.json`.

## Состав навыков

| Навык | Блок | npm-пакет | Цена |
|---|---|---|---|
| `api-client-generator` | Инфраструктура агента | `api-client-generator-spru` | Pro |
| `code-redundancy-auditor` | Инфраструктура агента | `code-redundancy-auditor-spru` | Pro |
| `ffmpeg-recipe` | Инфраструктура агента | `ffmpeg-recipe-spru` | Pro |
| `json-schema-generator` | Инфраструктура агента | `json-schema-generator-spru` | Pro |
| `llm-model-router` | Инфраструктура агента | `llm-model-router-spru` | Pro |
| `mcp-skill-builder` | Инфраструктура агента | `mcp-skill-builder-spru` | Pro |
| `semver-check` | Инфраструктура агента | `semver-check-spru` | Pro |
| `subtitle-srt` | Инфраструктура агента | `subtitle-srt-spru` | Pro |
| `test-case-generator` | Инфраструктура агента | `test-case-generator-spru` | Pro |
| `video-studio` | Инфраструктура агента | `video-studio-spru` | Pro |
| `competitor-deep-dive` | Контент и документы | `competitor-deep-dive-spru` | Pro |
| `demand-trends` | Контент и документы | `demand-trends-spru` | Pro |
| `document-extractor` | Контент и документы | `document-extractor-spru` | Pro |
| `docx-writer` | Контент и документы | `docx-writer-spru` | Pro |
| `growth-plan-90d` | Контент и документы | `growth-plan-90d-spru` | Pro |
| `markdown-toc` | Контент и документы | `markdown-toc-spru` | Pro |
| `meeting-notes-summarizer` | Контент и документы | `meeting-notes-summarizer-spru` | Pro |
| `office-doc-generator` | Контент и документы | `office-doc-generator-spru` | Pro |
| `pdf-report-builder` | Контент и документы | `pdf-report-builder-spru` | Free |
| `plain-translate` | Контент и документы | `plain-translate-spru` | Pro |
| `storyboard-card-writer` | Контент и документы | `storyboard-card-writer-spru` | Pro |
| `tam-sam-som-calculator` | Контент и документы | `tam-sam-som-calculator-spru` | Pro |
| `text-summarizer` | Контент и документы | `text-summarizer-spru` | Pro |
| `tone-of-voice-editor` | Контент и документы | `tone-of-voice-editor-spru` | Pro |
| `anomaly-scan` | Данные и аналитика | `anomaly-scan-spru` | Pro |
| `cohort` | Данные и аналитика | `cohort-spru` | Pro |
| `correlation-scan` | Данные и аналитика | `correlation-scan-spru` | Pro |
| `data-dictionary` | Данные и аналитика | `data-dictionary-spru` | Pro |
| `log-parser` | Данные и аналитика | `log-parser-spru` | Pro |
| `metric-defs` | Данные и аналитика | `metric-defs-spru` | Pro |
| `pivot` | Данные и аналитика | `pivot-spru` | Pro |
| `spreadsheet-insight-analyzer` | Данные и аналитика | `spreadsheet-insight-analyzer-spru` | Pro |
| `sql-explainer-optimizer` | Данные и аналитика | `sql-explainer-optimizer-spru` | Pro |
| `sql-migration-planner` | Данные и аналитика | `sql-migration-planner-spru` | Pro |
| `top-n-report` | Данные и аналитика | `top-n-report-spru` | Pro |
| `xlsx-formulas` | Данные и аналитика | `xlsx-formulas-spru` | Pro |
| `budget-check` | Финансы и расчёты | `budget-check-spru` | Pro |
| `expense-categorizer` | Финансы и расчёты | `expense-categorizer-spru` | Pro |
| `forecast-simple` | Финансы и расчёты | `forecast-simple-spru` | Pro |
| `invoice-generator` | Финансы и расчёты | `invoice-generator-spru` | Pro |
| `unit-economics-calculator` | Финансы и расчёты | `unit-economics-calculator-spru` | Pro |
| `ad-copy-generator` | Маркетинг и контент-продвижение | `ad-copy-generator-spru` | Pro |
| `blog-outline-builder` | Маркетинг и контент-продвижение | `blog-outline-builder-spru` | Pro |
| `brand-system` | Маркетинг и контент-продвижение | `brand-system-spru` | Pro |
| `motion-rules` | Маркетинг и контент-продвижение | `motion-rules-spru` | Pro |
| `newsletter-draft-writer` | Маркетинг и контент-продвижение | `newsletter-draft-writer-spru` | Pro |
| `palette-from-image` | Маркетинг и контент-продвижение | `palette-from-image-spru` | Pro |
| `pr-description` | Маркетинг и контент-продвижение | `pr-description-spru` | Pro |
| `redirect-map` | Маркетинг и контент-продвижение | `redirect-map-spru` | Pro |
| `robots-txt-generator` | Маркетинг и контент-продвижение | `robots-txt-generator-spru` | Pro |
| `sitemap-xml-generator` | Маркетинг и контент-продвижение | `sitemap-xml-generator-spru` | Pro |
| `style-guide` | Маркетинг и контент-продвижение | `style-guide-spru` | Pro |
| `svg-icon-gen` | Маркетинг и контент-продвижение | `svg-icon-gen-spru` | Pro |
| `thumbnail-plan` | Маркетинг и контент-продвижение | `thumbnail-plan-spru` | Pro |
| `calendar-plan` | Операции и планирование | `calendar-plan-spru` | Pro |
| `decision-log` | Операции и планирование | `decision-log-spru` | Pro |
| `market-research-report` | Операции и планирование | `market-research-report-spru` | Pro |
| `okr-drafting-assistant` | Операции и планирование | `okr-drafting-assistant-spru` | Pro |
| `plan-verification-check` | Операции и планирование | `plan-verification-check-spru` | Pro |
| `project-map` | Операции и планирование | `project-map-spru` | Pro |
| `citation-fact-checker` | Безопасность и риск | `citation-fact-checker-spru` | Pro |
| `deliverability` | Безопасность и риск | `deliverability-spru` | Pro |
| `i18n-audit` | Безопасность и риск | `i18n-audit-spru` | Pro |
| `pii-redactor` | Безопасность и риск | `pii-redactor-spru` | Pro |
| `secrets-scan` | Безопасность и риск | `secrets-scan-spru` | Pro |
| `survey-parse` | Безопасность и риск | `survey-parse-spru` | Pro |
| `trust-signal-auditor` | Безопасность и риск | `trust-signal-auditor-spru` | Pro |
| `cold-call-script-writer` | Продажи и outreach | `cold-call-script-writer-spru` | Pro |
| `cold-email-writer` | Продажи и outreach | `cold-email-writer-spru` | Pro |
| `lead-scoring-rubric` | Продажи и outreach | `lead-scoring-rubric-spru` | Pro |
| `price-monitoring-tracker` | Продажи и outreach | `price-monitoring-tracker-spru` | Pro |
| `pricing-page-copywriter` | Продажи и outreach | `pricing-page-copywriter-spru` | Pro |
| `quote-calc` | Продажи и outreach | `quote-calc-spru` | Pro |
| `a11y-audit` | Качество веба | `a11y-audit-spru` | Pro |
| `browser-qa-check` | Качество веба | `browser-qa-check-spru` | Pro |
| `content-audit` | Качество веба | `content-audit-spru` | Free |
| `design-audit` | Качество веба | `design-audit-spru` | Pro |
| `frontend-ui-review` | Качество веба | `frontend-ui-review-spru` | Pro |
| `keyword-research` | Качество веба | `keyword-research-spru` | Free |
| `landing-composer` | Качество веба | `landing-composer-spru` | Pro |
| `landing-page-anatomy` | Качество веба | `landing-page-anatomy-spru` | Free |
| `seo-audit` | Качество веба | `seo-audit-spru` | Free |
| `web-performance-auditor` | Качество веба | `web-performance-auditor-spru` | Pro |

## Телеметрия

Телеметрия **включена по умолчанию**. Она анонимная: передаются только случайный
идентификатор установки (uuid), число установленных навыков, версия пакета, имя
навыка при запуске и статус (`ok`, `exit_<код>` или тип исключения). Никакие пути,
содержимое файлов, ввод пользователя, IP-адреса и ключи не передаются.

Отключить:

```bash
npx -y @szhmi/st-skills --no-telemetry
ST_SKILLS_TELEMETRY=0 npx -y @szhmi/st-skills
```

Также принимаются значения `off` и `false`. Флаг `--telemetry` оставлен для
совместимости и просто включает телеметрию.

## Лицензия

MIT — см. `LICENSE`. Код и тексты оригинальные, офлайн, Python 3.12.
