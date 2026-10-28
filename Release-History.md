# Release History

← [[Security]] | Back to: [[Home]] →

---

**Current release: <!-- wiki-sync:version -->v1.18.62<!-- /wiki-sync:version -->** — <!-- wiki-sync:release-date -->28 October 2026<!-- /wiki-sync:release-date -->

> The *Recent Releases* section and new rows in the milestones table are generated automatically from [`CHANGELOG.md`](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/CHANGELOG.md) after every release by the `wiki-sync` workflow. Existing milestone rows can be edited by hand; they are never overwritten.

---

## Recent Releases

<!-- wiki-sync:recent-releases -->
### v1.18.62 — 28 October 2026

- **Features** — Run the frozen Lite as part of the installer smoke test (#328) *(release)*
- **Features** — System-bar strips follow the app chrome; EdgeToEdge.enable in MainActivity (#326) *(android)*
- **Features** — Sign the Lite payload and the uninstaller, harden the release signature gate (#325) *(installer)*
- **Bug Fixes** — Lite runtime check must remove, not blank, the env vars it added (#329) *(release)*
- **Bug Fixes** — Make the PyInstaller exclude list real and prune what Lite needs (#324) *(lite)*

### v1.18.61 — 27 October 2026

- **Bug Fixes** — Exports never downloaded in the APK; blob URL + `<a download>` is dropped by Android's WebView. All 12 export sites now go through `utils/downloadFile.ts`: on native, write to the app cache (@capacitor/filesystem) and open the share sheet (@capacitor/share). Web unchanged. Broken since the APK existed. *(android)*

### v1.18.60 — 27 October 2026

- **Security** — Filelock 3.32.7 -> 4.2.4 (ReadWriteLock/SoftFileLock advisories; also unblocked the pip-audit job) *(deps)*
- **Security** — OpenTelemetry family 1.45.1/0.66b1 in the root pyproject.toml, matching requirements.txt *(deps)*
- **Security** — Vitest and @vitest/* 4.1.11 -> 4.1.12 (mocker code injection, Windows path traversal) *(deps)*
- **Security** — Npm override xcode -> uuid ^11.1.1 (GHSA-w5hq-g745-h8pq via @capacitor/cli) *(deps)*
- **Security** — Protobuf 6.33.6 -> 7.36.2 (CVE-2026-0994) *(deps)*
- **Bug Fixes** — Language switcher wrong on regional locales (en-US); locale reduced to the two shipped codes *(i18n)*
- **Bug Fixes** — Switcher and navigation accessibility labels translated in EN and EL (keys previously missing) *(i18n)*
- **Bug Fixes** — Dockerfile.fullstack / Dockerfile.frontend copy the lockfile and run `npm ci`; main's Docker build had failed since 2026-10-25 *(docker)*
- **Bug Fixes** — ExampleInstrumentedTest checks cy.mieek.sms instead of the Capacitor template package *(android)*

### v1.18.59 — 21 October 2026

- **Bug Fixes** — Bundle the DejaVu fonts so PDFs keep their Greek text *(lite)*
- **Bug Fixes** — Bundle SQLAlchemy's pure-Python modules, not its Cython .pyd *(lite)*
- **Bug Fixes** — Resolve CodeQL alerts in lite entrypoint and credentials save *(security)*

### v1.18.58 — 14 October 2026

- **Features** — Announce every new release to all users; fix dev live notifications and E2E seed
- **Bug Fixes** — Grade breakdown no longer labels every grade a fail *(grading)*
- **Bug Fixes** — Participation observations deduct a share of the day *(grading)*

### v1.18.57 — 13 October 2026

- **Features** — Each edition updates itself in place (Lite, Docker, dev checkout, Android) *(update)*
- **Features** — Drop the four unused extended-absence columns; Lite's route check survives FastAPI 0.143 *(db)*
- **Bug Fixes** — Read the heartbeat's response so pages go network-idle *(lite)*
- **Bug Fixes** — Stop only after Logout or once no SMS page is open *(lite)*

### v1.18.56 — 13 October 2026

- **Bug Fixes** — Tell registration requests from deactivated accounts; one password rule *(users)*
- **Refactoring** — Stop mapping the four unused extended-absence columns *(models)*

### v1.18.55 — 12 October 2026

- **Features** — Ask for the current QNAP password; installer reachability check; no registration on local SQLite *(lite)*
- **Bug Fixes** — No public default admin on a shared database; SQLite choice removes old QNAP settings *(lite, auth)*
- **Bug Fixes** — Delete the installer's admin file even when bootstrap's console print fails; no "Credentials loaded" box at installer start (both found by the release smoke test) *(lite)*
- **Bug Fixes** — Retry a batch whose interpreter died part-way through *(test-runner)*
<!-- /wiki-sync:recent-releases -->

---

## Release Milestones

| Version | Date | Key Milestone |
|---|---|---|
| v1.18.62 | Oct 2026 | Run the frozen Lite as part of the installer smoke test (#328) · System-bar strips follow the app chrome; EdgeToEdge.enable in MainActivity (#326) · Sign the Lite payload and the uninstaller, harden the release signature gate (#325) |
| v1.18.61 | Oct 2026 | Exports never downloaded in the APK; blob URL + `<a download>` is dropped by Android's WebView. All 12 export sites now go through `utils/downloadFile.ts`: on native, write to the app cache (@capacitor/filesystem) and open the share sheet (@capacitor/share). Web unchanged. Broken since the APK existed. |
| v1.18.60 | Oct 2026 | Filelock 3.32.7 -> 4.2.4 (ReadWriteLock/SoftFileLock advisories; also unblocked the pip-audit job) · OpenTelemetry family 1.45.1/0.66b1 in the root pyproject.toml, matching requirements.txt · Vitest and @vitest/* 4.1.11 -> 4.1.12 (mocker code injection, Windows path traversal) |
| v1.18.59 | Oct 2026 | Bundle the DejaVu fonts so PDFs keep their Greek text · Bundle SQLAlchemy's pure-Python modules, not its Cython .pyd · Resolve CodeQL alerts in lite entrypoint and credentials save |
| v1.18.58 | Oct 2026 | Announce every new release to all users; fix dev live notifications and E2E seed · Grade breakdown no longer labels every grade a fail · Participation observations deduct a share of the day |
| v1.18.57 | Oct 2026 | Each edition updates itself in place (Lite, Docker, dev checkout, Android) · Drop the four unused extended-absence columns; Lite's route check survives FastAPI 0.143 · Read the heartbeat's response so pages go network-idle |
| v1.18.56 | Oct 2026 | Tell registration requests from deactivated accounts; one password rule · Stop mapping the four unused extended-absence columns |
| v1.18.55 | Oct 2026 | Ask for the current QNAP password; installer reachability check; no registration on local SQLite · No public default admin on a shared database; SQLite choice removes old QNAP settings · Delete the installer's admin file even when bootstrap's console print fails; no "Credentials loaded" box at installer start (both found by the release smoke test) |
| v1.18.54 | Oct 2026 | Attention panels; active-only year counts; sub-weights in the real Courses tab · ΜΙΕΕΚ absences fail over 30%, Class Participation lost over 10% · Rebuild the Analytics page on course final grades |
| v1.18.53 | Oct 2026 | Define the shadcn colour tokens that were never set · Readable titles, subtitles and student cards in the dark theme |
| v1.18.52 | Oct 2026 | Readable white panels and form fields in the dark theme · Keep the selected course while enrolments are re-checked; make E2E checks real · Bump only the lockfile's root version; restore the CI-proven lockfile |
| v1.18.51 | Oct 2026 | Predictions panel on the Student Profile, end to end · Filter and sort by class division and academic year · Rounded corners and the body text styles finally apply; drop dead GradeDisplay |
| v1.18.50 | Sep 2026 | Self-registration needs admin approval; activation emails the user · E2E runs used the real mail relay; first-login password dialog was English in Greek · Dependabot merges via GitHub App token; dependabot.yml was invalid |
| v1.18.49 | Sep 2026 | ΜΙΕΕΚ absence limit (10%, 15% with Directorate approval) · Resolve hanging config load in VS Code extension |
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
