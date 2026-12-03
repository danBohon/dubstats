# ADR-0002: Use ESLint, Prettier, Husky, and pnpm instead of Vite+

- **Status:** proposed
- **Date:** 2026-12-02
- **Concept:** [Project setup and tooling](../concepts.md#L9)

## Context

PR 1 sets the lint, format, pre-commit, and package-manager baseline every later PR builds on. Vite+ 1.0 shipped in late September 2026 and bundles most of that (Oxlint, Oxfmt, Vitest, git hooks) behind one `vp` CLI, so it was a real alternative. Constraints that mattered: this build is a refresher, so the tooling should be what client codebases at work actually run; the app is on Next.js, which builds with Turbopack, not Vite.

## Options considered

1. **ESLint + Prettier + Husky + lint-staged (what create-next-app sets up)** — Industry standard, first-class Next.js rules via `eslint-config-next`, every piece is visible and configured by hand. Cons: four tools and four config surfaces; ESLint is slower than Rust-based linters.
2. **Vite+** — One fast CLI, one config file, hooks built in. Cons: 1.0 was weeks old; in a Next.js app `vp dev`/`vp build` don't apply, so it only replaces the surrounding tooling; no verified parity with `eslint-config-next` rules; hides exactly the wiring this PR is meant to teach; now owned by Cloudflare, a Vercel competitor.
3. **Biome** — One fast tool for lint and format, offered by create-next-app. Cons: same "one tool hides the wiring" trade-off as Vite+, smaller rule ecosystem.

Package manager, decided alongside:

1. **pnpm** — Strict `node_modules` (no phantom dependencies), fast installs from a global store, supported by Vercel and GitHub Actions. Pinned with the `packageManager` field.
2. **npm** — Ships with Node, zero setup. Cons: flat `node_modules` lets code import packages it never declared.
3. **Bun** — Fastest installs. Cons: also a runtime, which blurs "how we install" with "what runs the code"; Vercel functions run on Node.

Corepack was rejected as the way to install pnpm because Node 25+ no longer bundles it.

## Decision

_Dan to rewrite in his own words._ Draft: ESLint, Prettier, Husky, and lint-staged, with pnpm. The tooling should be the same thing I'll meet at work, and I want to have wired each piece myself before letting a tool like Vite+ hide it. pnpm because its strictness turns a phantom dependency into an immediate error instead of a broken build months later.

## Consequences

- Easier: every config file is standard and documented; Next.js lint rules work out of the box; the pre-commit hook only touches staged files so it stays fast.
- Harder: four tool configs to maintain instead of one; ESLint is slower than Oxlint as the codebase grows.
- Revisit: evaluate migrating to Vite+ around mid-2027, once it has matured and CI plus real tests exist. That migration is a good fit for the "Refactoring with tests as a safety net" concept. Tracked in the roadmap parking lot.

## What I learned

_Dan to write._
