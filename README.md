# ACT Prep MVP (ACT-only) — Full App (Option B)

This is a runnable starter repo:
- **Backend**: FastAPI + SQLAlchemy + Postgres + JWT auth
- **Frontend**: Next.js (App Router) with simple pages (login, dashboard, take-test)
- **Focus**: Math-first workflow (diagnostic -> analytics -> weekly plan)

> Note: This is an MVP scaffold designed to prove your learning/plan model quickly.
> It includes seed data for a small Math diagnostic and the core "analyze -> plan" loop.

## Quick start (Docker)
1. Install Docker Desktop
2. From repo root:
```bash
docker compose up --build
```

- Frontend: http://localhost:3000
- Backend: http://localhost:8000
- Backend docs: http://localhost:8000/docs

## Default admin + student
Seeded on first run:
- Student: `student@example.com` / `Password123!`
- Admin: `admin@example.com` / `Password123!`

## MVP flow
1. Login as student
2. Go to Dashboard and click "Start Math Diagnostic"
3. Complete questions (timed per question)
4. Submit -> see weakness summary and generated week plan

## Next steps to productionize
- Add Alembic migrations
- Expand taxonomy + question bank and tagging
- Add Reading/Science passages + chart renderer
- Add parent dashboard + cohort management
- Add weekly plan regeneration and spaced repetition
