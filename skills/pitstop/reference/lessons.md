# Lessons (each one broke production once)

1. **The Linux move test can't catch Windows path bugs.** A baked `file:///home/…` URL still resolves on Linux.
   On Windows, the site won't start at all. The pack step has to grep for this machine's path and refuse.
2. **The proxy/middleware matcher silently truncates bodies at 10 MB** (Next 16 `proxyClientMaxBodySize`). The
   upload "succeeds", but the sha256 doesn't match. Exclude the update path from the matcher.
3. **Request timeouts at the edge.** Cloudflare cuts a request at 100 s, and a tunnel's body limit is 100 MB.
   Back up in the background, respond right away, and keep the packages small.
4. **The sitemap built from the laptop's DB** listed deleted pages. Google then reported the 404 page (which is
   automatically noindex) as a "noindex" problem. Make every route that reads data dynamic.
5. **`npm ci` with `NODE_ENV=production`** skips devDependencies, so the migrate CLI disappears. Remove
   `NODE_ENV` for the install.
6. **Antivirus on Windows** scans every written file. Copy only the files that changed, and find them before the
   downtime starts.
7. **`npx` takes ~6 s to start on Windows.** Run migrate only when a new migration folder exists.
8. **Killing node isn't enough.** Kill the process tree (`taskkill /T /F`), or the port stays busy.
9. **A locked exe can't replace itself.** Use `.new.exe`, exit code 75, and let the launcher swap it. Skip all of
   that when the bytes are identical.
10. **The build cache grows without limit** (12 GB once). Keep only the data cache when you swap.
11. **"Extract all" on Windows creates a subfolder named after the zip.** In the first-install instructions, tell
    the user to copy the *contents* into the site folder.
12. **Hardlinked `node_modules` in a test folder** will corrupt the real one when the watchdog writes into it.
    Copy with `cp -a --reflink=always` (or a real copy).
13. **Migrations aren't rolled back.** The message after a rollback has to name the DB backup file.
14. **A wrong key shouldn't be saved.** `login` validates against the server before it stores anything.
15. **Status must survive the downtime.** The CLI treats connection errors during the swap as "restarting", not
    as failure.
16. **Agents read `--help` badly and `commands --json` well.** Always ship the JSON command tree, plus stable
    exit codes.
