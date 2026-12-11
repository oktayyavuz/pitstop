# The watchdog (supervisor + installer)

A small native program that **is** the site's parent process. It starts the site, restarts it if it crashes, and
installs packages the site hands it. Write it in Rust: one static exe, no runtime, cross-compiled with
`cargo xwin build --release --target x86_64-pc-windows-msvc`. Dependencies: `serde_json`, `sha2`,
`zip` (deflate only). Keep it under ~700 lines.

## Main loop

```
start: if processing.json exists → we crashed mid-install → resume: roll back (or finish, if past the swap)
loop:
  spawn site (node … start -p $PORT), env <APP>_WATCHDOG=1
  every second:
    if site exited → log, wait 5 s, respawn
    if ready.json exists → rename to processing.json → install() → remove processing.json
```

## install()

1. **Prepare while the site is up** (no downtime yet):
   - Verify the zip's sha256 against ready.json, and unpack it into `_staging/`. Stage: `preparing`.
   - Compare every staged file with the live one (size first, then the bytes) and keep the list of **changed
     files only**. On Windows, antivirus scans every written file: copying all 1,500 files took 26 s, while only
     the changed ones took under 1 s.
   - If `package-lock.json` changed, run `npm ci` in a separate folder and stage `installing-packages`. Remove
     `NODE_ENV` from its env, or `npm ci` skips the devDependencies you need (prisma, tsx).
   - Is there a migration folder that isn't live yet? Remember the answer. `npx` takes ~6 s to start on Windows,
     so skip migrate when there's nothing new.
2. **Swap** (downtime starts, stage `installing`). Record the time.
   - Stop the site. On Windows, use `taskkill /PID <pid> /T /F`: kill the tree, not just node.
   - Copy the changed files, moving each overwritten one into `_backup/` first. Retry renames a few times,
     because Windows briefly locks files.
   - If needed, replace `node_modules` (rename old → backup, new → live).
   - Run migrations if there are new ones.
   - Swap the build: `.next` → `.next-previous`, `.next-ready` → `.next`. Carry over `cache/fetch-cache` (the
     data cache). Drop the rest of the old cache: a Turbopack cache once grew to 12 GB.
   - Write `<app>-build.txt` and the lockfile copy.
3. **Start and health-check** (stage `starting`):
   - Every path in `<APP>_HEALTH` (`/,/api/health`) must return 200. The first path is the main one.
   - Give it up to **90 s** to come up. If the site *answers with errors* (5xx) for **15 s**, it's broken, so
     don't wait the full 90.
   - Pick a health path that touches the DB but is cheap.
   - Once healthy, the downtime is over. Write it to `downtimeMs`, run the optional `npm run <app>:after`
     (data patches) with the site up, and set the stage to `done`.
4. **Roll back** on any error after the swap started (stage `rolling-back` → `rolled-back`): stop the site,
   restore every file from `_backup/`, restore `node_modules` and `.next`, start the old site, and say so in
   the status message along with the backup name. **Migrations aren't reversed.** The DB backup from the upload
   step is the way back, and the message says which file it is.
5. Clean up `_staging/` and `_backup/`.

## Updating the watchdog itself

A running exe is locked on Windows. If the package's `<app>crew.exe` differs from the running one, write it as
`.new.exe`, finish the install, then **exit with code 75**. `start.bat` sees 75, moves `.new.exe` over the old
one, and starts it again. If the exe is identical, don't touch it, or every update ends in a pointless restart.

## start.bat (Windows)

Settings at the top: `SITE_NAME`, `PORT`, `<APP>_HEALTH`, `<APP>_LANG`. Its jobs:
- Check that `node` exists.
- If `version.txt` ≠ `.next/<app>-build.txt` (first install or manual update), refuse if the port is already in
  use. Then run `npm ci` only if the lockfile ≠ `node_modules/.<app>-lock.json` (otherwise just `prisma generate`),
  then `migrate deploy`. If `.next-ready` exists, swap it in. Otherwise build on the server as a last resort, with
  a webpack retry if it runs out of memory.
- Loop: run the watchdog. On 75, swap the exe and run it again. On any other exit, wait 5 s and run it again.
- `start.bat service` appends output to `logs/server.log`, for a Scheduled Task at boot.
- `start.bat rollback`: swap `.next-previous` back and start the site (`rollback.bat` calls this).
- Keep the bat ASCII-only (cmd.exe and UTF-8 don't mix). Put the bilingual messages in two `set` blocks chosen by
  `<APP>_LANG`.

## Linux

Same program, with no `taskkill`; send SIGTERM to the process group instead. If the user already runs systemd,
pick one of two setups:
- **Watchdog as the service.** `ExecStart=/srv/app/<app>crew`, `Restart=always`, and in `RestartForceExitStatus=75`
  handle the self-update.
- **systemd supervises the site, the watchdog is a oneshot installer** triggered by a `.path` unit that watches
  `ready.json`. It uses `systemctl stop/start` for the swap. That's simpler when systemd is already the habit.

## Status file

The watchdog writes `{stage, version, message, downtimeMs, at}` atomically. It also appends a human-readable log
to `logs/<app>.log`, with timestamps in local time and messages in the configured language.
