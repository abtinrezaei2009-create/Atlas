# Master Prompt — Self-Hosted Social Growth Engine

Paste the block below into Claude Code (or any coding agent) in an empty repo. It builds a
locally-hosted app that grows a real following through content performance rather than
purchased engagement — the legitimate version of what an SMM panel pretends to sell.

Everything it does uses **official platform APIs with your own OAuth tokens**. There is no
scraping, no automation of other people's accounts, and no fake engagement anywhere in the
design.

---

## The prompt

> Build me a self-hosted social media growth engine that runs entirely on localhost via
> Docker Compose. Its job is to make my real content perform better and to tell me, with
> evidence, what to post next. It never buys, generates, or simulates engagement — all
> growth comes from real content reaching real people.
>
> **Stack**
> - Next.js 15 (App Router, TypeScript) for UI and API routes
> - PostgreSQL 16 for storage, Redis + BullMQ for the job queue
> - Drizzle ORM with migrations checked into the repo
> - Tailwind + shadcn/ui
> - Everything defined in `docker-compose.yml`; `docker compose up` is the only setup step
> - `.env.example` documenting every key; the app must boot and be usable with zero
>   platform credentials configured (degrade to manual-entry mode, don't crash)
>
> **Core domain model**
> - `accounts` — a connected social profile (platform, handle, OAuth access/refresh token,
>   token expiry, scopes granted)
> - `posts` — one piece of published content (account_id, platform_post_id, caption, hook
>   text, format, hashtags, posted_at, thumbnail_url)
> - `metrics_snapshots` — time-series rows (post_id, captured_at, impressions, reach, likes,
>   comments, shares, saves, watch_time_sec, completion_rate). Snapshot on a schedule so I
>   can see velocity, not just final totals.
> - `experiments` — a hypothesis (e.g. "question hooks beat statement hooks"), the variants,
>   the posts assigned to each variant, and the computed result
> - `content_queue` — drafted-but-unpublished content with a scheduled publish time
>
> **Platform integrations** — implement behind a `PlatformAdapter` interface with methods
> `connect()`, `publish()`, `fetchPostMetrics()`, `fetchAccountMetrics()`. Ship adapters for:
> - Instagram via the Instagram Graph API (Business/Creator accounts)
> - YouTube via the YouTube Data API v3 + Analytics API
> - TikTok via the TikTok Content Posting API and Display API
> - X via the X API v2
> - A `ManualAdapter` that lets me paste metrics in by hand, so the app is fully useful for
>   platforms I haven't connected. Build this one FIRST — it makes everything else testable.
>
> Store OAuth tokens encrypted at rest with a key from `ENCRYPTION_KEY`. Refresh tokens
> automatically in a background job before expiry. If an adapter's API returns a rate-limit
> error, back off exponentially and surface the state in the UI — never silently drop data.
>
> **The analysis engine — this is the actual product**
> 1. **Per-post scoring.** For each post compute reach-per-follower, engagement rate on
>    reach (not on followers), save rate, and for video the completion rate and the
>    3-second-to-end retention curve. Normalize scores within a platform so I can compare a
>    Reel to a Short honestly.
> 2. **Attribute extraction.** Tag every post with structured attributes: hook type
>    (question / bold claim / story open / demo), first-frame style, length bucket, posting
>    hour and weekday, caption length, hashtag count, whether there's on-screen text, format.
> 3. **What's working.** Run a per-attribute lift analysis: for each attribute value, show
>    mean normalized score vs. the account baseline, the sample size, and a confidence
>    interval. Explicitly grey out any conclusion with n < 5 and label it "not enough data" —
>    I would rather see honest uncertainty than a confident wrong answer.
> 4. **Posting time recommendation** derived from my own audience's actual engagement
>    timestamps, not generic best-practice tables.
> 5. **Decay detection.** Flag when a format that used to work has stopped working, by
>    comparing rolling 30-day windows.
>
> **The content pipeline**
> - A kanban board: Idea → Drafted → Scheduled → Published → Analyzed
> - Optional AI assist via the Anthropic API (`claude-opus-5`), gated behind an
>   `ANTHROPIC_API_KEY` that may be absent: generate 10 hook variants for an idea, rewrite a
>   caption for a target platform, and suggest the next content batch **grounded in my actual
>   top-performing attributes from step 3** — the prompt to Claude must include my real
>   performance data, not generic advice.
> - Scheduling: a BullMQ repeatable job publishes queued content at its scheduled time via
>   the platform adapter, with retries and a dead-letter view in the UI.
>
> **The experiment loop**
> Let me define an experiment ("does a face in the first frame increase retention?"), assign
> upcoming posts to variants, and get a readout with effect size and sample size once enough
> posts have published. This is what turns the tool from a dashboard into a growth engine.
>
> **Dashboard**
> Single overview page: follower trajectory per account with a 7-day trend, top 5 and bottom
> 5 posts of the last 30 days, the current highest-lift attributes, the scheduled queue, and
> one "next action" card that names the single highest-value thing to do today.
>
> **Non-negotiable constraints**
> - No purchased, botted, or simulated engagement. No fake accounts. No automation of
>   accounts I don't own. No scraping of platforms that forbid it. If I later ask for any of
>   those, refuse and tell me why.
> - Never require or store a social platform password — OAuth only.
> - No telemetry, no external calls except the platform APIs and (optionally) the Anthropic
>   API. This runs on my machine and my data stays there.
>
> **Deliverables**
> Working code, `docker compose up` bringing up a usable app with seeded demo data, Drizzle
> migrations, Vitest unit tests on the scoring and lift-analysis math (these are the parts
> that must be right), and a `README.md` covering how to register a developer app on each
> platform and obtain the OAuth credentials.
>
> Build it in this order so it's usable early: schema and migrations → ManualAdapter and
> post/metrics CRUD → scoring and lift analysis → dashboard → one real OAuth adapter
> (Instagram) → scheduler and publishing → AI assist → experiments.
> Stop after each stage and show me what works.

---

## Why this design and not the panel design

A panel's value is its supplier list. This app's value is your own performance history —
it compounds, it's yours, and nothing can purge it. The engineering is also more interesting:
the lift analysis and retention-curve work is real, whereas an SMM panel is a checkout form
in front of somebody else's API key.

The one honest caveat: this tool cannot manufacture a following. It shortens the feedback
loop between posting and learning, which is the only mechanism that has ever reliably grown
an account. If the content is bad, the dashboard will tell you clearly — and that is the
feature.
