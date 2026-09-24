# Internationalisation (EN/EL)

← [[Deployment-Modes]] | Next: [[Quality-Assurance]] →

---

## Design Principle

Bilingualism is **enforced at every tier** — not a translation layer applied after the fact. English/Greek parity is verified by automated tests at pre-commit time and in CI. Any merge that breaks the parity fails the pipeline.

---

## Translation Architecture

All UI text passes through `i18next` / `react-i18next`. Translations are **JavaScript modules**, split into **24 namespaces** per language:

```
src/frontend/src/locales/
├── en.js / el.js          # legacy flat "translation" namespace
├── en/
│   ├── analytics.js      ├── dashboard.js     ├── offline.js
│   ├── attendance.js     ├── errors.js        ├── rbac.js
│   ├── auth.js           ├── export.js        ├── reports.js
│   ├── calendar.js       ├── feedback.js      ├── search.js
│   ├── common.js         ├── grades.js        ├── semesterArchive.js
│   ├── controlPanel.js   ├── help.js          ├── students.js
│   ├── courses.js        ├── messages.js      ├── system.js
│   ├── customReports.js  ├── notifications.js └── utils.js
└── el/
    └── ... (exact mirror)
```

`src/frontend/src/translations` aggregates the modules, and `src/frontend/src/i18n/config.ts` registers each one as an i18next namespace. The `export-admin` feature also has its own `locales/` folder.

---

## Usage Pattern in Components

All UI text uses the `useTranslation` hook. Hardcoded strings are **forbidden**. ESLint's `i18next/no-literal-string` rule flags them, and ESLint also runs over all locale files, where duplicate keys are errors. In v1.18.42, 128 duplicate keys were removed: in each case a second definition had silently replaced the first.

```tsx
// ❌ FORBIDDEN
<button>Save</button>
<p>Student not found</p>

// ✅ REQUIRED
const { t } = useTranslation();
return <button>{t('common.save')}</button>;
```

Language switching is global and instant: the entire UI re-renders when the user toggles EN/EL. The language is detected from `localStorage` first, then the browser, and the choice is saved back to `localStorage`.

---

## Parity Enforcement

### Vitest Suite

`src/frontend/src/i18n/__tests__/translations.test.ts` verifies that both languages contain exactly the same key set:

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

In v1.18.32, a code change added 43 new analytics keys in English without the matching Greek keys. The parity check caught this before merge, and the keys were added to `el/analytics.js` in the same commit.

Parity cannot catch **missing keys that are missing in both languages**, or English text that never goes through `t()`. Several such gaps were found by hand and fixed: about 35 Import/Export keys and untranslated attendance-calendar toasts (v1.18.42), and the database-unavailable error message (v1.18.41).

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

The service is constructed with `language="en"` or `language="el"` (from the export endpoint's `language` query parameter) and uses the matching strings for every PDF/Excel header and label.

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

- `docs/user/ΓΡΗΓΟΡΗ_ΕΚΚΙΝΗΣΗ.md` — Οδηγός γρήγορης εκκίνησης
- `docs/user/ΟΔΗΓΟΣ_ΧΡΗΣΗΣ.md` — Πλήρες εγχειρίδιο χρήστη
- `docs/user/RBAC_GUIDE_EL.md` — Οδηγός ρόλων & δικαιωμάτων

---

← [[Deployment-Modes]] | Next: [[Quality-Assurance]] →
