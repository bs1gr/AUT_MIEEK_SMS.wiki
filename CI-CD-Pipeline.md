# CI/CD Pipeline

← [[Quality-Assurance]] | Next: [[Security]] →

---

## Overview

The project uses **37 GitHub Actions workflows** in `.github/workflows/`, plus 4 retired ones kept in `.github/workflows/archive/`. They cover code quality, testing, security scanning, release publishing, wiki sync, and scheduled maintenance.

---

## Workflow Inventory

| Category | Workflow | Trigger | Purpose |
|---|---|---|---|
| **Core CI** | `ci-cd-pipeline.yml` | push / PR / manual | Version gate, lint, tests, build, security scans |
| **Core CI** | `e2e-tests.yml` | push / PR / manual | Playwright against a live backend |
| **Core CI** | `commit-ready.yml`, `commit-ready-smoke.yml`, `commit-ready-cleanup-smoke.yml` | PR / manual / reusable | `COMMIT_READY` gate and its smoke tests |
| **Core CI** | `native-setup-smoke.yml`, `native-deepclean-safety.yml` | PR | `NATIVE.ps1` setup and DeepClean safety |
| **Release** | `release-on-tag.yml` | tag `v1.*.*` | Create the release page, dispatch the installer and APK builds |
| **Release** | `release-installer-with-sha.yml` | dispatched | Build, sign, verify, and upload the Windows installer |
| **Release** | `release-android-apk.yml` | dispatched | Build, sign, and upload the Android APK |
| **Release** | `release-asset-sanitizer.yml` | release / schedule / workflow_run | Enforce the installer + APK asset allowlist |
| **Release** | `wiki-sync.yml` | after release / daily / manual | Update this wiki's release facts |
| **Release** | `installer.yml`, `sync-installer-artifact.yml`, `archive-legacy-releases.yml` | manual | Standalone installer build, artifact sync, archiving old releases |
| **Security** | `codeql.yml` | PR / schedule / manual | SAST (does **not** run on direct pushes to `main`; dispatch it manually to confirm a fix) |
| **Security** | `trivy-scan.yml` | schedule / manual | Container CVE scan |
| **Security** | `dependency-review.yml` | PR | Dependency diff review |
| **Security** | `upload-sarif.yml`, `fetch-code-scanning-sarif.yml` | manual | SARIF upload / download |
| **Deps** | `backend-deps.yml`, `frontend-deps.yml` | schedule / PR / manual | Dependency audits |
| **Deps** | `dependabot-auto.yml`, `dependabot-pr-helper.yml` | Dependabot PRs | Approve and label Dependabot updates |
| **Load** | `load-testing.yml` | PR / manual | Load scenarios |
| **Docker** | `docker-publish.yml` | manual | Build and push images |
| **Hygiene** | `pr-hygiene.yml`, `labeler.yml`, `operator-approval.yml`, `stale.yml` | PR / schedule | PR checks, labels, operator-script approval, stale issues |
| **Maintenance** | `orchestrated-maintenance.yml`, `codebase-cleanup.yml`, `docs-organization.yml`, `cleanup-deployments.yml` | schedule / manual | Coordinated cleanup and documentation checks |
| **Admin** | `apply-branch-protection.yml`, `reset-workflows.yml`, `scheduled-production-health-check.yml` | manual | One-off administrative tasks |

---

## Core CI Pipeline (`ci-cd-pipeline.yml`)

Runs on every push and pull request. Job graph:

```
version-verification + workflow-version-policy
   │
   ├── lint-backend      ruff · mypy (0 errors)
   ├── lint-frontend     ESLint · tsc
   ├── security-scan-backend / security-scan-frontend
   └── cleanup-and-docs
          │
lint ─► secret-scan (Gitleaks)
lint-backend  ─► test-backend    pytest with a postgres:16-alpine service
lint-frontend ─► test-frontend   vitest --run (includes EN/EL translation parity)
          │
          ▼
     smoke-tests (server start-up)
          ├── run-e2e-tests   (conditional on changed paths)
          ├── run-load-tests  (conditional)
          └── build-frontend ─► build-docker-images ─► security-scan-docker
                                                        │
                                          consolidate-sarif-reports
```

CI runs the backend suite with plain `pytest`, because CI is exempt from the local batch rule. The job's PostgreSQL service lets the backup/restore round-trip tests run against a real database; locally, those tests are skipped unless `SMS_TEST_POSTGRES_URL` is set. A failure in any lint or test job blocks the merge.

---

## Pre-commit Gate (`COMMIT_READY.ps1`)

The local gate mirrors CI and catches problems before they reach GitHub:

```powershell
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick      # 2–3 min minimum gate
.\infra\scripts\ops\COMMIT_READY.ps1 -Standard   # 5–8 min (+ backend tests)
.\infra\scripts\ops\COMMIT_READY.ps1 -Full       # 15–20 min (+ frontend + E2E subset)

# With a state snapshot artifact:
.\infra\scripts\ops\COMMIT_READY.ps1 -Quick -Snapshot
```

**Quick mode checks:**

| Check | Tool |
|---|---|
| Python linting | ruff check --fix |
| Type checking | mypy (0 errors) |
| TypeScript linting | ESLint --fix (duplicate-key rule enforced across all locale files) |
| TypeScript compilation | tsc --noEmit |
| Translation parity | EN/EL key comparison |
| Version consistency | `VERSION` ↔ `package.json` ↔ backend ↔ Android `build.gradle` |
| Installer input validation | No ignored / local-only Inno Setup source files |

The pre-commit hook accepts a commit only when a checkpoint exists that is bound to the **exact staged content** and was written after a *passing* `COMMIT_READY` run. Before v1.18.43 the checkpoint's mere existence was enough. `git commit --no-verify` is not used.

---

## Release Chain (Tag-Triggered)

Pushing a `v1.x.x` tag starts the chain:

```
git push origin v1.18.46
         │
         ▼
release-on-tag.yml
  ├── Gate: VERIFY_VERSION.ps1 (version consistency, fail-fast)
  ├── Gate: tag format v1.x.x, default-branch lineage only
  ├── Create/update the GitHub Release page
  ├── dispatch ─► release-installer-with-sha.yml (Windows)
  │                 build SMS_Lite (onedir) + SPA → Inno Setup → Authenticode sign
  │                 → verify signature + payload size → upload SMS_Installer_<v>.exe
  └── dispatch ─► release-android-apk.yml (Ubuntu)
                    version gate → Gradle assembleRelease → sign → upload SMS_Android_<v>.apk
         │
         ▼ (on success)
wiki-sync.yml ─► updates version, dates, asset sizes, and release notes in this wiki
release-asset-sanitizer.yml ─► removes any asset that is not the installer or the APK
```

The documented local path is `RELEASE_READY.ps1 -ReleaseVersion "X.X.X" -TagRelease`. It runs `COMMIT_READY`, the batch tests, the installer build and signing, and the release docs, then tags. It stops if the release commit fails, so a blocked commit can never become a published tag (fixed in v1.18.43).

### Wiki Sync

`wiki-sync.yml` runs `infra/scripts/release/sync_wiki.py`. The script rewrites only content between invisible HTML-comment marker pairs of the form `<!-- wiki-sync:KEY -->…<!-- /wiki-sync:KEY -->` (keys: `version`, `version-bare`, `release-date`, `installer-size`, `apk-size`, `android-version-code`, `recent-releases`), and adds one milestone row per new release to [[Release-History]]. All other wiki prose is hand-maintained and never overwritten. The job runs after `release-on-tag.yml` succeeds, and again **daily**, to pick up installer/APK sizes once the assets are uploaded. When nothing changed it makes no commit. To re-sync a specific release, dispatch it manually with a tag.

---

## Version Format Enforcement

Every version must match `^v1\.\d+\.\d+$`. CI, the pre-commit hooks, `COMMIT_READY`, and the release workflows all enforce it. `VERIFY_VERSION.ps1` also checks that every file carrying the version agrees before a release is allowed.

---

← [[Quality-Assurance]] | Next: [[Security]] →
