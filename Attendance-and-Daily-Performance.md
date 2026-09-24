# Attendance and Daily Performance

← [[Role-Based-Access-Control]] | Next: [[Reporting-and-Export]] →

---

## Attendance Data Model

Attendance records support four status values:

| Status | Meaning |
|---|---|
| `Present` | Student attended |
| `Absent` | Unexcused absence |
| `Late` | Arrived after class start |
| `Excused` | Excused absence (medical, etc.) |

The `period_number` field supports institutions that track multiple periods per teaching day.

Three composite database indexes ensure sub-millisecond lookups for the attendance calendar:

```sql
INDEX idx_attendance_student_date        (student_id, date)
INDEX idx_attendance_course_date         (course_id, date)
INDEX idx_attendance_student_course_date (student_id, course_id, date)
```

---

## Absence Penalty

When a course defines `absence_penalty > 0`, the grading engine deducts that many percentage points per **unexcused** absence from the raw final grade. Late and Excused records do not trigger the penalty. The result is clamped to zero — see [[Grading-Engine]].

---

## Enhanced Attendance Calendar

`EnhancedAttendanceCalendar.tsx` renders a monthly calendar view with colour-coded cells:

- **Green cell** — Present
- **Red cell** — Absent
- **Orange cell** — Late
- **Grey cell** — Excused

**Features:**
- Click any cell → inline status editor opens
- **Bulk mark** — mark the entire class Present for a session in one click
- Per-student override — change an individual's status after bulk mark
- **Export to CSV** for the displayed month

---

## Offline Attendance Queue

A critical usability feature for classrooms with unreliable WiFi. The offline queue (`src/frontend/src/features/attendance/utils/offlineAttendanceQueue.ts`) uses browser **IndexedDB** as a persistent local store:

```
Teacher marks attendance offline
         │
         ▼
Record written to IndexedDB queue
         │
    (network disconnected)
         │
    Network reconnects
         │
         ▼
Queue is drained to the API (in submission order)
         │
         ├─ Server accepts → item removed from queue
         └─ Server conflict → item discarded + warning notification
```

The save, offline-sync, and autosave logic lives in the `useAttendanceSaveSync` hook (extracted from `AttendanceView` in v1.18.37 and covered by its own tests). Since v1.18.42, save errors and course-selection messages in the calendar are translated for Greek users instead of appearing as raw English toasts.

The same offline-first pattern is implemented for:
- **Grade submission** (`offlineGradesQueue.ts`, driven by the `useGradeEntrySync` hook)
- **Student record updates** (online sync on reconnect)

A visual **Offline Banner** appears at the top of the UI whenever the browser loses connectivity, so teachers always know when they are in offline mode.

---

## Daily Performance Tracking

`DailyPerformance` tracks **scored in-class participation** beyond the binary present/absent model. This is used for categories such as:

- Oral participation
- Lab work quality
- In-class exercises
- Group work contribution

```python
class DailyPerformance(SoftDeleteMixin, Base):
    category    = Column(String(100))  # e.g., "Oral Participation"
    score       = Column(Float)        # 0 – max_score
    max_score   = Column(Float, default=10.0)

    @property
    def percentage(self) -> float:
        return (score / max_score) * 100 if max_score > 0 else 0.0
```

When a course evaluation rule sets `multiplier > 1.0` for a category, DailyPerformance records in that category receive proportionally higher weight in the [[Grading-Engine]] weighted average.

---

## Special Participation Categories (v1.18.21+)

Added in v1.18.21: weighted special participation options with custom scoring displays. Teachers can define institution-specific participation categories (e.g., "Χειρόγραφη Εργασία" — handwritten assignment) with custom display labels in both EN and EL. The `i18n` key mapping ensures labels appear correctly in the attendance view and grade breakdown.

---

## API Endpoints

| Method | Path | Permission | Description |
|---|---|---|---|
| `POST` | `/attendance/` | `attendance:edit` | Mark a single attendance record |
| `GET` | `/attendance/` | `attendance:view` | List attendance with filters |
| `GET` | `/attendance/{id}` | `attendance:view` | Read one record |
| `GET` | `/attendance/student/{student_id}` | `students:view` (self-access allowed) | A student's attendance |
| `GET` | `/attendance/course/{course_id}` | `courses:view` | A course's attendance |
| `GET` | `/attendance/date/{date}/course/{course_id}` | `attendance:view` | One session (calendar cell) |
| `GET` | `/attendance/stats/student/{sid}/course/{cid}` | `students:view` | Attendance statistics |
| `PUT` | `/attendance/{id}` | `attendance:edit` | Update attendance status |
| `DELETE` | `/attendance/{id}` | `attendance:delete` | Soft-delete an attendance record |
| `POST` | `/attendance/bulk/create` | `attendance:edit` | Bulk mark for an entire class |

All paths are under `/api/v1`.

---

← [[Role-Based-Access-Control]] | Next: [[Reporting-and-Export]] →
