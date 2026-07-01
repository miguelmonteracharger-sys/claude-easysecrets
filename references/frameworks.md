# Per-stack notes for env vars

Read this when you need specifics for the project's stack. Not exhaustive —
use judgment for stacks not listed here (the same principles apply: server
secrets stay unprefixed and server-only, client bundlers need an explicit
opt-in prefix to expose a variable).

## Client-exposed prefixes (danger list)

These frameworks inline any variable with the matching prefix directly into
the JavaScript bundle shipped to the browser at build time. A real secret
(anything billable, anything that grants write access, anything that isn't
meant to be public) should almost never use one of these:

| Framework | Prefix | Notes |
|---|---|---|
| Next.js | `NEXT_PUBLIC_` | Everything else stays server-only by default |
| Vite | `VITE_` | Applies to any Vite-based app (React, Vue, Svelte via Vite) |
| Create React App | `REACT_APP_` | Legacy but still common |
| Gatsby | `GATSBY_` | |
| Expo | `EXPO_PUBLIC_` | Mobile, but same bundling exposure |
| SvelteKit | `PUBLIC_` | Only vars under `PUBLIC_` reach client code |

If a secret needs a prefixed name for some legitimate reason (e.g. a
publishable/publicly-scoped key that's *designed* to be public, like a
Stripe publishable key `pk_...` or a Supabase anon key), that's fine — the
point is not to block prefixes outright, but to make sure the user is
choosing it on purpose rather than by accident.

## Loading `.env` per stack

**Node.js (plain)** — needs `dotenv`:
```js
import 'dotenv/config'
// or: require('dotenv').config()
process.env.MY_KEY
```
Node 20.6+ can load natively without the package: `node --env-file=.env app.js`.

**Next.js** — loads `.env`, `.env.local`, etc. automatically, no package
needed. Server code: `process.env.MY_KEY`. Client code: only
`process.env.NEXT_PUBLIC_*` is available.

**Vite** — auto-loads `.env*` files. Access via `import.meta.env.MY_KEY`
(client) — only `VITE_`-prefixed vars are exposed; everything else is
available only in `vite.config.js` / server code via `process.env` or
`loadEnv()`.

**Python** — needs `python-dotenv`:
```python
from dotenv import load_dotenv
load_dotenv()
import os
os.getenv("MY_KEY")
```
Django commonly loads this in `settings.py`; FastAPI/Flask projects usually
do it at the entrypoint. If using `pydantic-settings`, values can be read
straight from the environment via a `BaseSettings` subclass without an
explicit `load_dotenv()` call in some setups — check `settings.py` /
`config.py` before assuming it's missing.

**Ruby on Rails** — needs the `dotenv-rails` gem, loaded automatically once
in the Gemfile (`group :development, :test`). Access via `ENV["MY_KEY"]`.

**Go** — needs a package like `github.com/joho/godotenv`:
```go
godotenv.Load()
os.Getenv("MY_KEY")
```

**Docker / docker-compose** — reference the file directly instead of a
loader library:
```yaml
services:
  app:
    env_file: .env
```
Note this passes the *entire* `.env` into the container; for anything with
multiple services, prefer being explicit about which keys each service
actually needs via `environment:` mapping if scoping matters.

**Shell scripts** — `set -a; source .env; set +a` (bash) exports every
var; there's no framework-level loader to check here.
