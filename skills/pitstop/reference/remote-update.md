# Part B: remote update with no build on the server

Why: a small server (4–8 GB RAM) runs out of memory building a modern app. The build crashes or takes minutes,
and the site is down the whole time. Move the build to the developer machine and keep the server to the swap.
In practice, the full cycle took about 90 s including the build, and the site was down for about **5 s**.

```
laptop                                   server
──────                                   ──────
pack:  build (portable mode) ──┐
       zip (build + sources)   │
ship:  sha256, upload ─────────┼──▶ endpoint: verify sha256 → status "uploading"
       poll status ◀───────────┤             backup DB (background) → ready.json
                               │    watchdog: prepare while the site is up
                               │              stop site (downtime starts)
                               │              copy changed files, swap build, migrate if needed
                               │              start site, health check
                               └──◀           done  |  rolled-back (everything restored)
```

## 1. Pack (developer machine)

- **Build in portable mode.** For Next.js, use `next build --webpack`. Webpack output runs from any folder on any
  machine, and native modules (better-sqlite3, sharp) are left out of the bundle and load from the server's
  own `node_modules`. Turbopack output is tied to the build machine. Test the move before you trust any other bundler.
- **Build-time public values** (`NEXT_PUBLIC_*`, `VITE_*`, …) get baked into the bundle. Read them from a
  committed `.env.production` that holds public values only. Before building, scan the source for every
  `NEXT_PUBLIC_*` it uses and **stop if one is missing**. Otherwise localhost URLs end up live.
- **Absolute-path leak guard.** After the build, search the server output for `file://<this project path>`. If
  it's there, refuse to pack. Known case: Prisma 7's generated client does
  `path.dirname(fileURLToPath(import.meta.url))`, and webpack bakes the *build machine's* URL into it. On Linux the
  path still resolves, so nothing breaks there. On Windows the site won't start ("File URL path must be absolute").
  Patch that line to `path.join(process.cwd(), '<generated dir>')` during the build only, and restore it in a
  `finally`.
- **Prerendered pages that read the DB** get built from the *laptop's* database. Make `sitemap` and any
  data-reading page `dynamic = "force-dynamic"` (or ISR that revalidates on the server). After building, check the
  prerender manifest for routes that read data.
- **What goes in:** the build output renamed to `.next-ready/` (without `cache/`, `dev/`, `trace`), sources the
  runtime reads (`public/`, `prisma/`, `content/`, `package.json`, `package-lock.json`, config files), the server
  scripts with CRLF line endings for Windows, the watchdog binary, and `version.txt` (`YYYYMMDD-HHMM`), also
  written to `.next-ready/<app>-build.txt`.
- **What stays out:** `.env`, databases, `data/`, logs, uploads, generated Prisma clients (regenerated on the
  server).
- Zip with whatever is available: `7z`, then `bsdtar`, then `zip`. Name the file `<app>-update-<version>.zip`.
  The package size should be around 20 MB.

## 2. Ship (CLI)

1. `GET status`. Is the watchdog running? If not, explain the manual first install and stop.
2. Without `--yes`, show the running version and the last update, then exit with code 3.
3. Pack (or use `--package <zip>`), compute the sha256, and `POST ?version=&sha256=` with the raw body. Stream it.
   Don't load the file into memory twice.
4. Poll status every 2 s for up to 15 min. **Connection errors and 502s during the swap are expected:** print
   "site is restarting…" once and keep polling. Print each new stage once. Exit 0 on `done`, and 1 on `failed` or
   `rolled-back`, printing the message (which names the backup file).
5. `--status` shows the last update. `--no-wait` returns right after the upload.

## 3. Upload endpoint (site)

- Same key check as the admin API. With no key configured, return 404.
- **Refuse with 409 if the watchdog isn't running** (the watchdog sets `<APP>_WATCHDOG=1` in the site's env).
  Nobody would install the package.
- Refuse with 409 if another update is in a busy stage that moved less than 15 min ago. Older than that counts as
  stuck, and a new upload is allowed.
- Stream the body to a temp file while hashing, and cap the size (300 MB). If the sha256 doesn't match, report the
  size received. **Next 16 `proxy`/middleware silently truncates bodies at 10 MB**, so keep this path out of the
  matcher. The mismatch message should say so.
- Rename the temp file to `package.zip`, write the status `backing-up`, and **respond right away**. Run the backup
  in the background: a big database would hit the proxy timeout (Cloudflare: 100 s). Only after the backup, write
  `ready.json` (`{version, sha256, file, backup}`) and set the status to `handed-off`. If the backup fails, set the
  status to `failed` and install nothing.
- Write the status atomically (temp file + rename). The watchdog writes it too.

## 4. The watchdog does the rest

Read `watchdog.md`.

## Manual fallback

Keep the old way working: unzip on the server, close the site window, and run `start.bat`. It sees
`.next-ready/`, swaps it in without building, runs `npm ci` only if the lockfile changed, and runs migrations
only if a new one exists. Add `rollback.bat`, which swaps `.next-previous` back. Document both in `docs/ops.md`.

## Other stacks

| Stack | Portable build | Swap unit |
|---|---|---|
| Next.js | `next build --webpack` (standalone output works too, then the swap unit is `.next/standalone`) | `.next/` |
| Remix / React Router, SvelteKit, Nuxt, Astro (node adapter) | the normal production build | `build/` / `.output/` / `dist/` |
| Rust / Go server | cross-compile (`cargo xwin`, `GOOS=windows`) | the single binary + assets |
| Static site | build | the whole folder, with no watchdog restart (just an atomic dir swap) |

Rules that don't change: build off the server, verify the checksum, back up before the swap, health-check, roll back.
