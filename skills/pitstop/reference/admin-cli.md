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

### 3. Manifest: `GET /manifest`

```json
{ "api": 1, "routes": [ { "cmd": "posts publish", "method": "POST", "path": "posts/:id/publish",
  "args": ["id"], "desc": {"en": "...", "tr": "..."}, "options": {...}, "destructive": false } ] }
```

With a manifest, a **new route is a new CLI command with no CLI release.** The CLI caches it per site (with a
short TTL, or keyed by `api` plus a hash) and falls back to the cache when offline.

### 4. Key management

- **Option 1 (simplest, no DB):** keep `<APP>_KEY_SHA256` in the server `.env`. The user generates the key
  locally, with a one-liner that prints the key to stdout and the hash line to stderr.
- **Option 2 (panel-managed):** add a "Generate CLI key" card in the panel settings. It shows the key once, and
  the DB stores the hash, the owner, the creation time, the last use and the last IP. Generating a new key revokes
  the old one immediately. Add a revoke button. Throttle the last-use writes to one per minute.
- Prefix keys (`myapp_…`) so secret scanners recognize them.
- Pick a different key for the update endpoint only if the user wants separation. One key is fine for solo
  operators.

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

## What to build first

1. `login`, `status`, `commands`, and one GET route. Prove the key flow end to end.
2. List and show routes for the main entities.
3. Write routes, each with a `preview`.
4. Destructive and bulk routes (delete, ban, cleanup, bulk import, starting jobs, publishing) with `destructive: true`.
5. Ops routes: `backup`, `jobs start <type>`, `logs`. These are the ones you'll reach for at 3 a.m.
