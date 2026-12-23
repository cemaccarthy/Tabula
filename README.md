# Tabula

**New in v2.2:** **Whole rows and columns are coloured all the way.**
- Colours and other formatting on a whole row, or on the whole sheet, now reach every cell, including empty ones and any you fill in later. Before, they stopped at the last column with something in it.
- Selecting a whole row or column highlights all of it, including the first cell.
- Update Tabula on every device: an older version can remove the formatting of whole rows when it saves.

**New in v2.1:** **Several header rows, footer columns, and dashboards you type into.**
- **Header rows** can be more than one, for example years above quarters. They all stay in view as you scroll down.
- **Footer columns** do the same on the left side, and can also be more than one.
- **Add chart** in Dashboard now makes a chart with numbers you type into it, kept apart from the spreadsheet. **From spreadsheet…** still makes charts that follow cells, and any chart can be switched over in its settings.
- **New sheet** also offers **Dashboard**, for one that needs no spreadsheet at all.
- Update Tabula on every device before you use these. An older version can remove them when it saves.

**New in v2.0:** **Charts, dashboards, merged cells and a real PDF export.**
- **Dashboard**, a new tab beside Edit and Read, shows a sheet's charts as cards you can move, resize and colour. There are 12 kinds; see [Charts](#charts).
- **Filter buttons** narrow every chart made from the same table, for example to one year or quarter.
- **Merge** joins the selected cells into one, and splits them again.
- **PDF export** no longer uses the browser's print sheet. Tabula now makes the PDF file itself, with a preview and its own settings.
- A new guide sheet, **Sales dashboard**, has an example of every kind of chart. If you already use Tabula, add it from **Settings → GitHub**.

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
| Keep rows at the top in view | The **Headers & footers** button (a table with a filled top), then set **Header rows** |
| Keep columns on the left in view | The same button, then set **Footer columns** |
| See a clean table | **Read** |
| Merge cells | Select them, then **Merge** (next to Chart). Press it again to split them. Only the first value is kept. |
| Make a chart | Select a table, or any cell in it, then **Chart** |
| Export a PDF | The PDF button or `⌘⇧P` |

**What you type is understood** as a number (`12.5`), money (`$5`, `€5`), a percentage (`20%`), a date (`2026-12-31`), a time (`14:30`) or `TRUE`/`FALSE`. Codes such as `007` stay as text. Start with `'` to keep anything as text.

### Charts
A chart gets its numbers in one of two ways:
- **Typed here** (the default for **Add chart**): type or paste a small table in the chart's settings. `$1,200`, `58%` and `2026-12-31` work as in cells.
- **Spreadsheet**: the chart follows cells you choose. With several header rows or footer columns, their names are joined, for example "2028 Q1".

| Kind | Cells it needs |
|---|---|
| Columns (grouped, stacked, or against a target) | names, then a column of numbers for each series |
| Line (straight or smooth, shaded, with numbers in bubbles) | names or dates, then a column of numbers for each series |
| Bars, Donut, People | names, then numbers |
| Number (with a small chart behind it and the latest change) | one number, or a column |
| Progress, Ring, Gauge | one number, and optionally a goal |
| Timeline | names, starts, ends (numbers or dates) |
| Compare | names, then two columns |
| Buttons | the values to filter by. Typed ones work on rows or series with the same names; ones from a column work on charts made from the same table |

- Charts from the spreadsheet follow their cells, and keep pointing at them when you insert or delete rows and columns.
- On a card, the **pencil** opens its settings, the **grip** moves it and the **bottom right corner** resizes it. Point at or tap a mark to see its numbers.
- Colours come from the app theme. Each card can **glow**, be **filled** or be **plain**.
- Filter buttons last until you close the app. They change which rows the charts use, not the results of formulas.

### PDF
Choose the paper, direction, colours (for paper, or the app theme), typeface and text size, and whether to include the dashboard, the table or both. Wide tables shrink to fit or continue on more pages, and header rows and footer columns repeat on every page. The file is made on your device and works offline. Text can be selected and searched, except in alphabets such as Greek, Cyrillic or Japanese, which are drawn as pictures.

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

`⌘K` search · `⌘E` edit, read, dashboard · `⌘⇧F` full screen · `⌘S` save now · `⌘Z` / `⌘⇧Z` undo/redo · `⌘C` `⌘X` `⌘V` copy, cut, paste · `⌘D` fill down · `⌘A` select all · `⌘B` `⌘I` `⌘U` bold, italic, underline · `⌘⇧X` strikethrough · `⌘⇧P` PDF · `⌘` + arrow jumps · Shift + arrow selects · `F4` switches the dollars in `$A$1`

---

## How sheets map to the repository

| In the app | In the repository |
|---|---|
| A folder | A folder. An empty one gets a hidden `.gitkeep` file. |
| A sheet | A `.csv` file. Formulas are kept as you typed them (`=SUM(A1:A9)`). |
| Colours, number formats, column widths, header rows, footer columns, merged cells, charts and the numbers typed into them | `.tabula.json` at the top of the master folder |
| Pins, manual order, dates | `.tabula.json` too |
| Deleting a sheet | The file is removed. It can still be recovered from the repository's history. |

To give someone the results instead of the formulas, use **⋯ → Export as .csv (results only)**.

## Saving and syncing

- Changes are committed a few seconds after you stop. You can change the pause, or turn automatic saving off, in **Settings → GitHub**.
- Changes made elsewhere are picked up when the app opens, when you return to it, and while it's open.
- Offline, keep working. Changes upload once you're back online.
- If a sheet was changed in two places, both sets of changes are combined row by row. If the same row was changed in both, the newer version of the sheet is kept. An older version that had already been saved to GitHub stays in the repository's history; one that hadn't is lost.

## Limits

- One sheet per file, up to 702 columns (`ZZ`) and 100,000 rows. Formulas and charts can't refer to other sheets.
- A sheet holds up to 60 charts. A chart reads up to 5,000 rows, and a PDF up to 20,000.
- No filters on the grid itself and no `.xlsx` files. Export from Excel, Numbers or Google Sheets as CSV to bring data in.

## Privacy

There is no server and no tracking. The app talks to `api.github.com` with your key, and to Google Fonts if you choose a web typeface. The key is stored in the browser on your device, so use a key that covers only your sheets repository.
