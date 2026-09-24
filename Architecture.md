# Architecture

← [[Home]] | Next: [[Data-Model]] →

---

## High-Level Overview

SMS is a classic three-tier web application with an additional mobile client:

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Tier                             │
│                                                                 │
│   Browser (React SPA)           Android APK (Capacitor 7)       │
│   ┌──────────────────┐          ┌──────────────────────┐        │
│   │  React 19 + Vite │          │  Capacitor WebView   │        │
│   │  TypeScript SPA  │          │  same React bundle   │        │
│   │  react-i18next   │          │  + Preferences/Net.  │        │
│   └────────┬─────────┘          └──────────┬───────────┘        │
└────────────┼───────────────────────────────┼────────────────────┘
             │ HTTPS / REST (/api/v1) / WebSocket
┌────────────▼───────────────────────────────▼────────────────────┐
│                       API Tier (FastAPI)                        │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Routers (41 modules + control/*)   Pydantic v2 schemas  │   │
│  │  Middleware: CORS · rate limit · JWT · security headers  │   │
│  │             · request-ID · audit logging                 │   │
│  │        │                                                 │   │
│  │  Services layer (42 modules)                             │   │
│  │   GradeService · AnalyticsService · PredictiveAnalytics  │   │
│  │   ExportService · DatabaseManager (backup/restore) · …   │   │
│  └────────┼─────────────────────────────────────────────────┘   │
└───────────┼─────────────────────────────────────────────────────┘
            │ SQLAlchemy 2.0 ORM (28 models) · Alembic migrations
┌───────────▼─────────────────────────────────────────────────────┐
│                     Persistence Tier                            │
│                                                                 │
│   SQLite (dev / Lite / Docker default)   PostgreSQL 16          │
│   NullPool                               (Docker prod / QNAP)   │
│                                          pool_pre_ping          │
└─────────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
student-management-system/
├── src/
│   ├── backend/                 # FastAPI · SQLAlchemy · Alembic
│   │   ├── main.py              # App factory, router registration
│   │   ├── lifespan.py          # @asynccontextmanager lifespan (no on_event)
│   │   ├── models.py            # 28 ORM models
│   │   ├── rbac.py              # require_permission decorator, permission resolution
│   │   ├── routers/             # 41 route modules + control/ (Control Panel API)
│   │   ├── services/            # 42 service modules
│   │   ├── schemas/             # Pydantic v2 request/response
│   │   ├── alembic/             # Version-controlled migrations (the only way to change schema)
│   │   ├── lite_simple_entrypoint.py  # Native Lite (PyInstaller) entry point
│   │   └── tests/               # ~1,120 pytest tests
│   └── frontend/                # React + Vite + TypeScript
│       ├── src/
│       │   ├── features/        # 15 feature domains
│       │   ├── components/      # Shared components (ControlPanel, search, …)
│       │   └── locales/         # en/ and el/ translation modules
│       ├── tests/e2e/           # Playwright specs
│       └── android/             # Capacitor Android project
├── infra/
│   ├── docker/                  # Dockerfiles + compose/ (base, prod, monitoring, QNAP)
│   ├── installer/               # Inno Setup script + build scripts
│   └── scripts/
│       ├── dev/                 # NATIVE.ps1, DOCKER.ps1
│       ├── ops/                 # COMMIT_READY.ps1
│       ├── testing/             # RUN_TESTS_BATCH.ps1
│       └── release/             # RELEASE_READY.ps1, INSTALLER_BUILDER.ps1, sync_wiki.py
├── .github/workflows/           # 37 GitHub Actions workflows
├── monitoring/                  # Prometheus · Alertmanager · Grafana · Loki · Promtail
└── docs/                        # Plans, deployment, user, admin, reference docs
```

---

## Layered Request Flow

Every authenticated API call goes through these layers in order:

```
HTTP Request
    │
    ▼  CORS Middleware          (origin allowlist)
    │
    ▼  Rate Limiter             (slowapi · per-IP · per endpoint class, e.g. RATE_LIMIT_WRITE)
    │
    ▼  JWT Verification         (PyJWT 2.13 · HS256 · short-lived access token + refresh token)
    │
    ▼  RBAC Decorator           (@require_permission("grades:edit"))
    │
    ▼  Pydantic Validation      (request body / query params)
    │
    ▼  Service Layer            (business logic · DB via SQLAlchemy)
    │
    ▼  Audit Logger             (mutations → AuditLog row)
    │
    ▼  Pydantic Response        (output serialisation · field exclusion)
    │
    ▼  HTTP Response            (+ security headers, request ID)
```

---

## Frontend Architecture: Feature Domains

The React frontend is organised into 15 feature domains, each owning its components, hooks, types, and tests:

| Feature Domain | Description |
|---|---|
| `students` | Student profile CRUD, search |
| `courses` | Course management, evaluation-rule editor, teaching schedule |
| `grading` | Grade entry, breakdown modal, offline queue (`useGradeEntrySync`) |
| `attendance` | Attendance calendar, bulk mark, offline queue (`useAttendanceSaveSync`) |
| `analytics` | Analytics dashboard, class/student views, charts |
| `dashboard` | Custom dashboards, drill-down, predictive panel |
| `custom-reports` | Report builder, template browser |
| `advanced-search` | Query builder, faceted navigation |
| `search` | Search view, facets, sorting, saved searches |
| `export-admin` | Export center, scheduler, email settings |
| `admin` | Roles & permissions management |
| `operations` | System page: Dev Tools (backup/restore, database tools), imports, reports, broadcasts, feedback inbox, appearance |
| `semesterArchive` | Semester archive export / import / rollback |
| `calendar` | Academic calendar view |
| `notifications` | Real-time notification bell and dropdown |

---

## Backend Router Modules (41)

All routes are served under `/api/v1`.

| Router | Prefix | Purpose |
|---|---|---|
| `routers_students` | `/students` | Student CRUD, search |
| `routers_courses` | `/courses` | Course management |
| `routers_enrollments` | `/enrollments` | Course enrolments |
| `routers_grades` | `/grades` | Grade CRUD |
| `routers_attendance` | `/attendance` | Attendance records, bulk create, stats |
| `routers_performance` | `/daily-performance` | Daily performance scores |
| `routers_highlights` | `/highlights` | Student highlights |
| `routers_analytics` | `/analytics` | Final grades, dashboards, predictions, export |
| `routers_dashboards` | `/dashboards` | Custom dashboard CRUD |
| `routers_custom_reports` | `/custom-reports` | Report builder, templates, generation |
| `routers_reports` | `/reports` | Standard reports |
| `routers_exports` | `/export` | PDF / Excel / CSV exports |
| `routers_import_export`, `routers_imports` | `/import-export`, `/imports` | Bulk import/export jobs |
| `routers_search` | `/search` | Search, saved searches |
| `routers_semester_archive` | `/semester-archive` | Semester archive |
| `routers_auth` | `/auth` | Login, refresh, logout, register |
| `routers_rbac` | `/admin/rbac` | Roles, bulk assignment, change history |
| `routers_permissions` | `/permissions` | Permission grants |
| `routers_audit` | `/audit` | Audit log access |
| `routers_notifications`, `routers_websocket` | `/notifications` | Notifications (REST + WebSocket) |
| `routers_jobs` | `/jobs` | Async job status/download |
| `routers_metrics` | `/metrics` | Prometheus metrics |
| `routers_admin`, `routers_adminops`, `routers_diagnostics` | `/admin`, `/adminops`, `/diagnostics` | Admin, operations, diagnostics |
| `routers_help`, `routers_feedback` | `/help`, `/feedback` | In-app help, feedback |
| `control/*` | `/control/api` | Control Panel: database, backups, maintenance, logs, monitoring, rate limits |
| … | | and a few more |

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Backend API | FastAPI / Starlette | 0.136 / 1.3 |
| Validation | Pydantic | 2.12 |
| ORM | SQLAlchemy | 2.0 |
| Migrations | Alembic | 1.17 |
| Runtime | Python | 3.13 |
| Database (dev / Lite) | SQLite | 3.x |
| Database (prod / QNAP) | PostgreSQL | 16 |
| Cache | Redis (Docker stack) | — |
| Frontend | React + Vite | 19 + 7 |
| Language | TypeScript | 5.9 (strict) |
| i18n | i18next / react-i18next | 25 / 16 |
| Charts | Recharts | 3.x |
| Styling | TailwindCSS | 3.4 |
| Backend tests | pytest | 9.x |
| Frontend tests | Vitest | 4.1 |
| E2E tests | Playwright | 1.48 |
| Containers | Docker Compose | v2 |
| Windows packaging | PyInstaller (onedir) + Inno Setup | 6.x |
| Mobile | Capacitor (AGP 9 / Gradle 9) | 7.x |
| Monitoring | Prometheus + Grafana + Loki | — |

---

← [[Home]] | Next: [[Data-Model]] →
