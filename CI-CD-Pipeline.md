# CI/CD Pipeline

← [[Quality-Assurance]] | Next: [[Security]] →

---

## Overview

The project uses **38 GitHub Actions workflows** covering everything from code quality to release publishing and scheduled maintenance.

---

## Workflow Inventory

| Category | Workflow File | Trigger | Purpose |
|---|---|---|---|
| **Core CI** | `ci-cd-pipeline.yml` | push / PR | Full build, lint, test, type-check |
| **Release** | `release-on-tag.yml` | tag `v*` | Create GitHub Release page |
| **Release** | `release-installer-with-sha.yml` | tag `v*` | Build, sign, upload installer + SHA256 |
| **Release** | `release-asset-sanitizer.yml` | scheduled / tag | Enforce installer-only asset policy |
| **Security** | `codeql.yml` | push / schedule | SAST analysis |
| **Security** | `trivy-scan.yml` | push / manual | Container CVE scan |
| **Security** | `dependency-review.yml` | PR | Dependency diff review |
| **Security** | `upload-sarif.yml` | after CodeQL | Upload SARIF to GitHub Security |
| **E2E** | `e2e-tests.yml` | push / PR | Playwright tests vs live API |
| **Load** | `load-testing.yml` | manual | k6 load scenarios |
| **Docker** | `docker-publish.yml` | tag / manual | Build + push to GHCR |
| **Deploy** | `deploy.yml` | reusable | Deployment to environment |
| **Installer** | `installer.yml` | PR / manual | Standalone installer build check |
| **Maintenance** | `maintenance-consolidated.yml` | scheduled | Stale PR management, cleanup |
| **Maintenance** | `orchestrated-maintenance.yml` | scheduled | Coordinated multi-step maintenance |
| **Deps** | `backend-deps.yml` | schedule | Backend dependency audit |
| **Deps** | `frontend-deps.yml` | schedule | Frontend dependency audit |
| **Docs** | `docs-organization.yml` | push | Documentation link check |
| … and 20 more | | | |

---

## Core CI Pipeline (`ci-cd-pipeline.yml`)

Runs on every push and PR. Stages (approximate sequence):

```
1. Lint & Type Check
   ├── python -m ruff check src/backend/
   ├── python -m mypy src/backend/ (0 errors required)
   ├── npm run lint (ESLint — no silent failures)
   └── npm run tsc (TypeScript compilation)

2. Translation Integrity
   └── Vitest: EN/EL key parity check

3. Version Consistency
   └── VERSION file matches package.json and main.py

4. Backend Tests
   └── pytest (batch runner, 21 batches)

5. Frontend Tests
   └── vitest --run (1,939 tests)

6. Build Artifacts
   ├── npm run build (React SPA)
   └── docker build (validate Dockerfiles compile)

7. E2E Tests (on main / scheduled)
   └── Playwright (82 tests vs live FastAPI)
```

Any stage failure blocks the merge.

---

## Pre-commit Gate (`COMMIT_READY.ps1`)

The local pre-commit gate mirrors CI and catches issues before they reach GitHub:

```powershell
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick      # 2–3 min
.\infra\scripts\ops\COMMIT_READY.ps1 -Standard   # 5–8 min (+ full backend tests)
.\infra\scripts\ops\COMMIT_READY.ps1 -Full        # 15–20 min (+ frontend + E2E subset)

# With a state snapshot artifact:
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick -Snapshot
```

**Quick mode checks:**

| Check | Tool |
|---|---|
| Python linting | ruff check --fix |
| Type checking | mypy (0 errors in 191 files) |
| TypeScript linting | eslint --fix |
| TypeScript compilation | tsc --noEmit |
| Translation parity | EN/EL key comparison |
| Version consistency | VERSION ↔ package.json ↔ main.py |
| Installer input validation | No ignored / local-only Inno Setup source files |

Bypassing with `--no-verify` is blocked by CI. Every release commit includes a `COMMIT_READY -Quick -Snapshot` evidence artifact.

---

## Release Workflow (Tag-Triggered)

Pushing a git tag `v1.x.x` triggers a three-workflow chain:

```
git push origin v1.18.31
         │
         ▼
release-on-tag.yml
  ├── Validate: tag format v1.x.x
  ├── Validate: correct release lineage (no re-dispatch of old tags)
  └── Create GitHub Release page with body from GITHUB_RELEASE_vX.md

         │ (on success)
         ▼
release-installer-with-sha.yml
  ├── Build SMS_Lite.exe (PyInstaller)
  ├── Build React SPA (npm)
  ├── Compile installer (Inno Setup)
  ├── Sign with Authenticode (AUT MIEEK certificate)
  ├── Verify signature (Get-AuthenticodeSignature)
  ├── Generate SHA256 sidecar
  └── Upload EXE + SHA256 to release assets

         │
         ▼
release-asset-sanitizer.yml
  └── Remove any non-installer assets
      (enforces installer-only policy)
```

---

## Version Format Enforcement

All version numbers must match the strict format `^v1\.\d+\.\d+$`. The CI enforces this via a regex gate. Pre-commit hooks additionally check that `VERSION`, `package.json`, and `main.py` all agree on the same version string before a commit is accepted.

---

← [[Quality-Assurance]] | Next: [[Security]] →
