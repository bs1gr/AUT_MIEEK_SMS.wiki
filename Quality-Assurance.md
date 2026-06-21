# Quality Assurance and Test Evidence

← [[Internationalisation]] | Next: [[CI-CD-Pipeline]] →

---

## Test Suite Overview

| Type | Runner | Count | Pass Rate |
|---|---|---|---|
| Backend unit + integration | pytest 8 | **914** | **100%** |
| Frontend unit + integration | Vitest 4 | **1,939** | **100%** |
| End-to-end (browser) | Playwright 1.48 | **82** | **100%** |
| **Total** | | **2,935** | **100%** |

Evidence: commit `d7f4ab762`, June 19, 2026. All three suites pass on `main` and in GitHub Actions CI.

---

## Backend Tests (914)

The backend test suite runs in **21 batches** via `RUN_TESTS_BATCH.ps1` to avoid memory exhaustion in VS Code. Each batch runs a subset of test files in a subprocess.

### Key Test Files by Feature Area

**Grading:**
```
test_grades_router.py               CRUD, pagination, permissions, date filters
test_grade_calculation.py           Algorithm correctness (6 test scenarios)
test_grade_calculation_fix.py       Multiplier regression tests
test_grade_calculation_integration.py  DB-backed integration
```

**Analytics:**
```
test_analytics_service.py           Final grade calc, dashboard aggregates
test_analytics_export_service.py    PDF, Excel, CSV generation
test_predictive_analytics_service.py  OLS trend, attendance patterns, risk scoring
test_routers_analytics.py           REST endpoint contracts (20+ endpoints)
```

**Access Control:**
```
test_rbac.py                        Permission enforcement on all routes
test_permissions.py                 Role assignment, direct grants, expiry
```

**Attendance:**
```
test_attendance_router.py           CRUD, bulk mark, date range queries
```

**Students:**
```
test_students_router.py             CRUD, search, pagination, soft delete
```

**Security:**
```
test_database_manager_security.py   Path traversal, backup injection
test_control_database_credentials.py  Download traversal rejection
test_control_maintenance.py         Admin maintenance operations
```

**Email / SMTP:**
```
test_smtp_override_service.py       SMTP persistence, SSL/TLS transport branches
```

---

## Frontend Tests (1,939)

The frontend test suite runs with Vitest. Each feature domain owns its tests alongside the components.

### Coverage Areas

**Dashboard / Analytics:**
```
features/dashboard/components/__tests__/AnalyticsDashboard.test.tsx
features/dashboard/components/__tests__/PredictiveAnalyticsPanel.test.tsx
features/dashboard/components/__tests__/CustomReportBuilder.test.tsx
features/dashboard/components/__tests__/ChartDrillDown.test.tsx
features/dashboard/components/__tests__/CreateEditDashboardDialog.test.tsx
features/dashboard/hooks/__tests__/useDashboards.test.tsx
```

**Grading:**
```
features/grading/components/GradeDisplay.test.tsx
features/grading/components/__tests__/GradingView.decimal.test.tsx
features/grading/utils/offlineGradesQueue.test.ts
```

**Attendance:**
```
features/attendance/components/__tests__/AttendanceView.specialParticipation.test.tsx
features/attendance/utils/offlineAttendanceQueue.test.ts
```

**Search:**
```
features/advanced-search/__tests__/AdvancedFilters.test.tsx
features/advanced-search/__tests__/AdvancedQueryBuilder.test.tsx
features/advanced-search/__tests__/AdvancedSearchPage.integration.test.tsx
features/advanced-search/__tests__/FacetedNavigation.test.tsx
features/advanced-search/__tests__/SearchResults.test.tsx
```

**Export / Admin:**
```
features/export-admin/__tests__/ExportJobList.test.tsx
features/export-admin/__tests__/ExportScheduler.test.tsx
features/admin/__tests__/PermissionsPage.test.tsx
```

**i18n parity:**
All translation files are verified for EN/EL key parity by a dedicated Vitest suite.

---

## End-to-End Tests (82)

Playwright tests run against a live backend (started by the E2E workflow). All tests use `loginViaAPI()` to inject a JWT directly, avoiding form-submission timeouts.

```
e2e/
├── auth.spec.ts              Login · logout · JWT expiry
├── students.spec.ts          CRUD · search · bulk import
├── grades.spec.ts            Grade entry · category filtering
├── attendance.spec.ts        Calendar marking · CSV export
├── analytics.spec.ts         Dashboard · drill-down · export
├── report-workflows.spec.ts  Custom report creation · scheduling
├── advanced_search.spec.ts   Query builder · faceted navigation
└── ... (82 tests total)
```

Navigation uses HashRouter-compatible `/#/` paths throughout (fixed in v1.18.32).

---

## Batch Test Runner

Running all 914 backend tests simultaneously would exhaust VS Code memory. The batch runner splits test files into safe chunks:

```powershell
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1 -BatchSize 3
.\infra\scripts\testing\RUN_TESTS_BATCH.ps1 -Verbose
```

Output example:
```
Batch  1/21 [files 1-3]   PASSED (45 tests)
Batch  2/21 [files 4-6]   PASSED (52 tests)
...
Batch 21/21 [files 61-63] PASSED (38 tests)
──────────────────────────────────
All 21 batches PASSED · 914 tests · 0 failures
```

A guard in `src/backend/tests/conftest.py` prevents accidental direct `pytest` invocation:
```python
if not os.getenv("SMS_ALLOW_DIRECT_PYTEST") and len(items) > BATCH_THRESHOLD:
    pytest.exit("Use RUN_TESTS_BATCH.ps1 for full suite runs")
```

Single-file runs remain allowed:
```powershell
python -m pytest src/backend/tests/test_grades_router.py -xvs
```

---

## Type Safety

The backend runs **mypy** in strict mode. Current state: **0 errors across 191 source files**.

The frontend uses TypeScript 5 with `strict: true`, `noImplicitAny`, and `strictNullChecks`. The analytics module was fully typed as part of v1.18.25+, eliminating all `any` types from hooks, components, and utilities.

---

← [[Internationalisation]] | Next: [[CI-CD-Pipeline]] →
