# Architecture

← [[Home]] | Next: [[Data-Model]] →

---

## High-Level Overview

SMS is a classic three-tier web application with an additional mobile client:

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Tier                             │
│                                                                 │
│   Browser (React SPA)           Android APK (Capacitor)        │
│   ┌──────────────────┐          ┌──────────────────────┐       │
│   │  React 18 + Vite │          │  Capacitor WebView   │       │
│   │  TypeScript SPA  │          │  same React bundle   │       │
│   │  react-i18next   │          │  + native plugins    │       │
│   └────────┬─────────┘          └──────────┬───────────┘       │
└────────────┼──────────────────────────────-┼───────────────────┘
             │ HTTPS / REST / WebSocket       │
┌────────────▼───────────────────────────────▼───────────────────┐
│                       API Tier (FastAPI)                        │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │               FastAPI Application                         │  │
│  │  ┌───────────┐  ┌──────────┐  ┌─────────────────────┐   │  │
│  │  │  Routers  │  │ Schemas  │  │     Middleware       │   │  │
│  │  │ (42 mods) │  │(Pydantic)│  │  RBAC / RateLimit   │   │  │
│  │  └─────┬─────┘  └──────────┘  │  CORS / JWT         │   │  │
│  │        │                      │  Audit Logging      │   │  │
│  │  ┌─────▼───────────────────┐  └─────────────────────┘   │  │
│  │  │     Services Layer      │                             │  │
│  │  │  GradeService           │                             │  │
│  │  │  AnalyticsService       │                             │  │
│  │  │  PredictiveAnalytics    │                             │  │
│  │  │  AttendanceService      │                             │  │
│  │  │  ExportService          │                             │  │
│  │  │  (38 service classes)   │                             │  │
│  │  └─────┬───────────────────┘                             │  │
│  └────────┼────────────────────────────────────────────────-┘  │
└───────────┼─────────────────────────────────────────────────── ┘
            │ SQLAlchemy ORM
┌───────────▼───────────────────────────────────────────────────-┐
│                     Persistence Tier                            │
│                                                                 │
│   SQLite (dev / Lite Edition)    PostgreSQL 16 (Docker / QNAP) │
│   NullPool (no locking issues)   pool_size=20, max_overflow=10  │
└─────────────────────────────────────────────────────────────── ┘
```

---

## Repository Structure

```
student-management-system/
├── src/
│   ├── backend/                 # FastAPI · SQLAlchemy · Alembic
│   │   ├── main.py              # App factory, router registration
│   │   ├── models.py            # 15 ORM models
│   │   ├── lifespan.py          # Async startup/shutdown
│   │   ├── routers/             # 42 route modules
│   │   ├── services/            # 38 service classes
│   │   ├── schemas/             # Pydantic v2 request/response
│   │   ├── alembic/             # Version-controlled migrations
│   │   └── tests/               # 914 pytest tests
│   └── frontend/                # React + Vite + TypeScript
│       └── src/
│           ├── features/        # 13 feature domains (feature-sliced)
│           ├── components/      # Shared atomic components
│           └── i18n/locales/    # en/ and el/ translation namespaces
├── infra/
│   ├── docker/                  # Docker Compose files
│   ├── installer/               # Inno Setup script + build scripts
│   └── scripts/                 # PowerShell automation
│       ├── dev/                 # NATIVE.ps1, DOCKER.ps1
│       ├── ops/                 # COMMIT_READY.ps1
│       ├── testing/             # RUN_TESTS_BATCH.ps1
│       └── release/             # RELEASE_READY.ps1, INSTALLER_BUILDER.ps1
├── .github/workflows/           # 38 GitHub Actions workflows
├── monitoring/                  # Grafana · Prometheus · Loki config
└── docs/                        # 100+ documentation files
```

---

## Layered Request Flow

Every authenticated API call traverses these layers in order:

```
HTTP Request
    │
    ▼  CORS Middleware          (origin whitelist)
    │
    ▼  Rate Limiter             (slowapi · per-IP · configurable per endpoint class)
    │
    ▼  JWT Verification         (PyJWT 2.13 · HS256 dev / RS256 prod)
    │
    ▼  RBAC Decorator           (@require_permission("grades:edit"))
    │
    ▼  Pydantic Validation      (request body / query params)
    │
    ▼  Service Layer            (business logic · DB via SQLAlchemy)
    │
    ▼  Audit Logger             (every mutation → AuditLog row)
    │
    ▼  Pydantic Response        (output serialisation · field exclusion)
    │
    ▼  HTTP Response
```

---

## Frontend Architecture: Feature-Sliced Design

The React frontend is organised into 13 self-contained feature domains. Each domain owns its components, hooks, types, and tests:

| Feature Domain | Description |
|---|---|
| `students` | Student profile CRUD, search, bulk import |
| `courses` | Course management, evaluation rule editor |
| `grading` | Grade entry form, breakdown modal, offline queue |
| `attendance` | Enhanced calendar, bulk mark, offline queue |
| `analytics` | Dashboard charts, cards, trend display |
| `dashboard` | Custom dashboard builder, drill-down, predictive panel |
| `custom-reports` | Report builder wizard, template browser |
| `advanced-search` | Query builder, faceted navigation, search history |
| `export-admin` | Export scheduler, job list |
| `admin` | Permission management page |
| `calendar` | Academic calendar view |
| `importExport` | Bulk CSV import/export dialog |
| `notifications` | Real-time notification bell and dropdown |

---

## Backend Router Modules (42 modules)

| Router | Prefix | Purpose |
|---|---|---|
| `routers_students` | `/students` | Student CRUD, search, import |
| `routers_courses` | `/courses` | Course management |
| `routers_grades` | `/grades` | Grade CRUD, analytics |
| `routers_attendance` | `/attendance` | Attendance records |
| `routers_analytics` | `/analytics` | Final grades, dashboards, export |
| `routers_custom_reports` | `/reports` | Report builder, templates |
| `routers_dashboards` | `/dashboards` | Custom dashboard CRUD |
| `routers_auth` | `/auth` | Login, token refresh |
| `routers_rbac` | `/rbac` | Role management |
| `routers_permissions` | `/permissions` | Permission grants |
| `routers_exports` | `/exports` | Bulk export jobs |
| `routers_imports` | `/imports` | Bulk import |
| `routers_audit` | `/audit` | Audit log access |
| `routers_notifications` | `/notifications` | Notification delivery |
| `routers_websocket` | `/ws` | Real-time WebSocket |
| `routers_metrics` | `/metrics` | Prometheus metrics |
| `control/*` | `/control` | Admin control panel |
| … and 25 more | | |

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Backend API | FastAPI | 0.115.x |
| ORM | SQLAlchemy | 2.x |
| Migrations | Alembic | 1.x |
| Runtime | Python | 3.13 |
| Database (dev) | SQLite | 3.x |
| Database (prod) | PostgreSQL | 16 |
| Frontend | React + Vite | 18 + 7.3.5 |
| Language | TypeScript | 5.x (strict) |
| i18n | react-i18next | 14.x |
| Charts | Recharts | 2.x |
| Styling | TailwindCSS | 3.x |
| Backend tests | pytest | 8.x |
| Frontend tests | Vitest | 4.x |
| E2E tests | Playwright | 1.48 |
| Containers | Docker Compose | v2 |
| Windows installer | Inno Setup | 6.x |
| Mobile | Capacitor | 6.x |
| Monitoring | Prometheus + Grafana + Loki | — |

---

← [[Home]] | Next: [[Data-Model]] →
