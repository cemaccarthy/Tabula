# Tabula

A spreadsheet app for iPad, phone and computer, styled like a terminal. It is the sister app of [mdnotes](https://github.com/cemaccarthy/mdnotes2), with the same themes, typefaces, sidebar, settings and GitHub syncing, but for sheets instead of notes.

It's a single `index.html` file. Your sheets live in **a GitHub repository you own**, as plain `.csv` files. The app keeps a working copy, so it opens quickly and works offline.

---

## Setting up

### 1. Put the app online
1. In this repository on github.com, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick the branch that holds `index.html` and the folder `/ (root)`, then **Save**.
3. After a minute, open `https://<you>.github.io/Tabula/`. On an iPad, use Safari's **Share → Add to Home Screen**.

### 2. Create a repository for your sheets
Create a new **private** repository, for example `my-sheets`. It can be empty. Keep it separate from this one, because a repository that hosts a public app is not a place for private figures.

A repository that already holds mdnotes notes works too: Tabula only shows `.csv` files and leaves everything else alone.

### 3. Create an access key
1. On GitHub, go to **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Under **Repository access**, choose **Only select repositories** and pick your sheets repository.
3. Under **Permissions → Repository permissions**, set **Contents** to **Read and write**. Nothing else is needed.
4. Generate the key and copy it. It starts with `github_pat_`.

### 4. Link it in the app
Open Tabula, tap **link github repository**, paste the key and enter the repository as `owner/name`. If the repository is empty, the app offers to add two **guide sheets** to try things on.

As in mdnotes, up to **three** repositories can be linked, and you switch between them on the launch screen or in Settings → GitHub.

---

## Using it

| To… | Do this |
|---|---|
| Fill a cell | Select it and type. Return goes down, Tab goes right. |
| Edit a cell | Double-click it, or press Return or `F2`. On a touch screen, tap the selected cell again. |
| Calculate | Start with `=`, for example `=B2*1.2` or `=SUM(B2:B9)`. Tap or drag over cells to put them in the formula. |
| Fill a series | Drag the dot at the corner of the selection. With a finger, the dot makes the selection bigger; then use **Cells → Fill**. |
| Insert, delete or sort | The **Cells** button, or right-click. |
| Resize a column | Drag its edge. Double-click the edge to fit the contents. |
| Keep the first row in view | **Header** |
| See a clean table | **Read** |
| Print, or save as PDF | The PDF button or `⌘⇧P`, which opens the browser's print sheet |

**What you type is understood** as a number (`12.5`), money (`$5`, `€5`), a percentage (`20%`), a date (`2026-12-31`), a time (`14:30`) or `TRUE`/`FALSE`. Codes such as `007` stay as text. Start with `'` to keep anything as text.

### Functions
There are 95, listed with examples in the **Functions** tab:

- **Sums & statistics:** SUM, AVERAGE, COUNT, COUNTA, COUNTBLANK, MIN, MAX, MEDIAN, MODE, LARGE, SMALL, RANK, STDEV, STDEVP, VAR
- **Sums with conditions:** SUMIF, SUMIFS, COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, SUMPRODUCT
- **Maths:** ROUND, ROUNDUP, ROUNDDOWN, INT, CEILING, FLOOR, ABS, SIGN, PRODUCT, MOD, QUOTIENT, POWER, SQRT, EXP, LN, LOG, PI, SIN, COS, TAN, RADIANS, DEGREES, RAND, RANDBETWEEN
- **Logic:** IF, IFS, SWITCH, IFERROR, IFNA, AND, OR, NOT, ISBLANK, ISNUMBER, ISTEXT, ISERROR
- **Lookup:** VLOOKUP, HLOOKUP, XLOOKUP, MATCH, INDEX, CHOOSE, ROWS, COLUMNS
- **Text:** CONCAT, TEXTJOIN, LEFT, RIGHT, MID, LEN, UPPER, LOWER, PROPER, TRIM, SUBSTITUTE, FIND, SEARCH, REPT, EXACT, TEXT, VALUE
- **Dates:** TODAY, NOW, DATE, YEAR, MONTH, DAY, WEEKDAY, HOUR, MINUTE, DAYS, EDATE, EOMONTH

### Keys
`⌘` is Ctrl on a PC keyboard.

`⌘K` search · `⌘E` edit/read · `⌘⇧F` full screen · `⌘S` save now · `⌘Z` / `⌘⇧Z` undo/redo · `⌘C` `⌘X` `⌘V` copy, cut, paste · `⌘D` fill down · `⌘A` select all · `⌘B` `⌘I` `⌘U` bold, italic, underline · `⌘⇧X` strikethrough · `⌘⇧P` PDF · `⌘` + arrow jumps · Shift + arrow selects · `F4` switches the dollars in `$A$1`

---

## How sheets map to the repository

| In the app | In the repository |
|---|---|
| A folder | A folder. An empty one gets a hidden `.gitkeep` file. |
| A sheet | A `.csv` file. Formulas are kept as you typed them (`=SUM(A1:A9)`). |
| Colours, number formats, column widths, header row | `.tabula.json` at the top of the master folder |
| Pins, manual order, dates | `.tabula.json` too |
| Deleting a sheet | The file is removed. It can still be recovered from the repository's history. |

To give someone the results instead of the formulas, use **⋯ → Export as .csv (results only)**.

## Saving and syncing

- Changes are committed a few seconds after you stop. You can change the pause, or turn automatic saving off, in **Settings → GitHub**.
- Changes made elsewhere are picked up when the app opens, when you return to it, and while it's open.
- Offline, keep working. Changes upload once you're back online.
- If a sheet was changed in two places, both sets of changes are combined row by row. If the same row was changed in both, the newer version of the sheet is kept. An older version that had already been saved to GitHub stays in the repository's history; one that hadn't is lost.

## Limits

- One sheet per file, up to 702 columns (`ZZ`) and 100,000 rows. Formulas can't refer to other sheets.
- No charts, merged cells, filters or `.xlsx` files yet. Export from Excel, Numbers or Google Sheets as CSV to bring data in.

## Privacy

There is no server and no tracking. The app talks to `api.github.com` with your key, and to Google Fonts if you choose a web typeface. The key is stored in the browser on your device, so use a key that covers only your sheets repository.
