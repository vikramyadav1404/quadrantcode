# Quadrantcode

[![CI](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/ci.yml/badge.svg)](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/ci.yml)
[![Uptime](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/uptime.yml/badge.svg)](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/uptime.yml)
[![Database backup](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/db-backup.yml/badge.svg)](https://github.com/vikramyadav1404/quadrantcode/actions/workflows/db-backup.yml)
![Node](https://img.shields.io/badge/node-%3E%3D22-339933?logo=node.js&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Postgres](https://img.shields.io/badge/Neon-Postgres-00E599?logo=postgresql&logoColor=white)
![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)

**Live:** [quadrantcode.vikramyadav.me](https://quadrantcode.vikramyadav.me) · sign in with GitHub or an emailed link

**A DSA practice platform that records _how_ you solved a problem — where you got
stuck, what you got wrong, and what to revise next — not just that you solved it.**

![Quadrantcode demo: the dashboard, an original problem, a timed session, a C++ solution submitted and accepted on every hidden test, then the revision queue and analytics](docs/screenshots/demo.gif)

<sub>Recorded locally against made-up history, sped up 1.3×. The code really runs: a
local Judge0-compatible runner compiles it and checks every test.</sub>

You grind a hundred problems, and three weeks later you cannot answer the only
questions that matter: **where did I get stuck, what did I get wrong, and what
should I revise first?** Judges record an outcome — accepted or not. They do not
record the twenty minutes lost to an off-by-one, or that binary-search bounds
have now cost you four sessions. Quadrantcode records that part, and turns it
into what to practise next.

|                                                       |                                                     |
| ----------------------------------------------------- | --------------------------------------------------- |
| ![Solve screen](docs/screenshots/01-solve.png)        | ![Dashboard](docs/screenshots/02-dashboard.png)     |
| **Solve** — editor, problem panel, server-owned timer | **Dashboard** — streak, this week, weak topics      |
| ![Session timeline](docs/screenshots/03-session.png)  | ![Revision queue](docs/screenshots/04-revision.png) |
| **Session** — run attempts, snapshots, stuck points   | **Revision** — what is due, and why                 |

## Highlights

- **The timer cannot be forged, because there is nowhere to put a time.** The
  client sends intent (start, pause, resume); there is no duration column.
  Elapsed time is derived on every read from `session_events`, an append-only
  table that refuses `UPDATE` and `DELETE` by trigger
  ([D20](docs/decisions.md#d20--the-session-record-is-its-events-not-a-duration-column),
  [D25](docs/decisions.md#d25--the-log-is-append-only-with-one-declared-exception-and-elapsed-is-derived)).
- **Execution survives a serverless function dying mid-run.** A Submit commits a
  `queued` row and returns; Vercel Queue carries only the job id; the consumer
  claims the row under a fenced, 75-second lease, and `run_attempts.job_id` is
  unique — so a redelivered message cannot write a second verdict
  (`server/services/execution/`,
  [D26](docs/decisions.md#d26--vercel-queue-dispatches-ids-neon-owns-execution-truth)).
- **Hidden tests stay hidden — even when helping you debug.** After a failed
  Submit, the failing-case finder generates fresh tiny inputs, runs your code
  against a reference, and shrinks the first input where they disagree. What it
  shows was made up on the spot, never a stored test (`server/services/stress/`).
- **Self-hosted Judge0 with no public IP.** The Azure VM has no inbound ports;
  the app reaches it only through a Cloudflare Tunnel with token auth
  ([`docs/judge0-provisioning.md`](docs/judge0-provisioning.md)).
- **A backup is only kept if it restores.** Every night the production dump is
  restored into a throwaway Postgres, row counts are compared table by table,
  and the encrypted file is decrypted and compared before it is uploaded
  (`scripts/db-backup.sh`).
- **CI on every push:** typecheck, lint, format, a WCAG contrast gate, Vitest
  against a real Postgres 16 (including every migration applied up, rolled back
  to empty and re-applied), a deployment-contract check, the build, Playwright,
  all five reference solutions of every original problem compiled and run
  against every test, and a gitleaks scan over full history.

## Contents

- [At a glance](#at-a-glance)
- [Features and status](#features-and-status)
- [Architecture](#architecture)
- [Design principles](#design-principles)
- [Key decisions](#key-decisions)
- [Security work](#security-work)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Running locally](#running-locally)
- [Testing](#testing)
- [Operations](#operations)
- [Honest status](#honest-status)
- [What's still open](#whats-still-open)
- [My role and how this was built](#my-role-and-how-this-was-built)
- [What I learned](#what-i-learned)
- [Documentation](#documentation)
- [License](#license)

---

## At a glance

|                       |                                                                                        |
| --------------------- | -------------------------------------------------------------------------------------- |
| **Original problems** | 66, each with visible and hidden tests, hints and an editorial, in 5 languages         |
| **Catalog**           | The originals plus external problems (Codeforces, LeetCode) as a title and a link only |
| **Mock OAs**          | 13 timed papers (easy + 2 medium + hard, 90 min), scored on server-verified submits    |
| **Code execution**    | Self-hosted Judge0 on Azure, reachable only through a Cloudflare Tunnel                |
| **Tests**             | Vitest against a real Postgres and Playwright in the browser, run in CI on every push  |
| **Database**          | 51 tables, 34 versioned migrations, each with a hand-written down migration            |
| **Operations**        | CI on every push, 5-minute uptime monitor, daily encrypted backup verified by restore  |
| **Decisions**         | Recorded in [`docs/decisions.md`](docs/decisions.md), with the alternatives rejected   |

---

## Features and status

| Area                    | What it does                                                                                                                                                       | Status and notes                                                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Solve**               | Monaco editor, Run on visible or custom cases, Submit against the full hidden set — C, C++17, Java, Python 3, JavaScript                                           | Implemented. The client polls `/api/execution/[id]` every 700 ms; hidden inputs never leave the server                                                                                                   |
| **Server-owned timer**  | The client sends intent, never a duration; elapsed time is derived from an append-only event log                                                                   | Implemented. Manual pause; while the tab is hidden the heartbeat stops and the sitting auto-pauses (`lib/session/heartbeat-policy.ts`)                                                                   |
| **Stuck points**        | Marked by you or suggested by heuristics, and weighted differently                                                                                                 | Implemented (`server/services/inference/`)                                                                                                                                                               |
| **Reflections**         | A fixed mistake taxonomy, so "what do I keep getting wrong" is a query, not a reread of notes                                                                      | Implemented — the taxonomy is declared once ([D21](docs/decisions.md#d21--the-taxonomy-is-declared-once-and-jsonb-holds-nothing-anyone-will-query))                                                      |
| **Code snapshots**      | How the solution evolved, kept per sitting                                                                                                                         | Implemented — taken inside a session only, and can be switched off in settings                                                                                                                           |
| **Spaced revision**     | A fixed ladder (default) or **FSRS** (opt-in), ordered by a forgetting-risk score                                                                                  | Implemented — ladder of 1, 3, 7, 14, 30 days (`server/services/revision/`); turning FSRS on never moves a date already set                                                                               |
| **Failing-case finder** | After a failed Submit: which kinds of test failed, and a small generated input your code gets wrong, one click to add it as a test case — hidden tests stay hidden | Implemented — originals only, practice only (refused inside a mock OA); bounded per search, per user per day and globally                                                                                |
| **Mock OA**             | 13 timed papers at `/mocks`; server clock, server-verified scoring, upsolve queue afterwards                                                                       | Implemented, behind `FEATURE_MOCKS` — the upsolve queue is derived, not stored ([D37](docs/decisions.md#d37--f45s-upsolve-queue-is-derived-not-stored))                                                  |
| **AI hint coach**       | Three levels per problem — nudge, approach, next step — never a solution (Gemini, opt-in, disclosed)                                                               | Implemented, behind `FEATURE_AI` and `GEMINI_API_KEY`. Original problems only; the model sees the public statement and your code, never a hidden test, reference or editorial (`server/services/hints/`) |
| **Codeforces sync**     | Connect a handle; accepted problems are imported and marked solved through Codeforces' official API                                                                | Implemented — idempotent; never downgrades a status you set; gym problems skipped                                                                                                                        |
| **Import / export**     | CSV in and out, idempotent; LeetCode and HackerRank lists come in this way                                                                                         | Implemented (`server/services/ingest/`)                                                                                                                                                                  |
| **Catalog**             | Originals and external links in one list, with an Original / External filter                                                                                       | Implemented, behind `FEATURE_ORIGINAL_PROBLEMS` for originals — gated on list, search and detail alike                                                                                                   |
| **Analytics**           | Streak, heatmap, topic strength, recurring mistakes — precomputed rollups, hand-written SVG charts                                                                 | Implemented ([D22](docs/decisions.md#d22--the-dashboard-is-precomputed-and-says-so))                                                                                                                     |
| **Monthly report**      | A mistakes report at `/mistakes/report`; the PDF is the same page, printed                                                                                         | Implemented                                                                                                                                                                                              |
| **Daily goal**          | Goal, timezone and activity heatmap — every day boundary is resolved in the user's own timezone                                                                    | Implemented — the heatmap is on `/settings/goals`                                                                                                                                                        |
| **Prep tracks**         | Ordered sections over catalog problems, with time remaining estimated from your own solving speed                                                                  | Implemented, behind `FEATURE_TRACKS`                                                                                                                                                                     |
| **Company preparation** | A directory of company-style patterns with original practice and moderated candidate interview reports — never presented as official or previously asked questions | Implemented — the schema rejects a mock paper that names a company                                                                                                                                       |
| **Public profile**      | Opt-in page at `/u/<handle>`, with a switch for each stat shown; a profile that is off or deleted is the same 404                                                  | Implemented                                                                                                                                                                                              |
| **Admin console**       | Problem editor, preview and CSV import, mock papers, companies, report moderation, audit log, health                                                               | Implemented — role checked in Postgres on every request; a signed-in non-admin gets 403, not a redirect                                                                                                  |
| **Sign-in**             | GitHub OAuth and an emailed magic link                                                                                                                             | Implemented — database sessions (revocable); links expire in 15 minutes. Phone OTP (MSG91) is built behind `FEATURE_PHONE_OTP`                                                                           |
| **Themes**              | Dark (default) and light                                                                                                                                           | Implemented                                                                                                                                                                                              |
| **Billing**             |                                                                                                                                                                    | **Not built.** Cut from scope rather than stubbed                                                                                                                                                        |

---

## Architecture

### System overview

```mermaid
flowchart LR
    U(["👤 Browser"])

    subgraph APP["Vercel · Next.js 16 App Router"]
        P["Server Components<br/>pages"]
        A["Server Actions<br/>Run · Submit · Hint · Sync"]
        R["Route handlers<br/>execution poll · health · CSV"]
        QC["Queue consumer<br/>/api/queues/executions"]
    end

    Q[["Vercel Queue<br/>job id only"]]
    DB[("Neon Postgres<br/>Drizzle ORM")]

    subgraph EXEC["Code execution · Azure"]
        CF["Cloudflare Tunnel"] --> J["Judge0 CE<br/>VM, no public IP"]
    end

    subgraph EXT["External services"]
        G["Gemini API · AI hints"]
        CFAPI["Codeforces API · sync"]
        AUTH["GitHub OAuth · Gmail SMTP"]
        RL["Upstash Redis · rate limits"]
    end

    U -->|HTTPS| APP
    P --> DB
    A -->|"queued row"| DB
    A -->|"publish id"| Q
    Q -->|"push"| QC
    QC -->|"fenced lease · verdict"| DB
    QC -->|"one call per test"| CF
    R --> DB
    A --> G
    A --> CFAPI
    A --> RL
    P --> AUTH

    classDef user fill:#6366f1,stroke:#4338ca,color:#ffffff,stroke-width:2px
    classDef app fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef queue fill:#64748b,stroke:#334155,color:#ffffff
    classDef db fill:#10b981,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef exec fill:#f97316,stroke:#c2410c,color:#ffffff
    classDef ext fill:#8b5cf6,stroke:#6d28d9,color:#ffffff
    class U user
    class P,A,R,QC app
    class Q queue
    class DB db
    class CF,J exec
    class G,CFAPI,AUTH,RL ext
    style APP fill:#e0f2fe,stroke:#0284c7,stroke-width:2px,color:#0c4a6e
    style EXEC fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    style EXT fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    linkStyle default stroke:#64748b,stroke-width:2px
```

### Operations

```mermaid
flowchart LR
    subgraph OPS["GitHub Actions"]
        CI["CI<br/>typecheck · lint · tests · e2e · gitleaks"]
        UP["Uptime<br/>scheduled · 30 min"]
        BK["Database backup<br/>daily · AES-256"]
        MG["Production migration<br/>manual, after a backup"]
    end
    CI -->|"green ⇒ merge"| VER["Vercel deploy"]
    UP -.->|"probe /api/health/live"| VER
    UP -.->|"probe /about"| JT["Judge0 tunnel"]
    UR["UptimeRobot<br/>every 5 min"] -.->|"probe /api/health/live"| VER
    BK -.->|"pg_dump · restore-check"| DB[("Neon Postgres")]
    MG -.->|"drizzle migrate"| DB

    classDef ci fill:#3b82f6,stroke:#1d4ed8,color:#ffffff
    classDef up fill:#14b8a6,stroke:#0f766e,color:#ffffff
    classDef bk fill:#10b981,stroke:#047857,color:#ffffff
    classDef mg fill:#f59e0b,stroke:#b45309,color:#1f2937
    classDef target fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef db fill:#10b981,stroke:#047857,color:#ffffff,stroke-width:2px
    class CI ci
    class UP,UR up
    class BK bk
    class MG mg
    class VER,JT target
    class DB db
    style OPS fill:#f1f5f9,stroke:#475569,stroke-width:2px,color:#0f172a
    linkStyle default stroke:#64748b,stroke-width:2px
```

### How a Submit is judged

```mermaid
sequenceDiagram
    autonumber
    box rgba(99,102,241,0.15) Client
        participant B as Browser
    end
    box rgba(14,165,233,0.15) Vercel
        participant S as Server action
        participant Q as Vercel Queue
        participant C as Queue consumer
    end
    box rgba(16,185,129,0.15) Neon
        participant D as Postgres
    end
    box rgba(249,115,22,0.15) Azure
        participant J as Judge0 (via tunnel)
    end

    B->>S: submit(problemId, language, source)
    rect rgba(14,165,233,0.12)
        S->>S: auth · feature flag · per-user and global rate limits
        S->>D: insert execution_jobs row (queued)
        S->>Q: publish { version, jobId } — idempotency key = jobId
    end
    Q->>C: deliver message
    rect rgba(14,165,233,0.12)
        C->>D: claim the row with a fenced 75 s lease
    end
    rect rgba(249,115,22,0.12)
        C->>J: one submission per test (wrapper + source)
        J-->>C: verdicts, time, memory
    end
    rect rgba(16,185,129,0.12)
        C->>D: verdict and run attempt (job_id unique)
        C->>D: if accepted — mark solved, credit streak day, schedule revision
    end
    loop every 700 ms
        B->>D: GET /api/execution/[id]
    end
    D-->>B: verdict and per-test results (hidden inputs never leave the server)
```

The request path never calls Judge0: a Submit writes a `queued` row, publishes
only its id, and returns. The row is committed before the message is sent, so
it doubles as an outbox. If the consumer dies mid-run, its lease expires and the
message is redelivered; the claim is fenced and `run_attempts.job_id` is unique,
so a retry can never write a second verdict for one attempt. A daily cron
(`/api/cron/executions/reconcile`) reclaims expired leases and republishes any
job that was saved but never handed to the queue. Inside a session, the
submitted source is also kept as a code snapshot.

### Data safety

```mermaid
flowchart LR
    DB[("Neon production")] -->|"pg_dump (matching major version)"| D["dump"]
    D -->|"pg_restore"| T[("throwaway Postgres<br/>on the runner")]
    T -->|"same tables, and each row count<br/>matches production"| OK{verified?}
    OK -->|yes| E["AES-256 encrypt ·<br/>decrypt and compare"]
    E --> ART["Workflow artifact<br/>kept 35 days"]
    OK -->|no| FAIL["run fails · owner emailed"]

    classDef db fill:#10b981,stroke:#047857,color:#ffffff,stroke-width:2px
    classDef step fill:#0ea5e9,stroke:#0369a1,color:#ffffff
    classDef check fill:#facc15,stroke:#a16207,color:#1f2937,stroke-width:2px
    classDef good fill:#22c55e,stroke:#15803d,color:#ffffff
    classDef bad fill:#ef4444,stroke:#b91c1c,color:#ffffff
    class DB,T db
    class D,E step
    class OK check
    class ART good
    class FAIL bad
    linkStyle default stroke:#64748b,stroke-width:2px
```

Neon's free plan keeps only six hours of history, so this daily job is the copy
that survives a mistake found the next day. A table written to while the dump
ran may differ, but only within the range of its before and after counts.
Restore steps: [`docs/db-backup.md`](docs/db-backup.md) ·
[restore drill](docs/restore-drill.md).

---

## Design principles

These are enforced in code or in the database, not by convention.

- **The session is its events.** There is no `duration` column — elapsed time is
  derived from `session_events`, which refuses `UPDATE` always and `DELETE` unless
  one module sets a transaction-local flag (the "delete my history" path).
- **Hidden tests stay hidden.** Public reads use an explicit column allowlist;
  hints are built from the public statement only.
- **No statements for other platforms' problems.** External problems are a title
  and a link — a `CHECK` constraint rejects a row that carries a statement.
- **No false company claims.** Company tags are "-style" patterns; mock OAs name
  no company, and the schema rejects one that does.
- **Opt-in, never retroactive.** FSRS never moves a date already set; AI hints are
  off unless a flag and a key are both present.
- **A feature that is not configured is off, not faked.** Locally some
  integrations fall back to stand-ins; in production those stand-ins refuse to
  start, and every feature flag defaults to off.
- **Every migration can be rolled back locally,** and CI applies them up, down and
  up again on a real database.

---

## Key decisions

Recorded in [`docs/decisions.md`](docs/decisions.md), each with the alternative
that was rejected. The ones worth reading first:

- [D20 — The session record is its events, not a duration column](docs/decisions.md#d20--the-session-record-is-its-events-not-a-duration-column)
- [D24 — Execution is a table, a lock, and a provider seam — and never a sandbox](docs/decisions.md#d24--execution-is-a-table-a-lock-and-a-provider-seam--and-never-a-sandbox)
- [D25 — The log is append-only with one declared exception, and elapsed is derived](docs/decisions.md#d25--the-log-is-append-only-with-one-declared-exception-and-elapsed-is-derived)
- [D26 — Vercel Queue dispatches IDs; Neon owns execution truth](docs/decisions.md#d26--vercel-queue-dispatches-ids-neon-owns-execution-truth)
- [D27 — The native library is ten problems in a hundred skins, and it is not shipping](docs/decisions.md#d27--the-native-library-is-ten-problems-in-a-hundred-skins-and-it-is-not-shipping)
- [D28 — A hash proves nothing about a schema](docs/decisions.md#d28--a-hash-proves-nothing-about-a-schema-and-two-functions-prove-nothing-about-a-database)
- [D12 — Standing rule: verify an upstream constraint upstream](docs/decisions.md#d12--standing-rule--verify-an-upstream-constraint-upstream)

---

## Security work

From the audit in [`docs/security-audit.md`](docs/security-audit.md) — fixed
findings, and the risks accepted with the reason written down.

| Finding                                                                          | Now                                                                                                                                              |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Two signed-in pages (`/analytics`, `/mistakes`) were missing from the middleware | Added; `tests/security/routes.test.ts` walks every `page.tsx` and `route.ts` on disk and fails on any route nobody has classified                |
| The secret-scan canary used a key gitleaks allowlists, so it proved nothing      | Re-verified with a freshly generated token the config does catch ([D8](docs/decisions.md#d8--two-canaries-and-why-the-first-one-proved-nothing)) |
| `drizzle-orm` SQL-identifier injection advisory                                  | Upgraded; every `sql.raw` call enumerated — all compile-time constants                                                                           |
| `dompurify` advisories under Monaco                                              | Version forced; Monaco bundled locally instead of its CDN; execution output is always rendered as text nodes, enforced by tests                  |
| Rate limiting is per-process without Redis                                       | Accepted for development only — the deployment contract rejects a release without Upstash                                                        |
| The audit log can be erased with `TRUNCATE` (row triggers do not fire)           | Accepted — closing it needs a least-privilege application role separate from the migration role                                                  |

Also in place: CSP, HSTS and clickjacking headers; Zod at every server
boundary; admin role re-checked server-side on every admin action; test and
seed entry points refuse a production database URL.

---

## Tech stack

| Layer         | Choice                                                                               |
| ------------- | ------------------------------------------------------------------------------------ |
| Framework     | Next.js 16 (App Router, Turbopack), React 19                                         |
| Language      | TypeScript — `strict` + `noUncheckedIndexedAccess`                                   |
| Styling       | Tailwind CSS 4 with a token layer and a WCAG contrast gate in CI                     |
| Database      | PostgreSQL on Neon, Drizzle ORM, 34 migrations with hand-written downs               |
| Auth          | Auth.js v5 — GitHub OAuth and email magic link, database sessions                    |
| Email         | Resend, or Gmail SMTP as the free fallback                                           |
| Execution     | Judge0 CE on an Azure VM behind a Cloudflare Tunnel, dispatched through Vercel Queue |
| Rate limiting | Upstash Redis in production                                                          |
| Monitoring    | Sentry (optional), structured logs with request ids, health and readiness probes     |
| Validation    | Zod at every server boundary                                                         |
| AI (optional) | Gemini API for hints, behind `FEATURE_AI`                                            |
| Testing       | Vitest against real Postgres, Playwright for the browser                             |
| CI / Ops      | GitHub Actions — CI, uptime, daily encrypted backup, manual migrations               |
| Hosting       | Vercel (`sin1`)                                                                      |

Execution sits behind a provider seam with three backends: Judge0 (what
production runs), Vercel Sandbox (in the code, but its toolchain image is not
yet marked verified in `sandbox/toolchain-lock.json`), and a fake for local
development that production configuration refuses.

## Repository layout

```
app/                 Next.js routes — (app) signed-in pages, (solve) editor, admin, api
components/          UI, including the solve screen (solve-v2) and charts
server/
  db/                Drizzle schema, migrations (+ down/), migrate and rollback runners
  services/          domain logic: execution, session, revision, assessments,
                     hints, ingest (CSV + Codeforces), analytics, streak, …
lib/                 code shared with the client: flags, env, view models
middleware.ts        edge login gate (session or redirect) and request ids
worker/              standalone worker entrypoint (lifecycle only; no queues attach)
sandbox/             execution image definition and runner policy
data/                original problems (native-problems/) and mock OA papers
scripts/             importers, generators, backup, validation
tests/  e2e/         Vitest suites and Playwright specs
docs/                decisions, runbooks, privacy, backup, beta testing
```

A full file-by-file map is in [`docs/file-map.md`](docs/file-map.md).

---

## Running locally

Requires **Node ≥ 22**.

```bash
git clone https://github.com/vikramyadav1404/quadrantcode.git
cd quadrantcode
npm install
cp .env.example .env.local     # 51 variables, each documented; three matter to start
npm run test:db:start          # embedded Postgres on :55432 (or bring your own)
npm run db:migrate
npm run dev
```

| Variable              | Why                                                                     |
| --------------------- | ----------------------------------------------------------------------- |
| `DATABASE_URL`        | The only variable with no default                                       |
| `AUTH_SECRET`         | Needed to sign in; ≥ 32 chars in production (`openssl rand -base64 32`) |
| `NEXT_PUBLIC_APP_URL` | Defaults to `http://localhost:3000`; magic links are absolute           |

Everything else gates an optional integration. Locally some fall back to
stand-ins (OTPs print to the console, execution uses a fake that runs nothing);
**in production those stand-ins refuse to start**, so a half-configured feature
is off rather than quietly wrong.

To load the checked-in problem library and mock papers into a fresh database:

```bash
npm run native:validate && npm run papers:validate
npm run native:import          # transactional and idempotent; imports as needs_review
npm run companies:seed         # optional — populates /companies
```

Imported problems stay at `needs_review` until an admin validates every
language against every test on the configured provider and publishes them —
see [`docs/authoring-problems.md`](docs/authoring-problems.md).

## Testing

```bash
npm run test:db:start   # embedded Postgres
npm test                # Vitest suites, against that database
npm run e2e:build && npm run test:e2e   # Playwright
npm run contrast        # WCAG token audit
```

- Postgres-backed suites **skip** without `TEST_DATABASE_URL` — check the count,
  not the colour.
- Local runs **refuse to touch production**: every test entry point checks the
  database URLs against a hash of the production host before connecting.
- Run one suite at a time against one database: each run rebuilds the `public`
  schema, so two runs at once collide.
- CI runs typecheck, lint, format, contrast, the full suite, a deployment
  contract check, the build, Playwright, reference validation in all five
  languages and a gitleaks scan over full history.

---

## Operations

| Task               | How                                                                                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deploy             | Merge to `main` → Vercel; the build runs `deploy:check` first and fails on a bad environment                                                            |
| Database migration | Actions → **Production database migration** (manual; take a fresh backup first)                                                                         |
| Backup / restore   | Daily (scheduled 02:13 IST), or Actions → **Database backup** → Run · [`docs/db-backup.md`](docs/db-backup.md)                                          |
| Execution recovery | Daily cron `/api/cron/executions/reconcile` — expired leases, undispatched jobs                                                                         |
| Uptime             | UptimeRobot probes `/api/health/live` every 5 minutes; the GitHub check also probes the Judge0 tunnel and a sibling service. A failure emails the owner |
| Judge0 host        | [`docs/judge0-provisioning.md`](docs/judge0-provisioning.md)                                                                                            |
| Beta testers       | [`docs/beta-testing.md`](docs/beta-testing.md) · Settings → Send feedback                                                                               |
| Privacy            | [`docs/privacy.md`](docs/privacy.md) and `/privacy`                                                                                                     |

## Honest status

- **Portfolio project, live and usable.** Few users so far; the beta feedback
  form is how that grows.
- **The original library is small on purpose.** 66 problems, each published only
  after five reference solutions passed every test on Judge0. They were drafted
  with AI assistance and checked by code before review; each record's provenance
  note says how its expected outputs were produced (for batches 3–6, a separate
  brute force). An earlier, larger library turned out to be mostly the same
  problems under different names; the duplicates are archived, not deleted
  ([D27](docs/decisions.md#d27--the-native-library-is-ten-problems-in-a-hundred-skins-and-it-is-not-shipping)).
- **Judge0 is not a sandbox this project built.** The limits are what gets sent;
  enforcement depends on the instance's configuration.
- **AI hints use Gemini's free tier**, whose requests Google may use to improve
  its products. This is said on the button, under every hint and on `/privacy`;
  only the public statement and the user's current code are sent.
- **No billing.** Subscriptions were cut from scope rather than stubbed.

## What's still open

- **`FEATURE_TIMELINE` is declared and read by nothing.** Snapshot capture runs
  regardless; the flag is kept as intent and labelled that way in
  `.env.example`.
- **The audit log can still be truncated** until a separate least-privilege
  database role exists.
- **The queue consumer is kept private by a beta Vercel trigger,** not by a
  signature check — see `docs/status.md`.
- **Avatar uploads need an S3-compatible bucket**, which the 9 November status
  check found was not configured in production.
- The remaining go-live items are tracked in
  [`docs/launch-checklist.md`](docs/launch-checklist.md).

---

## My role and how this was built

Solo project: I designed the product rules and data model, built the app and the
execution pipeline, wrote the migrations and tests, set up CI, backups, uptime
checks and the Judge0 host, and run the deployment.

I used Claude (Anthropic) as a coding assistant during development, for parts of
the implementation, tests, debugging and review, and for drafting problems as the
provenance notes record. The product rules, architecture and trade-offs are mine
and are recorded in [`docs/decisions.md`](docs/decisions.md); I reviewed and
tested every change before merging and can walk through any part of the
codebase.

---

## What I learned

- **A check needs a positive control before its silence means anything.** The
  first secret-scan canary used AWS's documented example key, which gitleaks
  allowlists — so "no leaks found" looked exactly like a broken scanner. A lint
  boundary rule had the same shape: it reported zero violations because it was
  scoped to three folders. Any "X is absent" check now comes with a test proving
  it can see X ([D8](docs/decisions.md#d8--two-canaries-and-why-the-first-one-proved-nothing),
  [D12](docs/decisions.md#d12--standing-rule--verify-an-upstream-constraint-upstream)).
- **A right count can hide wrong content.** The first generated library had 100
  problems with 100 unique titles — and only ten unique test sets underneath.
  The count passed every review because nobody measured the content. It was
  pulled before publishing and replaced by hand-written problems
  ([D27](docs/decisions.md#d27--the-native-library-is-ten-problems-in-a-hundred-skins-and-it-is-not-shipping)).
- **A hash is provenance, not proof.** Two schema checks gave opposite verdicts
  on the same production database within an hour; neither had looked at enough
  to earn its sentence. `schema:check` now decides on the schema itself
  ([D28](docs/decisions.md#d28--a-hash-proves-nothing-about-a-schema-and-two-functions-prove-nothing-about-a-database)).
- **Read the trace before trusting the first hypothesis.** "Start solving"
  sometimes did nothing. It looked like a click before hydration; the Playwright
  traces showed the server action returning 200 with the right data every time.
  The cause was a framework bug dropping server-action renders under a Suspense
  boundary, and removing that boundary fixed it
  ([D39](docs/decisions.md#d39--no-suspense-boundary-above-problemsslug-a-framework-bug-drops-server-action-renders-under-it)).
- **Production limits are not local limits.** On Vercel's default 10-second
  function limit, "Validate on Judge0" died with a 504 at 10.1 s; it now runs
  with Fluid Compute and a longer limit. Five languages validated at once also
  queue behind each other on a small Judge0, so validation waits 45 s per
  submission instead of 15 s.

---

## Documentation

| Topic                             | Where                                                                                                                                         |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Decision record                   | [docs/decisions.md](docs/decisions.md)                                                                                                        |
| Current status and standing risks | [docs/status.md](docs/status.md) · [acceptance status](docs/acceptance-status.md)                                                             |
| Deploying                         | [docs/deployment.md](docs/deployment.md) · [launch checklist](docs/launch-checklist.md) · [credentials plan](docs/credentials-plan.md)        |
| Judge0 host                       | [docs/judge0-provisioning.md](docs/judge0-provisioning.md)                                                                                    |
| Backups and restore               | [docs/db-backup.md](docs/db-backup.md) · [restore drill](docs/restore-drill.md)                                                               |
| Security audit                    | [docs/security-audit.md](docs/security-audit.md)                                                                                              |
| Writing a problem                 | [docs/authoring-problems.md](docs/authoring-problems.md) · [native platform](docs/native-platform.md) · [manual QA](docs/native-manual-qa.md) |
| Mock OA scoring                   | [docs/scoring.md](docs/scoring.md)                                                                                                            |
| Company associations              | [docs/c3-company-associations.md](docs/c3-company-associations.md)                                                                            |
| Performance                       | [docs/performance.md](docs/performance.md)                                                                                                    |
| Privacy                           | [docs/privacy.md](docs/privacy.md)                                                                                                            |
| Beta testing                      | [docs/beta-testing.md](docs/beta-testing.md)                                                                                                  |
| File map                          | [docs/file-map.md](docs/file-map.md)                                                                                                          |

---

## License

[PolyForm Noncommercial 1.0.0](LICENSE) — use, study and modify it for any
non-commercial purpose.

---

Mock OAs and company-style tracks are built from original practice problems and
common public interview patterns. **This project is not affiliated with or
endorsed by any company or coding platform.**
