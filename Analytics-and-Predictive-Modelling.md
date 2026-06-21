# Analytics and Predictive Modelling

← [[Grading-Engine]] | Next: [[Role-Based-Access-Control]] →

---

## Overview

The analytics layer has three major components:

1. **AnalyticsService** — institution-wide aggregates and per-student transcripts
2. **PredictiveAnalyticsService** — linear regression trend forecasting and risk scoring (pure Python, no ML framework)
3. **Custom Dashboard Builder** — interactive 5-step wizard with 8 chart types, saved dashboards, and drill-down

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

## Custom Dashboard Builder

`src/frontend/src/features/dashboard/`

A 5-step interactive wizard for building and saving personalised analytics views:

| Step | Component | Description |
|---|---|---|
| 1 | `ChartTypeSelector` | Choose from 8 chart types (below) |
| 2 | `DataSeriesPicker` | Select data dimensions: grades, attendance, GPA, performance |
| 3 | `FilterConfiguration` | Date ranges, course filters, academic year |
| 4 | `ReportPreview` | Live preview with Recharts components |
| 5 | `ReportTemplate` | Save with title, description, favourite flag |

### Supported Chart Types

| Type | Use case |
|---|---|
| Bar | Comparative grade distributions |
| Line | Grade trends over time |
| Pie | Category composition |
| Area | Attendance coverage |
| Scatter | Grade vs. attendance correlation |
| Heatmap | Risk matrix visualisation |
| Treemap | Course-by-course credit weighted view |
| Boxplot | Grade spread and outlier detection |

All chart types are bilingual — axis labels, tooltips, and legends switch between EN and EL with the global language toggle.

### Drill-Down

`ChartDrillDown.tsx` intercepts click events on any Recharts data point and navigates to a detail sub-view for that course, student, or time period.

### Saved Dashboards

Dashboards persist to the backend via `DashboardService` and are loaded via the `useDashboards` React hook. Users can favourite, duplicate, or delete saved configurations.

---

## Analytics Export

`src/backend/services/analytics_export_service.py`

| Format | Library | Notes |
|---|---|---|
| PDF | reportlab 4.x | **DejaVuSans TTF** registered for Unicode Greek rendering |
| Excel | openpyxl 3.x | Styled headers, table formatting, multiple sheets |
| CSV | stdlib `csv` | UTF-8 BOM for Windows Excel compatibility |

The PDF path registers DejaVuSans TTF at startup. If the font file is absent, it falls back to Helvetica with a warning — this was the root cause of the early "black squares" issue with Greek PDF exports (resolved in v1.18.25+).

Both PDF and Excel exports honour the `lang` parameter: passing `lang=el` produces a fully Greek-language document with Greek column headers, labels, and summary strings.

---

## Analytics API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/analytics/student/{id}/course/{cid}/final-grade` | Full weighted grade with breakdown |
| `GET` | `/analytics/student/{id}/all-courses-summary` | Transcript with GPA and credits |
| `GET` | `/analytics/student/{id}/summary` | Lightweight student metrics |
| `GET` | `/analytics/dashboard` | Institution-wide dashboard aggregates |
| `GET` | `/analytics/lookups` | Student/course lists for UI selectors |
| `GET` | `/analytics/export/pdf` | Bilingual PDF analytics report |
| `GET` | `/analytics/export/excel` | Styled Excel workbook |

---

## Test Evidence

```
src/backend/tests/test_analytics_service.py
src/backend/tests/test_analytics_export_service.py      PDF, Excel, CSV generation
src/backend/tests/test_predictive_analytics_service.py  OLS trend, attendance, risk
src/backend/tests/test_routers_analytics.py             REST endpoint contracts

src/frontend/src/features/dashboard/components/__tests__/AnalyticsDashboard.test.tsx
src/frontend/src/features/dashboard/components/__tests__/PredictiveAnalyticsPanel.test.tsx
src/frontend/src/features/dashboard/hooks/__tests__/useDashboards.test.tsx
```

All passing on commit `d7f4ab762` (June 19, 2026). Total: **914 backend + 1,939 frontend** tests green.

---

← [[Grading-Engine]] | Next: [[Role-Based-Access-Control]] →
