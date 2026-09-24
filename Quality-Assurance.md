# Quality Assurance and Test Evidence

← [[Internationalisation]] | Next: [[CI-CD-Pipeline]] →

---

## Test Suite Overview

| Type | Runner | Count (v1.18.46) |
|---|---|---|
| Backend unit + integration | pytest 9 | **~1,120** in 120 files. The last CI run passed 1,089 and skipped 30; the skipped tests need PostgreSQL |
| Frontend unit + integration | Vitest 4 | **~1,940** in 124 files |
| End-to-end (browser) | Playwright 1.48 | **88** in 16 specs |
| **Total** | | **~3,150** |

All three suites run in GitHub Actions on every push to `main`. The counts are maintained by hand. Release facts elsewhere in this wiki are updated automatically.

---

## Backend Tests

### Key Test Files by Feature Area

**Grading:**
```
test_grades_router.py                  CRUD, pagination, permissions, date filters
test_grade_calculation.py              Algorithm correctness
test_grade_calculation_fix.py          Multiplier regression tests
test_grade_calculation_integration.py  DB-backed integration
```

**Analytics:**
```
test_analytics_service.py              Final grade calc, dashboard aggregates
test_analytics_export_service.py       PDF, Excel, CSV generation
test_predictive_analytics_service.py   OLS trend, attendance patterns, risk scoring
test_routers_analytics.py              REST endpoint contracts
```

**Access Control:**
```
test_rbac.py                           Permission enforcement on routes
test_permissions_api.py                Role assignment, direct grants, expiry
```

**Attendance / Students:**
```
test_attendance_router.py              CRUD, bulk create, date range queries
test_students_router.py                CRUD, search, pagination, soft delete
```

**Backup / Restore / Security:**
```
test_database_manager_restore_roundtrip.py  Backup → restore round trip (real PostgreSQL in CI)
test_database_manager_restore_safety.py     Backup data can never execute as SQL
test_devtools_postgres_restore.py           Dev Tools restore accepts data-only backups
test_backup_encryption.py                   Encrypted backup format
test_database_manager_security.py           Path traversal, backup injection
test_control_database_credentials.py        Download traversal rejection
test_control_maintenance.py                 Admin maintenance operations
```

**Tooling:**
```
test_sync_wiki_script.py                    The wiki-sync release updater
```

---

## Frontend Tests

Vitest tests sit next to the code in each feature domain.

**Dashboard / Analytics:**
```
features/analytics/components/__tests__/AnalyticsDashboard.test.tsx
features/dashboard/components/__tests__/PredictiveAnalyticsPanel.test.tsx
features/dashboard/components/__tests__/ChartDrillDown.test.tsx
features/dashboard/components/__tests__/CreateEditDashboardDialog.test.tsx
features/dashboard/hooks/__tests__/useDashboards.test.tsx
```

**Grading:**
```
features/grading/components/GradeDisplay.test.tsx
features/grading/components/__tests__/GradingView.decimal.test.tsx
features/grading/hooks/__tests__/useGradeEntrySync.test.ts
features/grading/utils/offlineGradesQueue.test.ts
```

**Attendance / Courses:**
```
features/attendance/components/__tests__/AttendanceView.specialParticipation.test.tsx
features/attendance/hooks/__tests__/useAttendanceSaveSync.test.ts
features/attendance/utils/offlineAttendanceQueue.test.ts
features/courses/utils/__tests__/courseSchedule.test.ts
```

**Search:**
```
features/advanced-search/__tests__/AdvancedQueryBuilder.test.tsx
features/advanced-search/__tests__/AdvancedSearchPage.integration.test.tsx
features/advanced-search/__tests__/FacetedNavigation.test.tsx
components/__tests__/AdvancedFilters.test.tsx
components/__tests__/SearchResults.test.tsx
```

**Export / Admin / Control Panel:**
```
features/export-admin/__tests__/ExportJobList.test.tsx
features/export-admin/__tests__/ExportScheduler.test.tsx
features/admin/__tests__/PermissionsPage.test.tsx
components/ControlPanel/__tests__/useControlPanelData.test.ts
```

**i18n parity:** `i18n/__tests__/translations.test.ts` checks that the English and Greek files have exactly the same keys.

Most of the save, sync, and data-layer logic in the formerly oversized views (Attendance, Grading, Control Panel, Courses, Export Center) has been moved into hooks and utilities. Around 120 tests were added for them in v1.18.37–v1.18.42.

---

## End-to-End Tests

Playwright specs live in `src/frontend/tests/e2e/` and run against a live backend:

```
login.spec.ts                   Wrong credentials · login/logout · RequireAdmin guard
register.spec.ts, ui-register.spec.ts
student-management.spec.ts      Student CRUD
student-list.spec.ts, student-resilience.spec.ts
custom-dashboards.spec.ts       Dashboard create / edit / delete
report-workflows.spec.ts        Report creation and scheduling
advanced_search.spec.ts, search_advanced.spec.ts, saved-search.spec.ts
feature_127_import_export.spec.ts
notifications.spec.ts · credits.spec.ts · pwa.spec.ts · performance-benchmark.spec.ts
```

Most tests log in with `loginViaAPI()` (JWT injection) to avoid form-submission timeouts. Navigation uses HashRouter paths (`/#/…`).

Test data is cleaned up by a tracker plus a global teardown, and cleanup still runs if a run crashes. In v1.18.44, four E2E tests turned out to pass without testing anything: they used a wrong route, sent a POST to a GET-only endpoint, used an inactive fixture course, and omitted a required field. They were rewritten so they can actually fail.

---

## Batch Test Runner

Running the whole backend suite in one local process exhausts VS Code's memory. The batch runner splits the test files into chunks (default: 3 files per batch, about 40 batches):

```powershell
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1 -BatchSize 3
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1 -Verbose

# Results
Get-Content src/backend/test-results/backend_batch_full.txt | Select-String "Batch.*completed|FAILED|ERROR"
```

When a batch fails, the runner records **why** (the failing tests and the error output), not just that it failed (v1.18.43).

A guard in `src/backend/tests/conftest.py` stops any direct `pytest` invocation unless `SMS_ALLOW_DIRECT_PYTEST=1` is set. Set it only for single-file runs:

```powershell
$env:SMS_ALLOW_DIRECT_PYTEST = '1'
python -m pytest src/backend/tests/test_grades_router.py -xvs
```

CI is exempt and runs `pytest` directly.

---

## Type Safety

The backend is checked with **mypy** (`config/mypy.ini`) and currently has **0 errors**.

The frontend uses TypeScript 5.9 with `strict: true`. `tsc --noEmit` runs in both `COMMIT_READY` and CI.

---

← [[Internationalisation]] | Next: [[CI-CD-Pipeline]] →
