# Release History

← [[Security]] | Back to: [[Home]] →

---

**Current release: <!-- wiki-sync:version -->v1.18.81<!-- /wiki-sync:version -->** — <!-- wiki-sync:release-date -->24 November 2026<!-- /wiki-sync:release-date -->

> The *Recent Releases* section and new rows in the milestones table are generated automatically from [`CHANGELOG.md`](https://github.com/bs1gr/AUT_MIEEK_SMS/blob/main/CHANGELOG.md) after every release by the `wiki-sync` workflow. Existing milestone rows can be edited by hand; they are never overwritten.

---

## Recent Releases

<!-- wiki-sync:recent-releases -->
### v1.18.81 — 24 November 2026

- **Features** — A course shows its final grade once its Final Exam is graded, its average before (todo 83, first part) (#500) *(students)*
- **Features** — A teacher marks a Midterm or Final Exam grade as the retake, which replaces the earlier sitting (todo 80) (#497) *(grades)*
- **Features** — Strengths and difficulties by category across courses (todo 75 stage 3) (#486) *(analytics)*
- **Features** — The grade sheets page, one click from Reports, Grading and Analytics (todo 75 stage 2) (#485) *(reports)*
- **Features** — Grade sheets of a course as JSON, PDF and Excel (todo 75 stage 1) (#484) *(reports)*
- **Bug Fixes** — The student report and Analytics' exam ranking read a course as the final grade does (todo 83, second part) (#501) *(reports)*
- **Bug Fixes** — A student failed on the absence limit or a final retake under 50 is kept out of the semester archive (todo 85) (#499) *(archive)*
- **Bug Fixes** — An Excused day closes Rate as an Absent one does, and its saved ratings are cleared (todo 78 point 2) (#498) *(attendance)*
- **Bug Fixes** — A semester file's statuses are stored as the pages write them, every file names them alike (todo 78 points 1 and 3) (#496) *(attendance)*
- **Bug Fixes** — The page says which language it is in, so Greek capitals lose their accents (todo 76) (#495) *(i18n)*
- **Bug Fixes** — A final quiz or a final presentation is coursework, not the final exam (todo 86) (#494) *(grades)*
- **Bug Fixes** — An inactive student's view shows their courses instead of failing (todo 84) (#493) *(analytics)*
- **Bug Fixes** — A course import keeps the rule names and every rule (todo 81) (#492) *(imports)*
- **Bug Fixes** — An edit moves a grade to another category or renames it (todo 82) (#491) *(grades)*
- **Bug Fixes** — A final grade no rule makes counts the Weight, an exam's latest sitting and the absence penalty, on every page (todo 77 point 3) (#490) *(grades)*
- **Bug Fixes** — Rule names match their grades whatever the spelling, an exam counts one grade, continuous assessment takes the course's tasks (todo 77 point 2) (#489) *(grades)*
- **Bug Fixes** — The checkpoint reads a Greek file name in any console (todo 79) (#488) *(gate)*
- **Bug Fixes** — A Late counts as attended everywhere, its number shown for the evaluation (todo 77 point 1) (#487) *(attendance)*
- **Bug Fixes** — Run the markdownlint version the lockfile pins, without a prompt (#474) *(gate)*
- **Bug Fixes** — The load test sends real requests, and its failure shows (#473) *(ci)*
- **Bug Fixes** — The startup display shows every stage, also on a busy PC (#472) *(dev)*

### v1.18.80 — 22 November 2026

- **Features** — The Updates panel says what went wrong in the page's language (#471) *(updates)*
- **Features** — A page in the background keeps SMS Lite up for up to 5 hours (#470) *(lite)*
- **Features** — Show attendance recorded where the schedule has no lesson (#469) *(attendance)*
- **Features** — A schedule changed mid-semester keeps the weeks already taught (#468) *(courses)*
- **Features** — A save that changes the absence limits shows what it does first (#467) *(courses)*
- **Features** — A course change is in the audit log, with what was there before (#466) *(courses)*
- **Features** — Copy the VM's backups to Oracle Object Storage every 6 hours (#465) *(cloud)*
- **Bug Fixes** — The Docker host task's rebuild starts from 'C:\Program Files\SMS' (#464) *(update)*

### v1.18.79 — 21 November 2026

- **Bug Fixes** — The Control Panel on the System page reads in the dark theme (#463) *(ui)*
- **Bug Fixes** — The rest of the Updates panel reads in the light theme (#462) *(updates)*
- **Bug Fixes** — The code uses the uninstall entry Inno Setup creates; No keeps the settings (#461) *(installer)*
- **Bug Fixes** — After its own Update, SMS Lite starts again with the user's own rights (#460) *(lite)*
- **Bug Fixes** — The Updates panel says what failed, in the page's language (#458) *(updates)*
- **Bug Fixes** — Update saves the downloaded installer in the user's profile (#457) *(lite)*
- **Bug Fixes** — The release-notes generator keeps Greek commit subjects intact (#456) *(release)*

### v1.18.78 — 21 November 2026

- **Features** — A backup right before a migration changes the database (#451) *(backup)*
- **Bug Fixes** — Readable Present/Late buttons, footer and Dashboard small text (#455) *(ui)*
- **Bug Fixes** — The Database panel's backups are the application's encrypted backups (#454) *(backup)*
- **Bug Fixes** — Remove the readable copies older builds left beside encrypted backups (#453) *(backup)*
- **Bug Fixes** — Sign-in settings, credential import and update install need a signed-in admin (#450) *(control)*
- **Bug Fixes** — Backups and restore need a signed-in administrator, also on the PC itself (#449) *(control)*

### v1.18.77 — 20 November 2026

- **Performance** — /health no longer holds the event loop; remove the dead import validator (#447) *(api)*

### v1.18.76 — 20 November 2026

- **Features** — The app keeps its sign-in and uses the phone's saved passwords (#446) *(android)*
- **Bug Fixes** — 51 async write endpoints get the rate limit the guard never checked (#444) *(security)*
- **Bug Fixes** — A request the server could not serve is no longer answered with 200 (#443) *(api)*
- **Bug Fixes** — SQLite enforces foreign keys where its data allows it (#442) *(db)*
- **Performance** — 230 endpoints that never await are plain def (todo 52 stage 2) (#445) *(api)*

### v1.18.75 — 19 November 2026

- **Bug Fixes** — The Updates tab sends the login token, so the update check no longer answers 403 in the Docker edition (#441) *(control-panel)*
- **Bug Fixes** — A message says who sent it, recipients by name, in-app preference honoured, deleted notifications removed; search folds separate accent marks (#440) *(notifications, search)*
- **Bug Fixes** — After Docker's cleanup SMS comes back; every text of the wizard in both languages; older installer notes, unused pages, CI step (#438) *(installer, docker)*
- **Bug Fixes** — The wizard's information pages are right for both editions and both languages; the Docker guide and the installer's README written anew (#437) *(installer)*

### v1.18.74 — 19 November 2026

- **Features** — A semester's session file is the teacher's too, and an import knows a grade by its category as well (#432) *(sessions)*
- **Features** — The audit log names who made a change, has a line for every change of an account, a role or a permission, and a page shows it (#428) *(audit)*
- **Features** — Every account changes its own password, an account without a role is told so, and the Quick Guide says what the pages do (#427) *(accounts)*
- **Features** — The Weight of a grade counts in the average of its category (#426) *(grades)*
- **Features** — Two roles and "No role", a closed list of permissions, teachers import; the built-in permission list is gone (#425) *(rbac)*
- **Bug Fixes** — The Import/Export panel of the Control Panel does what it offers (#436) *(import-export)*
- **Bug Fixes** — The database chosen in the wizard reaches a new installation, and the uninstaller says what it deletes (#435) *(installer)*
- **Bug Fixes** — Clear takes saved marks off for good (#433) *(attendance)*
- **Bug Fixes** — An installer built by hand takes tracked files only; the installation guide read against the installer (#431) *(installer)*
- **Bug Fixes** — A mark is no longer lost when the server answers late or the sheet is left before the autosave (#430) *(attendance)*
- **Bug Fixes** — An account whose last role is revoked is left with nothing (#423) *(rbac)*
- **Bug Fixes** — Save no longer turns an administrator into a teacher, the Permissions Catalog works for roles, and the small page repairs of todo 63 (#422) *(admin)*
- **Bug Fixes** — An account changed to Student no longer keeps its old access, and a deleted account leaves nothing for the next one (#419) *(accounts)*
<!-- /wiki-sync:recent-releases -->

---

## Release Milestones

| Version | Date | Key Milestone |
|---|---|---|
| v1.18.81 | Nov 2026 | A course shows its final grade once its Final Exam is graded, its average before (todo 83, first part) (#500) · A teacher marks a Midterm or Final Exam grade as the retake, which replaces the earlier sitting (todo 80) (#497) · Strengths and difficulties by category across courses (todo 75 stage 3) (#486) |
| v1.18.80 | Nov 2026 | The Updates panel says what went wrong in the page's language (#471) · A page in the background keeps SMS Lite up for up to 5 hours (#470) · Show attendance recorded where the schedule has no lesson (#469) |
| v1.18.79 | Nov 2026 | The Control Panel on the System page reads in the dark theme (#463) · The rest of the Updates panel reads in the light theme (#462) · The code uses the uninstall entry Inno Setup creates; No keeps the settings (#461) |
| v1.18.78 | Nov 2026 | A backup right before a migration changes the database (#451) · Readable Present/Late buttons, footer and Dashboard small text (#455) · The Database panel's backups are the application's encrypted backups (#454) |
| v1.18.77 | Nov 2026 | /health no longer holds the event loop; remove the dead import validator (#447) |
| v1.18.76 | Nov 2026 | The app keeps its sign-in and uses the phone's saved passwords (#446) · 51 async write endpoints get the rate limit the guard never checked (#444) · A request the server could not serve is no longer answered with 200 (#443) |
| v1.18.75 | Nov 2026 | The Updates tab sends the login token, so the update check no longer answers 403 in the Docker edition (#441) · A message says who sent it, recipients by name, in-app preference honoured, deleted notifications removed; search folds separate accent marks (#440) · After Docker's cleanup SMS comes back; every text of the wizard in both languages; older installer notes, unused pages, CI step (#438) |
| v1.18.74 | Nov 2026 | A semester's session file is the teacher's too, and an import knows a grade by its category as well (#432) · The audit log names who made a change, has a line for every change of an account, a role or a permission, and a page shows it (#428) · Every account changes its own password, an account without a role is told so, and the Quick Guide says what the pages do (#427) |
| v1.18.73 | Nov 2026 | A teacher is offered the form that sends a message (todo 59) (#417) · The Search page sorts, pages and filters, and finds a Greek name; the Students page says when its list could not be loaded (todo 60) (#416) · Migrations.log goes to logs/, the N+1 detector counts per request, psutil is asked for names it knows (#412) |
| v1.18.72 | Nov 2026 | Somebody is told when the backup fails or the server stops (#408) |
| v1.18.71 | Nov 2026 | The app makes a daily backup itself, and a backup can be restored (#407) · The Alembic command-line test reads its child's output as UTF-8 (#404) · The Markdown auto-fix no longer turns a PR number into a heading, unannounced (#395) |
| v1.18.70 | Nov 2026 | Show the real backend startup stage in NATIVE.ps1; stop restarting a running stack (#383) · Refusals are not logged as errors, dead refresh tokens are removed, E2E setup failures fail (#390) · The server keeps logging after its startup migrations (#387) |
| v1.18.69 | Nov 2026 | Save a sheet in one request; stop re-sending the offline queue on every render (todo 51) (#380) |
| v1.18.68 | Nov 2026 | Administrator tools for access and erasure requests, health information in the edit dialog (todo 50) (#378) · Health data admin-only, staff notes on the server, privacy notice page (todo 50) (#377) · PDF/Excel export, last editor, and the log in the semester export/import (todos 45-47) (#376) |
| v1.18.67 | Nov 2026 | Lesson log · Teachers can load the Dashboard and Analytics; Lite redirects slash-less API paths (#371) |
| v1.18.66 | Nov 2026 | Maintenance release |
| v1.18.65 | Nov 2026 | NATIVE_TOGGLE reads PID files from project root · Bump minimatch to 11, glob to 14, rimraf to 6.1.4 |
| v1.18.64 | Oct 2026 | Docker edition's first build failed since v1.18.60 (#343) |
| v1.18.63 | Oct 2026 | EdgeToEdge.enable after super.onCreate · Trust the signing cert in LocalMachine\Root, time-box the import (#331) · Trust the signing certificate on the CI runner (#330) |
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
