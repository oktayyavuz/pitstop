# Pitstop contract (files, env, stages)

`<app>` = the short name chosen for the project (CLI binary, env prefix, folders). Every moving part (site endpoint, watchdog, CLI, `start.bat`) talks through the files and
variables below. Change one side, change the others.

## Files on the server (relative to the site folder)

| Path | Written by | Meaning |
|---|---|---|
| `data/<app>/package.zip` | site (upload endpoint) | the uploaded package, sha256 verified |
| `data/<app>/ready.json` | site, after the DB backup | `{ "version", "sha256", "file": "package.zip", "backup" }` → hand-off to watchdog |
| `data/<app>/processing.json` | watchdog | `ready.json` renamed while it works (crash-safe: found at start ⇒ finish/roll back) |
| `data/<app>/status.json` | site, then watchdog | `{ "stage", "version", "message", "downtimeMs", "at" }` (written atomically: tmp + rename) |
| `data/<app>/_staging/` | watchdog | unpacked package, prepared while the site is still up |
| `data/<app>/_backup/` | watchdog | files that were overwritten, restored on roll back |
| `version.txt` | package | running version `YYYYMMDD-HHMM` |
| `.next-ready/` | package | build made on the developer machine (`.next` minus cache) |
| `.next-previous/` | start.bat / watchdog | the build before the last swap (manual roll back) |
| `.next/<app>-build.txt` | start.bat / watchdog | version of the build inside `.next` |
| `node_modules/.<app>-lock.json` | start.bat / watchdog | copy of the package-lock used for the installed `node_modules` |
| `<app>crew.exe` / `<app>crew.new.exe` | package | the watchdog; a new one is dropped as `.new.exe`, watchdog exits 75, start.bat swaps it |
| `logs/<app>.log` | watchdog | human log |

## Environment

| Variable | Where | Meaning |
|---|---|---|
| `PORT` | start.bat → watchdog → site | default 3000 |
| `<APP>_HEALTH` | start.bat → watchdog | comma separated paths that must return 200, first one is the main check, e.g. `/,/api/health` |
| `<APP>_LANG` | anywhere | `en` or `tr`; otherwise detected from `LANG` |
| `<APP>_WATCHDOG=1` | watchdog → site | the site refuses uploads without it (nobody would install them) |
| `<APP>_KEY_SHA256` | server `.env` | only for projects without an admin panel: sha256 of the key. Otherwise the panel issues the token and the DB holds its hash |
| `<APP>_SITE`, `<APP>_KEY` | developer machine | optional overrides for the CLI (CI, scripts). Normally `<app> login` stores the key in the OS keyring |

## Stages (`status.json.stage`)

`uploading → backing-up → handed-off → preparing → [installing-packages] → installing → starting → done`

Failure ends in `failed` (nothing was touched, or the swap never started) or `rolled-back` (everything restored).
`rolling-back` is shown while it happens. A stage other than `done`/`failed`/`rolled-back` that has not moved for
15 minutes counts as stuck: the site accepts a new upload.

## HTTP

- `GET  /api/<app>/update` → `{ watchdog, runningVersion, status }`
- `POST /api/<app>/update?version=YYYYMMDD-HHMM&sha256=<hex>` (raw zip body) → `{ version, size, sha256 }`
- `GET  /api/<app>/v1/manifest` → command manifest for the CLI (see `admin-cli.md`)
- `*    /api/<app>/v1/<path>` → admin routes. Body `{ dryRun: true }` = preview; destructive routes need `{ confirm: true }`

All of them: `Authorization: Bearer <key>`, `Accept-Language: en|tr`. Errors: `{ "error": "…" }` + HTTP status.
With no active token (none issued or all revoked, and no `<APP>_KEY_SHA256`), every endpoint answers 404: closed, not advertised.
- `POST /api/<app>/pair` → `{ deviceCode, userCode, expiresIn }` · `POST /api/<app>/pair/poll` → `{ pending }` / `{ token }` (once) / 4xx (optional device pairing)

## Exit codes (CLI)

`0` ok · `1` server/network error · `2` usage error · `3` confirmation needed (`--yes`) · `4` key missing/rejected
