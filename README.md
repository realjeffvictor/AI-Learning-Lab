# AI Learning Lab

**From Python Foundations to Intelligent Automation.**

An AI-era software engineering learning platform. Learners work through Python, data, APIs, AI models and AI-powered automation, and an AI layer tracks how they perform on every exercise, puzzle and quiz, finds their weak concepts, and recommends what to study next.

> Built as a full-stack, production-oriented application: React + TypeScript frontend, FastAPI + PostgreSQL backend, provider-abstracted LLM integration, secure authentication, role-based access, and a test and deployment toolchain.

---

## Why this project

Most coding courses teach syntax. Developers now work with AI: they direct it, verify its output and own the result. This platform teaches that way. Every lesson, assistant mode and assessment is organised around five principles:

| Principle | Meaning |
|---|---|
| **Understand** | Know the concepts, architecture and data flow |
| **Direct** | Give AI clear goals, context and constraints |
| **Build** | Use AI to accelerate routine implementation |
| **Verify** | Read, run and test AI-generated code |
| **Own** | Be able to explain and maintain what you ship |

---

## The AI layer

This is the core of the project. The AI features are engineered as a system, not bolted on.

### 1. Adaptive learning loop (weakness tracking and recommendations)

```text
 exercise / quiz / puzzle
          │  submit
          ▼
 immediate score  ──►  per-concept results  (correct / total per concept)
                              │
                              ▼
                 mastery by concept (latest attempt per exercise,
                 so retries show current understanding, not a running total)
                              │
              concepts below 70% = weak areas
                              │
         ┌────────────────────┴────────────────────┐
         ▼                                         ▼
 rule-based recommendations                 AI study plan (LLM)
 · published lessons on this platform       · grounded in the learner's weak concepts
 · curated external resources               · may cite ONLY numbered items from the DB
   (docs, courses, open-source)             · any URL the model writes is stripped
```

- Every gradable item is tagged with concepts from a **34+ concept taxonomy** (three categories: deep understanding, AI-assisted implementation, engineering judgment).
- Each submission stores **per-concept results**, which feed a mastery view, a competency view and the recommendations.
- **No hallucinated links by design.** Recommendations and the AI study plan can only reference lessons and resources that exist in the database. The model refers to items by number, and URLs in its output are removed.
- Quizzes and puzzles are **graded on the server**. Code exercises are graded from test results reported by the browser, so that score is self-reported. It is labelled as such in the UI and excluded from certificates.

### 2. AI tutor and assistants

Seven assistants (tutor, code, debug, architecture, testing, documentation, code reviewer) and **five assistance modes enforced on the server**:

| Mode | Behaviour |
|---|---|
| Independent | AI is off. The API refuses the call. |
| Hint | Guidance without the answer |
| Pair programming | Collaborates and explains each decision |
| Generate and explain | Writes code, then explains it |
| Code review | Finds problems without rewriting the solution (the reviewer assistant always uses this mode) |

The prompt context is lesson-aware: experience level, current lesson, the exercise being attempted, and the learner's recent weak concepts.

### 3. AI engineering practices built in

- **Provider abstraction.** An `AIProvider` protocol with an OpenAI implementation over plain `httpx`, with no SDK drift and easy mocking. Adding another provider means one new class.
- **Prompt-injection defences.** Lesson text, exercise text and learner code are delimited and declared untrusted. The platform's own delimiter tags are stripped from user input. The assistants can only return text, with no tool access.
- **Answer-key protection.** Quiz answers, test expectations and puzzle order are never placed in a prompt.
- **Cost and abuse controls.** Per-user daily request and token limits, per-minute rate limits on AI endpoints, and a bounded output size and timeout.
- **Failure semantics.** Nothing is stored or counted if the provider call fails, and the database connection is released while waiting on the model.
- **Server-side secrets.** The key is a `SecretStr` and never reaches the browser, the logs or Git.
- **Tested without the network.** The provider is covered by mock-transport tests, and the AI service by a fake provider.

### 4. AI-engineering curriculum (Stages 4 and 5)

The curriculum teaches the same techniques used in the platform: tokens and context windows, prompt engineering, model-API integration, structured outputs and function calling, embeddings and vector search, retrieval-augmented generation (RAG), agents, evaluation, multi-step workflows, human approval, error recovery, and monitoring. Exercises use a **dependency-injection pattern** (`model_fn`, `embed`, `send` passed in as functions) with fake implementations. They run offline in the browser at zero cost, and real providers can be plugged in without changing the exercises.

---

## Features

- **Curriculum engine:** five staged courses plus a horizontal AI-Assisted Software Engineering track, with modules, lessons, progress and learning-time tracking (server-verified).
- **Browser Python playground:** Monaco editor with Pyodide in a Web Worker, with timeouts, a Stop button, clear errors, and student code never run on the server.
- **Exercises:** code (test-case graded), quizzes, and order-the-lines puzzles, with immediate scores, attempt history and per-concept feedback.
- **Projects and review:** build, architecture and code-review projects with requirement checklists, GitHub links, documentation and reflection. Human reviewers score a four-criterion rubric (understanding, implementation, verification, ownership) and can't review their own work.
- **Achievements and certificates:** derived from evidence in the database, with public verification pages (`/verify/<code>`) that expose only name, course and date.
- **Instructor and admin tools:** analytics dashboard, student management, enrollment management, in-app content editing with the same validation as the content files, and notifications.
- **Security and operations:** see below.

---

## Architecture

```text
Browser (React SPA)  ──HTTPS/JSON──►  FastAPI modular monolith  ──►  PostgreSQL
   │                                        │
   └─ Pyodide in a Web Worker               └─ AIProvider ─► OpenAI (server-side only)
      (student code never leaves the browser)
```

- **Backend layers:** `api` (routes) → `services` (business logic) → `repositories` (SQLAlchemy) → `models`, plus `schemas`, `core` and `ai`. Route handlers contain no business logic.
- **Curriculum as data:** lessons, exercises, resources and projects are JSON and Markdown files under `curriculum/`, loaded by an **idempotent seed** that validates everything first. Adding content needs no code change. A lesson shows as available only if its Markdown file exists.
- **Frontend:** feature-sliced React with TanStack Query for server state and a design system built on CSS-variable tokens (light and dark).
- **Decisions:** 50+ architecture decision records in [`docs/ARCHITECTURE_DECISIONS.md`](docs/ARCHITECTURE_DECISIONS.md).

---

## Tech stack

| Area | Tools |
|---|---|
| **Frontend** | React, Vite, TypeScript, Tailwind CSS v4, React Router, TanStack Query, Monaco Editor, Pyodide, react-markdown, Vitest |
| **Backend** | Python, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, psycopg 3, httpx, pytest |
| **Database** | PostgreSQL (migrations for every schema change, CHECK constraints, row-level locking for concurrency) |
| **AI** | OpenAI API behind a provider abstraction, prompt policy modules, usage accounting, RAG, embeddings and agent patterns taught and tested offline |
| **Security** | Argon2id, JWT access tokens (in memory), rotating hashed refresh tokens with reuse detection, HttpOnly cookies and a CSRF header, role-based access enforced on the backend, shared database-backed rate limiting, security headers |
| **Operations** | Git and GitHub, structured JSON logs with request IDs, audit log, optional Sentry, backup and restore-drill scripts, smoke-check script |
| **Deployment (configured)** | Render blueprint (API and PostgreSQL), Vercel config generator, same-origin proxy design |

---

## Security highlights

- Passwords hashed with **Argon2id**. Login is timing-equalised so unknown emails can't be detected.
- Refresh tokens are stored **hashed**, rotated on every use, and replay revokes the whole token family.
- An **authorization matrix test** walks every API route and fails if any route is reachable without a token or open to the wrong role.
- The production configuration **refuses to start** with a weak secret, insecure cookies or non-HTTPS origins.
- Public GitHub links are validated by format only and **never fetched**, which avoids SSRF.

---

## Getting started

**Requirements:** Python 3.11+, Node 20+, PostgreSQL, Git.

```bash
git clone https://github.com/realjeffvictor/AI-Learning-Lab.git
cd AI-Learning-Lab

./scripts/bootstrap.sh          # backend venv + locked deps, frontend deps
./scripts/setup_db.sh           # local PostgreSQL role, databases, backend/.env
cd backend
.venv/bin/alembic upgrade head
.venv/bin/python -m app.seed    # load curriculum, exercises, resources, projects
.venv/bin/python -m app.cli create-admin --email you@example.com --display-name "Your Name"
cd ..

./scripts/set_openai_key.sh     # optional: enables the AI assistants
./scripts/dev.sh                # API on :8000, web app on :5173
```

Without an API key the whole platform still works. The AI assistant pages say the AI is switched off.

### Tests

```bash
cd backend && .venv/bin/pytest         # [395]+ tests against a real PostgreSQL
cd frontend && npm test && npm run build
```

---

## Documentation

| Document | Contents |
|---|---|
| [`docs/SYSTEM_ARCHITECTURE.md`](docs/SYSTEM_ARCHITECTURE.md) | Architecture and layering |
| [`docs/DATABASE_DESIGN.md`](docs/DATABASE_DESIGN.md) | Schema and constraints |
| [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md) | Endpoints and conventions |
| [`docs/ARCHITECTURE_DECISIONS.md`](docs/ARCHITECTURE_DECISIONS.md) | ADRs |
| [`docs/SECURITY_CHECKLIST.md`](docs/SECURITY_CHECKLIST.md) | What is done, partial and not done |
| [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) | Render and Vercel deployment |
| [`docs/TESTING.md`](docs/TESTING.md) | Test strategy |
| [`docs/MAINTENANCE.md`](docs/MAINTENANCE.md) | Backups, updates and operations |
| [`docs/DEVELOPMENT_LOG.md`](docs/DEVELOPMENT_LOG.md) | Phase-by-phase build record |

---

## How it was built: AI-assisted engineering, with verification

I built this project the way it teaches: AI generated much of the code and content, and I directed it, reviewed it and verified it.

- Each phase was delivered as a reproducible script, with tests run before anything was committed.
- Failures found along the way (a replay-detection audit bug, a test that silently tested nothing, missing frontend files after an interrupted script) were diagnosed from real output and fixed. They are recorded in the development log.
- Every code exercise in the curriculum is validated by running a **reference solution against its tests**, and by confirming the starter code fails, before it can be seeded.

---

## Status and limitations

I'd rather state these than have them discovered.

- **Content is AI-drafted and but reviewed by human reviewers.** All lessons, exercises and projects were written with an AI assistant. They are validated by automated checks and have had an expert read-through.
- **Not yet deployed.** Render and Vercel configuration and a smoke-check script exist, but I haven't run a production deployment. `docs/DEPLOYMENT.md` was written from provider documentation.
- **Stage 4 and 5 exercises use fake models.** They teach and test the integration patterns offline. Exercises that call a live provider are planned.
- **Planned:** NumPy and Pandas lessons (the in-browser runner currently loads only the standard library), embeddings with pgvector for platform-side retrieval, password reset, email verification and MFA, and frontend component and end-to-end tests.
- **Code exercise scores are self-reported** because student code runs in the browser. Certificates therefore rely on server-graded quizzes and puzzles plus human-reviewed projects.
- **Learner "games" are currently order-the-lines puzzles** and quizzes. Richer game formats are planned.
- AI usage limits and the in-process login throttle are suited to a single deployment, and rate limiting is database-backed for multi-process use.

---

## Roadmap

- [ ] Run and document a first production deployment
- [ ] Expert review pass over all curriculum content
- [ ] Live-provider AI exercises with cost caps
- [ ] Embedding-based recommendations (pgvector) alongside the current concept-based ones
- [ ] Additional game formats (matching, bug-hunt)
- [ ] End-to-end browser tests

---

## Author

**Victor Isaac**

- [LinkedIn](https://www.linkedin.com/in/victoronjefuisaac)
  - [jeffvictorit@gmail.com](mailto:jeffvictorit@gmail.com)
  - [https://realjeffvictor.github.io](https://realjeffvictor.github.io)
  - 
Built to demonstrate AI engineering: LLM integration, evaluation, retrieval and agent patterns, secure backend design, and production-minded delivery.
