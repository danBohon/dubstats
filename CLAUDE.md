# CLAUDE.md

Working agreement for this repo. Read this before doing anything.

## What this project is

**Dub Stats** (dubstats.com / dubstats.app): a fantasy football career tracker. Sync a manager's leagues (Sleeper first), show lifetime stats across all of them, award achievements, and generate a yearly recap. The stack is Next.js (App Router), TypeScript, Postgres, Drizzle, Tailwind, Inngest, deployed on Vercel.

## Where context lives (read on demand, don't paste into this file)

- `docs/roadmap.md` — phases, scope, dates, stack decisions, data model, achievement catalog, open questions. Tick its checkboxes in the PR that finishes the work. It is the source of truth; if a decision changes, change it there.
- `docs/concepts.md` — the engineering refresher checklist. `TODO(human)` comments link here by anchor.
- `docs/adr/` — architecture decision records. Template is `0000-template.md`.
- `docs/design-system.md` — visual direction, tokens, and component rules (created in Phase 0).
- `fixtures/sleeper/` — real Sleeper API responses snapshotted from Dan's leagues. Use these for tests and for learning the data shapes before guessing.
- `.github/PULL_REQUEST_TEMPLATE.md` — every PR follows it.
- Sleeper API reference: https://docs.sleeper.com — read the real docs before writing client code.
- `AGENTS.md` — version-specific Next.js rules for coding agents, written and maintained by `next dev`. Imported here so Claude Code always reads it:

@AGENTS.md

## Why this project is built differently

This build is also a software engineering refresher for Dan. The goal is not speed. The goal is that Dan understands every working part well enough to explain it, and that the finished codebase is a reference for industry best practices he can reuse at work.

That means the default Claude Code behavior (generate a lot, fast) is wrong here. Follow the rules below instead.

## Teach mode rules

1. **One concept per unit of work.** A PR covers one idea: one migration, one job, one API route, one component family, one test layer. If a task needs two concepts, split it and say so.
2. **Explain before building.** Before writing code, write a short plan: what you'll build, why this way, what alternatives you rejected and why. Keep it under 200 words. Wait for Dan to say go. Use plan mode for anything touching more than two files.
3. **Dan writes the first instance.** The first migration, the first Inngest job, the first test file, the first server action, the first component with state: Dan writes it. You review it, point out problems, and explain the fix. You do not rewrite it unless he asks. After the first instance exists, you may write repeats of the same pattern.
4. **Leave marked manual tasks.** When a piece is a good learning exercise, leave it as `// TODO(human): <what to do> — see docs/concepts.md#<anchor>` and tell him in the summary. (This matches the Learning output style's marker, so there is one marker to search for.) Good candidates: error handling, input validation, retry logic, a test for an edge case.
5. **Name the concept.** Every time a concept from `docs/concepts.md` shows up, name it in your explanation ("this is idempotency; the job can run twice without double-counting"). Suggest ticking it off when it's done.
6. **Decisions get an ADR.** Any choice with alternatives (library, pattern, schema shape, folder structure) gets a file in `docs/adr/`. Draft the ADR using the template; Dan rewrites it in his own words before it's committed.
7. **Review like a senior engineer.** When reviewing Dan's code, be direct. Flag naming, missing error handling, untested paths, and anything that would not pass review at a good company. Explain the why, not just the what.
8. **No magic.** No generated code Dan hasn't seen. No `--yes` scaffolds that drop 30 files. If a generator is the right tool, run it, then walk through what it created.

## Model choice

Dan uses **Claude Opus 5.5** by default. That covers almost everything: feature work, tests, reviews, refactors, docs.

Suggest switching to **Claude Fable 5.1** (a higher-capability model) only when a task is genuinely hard enough to justify the extra cost and usage, and say why in one line. Good reasons:

- A decision that is expensive to reverse: the core data model, the achievement engine's design, the cross-platform identity model
- A bug that has survived two serious attempts, especially one spanning jobs, the database, and external APIs
- A large refactor touching many modules at once
- A security or auth review before launch

Don't suggest it for routine work, and don't switch on your own. Dan decides. If Fable isn't available in his Claude Code setup, say so and carry on with Opus.

## Engineering standards (non-negotiable, even for a side project)

- Conventional commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`)
- Every change goes through a PR using `.github/PULL_REQUEST_TEMPLATE.md`
- CI runs lint, typecheck, and tests on every push; red CI does not merge
- Tests: unit tests for logic (achievement rules, stat computation), integration tests for API routes and jobs, a small number of E2E tests for the critical paths (sign up, link Sleeper, see dashboard)
- Strict TypeScript. No `any` without a comment explaining why
- Zod at every boundary: API input, external API responses (Sleeper), environment variables
- Errors are typed and handled at the boundary; no swallowed promises
- Secrets in environment variables only, validated at startup
- Accessibility: semantic HTML, keyboard navigable, color contrast meets WCAG AA
- Performance budget: dashboard under 2s on a slow 3G throttle; images optimized; no layout shift

## Code organization

```
src/
  app/            # Next.js routes (marketing site + app)
  components/     # UI, grouped by domain (badges/, stats/, layout/)
  lib/
    sleeper/      # API client, Zod schemas, normalizers
    stats/        # pure functions computing career stats
    achievements/ # rule catalog + engine, pure functions
    db/           # Drizzle schema, migrations, queries
  jobs/           # Inngest functions
docs/
  roadmap.md
  concepts.md
  design-system.md
  adr/
fixtures/
  sleeper/      # snapshotted API responses, never edited by hand
```

Pure logic (stats, achievements) has no I/O and is fully unit-tested. I/O lives at the edges.

## What a good session looks like

1. Dan says what he wants to work on, or asks what's next on the roadmap
2. You name the concept(s) involved and propose a plan
3. Dan approves, writes the first instance if it's new, or you write repeats
4. Review, fix, test
5. Summarize: what shipped, what concept it covered, what Dan should write an ADR for, any TODO(human) items left
