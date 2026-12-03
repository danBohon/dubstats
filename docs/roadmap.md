# Dub Stats — Roadmap

## Vision

Dub Stats (dubstats.com / dubstats.app) is a career profile for the fantasy football manager: every league, every platform, every season, in one place.

**One-line pitch:** Your lifetime fantasy record, badges, and bragging rights across all your leagues.

**Who it's for:** people in 2+ leagues who argue about who's actually the best. Sleeper users first.

**Why it's different:** FantasyPros syncs leagues but is built for advice. League History builds deep records for one league. FootballViewer and League Rewind are Sleeper-only and focus on rosters and recaps. Nobody owns the manager's cross-league identity: lifetime W-L, titles, head-to-head against friends, and a shareable yearly recap.

**Not a business yet.** Passion project. Monetization is a parking-lot item if it pops off.

## At a glance

| Phase                       | Window                                 |
| --------------------------- | -------------------------------------- |
| 0 — Foundation              | Oct 7 – Oct 20, 2026                   |
| 1 — MVP career dashboard    | Oct 21 – Nov 15                        |
| 1.5 — Sunday rooting guide  | Nov 1 – Nov 22 (overlaps 1 and 2)      |
| 2 — Social                  | Nov 16 – Dec 15                        |
| 3 — Yearly recap            | Build Dec 1 – Dec 28, ship Jan 5, 2027 |
| 4 — More platforms and feed | Jan – Aug 2027                         |

Phase 3 overlaps Phase 2 on purpose: the recap needs only Phase 1 data, and it has a hard date the social features don't.

## Guiding principles

1. **Sleeper first.** Free public API, no login, full season history. Ship the whole product on one platform before adding Yahoo and ESPN.
2. **Solo value before social.** A single user with no friends must get a full career dashboard, badges, and a recap on day one. The feed waits until there are people to fill it.
3. **Shareable by default.** Every stat, badge, and recap card should export as an image sized for group chats and Instagram stories. Screenshots are the marketing plan.
4. **Relative, not raw.** Achievements compare you to your league (top score, beat the median, percentile), not fixed point thresholds, so a badge means the same thing in PPR and standard leagues.
5. **Design is the differentiator.** Competitors look like spreadsheets. This should feel like a game profile: trophy case, rarity tiers, badge frames.
6. **Backfill everything.** New users should unlock a pile of badges instantly from past seasons. The first five minutes should feel like a reward.

**7. Teach mode.** This build doubles as a software engineering refresher. One concept per PR, Claude explains before building, Dan writes the first version of anything new, and every decision gets an ADR in Dan's words. The rules live in the repo (`CLAUDE.md`, `docs/concepts.md`, `docs/adr/`) so Claude Code follows them every session.

## Phase 0 — Foundation (Oct 7–Oct 20)

Goal: a repo with a design system, a data model, and a working Sleeper ingestion script before any screens exist.

- [x] Pick the working name and grab a domain
- [ ] Repo setup: Next.js + TypeScript, Postgres on Neon, Drizzle, Tailwind, deploy preview on Vercel
- [ ] Modern Web Guidance agent skills installed, with a Baseline target set (lands right before Design system v1)
- [ ] Design system v1: tokens (color, type, spacing, radius), badge rarity tiers, core components (see Design system)
- [ ] Data model v1 (see System design)
- [ ] Sleeper ingestion spike: given a username, walk every league and every prior season (`previous_league_id`), pull rosters, matchups, playoffs, and standings into Postgres
- [ ] Verify the data against your own leagues by hand: wins, losses, titles, high scores
- [x] Decide auth provider: Clerk (see Open questions)

**Exit criteria:** running the script on Dan's Sleeper username (`N3BBULA`) produces correct lifetime W-L and titles.

## Phase 1 — MVP: career dashboard (Oct 21–Nov 15)

Goal: a stranger can sign up, link Sleeper, and see their cross-league career in under two minutes.

- [ ] Landing page with sign in / sign up (see Landing page)
- [ ] Auth + account creation
- [ ] "Link Sleeper" flow: enter username, confirm the leagues found, import runs in the background with progress shown
- [ ] Career dashboard: lifetime W-L and win %, titles, playoff appearances, seasons played, total points, best and worst week ever
- [ ] Per-league breakdown: one row per league with record, finishes, and titles
- [ ] Season view: pick a year, see all leagues that year side by side
- [ ] Achievements v1: 10–15 badges computed from history, with locked badges shown as silhouettes (see Achievement catalog)
- [ ] Shareable career card: one image with record, titles, and top three badges
- [ ] Weekly re-sync during the season (cron) so current-year records stay fresh
- [ ] Analytics (PostHog or Vercel Analytics) so you know what people actually click

**Exit criteria:** five friends from your leagues sign up without you walking them through it, and the numbers match what Sleeper shows.

## Phase 1.5 — Sunday rooting guide (Nov 1–Nov 22, overlaps Phases 1 and 2)

Goal: the first weekly-use feature. Tell a manager who to root for and against this week across every league at once, something no single-league app can do.

It uses only data Phase 1 already pulls (starters for both teams in each Sleeper matchup), so it can start before Phase 1 fully closes. It needs to ship while the 2026 season is still running or it waits a year.

- [ ] Exposure score per player per week: +1 for each league where he is in your starting lineup, −1 for each league where he starts against you. Positive = root for, negative = root against, zero = wash
- [ ] Rooting guide screen: players grouped by NFL game, each game showing "3 for, 1 against"
- [ ] "Biggest stakes" callout for the players with the largest net exposure
- [ ] Conflict list: players you both start and face in the same week
- [ ] Shareable weekly card: your rooting guide as one image for the group chat
- [ ] Later: live scoring during games (Sleeper's stats endpoints are undocumented; evaluate before committing)
- [ ] Later: a recap card, "the player you rooted against most in 2026"

**Exit criteria:** you and your leaguemates open it on a Sunday morning without being reminded.

## Phase 2 — Social: friends and profiles (Nov 16–Dec 15)

Goal: you can look at a friend's career and argue about it.

- [ ] Public profile page per user (opt-in), shareable by URL
- [ ] Friends: send and accept requests; auto-suggest leaguemates who already have accounts
- [ ] Trophy case: pick 3–5 featured achievements for your profile; defaults to your rarest badges
- [ ] Flair: one mini badge shown next to your name everywhere
- [ ] Hover card on web / long-press card on mobile: showcase, lifetime record, link to full profile
- [ ] Full trophy room: every badge, earned and locked, with progress toward locked ones
- [ ] Rarity percentages on every badge (hidden until a badge has enough data; see Open questions on seeding)
- [ ] Head-to-head: lifetime record vs a specific friend across every league you've shared
- [ ] Friends leaderboard: rank your friends by win %, titles, or badge count

**Exit criteria:** your league's group chat uses a profile link to settle an argument.

## Phase 3 — Yearly recap (build Dec 1–Dec 28, ship Jan 5, 2027)

Goal: a Wrapped-style recap of the 2026 season across all leagues, live the week after fantasy championships end. Most Sleeper leagues finish by Week 17 (Jan 3–4, 2027), so the recap should be ready to open Monday Jan 5.

Build it in parallel with Phase 2; the data is already there after Phase 1.

- [ ] Recap generator: computes every card's numbers for a user and a season
- [ ] Swipeable card UI (mobile-first, full-screen cards)
- [ ] Card set v1: season record across leagues; titles and finishes; best week and worst week; the player who carried you; your most-faced rival and the record against them; badges earned this year and their rarity; one closing "you ranked in the top X% of managers" card
- [ ] Export each card as an image, and the whole recap as a story-sized video or image strip
- [ ] Works for any past season too, so new users get recaps for every year they've played
- [ ] Email or push when your recap is ready

**Exit criteria:** recap screenshots show up in group chats you aren't in.

## Phase 4 — More platforms and the feed (Jan–Aug 2027)

The offseason is when to add platforms, because imports can be tested against finished seasons with no live-scoring pressure. Target: Yahoo and ESPN working before the 2027 draft season (August).

**Yahoo (first).** Official Fantasy Sports API with OAuth 2. Register an app, let users sign in with Yahoo, pull leagues and history. Clean but needs a consent flow and token refresh.

**ESPN (second).** No official public API. Private leagues require the user's `espn_s2` and `SWID` cookies, which is clunky and breaks when ESPN changes things. Options: a browser extension that grabs them, or support public leagues only at first.

**Cross-platform identity.** One manager can be a different username on each platform. Need a way to merge a Sleeper profile and a Yahoo profile into one career.

**Activity feed (once there are users).**

- Content is generated, not posted: badges earned, weekly high scores, clean sweeps, friends' recap drops
- Weekly accolades: Monday morning post of who in your friend group won the week
- Reactions and comments on feed items
- Push notifications for friend activity and your own badge unlocks

**In-season live view.** All of your matchups this week in one screen, with live scores. Low priority because Sleeper does this well already.

## Later / parking lot

Not thought through. Here so they aren't lost.

- Rivalries: pick a nemesis, track the lifetime series, get notified when you play them in any league
- League-wide pages: a league's own history, records, and hall of fame (what League History does today)
- Dynasty support: track a roster's value and your draft pick history across years
- Draft grades over time: how your drafts aged, across leagues
- Manager rating: one number summarizing your career, like an Elo. Risky, people will argue about the formula
- Other sports: fantasy basketball and baseball on Sleeper use the same API shapes
- React Native app once the web version proves people want it; home screen widgets for your week's record
- Commissioner tools: generate a league's end-of-season awards page
- Monetization, only if it pops off: a premium tier for extra recap cards, custom badge frames, or ad-free; league-level purchase for a league history page
- Evaluate migrating lint/format/hooks to Vite+ (around mid-2027, once CI and real tests exist). See ADR-0002

## Landing page (marketing site)

The logged-out front door is the **landing page** or **marketing page**; the whole logged-out site is the **marketing site**. Logged-in screens are the **app**. Keep them on the same Next.js project but visually distinct: the landing page sells, the app performs.

Sections, top to bottom:

1. **Nav:** logo, Features, Coming soon, Sign in (text link), Sign up (primary button)
2. **Hero:** one line ("Your fantasy career, every league, one profile"), one sub-line, Sign up button, and a mockup of the career dashboard or a sample career card
3. **How it works:** three steps. Link Sleeper → see your career → share the card
4. **Features:** cross-league record, achievements with rarity, trophy case and profiles, yearly recap. One visual each
5. **Coming soon:** Yahoo and ESPN leagues, activity feed, mobile app. Phrase as "Yahoo and ESPN import coming for the 2027 season" so nobody expects it this year
6. **Social proof:** empty at first. Swap in real career cards from friends once you have them
7. **Footer:** privacy, terms, contact, a line that Sleeper is a trademark of its owner and you aren't affiliated

**Early-access option:** until Phase 1 is solid, the Sign up button can collect an email and a Sleeper username. You can pre-import their data and send a "your career is ready" email, which also tests the ingestion against real accounts.

## Design system

Build it in code from day one, not in Figma first. You design well and the app is small, so the system can live as Tailwind tokens plus a component library in the repo.

**How to produce it:** have Claude generate a design system artifact (a published page showing tokens, type scale, color roles, and every component in every state) and iterate on it in chat until it looks right. Then port the tokens to `tailwind.config` and CSS variables. The artifact becomes the living style guide; keep it updated as components are added.

**Direction (decided Oct 2026): game-profile** — dark surfaces, metallic accents, badge frames. Sports-broadcast (bold type, team colors, stat blocks) was rejected because the product model (rarity tiers, trophy case, badge frames) already leans game-profile; mixing the two is the common mistake.

**Tokens:** color roles (surface, surface-raised, text, text-muted, accent, success, danger), type scale (display for big numbers, heading, body, label, mono for stats), spacing, radius, shadow, motion (one easing, two durations).

**Rarity tiers** (each gets a frame color, a glow, and a label):

| Tier      | Share of eligible users | Treatment                                             |
| --------- | ----------------------- | ----------------------------------------------------- |
| Common    | > 25%                   | Flat, neutral frame                                   |
| Uncommon  | 10–25%                  | Colored frame                                         |
| Rare      | 3–10%                   | Metallic frame, subtle glow                           |
| Epic      | 1–3%                    | Animated frame on hover                               |
| Legendary | < 1%                    | Full-bleed treatment, shown by default in trophy case |

**Core components for Phase 1:** stat block (big number + label + delta), record pill (W-L-T), badge (five tiers × earned/locked states), badge grid, league row, season switcher, career card (the shareable image, rendered server-side), progress bar, empty state, import progress stepper, avatar with flair slot, hover/long-press card.

**Dark mode first.** Group-chat screenshots and stories look better dark, and most sports apps are dark.

## System design and setup

A monolith on Next.js with Postgres and a background job queue. Boring on purpose: the hard part is data normalization, not scale.

**Stack recommendation**

| Layer        | Choice                            | Why                                                                                                                        |
| ------------ | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| App          | Next.js (App Router) + TypeScript | Landing page, app, and API routes in one deploy; you know it                                                               |
| Styling      | Tailwind + CSS variables          | Tokens from the design system map directly                                                                                 |
| Database     | Postgres on Neon                  | Relational data, free tier, DB branching pairs with Vercel preview deploys                                                 |
| ORM          | Drizzle                           | Typed schema, lighter than Prisma, SQL-forward (better for the schema/migrations refresher)                                |
| Auth         | Clerk                             | Fastest to ship; Auth.js rejected as too much setup for the pace (concepts.md still covers what Clerk does under the hood) |
| Jobs         | Inngest                           | Imports and weekly re-syncs run outside the request; retries for free                                                      |
| Image render | Satori / `@vercel/og`             | Career cards and recap cards as PNGs from React                                                                            |
| Hosting      | Vercel                            | Preview deploys per branch                                                                                                 |
| Analytics    | PostHog                           | Events, funnels, session replay on the free tier                                                                           |

**Data model v1**

Separate _what the platform says_ from _what the app derives_. Raw platform data is cached as-is; computed stats and achievements are rebuilt from it so a rule change can be replayed over history.

- `User` — your account
- `PlatformAccount` — a User's identity on one platform (Sleeper user ID today; Yahoo/ESPN later). One User can have several
- `League` — one league on one platform; `prev_league_id` links a league to its prior season so a 6-year league is a chain of six
- `Team` — one PlatformAccount's team in one League-season; holds final rank, record, playoff result
- `Matchup` — one week's game: two Teams, two scores, week, playoff flag
- `WeeklyScore` — per Team per week, with league rank that week and league median (powers relative badges)
- `CareerStat` — materialized per User: lifetime W-L, titles, points, best week; recomputed after each sync
- `Achievement` — catalog: key, name, description, tier, rule version
- `UserAchievement` — earned instance: user, achievement, when, which league/season/week earned it, featured flag
- `Friendship` — two Users, status

**Sleeper sync flow**

1. User enters a Sleeper username → `GET /user/{username}` → user ID
2. `GET /user/{id}/leagues/nfl/{season}` for each season back to 2017 (Sleeper's first year)
3. For each league: settings, rosters, users, and `GET /league/{id}/matchups/{week}` for every week the league actually played — read regular-season length and playoff start from the league settings instead of hardcoding 1–18 (pre-2021 NFL seasons had 17 weeks) — plus winners bracket
4. Follow `previous_league_id` to catch leagues the user left or renamed
5. Upsert raw tables, then recompute `CareerStat`, `WeeklyScore`, and run the achievement engine
6. Store a `last_synced_at` per league; a weekly cron re-syncs the current season only

Sleeper's API is unauthenticated and rate-limited to roughly 1,000 calls/minute. A 10-league, 6-season user is a few hundred calls; fine, but run it as a job with progress updates.

**Achievement engine**

Each badge is a config entry (key, tier, scope: week/season/career, a predicate function) rather than hand-written code. The engine runs over a user's `WeeklyScore` and `Team` rows and emits `UserAchievement` rows. Rules carry a version so you can change a rule, bump the version, and replay everyone's history.

Rarity = earned count ÷ eligible count per badge, recomputed nightly. "Eligible" is per badge (completed a regular season, played in 2+ leagues, etc.).

**Cost at this scale:** $0–$20/month on free tiers until you pass a few thousand users. The domain is the only required spend.

## Achievement catalog v1

Fifteen badges for launch: a mix of cross-league (only this app can award), single-league, career, and shame. Tiers are guesses until rarity data exists.

| Badge            | Rule                                                          | Scope  | Guess tier |
| ---------------- | ------------------------------------------------------------- | ------ | ---------- |
| Clean Sweep      | Won every matchup in every league (2+ leagues) in one week    | Week   | Rare       |
| Multiverse Champ | Won titles in 2+ leagues in the same season                   | Season | Legendary  |
| Iron Manager     | Set a full valid lineup every week in every league all season | Season | Uncommon   |
| Perfect Season   | Undefeated regular season in one league                       | Season | Legendary  |
| Champion         | Won a league title                                            | Season | Uncommon   |
| Dynasty          | Won the same league 3+ times                                  | Career | Epic       |
| Weekly High      | Highest score in your league that week                        | Week   | Common     |
| Median Machine   | Beat the league median every week of a regular season         | Season | Rare       |
| Comeback Kid     | Won a matchup after trailing by 30+ going into Monday night   | Week   | Rare       |
| Century Club     | 100 career wins across all leagues                            | Career | Uncommon   |
| Veteran          | 5+ seasons played                                             | Career | Common     |
| Juggler          | Played in 4+ leagues in one season                            | Season | Uncommon   |
| Bridesmaid       | Lost the championship 3+ times                                | Career | Rare       |
| Heartbreak       | Lost a matchup by less than 1 point                           | Week   | Uncommon   |
| Toilet Bowl King | Finished last in 2+ leagues in the same season                | Season | Rare       |

Every earned badge stores where it happened (league, season, week) so the badge detail can say "Week 9, 2024, The Bad Place League" and link to the matchup.

## Open questions

- [x] **Name and domain.** Needs to work as a verb in a group chat ("check my \_\_\_"). Shortlist before Phase 0 ends
- [x] **Visual direction:** game-profile. Decided Oct 2026; see Design system section
- [x] **Auth:** Clerk. Auth.js would have been the deeper refresher but costs too much setup time at this pace (decided Oct 2026). Still open: should linking Sleeper _be_ the sign-up, with email added later?
- [ ] **Rarity seeding:** hide percentages until N users, or seed by importing a large sample of public Sleeper leagues? Seeding gives real numbers on day one but means storing data for people who never signed up
- [ ] **Co-managed teams:** Sleeper allows co-owners. Who gets the win?
- [ ] **Leagues the user left mid-chain:** count seasons they played, or only completed ones?
- [ ] **Privacy default:** profiles public or private at sign-up?
- [x] **Web first, or React Native from the start?** Web with a mobile-first layout, then wrap or rebuild once people are using it (decided Oct 2026)
- [ ] **Sleeper terms:** confirm the API's acceptable use and attribution expectations before the landing page goes live
