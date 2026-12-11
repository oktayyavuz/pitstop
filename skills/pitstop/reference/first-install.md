# First install on the server (the only manual one)

Until the watchdog runs on the server, nothing can be shipped remotely. Write these steps into the project's
`docs/ops.md` in the user's language, with the real names filled in. Keep them short and numbered: the user does
them over RDP or SSH, often in a hurry.

## Server prep (once per server)

1. **Node LTS** (the same major version as on the developer machine), and `git` is not needed.
2. **Windows:** a small VDS often has 4–8 GB of RAM. Even with no builds on the server, set the page file to a
   fixed 4–12 GB, so a fallback server build or a big `npm ci` can't run out of memory.
3. **Start at boot:** a Scheduled Task, "At startup", that runs `start.bat service` from the site folder ("Run
   whether user is logged on or not"). On Linux, a systemd unit (see `watchdog.md`).
4. **What's in front:** a Cloudflare Tunnel (no open ports, 100 MB body limit, 100 s timeout) or a reverse proxy.
   Make sure `/api/<app>/*` isn't cached and isn't blocked by a WAF rule that dislikes large POSTs.
5. **Antivirus:** if allowed, exclude the site folder's `node_modules` and `.next` from real-time scanning. It's
   the biggest cause of slow swaps.

## The first package

1. Build the full package locally (the same pack, with the watchdog exe inside, plus a `.env.example`).
2. On the server, copy the **contents** of the zip into the site folder. Windows "Extract all" creates a subfolder
   named after the zip, so copy what's *inside* it.
3. Create `.env` from `.env.example`: DB path, secrets, `<APP>_KEY_SHA256` (the user pastes the hash line they
   generated, never the key), and `PORT`.
4. Close the old site window if there is one, then run `start.bat`. Expect `npm ci`, migrations, the swap of the
   ready build, and then a line like `[<app>crew …] watchdog started`.
5. On the developer machine: `<app> login` (paste the key), `<app> status`, then `<app> ship`, which only reports
   that the server is ready. From now on, `<app> ship --yes`.

## Migrating from an old manual setup

If the server already runs the site the old way (zip + bat, or build on the server):

- Keep the DB and `.env`. Back up the folder first: a copy of `data/` and the database is enough.
- Install the first watchdog package as above. `start.bat` detects that `version.txt` doesn't match the build and
  does a one-time setup.
- Keep the old manual path working as a fallback (see "Manual fallback" in `remote-update.md`).

## What to tell the user afterwards

- Where the logs are (`logs/<app>.log`, `logs/server.log`).
- How to roll back by hand: close the window and run `rollback.bat`.
- Which DB backups exist and where they are.
- What was verified on the real server and what wasn't. For example: "self-update of the watchdog not yet
  exercised on Windows".
