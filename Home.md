# Student Management System — Wiki

**Version**: v1.18.38 &nbsp;|&nbsp; **Status**: Production Ready &nbsp;|&nbsp; **Institution**: ΜΙΕΕΚ, Limassol, Cyprus

[![CI/CD Pipeline](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/ci-cd-pipeline.yml/badge.svg?branch=main)](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/ci-cd-pipeline.yml)
[![CodeQL](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/bs1gr/AUT_MIEEK_SMS/actions/workflows/codeql.yml)
[![Release](https://img.shields.io/github/v/release/bs1gr/AUT_MIEEK_SMS?sort=semver)](https://github.com/bs1gr/AUT_MIEEK_SMS/releases)
---
<img width="454" height="454" alt="AUT_Logo" src="https://github.com/user-attachments/assets/bf6788ca-939c-46d3-b0f0-f1cf1e764802" />

## What Is SMS?

SMS is a **bilingual (English/Greek) academic administration platform** built for post-secondary technical education. It manages the full student lifecycle: enrolment, grading, attendance, analytics, and reporting — across four deployment modes from a teacher's Windows laptop to a campus NAS.

```
2,935 automated tests passing  ·  914 backend  ·  1,939 frontend  ·  82 E2E
38 GitHub Actions workflows    ·  0 open security alerts (Dependabot + CodeQL)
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
| PDF/Excel/CSV export, custom reports | [[Reporting-and-Export]] |
| Native, Docker, Lite EXE, Android APK | [[Deployment-Modes]] |
| EN/EL translation enforcement | [[Internationalisation]] |
| Test suite, evidence, batch runner | [[Quality-Assurance]] |
| 38 workflows, pre-commit gate | [[CI-CD-Pipeline]] |
| Auth, input validation, CVE policy | [[Security]] |
| Release milestones, version table | [[Release-History]] |

---

## Technology Stack at a Glance

| Layer | Technology |
|---|---|
| Backend API | FastAPI 0.115 · Python 3.13 |
| ORM / Migrations | SQLAlchemy 2 · Alembic |
| Database | SQLite (dev/Lite) · PostgreSQL 16 (Docker/QNAP) |
| Frontend | React 18 · Vite 7 · TypeScript 5 (strict) |
| i18n | react-i18next 14 (EN + EL) |
| Charts | Recharts 2 |
| Tests | pytest 8 · Vitest 4 · Playwright 1.48 |
| Packaging | Inno Setup 6 · PyInstaller · Capacitor 6 (Android) |
| CI/CD | GitHub Actions (38 workflows) |
| Monitoring | Prometheus · Grafana · Loki (Docker-only) |

---

## Key Metrics (v1.18.38)

| Metric | Value |
|---|---|
| Backend tests | 914 |
| Frontend tests | 1,939 |
| E2E tests | 82 |
| Total automated tests | **2,935** |
| Type-checked backend files | 191 (0 mypy errors) |
| API route modules | 42 |
| Service classes | 38 |
| ORM models | 15 |
| CI/CD workflows | 38 |
| Open security alerts | **0** |
| Published releases | 38 |
| Installer size (v1.18.38) | 93 MB (signed) |
| Android APK size | ~3.3 MB (signed) |

---

## Getting Started

### End Users (Windows)

1. Download the latest installer from [GitHub Releases](https://github.com/bs1gr/AUT_MIEEK_SMS/releases/latest)
2. Right-click → **Run as Administrator**
3. Choose edition:
   - **Lite** (`SMS_Lite.exe`) — standalone, no Docker needed
   - **Docker** — full production stack
4. Default login: `admin@example.com` / `YourSecurePassword123!` *(change immediately)*

### Android (Capacitor APK)

1. Download `SMS_Android_<version>.apk` from [GitHub Releases](https://github.com/bs1gr/AUT_MIEEK_SMS/releases/latest)
2. Enable **Install unknown apps** on your Android device
3. Tap the APK to install
4. On first launch, select your server: **Tailscale** (remote) or **LAN** (local network)

### Developers

```powershell
# One-time setup
.\infra\scripts\dev\NATIVE.ps1 -Setup

# Start dev server (FastAPI :8000 + Vite :5173)
.\infra\scripts\dev\NATIVE.ps1 -Start

# Run tests safely
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1

# Pre-commit gate
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick
```

See [[Deployment-Modes]] for the full comparison of all four deployment profiles.

---

*This wiki was generated from the project's [technical monograph](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/docs/ACADEMIC_PRESENTATION.md) (June 2026).*
