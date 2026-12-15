<div align="center">

# Premortem Engine

**Assume the plan failed. Work backwards to why.**

[![Live site](https://img.shields.io/badge/live-site-2ea44f?logo=githubpages&logoColor=white)](https://zenithal-410.github.io/premortem-engine/)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Astro](https://img.shields.io/badge/Astro-BC52EE?logo=astro&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

[![Stars](https://img.shields.io/github/stars/zenithal-410/premortem-engine?style=flat&logo=github&label=stars)](https://github.com/zenithal-410/premortem-engine/stargazers) [![Last commit](https://img.shields.io/github/last-commit/zenithal-410/premortem-engine?style=flat)](https://github.com/zenithal-410/premortem-engine/commits)

[Live site](https://zenithal-410.github.io/premortem-engine/) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Features](#features)

</div>

---

Write down a plan. The engine imagines it has already failed, generates the
failure scenarios that could have caused it, ranks them in a risk matrix, and
proposes mitigations you can actually track.

The room is called **Premortem Engine** inside Atrium.

## Features

| | Feature | What it does |
| --- | --- | --- |
| 💀 | **Failure scenarios** | Generates concrete ways the plan fails, not generic risks. |
| 📉 | **Risk matrix** | Ranks scenarios by likelihood and impact in one view. |
| 🛠️ | **Mitigation planner** | Turns each scenario into an action with an owner-shaped slot. |
| 📄 | **Reports and history** | Keeps the premortem, its precedents and its follow-ups. |

## How it works

The premortem is generated, ranked and then tracked:

1. `POST /api/premortem/submit` stores the plan.
2. `scenario_generator` produces failure scenarios tied to the plan's details.
3. `risk_matrix_builder` scores them; `precedent_matcher` adds comparable cases.
4. `mitigation_planner` proposes actions for each scenario.
5. The report generator assembles the readable premortem and its history.

```mermaid
flowchart LR
  A[Plan] --> B[Scenario generator]
  B --> C[Risk matrix builder]
  B --> D[Precedent matcher]
  C --> E[Mitigation planner]
  D --> E
  E --> F[Report generator]
  F --> G[History]
```

## Quick start

Backend needs Python 3.11+ and a virtualenv. Frontend needs Node 18+.

**Backend**

```bash
cd backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # add a provider key for live model calls
python3 -m uvicorn app.main:app --reload --port 8010
```

**Frontend**

```bash
cd frontend
npm install
npm run dev                   # http://localhost:4330
```

**Tests**

```bash
python3 -m pytest backend/tests/ -v
```

## Project structure

```text
backend/
  app/
    main.py        FastAPI app and router mounting
    api/           request dependencies
    models/        SQLAlchemy tables
    schemas/       Pydantic request/response models
    services/      the analysis pipeline
  tests/           pytest suite
frontend/
  src/pages/       Astro routes
  src/lib/         API client and shared helpers
```

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite:///./premortem.db` | Per-app SQLite database |
| `JWT_SECRET` | `dev-only-change-me` | Session token signing |
| `ANTHROPIC_API_KEY` | (empty) | Anthropic provider for live analysis |
| `OPENAI_API_KEY` | (empty) | OpenAI provider for live analysis |
| `FRONTEND_ORIGIN` | `http://localhost:4330` | Allowed CORS origin |

## Deployment

The frontend is a static build and deploys to GitHub Pages on every push
to `main` through `.github/workflows/deploy.yml`:

**https://zenithal-410.github.io/premortem-engine/**

The backend is not part of that deployment. Run it yourself, then point the
frontend's API base at it.

## Part of the suite

This app is one of ten independent rooms in
**[Atrium](https://github.com/zenithal-410/atrium)**. Each room has its own
backend, SQLite database, search index and frontend; the portal only links them.

- [Policy Simulator](https://github.com/zenithal-410/policy-simulator) — models the outcome space.
- [Counterfactual History](https://github.com/zenithal-410/counterfactual-history) — asks what else could have happened.
- [Architecture Archaeologist](https://github.com/zenithal-410/architecture-archaeologist) — shows what the system really does.

## Contributing

Issues and pull requests are welcome. For anything larger than a typo or a
small fix, open an issue first so the approach can be agreed before the work.

- Bugs and ideas: [issues](https://github.com/zenithal-410/premortem-engine/issues)
