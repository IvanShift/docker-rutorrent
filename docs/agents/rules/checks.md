# Проверки

**Что внутри и когда читать.** Сборка локального образа и все тестовые входы (`tests/ci`, `tests/shell`, `tests/update-config`, `tests/smoke`), сборка legacy, ручной осмотр свежего контейнера, группы concurrency и публикация в CI, правила smoke-контейнеров, общие инструменты гейтов и native-деревьев; учёт и уборка ресурсов задачи (контейнеры, тома, scratch, файлы root) и правило владельца о параллельной работе агентов. Читать перед сборкой образа, прогоном тестов и гейтов, правкой `.github/workflows/`, `tests/` и `scripts/verify_publish_revision.py`, перед раундом проверок с несколькими агентами, перед созданием образов, контейнеров, томов, веток и worktree (учёт при создании), перед уборкой и перед разбиением работы между агентами. Общие правила проверок (ранние и итоговые гейты, повторы, discovery, длительность, упавший на CI тест) — `~/.agents/rules/checks.md`.

## Build & Test

Обновление зависимостей и пинов — [build-deps.md](build-deps.md), «Dependency Updates».

```sh
# Build a local image
docker build --tag rutorrent-local:dev .

# What CI runs (.github/workflows/build.yml)
# tests/ci needs host php with the SimpleXML (Debian/Ubuntu php-xml), tokenizer
# and posix extensions: under CI=true or GITHUB_ACTIONS=true a missing php or
# extension fails the PHP-backed tests instead of skipping them (host_php.py).
python3 -m unittest discover -s tests/ci -p 'test_*.py'
tests/shell/run.sh            # syntax, executable-bit, service and logrotate fixtures
docker run --rm --pull=never --entrypoint /bin/sh \
  --mount "type=bind,src=${PWD}/tests/update-config,dst=/tests/update-config,readonly" \
  rutorrent-local:dev /tests/update-config/run.sh
tests/update-config/single-file-mounts.sh rutorrent-local:dev
tests/update-config/signals.sh rutorrent-local:dev
tests/smoke/default.sh rutorrent-local:dev   # also runs identity, conf-persistence, mediainfo and the bootstrap scenarios
tests/smoke/startup-regressions.sh rutorrent-local:dev
tests/smoke/stop-untied.sh rutorrent-local:dev
tests/smoke/log-rotation.sh rutorrent-local:dev
tests/smoke/erasedata-fpm-rename.sh rutorrent-local:dev
tests/smoke/retrackers-metadata.sh rutorrent-local:dev native
tests/smoke/upgrade-permissions.sh rutorrent-local:dev   # executes the README offline repair commands
tests/smoke/runtime-contracts.sh rutorrent-local:dev     # named GID, access log, both FPM pools' argv override, upload limit
python3 tests/smoke/http-runtime.py rutorrent-local:dev --scope watchdog  # frame headers, HTTP_AUTH=false watchdog
tests/smoke/filebot.sh <image built with FILEBOT=true>   # also runs tests/smoke/filebot-queue.sh
tests/smoke/pidfd.sh <FileBot image> linux/amd64
tests/smoke/erasedata-rename.sh <FileBot image> linux/amd64
# Local acceptance only: the default scope also drives the real WebUI (Chrome, Node).
python3 tests/smoke/http-runtime.py rutorrent-local:dev

# Legacy build (RTORRENT_BRANCH=v0.9.8); CI has a required real-daemon job
docker run --rm --pull=never --entrypoint /bin/sh \
  --mount "type=bind,src=${PWD}/tests/update-config,dst=/tests/update-config,readonly" \
  <legacy image> /tests/update-config/legacy-098.sh
tests/smoke/legacy-098.sh <legacy image>
tests/smoke/stop-untied.sh <legacy image>
tests/smoke/retrackers-metadata.sh <legacy image> legacy
tests/smoke/runtime-contracts.sh <legacy image>

# Manual look at a fresh container
docker run --pull=never --name rutorrent-dev -d --stop-timeout 60 \
  -v rutorrent-dev-config:/config -v rutorrent-dev-data:/data rutorrent-local:dev
attempt=0
until docker exec rutorrent-dev rutorrent-healthcheck; do
  attempt=$((attempt + 1))
  test "$attempt" -lt 120 || { docker logs rutorrent-dev; exit 1; }
  test "$(docker inspect -f '{{.State.Running}}' rutorrent-dev)" = true || { docker logs rutorrent-dev; exit 1; }
  sleep 1
done
# Health is loopback-only; other addresses receive 403.
docker exec rutorrent-dev php85 -r 'echo "OK\n";'
docker rm -f -v rutorrent-dev && docker volume rm rutorrent-dev-config rutorrent-dev-data
```

With the default `HTTP_AUTH=true`, `GET /` answers 401 until `gen-http-passwd` creates the first user.

CI concurrency: a pull request keeps one group per ref and cancels its older run; push, schedule and manual runs each get a workflow-level group per event, ref and commit. These groups use GitHub's default single pending slot, which cancels a pending run for the next arrival, so merging them again lets a re-run or a manual run displace a pending push to `master`. Only the publish job has a job-level group: the fixed `publish-rutorrent`, shared by every commit and event, with `queue: max` (up to 100 pending jobs in the order they started waiting; a full queue cancels later arrivals) and `cancel-in-progress: false` (GitHub rejects `queue: max` together with `cancel-in-progress: true`). Publishers therefore run one at a time, and inside that lock `scripts/verify_publish_revision.py` refuses a commit that is no longer `master` before the staging uploads and again before the release tags move. This keeps an older commit from moving the release tags back after a newer `master` has been published. It does not make the `master` read and the registry writes atomic: a publication whose commit stops being `master` after its last check still completes, and the tags reach the new `master` only when that commit's own run publishes. Every job runs on `ubuntu-24.04` (`ubuntu-24.04-arm` for arm64), not a moving `-latest` label. `tests/ci/test_workflow_contract.py` parses the workflow files (`tests/ci/workflow_yaml.py`, a strict subset parser), lexes their run scripts (`tests/ci/shell_scan.py`) and pins the group semantics as GitHub compares them (without case), the single publish group, the runner of every job in every workflow file, each gate as a whole unconditional top-level command with no failure-masking construct, and the revision check before every registry write; it replays interleaved publishers under GitHub's documented queue rules and also runs `tests/shell/run.sh` over stub checks. `tests/ci/test_image_labels.py` freezes the image labels; the arm64 index entry carries no platform variant, which Docker resolves as `v8`.

Smoke containers: shell harnesses start them only through `smoke_run`/`smoke_create` in `tests/smoke/lib.sh` and Python harnesses only through `smoke_harness.run_argv`/`start_container`, which put this run's `io.ivanshift.smoke.owner` label in the same argv; containers are removed only through the owner-checked helpers. A detached start in a shell harness needs a `cleanup()` that calls one of the `lib.sh` removal helpers and is installed for `EXIT`. `tests/ci/test_smoke_resource_scheme.py` enforces this on the lexed and parsed harnesses; its only exception is one exact foreground `--rm` statement in `tests/smoke/startup-regressions.sh`.

## Agent Throughput

Follow `~/.agents/skills/agent-throughput/SKILL.md` for builds, waits, gates, reviews and reports, for Claude and Codex alike. The 2026-10-29 measurement over 47 agents found model turns dominant: reviewers spent 85 % of their active time in the model and implementers 59 %, and 89 % of tool calls ran under 3 s while each cost a 10-12 s model turn. So write a round's checks as one script with a short summary, keep long output in logs, and reuse the shared tools instead of new drivers: native trees through `/home/dev/Documents/my_projects/rtorrent/.codex/skills/rtorrent-native/rt-tree.sh` (ccache builder `rtorrent-builder:libtorrent-47114f09-ccache`), ruTorrent upstream-branch gates in `/home/dev/Documents/my_projects/ruTorrent/.scratch/split25-gates/`, and the fork's `tools/matrix.sh`. Build the full production image only for final acceptance, not on every round, and do not disable the BuildKit cache without a reason. Before a full round on a new design, run its decisive probe (termination, stall, the legitimate path it must not break).

## Task Resources And Parallel Work

### Clean Up Task Resources

This section owns the container, volume and scratch rules for every agent, including the parallel waves below.

Общие с ruTorrent пункты (учёт при создании, удаление только своего, файлы root) — `~/.agents/rules/family-torrent.md`, раздел «Уборка ресурсов задачи»; остальные — ниже.

- Remove each agent's idle scratch promptly after copying unique logs and verification evidence into the ignored task report directory, with checksums and the tested source/image identity. Stop and reap that agent's fixture processes before deleting their files.
- Use `--rm` for disposable containers and `docker rm -v` for retained test containers: the image declares `VOLUME /data /config`, so a plain `docker rm` leaves two anonymous volumes behind. Record anonymous volume IDs from container mounts before removal and remove only the recorded named volumes. Keep shared builders and build caches unless explicitly authorized otherwise.
- Coordinate the final cleanup after all resource-producing agents finish. Never count or prune Docker volumes while other agents run. Reconcile the ledger with live state and report removed, deliberately retained and blocked resources separately from test results.

### Run Independent Work In Parallel

The owner's standing rule, the same as in the ruTorrent fork's `docs/agents/rules/domain-throughput.md`, "Run Independent Work In Parallel": finish work sooner by running every independent part of it at the same time, with as many agents as the session allows. Work that waits behind a small agent pool, or behind one long-running agent, is the default to avoid.

- **Split small, one agent each.** One agent per file, or per part of a large file, for review; one agent per finding or pair of findings for verification; one agent per section for a report. On 2026-09-30 batches of five findings per verifier made each verifier run 15-25 minutes.
- **Pipeline, not barrier.** Start a unit's next stage as soon as its own previous stage is done. Wait for everything only when a step needs all results: deduplication, the final document.
- **Do not wait on one slow agent.** Start the next stage for the units that are done, and split the slow unit's work across several agents instead of waiting for it.
- **Sequential only where there is a real dependency:** git history operations, edits of the same file, a step that consumes a previous step's result.
- **Isolation is what makes it safe.** Every agent gets its own scratch directory and its own container and volume name prefix; container, volume and cleanup rules are in "Clean Up Task Resources".
- The workflow concurrency cap comes from `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` in `~/.claude/settings.json` (50 on 2026-09-30). Use the actual session limit when dispatching.
- Before a large wave, say in one line what it is for, how many agents it takes and roughly how long.
- **Check before re-running.** Agents fail when the account's session usage limit is reached ("You've hit your session limit") or when the machine sleeps; an agent marked failed may already have written its result file. Re-run only the units whose results are missing.
