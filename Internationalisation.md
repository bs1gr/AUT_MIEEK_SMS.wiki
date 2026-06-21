# Internationalisation (EN/EL)

← [[Deployment-Modes]] | Next: [[Quality-Assurance]] →

---

## Design Principle

Bilingualism is **enforced at every tier** — not a translation layer applied after the fact. English/Greek parity is verified by automated tests at pre-commit time and in CI. Any merge that breaks the parity fails the pipeline.

---

## Translation Architecture

All UI text passes through `react-i18next`. Translation files are split into **18 namespaces**, one per feature domain:

```
src/frontend/src/i18n/locales/
├── en/
│   ├── common.json
│   ├── students.json
│   ├── courses.json
│   ├── grades.json
│   ├── attendance.json
│   ├── analytics.json
│   ├── dashboard.json
│   ├── reports.json
│   ├── auth.json
│   ├── rbac.json
│   ├── notifications.json
│   ├── search.json
│   ├── export.json
│   ├── import.json
│   ├── settings.json
│   ├── errors.json
│   ├── calendar.json
│   └── help.json
└── el/
    └── ... (exact mirror — 18 files)
```

---

## Usage Pattern in Components

All UI text uses the `useTranslation` hook. Hardcoded strings are **forbidden** and caught by the ESLint configuration:

```tsx
// ❌ FORBIDDEN
<button>Save</button>
<p>Student not found</p>

// ✅ REQUIRED
const { t } = useTranslation();
return <button>{t('common.save')}</button>;
```

Language switching is global and instant — the entire UI re-renders when the user toggles EN/EL. The selection is persisted in `localStorage`.

---

## Parity Enforcement

### Vitest Suite

A Vitest test verifies that both language files contain exactly the same key set:

```typescript
it('EN and EL namespaces have identical key sets', () => {
  const enKeys = flattenKeys(enTranslations);
  const elKeys = flattenKeys(elTranslations);
  expect(elKeys).toEqual(enKeys);
});
```

### Pre-commit Gate

`COMMIT_READY.ps1` runs the translation integrity check as one of its quick-mode steps. A commit with missing or extra keys in either language will be blocked locally before it reaches CI.

### Real-World Regression Prevented

In v1.18.32, a code change introduced 43 new analytics keys in the English namespace without adding the corresponding Greek keys. The parity check caught this before merge — the keys were added to `el/analytics.json` in the same commit, and E2E tests confirmed the fix.

---

## Backend Bilingualism

Export services carry inline translation dictionaries so they can generate documents in either language without the React frontend:

```python
TRANSLATIONS = {
    "en": {
        "title": "Analytics Dashboard Report",
        "total_students": "Total Students",
        "average_grade": "Average Grade %",
        ...
    },
    "el": {
        "title": "Αναφορά Αναλυτικών Δεδομένων",
        "total_students": "Σύνολο Φοιτητών",
        "average_grade": "Μέσος Όρος Βαθμού %",
        ...
    }
}
```

Callers pass `lang="en"` or `lang="el"` and the service selects the appropriate strings for all PDF/Excel headers and labels.

---

## Greek PDF Rendering

Greek text in PDFs requires a Unicode-capable font. The `AnalyticsExportService` registers **DejaVuSans TTF** at startup:

```python
fonts_dir = Path(__file__).resolve().parents[1] / "fonts"
pdfmetrics.registerFont(TTFont("DejaVuSans", str(fonts_dir / "DejaVuSans.ttf")))
```

If the font files are absent, the service falls back to Helvetica with a warning. The Lite installer and Docker image both include the DejaVuSans font files in `src/backend/fonts/`.

---

## Greek Documentation

End-user documentation is available in Greek:

- `ΓΡΗΓΟΡΗ_ΕΚΚΙΝΗΣΗ.md` — Οδηγός γρήγορης εκκίνησης
- `ΟΔΗΓΟΣ_ΧΡΗΣΗΣ.md` — Πλήρες εγχειρίδιο χρήστη
- `docs/user/RBAC_GUIDE_EL.md` — Οδηγός ρόλων & δικαιωμάτων

---

← [[Deployment-Modes]] | Next: [[Quality-Assurance]] →
