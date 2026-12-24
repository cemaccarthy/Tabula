# Tabula

**New in v4.0:** **Exact sizes in cm, text sizes, a highlighter, black and white, and every typeface in the PDF.**
- **The ruler button** sets column widths and row heights in centimetres, for the selected columns and rows or for the whole sheet.
- **Size**, next to the number format, sets the text size of the selected cells in points. Rows grow to fit, unless they have a height of their own.
- **The highlighter button** puts a colour behind the text only: a typical yellow, the theme's colours, black and white, or your own.
- **Black and white** are now with the theme's colours, for fills, text, highlights and cell lines. They change places in dark themes, so what is black in a light theme is white in a dark one. In the terminal themes they are shades of the terminal's colour, and so is the highlighter's yellow.
- **PDF export** has all 32 of the app's typefaces, and a button for the colours of the theme you are using. Sizes you gave to columns and rows are used there too; **Cell sizes from the sheet** turns that off.
- Update Tabula on every device before you use these. An older version removes text sizes, highlights, whole-sheet sizes and the new black and white when it saves.

**New in v3.9:** **Row heights.**
- Drag the lower edge of a row number to make the row taller or shorter. In a taller row, long text wraps.
- Read now shows the same column widths and row heights as Edit, at every zoom.
- Update Tabula on every device before you use this. An older version can remove the row heights when it saves.

**New in v3.8:**
- Fixed: holding `Shift` and scrolling didn't zoom on an iPad with a Magic Keyboard.

**New in v3.7:** **Zoom in Edit and Read.**
- Pinch with two fingers, or hold `Shift` and scroll. The percentage in the bar at the bottom takes you back to 100%.
- The **Show hidden cells** button beside a sheet is gone. The same command is still in the crop menu and in **Cells**.

**New in v3.6:**
- **Nothing has to be selected any more.** Click or tap the selected cells again to let go of them, or click away.
- On a touch screen, a cell is now edited with two quick taps. A slow second tap deselects it.

**New in v3.5:**
- Fixed: a line beside or below merged cells could be twice as thick along part of its length.

**New in v3.4:** **Choose which empty cells to hide.**
- Pick the first column to hide, the first row to hide, or both. Everything after it is hidden in Edit.
- Update Tabula on every device before you use this. An older version can remove the choice when it saves.

**New in v3.3:** **Cut off the empty cells around a finished sheet.**
- **Cut off empty cells** hides the unused rows and columns in Edit. **Bring back empty cells** shows them again at any time.
- **Reset page** on the PDF export page puts its arrangement and settings back to how they were at first.
- Fixed: the outline around selected cells was hidden behind header rows and footer columns.

**New in v3.2:** **Arrange the PDF by hand, and choose which cell lines to change.**
- **Move and resize** the dashboard and the table on the PDF export page, by dragging them.
- **Line thickness by number**, from 0 (hidden) to 10.
- **Choose the sides**: all lines, the outline, the inside, or any of top, bottom, left, right, between rows and between columns.
- Update Tabula on every device before you use these. An older version can remove them, and the cell lines from v3.1, when it saves.

**New in v3.1:** **Your own colours, lines between cells, and timelines with several times in a row.**
- **Your colours**: fill and text can use any colour, beside the theme's own.
- **Cell lines**: choose the colour and thickness of the lines between cells, for the selected cells or the whole sheet. They show in Edit, Read and the PDF.
- **Timelines** can have several starts and ends in one row.
- **The dashboard's settings panel** can be made wider or narrower by dragging its edge.
- Fixed: the button that adds a series to a typed chart showed code instead of its name.
- Update Tabula on every device before you use these. An older version can remove them when it saves.

**New in v3.0:** **Spreadsheet and dashboard on one page, dashboard styles, and far more settings for every chart.**
- **Read** and the **PDF** can show the dashboard and the table together: above, below or side by side.
- **Style…** in Dashboard changes the look of all cards at once, with 9 styles and 9 colour sets.
- **Timelines start where you want**: set the start, end and step, or use **your own labels**. Enter how many you want and the first one, and the rest carry on.
- **Every kind of chart has more settings**, and there are six new kinds: Points, Radar, Heatmap, Funnel, Table and Text. See [Charts](#charts).
- Update Tabula on every device before you use these. An older version can remove them when it saves.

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
| Edit a cell | Double-click it, or press Return or `F2`. On a touch screen, tap the cell twice quickly. |
| Select nothing | Click or tap the selected cells again, click an empty part of the window, or press `Esc`. An arrow key brings the selection back |
| Calculate | Start with `=`, for example `=B2*1.2` or `=SUM(B2:B9)`. Tap or drag over cells to put them in the formula. |
| Fill a series | Drag the dot at the corner of the selection. With a finger, the dot makes the selection bigger; then use **Cells → Fill**. |
| Insert, delete or sort | The **Cells** button, or right-click. |
| Resize a column | Drag its edge. Double-click the edge to fit the contents. |
| Resize a row | Drag the lower edge of its number. Double-click the edge to fit the text, or use **Cells** → **Fit row height**. Select several whole rows to resize them together |
| Give columns or rows an exact size | The ruler button, then a **Column width** or **Row height** in cm. Choose **Selected cells** or **Whole sheet**. Columns can be 0.5 to 40 cm wide, rows 0.3 to 30 cm high |
| Change the text size | **Size** in the bar, in points. A cell without a size follows the text size in Settings |
| Highlight text | The highlighter button. The colour goes behind the words; the fill button colours the whole cell |
| Keep rows at the top in view | The **Headers & footers** button (a table with a filled top), then set **Header rows** |
| Keep columns on the left in view | The same button, then set **Footer columns** |
| See a clean table, with its dashboard | **Read**. The small buttons at the top choose where each goes |
| Use your own colours | The fill or text colour button, then **+** under **Your colours**, or write a code such as `#ff8800`. **Remove** takes one off the list; cells that use it keep it. |
| Change the lines between cells | The button with three lines, then **Selected cells** or **Whole sheet**, the **sides**, a thickness and a colour. The thickness is a number: 0 hides the line, 1 is the usual line, 10 is the thickest. Tap one side to change only that one, and more sides to add them. Lines set for single cells win over those of the row, column or sheet. |
| Arrange a PDF by hand | On the export page, tap the dashboard or the table, then drag it, or drag a corner |
| Zoom in Edit and Read | Pinch with two fingers, or hold `Shift` and scroll. From 50% to 300%. Tap the percentage at the bottom for 100%. Each page keeps its own zoom, on this device |
| Hide empty rows and columns | The crop button, next to **Headers & footers**. Write the first column to hide, the first row, or both, and turn its switch on. Or select a whole column or row, then **Cells** → **Hide from column…** or **Hide from row…**. Rows and columns with content always stay, but empty ones with only a fill or lines can be hidden. Inserting a row or column at the end still works. **Show hidden cells** brings everything back. It is saved with the sheet and changes no content. |
| Merge cells | Select them, then **Merge** (next to Chart). Press it again to split them. Only the first value is kept. |
| Make a chart | Select a table, or any cell in it, then **Chart** |
| Export a PDF | The PDF button or `⌘⇧P` |

**What you type is understood** as a number (`12.5`), money (`$5`, `€5`), a percentage (`20%`), a date (`2026-12-31`), a time (`14:30`) or `TRUE`/`FALSE`. Codes such as `007` stay as text. Start with `'` to keep anything as text.

### Charts
A chart gets its numbers in one of two ways:
- **Typed here** (the default for **Add chart**): type or paste a small table in the chart's settings. `$1,200`, `58%` and `2026-12-31` work as in cells.
- **Spreadsheet**: the chart follows cells you choose. With several header rows or footer columns, their names are joined, for example "2028 Q1".

| Kind | Cells it needs | Some of its settings |
|---|---|---|
| Columns | names, then a column of numbers for each series | stacked, adding up to 100%, last series as a target or a line |
| Line | names or dates, then a column of numbers for each series | smooth, steps, stacked, forecast (dashed) |
| Bars | the same as Columns | stacked, adding up to 100% |
| Donut | names, then numbers | pie, thin ring, half circle, your own text in the middle |
| Number | one number, or a column | change since the previous one, the first one or the goal |
| Progress, Ring, Gauge | one number, and optionally a goal | one for each row, red/yellow/green, where counting starts |
| Timeline | names, starts and ends, and optionally how much is done | see below |
| People | names, then numbers | people, circles, squares or stars; how many each one stands for |
| Compare | names, then two columns | the change in % |
| Points | names, then two columns: across and up. A third sets the size | names beside the points, trend line |
| Radar | at least three names, then a column of numbers for each series | numbers on the rings |
| Heatmap | names, then a column of numbers for each series | where the lightest and darkest colours are |
| Funnel | the steps' names, then a count for each | a colour for each step |
| Table | the cells to show | text size, shaded rows |
| Text | nothing; you write it in the settings | `#` makes a heading, `-` a bullet |
| Buttons | the values to filter by. Typed ones work on rows or series with the same names; ones from a column work on charts made from the same table | one at a time |

**The x axis.** In a timeline's settings, **X axis** offers:
- **What fits the bars**: chosen for you.
- **A start and an end**: numbers or dates, and the step between the marks. Dates can count in days, weeks, months, quarters or years.
- **My own labels**: enter how many and the first one. `January`, `Mon`, `Q3 2026`, `Week 1`, `2027` and `10` all carry on by themselves, and **Count by** changes the step. You can then rewrite any label. A bar's start and end can be a label, or its number in the list. Up to 100 labels.

**Several times in one row.** Tap **+ Start & end** under the typed table to give each row another start and end, and leave the ones a row doesn't need empty. **+ Done, %** adds how much of the last one is done. In a spreadsheet, name the extra columns with the word Start and End, for example `Start 2` and `End 2`; a column named `Done` belongs to the pair before it.

Other charts with named rows can have their own labels too. A row goes to the label with the same name; if none match, the rows are used in order.

**The numbers' axis** can also have its own start, end and step, a name, and a line across at a value or at the average. Numbers can have text before and after them, such as `$` or ` kg`, and a set number of decimals.

- Charts from the spreadsheet follow their cells, and keep pointing at them when you insert or delete rows and columns.
- Drag the left edge of the settings panel to change its width, or double-click it for the usual width. On a phone the panel always fills the width.
- On a card, the **pencil** opens its settings, the **grip** moves it and the **bottom right corner** resizes it. Point at or tap a mark to see its numbers.
- **Style…** sets the look, colours and page layout of the whole dashboard. Each card can still be **filled** or **plain**, and have its own colours.
- Filter buttons last until you close the app. They change which rows the charts use, not the results of formulas.

### PDF
Choose the paper, direction, colours (for paper, or the app theme), typeface and text size, and how the dashboard and the table share the page. **As in Read** uses the layout chosen in Read; you can also pick another, or put them on separate pages. If a table is too wide to be read beside the dashboard, it goes below it. Wide tables shrink to fit or continue on more pages, and header rows and footer columns repeat on every page. The file is made on your device and works offline. Text can be selected and searched, except in alphabets such as Greek, Cyrillic or Japanese, which are drawn as pictures.

**Moving and resizing.** Tap the dashboard or the table on a page to pick it. Drag it to move it, also to another page or onto the **New page** that appears below. Drag a corner to change its size, or type its width as a percentage of the paper. With a keyboard, the arrow keys move it, `+` and `-` resize it, and `⌘Z` undoes.
- The places are saved with the sheet, separately for each choice under **Page**. **Automatic layout** clears them for the current choice. **Reset page**, at the end of the settings, clears them for every choice and also resets the paper, colours, text and other settings; **Undo** takes it back.
- What doesn't fit on a page goes on at the top of the next one. Only its first part can be dragged.
- Once arranged, the two no longer make room for each other. If the table grows, check that it doesn't cover the dashboard.
- The dashboard moves as one. To rearrange its charts, use the Dashboard view.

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
| Colours, cell lines, number formats, column widths, row heights, header rows, footer columns, merged cells, charts, the numbers typed into them, the dashboard style, the places on a PDF, and which empty cells are hidden | `.tabula.json` at the top of the master folder |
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
