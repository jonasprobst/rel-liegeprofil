# Liegeprofil

**App:** https://jonasprobst.github.io/rel-liegeprofil/

A small web app that plots lying-down episodes per day from the Excel output of the
R function *cavallo* (one row per calendar day, time of day on the x axis).
Everything runs in the browser: the Excel file is never uploaded anywhere.

## How to use

1. Open the app and click **Choose file** (or drop a file on the dashed box).
   `.xlsx` and `.xls` both work.
2. **Register** picks the worksheet to plot. *Y axis stats* is selected automatically when
   the file has it. *X axis stats*, *Z axis stats* and *Records* work too; registers without
   episode times (*Summary*, *Small gaps*) show a note instead of a plot.
3. Edit the **Title** if you like. It is filled in from the horse's name and the number of
   recorded days.
4. **Download PNG** saves a high-resolution image (3×); **SVG** saves a vector graphic for
   Word, PowerPoint or Illustrator.

### Settings

- **Language of the plot**: German or English labels.
- **Bar colour**.
- **Minimum bar width**: lying episodes are often under a minute, which would be thinner than a
  pixel on a 24-hour axis, so bars are drawn at least this wide. Hover a bar to see its exact
  start, end and duration.
- **Label episodes shorter than … min**: episodes shorter than this get their duration written
  next to the bar (e.g. `49 s`, `1:17 min`); longer episodes are drawn without a label. Bars
  that touch on screen share one label (`36 s + 1:00 min`). Default 10 min; 0 hides all labels.
- **Merge episodes with breaks up to … s**: episodes separated by a break no longer than this
  (default 30 s) are treated as one event, from the start of the first to the end of the last,
  so the bar and its label include the short break. The hover text lists the merged phases
  (e.g. `Phases 4+5`). Set it to 0 to keep every episode separate. The total lying time under
  the plot always counts the episodes themselves, without the breaks.
- **Show dates next to weekdays**.
- **Shade times without recording**: hatched grey areas before the first record, after the last
  record and during logger breaks (read from the *Summary* register), so “no bar” and
  “no data” can be told apart.

Settings are remembered in the browser.

## What the app reads

- Episode register: a header row with the columns `start` and `end` (Excel date/time values);
  an optional `phase` column is shown in the hover text. For *Records*, rows are grouped by
  `phase` and the first and last `timestamp` of each phase are used.
- *Summary* register (optional): `Lying down phases for <name>`, `First record`, `Last record`,
  and `Break N start` / `Break N end`.

Episodes that cross midnight are split over the two days. Times are shown exactly as they
are in the Excel file (no time-zone conversion).

## Hosting

The app is served by GitHub Pages from the `gh-pages` branch of this repository
(`index.html` in the root). Push changes to `gh-pages` and the site updates within a minute.

The page loads the Excel reader [SheetJS](https://sheetjs.com) from its CDN, so it needs an
internet connection when it is opened.
