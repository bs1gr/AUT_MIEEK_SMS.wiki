# Grading Engine

← [[Data-Model]] | Next: [[Analytics-and-Predictive-Modelling]] →

---

## Overview

The grading engine implements Cyprus's standard vocational grading contract via a **three-tier hierarchical model** with configurable per-course evaluation rules. It outputs grades simultaneously in four scales: percentage, US GPA (4.0), Greek (20-point), and letter grade.

---

## Conceptual Model

```
Course
 └── Evaluation Rules  (JSON column on Course)
      └── Category  (e.g., "Midterm Exams", "Homework", "Participation")
           ├── category_weight    (% of final grade — must sum to 100)
           ├── multiplier         (float — daily performance weight)
           └── is_attendance      (bool — drives attendance-based calculation)

Grade record          ──────────►  belongs to a Category
DailyPerformance record ─────────► belongs to a Category
Attendance record     ──────────►  used when is_attendance = true
```

---

## Final Grade Algorithm

Implemented in `AnalyticsService.calculate_final_grade()` (`src/backend/services/analytics_service.py`).

### Step 1 — Group inputs by category

```python
for rule in evaluation_rules:
    category_name   = rule["name"]
    category_weight = rule["weight"]   # float, e.g. 0.40
    is_attendance   = rule.get("is_attendance", False)
    multiplier      = rule.get("multiplier", 1.0)
```

### Step 2 — Calculate per-category score

**Grade-based categories:**

```
weighted_sum   = Σ (grade_i / max_grade_i) × intra_weight_i
               + Σ (daily_perf_j / max_score_j) × multiplier_j

total_weight   = Σ intra_weight_i + Σ multiplier_j

category_score = (weighted_sum / total_weight) × 100
```

> **Key design choice**: Daily performance scores receive a *multiplier-scaled weight* within the weighted average, rather than the naive approach of repeating the score `multiplier` times. This prevents the category score from exceeding 100% and preserves correct grade proportions.

**Attendance-based categories:**

```
category_score = (present_count / total_sessions) × 100
```

### Step 3 — Apply absence penalty

```
raw_final   = Σ (category_score_k × category_weight_k)
penalty     = course.absence_penalty × unexcused_absence_count
final_grade = max(0.0, raw_final − penalty)
```

### Step 4 — Multi-scale conversion

```python
gpa_4    = (final_grade / 100) × 4.0      # US GPA scale
greek_20 = (final_grade / 100) × 20.0     # Cyprus/Greek scale
letter   = _grade_to_letter(final_grade)   # A+ / A / B+ / B / C / D / F
```

### Step 5 — Response payload

```json
{
  "student_id": 42,
  "course_id": 7,
  "final_grade": 78.4,
  "gpa": 3.14,
  "greek_grade": 15.68,
  "letter_grade": "C+",
  "category_breakdown": [
    {
      "category": "Midterm Exam",
      "weight": 0.40,
      "category_score": 82.0,
      "contribution": 32.8,
      "grade_count": 1
    },
    {
      "category": "Homework",
      "weight": 0.35,
      "category_score": 74.3,
      "contribution": 26.0,
      "grade_count": 5
    },
    {
      "category": "Attendance",
      "weight": 0.25,
      "category_score": 79.2,
      "contribution": 19.8,
      "is_attendance": true
    }
  ],
  "absence_penalty_applied": 0.2,
  "unexcused_absences": 1
}
```

Every field in the `category_breakdown` array is audit-traceable — teachers can inspect exactly how each component contributed to the final grade.

---

## Validation Constraints

| Constraint | Enforcement |
|---|---|
| `grade ≤ max_grade` | Pydantic validator on `GradeCreate` |
| `max_grade > 0` | Division-by-zero guard in `percentage` property |
| `Σ category_weights = 100%` | HTTP 400 returned if weights don't sum to 100 |
| `final_grade ≥ 0` | `max(0.0, …)` clamp after penalty |
| `date_submitted ≥ date_assigned` | Pydantic date-range validator |
| Empty category | Silently skipped; weight redistributed implicitly |

---

## Grade Scales

| Percentage | GPA (4.0) | Greek (20) | Letter |
|---|---|---|---|
| 97–100 | 4.0 | 19.4–20.0 | A+ |
| 93–96 | 3.7 | 18.6–19.2 | A |
| 90–92 | 3.3 | 18.0–18.4 | A− |
| 87–89 | 3.0 | 17.4–17.8 | B+ |
| 83–86 | 2.7 | 16.6–17.2 | B |
| 80–82 | 2.3 | 16.0–16.4 | B− |
| 77–79 | 2.0 | 15.4–15.8 | C+ |
| 73–76 | 1.7 | 14.6–15.2 | C |
| 70–72 | 1.3 | 14.0–14.4 | C− |
| 67–69 | 1.0 | 13.4–13.8 | D+ |
| 60–66 | 0.7 | 12.0–13.2 | D |
| 0–59  | 0.0 | 0.0–11.8 | F |

---

## Auto-Excellence Highlight

When `GradeService.create_grade()` records an A or A+ grade, it automatically creates a `Highlight` record for that student. This surfaces in the student profile view without requiring manual teacher input, and provides a persistent record of academic achievement across semesters.

---

## API Endpoint

```
GET /analytics/student/{student_id}/course/{course_id}/final-grade
    Permission: reports:generate
```

Returns the full structured breakdown payload shown above.

---

## Test Evidence

```
src/backend/tests/test_grades_router.py               CRUD, pagination, permissions
src/backend/tests/test_grade_calculation.py           Algorithm correctness (6 scenarios)
src/backend/tests/test_grade_calculation_fix.py       Multiplier regression tests
src/backend/tests/test_grade_calculation_integration.py  DB-backed integration
```

These run in CI on every push; see [[Quality-Assurance]] for current suite sizes. On the frontend, grade entry and offline sync live in the `useGradeEntrySync` hook (extracted from `GradingView` in v1.18.42, with its own tests). Since v1.18.45 the grading view fetches all of a student's courses in **one request** instead of one per course.

---

← [[Data-Model]] | Next: [[Analytics-and-Predictive-Modelling]] →
