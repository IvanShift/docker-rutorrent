# AGENTS.md — docker-rutorrent

## О проекте

Docker image for ruTorrent + rTorrent with controlled source builds (exact refs/checksums and base/frontend digests), Alpine Linux base, and container filesystem/runtime configuration. Builds are not byte-reproducible: packages come from the floating Alpine branch (`apk upgrade`) and CI consumes the exact source inputs configured in `Dockerfile`.

The active ruTorrent application code lives in the fork at:

`/home/dev/Documents/my_projects/ruTorrent`

The local Codex skill for this repository is `.codex/skills/docker-rutorrent/SKILL.md`. Use it together with this file when deciding whether a change belongs in the Docker image or in the ruTorrent fork.

## Как читать правила

Общие правила — `~/.agents/AGENTS.md`; здесь только проектное. Перед работой в области из указателя прочитать её справочник целиком.

## Указатель справочников

| Когда читать (область, каталоги и файлы, вид задачи) | Справочник |
|---|---|
| Где что лежит: каталоги репозитория (`rootfs/`, `tests/`, `scripts/`, `packaging/`, `certs/`, `.tmp/upstream/`), клоны форков ruTorrent, rTorrent и libtorrent и их ветки; в каком репозитории делать правку («Repository Boundary»), старые ссылки на `overrides/rutorrent/`; устройство форка ruTorrent: `rutracker_check`, NNMClub, `Snoopy`, XMLRPC, `Torrent` | [docs/agents/rules/domain-repositories.md](docs/agents/rules/domain-repositories.md) |
| Правка `Dockerfile`, `packaging/`, `.dockerignore`, `scripts/rutorrent-image-tests.list`, аргументов сборки и пинов (ruTorrent, rTorrent, libtorrent, FFmpeg, nginx, UnRAR, GeoLite2, плагины), порядок выпуска native-коммитов, сводка версий в `README.md`; сбои сети и DNS при сборке, в тестах и в контейнере (curl 6, curl 22) | [docs/agents/rules/build-deps.md](docs/agents/rules/build-deps.md) |
| Сборка образа, тесты `tests/ci`, `tests/shell`, `tests/update-config`, `tests/smoke`, сборка legacy, ручной осмотр контейнера, CI в `.github/workflows/` (concurrency, публикация), smoke-контейнеры, общие инструменты гейтов и native-деревьев; перед созданием образов, контейнеров, томов, веток и worktree (учёт ресурсов задачи) и перед уборкой; раздача агентов и параллельная работа | [docs/agents/rules/checks.md](docs/agents/rules/checks.md) |
| `rootfs/`, startup и миграции `/config` (`update-config`), `UID`/`GID`, `HTTP_AUTH`, native actors и `build-docker-helpers.sh`, FPM-пулы и `/healthz`, s6, watchdog, logrotate, `gen-http-passwd`, очередь FileBot, загрузка через iframe | [docs/agents/rules/domain-runtime.md](docs/agents/rules/domain-runtime.md) |
| Ревью коммита, ветки, слияния, раунда исправлений или PR в этом репозитории; бриф ревьюеров и исполнителей; самопроверка автора | [docs/agents/rules/review.md](docs/agents/rules/review.md) |
| Правила, общие с другими торрент-проектами: ревью и бриф ревьюеров (общий порядок ревью, skill `torrent-review`); самопроверка автора перед отчётом исполнителя; правка абзаца «Owner's Remediation Workflow (2026-10-07)», у которого в этом ядре намеренная копия; перед созданием контейнеров, томов, веток и worktree и перед уборкой (раздел «Уборка ресурсов задачи») | [~/.agents/rules/family-torrent.md](/home/dev/.agents/rules/family-torrent.md) |

## Режимы работы

### Change Workflow

1. For ruTorrent behavior bugs, edit `/home/dev/Documents/my_projects/ruTorrent` first.
2. Run the smallest matching ruTorrent checks there, for example `npm test -- --runInBand <spec>` under `tests/`, `node --check <file>`, and `php -l <file>` when PHP is available.
3. Build or smoke-test `docker-rutorrent` only after the fork contains the intended ruTorrent change.
4. Do not recreate `overrides/rutorrent/` (see Repository Boundary for the one exception).

### Owner's Remediation Workflow (2026-10-07)

During an authorized fix campaign, fix small related defects as they are found. Record larger findings in the task's single findings ledger and resolve them before final acceptance. Check for existing owners/helpers and remove confirmed scoped duplication instead of adding parallel implementations. Verify each behavior change while fixing it, then run the integrated gates on the frozen candidate. When the owner requests one commit, aggregate the approved changes into one commit per affected repository. Update local agent guidance when the workflow changes; keep ignored instructions and task reports local. If the owner updates the bug lists during execution, reread those lists and include the new findings before freezing the final candidate. This does not authorize push or deploy.

Учёт ресурсов при создании, их уборка и параллельная работа агентов — [docs/agents/rules/checks.md](docs/agents/rules/checks.md), «Clean Up Task Resources» и «Run Independent Work In Parallel».

## Проверки

Use a local tag, container name and volumes of your own. `ivanshift/rutorrent:latest` is the published tag, and `rutorrent`, `rutorrent_config` and `rutorrent_data` are the names of the production example in the README.

## Коммиты и сдача

### Commit Scope

Stage exact paths. This repository often contains untracked diagnostic scripts and task files (`tasks/`); do not include them unless the owner explicitly asks.

## Инварианты проекта

Do not implement ruTorrent PHP/JS/CSS/plugin behavior changes in this repository. Make those changes in the ruTorrent fork, then build this Docker image against the fork through `RUTORRENT_REPO` / `RUTORRENT_REF`.

### Repository Boundary

Что принадлежит этому репозиторию и что форку ruTorrent, старые ссылки на `overrides/rutorrent/` — [docs/agents/rules/domain-repositories.md](docs/agents/rules/domain-repositories.md), «Repository Boundary».

<!-- agent-model-policy:start -->
## Модели вспомогательных агентов

Для новых вспомогательных агентов действует следующая политика по умолчанию; она имеет приоритет над прежними рекомендациями выбора модели в этом файле. Правило написано через роли моделей, а не через их имена, чтобы одинаково применяться в любом инструменте запуска.

| Роль | Claude Code | Codex |
|---|---|---|
| Сильная модель | Opus последней версии | Sol последней версии |
| Слабая модель | Sonnet последней версии | Terra последней версии |

На 25.11.2026 это Opus 5.5 (`claude-opus-5-5`), Sonnet 5.5 (`claude-sonnet-5-5`), Sol 6.2 (`gpt-6.2-sol`) и Terra 6.1 (`gpt-6.1-terra`). При выходе новой версии роль переходит к ней.

- **Сильная модель.** На ней выполняются:
  - код-ревью кода, коммита, PR или раунда исправлений (решение владельца 19.11.2026);
  - независимая перепроверка находок и расследование причины;
  - исследовательский браузер: запись, сбои, гонки, свободный проход, поиск экземпляров класса;
  - сведение итогов и разбор находок.
- **Слабая модель — вся механика, обязательно** (решение владельца 25.11.2026). Это обязанность, а не разрешение. К механике относятся:
  - стенды, заготовки данных и пользователей;
  - гейты и наборы тестов, батареи мутантов;
  - выборочные сверки и сбор улик;
  - браузерные сценарии по готовому списку и сравнение кандидата с парой production;
  - rebase с побайтно тем же патчем и переформатирование отчётов;
  - уборка ресурсов.
- **Остальные вспомогательные агенты** по умолчанию работают на слабой модели.
- **Слабая модель — только на уровне рассуждения не ниже `high`** (решение владельца 31.10.2026). На `medium` она читает крупные файлы сканом вместо чтения целиком. Механика, даже если она идёт на сильной модели, выполняется на `high`, а не на максимальном уровне.
- **Модель и уровень указывать явно в каждом вызове агента.** Вызов без модели берёт основную модель сессии: 25.11.2026 так вся механика приёмки молча ушла на сильную модель.
  - Claude Code, Agent: `model: "sonnet"`, `effort: "high"`.
  - Claude Code, Workflow: `agent(…, {model: 'sonnet', effort: 'high'})`.
  - Codex: `codex exec -m <Terra последней версии> -c model_reasoning_effort=high` или профиль с этими значениями.
- **Смешанный кусок делить.** Механику выносить в отдельного агента на слабой модели, суждение оставлять на сильной.
- **Многоагентная проверка.** Оркестровать так, чтобы вывод агентов не попадал в контекст координатора (в Claude Code — Workflow, разрешён владельцем 19.11.2026): общий бриф, короткий структурированный возврат, подробности в файле. Подробности — раздел 16 `~/.agents/skills/agent-throughput/SKILL.md`.
- **Качество важнее экономии.** Если слабая модель не обеспечивает нужного качества на конкретной задаче или модель роли недоступна в инструменте запуска, использовать подходящую альтернативу и кратко сообщить причину. Обязательные проверки и уровень рассуждения не ослаблять ради смены модели.

Это правило относится к вспомогательным агентам и само по себе не меняет основную модель пользователя.
<!-- agent-model-policy:end -->
