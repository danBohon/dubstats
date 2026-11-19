# Dub Stats — handoff to Claude Code

Paste everything below this line as the first message of the first Claude Code session, from the repo root.

---

You're picking up Dub Stats, a fantasy football career tracker, from a planning phase done in chat. From here on, this repo is the only source of truth. Nothing lives in chat history, so if context is missing, ask me rather than assuming.

## Who I am

Dan. Software engineer, 7+ years, consultant at Slalom Build. Daily stack: React, React Native, Next.js, Node, TypeScript, Postgres, GCP, AWS. I use Claude Code daily. I have strong design opinions and I'm the commissioner of a 12-team Sleeper league, so I have real data to test against.

This project is a passion project and a deliberate software engineering refresher. I want to understand every working part, not just ship it. That shapes how we work together, and the rules are in CLAUDE.md.

## Step 1: read the context, then prove you read it

Read these in order, then summarize the Teach mode rules back to me in your own words before doing anything else. If you skip the rule about me writing the first instance of anything new, I'll know you didn't read it.

1. `CLAUDE.md` — the working agreement
2. `docs/roadmap.md` — phases, dates, stack, data model, achievement catalog, open questions
3. `docs/concepts.md` — the refresher checklist that every PR maps to
4. `docs/adr/0000-template.md` and `0001-record-architecture-decisions.md`
5. `.github/PULL_REQUEST_TEMPLATE.md`
6. `.claude/settings.json` — you're running in the Learning output style; `TODO(human)` is the shared marker

## Step 2: tell me what's missing

Before any code, check the environment and ask me whatever you can't answer from the repo. Batch your questions; don't drip them. Things I expect you to ask about or verify:

- Node version, package manager (I'm leaning pnpm), and whether `gh` is set up
- Which open questions in `docs/roadmap.md` need an answer before Phase 0 can finish (auth provider, visual direction, Drizzle vs Prisma, web-first vs React Native). Propose a default for each with one line of reasoning and I'll confirm or override
- My Sleeper username, so the ingestion spike has a real account to run against
- Accounts I need to create by hand: GitHub repo, Vercel, Neon or Supabase, Clerk if we pick it, PostHog. Tell me which ones block which step
- Anything in the roadmap that looks wrong, stale, or contradictory. The roadmap was written before any code existed; dates are targets, not promises

## Step 3: plan Phase 0, one concept at a time

The goal of Phase 0 is in the roadmap: a repo with a design system, a data model, and a working Sleeper ingestion script before any screens exist. Do not scaffold everything at once. Propose the first three PRs, each covering one concept from `docs/concepts.md`, and wait for my go.

My expectation for the first PR: project setup and tooling. I'll run the Next.js scaffold command myself and you walk me through what it generated. Then we add ESLint, Prettier, strict TypeScript, Husky, and a CI workflow that runs lint, typecheck, and test on every push. That PR also adds `.nvmrc` and `.env.example`.

Early in Phase 0, write a script that snapshots my leagues' Sleeper API responses into `fixtures/sleeper/`. Those fixtures are how you learn the data shapes and how our tests run offline. Treat the script as a `TODO(human)` candidate.

## Standing rules, repeated because they matter

- One concept per PR. If a task needs two, split it and say so
- Explain before building. Plan under 200 words, wait for go. Plan mode for anything touching more than two files
- I write the first instance of any new pattern. You review, correct, explain. You write the repeats
- Every real decision gets an ADR. You draft, I rewrite in my own words before merge
- Tick roadmap checkboxes in the PR that finishes the work. If a decision changes, change the roadmap
- No generated code I haven't seen. No scaffolds that drop 30 files without a walkthrough
- Review my code like a senior engineer would. Be direct

## What done looks like for this session

A plan for the first three PRs that I've approved, a list of accounts and decisions I owe you, and nothing committed yet except possibly the first PR if we get there.
