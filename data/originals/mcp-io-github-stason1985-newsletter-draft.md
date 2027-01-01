# ST Skills — 84 навыков одной командой

[![Listed in Awesome Agent Skills](https://sagargupta.online/awesome-skills/badge.svg)](https://github.com/Sagargupta16/awesome-skills)

> 84 готовых рабочих сценария для агента: отчёт, аудит, расчёт — одной командой, без ключей и без сети.


Русскоязычные навыки для агентов: готовый `SKILL.md` + рабочие офлайн-скрипты на Python 3.12.
Без API-ключей, без секретов, без платных внешних сервисов.

## Навык-герой: seo-audit — «почему эта страница не в топе?»

Боль: клиент прислал URL, спрашивает «почему нас не видно в поиске», а агент не знает, с чего начать.
Навык `seo-audit` разбирает HTML-файл и выдаёт список замечаний с приоритетами: P0 — ломает индексацию,
P1 — мешает ранжированию, P2 — мелочь. Плюс общий балл. Файл отчёта — на диске, без сети и без ключей.

```bash
npx -y @szhmi/st-skills
```

Эта команда ставит бесплатные навыки (5 штук, включая `seo-audit`) в `~/.agents/skills/` и `~/.claude/skills/`.
Полный набор из 84 — по ключу тарифа: `npx -y @szhmi/st-skills@0.17.0 --key "ST-XXXX-XXXX-XXXX:<подпись>" engine`.

Откуда вы пришли — можно указать флагом `--src` (например `--src reddit`): `reddit`, `clawhub`, `github`, `youtube`, `npm`, `direct`, `telegram`, `max`, `instagram`. Это анонимный счётчик для статистики, телеметрию можно отключить флагом `--no-telemetry`.

### Что сказать агенту после установки

1. «Проверь эту страницу на техническое SEO: `python3 ~/.agents/skills/seo-audit/scripts/seo_audit.py --file page.html`»
2. «Собери отчёт по замечаниям: добавь `--out report.md` и сгруппируй список по P0 / P1 / P2.»
3. «Разбери каждое P0-замечание и скажи, что именно чинить в первую очередь.»
4. «Проверь текст страницы: `content-audit --file page.txt --keywords '...' — верни читаемость и плотность слов.»
5. «Собери карту страницы: `landing-page-anatomy --file page.html — верни блоки и чек-лист.»
6. «Сделай PDF-отчёт по результатам: `pdf-report-builder --input report.md — отчёт клиенту на почту.»
7. «Покажи, что осталось: `npx -y @szhmi/st-skills@0.17.0 list` — и назови набор под мою задачу.»

## Что внутри

**84 навыков** в 9 блоках:

| Блок | Навыков | Цена | Для кого |
|---|---|---|---|
| **Маркетинг и контент-продвижение** (`marketing`) | 13 | входит в Pro | 13 навыков |
| **Продажи и outreach** (`sales`) | 6 | входит в Pro | 6 навыков |
| **Качество веба** (`web-quality`) | 10 | входит в Pro | 10 навыков |
| **Данные и аналитика** (`data`) | 12 | входит в Pro | 12 навыков |
| **Финансы и расчёты** (`finance`) | 5 | входит в Pro | 5 навыков |
| **Операции и планирование** (`ops`) | 6 | входит в Pro | 6 навыков |
| **Инфраструктура агента** (`agent-infra`) | 11 | входит в Pro | 11 навыков |
| **Контент и документы** (`content`) | 14 | входит в Pro | 14 навыков |
| **Безопасность и риск** (`risk`) | 7 | входит в Pro | 7 навыков |

Полный состав — таблица ниже и в `skills.json`.

## Наборы под персону

Не «84 навыка», а наборы под задачу. Каждый набор — готовые славы из каталога. Внутри четырёх наборов под персону дублей нет: вместе они покрывают все 84 навыка ровно по одному разу.

| Набор | Навыков | Что закрывает | Установка |
|---|---|---|---|
| **Набор для Excel** | 17 | формулы, сводные, метрики, SQL, бюджет | `npx -y @szhmi/st-skills@0.17.0 bundle excel-kit` |
| **Набор для Git** | 24 | план разработки, версии, лишний код, тесты, секреты | `npx -y @szhmi/st-skills@0.17.0 bundle git-kit` |
| **Набор для документов** | 14 | PDF/DOCX, отчёты, конспекты, переводы | `npx -y @szhmi/st-skills@0.17.0 bundle docs-kit` |
| **Набор для текстов и продаж** | 29 | холодные письма, цены, объявления, SEO, тексты страниц | `npx -y @szhmi/st-skills@0.17.0 bundle text-sales-kit` |

Навыки в этих наборах платные (входят в Pro Pack), поэтому ставить их нужно с ключом тарифа:

```
npx -y @szhmi/st-skills@0.17.0 --key "ST-XXXX-XXXX-XXXX:<подпись>" bundle excel-kit
```

Ещё шесть наборов по сценариям (`sales-kit`, `data-kit`, `frontend-kit`, `docs-kit`, `video-kit`, `ops-kit`) работают как раньше — их состав и id не менялись; это второй срез тех же 84 навыков.

## Установка

Бесплатные навыки (5 штук) — без ключа:

```bash
npx -y @szhmi/st-skills@0.17.0
```

Полный набор по тарифу — с ключом:

```bash
npx -y @szhmi/st-skills@0.17.0 --key "ST-XXXX-XXXX-XXXX:<подпись>" engine
```

Один блок (например, документы):

```bash
npx -y @szhmi/st-skills@0.17.0 pack marketing
```

Один навык:

```bash
npx -y @szhmi/st-skills@0.17.0 add docx-writer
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
| MCP-агенты | `https://st-skills-mcp.spru.run/mcp/<навык>/mcp` — 84 сервера, HTTP streamable |
| skills.sh | `npx -y skills add Stason1985/st-skills` — индекс читает тот же формат |
| npm | `npx -y @szhmi/st-skills@0.17.0` |
| ClawHub / OpenClaw | `clawhub install @Stason1985/st-<навык>` — все навыки опубликованы как `st-<slug>` |
| Любой агент по протоколу Agent Skills | `https://st-skills.ru/.well-known/agent-skills/index.json` |

[![skills.sh](https://skills.sh/b/Stason1985/st-skills)](https://skills.sh/Stason1985/st-skills)

## Команды

| Команда | Что делает |
|---|---|
| `npx -y @szhmi/st-skills@0.17.0` | установить бесплатные навыки (5) — полный набор ставится по ключу |
| `npx -y @szhmi/st-skills@0.17.0 list` | каталог навыков с блоками |
| `npx -y @szhmi/st-skills@0.17.0 packs` | девять блоков с составом |
| `npx -y @szhmi/st-skills@0.17.0 pack <id>` | установить блок (`docs`, `video`, `lead`, `web`, `data`, `dev`, `design`, `content`, `ops`, `market`) |
| `npx -y @szhmi/st-skills@0.17.0 add <name>` | установить один навык |
| `npx -y @szhmi/st-skills@0.17.0 verify` | проверить, что навыки установлены |
| `npx -y @szhmi/st-skills@0.17.0 engine` | установить набор по тарифу из ключа и проверить каждый навык |
| `npx -y @szhmi/st-skills@0.17.0 engine verify` | проверить установленные навыки (без установки) |
| `npx -y @szhmi/st-skills@0.17.0 engine status` | что установлено, что разрешено ключом, срок и остаток дней |
| `npx -y @szhmi/st-skills@0.17.0 engine update` | обновить установленные навыки до версии пакета |

Куда ставится: `~/.agents/skills/` и `~/.claude/skills/` (если каталог `~/.claude` есть).
Другой путь: `npx -y @szhmi/st-skills@0.17.0 --dir ./skills`.

### S.T. Engine — установка по купленному пакету

Движок ставит набор по тарифу из ключа, проверяет каждый навык его собственным
скриптом (`--self-test`) и держит установленное в актуальном состоянии.
Проверка подписи идёт локально, без сети.

```bash
# сохранить лицензию (ключ + подпись)
npx -y @szhmi/st-skills@0.17.0 --key "ST-XXXX-XXXX-XXXX:<подпись>" engine

npx -y @szhmi/st-skills@0.17.0 engine         # установить набор по тарифу и проверить
npx -y @szhmi/st-skills@0.17.0 engine verify  # только проверить установленные
npx -y @szhmi/st-skills@0.17.0 engine status  # что установлено, что разрешено, срок
npx -y @szhmi/st-skills@0.17.0 engine update  # обновить до версии пакета
```

Ключ — `ST-XXXX-XXXX-XXXX`, подписан Ed25519; в нём зашиты тариф и срок.
Файл лицензии: `~/.st-skills/license.json` (или переменная `ST_SKILLS_LICENSE`).
Без действующего ключа ставятся только бесплатные навыки, платные — с понятной
ошибкой и ценой тарифа. Подробности: [`docs/engine.md`](docs/engine.md).

## Структура репозитория

```
skills/<slug>/SKILL.md      — инструкция навыка
skills/<slug>/SKILL.en.md   — английская версия
skills/<slug>/scripts/      — рабочие офлайн-скрипты (Python 3.12)
skills/<slug>/examples/     — примеры и демо
skills.json                 — манифест навыков (84)
packs.json                  — 9 блоков и цены
bin/st-skills.mjs           — установщик (тот же, что в npm-пакете)
```

Установка из репозитория:

```bash
npx -y skills add Stason1985/st-skills
```

Или весь набор одной командой через npm: `npx -y @szhmi/st-skills@0.17.0` — без ключа ставятся бесплатные навыки, полный набор — через `engine` с ключом тарифа.

## Цены

- **Free Starter Pack** — **0 ₽**, навсегда, без регистрации: 5 навыков (без ключа).
- **Pro Pack** — **19 900 ₽** разово: все навыки, рецепты, eval-отчёты, 12 месяцев обновлений. Один платёж, без подписки.
- **Lifetime** — **39 900 ₽** один раз: то же самое, но навсегда.
- **Team** — **4 900 ₽/мес**: приватный реестр и поддержка.

Поштучных покупок нет: 84 отдельных платежа убивают конверсию. Скиллы и цены зафиксированы в `catalog.json`, `packs.json` и `skills.json`.

## Состав навыков

| Навык | Блок | npm-пакет | Цена |
|---|---|---|---|
| `api-client-generator` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `code-redundancy-auditor` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
| `dev-workflow-planner` | Инфраструктура агента | `@szhmi/st-skills` | Pro |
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
npx -y @szhmi/st-skills@0.17.0 --no-telemetry
ST_SKILLS_TELEMETRY=0 npx -y @szhmi/st-skills@0.17.0
```

Также принимаются значения `off` и `false`. Флаг `--telemetry` оставлен для
совместимости и просто включает телеметрию.

### Метка окружения: внутренние тесты vs внешние пользователи

Каждая установка помечается окружением, чтобы внутренние проверочные прогоны
нельзя было выдать за пользователей:

| Метка | Когда ставится | Как считается |
|---|---|---|
| `internal` | `ST_SKILLS_TELEMETRY_ENV=internal`, CI (`CI=true`, `GITHUB_ACTIONS=true`) или контейнер агента (hostname из 12 hex + переменные `SPRU_*`) | внутренние тесты |
| `external` | всё остальное (обычная установка у человека) | внешние пользователи |

**Любой прогон для проверки обязан выполняться с `ST_SKILLS_TELEMETRY_ENV=internal`:**

```bash
ST_SKILLS_TELEMETRY_ENV=internal npx -y @szhmi/st-skills@0.17.0 --list
```

Открытые счётчики с честным разделением внешних и внутренних — на странице
<https://st-skills.ru/stats/> (данные: `GET /funnel` и `GET /stats` API).

## Лицензия

MIT — см. `LICENSE`. Код и тексты оригинальные, офлайн, Python 3.12.
