# CLAUDE.md — @ghayma/auth (Ghayma-Auth-SDK)

> **Source of truth — Ghayma-Architect.** Before changing platform behavior, read the relevant page in the Ghayma-Architect repo (sibling folder `Ghayma-Architect/`). Every PR here carries the `Ghayma-Architect updated / not needed` checkbox.

## What this is

`@ghayma/auth` is a **deprecated alias**. The whole package is one line:

```ts
// src/index.ts
export * from "@ghayma/sdk/client";
```

The code that used to live here (`GhaymaAuth`, the HTTP client, the token manager, the types) moved to `@ghayma/sdk` and is maintained in `../Admin-SDK/src/client/`. **Fix bugs and add features there, never here.** No further features land in this package; it exists so that apps which installed `@ghayma/auth` keep working.

**The repo is public.** Nothing internal goes into code, comments, tests or PRs.

## Rules that always apply

The workspace root `CLAUDE.md` holds the full version. In short:
- Work in a worktree cut from a fresh `origin/main`, one session per worktree. One PR for the change; the maintainer merges. Never push to `main`, never merge.
- **Publishing is the maintainer's step** (`npm publish`, 2FA; steps in `deploy.md`). Never publish, tag or bump the version unless asked.
- No `Co-Authored-By` or AI attribution in commits, PRs or repo content.

## Commands

- `npm run build` — tsup, ESM + CJS into `dist/`
- `npm run typecheck`
- `npm test` — builds, then `node --test` over `test/*.test.mjs`

CI (`ci`, GitHub-hosted, Node 22): `npm ci`, `npm run typecheck`, `npm test`.

## What to know before touching it

- **It has one runtime dependency**, `@ghayma/sdk` (`^1.1.0`). tsup leaves it external, so the built `dist/` re-exports from the consumer's `node_modules` at run time.
- **Tests run the built alias against the version in `package-lock.json`**, not against the SDK's current source. The lockfile pins an old `@ghayma/sdk`, so the suite cannot see behaviour added since (it still exercises only the legacy server-key env names). Before trusting a green run for a newer behaviour, update the locked version.
- The only work that belongs here: raising the `@ghayma/sdk` range or the lockfile after a client-entry release, keeping the deprecation notice and README accurate, and security updates.
- The deprecated export `EspaceAuth` reaches consumers through the re-export; it is defined in `@ghayma/sdk`.
