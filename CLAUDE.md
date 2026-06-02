# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-file, zero-dependency personal finance and time-tracking web app in Serbian. The entire application lives in `EVIDENCIJA 2026_html.html` — HTML, CSS, and JavaScript in one file (~682 lines). No build step. No package manager. No backend.

## Running the app

Open `EVIDENCIJA 2026_html.html` directly in a browser. Chart.js is loaded from CDN (`cdnjs.cloudflare.com`), so an internet connection is needed on first load. All data persists in `localStorage`.

To clear state and start fresh, run in the browser console:
```js
['p26','d26','k26','sati_norma'].forEach(k=>localStorage.removeItem(k));
// Also clear monthly hours: sati_2026_0 through sati_2026_11
for(let m=0;m<12;m++) localStorage.removeItem(`sati_2026_${m}`);
location.reload();
```

## Architecture

The app has two top-level tabs driven by `data-app` attributes on `.app-tab` buttons, toggling `#app-prihodi` and `#app-sati` sections.

**Prihodi (Income) tab** has four sub-tabs: Dashboard, Plata, Dodatni prihodi, Analiza — toggled similarly via `data-tab` and `#panel-*` divs.

**State management pattern** — no framework, no reactivity layer:
1. Mutate the in-memory global (`plata`, `dod`, `kurs`, etc.)
2. Persist to `localStorage` via a save helper (`svP()`, `svD()`, `svK()`, `saveMonth()`)
3. Call the relevant render function(s) to rebuild DOM from scratch

Every render function (`renderDash`, `renderPlata`, `renderDod`, `renderAnaliza`, `renderSati`) fully replaces its target element's `innerHTML`. Chart.js instances (`barCh`, `pieCh`) are destroyed and recreated on each render.

## Data model

### localStorage keys

| Key | Contents |
|-----|----------|
| `p26` | `plata[]` — salary entries |
| `d26` | `dod[]` — additional income jobs |
| `k26` | exchange rate (number, default 117 RSD/EUR) |
| `sati_YYYY_M` | monthly hours array for that year/0-based month |
| `sati_norma` | daily work norm hours (default 8) |

### Plata entry shape
```js
{ id, datum, opis, valuta, neto, iznos_rsd, tip, period }
// tip: "TR" (bank transfer) | "KO" (cash) | "AK" (advance)
// period: "MM/YY" string, e.g. "05/26"
// iznos_rsd = neto if valuta==="RSD", or neto*kurs if valuta==="EUR"
```

### Dodatni prihodi entry shape
```js
{ id, kupac, folder, datum, predato, iznos, naplaceno, opis }
// naplaceno: boolean — drives "čeka naplatu" vs collected totals
```

### Sati (hours) entry shape
```js
{ d, tip, dolazak, odlazak, napomena }
// tip: "radni" | "vikend" | "praznik" | "godisnjiOdmor" | "slobodan" | "bolovanje"
// dolazak/odlazak: "HH:MM" strings
```

## Key functions

| Function | Purpose |
|----------|---------|
| `calcSati(dol, odl)` | Returns decimal hours between two "HH:MM" strings, or null |
| `fR(n)` | Formats a number as Serbian locale RSD string |
| `fD(d)` | Converts ISO date `"YYYY-MM-DD"` → `"DD.MM.YYYY."` |
| `fSati(h)` | Converts decimal hours → `"H:MM"` string |
| `perToMi(per)` | Parses `"MM/YY"` period string → 0-based month index |
| `migratePlata(entries)` | Upgrades old localStorage entries missing `tip`/`period` fields |
| `buildEmpty(y, m)` | Creates a fresh month array with weekends auto-detected |
| `nI(array)` | Returns next available integer id for an array |

## Conventions

- **Colors** are centralized: `PCLR` (`#7F77DD`) for salary, `DCLR` (`#EF9F27`) for additional income, `#1D9E75` for positive/collected, `#D85A30` for pending/negative. `PC[]` is the palette for charts.
- **CSS** uses `--acc` (`#7F77DD`) as the accent color throughout via CSS custom properties. Dark mode is automatic via `@media (prefers-color-scheme: dark)`.
- **IDs follow a naming scheme**: `btn*` for buttons, `form*` for form containers, `panel-*` for sub-tab panels, `*Tbl` for table containers.
- **Edit state** for forms is tracked by `editPId` and `editDId` (null = new, number = edit mode).
- The Sati tab starts at May 2026 (`curMonth=4`, 0-based). `seedMaj()` seeds sample May data only once on first load.
- All UI text is in Serbian. Month/day name arrays (`MONTHS`, `DAYS`) are defined at the top of the script block.
