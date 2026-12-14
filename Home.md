# Student Management System — Wiki

**Version**: <!-- wiki-sync:version -->v1.18.88<!-- /wiki-sync:version --> (released <!-- wiki-sync:release-date -->14 December 2026<!-- /wiki-sync:release-date -->) &nbsp;|&nbsp; **Status**: Production Ready &nbsp;|&nbsp; **Institution**: ΜΙΕΕΚ, Limassol, Cyprus

[![CI/CD Pipeline](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/ci-cd-pipeline.yml/badge.svg?branch=main)](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/ci-cd-pipeline.yml)
[![CodeQL](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/bs1gr/AUT_MIEEK_SMS?sort=semver)](https://github.com/bs1gr/AUT_MIEEK_SMS/releases)
---
<img width="454" height="454" alt="AUT_Logo" src="https://github.com/user-attachments/assets/bf6788ca-939c-46d3-b0f0-f1cf1e764802" />

## What Is SMS?

SMS is a **bilingual (English/Greek) academic administration platform** built for Higher Vocational Education and Training. It manages the full student lifecycle: enrolment, grading, attendance, analytics, and reporting — from a teacher's Windows laptop (Lite edition), through a Docker server, to an Android phone, optionally sharing one PostgreSQL database hosted on a campus QNAP NAS.

```
~3,150 automated tests  ·  ~1,120 backend  ·  ~1,940 frontend  ·  88 E2E
37 GitHub Actions workflows  ·  0 open security alerts (Dependabot + CodeQL)
```

---

## Quick Navigation

| Topic | Wiki Page |
|---|---|
| System design, layers, request flow | [[Architecture]] |
| ORM models, indexes, relationships | [[Data-Model]] |
| Weighted grades, GPA, Greek scale | [[Grading-Engine]] |
| Dashboards, trend prediction, risk scoring | [[Analytics-and-Predictive-Modelling]] |
| Roles, permissions, endpoint guards | [[Role-Based-Access-Control]] |
| Attendance tracking, offline queue | [[Attendance-and-Daily-Performance]] |
| PDF/Excel/CSV export, custom reports, backups | [[Reporting-and-Export]] |
| Native, Docker, Lite, QNAP, Android APK | [[Deployment-Modes]] |
| EN/EL translation enforcement | [[Internationalisation]] |
| Test suite, evidence, batch runner | [[Quality-Assurance]] |
| Workflows, pre-commit gate, release chain | [[CI-CD-Pipeline]] |
| Auth, input validation, CVE policy | [[Security]] |
| Release notes, milestones, version table | [[Release-History]] |

---

## Technology Stack at a Glance

| Layer | Technology |
|---|---|
| Backend API | FastAPI 0.136 · Starlette 1.3 · Python 3.13 |
| ORM / Migrations | SQLAlchemy 2.0 · Alembic 1.17 |
| Database | SQLite (dev / Lite fallback) · PostgreSQL 16 (Docker / QNAP) |
| Frontend | React 19 · Vite 7 · TypeScript 5.9 (strict) |
| i18n | i18next 25 · react-i18next 16 (EN + EL) |
| Charts | Recharts 3 |
| Tests | pytest 9 · Vitest 4 · Playwright 1.48 |
| Packaging | Inno Setup 6 · PyInstaller (onedir) · Capacitor 7 (Android) |
| CI/CD | GitHub Actions (37 workflows) |
| Monitoring | Prometheus · Grafana · Loki · Alertmanager (Docker-only) |

---

## Key Metrics

Release facts below are updated automatically after every release by the `wiki-sync` workflow. Code and test counts are maintained by hand and were last checked for v1.18.46.

| Metric | Value |
|---|---|
| Current release | <!-- wiki-sync:version -->v1.18.88<!-- /wiki-sync:version --> |
| Windows installer size | <!-- wiki-sync:installer-size -->84 MB<!-- /wiki-sync:installer-size --> (Authenticode-signed) |
| Android APK size | <!-- wiki-sync:apk-size -->4.5 MB<!-- /wiki-sync:apk-size --> (signed) |
| Backend tests | ~1,120 (1,089 passed + 30 Postgres-only skipped in the last CI run) |
| Frontend tests | ~1,940 (124 test files) |
| E2E tests | 88 (16 Playwright specs) |
| mypy | 0 errors |
| API router modules | 41 |
| Service modules | 42 |
| ORM models | 28 |
| Frontend feature domains | 15 |
| CI/CD workflows | 37 |
| Open security alerts | **0** |
| Published releases | 48 |

---

## Getting Started

### End Users (Windows)

1. Download `SMS_Installer_<version>.exe` from [GitHub Releases](https://github.com/bs1gr/AUT_MIEEK_SMS/releases/latest)
2. Right-click → **Run as Administrator** (the installer is signed by *AUT MIEEK*)
3. Choose edition:
   - **Native Lite** — standalone, no Docker needed. The setup wizard asks whether to connect to the shared **QNAP PostgreSQL** database (recommended) or use a **local SQLite** database
   - **Docker** — full production stack
4. Lite default login: `admin@sms-lite.app` / `AdminPassword123!` — *change it immediately*

### Android (Capacitor APK)

1. Download `SMS_Android_<version>.apk` from [GitHub Releases](https://github.com/bs1gr/AUT_MIEEK_SMS/releases/latest)
2. Enable **Install unknown apps** on your Android device
3. Tap the APK to install
4. On first launch, choose your server (**Tailscale** for remote access, or **LAN**). The server and sign-in are stored in Android's persistent storage, so they survive the system clearing the app's cache (fixed in v1.18.42)

### Developers

```powershell
# One-time setup
.\infra\scripts\dev\NATIVE.ps1 -Setup

# Start dev server (FastAPI :8000 + Vite :5173)
.\infra\scripts\dev\NATIVE.ps1 -Start

# Run tests safely (never run the full pytest suite directly)
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1

# Pre-commit gate
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick
```

See [[Deployment-Modes]] for the full comparison of all deployment profiles.

---

*This wiki was originally generated from the project's [technical monograph](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/docs/ACADEMIC_PRESENTATION.md) (June 2026) and fully re-verified against the code for v1.18.46 (September 2026).*
