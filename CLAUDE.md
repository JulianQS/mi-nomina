# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Mi Nómina is a zero-dependency HR tracker for small teams in Colombia. It has two parts:

- **`index.html`** — the entire app. A single-file React 18 app (JSX compiled by Babel Standalone at runtime, styled with Tailwind CDN). Opens directly in a browser — no build step, no server. Data lives in `localStorage` under the key `mi_nomina_db`.

**Mobile / PWA files** (all optional when opening via `file://`):
- `manifest.webmanifest` — install metadata. Named `.webmanifest` because `.gitignore` ignores `*.json`.
- `sw.js` — cache-first service worker. **Bump `CACHE_VERSION` on every deploy.**
- `vendor/` — pinned React 18.3.1, ReactDOM 18.3.1, Babel Standalone 7.26.4 (version in filename). No runtime third-party requests.
- `icons/` — PNG app icons (iOS needs PNG).

New CSS goes in the plain `<style>` block, not Tailwind classes: the inlined Tailwind is a precompiled subset, so unused classes silently do nothing. Hover-only controls must use `.hover-reveal` (visible on touch devices).

## Running the app

```bash
open index.html          # macOS — opens in default browser
python -m http.server    # or serve locally if CORS is a concern
```

## Architecture of `index.html`

The file is a single ~1000-line script block. Sections are marked with `// ── SECTION ───` comments:

| Section | Purpose |
|---|---|
| CONSTANTS | `WAGE_HISTORY` (minimum wage and transport by year — add an entry each January), `MONTHLY_MIN_WAGE` (derived: current year's entry), `MONTHLY_ACCRUAL` |
| STORAGE / MIGRATION | `loadDB()` / `saveDB()` — reads `mi_nomina_db` from localStorage, migrates legacy `pto_db` format |
| DATE HELPERS | Pure functions for month-end dates and accrual counting |
| PTO CALCULATIONS | `calcAccrued`, `calcTaken`, `calcBalance` — all take an `emp` object |
| SALARY HELPERS | `getEffectiveSalary(emp, dateStr)` — walks `salary_history` to find the salary in effect on a given date |
| PAYROLL | `calcPayroll(emp, year, month, half)` — returns a full quincena breakdown |
| PRIMA | `semesters(year)`, `calcPrima(emp, sem)` — prima de servicios per semester |
| CESANTÍAS | `cesantiasPeriod(year)`, `calcCesantias(emp, year)` — annual cesantías + intereses with statutory due dates |
| OBLIGATIONS AGENDA | `obligationKey(type, date)`, `upcomingObligations(emp, count)` — merges all payment obligations into a sorted forward-looking list, filtering paid records |
| FORMATTING | `fmtCOP`, `fmtDate`, etc. |
| SHARED COMPONENTS | `Card`, `Badge`, `StatCard`, `InputField`, `SelectField`, `BottomSheet` |
| Feature components | `EnrollForm`, `SalaryForm`, `PTOForm`, `PTOView`, `PayrollView`, `EmployeeList` |
| App root | `App` — holds `db` state, renders tab navigation |

State is kept entirely in the `App` component. There is no router — tabs (`pto`, `payroll`, `employees`) are controlled by a `tab` state variable.

## Colombia payroll rules encoded in the app

- Monthly min wage: `WAGE_HISTORY[year].minWage` (2026: 1,750,905 COP)
- Transport subsidy: `WAGE_HISTORY[year].transport` (2026: 249,095 COP/month) — only for employees earning ≤ 2× min wage
- Social security deduction: 8% of quincena salary (health 4% + pension 4%)
- PTO accrual: 1.25 days/month (15 days/year), accrued at end of each month
- Prima de servicios: `(monthly_salary + transport_if_eligible) × days / 360`; due Jun 30 (1st sem) and Dec 20 (2nd sem)
- Cesantías: same formula × 360 days/year; deposited to fund by Feb 14 of the following year
- Intereses sobre cesantías: `cesantias × days × 12% / 360`; paid to employee by Jan 31 of the following year

## Updating for a new year

Add the year's entry to `WAGE_HISTORY` near the top of the `<script>` block, add the new year to the quincena year dropdown (search for `2025,2026,2027`), and bump `CACHE_VERSION` in `sw.js` so installed apps update.

## Data schema

See README.md for the full JSON shape. Key points:
- `salary_history` is an array of dated entries; `getEffectiveSalary` picks the most recent entry on or before the target date.
- `is_minimum: true` means the amount is ignored and the `WAGE_HISTORY` minimum wage for the target date's year is used instead, so minimum-wage employees auto-update each year.
- `pto_events` uses negative days (absences); accrual is computed separately.
- `paid_obligations` (optional) is an array of `{ type, key, amount, paidDate }` records. Absence of the field means nothing is marked paid. Used by `upcomingObligations` to filter the agenda. Key format: `"<type>_<YYYY-MM-DD>"` (ISO due date).
