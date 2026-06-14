# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a single self-contained HTML file (`EVIDENCIJA 2026_html.html`) — a personal finance and work-hours tracking app in Serbian. There is no build system, no package manager, and no external dependencies beyond Chart.js loaded from CDN. Open the file directly in any modern browser to run it.

## Architecture

The entire application lives in one file with three embedded sections:

1. **`<style>`** — minified CSS using CSS custom properties (`--bg1`, `--bg2`, `--bg3`, `--tx1`, `--tx2`, `--br`, `--acc`, etc.) with automatic dark mode via `@media(prefers-color-scheme:dark)`. Accent color is `#7F77DD` (purple).

2. **`<body>`** — HTML structure for two top-level tabs (`💰 Prihodi` / `🕐 Radni sati`), each with its own sub-tabs and sections rendered imperatively by JS.

3. **`<script>`** — vanilla JS, no frameworks. All logic is in this single block.

### JavaScript Architecture

**State** is held in module-level variables:
- `plata[]` — salary entries (localStorage key `p26`)
- `dod[]` — additional income entries (localStorage key `d26`)
- `kurs` — EUR→RSD exchange rate (localStorage key `k26`)
- `barCh`, `pieCh` — Chart.js instances (destroyed and recreated on each render)
- Per-month work hours stored as `sati_YYYY_M` keys in localStorage

**Data models:**

Salary entry (`plata`):
```js
{ id, datum, opis, valuta, neto, iznos_rsd, tip, period }
// tip: "AK" (akontacija/advance), "TR" (transfer), "KO" (cash)
// period: "MM/YY"
```

Additional income entry (`dod`):
```js
{ id, klijent, predmet, datum, datum_isplate, iznos, placeno }
```

Monthly work hours (per-day array stored in localStorage as JSON):
```js
[{ tip, od, do }]
// tip: "R" (radni), "V" (vikend), "P" (praznik), "G" (godišnji odmor), "S" (slobodan), "B" (bolovanje)
```

**Render pattern:** Every mutation calls a `render*()` function that wipes and rewrites the target DOM node (`innerHTML`). There is no virtual DOM or diffing. Charts are recreated from scratch each render by calling `new Chart(...)` after destroying the previous instance.

**Persistence pattern:** Every save goes through a try/catch writing to localStorage (e.g., `svP()` saves `plata`, `svD()` saves `dod`, `svK()` saves `kurs`). Data is loaded once on `DOMContentLoaded`.

**Migration:** `migratePlata()` runs at startup to fix legacy localStorage entries (backfills `period` and `tip` fields).

### Key helper functions

| Function | Purpose |
|---|---|
| `fR(n)` | Format number as RSD currency string |
| `fD(d)` | Format ISO date as `DD.MM.YYYY.` |
| `fSati(h)` | Format decimal hours as `HH:MM` |
| `calcSati(od, do)` | Parse `HH:MM` strings and return decimal hours worked |
| `nI(arr)` | Return `max(id) + 1` for new entries |
| `gM(date)` | Return 0-based month index from a date string |

### Section rendering functions

| Function | Renders |
|---|---|
| `renderDash()` | Dashboard cards + monthly bar chart |
| `renderPlata()` | Salary table with monthly totals |
| `renderDod()` | Additional income table |
| `renderAnaliza()` | Doughnut chart + client breakdown |
| `renderSati()` | Monthly hours table with inline time inputs and day-type selects |

### Color palette

```js
const PCLR = "#7F77DD";  // salary / primary
const DCLR = "#EF9F27";  // additional income / secondary
const PC = ["#7F77DD","#1D9E75","#EF9F27","#D85A30","#378ADD","#D4537E","#639922"]; // chart series
```

## Making Changes

- All changes are made directly in `EVIDENCIJA 2026_html.html`.
- CSS is minified in `<style>` — maintain that style when adding new rules, or expand to readable CSS and re-minify when done.
- JavaScript is readable (not minified) — keep it that way.
- Chart.js version is pinned at `4.4.1` via CDN (`cdnjs.cloudflare.com`). Do not change the CDN URL without verifying the API is compatible.
- UI text is Serbian (Latin script). Keep all labels, placeholders, and messages in Serbian.
- The app uses no TypeScript, no linting toolchain, and no test runner. Verify changes by opening the file in a browser.
