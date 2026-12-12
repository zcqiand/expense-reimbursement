# Expense Reimbursement System

English | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [日本語](README.ja.md)

An expense reimbursement workflow system for small and mid-sized businesses. Employees submit reimbursement reports, managers approve, and finance pays out.

## Architecture (v2)

A Spring Boot main app (web/API/PG, engine swap with zero changes) + a Python sidecar hosting the LLM opinion-generation kernel:

```text
frontend(nginx) ──/api/──> backend(Spring Boot :8080) ──HTTP──> agent(FastAPI+LangGraph :8100)
                                  │                                │
                                  └── PostgreSQL 16 <──────────────┘   LLM (OpenAI-compatible; mock runs out of the box)
```

- `agent/`: LangGraph generation graph `assemble → draft → validate →(pass) finish / (fail≤2) repair / (exhausted) fallback`,
  with a JSON-Schema-constrained validate-and-repair loop kernel; `LLM_MODE=mock|live` (mock emits a fixed three-part opinion in Chinese; runs with zero keys)
- `backend/` calls the sidecar's `POST /api/opinions` through a thin client via `AGENT_BASE_URL`;
  422 → OPINION_MODEL_OUTPUT_INVALID, unreachable / timeout → OPINION_AGENT_UNAVAILABLE (both in the 409 shape)

## Quick Start

```bash
cp .env.example .env    # runs out of the box with LLM_MODE=mock; live requires LLM_API_KEY
docker compose up -d

# Access
# - Backend API docs:  http://localhost:8080/swagger-ui.html
# - Frontend workbench: http://localhost:5173
# - agent liveness:    http://localhost:8806/api/health → {"ok":true,"mode":"mock"}
# - Database:          localhost:5432 (user: expense / db: expense)

docker compose down
```

## Features

- Reimbursement report submission and approval (amount < 1000: direct manager; ≥ 1000: department manager + finance director, two-level approval)
- Four-page frontend workbench: dashboard (stat cards / status filters / row details) + new report + approval (two-level / reject / payment / AI opinion) + reports
- OCR receipt recognition (multilingual Tesseract OCR + Mock fallback; runs with zero keys)
- Structured approval-opinion generation (v2: JSON Schema + validate-repair loop kernel in a Python-sidecar LangGraph graph; the Spring thin client calls it over HTTP)
- Report aggregation and export (summarized by department / status / time)
- Audit log and permission matrix

> JWT authentication is mentioned in the feature spec but is not implemented in the backend (no Security dependency); the frontend does not fake a login
> and honestly leaves it out. The frontend-backend contract is aligned field by field with Java DTOs (frontend/src/types/ + api/).

## Tech Stack

| Technology | Version |
| :--- | :--- |
| Spring Boot | 3.3.x |
| Java | 21 LTS |
| React | 18.x |
| Vite | 5.x |
| TypeScript | 5.x |
| PostgreSQL | 16 |
| Flyway | 10.x |
| Docker Compose | v2 |
| Python (agent) | 3.11 |
| FastAPI (agent) | 0.141.x |
| LangGraph (agent) | 0.5.x (pinned `>=0.4,<0.6`) |

## Companion Book and Chapter Mapping

### Book 1: *Harness Engineering: Building Reliable Systems Around Claude Code* (Volume 3)

Companion version: `v2.1.0-20261006` (chapters 11–16 of the manuscript reference source files pinned to this tag; all 19 reference surfaces were individually verified to exist. Manuscript erratum, 2026-10-24: the `source=` anchors in Chapter 13 originally pointed to `frontend/src/pages/SubmitForm.tsx` and `frontend/src/pages/Approval.tsx` (no tag in this repo ever contained those paths); they have been changed to `frontend/src/features/submit/SubmitForm.tsx` and `frontend/src/features/approval/Approval.tsx` — both files exist only from v2.1.0 onward, so the companion version was raised from v2.0.1 to v2.1.0. The later v2.2 agent-sidecar migration is outside the reference surface)

| Chapter | Topic | Source Files |
| :--- | :--- | :--- |
| 11 | Project planning and architecture design | `CLAUDE.md` + `docker-compose.yml` |
| 12 | Database and API development | `backend/src/main/java/com/zcqiand/expense/` + `backend/src/main/resources/db/migration/` |
| 13 | Frontend development and UI implementation | `frontend/src/pages/` + `frontend/src/features/{submit,approval}/` + `frontend/src/styles.css` |
| 14 | AI debugging methods | Backend logging strategy + frontend DevTools integration |
| 15 | Automated testing and CI/CD | `backend/src/test/` + `.github/workflows/ci.yml` |
| 16 | Right the first time (structured output and the validate-repair loop) | `backend/src/main/java/com/zcqiand/expense/service/ApprovalOpinionService.java` + `service/OpinionModelClient.java` + `entity/ExpenseReport.java` + `backend/src/test/` (the approval-opinion service family; the v2.2 agent sidecar is not referenced by this book) |

## Quick Links

- [CLAUDE.md](CLAUDE.md) — Development conventions and coding standards
- [功能规格.md](docs/功能规格.md) — Feature names, descriptions, and acceptance criteria
