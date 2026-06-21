# Reporting and Export

← [[Attendance-and-Daily-Performance]] | Next: [[Deployment-Modes]] →

---

## Custom Report Builder

The report builder (`src/backend/routers/routers_custom_reports.py`) allows users to define and save ad-hoc reports at runtime — no SQL or code required.

### Builder Steps

| Step | Component | Description |
|---|---|---|
| 1 | `FieldSelector` | Pick any column from students, grades, attendance, courses |
| 2 | `FilterBuilder` | N-level boolean conditions (AND/OR) with operators: eq, neq, gt, gte, lt, lte, contains, in |
| 3 | `SortBuilder` | Multi-column sort with direction |
| 4 | Preview | Live preview of first 20 rows |
| 5 | Save | Name, description, favourite flag |

The filter tree is serialised to JSON and stored in the database. At report execution time, `custom_report_generation_service.py` translates the tree into SQLAlchemy query clauses and streams the result.

---

## Report Templates

`ReportTemplateBrowserPage.tsx` provides a library of pre-built templates:

- All active students by class division
- Grade average per course
- Attendance summary by month
- At-risk students (grade < 50%)
- Students with > 3 unexcused absences

Templates are localised — they appear with Greek names and descriptions when the user selects the Greek interface.

---

## Export Scheduler

`ExportScheduler` (`src/backend/services/export_scheduler.py`) supports automated recurring reports:

- **Cron expression scheduling**: daily, weekly, monthly
- **Email delivery** via SMTP — supports both port 465 (SSL) and port 587 (STARTTLS)
- **SMTP persistence**: `SmtpOverrideService` writes SMTP credentials to a sidecar JSON file so they survive server restarts
- **Email status badge** in the UI: shows `Active` or `Not configured`

Configuration UI (`EmailConfigPanel`) allows teachers to set up email delivery without touching environment files.

---

## Async Export for Large Datasets

`AsyncExportService` (`src/backend/services/async_export_service.py`) handles large jobs without blocking the request thread:

```
1. Client POSTs export request
           │
           ▼
   Server returns HTTP 202 + job_id immediately
           │
           ▼
   Background asyncio.Task processes the export
           │
           ▼
   Client polls GET /jobs/{job_id}/status
           │
       (completed)
           ▼
   Client downloads GET /jobs/{job_id}/download
```

`ExportPerformanceMonitor` records job duration, row count, and peak memory per job for capacity planning.

---

## Supported Export Formats

| Format | Endpoint | Library | Notes |
|---|---|---|---|
| PDF | `/analytics/export/pdf` | reportlab 4.x | DejaVuSans Unicode; fully bilingual |
| Excel | `/analytics/export/excel` | openpyxl 3.x | Styled headers; multi-sheet |
| CSV | `/analytics/export/csv` | stdlib csv | UTF-8 BOM; timestamp filename |
| PDF (custom report) | `/reports/{id}/export/pdf` | reportlab 4.x | Course notes included |
| CSV (custom report) | `/reports/{id}/export/csv` | stdlib csv | Headers always present (fix: v1.18.26) |

---

## Bilingual Export

All export formats honour a `lang` query parameter:

```
GET /analytics/export/pdf?lang=el
```

Passing `lang=el` produces a fully Greek-language document:

| Field | English | Greek |
|---|---|---|
| Document title | Analytics Dashboard Report | Αναφορά Αναλυτικών Δεδομένων |
| Summary section | Summary Statistics | Στατιστικά Σύνοψης |
| Column: students | Total Students | Σύνολο Φοιτητών |
| Column: courses | Total Courses | Σύνολο Μαθημάτων |
| Column: avg grade | Average Grade % | Μέσος Όρος Βαθμού % |

The font registration step is critical for Greek: DejaVuSans TTF is loaded at service startup. Without it, Greek characters render as black squares in reportlab's default Helvetica fallback.

---

## Encrypted Backups

`BackupServiceEncrypted` (`src/backend/services/backup_service_encrypted.py`):

- Encrypted backup mode (AES via Python `cryptography.Fernet`)
- `.sha256` checksum sidecar for every backup file
- Gzip validation before storing
- Retention pruning via `BACKUP_KEEP_COUNT` environment variable
- Path-containment guards prevent directory traversal in backup filenames

---

← [[Attendance-and-Daily-Performance]] | Next: [[Deployment-Modes]] →
