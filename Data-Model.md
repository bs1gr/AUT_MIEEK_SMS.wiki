# Data Model

← [[Architecture]] | Next: [[Grading-Engine]] →

---

## Overview

The persistence layer uses **28 SQLAlchemy ORM models** in `src/backend/models.py`. The academic core entities extend `SoftDeleteMixin`, which adds a nullable `deleted_at` timestamp. Deleted records are hidden from application queries but kept in the database for audit purposes. Schema changes are made **only** with Alembic migrations.

| Area | Models |
|---|---|
| Academic core | `Student`, `Course`, `CourseEnrollment`, `Grade`, `Attendance`, `DailyPerformance`, `Highlight`, `StudentCoursePerformance` |
| Semester archive | `SemesterArchiveExport` |
| Users & auth | `User`, `RefreshToken`, `AuditLog` |
| RBAC | `Role`, `Permission`, `RolePermission`, `UserRole`, `UserPermission` |
| Notifications | `Notification`, `NotificationPreference` |
| Import / export | `ImportJob`, `ImportRow`, `ExportJob`, `ImportExportHistory` |
| Search & reporting | `SavedSearch`, `Report`, `ReportTemplate`, `GeneratedReport`, `CustomDashboard` |

---

## Core Entity Relationships

```
User ─────────────────── UserPermission ──────── Permission
 │                                                    │
 │                        RolePermission ─────────── Role
 │
Student ──────────────── CourseEnrollment ────────── Course
 │                                                    │
 ├── Grade                                            │
 │   (assignment_name, category, grade,               │
 │    max_grade, weight, date_assigned,               │
 │    date_submitted, notes)                          │
 │                                                    │
 ├── Attendance                                       │
 │   (date, status, period_number, notes)             │
 │                                                    │
 ├── DailyPerformance                                 │
 │   (date, category, score, max_score, notes)        │
 │                                                    │
 ├── Highlight                                        │
 │   (semester, rating, category, text, is_positive)  │
 │                                                    │
 └── AuditLog
     (action, resource, old_values, new_values,
      user_id, timestamp, request_id)
```

---

## Model Reference

### Student

| Column | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `first_name` | String(100) | |
| `last_name` | String(100) | |
| `email` | String(255) | Unique · Indexed |
| `student_id` | String(50) | Unique · Indexed |
| `enrollment_date` | Date | Indexed |
| `is_active` | Boolean | Indexed |
| `father_name` | String(100) | |
| `mobile_phone` | String(30) | |
| `health_issue` | Text | |
| `academic_year` | String(2) | Indexed |
| `class_division` | String(50) | Indexed |
| `deleted_at` | DateTime(tz) | SoftDelete |

Composite index: `(is_active, email)` — powers the active-student dashboard count.

---

### Grade

| Column | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `student_id` | FK → students | Indexed |
| `course_id` | FK → courses | Indexed |
| `assignment_name` | String(200) | |
| `category` | String(100) | Indexed — maps to evaluation rule |
| `grade` | Float | |
| `max_grade` | Float | default 100.0 |
| `weight` | Float | default 1.0 — intra-category weight |
| `date_assigned` | Date | Indexed |
| `date_submitted` | Date | Indexed |
| `notes` | Text | |
| `deleted_at` | DateTime(tz) | SoftDelete |

Composite indexes:
- `(student_id, course_id)` — grade lookup per enrollment
- `(student_id, category)` — category-level grade filtering

```python
@property
def percentage(self) -> float:
    return (grade / max_grade) * 100 if max_grade > 0 else 0.0
```

---

### Course

| Column | Type | Notes |
|---|---|---|
| `id` | Integer PK | |
| `course_code` | String(20) | Unique · Indexed |
| `course_name` | String(200) | |
| `semester` | String(50) | Indexed |
| `credits` | Integer | default 3 |
| `evaluation_rules` | JSON | defines grading components |
| `absence_penalty` | Float | points per unexcused absence |
| `is_active` | Boolean | Indexed |
| `hours_per_week` | Float | default 3.0 |
| `teaching_schedule` | JSON | |
| `deleted_at` | DateTime(tz) | SoftDelete |

The `evaluation_rules` JSON column is the heart of the grading system — it defines the categories, weights, and multipliers used by the [[Grading-Engine]].

---

### Attendance

| Column | Type | Notes |
|---|---|---|
| `student_id` | FK → students | Indexed |
| `course_id` | FK → courses | Indexed |
| `date` | Date | Indexed |
| `status` | String(20) | `Present`, `Absent`, `Late`, `Excused` |
| `period_number` | Integer | default 1 |
| `notes` | Text | |

Composite indexes (critical for date-range calendar queries):
- `(student_id, date)`
- `(course_id, date)`
- `(student_id, course_id, date)`

---

### DailyPerformance

Tracks in-class scored participation beyond the binary present/absent model.

| Column | Type | Notes |
|---|---|---|
| `student_id` | FK → students | Indexed |
| `course_id` | FK → courses | Indexed |
| `date` | Date | Indexed |
| `category` | String(100) | Indexed (e.g., "Oral Participation") |
| `score` | Float | 0 – max_score |
| `max_score` | Float | default 10.0 |

When a course evaluation rule specifies `multiplier > 1.0` for a category, DailyPerformance scores in that category carry extra weight in the final grade calculation.

---

### RBAC Models

| Model | Purpose |
|---|---|
| `Permission` | `resource:action` string (e.g., `grades:edit`) |
| `Role` | Named role (`admin`, `staff`, `teacher`, `student`) |
| `RolePermission` | Many-to-many: Role → Permission |
| `UserRole` | Many-to-many: User → Role |
| `UserPermission` | Direct grant: User → Permission (with optional `expires_at`) |

See [[Role-Based-Access-Control]] for the 54 seeded permissions.

---

## Soft Delete Pattern

```python
class SoftDeleteMixin:
    deleted_at = Column(DateTime(timezone=True), nullable=True, index=True)

    def mark_deleted(self) -> None:
        self.deleted_at = datetime.now(timezone.utc)
```

All service-layer queries add `.filter(Model.deleted_at.is_(None))` automatically. Deleted records are never physically removed — they remain available for audit trail and grade dispute resolution.

---

## Database Connection Configuration

| Profile | Engine | Pool |
|---|---|---|
| Development / Lite / Docker default | `sqlite:///…` | NullPool, `check_same_thread=False` (no "database is locked" errors) |
| Docker prod / QNAP | `postgresql://...` | pool_size=20, max_overflow=10, pool_pre_ping=True, pool_recycle=3600 s, connect_timeout=5 s |

`pool_pre_ping` detects stale connections before they are used, for example after PostgreSQL restarts. The 5-second `connect_timeout` makes an unreachable database fail fast with `503 DATABASE_UNAVAILABLE` instead of hanging on the OS TCP timeout (v1.18.41).

---

← [[Architecture]] | Next: [[Grading-Engine]] →
