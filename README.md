# Pitstop

**English** · [Türkçe](README.tr.md)

> The car never leaves the race. The heavy work happens off the track, the swap takes seconds, and if the car
> doesn't run, the old parts go back on.

Pitstop is a **Claude Code skill** for self-hosted web apps. When you start a project (or later), it teaches
Claude to build two things **inside your own codebase**:

**1. An admin CLI** that can do anything your admin panel can.

```
$ myapp posts publish 42 --dry-run
would: publish post 42 · notify: no
$ myapp users ban 7
needs confirmation: run again with --yes          (exit 3)
$ myapp commands --json | jq '.routes[].cmd'      # agents read this
```

- It calls **the panel's own server code** (it runs "as" the admin), so permissions, validation and the audit log
  stay in one place.
- Every write has a `--dry-run` preview. Destructive and bulk actions need `--yes`.
- Commands come from a **server manifest**: add a route on the site and it appears in the CLI, with no new CLI release.
- It prints human-readable output in a terminal and JSON when piped. Exit codes stay stable for scripts and AI agents.
- **Pairing from the admin panel**: generate a token in the panel's "CLI access" card and paste it into
  `myapp login`, or run `myapp login --device` and approve the code in the panel with no copy-paste. Regenerate
  or revoke with one click. The token stays in the OS keyring, and the server keeps only its hash.

**2. Remote updates with no build on the server.**

```
$ myapp ship --yes
building… 34 s · uploading 19.8 MB · 20261211-1402
  backing-up → handed-off → preparing → installing → starting
  done (site was down 5.9 s)
```

- The build runs on your machine. The small server only swaps files.
- The package is verified with sha256, and the database is backed up before anything changes.
- A tiny native **watchdog** prepares the update while the site keeps running, then stops the site for a few
  seconds, copies only the changed files, migrates only if there's a new migration, and health-checks the result.
- **Automatic rollback** if the site doesn't come back healthy, plus crash recovery if the watchdog dies halfway.
- It can update itself (exit code 75), restart the site after a crash, and still supports a manual zip install as a fallback.

**3. Everything around it.** Bots and workers ride in the same package and restart themselves on a new version.
`myapp release android app.apk` publishes mobile or desktop builds, and the apps update themselves from it.
Data patches are idempotent and applied after a healthy ship, jobs can be started and watched, the audit log
answers "who changed this?", and a generated `docs/cli-for-agents.md` makes "ask Claude to fix it" safe.

Everything it generates speaks **English and Turkish**: CLI help, messages, API errors and watchdog logs.

## Why a skill and not a library?

Every project has its own auth, its own panel, its own database and its own server. A library would have to
guess all of that. A skill reads your repo and builds the pieces in your stack and conventions. It also carries
the hard part: the [contracts](skills/pitstop/reference/contract.md) and the
[lessons](skills/pitstop/reference/lessons.md) that each cost a production outage once (Windows path leaks in
webpack builds, 10 MB proxy body truncation, Cloudflare's 100 s timeout, antivirus slowing every file copy…).

## Install

As a plugin:

```
/plugin marketplace add oktayyavuz/pitstop
/plugin install pitstop@pitstop
```

Or copy the folder:

```bash
git clone https://github.com/oktayyavuz/pitstop
cp -r pitstop/skills/pitstop ~/.claude/skills/
```

## Use

In your project, ask Claude something like:

- "Set up pitstop for this project: admin CLI and remote updates. Server is a Windows VPS behind Cloudflare."
- "Add an admin CLI for this app" (part 1 only)
- "I want to update the site without building on the server" (part 2 only)

Claude reads the repo and asks only what it can't see (server OS, what's in front of it, the CLI's name). It
writes a short plan and builds once you approve it. Then it proves everything locally (dry runs, a move test, a
deliberately broken package that has to roll back) before anything touches your server.

## What's inside

```
skills/pitstop/
  SKILL.md                   the workflow and the rules Claude follows
  reference/admin-cli.md     admin API + CLI design (route table, manifest, keys, exit codes)
  reference/remote-update.md pack → upload → hand-off, per-stack notes
  reference/watchdog.md      supervisor + installer algorithm, Windows and Linux
  reference/contract.md      files, env vars, stages, HTTP: how the parts talk
  reference/beyond.md        sidecars, app releases, data patches, jobs, agent guide
  reference/first-install.md the one manual install on the server
  reference/lessons.md       the things that broke production once
```

Best fit: Next.js (+ Prisma/SQLite) on a Windows or Linux VPS. The design carries over to any framework that
builds to a folder.

## Safety

- Claude never sees your key. You generate it on your own machine, and the server stores only the sha256.
- Shipping to production always asks you first.
- Every failure path ends in a working site. Migrations can't be undone automatically, so the rollback message
  names the database backup.

## License

MIT
