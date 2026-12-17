# integrAIt: case study

> Public showcase. The source repository is private; this page shows what the product is, how it is built and how it is tested.

**Web:** https://integraitapp.com (live) · **iPhone app:** in development, not yet on the App Store · **Solo project**

![Home page](docs/screenshots/integrait-home.png)

## What it is

A Germany-focused platform for people who are moving to Germany for study or work. Three parts that share one brand:

| Part | What it does |
|---|---|
| **Web** (`/en`, `/de`, `/ur`) | Consultancy pages, a German placement test (DeutschKompass), a course area for tutors and students, legal pages. English, German and Urdu. |
| **iPhone app** (SwiftUI, iOS 18+) | Spoken practice for real situations (Bürgeramt, doctor, job interview, Goethe-style speaking parts). The AI plays the other person and gives feedback at the learner's CEFR level. |
| **AI coach** (FastAPI) | Runs the conversation turns, scoring and text-to-speech behind the app. |

## Architecture

```mermaid
flowchart LR
  subgraph Clients
    W[Web: Next.js 16<br/>Cloudflare Workers]
    I[iPhone app<br/>SwiftUI]
  end
  W -->|RLS, Auth| DB[(Supabase<br/>Postgres)]
  I -->|short-lived session token| C[AI coach<br/>FastAPI on Cloud Run]
  C -->|LLM turns| G[Gemini]
  C -->|speech| T[Cloud TTS]
  C -->|hashed, expiring sessions<br/>spend ledger| DB
```

## Engineering decisions worth reading

- **Cost is a hard ceiling, not a hope.** Before every paid model or TTS call the backend reserves from a shared database allowance (100 calls/day, 1,000/month). The check lives in SQL and fails closed in production. Concurrent reservations are tested.
- **Privacy by design for a practice app.** Anonymous sessions use capability tokens stored hashed, expire after seven days and can be deleted by the user; deletion is tested end to end and the app reports honestly when it is offline. No analytics in the iOS beta.
- **Permissions live in the database.** Row-level security on every table, with migration tests that run against a disposable Postgres container.
- **Three languages, one content model.** English, German and Urdu pages; scenarios are data (JSON), not code.
- **Cloudflare free-plan constraints shaped the design.** Class pages render as static shells because dynamic SSR exceeded the Workers CPU limit under a load test (about 15 concurrent users).

## Tests and CI

- Backend: 117 unit and regression tests (capability isolation, expiry, deletion, provider failure and quota paths), Ruff and mypy.
- Web: 18 Playwright end-to-end tests (English, German, Urdu incl. right-to-left, mobile viewport), against a fake Supabase endpoint so no real data is ever submitted.
- Database: migration tests on a fresh Postgres container, including budget concurrency and cron privileges.
- GitHub Actions run the same checks on every pull request.
- Counts as of December 2026.

## Stack

Next.js 16 · React · TypeScript · Tailwind · Cloudflare Workers (OpenNext) · SwiftUI · Python 3.11 · FastAPI · Google Cloud Run · Gemini · Supabase (Postgres, Auth, RLS) · Playwright · GitHub Actions

## Contact

Muhammad Usman · [GitHub profile](https://github.com/usmanazam747) · [LinkedIn](https://www.linkedin.com/in/usmanazam74) · code walkthrough on request.
