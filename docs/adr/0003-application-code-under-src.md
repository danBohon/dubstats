# ADR-0003: Put application code under `src/`

- **Status:** proposed
- **Date:** 2026-12-02
- **Concept:** [Project setup and tooling](../concepts.md#L9)

## Context

create-next-app asks whether to put code in a `src/` directory and defaults to no. The Next.js docs call `src/` optional and say the framework is unopinionated about layout. This repo has more non-app folders at the root than most (`docs/`, `fixtures/`, `scripts/`, `.claude/`, `.github/`, Drizzle migrations later), plus about ten config files.

## Options considered

1. **`src/` directory** — Root holds config and docs; `src/` holds code that ships. Lint and typecheck globs stay simple. Cons: one extra folder level; a couple of Next.js files have location rules that change (`proxy.ts` must live in `src/`).
2. **No `src/` (scaffold default)** — Flatter paths, matches most Next.js examples. Cons: `app/`, `lib/`, `components/`, `jobs/` sit beside `docs/`, `fixtures/`, and every config file, so it's harder to see what is app code.

## Decision

_Dan to rewrite in his own words._ Draft: `src/`. With this many non-code folders at the root, the split between "config and docs" and "code that ships" is worth one extra folder level. CLAUDE.md's code organization already assumed it.

## Consequences

- Easier: root stays readable; `fixtures/` is obviously test data, not app code; tooling globs can target `src/**`.
- Harder: Next.js special files that live outside `app/` must go in `src/`, not the root. `proxy.ts` (needed for Clerk in Phase 1) placed at the root fails silently. `public/`, `.env*`, and config files stay at the root.
- Never have both `app/` and `src/app/`: the `src/` copy is silently ignored.

## What I learned

_Dan to write._
