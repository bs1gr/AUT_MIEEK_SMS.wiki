# Deployment Modes

← [[Reporting-and-Export]] | Next: [[Internationalisation]] →

---

## Deployment Profiles

SMS runs in several configurations. All of them share **identical business logic**: the same FastAPI backend, grading engine, and analytics service.

| Profile | Entry Point | Database | External Port | Target User |
|---|---|---|---|---|
| **Native Development** | `NATIVE.ps1 -Start` | SQLite | 8000 + 5173 | Developer / tester |
| **Docker Production** | `DOCKER.ps1 -Start` | SQLite volume (default) or PostgreSQL 16 | 8080 | Campus server |
| **Native Lite** | `SMS_Lite\SMS_Lite.exe` | Shared QNAP PostgreSQL, or local SQLite | 8000 | Individual teacher PC |
| **QNAP NAS** | `docker-compose.qnap.postgres-only.yml` | PostgreSQL 16 | 5432 (LAN) | Shared database for all installs |
| **Android** | `SMS_Android_<version>.apk` | — (client of any of the above) | — | Phone / tablet |

Only two scripts start the app on a developer machine: `NATIVE.ps1` for development and `DOCKER.ps1` for production.

---

## Native Development Mode

```powershell
.\infra\scripts\dev\NATIVE.ps1 -Setup      # Install dependencies (first time)
.\infra\scripts\dev\NATIVE.ps1 -Start      # Backend + frontend with hot-reload
.\infra\scripts\dev\NATIVE.ps1 -Backend    # Backend only (FastAPI :8000)
.\infra\scripts\dev\NATIVE.ps1 -Frontend   # Frontend only (Vite :5173)
.\infra\scripts\dev\NATIVE.ps1 -Stop       # Stop all processes
.\infra\scripts\dev\NATIVE.ps1 -Status     # Show what's running
.\infra\scripts\dev\NATIVE.ps1 -Clean      # Remove build caches (-DeepClean for everything, -DryRun to preview)
```

**Requirements**: Python 3.13 · Node.js 22 · PowerShell 7+

Hot-reload is active on both ends: uvicorn `--reload` for the backend (disable with `-NoReload`) and Vite HMR for the frontend.

---

## Docker Production Mode

```powershell
.\infra\scripts\dev\DOCKER.ps1 -Install          # First-time install (+ desktop shortcut)
.\infra\scripts\dev\DOCKER.ps1 -Start            # Start (auto-build if needed)
.\infra\scripts\dev\DOCKER.ps1 -Stop             # Stop cleanly
.\infra\scripts\dev\DOCKER.ps1 -Restart          # Restart containers
.\infra\scripts\dev\DOCKER.ps1 -Update           # Fast update (cached)
.\infra\scripts\dev\DOCKER.ps1 -UpdateClean      # Clean rebuild
.\infra\scripts\dev\DOCKER.ps1 -Status           # Health check
.\infra\scripts\dev\DOCKER.ps1 -Backup           # Manual backup
.\infra\scripts\dev\DOCKER.ps1 -Logs             # Tail backend logs
.\infra\scripts\dev\DOCKER.ps1 -WithMonitoring   # Start with Prometheus/Grafana/Loki
.\infra\scripts\dev\DOCKER.ps1 -Prune            # Remove unused images (-PruneAll for everything)
```

**Requirements**: Windows 10/11 · Docker Desktop

### Compose Files (`infra/docker/compose/`)

| File | Purpose |
|---|---|
| `docker-compose.yml` | Base stack: `backend`, `frontend` (nginx serving the SPA and proxying the API, published on **8080**), `redis` |
| `docker-compose.prod.yml` | Production overlay: adds a `postgres:16-alpine` service |
| `docker-compose.monitoring.yml` | Optional observability stack |
| `docker-compose.qnap*.yml` | QNAP NAS variants (see below) |

The database is chosen with `DATABASE_ENGINE`. The default is `sqlite`, stored on the `sms_data` volume. With `postgresql`, the backend uses the bundled container or a remote host (`POSTGRES_HOST`, e.g. the QNAP). If `DATABASE_URL` is left empty, the backend builds a safely URL-encoded connection string from the `POSTGRES_*` variables.

Health probe:
```json
GET http://localhost:8080/health → 200 OK
{"status": "healthy", "database": "connected", "version": "<!-- wiki-sync:version-bare -->1.18.62<!-- /wiki-sync:version-bare -->"}
```

---

## Native Lite Edition (Standalone Windows)

The Lite edition packages the **entire stack** into a folder that needs no Docker, Python, or Node.js:

```
SMS_Lite\                (onedir PyInstaller build, ~150 MB on disk)
 ├── SMS_Lite.exe        launcher
 └── _internal\          CPython 3.13, FastAPI + uvicorn + backend packages,
                         pre-built React bundle, DejaVuSans fonts (Greek PDFs)
```

It is built with **PyInstaller** from `src/backend/lite_simple_entrypoint.py`. Since v1.18.39 the build is **onedir** (a folder) instead of a single self-extracting EXE. The switch removed the per-launch unpacking into a temp directory and made startup faster. The canonical build output is `infra/installer/windows/dist/SMS_Lite`.

### Database Selection

The installer's database page offers two options:

- **QNAP PostgreSQL** (recommended). Credentials are saved to `%LOCALAPPDATA%\SMS_Native_Lite_Simple\local-secrets\`, the only location the Lite EXE reads (fixed in v1.18.41).
- **Local SQLite** — for standalone use, or when the QNAP is unavailable.

At startup Lite probes the QNAP server with a 5-second connect timeout. If it cannot reach it, Lite falls back to local SQLite and writes the reason to `debug.log`, instead of failing on every request. A database outage during normal use returns a distinct `503 DATABASE_UNAVAILABLE` error, shown to users as a translated "database unavailable" message.

### Startup and Shutdown

1. Claims TCP port 8000 (reclaims it if a previous session left it occupied)
2. Runs Alembic migrations, and falls back to `Base.metadata.create_all()` only if Alembic cannot run in the frozen-EXE context
3. Opens the default browser at `http://localhost:8000`
4. Shuts down **30 seconds after logout**, or after **30 minutes** with no API traffic

In v1.18.46, shutdown cleanup was restricted to the temporary directories of onefile builds. Before that it deleted the installed `_internal` folder, so Lite worked on the first launch and never started again.

Default login: `admin@sms-lite.app` / `AdminPassword123!` (change immediately).

### Network Access and Authentication

Lite listens on all interfaces (`0.0.0.0:8000`), so other PCs and the Android app can use it over the LAN. Since **v1.18.47** it runs with `AUTH_MODE=strict`: every API call needs a login, from any machine. Before that it required no login at all, so **upgrade older Lite installations**. The `/api/v1/lite/*-shutdown` endpoints (called on logout) accept requests only from the Lite PC itself.

---

## Installer and Release Pipeline

```
INSTALLER_BUILDER.ps1 (local)          On git tag push (v1.x.x):
  ├── PyInstaller → SMS_Lite\            release-on-tag.yml
  ├── npm build → dist/                    ├── create GitHub Release page
  ├── Inno Setup → SMS_Installer_*.exe     ├── dispatch release-installer-with-sha.yml
  ├── Authenticode sign (AUT MIEEK)        └── dispatch release-android-apk.yml
  └── Smoke test: launch + HTTP 200       release-asset-sanitizer.yml → installer + APK only
                                          wiki-sync.yml → updates this wiki
```

See [[CI-CD-Pipeline]] for the full chain and [[Release-History]] for verifying a download.

---

## QNAP NAS

For shared campus use, a QNAP NAS (ARMv7) hosts the **central PostgreSQL database**. Every Lite and Docker installation can connect to it, so all teachers work on the same data.

| Compose file | Purpose |
|---|---|
| `docker-compose.qnap.postgres-only.yml` | PostgreSQL only (the recommended, hardened path) |
| `docker-compose.qnap.arm32v7.yml` | ARMv7 image variants |
| `docker-compose.qnap.yml` | Full stack on the NAS (backend + frontend + database) |

Fresh installs default to the QNAP PostgreSQL profile, and local SQLite is an explicit fallback (v1.18.16). Setup helpers are `infra/scripts/dev/setup_lite_qnap.ps1` and `setup_lite_qnap_remote.ps1`.

Full guide: `docs/deployment/QNAP_DEPLOYMENT_GUIDE_COMPLETE.md`

---

## Android APK

The Android client wraps the existing React SPA with **Capacitor 7**:

- `androidScheme: 'https'` gives the WebView a secure context
- **HashRouter** handles client-side navigation inside the WebView
- The first-launch **server selector** offers Tailscale (remote) or LAN, and the address can be changed later
- Settings and sign-in are stored with **Capacitor Preferences** (Android's persistent storage), so they survive the system clearing WebView storage under memory pressure (v1.18.42)
- The login form reads values through DOM refs and `onInput`, because Android WebView autofill bypasses React `onChange`

```
SMS_Android_<!-- wiki-sync:version-bare -->1.18.62<!-- /wiki-sync:version-bare -->.apk — <!-- wiki-sync:apk-size -->4.0 MB<!-- /wiki-sync:apk-size -->, signed
versionCode <!-- wiki-sync:android-version-code -->118062<!-- /wiki-sync:android-version-code -->, versionName <!-- wiki-sync:version-bare -->1.18.62<!-- /wiki-sync:version-bare -->
```

The release workflow stamps the version into `android/app/build.gradle` and checks it (`versionCode = major×100000 + minor×1000 + patch`). The APK talks to the same FastAPI backend as every other client, with no mobile-specific endpoints, so it has full feature parity.

---

## Monitoring Stack (Docker-only)

An optional observability stack ships with the project:

```
monitoring/
├── prometheus/      Scrape config + alert_rules.yml
├── alertmanager/    Alert routing
├── grafana/         Pre-built dashboards
├── loki/            Log aggregation
└── promtail/        Log shipping
```

Enable it with:
```powershell
.\infra\scripts\dev\DOCKER.ps1 -WithMonitoring   # -StopMonitoring to stop it again
```

The backend exposes a Prometheus-format `/metrics` endpoint.

---

← [[Reporting-and-Export]] | Next: [[Internationalisation]] →
