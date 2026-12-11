---
name: pitstop
description: Sets up "run the site from your laptop" in a new or existing web project. Two parts that work alone or together. (1) An admin CLI that talks to a small admin API on the site, reusing the admin panel's own logic, with dry runs, confirmation for destructive actions and an audit trail. (2) Remote updates with no build on the server, where the build happens locally, the package is uploaded and checksummed, a watchdog on the server swaps it in with seconds of downtime, and it rolls back automatically if the site comes up unhealthy. Use when starting a project that will be self-hosted (VPS/VDS, Windows or Linux), or when someone says "manage the site from the terminal", "admin CLI", "update without building on the server", "zero-downtime deploy to my VPS", "rollback", "watchdog". Turkish triggers: "siteyi terminalden yönet", "CLI ile yönetim", "uzaktan güncelleme", "sunucuda build almadan güncelle", "kesintisiz güncelleme", "bekçi", "geri dönüş", "yeni projeye uzaktan yönetim kur".
---

# Pitstop: drive the site from your laptop

A pit stop: the car never leaves the race. The heavy work (building) happens off the track, the swap takes
seconds, and if the car doesn't run, the old parts go back on.

This skill is a **method, not a package**. It tells you how to build these pieces *inside the user's project*,
in its own stack and conventions, from the project's first day. No code is installed from here. The
`reference/` files carry the design, the contracts and the lessons. Write the code fresh for the project.

## Language / Dil

- Talk to the user in the language they write in (Turkish or English).
- Everything you generate is **bilingual (EN + TR)**: CLI help, CLI messages, API error messages, watchdog log and
  status messages. Use one helper everywhere, `t(en, tr)`. Pick the language from `--lang`, then
  `<APP>_LANG`, then the OS `LANG` (`tr*` → Turkish). The CLI sends `Accept-Language`, so server errors come back
  in the same language. Stage codes, JSON keys and identifiers stay English, so scripts and agents can rely on them.

## The two parts

| | What the user gets | Read |
|---|---|---|
| **A. Admin CLI** | `<app> posts publish 42 --dry-run`, `<app> users ban 7 --yes`, `<app> backup`, JSON when piped, safe for scripts and AI agents | `reference/admin-cli.md` |
| **B. Remote update** | `<app> ship` builds locally, uploads, and you watch the stages: site down ~5 s, auto rollback if unhealthy | `reference/remote-update.md`, `reference/watchdog.md` |

| **C. Everything around it** | bots/workers shipped in the same package and restarting themselves, APK/desktop releases via `<app> release`, idempotent data patches, jobs, queryable audit log, a CLI guide for AI assistants | `reference/beyond.md` |

All of it shares one key, one base URL and one CLI. Wire format: `reference/contract.md`. The one manual step,
the first install on the server: `reference/first-install.md`.
Before you write code, read `reference/lessons.md`. Each line in it cost real downtime once.

## Run this when starting a project

1. **Ask only what you can't see.** Read the repo first: framework, DB, auth library, admin panel, proxy/middleware.
   Ask the user only:
   - where it runs (Windows VDS / Linux VPS / container), and how much RAM
   - what sits in front (Cloudflare tunnel / nginx / nothing), which sets the body-size and timeout limits
   - the CLI's name (short, e.g. the app's initials), and whether they want A, B, C or all
   - what else runs next to the site (bots, workers, mobile or desktop apps), which decides which parts of C apply
2. **Plan in a few lines** and get a yes. List the files you will add, the commands, and the key flow. Don't scaffold before that.
3. **Build A (admin API + CLI)** following `admin-cli.md`. Start with read-only commands, then write commands
   with `preview`, then destructive ones.
4. **Build B (pack → upload → watchdog)** following `remote-update.md` + `watchdog.md`.
5. **Add C where it fits**: sidecars in the package, release routes, data patches, and `docs/cli-for-agents.md`
   with recipes, linked from the project's `CLAUDE.md`/`AGENTS.md`.
6. **Prove it locally before it touches a server** (checklist below).
7. **First install is manual** (the watchdog isn't on the server yet). Write the steps from `first-install.md` for the user. After that,
   every update is `<app> ship --yes`.
8. **Hand over**: a short `docs/ops.md` in the project (both languages, or the user's language), with what was
   verified and what was not, as separate lists.

## Non-negotiables

- **The key never passes through you.** By default the admin panel issues it ("CLI access" card: generate,
  regenerate, revoke, last use) and the user pairs it with `<app> login`, or with `login --device` and approves in
  the panel. The server stores only its sha256. The CLI keeps it in the OS keyring (file 0600 as fallback, env var for CI). Never print it, never echo it
  into a command, never commit it. Give the user the one-liner and let them run it.
- **Every write has a preview.** `--dry-run` asks the server to validate the request and report what would change. Destructive or bulk
  routes refuse without `--yes` and the CLI exits with code 3. The same rules hold for the panel and the CLI,
  because the CLI calls the panel's own server code. Never write a second, parallel implementation of the rules.
- **Shipping to production is the user's call, every time.** Build and verify freely. Ask before `ship --yes`,
  unless the user has explicitly given standing approval in this project. If they have, record it in the project's
  `CLAUDE.md` (see `beyond.md` §9).
- **As an agent using the CLI later:** use `--json`, preview first, show the preview, and add `--yes` only after
  the user says so. The same applies when you run the CLI on the user's behalf in later sessions.
- **The server never builds.** It only swaps files the developer machine produced.
- **Every failure path ends in a working site.** If something goes wrong before the swap, nothing is touched. If
  the site comes up unhealthy after the swap, everything is rolled back. The database backup is taken before the
  swap starts. Migrations can't be undone automatically, so tell the user the name of the backup.

## Local proof checklist (before any server)

- [ ] typecheck, lint and tests pass. The CLI builds, and `<app> commands --json` lists every route.
- [ ] Every write command runs with `--dry-run` and writes nothing. Destructive commands without `--yes` exit with code 3.
- [ ] Generate a token in the panel → `login` pairs it. Regenerate → the old token gets a 401. Revoke → 404.
      `login --device` works with approve and with deny.
- [ ] A wrong key gets a 401, too many wrong keys get a 429, and with no key configured the endpoints return 404.
- [ ] The pack refuses to build while a `NEXT_PUBLIC_*` (or equivalent build-time) value is missing.
- [ ] The pack refuses when the build contains this machine's absolute paths (`file:///home/…`, `C:\Users\…`).
- [ ] **Move test:** unpack the package into a fresh folder. Hide the project folder (`bwrap --tmpfs <project>` or
      a container), then start the watchdog there with a throwaway `.env`. Use random keys, no real secrets, and
      turn off mail, push and cron jobs.
- [ ] If there are sidecars: change one, ship it, and check that it restarted itself on the new version.
- [ ] `ship` a good package and check that the stages end in `done` and the measured downtime is printed.
- [ ] `ship` a **deliberately broken** package (for example, delete the server entry of the home page). It must
      end in `rolled-back`, and the old version must serve again.
- [ ] Kill the watchdog in the middle of an install and restart it. It must finish the swap or roll back. It must
      never leave a half-swapped site.

## Adapting

- **Not Next.js:** the design holds for any framework that builds to a folder. Replace `.next` with the
  framework's build output and swap the build command. Read `remote-update.md` → "Other stacks".
- **Linux server:** the watchdog can still be the supervisor. If systemd is already there, you can let systemd
  restart the process and keep only the install/rollback logic. Read `watchdog.md` → "Linux".
- **Not SQLite:** replace the backup step with `pg_dump` or a provider snapshot. The rule stays: no backup, no swap.
- **No admin panel yet:** put the business logic in plain server functions first. The panel and the API both
  call them.
