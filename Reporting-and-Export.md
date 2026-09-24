# Reporting and Export

← [[Attendance-and-Daily-Performance]] | Next: [[Deployment-Modes]] →

---

## Custom Report Builder

The report builder (`features/custom-reports/`, backend `routers_custom_reports.py` under `/api/v1/custom-reports`) lets users define and save ad-hoc reports at runtime, with no SQL or code.

### Builder Components

| Component | Description |
|---|---|
| `FieldSelector` | Pick columns from students, grades, attendance, courses |
| `FilterBuilder` | Boolean conditions with operators such as eq, neq, gt, gte, lt, lte, contains, in |
| `SortBuilder` | Multi-column sort with direction |
| `ReportBuilder` | Ties the steps together: preview, then save with name, description, and export format |

The report definition is stored as JSON. `custom_report_generation_service.py` translates it into SQLAlchemy query clauses when the report is generated.

### Report Lifecycle

| Method | Path | Purpose |
|---|---|---|
| `POST` / `GET` | `/custom-reports` | Create / list reports |
| `GET` / `PUT` / `DELETE` | `/custom-reports/{id}` | Read / update / delete |
| `POST` | `/custom-reports/{id}/generate` | Generate as PDF, Excel, or CSV |
| `GET` | `/custom-reports/{id}/generated` | List generated files |
| `GET` | `/custom-reports/{id}/generated/{gid}/download` | Download a generated file |
| `POST` | `/custom-reports/bulk-generate` | Generate several reports at once |
| `GET` / `POST` | `/custom-reports/templates` (+ `/templates/import`) | Template library |

Generated files are stored as `GeneratedReport` rows with an optional `expires_at` for automatic cleanup.

---

## Report Templates

`ReportTemplateBrowserPage.tsx` provides a library of pre-built templates, for example:

- All active students by class division
- Grade average per course
- Attendance summary by month
- At-risk students (grade < 50%)
- Students with > 3 unexcused absences

Templates are localised and appear with Greek names and descriptions in the Greek interface.

---

## Export Scheduler and Email Delivery

`ExportScheduler` (`src/backend/services/export_scheduler.py`) supports automated recurring exports:

- **Scheduling**: daily, weekly, monthly
- **Email delivery** via SMTP — port 465 (SSL) and port 587 (STARTTLS)
- **SMTP persistence**: SMTP settings are written to a sidecar file, so they survive server restarts
- **Email status badge** in the UI: `Active` or `Not configured`

SMTP is configured in **`EmailSettingsPanel`**, which you reach from **System → Control Panel → Maintenance**. Before v1.18.42 the panel existed but had no way to be opened, and an admin-permission bug rejected every genuine administrator.

---

## Async Export for Large Datasets

`AsyncExportService` (`src/backend/services/async_export_service.py`) handles large jobs without blocking the request:

```
1. Client POSTs export request
           │
           ▼
   Server returns HTTP 202 + job_id immediately
           │
           ▼
   Background task processes the export
           │
           ▼
   Client polls GET /jobs/{job_id}
           │
       (completed)
           ▼
   Client downloads the result
```

The **Export Center** (`features/export-admin/`) lists jobs, their status, and the scheduled exports.

---

## Export Endpoints

| Format | Endpoint | Library | Notes |
|---|---|---|---|
| PDF (analytics dashboard) | `POST /analytics/export/pdf?language=el` | reportlab 4.4 | DejaVuSans Unicode font; fully bilingual |
| Excel (analytics dashboard) | `POST /analytics/export/excel?language=el` | openpyxl 3.1 | Styled headers; multiple sheets |
| Students | `GET /export/students/excel`, `/export/students/csv` | openpyxl / csv | UTF-8 BOM for CSV |
| Everything | `GET /export/all/zip` | zipfile | Bulk archive |
| Custom report | `POST /custom-reports/{id}/generate` | reportlab / openpyxl / csv | CSV headers always present (fixed in v1.18.26) |

---

## Bilingual Export

Analytics exports take a `language` query parameter (`en` / `el`) and a `timezone` (default `Europe/Athens`). With `language=el`, the document is entirely in Greek:

| Field | English | Greek |
|---|---|---|
| Document title | Analytics Dashboard Report | Αναφορά Αναλυτικών Δεδομένων |
| Summary section | Summary Statistics | Στατιστικά Σύνοψης |
| Column: students | Total Students | Σύνολο Φοιτητών |
| Column: courses | Total Courses | Σύνολο Μαθημάτων |
| Column: avg grade | Average Grade % | Μέσος Όρος Βαθμού % |

The font registration step is critical for Greek. The DejaVuSans TTF is loaded at service start-up; without it, reportlab falls back to Helvetica and Greek characters render as black squares.

---

## Backups and Restore

Backups are managed from **System → Dev Tools** and the Control Panel:

- **SQLite**: file-level backups
- **PostgreSQL**: **data-only, COPY-format** backups. They restore in-app without `psql` and are parsed structurally, so backup contents can never run as SQL (v1.18.44). CI tests the round trip against a real PostgreSQL service
- **Encrypted backups**: AES-256-GCM (`BackupServiceEncrypted`), with keys derived by PBKDF2-HMAC
- Path-containment checks on every backup filename; retention pruning keeps the 10 most recent backups by default
- Restoring requires the `backups:restore` permission

---

← [[Attendance-and-Daily-Performance]] | Next: [[Deployment-Modes]] →
