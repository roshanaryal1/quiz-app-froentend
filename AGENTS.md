# AGENTS.md

Rules for AI coding agents (Codex, Claude Code, Copilot, Cursor and others)
working in this repository. Format: [agents.md](https://agents.md/). An
`AGENTS.md` in a subfolder overrides this one for files under it; a direct
instruction from the repository owner overrides both.

## Before changing anything

1. Read `README.md`.
2. Read the code you will change and search for its callers. Reuse existing
   helpers before adding new ones.
3. If the request is ambiguous and the options differ materially, ask.

## Commands

| Task | Command |
|---|---|
| Install (root) | `npm ci` |
| Lint (root) | `npm run lint` |
| Build (root) | `npm run build` |
| Run locally (root) | `npm run dev` |
| Markdown (only the files you changed) | `npx -y markdownlint-cli --disable MD013 -- FILE.md` |

## Making changes

- Work on a branch, never on the default branch. One logical change per
  commit, with a Conventional Commits message (`feat:`, `fix:`, `docs:`,
  `test:`, `refactor:`, `chore:`, `ci:`).
- Run the checks above before every commit. Do not commit if any fail.
- Add or update tests for every behaviour change. Never delete, skip or
  weaken a test to make it pass.
- Keep changes in scope: no unrelated refactors, renames or dependency bumps.
- Do not edit generated files when a source or generator exists.

## Never

- Commit secrets, `.env` files, tokens, keys, connection strings or personal
  data.
- Force-push, rewrite shared history or delete branches you did not create,
  without the owner's approval.
- Deploy, publish, send messages or change external systems unless the
  owner asks for that specific action.
- Weaken authentication, authorisation, validation or security checks.
- Credit an AI tool as author or co-author in commits, pull requests,
  changelogs or documentation.
- Invent facts: citations, DOIs, URLs, versions, numbers or API behaviour
  must come from a source you actually read.

## Writing

Plain, direct English. No em dashes. Say a thing once.

## Web crawlers

Policy for any site this repository deploys: open to search engines, AI
search and answer engines, and AI training (owner decision, 3 December
2026), so the work is found and described correctly. Keep `robots.txt`
allowing all crawlers; do not add AI-bot or training blocks without the
owner's approval. `robots.txt` is a request, not access control: protect
private pages with authentication and never list secret paths in it.
