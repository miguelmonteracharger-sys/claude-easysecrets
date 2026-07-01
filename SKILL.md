---
name: easysecrets
description: Safely wire an API key, token, password, database URL, or any other secret into a project's .env file when the user pastes it in chat. Use this skill any time a user shares a credential-looking value ("here's my OPENAI_API_KEY: sk-...", "essa é minha secret do Supabase", a bare token, a connection string) and wants it working in their project — even if they never say the word ".env" or "environment variable". This is the default path for vibecoders who'd otherwise paste a secret and then go hand-edit the file themselves, or worse, hardcode it in source. Also trigger when the user asks to "add this to my env", "coloca essa secret no .env", "configura essa API key", "set this environment variable", or when you notice you're about to write a credential literally into a source file instead of reading it from the environment. Covers .gitignore safety, detecting secrets already tracked by git, catching client-exposed variable prefixes (NEXT_PUBLIC_, VITE_, REACT_APP_) that would leak a secret into the browser bundle, .env.example mirroring, and masked confirmations so the secret is never echoed back in full, committed, or written to persistent memory.
---

# easysecrets

## Why this skill exists

A user pasting a secret into chat is already the risky part — it's now in this
message. That part already happened and can't be undone. What *can* be
controlled is everything downstream: whether the secret also ends up in a git
commit, in shell history, hardcoded in a source file that gets pushed to
GitHub, in a build that ships it to every browser, or repeated back in full in
your own response. That downstream leakage is what this skill prevents.

Treat every value that looks like a credential (API key, token, password,
connection string, private key, webhook secret) with the same care, even if
the user calls it something casual like "minha chave" or "esse token aqui".

## Core rule: never let the secret touch a shell command

Read the current env file with the **Read** tool, build the new file content
yourself (as a string), and write it back with the **Write** or **Edit**
tool. Do the same for `.env.example` and `.gitignore`.

Do **not** put the secret value inside a Bash or PowerShell command (no
`echo "KEY=value" >> .env`, no `Set-Content`, no `sed`, no passing it as a
script argument). Shell commands can be captured by history files and are
briefly visible to other processes on the machine; file-tool writes are not.
The only commands you should run for this skill are secret-free structural
checks (`git ls-files`, `grep -c`, checking whether a `.gitignore` line
exists) — never one that contains the literal value.

## Procedure

### 1. Extract the secret(s) and figure out the variable name

Parse what the user pasted. It may be:
- `KEY=value` or `KEY: value` — name is explicit, use it.
- A bare value with context ("aqui está minha chave da OpenAI") — infer a
  reasonable name (`OPENAI_API_KEY`) from context and known prefixes (see
  table below), but **confirm the name with the user before writing** unless
  it's unambiguous. Guessing wrong silently is worse than asking.
- Multiple pairs pasted at once — handle all of them in one pass.

Common prefix hints (not exhaustive — use judgment, ask when unsure):

| Prefix / shape | Likely service |
|---|---|
| `sk-proj-`, `sk-` | OpenAI |
| `sk-ant-` | Anthropic |
| `ghp_`, `github_pat_` | GitHub personal access token |
| `AKIA...` | AWS access key ID |
| `AIza...` | Google API key |
| `xox[baprs]-` | Slack token |
| `postgres://`, `postgresql://` | Database URL |
| `re_` | Resend |
| `whsec_` | Stripe webhook secret |

Never invent a value — only ever use exactly what the user provided.

### 2. Find the right `.env` file

Look for a project root (`package.json`, `pyproject.toml`, `go.mod`,
`Cargo.toml`, `.git`, or similar) near the current directory. If there are
multiple candidate projects (monorepo with several apps), ask which one
before writing anywhere.

If no `.env` exists yet, you're creating one — that's normal for a fresh
project, not an error.

### 3. Client-exposed prefix check — do this before writing anything

If the variable name starts with a bundler prefix that ships to the browser
(`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `GATSBY_`, `PUBLIC_`, `EXPO_PUBLIC_`)
**and** the value looks like a real secret (API key, token, password,
anything billable or that grants access) — stop and flag it. A variable with
one of these prefixes gets compiled directly into client-side JavaScript
that anyone visiting the site can read in their browser's dev tools. This is
one of the most common real-world leaks and is very easy to do by accident
when a vibecoder copies a naming pattern from a public env var without
realizing the prefix has this effect.

Ask the user to confirm they really want it client-exposed, or offer the
non-prefixed name instead (the value then stays server-only). See
`references/frameworks.md` for which prefix belongs to which framework.

### 4. `.gitignore` safety, before touching `.env`

Check whether a `.gitignore` exists at the project root and whether it
already covers env files. A quick secret-free check:

```
grep -E '^\.env($|\*|\.local)' .gitignore
```

If there's no match (or no `.gitignore` at all), add these lines before
writing the secret:

```
.env
.env.*
!.env.example
```

Do this even in a folder that isn't a git repo yet — it's still the right
default for whenever git is added later.

### 5. Check whether `.env` is already tracked by git

This is the scenario where a secret has *already* been committed in the
past, possibly already pushed to a remote.

```
git ls-files --error-unmatch .env
```

If this succeeds (exit 0), `.env` is tracked. Warn the user clearly:
- The file is already inside git history, gitignoring it now only stops
  *future* commits from including it — anyone with clone access can still
  find old versions in the log.
- Offer to untrack it going forward: `git rm --cached .env` (safe — this
  does not delete the working file, only removes it from tracking).
- If the repo has ever been pushed anywhere, recommend the user rotate the
  secret at the provider and mention that fully scrubbing it from history
  needs a dedicated tool (`git filter-repo` or BFG Repo-Cleaner) — don't run
  a history rewrite yourself, that's destructive and the user needs to be
  the one deciding to do it (it invalidates existing clones/PRs).

### 6. Upsert the value into `.env`

Read the current file (if it exists). Build the new content:
- If the key already exists, replace only that line's value, keep every
  other line (including comments and ordering) exactly as-is.
- If the value differs from what's currently there, mention old vs new in
  masked form before overwriting so the user can catch a mistaken paste.
- If the key doesn't exist, append `KEY=value` at the end (add a blank line
  before it if the file doesn't already end in one, for readability).
- Quote the value only if it contains spaces or special shell characters
  that would otherwise break dotenv parsing.

Write the result with the **Write** tool (whole-file replace) or **Edit**
(targeted line swap) — whichever fits the change.

### 7. Mirror the key name into `.env.example`

`.env.example` should list every key with an empty or placeholder value
(never the real one), so the file is safe to commit and tells the next
person (or future you) what needs to be configured:

```
OPENAI_API_KEY=
```

Create `.env.example` if it doesn't exist. Add the key if missing. Never
copy the real value into this file.

### 8. Check the codebase isn't about to hardcode the same secret

If you were in the middle of writing code that would reference this
credential, or if a quick `grep` for a suspicious literal turns up the value
hardcoded somewhere already, redirect it through the environment instead —
see `references/frameworks.md` for the idiomatic way to read env vars per
stack (Node/`process.env`, Python/`os.getenv`, etc.) and whether the project
already loads `.env` at all (e.g. missing `import 'dotenv/config'` or
`from dotenv import load_dotenv`). If the loader is missing, add it and say
so.

### 9. Confirm — masked, always

Never repeat the secret in full after step 1. Confirm with a masked form:
show the variable name, first 2–4 and last 2–4 characters, everything else
as `...`. For short values (under ~10 chars) mask everything but the name.

```
✅ OPENAI_API_KEY salva em .env (sk-p...9f2a)
✅ .env.example atualizado
✅ .gitignore já cobre .env
```

If anything in steps 3–5 raised a warning, lead with that instead of a plain
checkmark so it doesn't get missed.

### 10. Never persist the secret anywhere else

Don't write the value into commit messages, into any memory/notes file, into
a log, or send it to any external tool or service. The only two places the
value should exist after this skill runs are: the `.env` file on disk, and
the user's own chat message where they originally pasted it (which already
happened and is outside this skill's control — mention this once, briefly,
if the user seems to be asking how safe this whole flow is: their local
Claude Code session transcript retains whatever they typed, same as any
other message).

## When asked to commit or push afterwards

Before running `git add`, check `git status --porcelain` and confirm `.env`
(and any `.env.*` besides `.env.example`) is not in the list, or is marked
ignored. Never stage it even if the user says "commit everything" — ask
first if that's really what they mean once you notice a real env file
present.

## Reference

- `references/frameworks.md` — per-stack notes on how `.env` gets loaded,
  which prefixes leak to the client bundle, and idiomatic env-var access
  patterns (Node, Next.js, Vite, Django, Rails, Docker, Go).
