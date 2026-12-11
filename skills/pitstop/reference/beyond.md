# Beyond the website: everything else the same pipe can carry

Once a project has a key, a CLI and a watchdog, everything else around the site should go through them too. One
`ship` updates the whole server. The patterns below come from real projects. Offer the ones that fit.

## 1. Sidecar programs (bots, workers, queues)

Typical: a Discord or Telegram bot, a transcoding or translation worker, a scraper. They live on the same server
and talk to the site.

- **Ship them inside the site package** (e.g. `bots/<name>.exe`). The watchdog copies them like any other changed
  file. No separate zip, no separate manual install.
- **Each sidecar restarts itself when its exe changes.** Every 30 s it compares the mtime and size of its own exe
  path with the values at start. If they differ, it exits with a known code, and its own `.bat`/service starts the
  new one. Windows allows copying over a running exe only if the sidecar was started from a *copy*. So the
  launcher copies `name.exe` to `name.run.exe` and runs that, and the package overwrites `name.exe` freely.
- **Bump the sidecar's version on every release** (e.g. the Cargo version) and log it at startup. That's how you
  tell which build is actually running.
- **Sidecars use their own narrow secret and their own API** (`/api/bot/*`, Bearer `<APP>_BOT_SECRET`), never the
  admin key. Read-only features can use the site's public API, so they need no site update.
- **The first time** a sidecar gains self-restart, the old running copy doesn't watch its exe. Note in the
  hand-over that it needs one manual restart.
- Order: a sidecar that needs a new DB column ships **after** (or in the same package as) the migration. The
  watchdog migrates before the sidecars notice their new exe.

## 2. Release artifacts (mobile APK, desktop app)

When the site distributes its own apps (an Android APK, a desktop installer with an in-app updater):

- Add **raw-body admin routes**: `POST releases/android?version=&notes=` and `POST releases/desktop?…`. The body is
  the file. Store the sha256, the size and the release notes. Expose a public `GET /api/<app>/latest` that the
  apps' updaters read.
- In the CLI: `<app> release android dist/app-1.4.0.apk --notes "…"`. **Don't send the file without `--yes`.**
  The preview shows the current version → the new version, the size, and the versionCode check (it must go up).
  dryRun and confirm travel in the query string, since the body is the file.
- Keep the old file until the new one is confirmed downloadable. Then keep the last 2–3.
- The app's updater compares versions, downloads, verifies the sha256, then installs. Never trust a version string
  alone.

## 3. Data patches

One-off fixes to production data (rename a category, merge duplicates, backfill a column):

- Put them in `data-patches/<YYYYMMDD>-<name>.ts`. They're **idempotent** (safe to run twice) and record
  themselves in a `DataPatch` table when done.
- The watchdog runs `npm run <app>:after` once the site is healthy, and that applies the patches not yet
  recorded. A failure is logged and reported in the status message, but it **doesn't roll back the release**:
  the site is fine, the data fix just needs another look.
- For a patch that must not wait for a release: a `patches run <name>` CLI route with `preview` (counts, a sample
  of rows) and `destructive: true`.

## 4. A guide for the AI assistant: `docs/cli-for-agents.md`

Generate it alongside the CLI. It's what makes "ask Claude to fix the site" safe:

- The rules: always `--json`, preview with `--dry-run` when unsure, **never add `--yes` on your own** (show the
  preview, ask the user, then repeat with `--yes`), never print or ask for the key (exit 4 → tell the user to run
  `login`).
- The exit codes, the error, success and preview shapes, and the paging (`{ total, page, items }`).
- Per command: what it maps to (`METHOD path`) and the output fields.
- **Recipes** for the five tasks you actually do every week (e.g. "a video link died: list → replace →
  check"), written as copy-paste command sequences.
- The project's identifiers and their gotchas (e.g. "episode = position on the site, not the episode number").

Point the project's `CLAUDE.md`/`AGENTS.md` at it with one line.

## 5. Preview shapes that make good decisions

Uniform previews let both the user and an agent judge a change at a glance:

- edit → `changes: { field: { from, to } }`
- delete → the record, the counts of what goes with it (`comments: 41, files: 3`), and `irreversible: true`
- bulk → `matched: N`, plus a sample of up to 10 items
- job start → what it will touch and the estimated time

The success shape is `{ ok: true, data?, notice? }`. `notice` is a sentence a human would want to read.

## 6. Jobs and watching

Long work (re-checking every link, re-indexing, a big import) shouldn't run inside a request:

- `jobs types` · `jobs start <type> [--yes]` · `jobs show <id>` · `jobs watch <id>` (polls and prints
  progress until the job is done).
- Use the same pattern as the update status: one row per job, with `stage`, `progress`, `message`, `startedAt`,
  `finishedAt`.

## 7. Audit trail you can query

- The admin panel's audit log gets a "via" column, or a name suffix such as " (CLI)".
- `<app> logs [--cli] [--user X] [--since 2h]` answers "who changed this?" without opening the panel.

## 8. After-ship notification (optional)

After `ship` finishes, post one line to the team chat (a Discord or Telegram webhook):
`20261211-1402 is live · down 5.9 s` or `rolled back: <reason>`. The webhook URL lives in the local config, not
in the repo.

## 9. Standing approval, stated once

Many operators want "update the site" to mean "ship it". If the user says so explicitly, record it in the
project's `CLAUDE.md` (e.g. "the user's word *ship* or *güncelle* = run `<app> ship --yes`"). Without that line,
every ship asks first.
