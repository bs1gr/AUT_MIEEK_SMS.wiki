# Analytics and Predictive Modelling

← [[Grading-Engine]] | Next: [[Role-Based-Access-Control]] →

---

## Overview

The analytics layer has three major components:

1. **AnalyticsService** — institution-wide aggregates and per-student transcripts
2. **PredictiveAnalyticsService** — linear regression trend forecasting and risk scoring (pure Python, no ML framework)
3. **Custom Dashboards** — named dashboards assembled from 10 chart panels, saved per user, with drill-down

---

## AnalyticsService

`src/backend/services/analytics_service.py`

| Method | Output |
|---|---|
| `calculate_final_grade(student_id, course_id)` | Per-course grade with full category breakdown |
| `get_student_all_courses_summary(student_id)` | Full transcript: all courses, cumulative GPA, total credits |
| `get_student_summary(student_id)` | Lightweight student card metrics |
| `get_dashboard_summary()` | Institution-wide aggregates for the landing dashboard |

All queries use SQLAlchemy `func.avg()`, `func.count()`, and `case()` **at the database layer** — records are never loaded into Python memory for aggregation. This prevents N+1 patterns and memory exhaustion with large cohorts.

---

## Predictive Analytics Service

`src/backend/services/predictive_analytics_service.py`

Implemented in **pure Python standard library** (no PyTorch, scikit-learn, or any ML runtime). This makes the service deployable on air-gapped machines and keeps predictions transparent and auditable.

### Grade Trend Prediction — OLS Linear Regression

```python
def predict_grade_trend(
    historical_grades: List[Tuple[datetime, float]],
    weeks_ahead: int = 4
) -> Dict[str, Any]:
```

**Algorithm:**

Given a time series `(t₁, g₁), (t₂, g₂), …, (tₙ, gₙ)` where `tᵢ` is a POSIX timestamp and `gᵢ ∈ [0, 100]`:

```
OLS slope:     β = Σ(tᵢ − t̄)(gᵢ − ḡ) / Σ(tᵢ − t̄)²
OLS intercept: α = ḡ − β × t̄
Forecast:      ĝ(t) = α + β × t   (clamped to [0, 100])
```

**Output fields:**

| Field | Description |
|---|---|
| `predicted_grade` | OLS forecast for each future week, clamped to [0, 100] |
| `confidence` | Inverse normalised standard deviation of historical grades |
| `current_trend` | `improving` (β > 1/week) · `declining` (β < −1/week) · `stable` |
| `r_squared` | Coefficient of determination |
| `slope` | Rounded slope in grade-points per second |
| `current_average` | Mean of the last 3 recorded grades |

A minimum of **3 data points** is required. Calls with fewer records return `"current_trend": "insufficient_data"` without raising an exception — the frontend renders a friendly "not enough data" state.

---

### Attendance Pattern Prediction

```python
def predict_attendance_pattern(
    attendance_records: List[Tuple[datetime, bool]]
) -> Dict[str, Any]:
```

**Algorithm:**

1. Segments records into 7 weekday buckets (Monday–Sunday)
2. Computes per-weekday attendance rate: `present_count / total_sessions`
3. Identifies the highest-risk day (lowest rate)
4. Classifies the student as `at_risk` when overall rate < 0.75
5. Projects absence count for remaining semester sessions

---

### Student Risk Scoring

```python
def calculate_risk_score(
    grade_trend: Dict,
    attendance_pattern: Dict,
    engagement_metrics: Dict
) -> Dict[str, Any]:
```

**Scoring model:**

```
base_score = 50  (neutral)

Grade component:
  declining → +20
  stable    →  0
  improving → −10

Attendance component:
  at_risk    → +20
  rate < 0.9 → +10

Engagement component:
  low_submission_rate → +10
```

**Classification:**

| Score | Label | Display |
|---|---|---|
| 0–25 | `low_risk` | Green |
| 26–60 | `medium_risk` | Amber |
| 61–100 | `high_risk` | Red |

Each response also includes a recommended **intervention strategy** string.

---

## Analytics Dashboard

`src/frontend/src/features/analytics/`: `AnalyticsDashboard` with a filter bar, a class view, and a student view (`AnalyticsClassView`, `AnalyticsStudentView`). The charts are in `AnalyticsCharts`.

## Custom Dashboards

`src/frontend/src/features/dashboard/`

`DashboardManager` lists a user's saved dashboards. `CreateEditDashboardDialog` creates or edits one: a **name**, an optional **description**, and a selection of chart panels:

| Panel | Shows |
|---|---|
| Performance | Performance overview |
| Grade distribution | Spread of grades |
| Attendance | Attendance rates |
| Trend | Grades over time |
| Student status (pie) | Composition of student statuses |
| Scatter plot | Grade vs. attendance correlation |
| Heatmap | Risk / density matrix |
| Sankey | Flows between categories |
| Treemap | Weighted course view |
| Box plot | Grade spread and outliers |

The dashboard is rendered by `EnhancedDashboardView` with Recharts. All labels, tooltips, and legends follow the global EN/EL language toggle.

In v1.18.42, the earlier multi-step builder prototype (`CustomReportBuilder`, `ChartTypeSelector`) was removed as dead code. It had never been reachable from the UI.

### Drill-Down

`ChartDrillDown.tsx` handles clicks on chart data points and opens a detail view for that course, student, or time period.

### Saved Dashboards

Dashboards persist to the backend (`CustomDashboard` model, `/api/v1/dashboards`) and load through the `useDashboards` hook. Users can create, edit, and delete them. The in-app Help page has a Custom Dashboards section (v1.18.42), and the `custom-dashboards.spec.ts` E2E spec covers the full lifecycle.

---

## Analytics Export

`src/backend/services/analytics_export_service.py`

| Format | Library | Notes |
|---|---|---|
| PDF | reportlab 4.4 | **DejaVuSans TTF** registered for Unicode Greek rendering |
| Excel | openpyxl 3.1 | Styled headers, table formatting, multiple sheets |

The PDF path registers the DejaVuSans TTF at start-up. If the font file is missing, it falls back to Helvetica and logs a warning. That fallback caused the early "black squares" problem with Greek PDF exports.

Both exports take a `language` query parameter. With `language=el`, the column headers, labels, and summary strings are all in Greek. CSV exports of students and custom reports are covered in [[Reporting-and-Export]].

---

## Analytics API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/analytics/student/{id}/course/{cid}/final-grade` | Full weighted grade with breakdown |
| `GET` | `/analytics/student/{id}/all-courses-summary` | Transcript with GPA and credits |
| `GET` | `/analytics/student/{id}/summary` | Lightweight student metrics |
| `GET` | `/analytics/dashboard` | Institution-wide dashboard aggregates |
| `GET` | `/analytics/lookups` | Student/course lists for UI selectors |
| `GET` | `/analytics/student/{id}/performance` · `/trends` · `/attendance` | Per-student detail series |
| `GET` | `/analytics/course/{cid}/students-comparison` · `/grade-distribution` | Per-course comparisons |
| `GET` | `/analytics/predictive/student` | Trend prediction + risk score for a student |
| `GET` | `/analytics/predictive/class/{id}/risk-assessment` · `/at-risk-students` | Class-level risk |
| `GET` | `/analytics/predictive/course/{cid}` | Course-level predictions |
| `POST` | `/analytics/export/pdf` | Bilingual PDF analytics report |
| `POST` | `/analytics/export/excel` | Styled Excel workbook |
| `DELETE` | `/analytics/cache/clear` (+ `/cache/student/{id}`, `/cache/course/{cid}`) | Invalidate cached analytics |

---

## Test Evidence

```
src/backend/tests/test_analytics_service.py
src/backend/tests/test_analytics_export_service.py      PDF, Excel, CSV generation
src/backend/tests/test_predictive_analytics_service.py  OLS trend, attendance, risk
src/backend/tests/test_routers_analytics.py             REST endpoint contracts

src/frontend/src/features/analytics/components/__tests__/AnalyticsDashboard.test.tsx
src/frontend/src/features/dashboard/components/__tests__/PredictiveAnalyticsPanel.test.tsx
src/frontend/src/features/dashboard/components/__tests__/CreateEditDashboardDialog.test.tsx
src/frontend/src/features/dashboard/hooks/__tests__/useDashboards.test.tsx
```

All of these run in CI on every push. See [[Quality-Assurance]] for current suite sizes.

---

← [[Grading-Engine]] | Next: [[Role-Based-Access-Control]] →
