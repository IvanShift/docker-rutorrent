# Ревью: дополнения docker-rutorrent

**Что внутри и когда читать.** Где обвязка ревью четырёх торрент-репозиториев и метод ревью, проектные дополнения к методу (Alpine, busybox и musl, владельцы ресурсов в `/config`, `/data` и `rootfs/`, тяжёлая нагрузка, гигиена кода со скриптами и миграциями) и самопроверка автора. Читать перед ревью коммита, ветки, слияния, раунда исправлений или PR в этом репозитории, перед брифом ревьюеров и исполнителей и перед отчётом исполнителя. Общий охват ревью — `~/.agents/rules/review.md`.

## Review Method

Общий порядок ревью торрент-проектов (skill `torrent-review`) — `~/.agents/rules/family-torrent.md`, раздел «Ревью».

Method, not effort, decides what a review finds: on 2026-10-22 three independent reviews of one ruTorrent commit overlapped on only four of 29 findings. For every review here:

- **Every external command and function the change calls, failing in every way:** a missing binary or extension, a non-zero exit, partial output, a function in `disable_functions`, a different implementation (the image is Alpine, so busybox and musl behave differently from GNU and glibc). Check that the documented fallback fires each way, not only the way the author's test models it.
- **Every resource the change acquires already has an owner:** a file under `/config` or `/data`, a service UID, a log, a generated configuration. Find the rootfs script or migration that owns it before adding another path.
- **Documented is not the same as right:** for a limit, default or migration, ask whether a bad value fails open or closed and whether the operator can see it.
- **Run the heaviest legitimate workload the previous image handled** (a large `/data`, thousands of torrents, slow or unusual volume filesystems) against every changed timeout or limit.
- **Mutate every line of new logic**, and review the failure paths of test fixtures and probes.
- **One instance means a class:** sweep for the rest before reporting, and split review agents by method, not only by area.
- **Code hygiene is its own check and its own agent**, with `git grep` or a run as evidence: duplication inside the change and against existing rootfs scripts, migrations and test helpers; dead code (functions, variables, parameters, imports, branches, files and test helpers nothing calls or sources; an API that only its own tests call is a dead-code candidate); unreachable code (conditions the real startup order cannot meet, fallbacks for a binary the image always ships); a hand-written step where an existing script or helper already owns it; empty or vacuous tests (a smoke check that asserts nothing, tautologies, self-checking mocks, a check that still passes with the change reverted, a test file the runner never invokes or discovers, a name that promises more than the test checks).
- **Read the change as its reviewer will:** does the stated purpose need every changed line, and is every sentence of the commit or PR text true of the code?
- Самопроверка автора перед каждым отчётом — `~/.agents/rules/family-torrent.md`, раздел «Самопроверка автора».

## Полное код-ревью для всех агентов

Остальные пункты раздела — `~/.agents/rules/review.md`, «Полное код-ревью для всех агентов».

- Дубли, мёртвый и недостижимый код, ручные реализации вместо готовых helper-ов и холостые тесты искать по пункту «Code hygiene» раздела «Review Method» (там же: API, которое вызывают только его тесты, — кандидат в мёртвый код; тавтологии, самопроверяющиеся mocks, отсутствие discovery, имена, обещающие больше проверки).
