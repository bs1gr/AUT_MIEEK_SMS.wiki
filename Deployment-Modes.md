# Deployment Modes

← [[Reporting-and-Export]] | Next: [[Internationalisation]] →

---

## Four Deployment Profiles

SMS runs in four distinct configurations. All four share **identical business logic** — the same FastAPI backend, same grading engine, same analytics service.

| Profile | Entry Point | Database | External Port | Target User |
|---|---|---|---|---|
| **Native Development** | `NATIVE.ps1 -Start` | SQLite | 8000 + 5173 | Developer / tester |
| **Docker Production** | `DOCKER.ps1 -Start` | PostgreSQL | 8080 | Campus server |
| **Lite Edition** | `SMS_Lite.exe` | SQLite | 8000 (auto) | Individual teacher |
| **QNAP NAS** | `DOCKER.ps1` on ARM | PostgreSQL | 8080 | Shared campus NAS |

---

## Native Development Mode

```powershell
.\infra\scripts\dev\NATIVE.ps1 -Setup     # Install dependencies (first time)
.\infra\scripts\dev\NATIVE.ps1 -Start     # Backend + frontend with hot-reload
.\infra\scripts\dev\NATIVE.ps1 -Backend   # Backend only (FastAPI :8000)
.\infra\scripts\dev\NATIVE.ps1 -Frontend  # Frontend only (Vite :5173)
.\infra\scripts\dev\NATIVE.ps1 -Stop      # Stop all processes
.\infra\scripts\dev\NATIVE.ps1 -Status    # Show what's running
```

**Requirements**: Python 3.13 · Node.js 18+ · PowerShell 7+

Hot-reload is active on both ends: uvicorn `--reload` for the backend and Vite HMR for the frontend. The SQLite database is created automatically at `src/backend/sms.db` on first start.

---

## Docker Production Mode

```powershell
.\infra\scripts\dev\DOCKER.ps1 -Start        # Start (auto-build if needed)
.\infra\scripts\dev\DOCKER.ps1 -Stop         # Stop cleanly
.\infra\scripts\dev\DOCKER.ps1 -Update       # Fast update (cached)
.\infra\scripts\dev\DOCKER.ps1 -UpdateClean  # Clean rebuild
.\infra\scripts\dev\DOCKER.ps1 -Status       # Health check
.\infra\scripts\dev\DOCKER.ps1 -Backup       # Manual backup
.\infra\scripts\dev\DOCKER.ps1 -Logs         # Tail backend logs
```

**Requirements**: Windows 10/11 · Docker Desktop

### Docker Compose Stack

```yaml
services:
  backend:
    build: { context: ../../.., dockerfile: infra/docker/Dockerfile.backend }
    environment: [DATABASE_URL=postgresql://..., AUTH_MODE=jwt]
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]

  frontend:
    build: { context: ../../.., dockerfile: infra/docker/Dockerfile.frontend }
    # nginx serves the React SPA on internal port 80

  nginx:
    image: nginx:alpine
    ports: ["8080:80"]   # Single external port
```

Health probe response (smoke test, June 2026):
```json
GET http://localhost:8080/health → 200 OK
{"status": "healthy", "database": "connected", "version": "1.18.31"}
```

---

## Lite Edition (Standalone Windows EXE)

The Lite edition collapses the **entire stack** into a single self-contained Windows executable:

```
SMS_Lite.exe (97 MB)
 ├── CPython 3.13 runtime
 ├── FastAPI + uvicorn + all backend packages
 ├── SQLite database engine
 ├── React production bundle (pre-built)
 └── DejaVuSans fonts (for Greek PDF export)
```

Built with **PyInstaller** from `src/backend/lite_simple_entrypoint.py`.

### Startup Sequence

1. Claims TCP port 8000 (auto-heals if occupied by a previous session)
2. Runs `Base.metadata.create_all()` as a schema bootstrap fallback (Alembic cannot run in frozen EXE context)
3. Opens the default browser to `http://localhost:8000`
4. Registers a logout webhook → triggers a 30-second graceful shutdown

**Requirements**: Windows 10/11 only. No Docker, no Python, no Node.js needed.

### Installer Pipeline

```
INSTALLER_BUILDER.ps1
  │
  ├── PyInstaller → SMS_Lite.exe
  ├── npm build → dist/
  ├── Inno Setup → SMS_Installer_<version>.exe
  ├── Authenticode sign (CN=AUT MIEEK, L=Limassol, C=CY)
  └── Smoke test: launch + HTTP 200 probe

On git tag push (v1.x.x):
  release-on-tag.yml         → Create GitHub Release page
  release-installer-with-sha.yml → Build · sign · upload EXE + SHA256 sidecar
  release-asset-sanitizer.yml    → Enforce installer-only asset policy
```

Verify a downloaded installer:
```powershell
Get-AuthenticodeSignature .\SMS_Installer_1.18.31.exe
# Status: Valid
# SignerCertificate: CN=AUT MIEEK, O=AUT MIEEK, L=Limassol, C=CY
```

---

## QNAP NAS Deployment

For shared campus use, SMS runs on a QNAP NAS (ARMv7 architecture) using the same Docker Compose stack with a PostgreSQL-optimised overlay (`docker-compose.qnap.yml`).

- `statement_timeout=60000` added to connection string to handle slower NAS I/O
- QNAP preflight validation: bind IP, port sanity, writable paths, Docker reachability, PostgreSQL health checks
- Backup operations: gzip validation, `.sha256` checksum output, retention pruning via `QNAP_POSTGRES_BACKUP_KEEP`

Full guide: `docs/deployment/QNAP_DEPLOYMENT_GUIDE_COMPLETE.md`

---

## Android APK

The Android client wraps the existing React SPA via **Capacitor 6**:

- `androidScheme: 'https'` — secure WebView context
- `VITE_API_URL` — configured at build time (Tailscale IP for remote access)
- **HashRouter** for client-side navigation within the WebView
- Login fix: DOM refs + `onInput` handlers bypass Capacitor WebView autofill quirks that ignore HTML5 `required` and React `onChange`

```
app-release.apk — 5.13 MB
Signed: CN=SMS App, OU=MIEEK, O=AUT, L=Nicosia
versionCode: 118031, versionName: 1.18.31
```

The APK connects to the same FastAPI backend as all other clients. No mobile-specific endpoints or logic — full feature parity.

---

## Monitoring Stack (Docker-only)

An optional observability stack ships with the project:

```
monitoring/
├── grafana/         # Pre-built dashboards
├── prometheus/      # Scrape config + alert rules
└── loki/            # Log aggregation
```

Enable with:
```powershell
.\infra\scripts\dev\DOCKER.ps1 -Monitoring
```

The backend exposes a `/metrics` endpoint (Prometheus format) guarded by the `admin:system` permission.

---

← [[Reporting-and-Export]] | Next: [[Internationalisation]] →
