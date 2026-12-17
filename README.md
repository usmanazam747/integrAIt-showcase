# integrAIt

**German learning and relocation preparation for people moving from South Asia to Germany.** Web platform, native iPhone app and an AI speaking coach, built and operated by one developer.

[Website](https://integraitapp.com) · English, German and Urdu · Source code is private; this repository is the case study.

![integrAIt home page](docs/screenshots/integrait-home.png)

## The problem

People in Pakistan, India and Bangladesh who plan an Ausbildung, a degree or a job in Germany have to pass language exams, visa interviews and job interviews, usually with little chance to practise speaking. Reliable, official information is scattered, and many learners cannot afford a tutor for every skill.

## What it does

| Area | Description |
|---|---|
| **Learn German** | A1 to B1 placement test (DeutschKompass), a guide to what each German level unlocks for visas and residence, and curated free resources from Goethe-Institut, Deutsche Welle and vhs. |
| **AI speaking practice** | Exam-style speaking tasks for Goethe A1, A2, B1 and DTZ, an AI visa/APS interview simulator and job-interview practice (IT, engineering, Ausbildung), each with feedback on the learner's answers. |
| **iPhone app** | Native SwiftUI app (iOS 18+): choose a real-life scenario such as an interview, a lab meeting or a flat viewing, speak German and review AI feedback on the transcript. Limited beta; not yet on the App Store. |
| **Pathways and enquiries** | Information on Ausbildung and study routes with links to official sources. Enquiries register interest; no paid service is offered yet. |
| **German course** | Accounts, class batches joined with a code, documents and practice sheets per level, live quizzes (join code, time limit, leaderboard) and homework with due dates, photo hand-in and tutor marks. A separate teacher area manages quizzes, homework and student progress. |
| **Guides and jobs** | Plain-language guides on visa language requirements, German for Ausbildung and recognition of foreign qualifications, plus a jobs board of official Ausbildung and job listings from the Federal Employment Agency with a link to the original posting. |
| **For companies** | Employer intake that records minimum German level, qualification recognition and English-only roles. |

The site is explicit about its limits: the placement test is orientation, not a certificate; the practice is not affiliated with Goethe-Institut, telc or BAMF; and nothing on it is legal advice.

![Learn German area](docs/screenshots/integrait-learn.png)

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

## Engineering decisions

- **Cost is a hard ceiling.** Before every paid model or text-to-speech call the backend reserves from a shared database allowance (100 calls per day, 1,000 per month). The check lives in SQL and fails closed in production. Concurrent reservations are tested.
- **Privacy by design.** Anonymous practice sessions use capability tokens that are stored hashed and expire after seven days. Users can delete their data, and deletion is tested end to end. The iOS beta has no analytics.
- **Permissions live in the database.** Row-level security on every table, verified by migration tests against a disposable Postgres container.
- **The server grades, the client never sees answers.** Live quizzes are graded server-side; students can open only the quiz they were given, the leaderboard is readable only by that quiz's participants and teachers, and a unique index enforces one hand-in per student.
- **Three languages, one content model.** English, German and Urdu (including right-to-left layout). Practice scenarios are data (JSON), not code.
- **Designed for a free hosting tier.** A load test showed dynamic server rendering exceeded the Cloudflare Workers CPU limit at about 15 concurrent users, so class pages are served as static shells, and the compiled course is built once at sync instead of on every page view.

## Quality

- **AI coach:** 117 unit and regression tests (capability isolation, expiry, deletion, provider failure and quota paths), Ruff and `mypy --strict`.
- **Web:** 18 Playwright end-to-end tests across English, German and Urdu on a mobile viewport, against a fake Supabase endpoint so no real data is submitted.
- **Database:** migration tests on a fresh Postgres container, including budget concurrency and cron privileges.
- **CI:** GitHub Actions runs all of the above on every pull request.

Counts as of December 2026.

## Stack

**Web:** Next.js 16, React, TypeScript, Tailwind, Cloudflare Workers (OpenNext)
**iOS:** SwiftUI, Keychain, on-device speech recognition
**Backend:** Python 3.11, FastAPI, Google Cloud Run, Gemini, Cloud Text-to-Speech
**Data:** Supabase (Postgres, Auth, row-level security)
**Tooling:** Playwright, pytest, Ruff, mypy, GitHub Actions

## Author

Built by [Muhammad Usman](https://github.com/usmanazam747), MSc student in Bremen. Walkthrough of the code available on request: [LinkedIn](https://www.linkedin.com/in/usmanazam74).
