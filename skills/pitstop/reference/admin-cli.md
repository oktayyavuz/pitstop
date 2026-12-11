# Part A: admin API + CLI

Goal: anything the admin panel can do, the terminal can do too. It runs under the same rules and lands in the same
audit log. The CLI is safe to run by hand, from a script or from an AI agent.

## Shape

```
CLI  ──Bearer key, Accept-Language──▶  /api/<app>/v1/<path>  ──▶  route table  ──▶  the panel's own server code
                                                     │                                   (runs "as" the admin user)
                                                     └─ GET /manifest: the command list the CLI reads
```

## Server side

### 1. One route table

One array, one entry per command. This array is the single source of truth: the API, the manifest, `--help`, and the docs all come from it.

```ts
type Route = {
  cmd: string;               // CLI words: "posts publish"
  method: "GET" | "POST" | "PATCH" | "PUT" | "DELETE";
  path: string;              // "posts/:id/publish", :params become positional CLI args, in order
  desc: { en: string; tr: string };
  options?: Record<string, { en: string; tr: string }>;   // --name value, documented
  destructive?: boolean;     // delete / bulk / irreversible → needs confirm
  preview?: (ctx) => Promise<unknown>;  // validate + describe the change, write nothing
  run: (ctx) => Promise<unknown>;
};
```

Matching: literal segments beat `:params`, so `posts/drafts` wins over `posts/:id`. An unknown path returns 404. A
known path with the wrong method returns 405.

### 2. Request flow (one handler for every route)

1. **Key check.** Compare `sha256(bearer)` with the stored hash using a timing-safe compare. Count failures per IP
   (e.g. 20 per 10 min, then 429). If no key is configured at all, answer **404**. The API is then closed, and its
   existence isn't advertised.
2. **Owner check.** Make sure the admin user the CLI acts as is still an admin. If not, return 403 and tell them to
   make a new key.
3. **Input.** For GET, read the query string. For everything else, read a JSON object body. Pull out `dryRun` and
   `confirm`.
4. **Gate.** If `dryRun` is set, or the route is destructive and `confirm` is missing, call `preview()` and return
   `{ dryRun: true, needsConfirm, ...preview }`. Nothing is written.
5. **Run as the admin.** Wrap the call in `AsyncLocalStorage` ("actor"). The project's `getSession()` checks the
   actor first, so **the panel's existing server actions run unchanged**. Permission checks and validation are
   reused, and the audit log records the change with a "(CLI)" suffix.
6. **Errors** come back as `{ error }` with a real status code: 400 for validation, 403, 404, 409 for busy, 429.
   Actions that only return `{ ok:false, error }` get mapped to a status (the "not found" text maps to 404).

### Raw-body routes (file uploads)

For APKs, installers and imports, mark the route `raw: true`: the body is the file, and `dryRun`/`confirm` move to
the query string. The CLI doesn't send the file at all without `--yes`, so the preview is instant even for 100 MB.
Set the content type from the extension, and stream the body with a known length.

### 3. Manifest: `GET /manifest`

```json
{ "api": 1, "routes": [ { "cmd": "posts publish", "method": "POST", "path": "posts/:id/publish",
  "args": ["id"], "desc": {"en": "...", "tr": "..."}, "options": {...}, "destructive": false } ] }
```

With a manifest, a **new route is a new CLI command with no CLI release.** The CLI caches it per site (with a
short TTL, or keyed by `api` plus a hash) and falls back to the cache when offline.

### 4. Tokens: issued in the admin panel, paired with the CLI

**Default (any project with an admin panel): the panel issues the token.** No server `.env` edit, no SSH, and
revoking takes one click.

Panel → Settings → **CLI access** card (full admins only):

| State | Card shows |
|---|---|
| no token | "Generate token" button |
| active | owner, created at, last used at + last IP, and the buttons "Regenerate" and "Revoke" |
| just generated | the token **once**, with a copy button, the next step (`<app> login`) and a warning that it won't be shown again |

Server rules:
- Token = `<app>_` + 32 random bytes in hex. Store **only its sha256**, plus `ownerId`, `ownerName`, `createdAt`,
  `lastUsedAt`, `lastIp`, `revokedAt`. A settings row is enough: no new table for a single token. Use a table if
  you want one token per admin or per device, with a label.
- Generating replaces the old token (the old one dies immediately). Revoking leaves no valid token.
- Each request runs **as the token's owner**. If the owner is banned or demoted, the token stops working (403,
  "issue a new token").
- Write `lastUsedAt`/`lastIp` at most once a minute. Log generate and revoke in the audit log.
- Generating and revoking are server actions behind the same admin check as the rest of the panel.

**Pairing, way 1: paste (always available).** `<app> login` reads the token hidden (or from `--stdin`) and calls
`GET status` with it. **It saves only if the server accepts it**, then prints "paired as <owner name> on <site>".
That's what `status` shows from then on.

**Pairing, way 2: device code (optional, nicest).** No copy-paste, so the token never passes through the
clipboard or the chat:
1. `<app> login --device` → `POST /api/<app>/pair` (no auth). The server makes `deviceCode` (secret, 32 bytes) and
   `userCode` (8 chars, like `K7QX-2M9P`), with a 10-minute lifetime.
2. The CLI prints `Open <site>/admin/pair and enter K7QX-2M9P` (and opens the browser if it can), then polls
   `POST /api/<app>/pair/poll {deviceCode}` every 3 s.
3. A logged-in full admin opens the page and sees the code, the requesting IP and the CLI's hostname, then
   presses **Approve**.
4. The next poll returns the token **once** and the pairing record is deleted. The CLI stores the token in the
   keyring. "Deny" or expiry ends the poll with exit code 4.
5. Rate-limit both endpoints per IP. Each user code works once. Compare the device code in constant time.

**Without a panel:** keep `<APP>_KEY_SHA256` in the server `.env`. The user generates the key locally with a
one-liner that prints the key to stdout and the hash line to stderr, then runs `<app> login`.

In every case:
- The prefix (`<app>_…`) lets secret scanners recognize leaked tokens.
- The update endpoint accepts the same token, unless the user wants a separate deploy key.
- **The token never passes through the assistant.** The user copies it from the panel into `<app> login`
  themselves, or uses `--device`.

## CLI side

Write it in whatever the user prefers. Rust (clap + reqwest + keyring) gives a single static binary. Node is fine
when the team lives in npm.

### Built-in commands (always there, not from the manifest)

| Command | Does |
|---|---|
| `login [--stdin]` | Reads the key hidden, **calls the server first and saves only if it's accepted**. Stores it in the OS keyring, or in a file with mode 0600 under the config dir. Keeps one entry per site host. |
| `logout` | Removes the key from the keyring and from the file. |
| `status` | Shows the site, where the key is stored (never the key itself), the user it acts as, and the key's last use. |
| `commands [--json]` | The full command tree with args and options. This is what an AI agent reads first. |
| `help <cmd…>` | Help built from the manifest, in the active language. |
| `call <METHOD> <path> [--data json\|@file]` | Raw escape hatch for any route. |
| `ship` | Part B. |

### Global flags

`--json` (also the default when stdout isn't a TTY) · `--human` · `--dry-run` · `--yes` · `--site <url>`
(env `<APP>_SITE`) · `--lang en|tr`.

### Exit codes (scripts and agents depend on them)

`0` ok · `1` server or network error · `2` usage error · `3` confirmation needed · `4` key missing or rejected

### Dynamic commands

Match argv words against the manifest's `cmd`, using the longest prefix. The remaining positional args fill
`args` in order, and the `--name value` pairs go into the body (or the query for GET). Values: `true`/`false` and
numbers are parsed, `@file` reads a file, and `-` reads stdin. Repeated flags become arrays. If no command
matches, suggest the closest one by edit distance.

### Output

- On a TTY, print human-readable output. An object prints as `key: value` lines, and an array of objects as a
  table (at most about 8 columns, cells truncated). Booleans print as yes/no in the active language.
- Otherwise print the raw JSON, pretty-printed. Errors in JSON mode print `{ "error", "status" }` to stdout as
  well, so agents can parse them.
- When the server returns `needsConfirm`, print the preview, then a one-line "run again with --yes" hint on
  stderr, and exit with code 3.

### Key lookup order

`<APP>_KEY` env (CI and scripts) → OS keyring (service `<app>`, account = site host) → `~/.config/<app>/key.<host>`.
If the default site moves to a new domain, migrate the stored key automatically on first use instead of making the
user log in again.

### Bilingual help with clap (Rust)

Doc comments give one language only. Put the help text in a table keyed by arg id, then at startup walk the
command tree (`mut_subcommands` / `mut_args`) to set `help()` and the headings ("Commands/Komutlar",
"Options/Seçenekler", "Usage/Kullanım"). Do this before parsing, so `--help` is localized as well.

### Responses

Success → `{ ok: true, data?, notice? }`. Lists → `{ total, page, items }` with `--page` and `--limit`. Previews
follow the shapes in `beyond.md` §5 (`changes: {field: {from, to}}`, counts, `irreversible`). Keep them
uniform: agents and humans judge changes from them.

### Agent guide

Generate `docs/cli-for-agents.md` together with the CLI (see `beyond.md` §4) and keep it updated whenever you
add routes.

## What to build first

1. `login`, `status`, `commands`, and one GET route. Prove the key flow end to end.
2. List and show routes for the main entities.
3. Write routes, each with a `preview`.
4. Destructive and bulk routes (delete, ban, cleanup, bulk import, starting jobs, publishing) with `destructive: true`.
5. Ops routes: `backup`, `jobs start <type>`, `logs`. These are the ones you'll reach for at 3 a.m.
