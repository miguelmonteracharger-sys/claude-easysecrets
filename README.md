# easysecrets

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-5A32FB)](https://docs.claude.com/en/docs/claude-code)

A [Claude Code](https://docs.claude.com/en/docs/claude-code) skill that lets you paste an API key, token, or password straight into chat and have Claude wire it into your project's `.env` safely — instead of you copy-pasting it into a text editor by hand.

## The problem

If you "vibecode" — building projects mostly by talking to an AI agent — you hit this constantly: you get a new API key from some dashboard, and now you have to go open `.env`, paste it in the right format, remember to check `.gitignore`, and hope you don't fat-finger it. It's a small chore, but it's also the exact kind of moment where secrets get hardcoded into source by accident, or committed straight into git because nobody set up `.gitignore` yet.

**easysecrets** turns that into: paste the key in chat, say where it goes, done.

## What it actually protects against

Pasting a secret into a chat message is already visible to the model — that part is unavoidable and out of scope. What this skill does is stop everything *downstream* of that from going wrong:

- ✅ Writes the value straight into `.env` using file tools — never via a shell command, so the secret never touches shell history or a process list.
- ✅ Makes sure `.gitignore` covers `.env` *before* anything is written, even in a project that isn't a git repo yet.
- ✅ Detects if `.env` is **already tracked by git** (i.e. a secret may already be committed) and warns you, with a safe `git rm --cached` offered — never a silent, automatic history rewrite.
- ✅ Flags variable names with a client-exposed prefix (`NEXT_PUBLIC_`, `VITE_`, `REACT_APP_`, `GATSBY_`, `PUBLIC_`, `EXPO_PUBLIC_`) before saving a real secret under one — those get compiled straight into the JavaScript bundle every visitor's browser downloads.
- ✅ Keeps `.env.example` in sync with key *names* only, never values, so the repo stays safe to share.
- ✅ Confirms back with a masked value (`sk-p...9f2a`), never the secret in full, and never writes it to a commit message, log, or Claude's persistent memory.
- ✅ Refuses to stage `.env` if you ask it to "just commit everything."

### What it does *not* do

- It doesn't erase the secret from your local Claude Code session transcript — that's created the moment you type the message, independent of this skill.
- It doesn't scan your git history for secrets that were already committed before you started using this — pair it with [gitleaks](https://github.com/gitleaks/gitleaks) or GitHub's built-in secret scanning for that.
- It's for local development ergonomics, not a replacement for a real secrets manager (Vault, AWS Secrets Manager, Doppler, etc.) in production.

## Install

**Globally (recommended — works in every project you open with Claude Code):**

```bash
git clone https://github.com/miguelmonteracharger-sys/claude-easysecrets.git
mkdir -p ~/.claude/skills/easysecrets
cp claude-easysecrets/SKILL.md ~/.claude/skills/easysecrets/
cp -r claude-easysecrets/references ~/.claude/skills/easysecrets/
```

*(On Windows, `~/.claude` is `%USERPROFILE%\.claude` — the same commands work from Git Bash, or use `Copy-Item` in PowerShell.)*

**Per-project only:**

```bash
mkdir -p .claude/skills/easysecrets
cp claude-easysecrets/SKILL.md .claude/skills/easysecrets/
cp -r claude-easysecrets/references .claude/skills/easysecrets/
```

Restart Claude Code (or start a new session) so it picks up the new skill.

## Use

Just talk to Claude normally:

> "aqui está minha OPENAI_API_KEY: sk-proj-xxxxxxxxxxxx, adiciona no projeto"

> "here's the Stripe key: sk_live_xxxx — wire it up"

> "add this to my env: DATABASE_URL=postgres://user:pass@host:5432/db"

Claude will figure out the file, the safety checks, and confirm back with the value masked. If anything looks risky (already-tracked `.env`, a secret under a public-bundle prefix, an ambiguous variable name), it'll stop and ask before writing.

## How it's structured

```
claude-easysecrets/
├── SKILL.md                  # the skill itself — read this to see the full procedure
├── references/
│   └── frameworks.md         # per-stack notes: client-exposed prefixes, how .env loads (Node, Next.js, Vite, Django, Rails, Docker, Go)
└── examples/
    └── example-session.md    # a worked example transcript
```

Only `SKILL.md` and `references/` need to be copied into `~/.claude/skills/easysecrets` — the rest of this repo is documentation for humans browsing GitHub.

## Contributing

Issues and PRs welcome — especially more prefix/service patterns for the key-name inference table, or notes for stacks not yet covered in `references/frameworks.md`.

## License

[MIT](LICENSE)
