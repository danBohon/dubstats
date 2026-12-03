# Engineering concepts checklist

The refresher curriculum. Each concept is covered when there's a real, reviewed, tested example of it in this repo and Dan can explain it without looking. Tick the box and link the PR.

Phases refer to `roadmap.md`.

## Phase 0 — Foundation

- [ ] **Project setup and tooling** — ESLint, Prettier, strict tsconfig, Husky pre-commit. _Why: a consistent baseline removes a whole class of review comments._
- [ ] **Environment config** — typed, validated env vars (Zod) with a `.env.example`. _Why: fail at startup, not at 2am._
- [ ] **Design tokens** — CSS variables and Tailwind config generated from one source of truth. _Why: one place to change the look._
- [ ] **Relational schema design** — normalization, foreign keys, indexes, raw vs derived tables. _Why: the data model is the hardest thing to change later._
- [ ] **Migrations** — forward-only, reviewed, run in CI against a fresh DB. _Why: schema changes should be as safe as code changes._ <a id="migrations"></a>
- [ ] **External API clients** — a typed client with Zod-validated responses, retries, and rate limiting. _Why: you don't control Sleeper's API; validate what comes in._ <a id="api-client"></a>
- [ ] **Retries and backoff** — exponential backoff with jitter on transient failures. _Why: networks fail; naive retries make it worse._ <a id="retries"></a>
- [ ] **CI pipeline** — GitHub Actions running lint, typecheck, test, and build on every push.

## Phase 1 — MVP

- [ ] **Authentication and sessions** — how sessions, cookies, and CSRF work even when a provider handles it. _Why: you should know what Clerk is doing for you._
- [ ] **Authorization** — a user can only read their own data; enforced in queries, not just UI.
- [ ] **Background jobs** — long-running imports outside the request cycle, with progress reporting. <a id="jobs"></a>
- [ ] **Idempotency** — a job that runs twice produces the same result (upsert, not insert). _Why: queues retry._ <a id="idempotency"></a>
- [ ] **Data normalization** — mapping Sleeper's shapes onto your domain model; handling missing and malformed data.
- [ ] **Materialized aggregates** — precomputing `CareerStat` vs computing on read; when each is right. <a id="aggregates"></a>
- [ ] **Pure functions and the testing pyramid** — stats and achievement logic as pure functions with exhaustive unit tests; thin integration tests at the edges. <a id="testing"></a>
- [ ] **Rules engine pattern** — achievements as data (config) evaluated by one engine, with rule versioning and replay.
- [ ] **Server components vs client components** — what renders where in the App Router and why.
- [ ] **Loading, error, and empty states** — every screen handles all three deliberately.
- [ ] **Input validation at the boundary** — every route and action validates with Zod before touching the DB. <a id="validation"></a>
- [ ] **Error handling and logging** — typed errors, structured logs, no swallowed promises. <a id="errors"></a>
- [ ] **Server-side image generation** — Satori / `@vercel/og` for shareable cards; caching the output.
- [ ] **Scheduled jobs (cron)** — weekly re-sync with locking so overlapping runs don't collide.
- [ ] **Product analytics** — event naming conventions, funnels, what not to track.

## Phase 1.5 — Rooting guide

- [ ] **Derived weekly views** — computing exposure from matchup + roster data; where that logic lives.
- [ ] **Caching strategy** — what to cache, for how long, and how to invalidate (per-week data is a good case). <a id="caching"></a>

## Phase 2 — Social

- [ ] **Many-to-many relationships** — friendships with status; symmetric vs directed edges.
- [ ] **Privacy and visibility rules** — public/private profiles enforced at the query layer.
- [ ] **Aggregation across users** — rarity percentages; nightly rollups vs real-time; the eligible-denominator problem.
- [ ] **Pagination and cursors** — for leaderboards and lists.
- [ ] **Optimistic UI** — friend requests and featured-badge selection feel instant and reconcile with the server.
- [ ] **Accessibility** — hover vs long-press, focus management for cards and modals, screen reader labels. <a id="a11y"></a>

## Phase 3 — Recap

- [ ] **Report generation pipeline** — compute once, store the result, render many times.
- [ ] **Performance budgets** — measuring LCP/CLS, image optimization, avoiding layout shift on card-heavy screens. <a id="performance"></a>
- [ ] **Transactional email / push** — templates, unsubscribe, delivery tracking.
- [ ] **Observability** — error tracking (Sentry) and a dashboard of job success rates, before the launch spike. <a id="observability"></a>

## Phase 4 — Platforms and feed

- [ ] **OAuth 2 flows** — authorization code flow, token refresh, scopes (Yahoo).
- [ ] **Adapter pattern** — one internal shape, one adapter per platform.
- [ ] **Identity merging** — one user, many platform accounts.
- [ ] **Feed design** — fan-out on write vs fan-out on read; why small apps choose read.
- [ ] **Feature flags** — ship dark, turn on per user.

## Later — AI automation in the repo

Add once the codebase has real tests and CI, so automated changes have a safety net. Teach mode still applies: automation reviews and suggests, Dan decides and merges.

- [ ] **Automated PR review** — Claude reviews every PR in CI (e.g. Claude Code's GitHub Action) and comments on bugs, missing tests, and standards drift. Dan compares its findings against his own review. _Why: learn what an automated reviewer catches well and what it misses._
- [ ] **Agent permissions and guardrails** — least-privilege tokens, no access to production secrets, required human approval before merge. _Why: an agent with write access is a new attack surface._
- [ ] **Issue-to-PR auto-fixes** — label a small bug issue and have an agent open a fix PR with a failing test first, then the fix. Limited to a `good-first-fix` label. _Why: the test-first requirement is what makes an automated fix trustworthy._
- [ ] **Dependency updates** — Renovate or Dependabot, grouped weekly, auto-merged only for patch versions with green CI. _Why: supply-chain hygiene without the chore._
- [ ] **Generated release notes and changelog** — from conventional commits. _Why: this is the payoff for writing good commit messages._
- [ ] **Flaky test and failure triage** — when CI fails, an agent summarizes the likely cause in the PR. _Why: shortens the debug loop without hiding the failure._
- [ ] **Evaluating the automation** — track how many AI review comments were useful vs noise, and turn off what doesn't earn its keep. _Why: automation is a feature with its own cost._

## Always on

- [ ] **Code review** — Dan has reviewed Claude's code and Claude has reviewed Dan's, with findings written down.
- [ ] **Architecture Decision Records** — at least ten ADRs in `adr/`, written by Dan.
- [ ] **Refactoring with tests as a safety net** — one deliberate refactor of a messy early module.
- [ ] **Reading a production incident** — the first real bug in prod: timeline, root cause, fix, prevention, written up as a short postmortem.
