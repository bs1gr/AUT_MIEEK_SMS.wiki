# Release History

← [[Security]] | Back to: [[Home]] →

---

**Current release: <!-- wiki-sync:version -->v1.18.48<!-- /wiki-sync:version -->** — <!-- wiki-sync:release-date -->24 September 2026<!-- /wiki-sync:release-date -->

> The *Recent Releases* section and new rows in the milestones table are generated automatically from [`CHANGELOG.md`](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/CHANGELOG.md) after every release by the `wiki-sync` workflow. Existing milestone rows can be edited by hand; they are never overwritten.

---

## Recent Releases

<!-- wiki-sync:recent-releases -->
### v1.18.48 — 24 September 2026

- **Features** — Derive is_active from enrollments; end/reactivate from calendar *(courses)*
- **Bug Fixes** — Enforce password_change_required on the server *(security)*
- **Bug Fixes** — Strict auth by default, stop publishing secrets, sandbox env-writing tests *(security)*
- **Bug Fixes** — Honour allow_updates / skip_duplicates in import jobs *(imports)*
- **Bug Fixes** — Run /imports/execute jobs instead of leaving them pending *(imports)*

### v1.18.47 — 24 September 2026

- **Bug Fixes** — Require authentication on SMS_Lite's API *(lite, security)*

### v1.18.46 — 22 September 2026

- **Bug Fixes** — Stop SMS_Lite deleting its own install on shutdown *(lite)*

### v1.18.45 — 21 September 2026

- **Bug Fixes** — Bundle the semester archive router in SMS_Lite and stop masking import errors *(lite)*
- **Bug Fixes** — Confine restore and SPA static paths with realpath+startswith *(security)*
- **Bug Fixes** — Place CodeQL path-injection suppressions on the sink line *(security)*
- **Performance** — Fetch a student's courses with one request, not one per course *(grading)*

### v1.18.44 — 17 September 2026

- **Bug Fixes** — Isolate e2e runs and clear typing gate
- **Bug Fixes** — Real PostgreSQL restore, and E2E tests that can fail *(backup, e2e)*
- **Bug Fixes** — Stop PostgreSQL restore executing backup data as SQL *(backup)*
- **Bug Fixes** — Reliable local E2E specs; remove dead deploy launchers *(e2e, deploy)*

### v1.18.43 — 16 September 2026

- **Features** — Add a Credits panel to the System tab *(system)*
- **Bug Fixes** — Stop a blocked commit from becoming a published tag *(release)*
- **Bug Fixes** — Splat installer-builder arguments as a hashtable *(release)*
- **Bug Fixes** — Bump every version reference the verifier checks *(release)*
- **Bug Fixes** — Four bugs found by a full pre-release smoke test *(lite, android)*
- **Bug Fixes** — Make the commit gate actually gate *(gates)*
- **Bug Fixes** — Write the batch log where the docs say to read it *(testing)*
- **Bug Fixes** — Record why a batch failed, not just that it did *(testing)*
- **Bug Fixes** — Repair release-notes generation *(release)*
- **Bug Fixes** — Rebuild SMS_Lite and the frontend instead of reusing whatever is on disk *(release)*

### v1.18.42 — 15 September 2026

- **Bug Fixes** — Unbreak release builds by dropping the stale Kotlin 1.8.22 pin *(android)*
- **Bug Fixes** — Repair the last three no-op paths in the version-sync chain *(release)*
- **Bug Fixes** — Restore Capacitor Preferences storage, dead since it was added *(android)*
- **Bug Fixes** — Repair version-sync chain broken since the June flatten *(release)*
- **Bug Fixes** — Stop showing raw English toasts to Greek users in attendance calendar *(i18n)*
- **Bug Fixes** — Close 5 findings from workspace security review *(security)*
- **Bug Fixes** — Bump pytest to >=9.0.3, fixes CVE-2025-71176 *(deps)*
- **Bug Fixes** — Remove 128 pre-existing duplicate-key lint errors, widen lint scope *(i18n)*
- **Bug Fixes** — Give /admin/import-export a real click-path, fix ~35 missing i18n keys *(admin)*
- **Bug Fixes** — Wire up dead Email Configuration panel, fix 2 latent bugs *(export-admin)*
- **Bug Fixes** — Stop CHANGELOG.md duplicate version headers; fix DOCKER.ps1 -Update path *(release)*
- **Refactoring** — Extract course schedule logic from CoursesView, add 30 tests *(courses)*
- **Refactoring** — Extract control-API data layer into useControlPanelData *(control-panel)*
- **Refactoring** — Split ExportCenter into focused modules, add 42 tests *(exports)*
- **Refactoring** — Extract grade-entry/offline-sync logic into useGradeEntrySync *(grading)*

### v1.18.41 — 9 September 2026

- **Bug Fixes** — Fix SMS_Lite QNAP credentials wizard writing to the install directory instead of `%LOCALAPPDATA%\SMS_Native_Lite_Simple\local-secrets\`, the only path the frozen exe actually reads *(installer)*
- **Bug Fixes** — Fail fast (5s `connect_timeout`) instead of hanging on the OS TCP timeout when the PostgreSQL host is unreachable, and return a distinct `503 DATABASE_UNAVAILABLE` response instead of a generic 500 *(backend)*
- **Bug Fixes** — `SMS_Lite.exe` now probes QNAP PostgreSQL reachability at startup and falls back to local SQLite (instead of leaving every future request to fail against an unreachable host), logging a clear reachability message directly to `debug.log` *(lite)*
- **Localization** — Add `errors.databaseUnavailable` EN/EL translations, shown distinctly from the generic network-error message when the backend reports a DB connectivity failure *(i18n)*
<!-- /wiki-sync:recent-releases -->

---

## Release Milestones

| Version | Date | Key Milestone |
|---|---|---|
| v1.18.48 | Sep 2026 | Derive is_active from enrollments; end/reactivate from calendar · Enforce password_change_required on the server · Strict auth by default, stop publishing secrets, sandbox env-writing tests |
| v1.18.47 | Sep 2026 | Require authentication on SMS_Lite's API |
| v1.18.46 | Sep 2026 | SMS_Lite no longer deletes its own installation on shutdown (it worked once, then never again) |
| v1.18.45 | Sep 2026 | SMS_Lite semester-archive router bundled · restore/static paths confined (CodeQL) · one request for a student's courses |
| v1.18.44 | Sep 2026 | Real PostgreSQL restore of data-only backups without `psql` · restore can no longer run backup data as SQL · E2E tests that can actually fail |
| v1.18.43 | Sep 2026 | Credits panel in the System tab · commit gate that really gates · SMS_Lite static files / host / version fixes · Android version stamping |
| v1.18.42 | Sep 2026 | Android settings survive storage wipes (Capacitor Preferences) · 5 security fixes · Email Configuration panel reachable · ~120 new tests |
| v1.18.41 | Sep 2026 | Lite QNAP credentials saved where the EXE reads them · fast 503 `DATABASE_UNAVAILABLE` instead of hanging · Lite falls back to SQLite |
| v1.18.40 | Sep 2026 | Single canonical SMS_Lite build path · CI checks the onedir output |
| v1.18.39 | Sep 2026 | SMS_Lite switched to a onedir PyInstaller build · QNAP credentials URL-encoded |
| v1.18.38 | Sep 2026 | Docker VERSION-lookup fix · SMS_Lite.exe crash fix · CodeQL insecure-randomness fix |
| v1.18.37 | Sep 2026 | All 4 oversized components JSX-extracted · router + E2E test coverage · DOCUMENTATION_INDEX rewrite |
| v1.18.36 | Sep 2026 | Semester archive feature · RBAC/Permissions unification · backup-path consolidation |
| v1.18.35 | Aug 2026 | Security hardening (IDOR, stack-trace exposure, unauthenticated control-panel routes) · CI PR-title injection fix |
| v1.18.34 | Jun 2026 | Android layout fix · Tailscale CORS · Greek card overflow resolved |
| v1.18.33 | Jun 2026 | Security hardening (20+ findings) · TDZ fix · Android APK in CI · E2E backdoor removed |
| v1.18.32 | Jun 2026 | CI audit · E2E HashRouter fix · 43 i18n keys |
| v1.18.31 | Jun 2026 | Docker stack restored · Android signed APK · esbuild fix |
| v1.18.30 | Jun 2026 | Checkpoint: 31 releases archived · 25 CVEs resolved |
| v1.18.29 | Jun 2026 | 8 chart types · email delivery · SMTP SSL/TLS · 18 new tests |
| v1.18.28 | Jun 2026 | Email status badge · HMR fix (AuthContext named export) |
| v1.18.26 | Jun 2026 | Directory flatten · 50 CodeQL alerts resolved · CSV header fix |
| v1.18.25 | Jun 2026 | First post-flatten clean release · version gate hardening |
| v1.18.22 | May 2026 | Analytics export RBAC fix · fast-uri security update |
| v1.18.21 | Apr 2026 | Weighted special participation · custom score display |
| v1.18.16 | Mar 2026 | Fresh installs default to the shared QNAP PostgreSQL profile, local SQLite as explicit fallback |
| v1.18.15 | Mar 2026 | Installer SQLite / QNAP database selection |
| v1.18.13 | Mar 2026 | **First official public release** · QNAP postgres-only deployment hardening |
| v1.18.7 | Mar 2026 | Control Panel auto-updater · notification bell · QNAP ARMv7 postgres-only guide |
| v1.18.6 | Mar 2026 | **Analytics Revival** — dashboards, predictive analytics service, risk scoring |
| v1.18.2 | Feb 2026 | Consolidated pre-1.18 history: RBAC Phase 2, async job queue, audit logging |
| v1.18.0 | Feb 2026 | **Initial production release** · semester-based course auto-activation |

---

## Release Assets

Every release publishes exactly two assets:

```
SMS_Installer_<version>.exe   Authenticode-signed Windows installer (Lite + Docker editions)
SMS_Android_<version>.apk     Signed Android APK (Capacitor)
```

No `.sha256` sidecar files are published. Integrity is checked with the **SHA-256 digest GitHub records for each asset**. The release workflows still compute SHA-256 locally, but only to verify the build. The `release-asset-sanitizer.yml` workflow removes any asset that is not on the allowlist, so CI artefacts, source archives, and debug builds cannot be published by accident.

---

## Verifying a Download

Check the Authenticode signature:

```powershell
Get-AuthenticodeSignature .\SMS_Installer_1.18.46.exe
# Status            : Valid
# SignerCertificate : CN=AUT MIEEK, O=AUT MIEEK, L=Limassol, C=CY
```

Compare the file hash with the digest GitHub shows for the asset:

```powershell
$tag = 'v1.18.46'; $file = 'SMS_Installer_1.18.46.exe'
$expected = (gh release view $tag --repo bs1gr/AUT_MIEEK_SMS --json assets |
  ConvertFrom-Json).assets | Where-Object name -eq $file | ForEach-Object { $_.digest -replace '^sha256:' }
$actual = (Get-FileHash .\$file -Algorithm SHA256).Hash.ToLower()
if ($expected -eq $actual) { 'MATCH' } else { 'MISMATCH' }
```

The digest is also visible on the release page, next to each asset.

---

## Versioning Rules

- Format: `v1.MINOR.PATCH` — strictly enforced by pre-commit hooks, `COMMIT_READY`, CI, and the release workflows
- `v2.x.x` and tags without the `v` prefix are rejected
- Historical releases are archived as prereleases on GitHub, and historical tags are immutable (their workflows are never re-dispatched)
- Pushing a tag is the only thing that triggers the release chain (release page → installer + APK → wiki sync)

---

## Documentation per Release

Each release ships with two files in `docs/releases/`, generated by `GENERATE_RELEASE_DOCS.ps1`:

| File | Purpose |
|---|---|
| `RELEASE_NOTES_v<ver>.md` | Internal release notes |
| `GITHUB_RELEASE_v<ver>.md` | Public-facing release body |

[`CHANGELOG.md`](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/CHANGELOG.md) holds the full, commit-level change list for every version.

---

← [[Security]] | Back to: [[Home]] →
