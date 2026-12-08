# Репозитории и форк ruTorrent

**Что внутри и когда читать.** Каталоги этого репозитория и соседние клоны форков ruTorrent, rTorrent и libtorrent с их ветками и разрешениями владельца; что принадлежит этому репозиторию и что форку ruTorrent («Repository Boundary») и как поступать со старыми ссылками на `overrides/rutorrent/`; краткое устройство форка ruTorrent: плагин `rutracker_check`, трекер NNMClub, HTTP-клиент `Snoopy`, XMLRPC, класс `Torrent`. Читать, когда нужно найти, где лежит код, тест или пакет, перед решением, в каком репозитории делать правку, когда отчёт или задача ссылается на `overrides/rutorrent/`, перед работой с соседними форками и перед разбором ошибок `rutracker_check` и трекеров.

## Key Directories

| Path | Purpose |
|------|---------|
| `/home/dev/Documents/my_projects/ruTorrent` | Active IvanShift ruTorrent fork. Put ruTorrent PHP/JS/CSS/plugin changes here. |
| `/home/dev/Documents/my_projects/rtorrent` | Local clone of the IvanShift rTorrent fork (`origin` = `https://github.com/IvanShift/rtorrent`, `upstream` = `rakshasa/rtorrent`). Native daemon patches live on its `rutorrent-native` branch; `master` mirrors upstream. |
| `/home/dev/Documents/my_projects/libtorrent` | Local clone of the IvanShift libtorrent fork (`origin` = `https://github.com/IvanShift/libtorrent`, created 2026-10-18; `upstream` = `rakshasa/libtorrent`). Upstream libtorrent PR branches (`up/l<N>-*`) live there; `master` mirrors upstream. Since 2026-11-16 the owner permits fork patches to libtorrent on that clone's `rutorrent-native` branch, and the image builds the library from this fork through `LIBTORRENT_REPO`, pinned by `LIBTORRENT_VERSION` to a commit of that branch. |
| `rootfs/` | Container filesystem overlay (s6 services, nginx, php-fpm configs) |
| `overrides/rutorrent/` | Removed legacy overlay; do not recreate it (see Repository Boundary). |
| `.tmp/upstream/` | Extracted upstream ruTorrent source, if present, for reference/diffing only |
| `tests/` | CI test entry points and smoke scenarios (`tests/ci`, `tests/shell`, `tests/update-config`, `tests/smoke`) |
| `scripts/` | CI helpers, such as the ruTorrent check gate `verify_rutorrent_checks.py` |
| `packaging/` | APKBUILDs for local packages (MediaInfo, screenshots FFmpeg, UnZip, libxml2, FileBot-only chromaprint), each built in its `*-builder` stage on the shared `apk-builder` signing key. libsndfile uses the stable Alpine package. |
| `certs/` | Validated Let's Encrypt certificate used only when Alpine needs the compatibility chain |

## Architecture Notes

Главное правило границы — ядро [AGENTS.md](../../../AGENTS.md), «Инварианты проекта»: поведение ruTorrent меняется только в форке.

### Repository Boundary

`docker-rutorrent` owns:

- Dockerfile dependency pins and build stages
- rTorrent/libtorrent/PHP/nginx/s6 runtime configuration
- `rootfs/` startup scripts, `/config` migration, and container health/runtime behavior
- build-time fetching of third-party ruTorrent plugins such as `geoip2` and `ratiocolor`

`/home/dev/Documents/my_projects/ruTorrent` owns:

- ruTorrent core PHP/JS/CSS changes
- bundled ruTorrent plugins and plugin fixes
- `rutracker_check`, including tracker-specific behavior for RuTracker and NNMClub
- compatibility fixes in `webui.js`, `httprpc`, `xmlrpc.php`, `Snoopy.class.inc`, or other ruTorrent-owned files

If a bug report or old task points at `overrides/rutorrent/...`, treat it as historical context from the old overlay model. Recover the old file from git history only for comparison, then port the minimal still-needed change into the ruTorrent fork instead of recreating the overlay. Recreate `overrides/rutorrent/` only when the Dockerfile intentionally reintroduces an overlay layer and the README/AGENTS contract is updated in the same change.

### rutracker_check Plugin

The active `rutracker_check` plugin lives in `/home/dev/Documents/my_projects/ruTorrent/plugins/rutracker_check/`. It checks if torrents have been updated on their source trackers. Key components:

- **`check.php`**: Main checker infrastructure (`ruTrackerChecker` class). Defines `run_ex()` which iterates registered trackers and calls their handlers.
- **`trackers/*.php`**: Per-tracker implementations. Each file registers itself via `registerTracker($commentPattern, $announcePattern, $handler)`.
- **`createTorrent($torrent, $hash, $oldTorrent = null)`**: Core method that replaces a torrent in rtorrent when an update is detected; it takes a parsed `Torrent` object. Handles the stop/erase/reload cycle.

These notes summarize the fork for orientation and can lag behind the pinned commit. The fork's own `AGENTS.md` and its code at `RUTORRENT_REF` are authoritative.

### NNMClub Tracker (`trackers/nnmclub.php`)

Custom tracker implementation in the ruTorrent fork that bypasses Cloudflare Turnstile CAPTCHA:

1. **Scrape** the BitTorrent tracker directly (not behind Cloudflare) for fast checks
2. **Download guest .torrent** from `download.php` (not behind Cloudflare) for update detection
3. **Patch passkey** in guest torrents: the dummy credential is replaced with the passkey taken from the current torrent's own announce metadata. Passkeys are never harvested from other torrents; without one the replacement is refused.

Key discoveries:
- NNMClub passkeys are **per-user**, not per-torrent (interchangeable)
- `download.php` works without authentication
- Tracker `bt02.nnm-club.cc:2710` accepts direct scrape requests

### Snoopy HTTP Client

The plugins use ruTorrent's `Snoopy` class (`php/Snoopy.class.inc`) for HTTP requests. It supports cookies, redirects, and is integrated with `loginmgr` for automatic authentication.

### rTorrent XMLRPC

Communication with rTorrent is done via `rXMLRPCRequest` / `rXMLRPCCommand` classes defined in ruTorrent's `php/xmlrpc.php`. The Docker image uses rTorrent's tinyxml2 XML-RPC backend.

### Torrent Class

`php/Torrent.php` — bencode parser/serializer. Key methods:
- `hash_info()` — SHA1 of the info dictionary
- `announce()` / `announce_list()` — getter/setter for tracker URLs
- `save($path)` — serialize and write to disk
